# Smart Contract (Rust/ink!)

The core logic of the marketplace resides in the Smart Contract, written in **Rust** using the **ink!** framework for Substrate.

## 🛡️ Key Responsibilities

*   **Deal Management**: Storing the state of every storage agreement (Proposed, Accepted, Active, Completed).
*   **Escrow**: Holding the buyer's payment until the provider proves they have stored the data.
*   **Reputation System**: Tracking the performance of providers to help buyers make informed decisions.

## 💻 Code Structure

The contract is organized into modules for better maintainability:

```rust
#[ink::contract]
mod storage_market {
    use ink::storage::Mapping;

    #[ink(storage)]
    pub struct StorageMarket {
        // Stores all deals by ID
        deals: Mapping<u32, Deal>,
        // Maps provider address to their reputation score
        reputation: Mapping<AccountId, u32>,
        // ...
    }

    impl StorageMarket {
        #[ink(constructor)]
        pub fn new() -> Self {
            // Initialization logic
        }

        #[ink(message)]
        pub fn create_proposal(&mut self, duration: u64, size: u64) -> Result<()> {
            // Logic to create a new storage proposal
        }

        #[ink(message)]
        pub fn accept_deal(&mut self, deal_id: u32) -> Result<()> {
            // Logic for a provider to accept a deal
        }
    }
}
```

## 🔐 Security Features

*   **Checks-Effects-Interactions**: The contract follows best practices to prevent re-entrancy attacks.
*   **Ownership Controls**: Only the assigned provider can update the status of a deal.
*   **Timeouts**: Deals have expiration times to prevent funds from being locked indefinitely.
