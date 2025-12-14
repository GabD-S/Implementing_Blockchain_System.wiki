# Setup Guide

Follow these steps to get the full system up and running on your local machine.

## 📋 Prerequisites

*   **Rust & Cargo**: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
*   **Node.js & NPM**: `sudo apt install nodejs npm`
*   **IPFS**: [Install IPFS Desktop or CLI](https://docs.ipfs.tech/install/)
*   **Magic Wormhole**: `sudo apt install magic-wormhole` or download the binary.

## 🚀 Step-by-Step Installation

### 1. Start the Blockchain Node
Navigate to the substrate node directory and start the chain in dev mode.
```bash
./substrate-contracts-node-linux/substrate-contracts-node --dev --tmp
```

### 2. Deploy the Smart Contract
Compile and instantiate the contract.
```bash
cd storage_market
cargo contract build
cargo contract instantiate --constructor new --suri //Alice --salt $(date +%s)
```
*Note the contract address output by this command.*

### 3. Start IPFS
Initialize and start the IPFS daemon.
```bash
ipfs init
ipfs daemon
```

### 4. Run the Provider Daemon
The daemon needs to know the contract address (configure it in the source or pass as arg if implemented).
```bash
cd provider_daemon
cargo run --release
```

### 5. Launch the DApp
Install dependencies and start the development server.
```bash
cd storage-dapp
npm install
npm run dev
```
Access the app at `http://localhost:1234`.

## 🧪 Testing the Flow

1.  Open the DApp in your browser.
2.  Select a file to upload.
3.  Click "Send".
4.  Watch the logs! You should see the Wormhole code generated.
5.  Open a new terminal and run `wormhole receive <code-from-dapp>` to simulate a receiver (or let the daemon handle it if configured for auto-receive).
