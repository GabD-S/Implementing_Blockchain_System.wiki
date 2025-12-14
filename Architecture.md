# 🏗️ Arquitetura do Sistema

O sistema **Storage Market** é construído sobre três pilares fundamentais que interagem para proporcionar uma experiência completa de armazenamento descentralizado.

---

## 📊 Visão Geral de Alto Nível

O diagrama abaixo ilustra o fluxo completo de interações entre os componentes do sistema:

```mermaid
graph TD
    User[👤 Usuário / DApp] <-->|1. Criar Proposta| Blockchain[⛓️ Blockchain Substrate]
    User <-->|2. Transferência P2P Wormhole| Provider[🖥️ Provider Daemon]
    Provider <-->|3. Fixar Dados| IPFS[🌐 Rede IPFS]
    Provider -->|4. Confirmar Armazenamento| Blockchain
    Blockchain -->|5. Liberar Pagamento| Provider
```

### Fluxo de Operações

1. **Criação de Proposta**: O usuário cria uma proposta de armazenamento através da DApp
2. **Transferência P2P**: Dados são transferidos diretamente via protocolo Wormhole (criptografado)
3. **Persistência**: Provider armazena os dados na rede IPFS distribuída
4. **Confirmação**: Provider registra o hash IPFS na blockchain como prova
5. **Pagamento**: Smart contract libera automaticamente o pagamento do escrow

---

## 🧩 Componentes do Sistema

### 1️⃣ Smart Contract (Camada On-chain)

**Tecnologia**: Rust / ink!  
**Papel**: **"Âncora de Confiança"**

O smart contract atua como o núcleo de coordenação e confiança do sistema:

- ✅ **Gestão de Fundos**: Mantém valores em escrow até conclusão do serviço
- 📋 **Registro de Acordos**: Armazena propostas, aceitações e confirmações
- ⭐ **Sistema de Reputação**: Rastreia histórico e confiabilidade dos provedores
- 🔐 **Verificação Criptográfica**: Valida provas de armazenamento via hash IPFS
- 💰 **Pagamentos Automáticos**: Libera fundos automaticamente após verificação

**Localização**: Implantado em nó Substrate local ou em rede de teste

---

### 2️⃣ Provider Daemon (Camada Off-chain)

**Tecnologia**: Rust  
**Papel**: **"Trabalhador Autônomo"**

O daemon do provedor é um agente autônomo que orquestra o armazenamento físico:

- 👂 **Escuta Ativa**: Monitora eventos da blockchain em tempo real
- 🤝 **Aceitação de Contratos**: Avalia e aceita propostas automaticamente
- 📦 **Transferência de Dados**: Executa o protocolo Wormhole para receber arquivos
- 🗄️ **Armazenamento IPFS**: Adiciona arquivos à rede IPFS e gera CIDs
- ✍️ **Submissão de Provas**: Registra hashes IPFS na blockchain

**Característica Principal**: Integração nativa com a CLI do `wormhole` para recebimento seguro e criptografado de arquivos ponto-a-ponto.

---

### 3️⃣ DApp de Armazenamento (Interface Frontend)

**Tecnologia**: React / TypeScript  
**Papel**: **"Interface do Usuário"**

A aplicação descentralizada abstrai toda a complexidade técnica:

- 📤 **Upload Simplificado**: Interface intuitiva para envio de arquivos
- 📊 **Visualização de Contratos**: Dashboard com contratos ativos e histórico
- 🔗 **Geração de Códigos**: Cria códigos Wormhole automaticamente
- 📝 **Logs em Tempo Real**: Exibe progresso das operações do backend
- 📱 **QR Codes**: Facilita transferências entre dispositivos
- 💳 **Gestão de Carteira**: Integração com carteiras Web3 (Polkadot.js)

**Característica Principal**: Experiência de usuário (UX) simplificada que esconde a complexidade da blockchain, tornando o sistema acessível mesmo para usuários sem conhecimento técnico.

---

## 🔄 Fluxo de Dados Detalhado

### Fase 1: Negociação 🤝
1. Usuário acessa a DApp e preenche requisitos de armazenamento:
   - Tamanho do arquivo
   - Duração do contrato
   - Orçamento disponível
2. DApp envia transação para o Smart Contract
3. Contrato registra a proposta na blockchain e emite evento

### Fase 2: Aceitação ✅
1. Provider Daemon detecta o evento de nova proposta
2. Daemon avalia automaticamente:
   - Capacidade de armazenamento disponível
   - Preço oferecido vs. custo operacional
   - Duração e reputação do comprador
3. Se aprovado, daemon aceita a proposta via transação on-chain
4. Contrato atualiza status e bloqueia fundos em escrow

### Fase 3: Transferência 📡
1. DApp gera código único do Wormhole (ex: `7-guitarist-revenge`)
2. DApp exibe código como texto e QR code
3. Provider Daemon executa: `wormhole receive <código>`
4. Usuário envia arquivo via: `wormhole send <arquivo>`
5. Transferência P2P criptografada é estabelecida diretamente
6. Daemon recebe e salva o arquivo localmente

### Fase 4: Persistência 🌐
1. Provider Daemon adiciona arquivo ao nó IPFS local
2. IPFS retorna CID (Content Identifier) único: `QmXxx...`
3. Arquivo é distribuído pela rede IPFS
4. CID serve como prova criptográfica do conteúdo

### Fase 5: Liquidação 💰
1. Provider Daemon submete CID ao Smart Contract
2. Contrato verifica que o CID foi submetido dentro do prazo
3. Contrato registra o hash como prova de armazenamento
4. Fundos são automaticamente liberados do escrow para o provedor
5. Reputação do provedor é atualizada positivamente

---

## 🔒 Garantias de Segurança

- **Criptografia Ponta-a-Ponta**: Wormhole garante que dados não passam por intermediários
- **Imutabilidade**: Blockchain registra todas as transações de forma permanente
- **Verificabilidade**: Qualquer um pode verificar provas de armazenamento via CID
- **Atomicidade**: Pagamentos só ocorrem após confirmação criptográfica
- **Descentralização**: Sem pontos únicos de falha ou controle centralizado

---

## 🎯 Benefícios da Arquitetura

| Característica | Benefício |
|---------------|-----------|
| **Híbrida On/Off-chain** | Escalabilidade sem comprometer descentralização |
| **P2P Direto** | Privacidade e velocidade máximas |
| **IPFS** | Redundância e disponibilidade global |
| **Smart Contracts** | Confiança sem intermediários |
| **Agentes Autônomos** | Operação 24/7 sem intervenção manual |

---

## 📚 Próximos Passos

- 📖 [Guia de Configuração](Setup-Guide.md) - Como configurar o ambiente
- 💻 [Smart Contract](Smart-Contract.md) - Detalhes técnicos do contrato
- 🖥️ [Provider Daemon](Provider-Daemon.md) - Como executar o daemon
- 🌐 [Frontend DApp](Frontend-DApp.md) - Interface do usuário