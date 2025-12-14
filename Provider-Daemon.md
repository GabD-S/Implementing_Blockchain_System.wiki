# Provider Daemon (Rust)

The **Provider Daemon** is an autonomous agent that runs on the provider's machine. It bridges the gap between the blockchain (digital agreements) and the physical world (disk storage).

## 🤖 How It Works

The daemon performs a continuous loop:
1.  **Listens** for `DealCreated` events on the blockchain.
2.  **Evaluates** the deal (size, price, duration).
3.  **Accepts** the deal if it meets criteria.
4.  **Waits** for the file transfer via Magic Wormhole.
5.  **Pins** the file to the local IPFS node.
6.  **Confirms** the storage on-chain to unlock payment.

## 🔌 Magic Wormhole Integration

The daemon exposes an HTTP server to coordinate with the frontend and executes the `wormhole` CLI directly.

### Code Snippet: Executing Wormhole

The daemon uses Rust's `std::process::Command` to run the wormhole binary and stream the output.

```rust
// provider_daemon/src/main.rs

// Rota: /wormhole/send { filename }
if method == "POST" && url == "/wormhole/send" {
    // ... parsing request ...

    // 1) Executar wormhole send <filename> e ler stdout em tempo real
    let mut child = match Command::new("wormhole")
        .args(["send", &parsed.filename])
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn() {
        Ok(ch) => ch,
        Err(e) => {
            // Error handling
        }
    };
    
    // The daemon keeps the process alive and streams logs to the frontend
}
```

## 📡 IPFS Integration

Once the file is received, the daemon pins it to the local IPFS node to ensure persistence.

```rust
async fn pin_ipfs(cid: &str) -> Result<()> {
    let client = Client::new();
    let url = format!("http://127.0.0.1:5001/api/v0/pin/add?arg={}", cid);
    let resp = client.post(&url).send().await?;
    if resp.status().is_success() {
        println!("✅ IPFS pin add: {}", cid);
    }
    Ok(())
}
```
