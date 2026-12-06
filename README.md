# RAUDOR (`RDR`)
### A Trustless, Fixed-Supply Protocol for Verifiable Quantitative Research and Atomic On-Chain Royalties

**Author:** Ronan Vale  
**Version:** 1.0 (Genesis Release)  
**Date:** December 2026  
**Contact:** `raudorprotocol@proton.me`  
**Repository:** [github.com/RonanVale](https://github.com/RonanVale)  
**Philosophy:** *Real Value. Audited Code. Fixed Scarcity.*

---

## Abstract

The digital research and quantitative modeling industries have structural inefficiencies. High-value research requires substantial capital to develop, however authors of such research are often exploited by intermediaries of static file distribution systems. Many decentralized asset projects fail to create a genuine economy within their ecosystems and tend to develop inflationary models with opaque allocation of tokens to select individuals.

**Raudor (`RDR`)** resolves both failures through a minimalist, immutable protocol deployed on the Base network (Ethereum Layer-2). Built upon an absolute hard cap of **21,000,000 `RDR`**, Raudor establishes a non-custodial licensing and settlement layer where access to live quantitative models, macroeconomic early warning systems, and forensic equity research is verified directly on-chain. At settlement, **90.0%** of the funds are transferred directly to the creator’s wallet, **5.0%** are permanently burned to create utility-based scarcity, and the remaining **5.0%** are allocated to the protocol’s reserve to fund the protocol’s long-term infrastructure. By removing traditional venture backing and other intermediary structures, Raudor aligns intellectual scarcity with value creation.

---

## 1. The Structural Failure of Digital Knowledge Markets

Currently there are three major friction points preventing independent economists and financial analysts from monetizing their work to a professional standard:

1. **Intermediary Rent and Settlement Opacity:** Platforms charge exorbitant fees (15%–50%) to facilitate monetization, have control over the timing of payments, and censor content at will.
2. **Static File Distribution:** Once a static research report or model is distributed and leaked, there is effectively no ongoing economic moat left for the creator.
3. **Value Deficit of Web3 Assets:** Founders have total control over the monetary policy of most utility tokens. Unlimited supply of tokens, obscure fee structures, and distribution of tokens to founder wallets result in a system designed to enrich the founder at the expense of users of the utility token.

**Raudor** (*Real*, *Audit*, and *Or*) provides a solution to these issues, substituting a user’s trust in a centralized platform with deterministic execution of smart contracts.

---

## 2. Core Design Principles

Raudor's architecture adheres strictly to three non-negotiable axioms:

* **Real Value (*Proof-of-Utility*):** Demand for `RDR` is engineered to originate from real consumption of modular quantitative software, automated valuation engines, forensic financial diagnostics, and macroeconomic risk dashboards—not speculative marketing narratives.
* **Audited Code (*Trustless Immutability*):** Since the protocol is set up pseudonymously, confidence is determined by the inspectability of the code. Immutable constants for core settlement, supply limits, and fee ratios are set on deployment of the contract. There are no functions that can be used by an administrator to create more tokens, block accounts, alter fee ratios, or seize user balances.
* **Fixed Scarcity (*Or*):** Monetary supply is strictly capped at **21,000,000 `RDR`** at genesis and can only decrease over time through programmatic burning linked to actual protocol activity.

---

## 3. Protocol Architecture & Atomic Settlement Mechanics

Raudor is engineered for deployment on **Base Mainnet (Chain ID: `8453`)**, inheriting Ethereum's base-layer security while maintaining sub-cent transaction fees suitable for frequent global research licensing.

### 3.1 Atomic 90 / 5 / 5 Revenue Settlement

When a user purchases access to a research work or analysis on Raudor, payment and execution of the smart contract occur in the same transaction block with no intermediary involvement:

| Allocation Stream | Basis Points (`bps`) | Share (%) | On-Chain Destination & Function |
| :--- | :---: | :---: | :--- |
| **Creator Royalty** | `9,000 bps` | **90.0%** | Transferred instantaneously to the research author's wallet address |
| **Programmatic Burn** | `500 bps` | **5.0%** | Permanently destroyed via `ERC20Burnable`, reducing circulating and total supply forever |
| **Protocol Audit Reserve** | `500 bps` | **5.0%** | Routed to a transparent, immutable reserve dedicated exclusively to security audits, data pipelines, and open-source maintenance |
| **Total Settlement** | **`10,000 bps`** | **`100.0%`** | Verified deterministically on-chain per transaction |

### 3.2 Dynamic Token-Gated Access (`hasAccess`)

To prevent unauthorized sharing of static material, Raudor uses smart contracts to verify on-chain entitlement for each access request. Upon settlement, the smart contract writes an immutable cryptographic entitlement mapping the buyer's wallet address to the specific work identifier (`mapping(uint256 => mapping(address => bool))`).

Frontend applications and analytical interfaces query this on-chain state directly to unlock:

* Real-time macroeconomic data dashboards providing inputs to valuation and risk models.
* Valuation engines providing DCF and relative multiple models as well as earnings quality models like Beneish M-Score and Sloan Accrual.
* Scripts (in Python and SQL) used in creating recurring quarterly models.

---

## 4. Cryptoeconomics & Monetary Policy

### 4.1 Token Specification

| Parameter | Specification |
| :--- | :--- |
| **Token Name** | Raudor |
| **Ticker Symbol** | `RDR` |
| **Standard** | ERC-20 + ERC20Burnable (OpenZeppelin) |
| **Target Network** | Base Mainnet (Chain ID: `8453`) |
| **Maximum Genesis Supply** | `21,000,000 RDR` (18 Decimals) |
| **Inflation / Mint Function** | **0%** (Strictly Disabled / Non-Existent) |
| **Admin Fee Override** | **None** (Immutable Constants) |

### 4.2 Genesis Supply Distribution

To comply with fair-launch principles, genesis supply is divided transparently prior to being made available on the market:

| Allocation Category | Share (%) | Token Amount (`RDR`) | Lockup & Governance Mechanism |
| :--- | :---: | :---: | :--- |
| **Public Liquidity & Market Discovery** | **75%** | `15,750,000` | Deployed directly into transparent, permissionless DEX liquidity (single-sided or locked LP) for organic price discovery |
| **Quantitative Research & Ecosystem Grants** | **15%** | `3,150,000` | Time-locked treasury strictly reserved for curated external researchers, peer reviewers, and open-source tool contributors |
| **Genesis Peer-Review & Proof-of-Utility** | **5%** | `1,050,000` | Distributed organically to early beta testers, data auditors, and quantitative community reviewers (zero paid marketing) |
| **Core Builder Alignment** | **5%** | `1,050,000` | Strictly locked via on-chain vesting contract (**12-month cliff**, followed by **36-month linear release**) |
| **Total Genesis Supply** | **`100%`** | **`21,000,000`** | **Hard-capped permanently at deployment** |

### 4.3 Monetary Equilibrium & Usage-Driven Deflation

Raudor's long-term economic equilibrium is modeled using the classical **Equation of Exchange**:

$$
M \cdot V = P \cdot Q
$$

Where $M$ represents the circulating monetary base of `RDR`, $V$ denotes token velocity (turnover rate per period), $P$ is the average price level of licensed quantitative goods denominated in `RDR`, and $Q$ is the real output volume of research licenses and analytical subscriptions consumed on the network.

Normally, utility tokens of a payment network have low long-term value retention due to users immediately disposing of the tokens ($V$) once the transaction has completed. Raudor uses two features to alleviate this effect:

1. **Recurring Utility Retention:** User demand to access periodic updates to models, reports, and other analytical tools incentivizes users to retain tokens.
2. **Programmatic Supply Contraction:** An automatic, programmatic supply contraction reduces total token supply as utilization of the protocol increases. **5.0%** ($\beta = 0.05$) of the gross value of any settlement $V_{\text{gross}, i}$ is permanently burned and removed from supply:

$$
S_t = S_0 - \sum_{i=1}^{t} \beta \cdot V_{\text{gross}, i}
$$

Where $S_0 = 21{,}000{,}000$. As an illustrative benchmark, every **1,000,000 `RDR`** in cumulative research licensing volume permanently removes **50,000 `RDR`** from existence—contracting total supply by **0.2381%** to **20,950,000 `RDR`**. This mechanism is different from discretionary supply token burning often implemented by token founders.

### 4.4 Zero-Capital Organic Price Discovery

Raudor has adopted the approach used in the creation of Bitcoin, and does not provide preferential pricing or initial coin offerings to venture capital. No artificially structured market making is used either. Market price determination will be done through permissionless addition of single-sided liquidity on decentralized exchanges (e.g., Uniswap v3 on Base) with the liquidity locked. Under this model, market depth is bootstrapped organically by actual buyers acquiring `RDR` to unlock real analytical products—ensuring liquidity scales proportionally with genuine economic demand rather than short-term leverage.

---

## 5. Security Model & Threat Mitigation

| Threat Vector | Structural Mitigation in Raudor v2 |
| :--- | :--- |
| **Founder Rug Pull / Mint Exploit** | No `mint()` function exists in the compiled bytecode; maximum supply is fixed at constructor execution. |
| **Arbitrary Fee Manipulation** | Settlement ratios (`90% / 5% / 5%`) are declared as `immutable` / `constant` variables—unmodifiable by any wallet. |
| **Liquidity Withdrawal** | Genesis DEX liquidity positions are locked via verifiable on-chain time-lockers or permanently burned to `0x000...dEaD`. |
| **Reentrancy & Balance Exploits** | Built strictly on audited OpenZeppelin libraries following the *Checks-Effects-Interactions* (CEI) pattern and `ReentrancyGuard`. |
| **Opaque Code or Hidden Logic** | Full transparency is ensured with open-source smart contract code verified on BaseScan, along with public tokenomics scripts written in Python. |

---

## 6. Execution Roadmap

Raudor follows a disciplined, deliverable-driven rollout without arbitrary price milestones:

* **Phase I — Genesis Architecture & Documentation (Current):** Publication of `Litepaper v1.0`, open-source cryptoeconomic simulation scripts (Monte Carlo & velocity sensitivity models), and final specification of `Raudor.sol v2`.
* **Phase II — Immutable Mainnet Deployment:** Verification of `Raudor.sol v2` on **Base Mainnet**, deployment of the public English Web3 interface (`raudor-app`), and publication of the first two flagship quantitative modules:
  1. An equity analysis engine utilizing a Monte Carlo simulation and a football field chart to evaluate a target stock’s value, along with Beneish M-Score and Sloan Accrual to assess earnings quality.
  2. An Early Warning System to monitor risks in currency, credit, and debt markets.
* **Phase III — Zero-Capital Market Discovery & Peer Distribution:** Deployment of single-sided decentralized liquidity with locking of the liquidity provider’s tokens, along with the distribution of the 5% Peer-Review allocation to analysts on the network.
* **Phase IV — Curated Permissionless Registry:** Expansion of the protocol to independent quant researchers, validating analysis via a peer-review framework. This will allow Raudor to function as a global registry of financial analysis.

---

## 7. Legal Notice & Non-Solicitation Disclaimer

This Litepaper is published strictly for informational and technical documentation purposes. **`RDR` is designed solely as a non-custodial utility token for verifying digital licensing, executing automated creator royalties, and accessing quantitative analytical software on the Raudor protocol.**

No component of this document should be considered a recommendation or advertisement to participate in investment-related activities, including buying or selling securities. `RDR` carries no equity ownership, dividend rights, voting control over any legal entity, or expectation of profit derived from the efforts of others. Before participating in the protocol, users are advised to audit the smart contracts and analyze the legal and regulatory framework associated with their participation.
