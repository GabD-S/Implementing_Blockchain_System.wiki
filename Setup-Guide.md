# ⚙️ Guia de Configuração

Siga estes passos para colocar o sistema completo em funcionamento na sua máquina local.

---

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter as seguintes ferramentas instaladas:

### Ferramentas Essenciais

| Ferramenta | Instalação | Versão Mínima |
|------------|------------|---------------|
| **Rust & Cargo** | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` | 1.70+ |
| **Node.js & NPM** | `sudo apt install nodejs npm` | Node 16+ |
| **IPFS** | [Instalar IPFS Desktop ou CLI](https://docs.ipfs.tech/install/) | 0.18+ |
| **Magic Wormhole** | `sudo apt install magic-wormhole` ou `pip install magic-wormhole` | 0.12+ |

### Componentes Adicionais

*   **cargo-contract**: Para compilar smart contracts ink!
    ```bash
    cargo install cargo-contract --force
    ```

*   **substrate-contracts-node**: Nó Substrate para desenvolvimento
    ```bash
    cargo install contracts-node --git https://github.com/paritytech/substrate-contracts-node.git
    ```

---

## 🚀 Instalação Passo a Passo

### 1️⃣ Iniciar o Nó Blockchain

Navegue até o diretório do nó Substrate e inicie a chain em modo de desenvolvimento:

```bash
# Se você baixou o binário pré-compilado:
./substrate-contracts-node-linux/substrate-contracts-node --dev --tmp

# Ou se instalou via cargo:
substrate-contracts-node --dev --tmp
```

**O que isso faz:**
- `--dev`: Modo de desenvolvimento com Alice como validador
- `--tmp`: Usa armazenamento temporário (dados são perdidos ao reiniciar)

✅ Você verá logs indicando que blocos estão sendo produzidos.

---

### 2️⃣ Implantar o Smart Contract

Compile e instancie o contrato na blockchain:

```bash
cd storage_market

# Compilar o contrato
cargo contract build

# Instanciar na blockchain
cargo contract instantiate \
  --constructor new \
  --suri //Alice \
  --salt $(date +%s) \
  --execute
```

**📝 IMPORTANTE:** Anote o endereço do contrato retornado no output:
```
Contract address: 5XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

Você precisará deste endereço para configurar o daemon e a DApp.

---

### 3️⃣ Configurar e Iniciar o IPFS

Inicialize e inicie o daemon IPFS:

```bash
# Primeira execução (inicializar repositório)
ipfs init

# Iniciar o daemon
ipfs daemon
```

**Verificação:**
```bash
# Em outro terminal, teste:
ipfs id
```

Você deve ver informações sobre o seu nó IPFS.

✅ O daemon estará rodando em `http://127.0.0.1:5001`

---

### 4️⃣ Executar o Provider Daemon

O daemon precisa conhecer o endereço do contrato. Configure-o no código fonte ou passe como argumento:

```bash
cd provider_daemon

# Editar configuração (se necessário)
nano src/config.rs  # Adicione o endereço do contrato aqui

# Compilar e executar
cargo run --release
```

**Configuração Alternativa via Variável de Ambiente:**
```bash
export CONTRACT_ADDRESS="5XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
cargo run --release
```

✅ O daemon estará rodando em `http://127.0.0.1:8088`

**Logs esperados:**
```
🚀 Provider Daemon iniciado
📡 Escutando na porta 8088
⛓️  Conectado ao contrato: 5XXX...
👂 Aguardando eventos da blockchain...
```

---

### 5️⃣ Iniciar a DApp (Frontend)

Instale as dependências e inicie o servidor de desenvolvimento:

```bash
cd storage-dapp

# Instalar dependências
npm install

# Configurar endereço do contrato
echo 'VITE_CONTRACT_ADDRESS=5XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' > .env

# Iniciar servidor de desenvolvimento
npm run dev
```

✅ Acesse a aplicação em `http://localhost:1234` ou conforme indicado no terminal.

---

## 🧪 Testando o Fluxo Completo

### Teste 1: Upload de Arquivo

