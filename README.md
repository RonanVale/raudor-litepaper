# RAUDOR PROTOCOL (RDR)
### Verifiable Quantitative Research & Atomic Licensing Infrastructure

> **Real Value. Audited Code. Fixed Scarcity.**  
> **Version:** 1.1 | **Network:** Base (EVM Layer-2) | **Status:** Live on Base Sepolia Testnet

---

## 1. Executive Summary

Value extraction from quantitative research, macroeconomic models, equity valuation systems, and curated economic datasets is typically very high. Despite this, independent researchers lack decentralized, unmediated channels to monetize their work. Legacy publication platforms take high fees and delay settlement, while conventional paywalls require centralized custody of funds and user identities.

**Raudor (`RDR`)** is an immutable, non-custodial research registry and licensing protocol deployed on **Base**. To address these challenges, Raudor combines an atomic **90 / 5 / 5** on-chain settlement engine with **cryptographic off-chain True Token-Gating (EIP-191)**—allowing quantitative researchers worldwide to license, track, and record ownership of their work on-chain while protecting intellectual property by keeping the underlying URLs of each work strictly private.

---

## 2. Core Protocol Architecture

### 2.1 Immutable On-Chain Registry (`Raudor.sol`)
Raudor is engineered around strict minimalism and zero administrative privilege:
- **Zero-Admin Immutability:** No `owner`, no `pause()`, no upgrade proxy, and no arbitrary fee-modification functions. Protocol rules cannot be altered post-deployment.
- **Fixed Hard Cap (Zero Mint):** Exactly **`21,000,000 RDR`** (18 decimals) are minted once at genesis. The contract contains no `mint()` function, permanently preventing supply inflation.
- **On-Chain Entitlements:** Every registered module (`works[workId]`) and buyer license (`hasAccess[workId][wallet]`) is recorded permanently on-chain, providing an auditable, tamper-proof ownership ledger.

### 2.2 Atomic 90 / 5 / 5 Settlement Engine
Every license purchase executes in a single atomic transaction via `purchaseAccess(uint256 _workId)`:

| Allocation | Share | Mechanism | Economic Role |
| :--- | :---: | :--- | :--- |
| **Researcher / Creator** | **90%** | Instant direct transfer | High-margin, immediate revenue settlement without intermediaries |
| **Deflationary Auto-Burn** | **5%** | Permanent ERC-20 burn (`totalBurned`) | Continuously contracts circulating supply proportional to protocol usage |
| **Protocol Reserve** | **5%** | Sent to immutable `PROTOCOL_RESERVE` | Sustains long-term infrastructure, security audits, and ecosystem grants |

### 2.3 True Token-Gating Architecture (EIP-191 Verification)
Public blockchains are transparent by default; storing a raw Google Drive, GitHub, or dashboard URL in `metadataURI` would expose paid research to anyone reading BaseScan. Raudor v1.1 resolves this via a three-layer cryptographic gatekeeper:

1. **Opaque On-Chain Pointer:** Private modules are registered on-chain with a standardized placeholder URI (`raudor-gate://protected`), keeping the actual file destination completely absent from blockchain state.
2. **Gasless EIP-191 Signature Challenge:** To unlock a module, the user's wallet signs a structured, time-stamped message containing the contract address, Chain ID, `workId`, wallet address, and Unix timestamp. This signature requires **0 gas** and is valid for **5 minutes** to prevent replay attacks.
3. **Stateless On-Chain Verification Gate:** The serverless verification endpoint (`raudor-gate`) recovers the signer address via `ethers.verifyMessage`, queries the Base RPC live to verify `hasAccess(workId, signer) == true` (or creator status), and releases the encrypted environment-vault asset URL only upon cryptographic proof.

~~~text
[Wallet] --(1. Sign EIP-191 Challenge, 0 Gas)--> [Raudor Gatekeeper API]
                                                        |
                                      (2. Verify Signature & 5m Expiry)
                                                        |
                                      (3. Read hasAccess() on Base RPC)
                                                        |
[Protected Research Asset] <--(4. Release Vault URL if Licensed)--+
~~~

---

## 3. Tokenomics & Genesis Allocation

### 3.1 Supply Parameters
- **Token Name / Symbol:** Raudor (`RDR`)
- **Standard:** ERC-20 (`ERC20Burnable`)
- **Initial & Maximum Supply:** `21,000,000 RDR`
- **Decimals:** `18` (supporting micro-unit pricing down to `10⁻¹⁸ RDR`)
- **Supply Trajectory:** Strictly deflationary via the 5% settlement auto-burn.

### 3.2 Mainnet Genesis Distribution
To eliminate single-wallet concentration and ensure deep market liquidity from day one, the entire `21,000,000 RDR` genesis supply is partitioned immediately upon Mainnet deployment so that the deployer wallet holds **`0 RDR`**:

| Allocation Bucket | Share | Amount (`RDR`) | Lock / Release Policy | Purpose |
| :--- | :---: | :---: | :--- | :--- |
| **DEX Market Liquidity** | **35%** | `7,350,000` | Locked / permanent liquidity position on Base DEX (Uniswap v3) | Deep two-way / single-sided liquidity to keep slippage low for buyers |
| **Genesis Researcher Grants** | **35%** | `7,350,000` | Released progressively via public *Proof-of-Research* milestones | Incentivizes early independent quants, peer reviewers, and cohort testers |
| **Ecosystem Treasury** | **20%** | `4,200,000` | Transparent public treasury wallet (receives ongoing 5% Reserve) | Infrastructure, external audits, API gateways, and scaling reserves |
| **Founder & Anchor Researcher** | **10%** | `2,100,000` | **0% at launch**; 6-month cliff + 24-month linear vesting (`VestingWallet`) | Long-term alignment; cryptographically verifiable anti-dump commitment |
| **Total Fixed Supply** | **100%** | **`21,000,000`** | **Hard Cap (Zero Mint)** | — |

### 3.3 Monetary Dynamics & Liquidity Resilience
A fixed, deflationary supply raises two valid economic questions: *unit scarcity* and *token velocity*. Raudor addresses both structurally:
- **Infinite Practical Divisibility:** Because `RDR` uses 18 decimal places, contraction in circulating supply never causes transaction gridlock. Researchers simply adjust nominal `RDR` license prices downward as unit purchasing power appreciates, maintaining stable real-world pricing.
- **Liquidity-First Allocation:** Dedicating **35%** of total supply to DEX liquidity—while keeping founder allocation conservative at **10% vested**—minimizes execution slippage and prevents artificial liquidity crunches.
- **Velocity Mitigation Path:** Beyond the 5% burn sink, future protocol modules introduce **Hold-to-Access** thresholds (for recurring dataset updates) and **Peer-Review Staking**, giving researchers and institutional users direct utility reasons to hold `RDR` rather than treating it solely as a pass-through payment medium.

---

## 4. Verified Live Infrastructure (Testnet)

All core protocol layers are deployed, verified, and publicly auditable on **Base Sepolia Testnet (`Chain ID: 84532`)**:

- **Verified Smart Contract:** [`0xbBd90914ce3059A00495f56Ec1914082eA3754ad`](https://sepolia.basescan.org/address/0xbBd90914ce3059A00495f56Ec1914082eA3754ad)
- **Live Protocol dApp:** [`https://ronanvale.github.io/raudor-app/`](https://ronanvale.github.io/raudor-app/)
- **True Token-Gating Endpoint:** `https://raudor-gate.vercel.app/api/unlock`
- **Open-Source Repositories:**
  - Smart Contracts: [`github.com/RonanVale/raudor-contracts`](https://github.com/RonanVale/raudor-contracts)
  - Web Interface: [`github.com/RonanVale/raudor-app`](https://github.com/RonanVale/raudor-app)
  - Protocol Litepaper: [`github.com/RonanVale/raudor-litepaper`](https://github.com/RonanVale/raudor-litepaper)

---

## 5. Phased Roadmap

### Phase 1 — Core Protocol & Cryptographic Gating *(Completed — Base Sepolia)*
- [x] Deploy and verify immutable `Raudor.sol` (21M hard cap, atomic 90/5/5 split, auto-burn).
- [x] Launch static, zero-custody web dApp (`raudor-app`) with live on-chain telemetry.
- [x] Deploy serverless EIP-191 **True Token-Gating** vault (`raudor-gate`) and verify private module isolation on BaseScan.

### Phase 2 — Base Mainnet Genesis & Anchor Catalog *(Next)*
- [ ] Deploy immutable `VestingWallet` (OpenZeppelin) for the 10% Founder allocation (6m cliff / 24m linear).
- [ ] Deploy `Raudor.sol` on **Base Mainnet (`Chain ID: 8453`)** and publish the transparent Genesis Wallet Registry.
- [ ] Seed Base DEX liquidity pool and launch initial anchor quantitative research modules (Macroeconomic EWS, Equity Valuation & Monte Carlo Engines).
- [ ] Onboard the first Genesis Cohort of independent quantitative researchers via the 35% Grant pool.

### Phase 3 — Global Decentralized Research Network *(Long-Term Evolution)*
- [ ] **Peer-Review & Curation Staking (*Proof-of-Research*):** Enable independent researchers to stake `RDR` to audit methodologies, code reproducibility, and datasets in exchange for protocol reserve incentives.
- [ ] **Hold-to-Access & Subscription Gates:** Extend the EIP-191 gatekeeper to support balance-gated live dashboards and rolling macroeconomic data feeds.
- [ ] **Optional Sovereign Chain Migration:** If network scale and micro-transaction volume warrant dedicated blockspace, `RDR`'s built-in `ERC20Burnable` standard supports a clean, supply-preserving **1:1 burn-and-mint migration** to a sovereign **Raudor AppChain (L2/L3)** or independent Layer-1 network with `RDR` as native gas.

---

## 6. Transparency & Risk Disclosure

Raudor is an open-source, experimental software protocol. `RDR` is designed strictly as a functional utility token for quantitative research licensing and access verification—not as an investment contract, equity share, or promise of financial return. Smart contracts are immutable once deployed; users should independently verify contract source code on BaseScan before interacting with the protocol.

---

*Maintained by **Ronan Vale** — Independent Quantitative Research & Protocol Engineering.*
