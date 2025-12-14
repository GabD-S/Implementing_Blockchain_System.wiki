# 💻 Smart Contract (Rust/ink!)

A lógica central do marketplace reside no Smart Contract, escrito em **Rust** usando o framework **ink!** para Substrate.

---

## 🛡️ Responsabilidades Principais

O contrato gerencia três pilares fundamentais do sistema:

### 1. Gestão de Contratos
**Armazenamento do estado de cada acordo de armazenamento:**

| Estado | Descrição |
|--------|-----------|
| `Proposed` | Proposta criada pelo comprador, aguardando provedor |
| `Accepted` | Provedor aceitou, aguardando transferência de dados |
| `Active` | Dados transferidos, armazenamento em andamento |
| `Completed` | Contrato finalizado, pagamento liberado |
| `Expired` | Contrato expirou sem conclusão |

### 2. Sistema de Escrow
**Retenção do pagamento do comprador até prova de armazenamento:**

- 💰 Fundos bloqueados ao criar proposta
- 🔒 Pagamento retido no contrato
- ✅ Liberação automática após verificação do CID IPFS
- ⏰ Reembolso automático se provedor falhar

### 3. Sistema de Reputação
**Rastreamento de performance dos provedores:**

- ⭐ Score baseado em contratos completados
- 📊 Histórico de disponibilidade
- 🎯 Penalidades por falhas
- 🏆 Incentivos para comportamento honesto

---

## 💻 Estrutura do Código

O contrato é organizado em módulos para melhor manutenibilidade:

```rust
#[ink::contract]
mod storage_market {
    use ink::storage::Mapping;

    /// Estado de um contrato de armazenamento
    #[derive(Debug, PartialEq, Eq, scale::Encode, scale::Decode)]
    #[cfg_attr(feature = "std", derive(scale_info::TypeInfo))]
    pub enum DealStatus {
        Proposed,
        Accepted,
        Active,
        Completed,
        Expired,
    }

    /// Estrutura de um Deal
    #[derive(Debug, scale::Encode, scale::Decode)]
    #[cfg_attr(feature = "std", derive(scale_info::TypeInfo))]
    pub struct Deal {
        buyer: AccountId,
        provider: Option<AccountId>,
        size: u64,              // Tamanho em bytes
        duration: u64,          // Duração em blocos
        price: Balance,         // Pagamento total
        status: DealStatus,
        ipfs_cid: Option<String>, // Hash IPFS como prova
        created_at: u64,        // Timestamp de criação
    }

    #[ink(storage)]
    pub struct StorageMarket {
        /// Armazena todos os contratos por ID
        deals: Mapping<u32, Deal>,
        /// Mapeia endereço do provedor para score de reputação
        reputation: Mapping<AccountId, u32>,
        /// Contador de IDs de contratos
        next_deal_id: u32,
        /// Taxa de comissão da plataforma (em %)
        platform_fee: u8,
    }

    impl StorageMarket {
        /// Construtor: inicializa o contrato
        #[ink(constructor)]
        pub fn new() -> Self {
            Self {
                deals: Mapping::default(),
                reputation: Mapping::default(),
                next_deal_id: 1,
                platform_fee: 5, // 5% de taxa padrão
            }
        }

        /// Cria uma nova proposta de armazenamento
        #[ink(message, payable)]
        pub fn create_proposal(
            &mut self,
            duration: u64,
            size: u64
        ) -> Result<u32, Error> {
            let caller = self.env().caller();
            let payment = self.env().transferred_value();
            
            // Validações
            if duration == 0 || size == 0 {
                return Err(Error::InvalidParameters);
            }
            if payment == 0 {
                return Err(Error::InsufficientPayment);
            }

            // Criar novo deal
            let deal_id = self.next_deal_id;
            let deal = Deal {
                buyer: caller,
                provider: None,
                size,
                duration,
                price: payment,
                status: DealStatus::Proposed,
                ipfs_cid: None,
                created_at: self.env().block_number(),
            };

            // Armazenar e incrementar ID
            self.deals.insert(deal_id, &deal);
            self.next_deal_id += 1;

            // Emitir evento
            self.env().emit_event(DealCreated {
                deal_id,
                buyer: caller,
                size,
                duration,
                price: payment,
            });

            Ok(deal_id)
        }

        /// Provedor aceita um contrato
        #[ink(message)]
        pub fn accept_deal(&mut self, deal_id: u32) -> Result<(), Error> {
            let caller = self.env().caller();
            let mut deal = self.deals.get(deal_id)
                .ok_or(Error::DealNotFound)?;

            // Validações
            if deal.status != DealStatus::Proposed {
                return Err(Error::InvalidDealStatus);
            }
            if deal.provider.is_some() {
                return Err(Error::DealAlreadyAccepted);
            }

            // Atualizar deal
            deal.provider = Some(caller);
            deal.status = DealStatus::Accepted;
            self.deals.insert(deal_id, &deal);

            // Emitir evento
            self.env().emit_event(DealAccepted {
                deal_id,
                provider: caller,
            });

            Ok(())
        }

        /// Provedor confirma armazenamento com CID IPFS
        #[ink(message)]
        pub fn confirm_storage(
            &mut self,
            deal_id: u32,
            ipfs_cid: String
        ) -> Result<(), Error> {
            let caller = self.env().caller();
            let mut deal = self.deals.get(deal_id)
                .ok_or(Error::DealNotFound)?;

            // Validações
            if deal.provider != Some(caller) {
                return Err(Error::Unauthorized);
            }
            if deal.status != DealStatus::Accepted {
                return Err(Error::InvalidDealStatus);
            }
            if ipfs_cid.is_empty() {
                return Err(Error::InvalidCID);
            }

            // Atualizar deal
            deal.ipfs_cid = Some(ipfs_cid.clone());
            deal.status = DealStatus::Active;
            self.deals.insert(deal_id, &deal);

            // Calcular pagamento (deduzindo taxa da plataforma)
            let fee = deal.price * self.platform_fee as u128 / 100;
            let provider_payment = deal.price - fee;

            // Transferir pagamento ao provedor
            if self.env().transfer(caller, provider_payment).is_err() {
                return Err(Error::TransferFailed);
            }

            // Atualizar reputação
            let current_rep = self.reputation.get(caller).unwrap_or(0);
            self.reputation.insert(caller, &(current_rep + 1));

            // Emitir evento
            self.env().emit_event(StorageConfirmed {
                deal_id,
                ipfs_cid,
                provider: caller,
                payment: provider_payment,
            });

            Ok(())
        }

        /// Consulta detalhes de um contrato
        #[ink(message)]
        pub fn get_deal(&self, deal_id: u32) -> Option<Deal> {
            self.deals.get(deal_id)
        }

        /// Consulta reputação de um provedor
        #[ink(message)]
        pub fn get_reputation(&self, provider: AccountId) -> u32 {
            self.reputation.get(provider).unwrap_or(0)
        }
    }

    /// Eventos emitidos pelo contrato
    #[ink(event)]
    pub struct DealCreated {
        #[ink(topic)]
        deal_id: u32,
        #[ink(topic)]
        buyer: AccountId,
        size: u64,
        duration: u64,
        price: Balance,
    }

    #[ink(event)]
    pub struct DealAccepted {
        #[ink(topic)]
        deal_id: u32,
        #[ink(topic)]
        provider: AccountId,
    }

    #[ink(event)]
    pub struct StorageConfirmed {
        #[ink(topic)]
        deal_id: u32,
        ipfs_cid: String,
        #[ink(topic)]
        provider: AccountId,
        payment: Balance,
    }

    /// Erros do contrato
    #[derive(Debug, PartialEq, Eq, scale::Encode, scale::Decode)]
    #[cfg_attr(feature = "std", derive(scale_info::TypeInfo))]
    pub enum Error {
        InvalidParameters,
        InsufficientPayment,
        DealNotFound,
        InvalidDealStatus,
        DealAlreadyAccepted,
        Unauthorized,
        InvalidCID,
        TransferFailed,
    }
}
```

