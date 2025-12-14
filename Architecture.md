# System Architecture

The **Storage Market** system is built upon three main pillars that interact to provide a seamless decentralized storage experience.

## 🏗️ High-Level Overview

```mermaid
graph TD
    User[User / DApp] <-->|1. Create Proposal| Blockchain[Substrate Blockchain]
    User <-->|2. P2P Transfer (Wormhole)| Provider[Provider Daemon]
    Provider <-->|3. Pin Data| IPFS[IPFS Network]
    Provider -->|4. Confirm Storage| Blockchain
    Blockchain -->|5. Release Payment| Provider
```

## 🧩 Components

### 1. Smart Contract (On-chain)
*   **Technology**: Rust / ink!
*   **Role**: The "Trust Anchor". It holds funds in escrow, records agreements, and manages provider reputation.
*   **Location**: Deployed on a local Substrate node.

### 2. Provider Daemon (Off-chain)
*   **Technology**: Rust
*   **Role**: The "Worker". It listens for events on the blockchain, accepts deals, and executes the physical data transfer and storage.
*   **Key Feature**: Integrates with the `wormhole` CLI to receive files securely.

### 3. Storage DApp (Frontend)
*   **Technology**: React / TypeScript
*   **Role**: The "Interface". Allows users to upload files, view contracts, and initiate transfers.
*   **Key Feature**: Generates Wormhole codes and displays real-time logs from the backend.

## 🔄 Data Flow

1.  **Negotiation**: User proposes a deal on the DApp. The Smart Contract records it.
2.  **Acceptance**: The Provider Daemon detects the new proposal and accepts it on-chain.
3.  **Transfer**: The DApp generates a Wormhole code. The User sends the file. The Provider Daemon runs `wormhole receive` to download it.
4.  **Persistence**: The Provider Daemon adds the file to IPFS and gets a CID (Content Identifier).
5.  **Settlement**: The Provider Daemon submits the CID to the Smart Contract. The Contract verifies the proof and releases the payment.
