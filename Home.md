# Welcome to the Storage Market Wiki

**Storage Market** is a decentralized storage system that combines the power of **Blockchain (Substrate/ink!)**, **IPFS**, and **Magic Wormhole** to create a secure, peer-to-peer marketplace for educational content distribution.

## 🌟 Key Advantages

*   **Digital Sovereignty**: Data is stored and transferred directly between peers, eliminating reliance on centralized servers located in foreign jurisdictions.
*   **Economic Autonomy**: An open marketplace where anyone can monetize their storage capacity, and prices are determined by supply and demand.
*   **Security & Privacy**: Transfers are encrypted end-to-end using Magic Wormhole. Data persistence is handled by IPFS with content-addressing, ensuring integrity.
*   **Cost Efficiency**: By removing intermediaries, storage costs can be significantly lower than traditional cloud providers.

## 🦄 What Makes This Project Unique?

Unlike typical decentralized storage solutions that rely solely on IPFS or complex blockchain storage proofs, **Storage Market** introduces a **Hybrid On-chain/Off-chain Architecture**:

1.  **Smart Contracts** handle the business logic (agreements, payments, reputation) on the blockchain.
2.  **Provider Daemons** act as autonomous agents off-chain, listening to the blockchain and orchestrating physical storage.
3.  **Magic Wormhole** is used for the *transport layer*, ensuring that data transfer is ephemeral, secure, and P2P, while IPFS handles the *persistence layer*.

This separation of concerns allows the system to be scalable (heavy data doesn't clog the blockchain) and user-friendly (simple transfer codes).

## 📚 Documentation Sections

*   [Architecture](Architecture) - High-level overview of the system components.
*   [Smart Contract](Smart-Contract) - Deep dive into the Rust/ink! logic on Substrate.
*   [Provider Daemon](Provider-Daemon) - How the autonomous agent works.
*   [Frontend DApp](Frontend-DApp) - The user interface for the marketplace.
*   [Setup Guide](Setup-Guide) - Step-by-step instructions to run the project.