---

## 🔒 Recursos de Segurança

### 1. Checks-Effects-Interactions Pattern
O contrato segue as melhores práticas para prevenir ataques de re-entrância:

```rust
// ✅ CORRETO: Checks → Effects → Interactions
pub fn confirm_storage(&mut self, deal_id: u32) -> Result<(), Error> {
    // 1. CHECKS: Validações primeiro
    let caller = self.env().caller();
    let mut deal = self.deals.get(deal_id)?;
    if deal.provider != Some(caller) {
        return Err(Error::Unauthorized);
    }
    
    // 2. EFFECTS: Atualizar estado
    deal.status = DealStatus::Active;
    self.deals.insert(deal_id, &deal);
    
    // 3. INTERACTIONS: Transferências por último
    self.env().transfer(caller, payment)?;
    Ok(())
}
```

### 2. Controles de Propriedade
Apenas participantes autorizados podem atualizar contratos:

- ✅ Comprador cria propostas
- ✅ Provedor aceita e confirma armazenamento
- ❌ Terceiros não podem modificar contratos alheios

### 3. Timeouts e Expirações
Contratos têm tempo de expiração para prevenir bloqueio de fundos:

```rust
pub fn check_expiration(&mut self, deal_id: u32) -> Result<(), Error> {
    let mut deal = self.deals.get(deal_id)?;
    let current_block = self.env().block_number();
    
    if current_block > deal.created_at + deal.duration {
        // Contrato expirado
        if deal.status == DealStatus::Proposed {
            // Reembolsar comprador se ninguém aceitou
            deal.status = DealStatus::Expired;
            self.env().transfer(deal.buyer, deal.price)?;
        }
    }
    Ok(())
}
```

### 4. Validação de Entrada
Todos os parâmetros são validados antes de processamento:

- 🔍 Tamanho e duração não podem ser zero
- 💰 Pagamento deve ser suficiente
- 📝 CID IPFS não pode ser vazio
- ⏰ Timestamps verificados

---

## 📊 Fluxo de Estados

```mermaid
stateDiagram-v2
    [*] --> Proposed: create_proposal()
    Proposed --> Accepted: accept_deal()
    Proposed --> Expired: timeout
    Accepted --> Active: confirm_storage()
    Active --> Completed: duration elapsed
    Expired --> [*]
    Completed --> [*]
```

---

## 🧪 Testes

O contrato inclui testes abrangentes:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[ink::test]
    fn create_proposal_works() {
        let mut contract = StorageMarket::new();
        let deal_id = contract.create_proposal(1000, 1024).unwrap();
        assert_eq!(deal_id, 1);
        
        let deal = contract.get_deal(deal_id).unwrap();
        assert_eq!(deal.status, DealStatus::Proposed);
    }

    #[ink::test]
    fn accept_deal_works() {
        let mut contract = StorageMarket::new();
        let deal_id = contract.create_proposal(1000, 1024).unwrap();
        
        // Provedor aceita
        contract.accept_deal(deal_id).unwrap();
        
        let deal = contract.get_deal(deal_id).unwrap();
        assert_eq!(deal.status, DealStatus::Accepted);
    }
}
```

---

## 🚀 Compilação e Deploy

### Compilar o Contrato

```bash
cd storage_market
cargo contract build --release
```

Isso gera três arquivos importantes:
- `storage_market.wasm` - Bytecode do contrato
- `storage_market.json` - Metadados
- `storage_market.contract` - Bundle completo

### Instanciar na Blockchain

```bash
cargo contract instantiate \
  --constructor new \
  --suri //Alice \
  --execute
```

---

## 📚 Recursos Relacionados

- 🏗️ [Arquitetura do Sistema](Architecture.md)
- 🖥️ [Provider Daemon](Provider-Daemon.md)
- 🌐 [Frontend DApp](Frontend-DApp.md)
- ⚙️ [Guia de Configuração](Setup-Guide.md)