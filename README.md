# Wesley (Lello) Tereciani

Independent Web3 developer building public, Testnet-focused projects across the Stellar/Soroban and EVM ecosystems.

My repositories combine smart contracts with React frontends and TypeScript/Node.js services. They include a Stellar explorer, a Stellar invoice and payment-verification application, Soroban attestation and token studies, and RWA and supply-chain prototypes.

This profile contains independent projects, study projects, Testnet experiments, and production-oriented prototypes. It does not claim client work, freelance engagements, users at scale, external audits, or commercial production usage unless explicitly documented.

## Engineering practices

- Specification-Driven Development: define scope, architecture, security boundaries, test scenarios, and explicit non-goals before implementation when the project requires it.
- Unit, negative, and integration testing across application and blockchain-related flows.
- Browser and end-to-end testing with Playwright where applicable.
- CI-based validation with GitHub Actions where configured.
- Security-oriented review of authorization, validation, state transitions, secrets, reentrancy, and operational limits.
- Fuzzing or invariant testing only where the specific repository contains and documents those tests.

## Technical focus / verified stack

The technologies below are evidenced by code, dependency manifests, or documentation in my public repositories:

- **Smart contracts:** Solidity and Foundry; Rust and Soroban; SEP-41-oriented token patterns in `braza`
- **Frontend:** React across `Projeto-Stellar-explorer`, `Projeto-EAS-Soroban`, `stellar-invoice`, and `RWAImob`; Next.js in `projeto-integrador-OptmismWeb3`; Vite in `Projeto-Stellar-explorer` and `Projeto-EAS-Soroban`; wagmi and Tailwind CSS in `RWAImob`
- **Stellar integration:** `@stellar/stellar-sdk` in `stellar-invoice`, `Projeto-Stellar-explorer`, and `Projeto-EAS-Soroban`; Horizon integration in `Projeto-Stellar-explorer` and `stellar-invoice`
- **EVM integration:** ethers.js and viem in `projeto-integrador-OptmismWeb3` and `RWAImob`; Hardhat Ignition deployment in `projeto-integrador-OptmismWeb3`; Optimism Standard Bridge interaction in `projeto-integrador-OptmismWeb3`
- **Libraries and standards:** OpenZeppelin components in `Kaleido`, `RWAImob`, and `PharmaChain`; ERC-20, ERC-1155, and EIP-2612 patterns; SEP-41 in `braza`
- **Backend and tooling:** Node.js and TypeScript services; SQLite persistence; Playwright end-to-end tests; GitHub Actions CI

## Featured work

### Optimism / EVM

**[projeto-integrador-OptmismWeb3](https://github.com/LelloTereciani/projeto-integrador-OptmismWeb3)** — `TypeScript · Solidity · Next.js · Hardhat`

International payment orchestrator for SMEs with demonstrative settlement on Optimism (OP Sepolia). Implements a full B2B payment flow: fixed-rate BRL/MockUSD quote, commercial approval, optional ETH deposit via the OP Stack Standard Bridge from Ethereum Sepolia, and four-step on-chain settlement (`createPayment` → `approvePayment` → `MockUSD.approve` → `settlePayment`). Contracts verified on Sourcify and imported into Blockscout. 155 unit and integration tests passing; 5 Playwright browser tests with wallet, RPC, and API mocks. Documents architectural paths for EIP-2612 Permit and ERC-4337 Account Abstraction for production evolution.

---

**[RWAImob](https://github.com/LelloTereciani/RWAImob)** — `TypeScript · Solidity · Foundry · React · wagmi`

Decentralized platform prototype for tokenization and trading of real-world real-estate assets (RWA). Uses OpenZeppelin contracts, Foundry for testing and deployment, and wagmi for wallet integration.

---

**[PharmaChain](https://github.com/LelloTereciani/PharmaChain)** — `Solidity · Foundry`

Smart contract for pharmaceutical supply-chain traceability using the ERC-1155 multi-token standard. Built and tested with Foundry.

---

**[Kaleido](https://github.com/LelloTereciani/Kaleido)** — `JavaScript · Solidity · Hardhat`

EVM smart contract study using Hardhat and OpenZeppelin. Explores token patterns and contract composition on a local development chain.

---

### Stellar / Soroban

**[Projeto-Stellar-explorer](https://github.com/LelloTereciani/Projeto-Stellar-explorer)** — `JavaScript · TypeScript · React · Vite · @stellar/stellar-sdk`

Interactive Stellar blockchain explorer with Soroban support. Integrates Horizon for transaction and account data. The most-starred repository on this profile.

---

**[stellar-invoice](https://github.com/LelloTereciani/stellar-invoice)** — `TypeScript · Rust · Soroban · React · @stellar/stellar-sdk`

Stellar invoice and payment-verification application. Combines a React frontend with Soroban smart contracts and Horizon integration for on-chain payment confirmation. Topics: `blockchain`, `payments`, `smart-contracts`, `stellar`, `testnet`.

---

**[Projeto-EAS-Soroban](https://github.com/LelloTereciani/Projeto-EAS-Soroban)** — `TypeScript · Rust · Soroban · React · Vite`

Ethereum Attestation Service (EAS) concept implemented on the Stellar/Soroban blockchain. Studies on-chain attestation patterns in a Rust smart contract exposed via a React/Vite frontend.

---

**[braza](https://github.com/LelloTereciani/braza)** — `Rust · Soroban`

SEP-41 token for Stellar/Soroban with advanced governance, intelligent taxation, and decentralized economy features. Implements SEP-41-oriented token patterns and DeFi primitives on Soroban.

---

### Infrastructure

**[vps-monitor](https://github.com/LelloTereciani/vps-monitor)** — `HTML · Python · Docker`

Lightweight, modern system monitor for Linux servers (VPS). Topics: `docker`, `infrastructure`, `monitoring`, `python`.

---

*Last updated: October 2026.*
