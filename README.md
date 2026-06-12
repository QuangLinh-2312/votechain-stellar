# VoteChain — Decentralized Voting on Stellar

## Problem
Community decisions (student council, DAO governance, club votes) lack transparency and are easy to manipulate.

## Solution
A decentralized voting dApp where anyone can create proposals and cast tamper-proof on-chain votes using Stellar's Soroban smart contracts.

## Why Stellar
Stellar's Soroban contracts cost ~$0.000003/tx and finalize in ~5 seconds — making on-chain voting practical for everyday use, unlike Ethereum where gas fees make voting inaccessible.

## Target User
Students, university clubs, and small communities that need transparent voting.

## Live Demo
- Network: Stellar Testnet

- **Contract ID**: `CB5M4NRQJM5EECBCFRMD6VNKEAKGZFSTJX3M2YHFUGMUYL7KP6GA25MG`
- **Transaction**: https://stellar.expert/explorer/testnet/tx/96b97a6f6e866757b5c5d50181693bc09e684bd0bcd4740f63ad7ccaf76650e0
- **Account**: https://stellar.expert/explorer/testnet/account/GARZ46KCMXACNBGSJCZSOFHFNWCXODTSODY24SO3FJDC34BLHRRJO3PC

## How to Run

1. Clone this repo:
   ```bash
   git clone https://github.com/QuangLinh-2312/votechain-stellar.git
   cd votechain-stellar
   ```

2. Install tools:
   ```bash
   # Install Rust
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup target add wasm32-unknown-unknown

   # Install Stellar CLI
   winget install --id Stellar.StellarCLI   # Windows
   # OR: cargo install --locked stellar-cli
   ```

3. Build the contract:
   ```bash
   cd contracts/voting-dapp
   cargo build --target wasm32-unknown-unknown --release
   cargo test
   ```

4. Deploy to Testnet:
   ```bash
   stellar keys generate student --network testnet --fund
   stellar network add testnet \
     --rpc-url https://soroban-testnet.stellar.org \
     --network-passphrase "Test SDF Network ; September 2015"
   stellar contract deploy \
     --wasm target/wasm32-unknown-unknown/release/voting_dapp.wasm \
     --source-account student \
     --network testnet
   ```

5. Open the frontend:
   ```bash
   cd frontend
   npx serve .
   # Open http://localhost:3000 with Freighter wallet installed
   ```

## Contract Functions

| Function | Description |
|----------|-------------|
| `initialize(admin)` | Set up the contract admin |
| `create_proposal(creator, title)` | Create a new proposal |
| `vote(voter, proposal_id, approve)` | Cast YES/NO vote (one per address) |
| `get_proposal(id)` | Read proposal state |
| `count()` | Total number of proposals |
| `close_proposal(proposal_id)` | Admin-only: close a proposal |

## Tech Stack
- **Smart Contract**: Rust / Soroban SDK v22
- **Frontend**: HTML / JavaScript / @stellar/stellar-sdk v13
- **Wallet**: Freighter browser extension
- **Network**: Stellar Testnet

## Team
- Quang Linh | [@QuangLinh-2312] | [luuvanlam.8525@gmail.com] | [University + Year]