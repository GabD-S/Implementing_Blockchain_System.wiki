# 🖥️ Provider Daemon (Rust)

O **Provider Daemon** é um agente autônomo que roda na máquina do provedor. Ele conecta a blockchain (acordos digitais) com o mundo físico (armazenamento em disco).

---

## 🤖 Como Funciona

O daemon executa um loop contínuo de operações:

1.  **👂 Escuta** eventos `DealCreated` na blockchain
2.  **🔍 Avalia** o contrato (tamanho, preço, duração)
3.  **✅ Aceita** o contrato se atender aos critérios
4.  **⏳ Aguarda** a transferência do arquivo via Magic Wormhole
5.  **📌 Fixa** o arquivo no nó IPFS local
6.  **✔️ Confirma** o armazenamento on-chain para desbloquear o pagamento

### Fluxo de Decisão

```mermaid
graph TD
    A[Detecta Evento DealCreated] --> B{Avalia Proposta}
    B -->|Aceito| C[Aceita Contrato On-chain]
    B -->|Rejeitado| A
    C --> D[Aguarda Wormhole]
    D --> E[Recebe Arquivo]
    E --> F[Adiciona ao IPFS]
    F --> G[Submete CID On-chain]
    G --> H[Recebe Pagamento]
```

---

## 🔐 Integração com Magic Wormhole

O daemon expõe um servidor HTTP para coordenar com o frontend e executa a CLI do `wormhole` diretamente.

### Trecho de Código: Executando Wormhole

O daemon usa `std::process::Command` do Rust para executar o binário wormhole e capturar a saída em tempo real:

```rust
// provider_daemon/src/main.rs

// Rota: POST /wormhole/send { filename }
if method == "POST" && url == "/wormhole/send" {
    // ... parsing da requisição ...

    // 1) Executar wormhole send <filename> e ler stdout em tempo real
    let mut child = match Command::new("wormhole")
        .args(["send", &parsed.filename])
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn() {
        Ok(ch) => ch,
        Err(e) => {
            error!("Falha ao executar wormhole: {}", e);
            // Tratamento de erro...
        }
    };
    
    // O daemon mantém o processo ativo e transmite logs para o frontend
    // via Server-Sent Events (SSE)
}
```

### Recebimento de Arquivos

Para receber arquivos, o daemon executa:

```rust
// Executar: wormhole receive <código>
let mut child = Command::new("wormhole")
    .args(["receive", &wormhole_code])
    .stdout(Stdio::piped())
    .spawn()?;

// Captura a saída para monitorar progresso
let mut stdout = BufReader::new(child.stdout.take().unwrap());
let mut line = String::new();
while stdout.read_line(&mut line)? > 0 {
    println!("Wormhole: {}", line);
    line.clear();
}
```

---

## 🌐 Integração com IPFS

Após receber o arquivo, o daemon o fixa no nó IPFS local para garantir persistência e gerar o CID (Content Identifier).

### Adicionando Arquivo ao IPFS

```rust
async fn add_to_ipfs(file_path: &str) -> Result<String> {
    let client = Client::new();
    let url = "http://127.0.0.1:5001/api/v0/add";
    
    // Criar form multipart com o arquivo
    let form = multipart::Form::new()
        .file("file", file_path)?;
    
    let resp = client.post(url)
        .multipart(form)
        .send()
        .await?;
    
    let json: serde_json::Value = resp.json().await?;
    let cid = json["Hash"].as_str().unwrap().to_string();
    
    println!("✅ Arquivo adicionado ao IPFS: {}", cid);
    Ok(cid)
}
```

### Fixando no IPFS

```rust
async fn pin_ipfs(cid: &str) -> Result<()> {
    let client = Client::new();
    let url = format!("http://127.0.0.1:5001/api/v0/pin/add?arg={}", cid);
    
    let resp = client.post(&url).send().await?;
    
    if resp.status().is_success() {
        println!("✅ IPFS pin add: {}", cid);
        Ok(())
    } else {
        Err(anyhow!("Falha ao fixar no IPFS"))
    }
}
```

---

## 📡 API HTTP do Daemon

O daemon expõe endpoints REST para comunicação com a DApp:

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/wormhole/send` | POST | Inicia envio de arquivo via Wormhole |
| `/wormhole/receive` | POST | Inicia recebimento via código Wormhole |
| `/wormhole/logs` | GET | Stream SSE de logs em tempo real |
| `/status` | GET | Status do daemon e contratos ativos |

### Exemplo de Requisição

```bash
# Enviar arquivo
curl -X POST http://127.0.0.1:8088/wormhole/send \
  -H "Content-Type: application/json" \
  -d '{"filename": "documento.pdf"}'

# Receber arquivo
curl -X POST http://127.0.0.1:8088/wormhole/receive \
  -H "Content-Type: application/json" \
  -d '{"code": "7-guitarist-revenge"}'
```

---

## ⚙️ Configuração e Execução

### Pré-requisitos

- Rust 1.70+ instalado
- IPFS daemon rodando (`ipfs daemon`)
- Magic Wormhole CLI instalado (`pip install magic-wormhole`)
- Nó Substrate com smart contract implantado

### Executando o Daemon

```bash
cd provider_daemon
cargo build --release
./target/release/provider_daemon
```

O daemon iniciará na porta `8088` por padrão.

---

## 🔒 Segurança

O daemon implementa várias camadas de segurança:

- **🔐 Criptografia**: Wormhole usa SPAKE2 para troca segura de chaves
- **✅ Validação**: Verifica assinatura das transações blockchain
- **🛡️ Isolamento**: Arquivos são armazenados em diretórios isolados
- **📊 Auditoria**: Todos os eventos são registrados para análise posterior

---

## 📚 Recursos Relacionados

- 🏗️ [Arquitetura do Sistema](Architecture.md)
- 💻 [Smart Contract](Smart-Contract.md)
- 🌐 [Frontend DApp](Frontend-DApp.md)
- ⚙️ [Guia de Configuração](Setup-Guide.md)