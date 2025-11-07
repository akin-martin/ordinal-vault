# OrdinalVault – Bitcoin-Native NFT Treasury & Liquidity Protocol

### Transforming Bitcoin-Secured NFTs into Productive Financial Instruments

---

## 🏗️ System Overview

**OrdinalVault** is a next-generation Bitcoin-native digital asset management protocol designed to bridge Bitcoin’s uncompromising security with the programmable power of DeFi.  
It enables users to **mint collateral-backed NFTs**, **fractionalize ownership**, **trade trustlessly**, and **earn automated yield** — all anchored on Bitcoin finality via the **Stacks blockchain**.

By leveraging **Stacks smart contracts**, OrdinalVault extends Bitcoin’s utility layer without compromising decentralization or immutability.

---

## ✨ Key Features

- **Collateral-Backed Minting** – Mint NFTs secured by STX collateral at a 150% minimum ratio.
- **Trustless Marketplace** – Peer-to-peer NFT trading with automated protocol fees.
- **Fractional Ownership** – Split NFTs into fungible shares for liquidity and collective ownership.
- **Staking & Yield** – Generate yield on staked NFTs through Bitcoin-secured reward mechanisms.
- **Decentralized Treasury** – Protocol fees and collateral remain transparently locked in smart contracts.
- **Immutable Metadata** – On-chain registry ensures verifiable and tamper-proof digital asset records.

---

## ⚙️ Contract Architecture

The system is built as a **modular Clarity smart contract** with well-defined registries, state maps, and secure function layers.

### Core Components

| Module | Purpose |
|--------|----------|
| **NFT Registry (`tokens`)** | Primary metadata store for NFTs including ownership, collateral, staking, and fractional details. |
| **Marketplace (`token-listings`)** | Handles NFT listing, price discovery, and trustless exchange. |
| **Fractional Ownership (`fractional-ownership`)** | Tracks NFT share distribution and transferability. |
| **Staking Rewards (`staking-rewards`)** | Manages yield accumulation, reward claims, and block-based reward calculations. |

### Core Constants

| Constant | Description |
|-----------|-------------|
| `min-collateral-ratio` | Minimum over-collateralization requirement (150%). |
| `protocol-fee` | 2.5% marketplace fee collected on sales. |
| `yield-rate` | 5% annualized yield rate distributed to stakers. |
| `total-staked` | Tracks total NFTs currently staked. |
| `total-supply` | Global NFT issuance counter. |

---

## 🔐 Security & Validation

OrdinalVault emphasizes **Bitcoin-inspired conservatism** and **robust error handling** through explicit assertions and protected state transitions.

### Security Mechanisms

- **Recipient & URI Validation** – Prevents invalid transfers and malformed metadata.
- **Overflow Protection** – Arithmetic operations use safe addition checks.
- **Ownership Verification** – Enforces strict owner-only transfer and stake operations.
- **Collateral Safeguarding** – Collateral is locked within the contract for every minted NFT.
- **Immutable Transaction Records** – All actions are verifiable and audit-friendly via Stacks’ on-chain history.

### Error Codes

| Code | Description |
|------|--------------|
| `u100` | Owner-only access violation |
| `u101` | Token ownership mismatch |
| `u102` | Insufficient balance or collateral |
| `u103` | Invalid token reference |
| `u104` | Listing not found |
| `u105` | Invalid or zero price |
| `u107` | NFT already staked |
| `u108` | NFT not currently staked |
| `u112` | Arithmetic overflow detected |

---

## 🔄 Core Functional Flows

### 1. **NFT Minting**

1. User calls `mint-nft(uri, collateral)`.
2. Contract validates URI and ensures collateral ≥ required threshold.
3. Collateral is locked, and a new NFT entry is created in `tokens`.
4. Global `total-supply` is incremented.

### 2. **Marketplace Listing & Purchase**

1. Owner lists NFT via `list-nft(token-id, price)`.
2. Another user calls `purchase-nft(token-id)` to buy.
3. Payment is split between seller and protocol treasury (fee deducted).
4. Ownership is transferred atomically.

### 3. **Fractional Ownership Transfer**

1. Shareholders can transfer partial NFT shares via `transfer-shares(token-id, recipient, amount)`.
2. The map `fractional-ownership` updates balances trustlessly.
3. Enables liquidity and co-ownership within a verifiable registry.

### 4. **Staking & Yield Claim**

1. NFT owners stake using `stake-nft(token-id)` to begin yield accrual.
2. Rewards accumulate each block via `calculate-rewards(token-id)`.
3. Users claim yield with `unstake-nft(token-id)` or internal claim calls.
4. Yield distribution follows on-chain accounting — no custodial intermediary.

---

## 🧩 Contract Interfaces

### Public Functions

- `mint-nft(uri, collateral)`
- `transfer-nft(token-id, recipient)`
- `list-nft(token-id, price)`
- `purchase-nft(token-id)`
- `transfer-shares(token-id, recipient, share-amount)`
- `stake-nft(token-id)`
- `unstake-nft(token-id)`

### Read-Only Queries

- `get-token-info(token-id)`
- `get-listing(token-id)`
- `get-fractional-shares(token-id, owner)`
- `get-staking-rewards(token-id)`
- `calculate-rewards(token-id)`

### Private Utilities

- `validate-uri(uri)`
- `validate-recipient(recipient)`
- `safe-add(a, b)`
- `claim-staking-rewards(token-id)`

---

## 🪙 Data Model Overview

```text
+------------------+         +---------------------+         +-------------------+
|     TOKENS       |         |   TOKEN-LISTINGS    |         | STAKING-REWARDS   |
|------------------|         |---------------------|         |-------------------|
| token-id         | <-----> | token-id            |         | token-id          |
| owner            |         | price               |         | accumulated-yield |
| uri              |         | seller              |         | last-claim        |
| collateral       |         | active              |         +-------------------+
| is-staked        |         +---------------------+
| fractional-shares|
+------------------+

        |
        v

+---------------------------+
| FRACTIONAL-OWNERSHIP      |
|---------------------------|
| token-id                  |
| owner                     |
| shares                    |
+---------------------------+
````

---

## 🧠 Design Philosophy

OrdinalVault’s design emphasizes:

- **Bitcoin finality** as the security foundation.
- **Minimal trust assumptions** — all interactions are verifiable on-chain.
- **Capital efficiency** — enabling liquidity without custodial risk.
- **DeFi composability** — can integrate seamlessly with other Stacks protocols.

---

## 🚀 Deployment & Integration

### Prerequisites

- [Stacks CLI](https://docs.stacks.co/docs/nodes-and-miners/command-line-interface)
- [Clarinet](https://docs.hiro.so/clarinet/getting-started) (for local testing and contract simulation)
- STX tokens for collateral and gas fees

### Deployment Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/ordinalvault/ordinalvault-protocol.git
   cd ordinalvault-protocol
   ```

2. Configure your Clarinet project.
3. Deploy contract to testnet:

   ```bash
   clarinet deploy --network testnet
   ```

4. Interact using Clarinet console or via connected dApp interface.

---

## 🧾 License

**MIT License**
Copyright © 2025
Developed with ❤️ by the OrdinalVault Protocol contributors.

---

## 🤝 Contributing

Contributions, audits, and peer reviews are highly encouraged.
Please open an issue or submit a PR following the [contribution guidelines](CONTRIBUTING.md).

---

### 📡 Built for the Bitcoin Layer

> "Programmable Bitcoin Security. Fractional Liquidity. Infinite Possibility."