1.  **Abra a DApp** no navegador (`http://localhost:1234`)
2.  **Conecte sua carteira** (extensão Polkadot.js)
3.  **Selecione um arquivo** para upload
4.  **Defina os parâmetros**:
    - Tamanho do arquivo
    - Duração do contrato (em blocos)
    - Orçamento (em tokens)
5.  **Clique em "Criar Proposta"**
6.  **Assine a transação** na extensão Polkadot.js

✅ Você deve ver a proposta criada na blockchain.

### Teste 2: Aceitação pelo Provider

1.  **Observe os logs** do Provider Daemon
2.  O daemon deve **detectar** a nova proposta
3.  O daemon deve **aceitar** automaticamente (se critérios atendidos)

**Logs esperados:**
```
📩 Novo contrato detectado: Deal #1
✅ Contrato aceito - aguardando transferência
```

### Teste 3: Transferência via Wormhole

1.  Na DApp, clique em **"Enviar Arquivo"**
2.  Um **código Wormhole** será gerado (ex: `7-guitarist-revenge`)
3.  **QR Code** será exibido para facilitar
4.  Observe os **logs em tempo real** na interface

**Simulando Recebimento Manual** (para testes):
```bash
# Em outro terminal
wormhole receive 7-guitarist-revenge
```

### Teste 4: Armazenamento IPFS

1.  Após a transferência, o daemon deve **adicionar o arquivo ao IPFS**
2.  Um **CID** será gerado (ex: `QmXxx...`)
3.  O daemon **submeterá o CID** ao smart contract

**Verificar no IPFS:**
```bash
ipfs pin ls | grep QmXxx
```

### Teste 5: Pagamento Automático

1.  Após confirmação do CID, o **smart contract libera o pagamento**
2.  Verifique o **saldo do provedor** na DApp
3.  A **reputação** do provedor deve ser atualizada

---

## 🔧 Solução de Problemas

### ❌ Erro: "Cannot connect to blockchain"

**Solução:**
```bash
# Verifique se o nó Substrate está rodando
ps aux | grep substrate-contracts-node

# Reinicie o nó
substrate-contracts-node --dev --tmp
```

### ❌ Erro: "IPFS daemon not running"

**Solução:**
```bash
# Verifique se o IPFS está rodando
ipfs id

# Se não estiver, inicie:
ipfs daemon
```

### ❌ Erro: "Wormhole command not found"

**Solução:**
```bash
# Ubuntu/Debian
sudo apt install magic-wormhole

# Ou via pip
pip install magic-wormhole

# Verificar instalação
wormhole --version
```

### ❌ Erro: "Contract instantiation failed"

**Possíveis causas:**
- Contrato não compilou corretamente
- Fundos insuficientes na conta Alice
- Nó blockchain não está rodando

**Solução:**
```bash
# Recompilar o contrato
cargo contract build --release

# Verificar saldo da Alice
polkadot-js-api query.system.account //Alice
```

---

## 📊 Arquitetura do Sistema Rodando

Quando tudo estiver funcionando, você terá:

```
┌─────────────────┐
│   Browser       │ ← http://localhost:1234
│   (DApp)        │
└────────┬────────┘
         │
┌────────▼────────┐
│  Provider       │ ← http://127.0.0.1:8088
│  Daemon         │
└────┬───────┬────┘
     │       │
┌────▼───┐ ┌▼──────────┐
│  IPFS  │ │ Substrate │ ← ws://127.0.0.1:9944
│ Daemon │ │   Node    │
└────────┘ └───────────┘
```

---

## 🎯 Próximos Passos

Após configurar o ambiente local:

1. 📖 Explore a [Arquitetura do Sistema](Architecture.md)
2. 💻 Entenda o [Smart Contract](Smart-Contract.md)
3. 🖥️ Aprofunde-se no [Provider Daemon](Provider-Daemon.md)
4. 🌐 Personalize a [Frontend DApp](Frontend-DApp.md)

---

## 🚀 Deploy em Produção

Para ambientes de produção, considere:

- ✅ Usar rede Substrate pública (Polkadot/Kusama)
- ✅ Configurar HTTPS para a DApp
- ✅ Implementar autenticação adicional
- ✅ Configurar backup automático do IPFS
- ✅ Monitorar logs e métricas
- ✅ Implementar recuperação de desastres

**Documentação de produção em breve!**