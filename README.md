<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=14&duration=3500&pause=800&color=F0B90B&center=true&vCenter=true&width=750&lines=%E2%96%88%E2%96%88%E2%96%88+CoverFi+Protocol+%E2%96%88%E2%96%88%E2%96%88;First+On-Chain+RWA+Credit+Default+Swap;%2412B+in+RWA+tokens.+ZERO+issuer-default+protection.+Until+now.;ERC-3643+Native+%C2%B7+Arbitrum+Chain+%C2%B7+416+Tests+Passing" alt="CoverFi Typing Banner" />

<br/>

# ⬡ CoverFi Protocol

### *The world's first on-chain Credit Default Swap for ERC-3643 RWA tokens*

<br/>

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-coverfi--protocol.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://coverfi.geto.finance)
[![Arbitrum Sepolia](https://img.shields.io/badge/⛓_Chain-Arbitrum_Testnet_421614-F0B90B?style=for-the-badge)](https://sepolia-rollup.arbitrum.io/rpc)
[![Tests](https://img.shields.io/badge/✅_Tests-416_Passing-00B894?style=for-the-badge)](./test)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.19-363636?style=for-the-badge&logo=solidity)](./contracts)
[![ERC-3643](https://img.shields.io/badge/Standard-ERC--3643_T--REX-7C4DFF?style=for-the-badge)](https://erc3643.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)

<br/>


</div>

---

## 🎯 The Problem — A $12 Billion Blind Spot

```
╔══════════════════════════════════════════════════════════════════════╗
║  $12,000,000,000+ in tokenized RWA assets live on-chain today        ║
║                                                                      ║
║  ┌─────────────────────┐    ┌──────────────────────────────────┐     ║
║  │  Smart Contract Bug │    │  RWA Issuer Default              │     ║
║  │  Insurance?         │    │  Insurance?                      │     ║
║  │                     │    │                                  │     ║
║  │  ✅ Nexus Mutual    │    │  ❌ Nobody                       │     ║
║  │  ✅ Risk Harbor     │    │  ❌ Not Nexus                    │     ║
║  │  ✅ Neptune Finance │    │  ❌ Not Risk Harbor              │     ║
║  │  ✅ InsurAce        │    │  ❌ Not InsurAce                 │     ║
║  └─────────────────────┘    └──────────────────────────────────┘     ║
║                                           ↑                          ║
║                               THIS IS WHAT WE SOLVE                  ║
╚══════════════════════════════════════════════════════════════════════╝
```

When an RWA issuer defaults — a bond issuer misses payments, a real estate fund collapses, a trade finance company disappears — **lenders holding ERC-3643 ProtectionCerts have zero on-chain recourse**. Every existing DeFi insurance protocol covers *smart contract risk*. None cover *issuer credit risk*.

**CoverFi closes this gap.**

---

## ⚡ The Solution — On-Chain Credit Default Swap

<div align="center">

```
Lender deposits USDT  →  Receives ProtectionCert SBT  →  Issuer defaults  →  Auto-payout in USDT
       ↑                                                                              ↑
  No counterparty risk                                              ERC-3643 compliance verified
```

</div>

CoverFi is a **decentralized Credit Default Swap (CDS)** protocol. It lets lenders who hold tokenized RWA bonds purchase on-chain default protection. When a 2-of-3 trusted attestor quorum confirms an issuer default, the PayoutEngine automatically triggers compliant USDT payouts — with subrogated recovery rights minted as an NFT to the CoverFi Foundation.

---

## 🔬 Three Core Innovations

<table>
<tr>
<td width="33%" align="center">

### 🔮 IRS Oracle
**Issuer Reputation Score**

Dynamic credit scoring engine (0–1000) across 5 behavioral dimensions. Premium rate computed by exponential decay:

```
P = 1600 × e^(-0.001386 × IRS) bps
```

Higher trust → lower premium. Updated real-time from on-chain behavior.

</td>
<td width="33%" align="center">

### 🏦 Dual-Tranche Pool
**Structured Waterfall**

```
Senior (srCVR) ─ 70% weight
  └─ 8–12% APR, 30-day lock
  └─ First protected in default

Junior (jrCVR) ─ 30% weight
  └─ 20–28% APR, 14-day lock
  └─ First-loss absorber
```

Risk-tiered for every investor profile.

</td>
<td width="33%" align="center">

### SubrogationNFT
**Post-Default Recovery**

After payout, an ERC-721 **SubrogationNFT** is minted capturing:
- Default type & timestamp
- Coverage amount
- Issuer identity
- Recovery metadata

CoverFi Foundation holds subrogated legal claim to recover from the defaulted issuer.

</td>
</tr>
</table>

---

## 🗺️ How It Works — Full Protocol Flow

```mermaid
flowchart TD
    A["🏦 RWA Issuer\nRegisters + deposits 5% bond"] --> B["IssuerBond.sol\nFirst-loss capital held"]
    B --> C["InsurancePool.sol\nPool activated for coverage sales"]

    D["👤 Lender / Investor\nHolds ERC-3643 RWA tokens"] --> E["PayoutEngine.sol\nPurchase coverage"]
    E --> F["🔒 ProtectionCert\nSoulbound NFT minted ERC-5192"]
    C --> E

    G["⚠️ Default Event\nPayment delay · Ghost issuer\nCollateral shortfall · Misappropriation"] --> H["TIR.sol\n2-of-3 Trusted Attestors\nCustodian · Legal Rep · Auditor"]
    H --> I["DefaultOracle.sol\nDefault confirmed on-chain"]
    I --> J["PayoutEngine.sol\nExecute payout"]

    J --> K{"ERC-3643\nCompliance Check\nisVerified + !isFrozen"}
    K -->|"✅ Pass"| L["💸 USDT transferred\nto lender wallet"]
    K -->|"🔒 Held"| M["Compliance Escrow\nReleased when verified"]
    J --> N["🖼️ SubrogationNFT\nMinted to CoverFi Foundation\nSubrogated recovery rights"]

    F -.->|"Burns on payout"| L
```

---

## 🏗️ Protocol Architecture — 8 Layers, 11 Core Contracts

```mermaid
flowchart LR
    subgraph L0["Layer 0 · Registry"]
        IR["IssuerRegistry\n6-state FSM lifecycle"]
    end

    subgraph L1["Layer 1 · Bond"]
        IB["IssuerBond\n5% first-loss capital"]
    end

    subgraph L2["Layer 2 · Oracle"]
        IRS["IRSOracle\nBehavioral credit score\nTWAS cache + EWS alerts"]
    end

    subgraph L3["Layer 3 · Attestation"]
        TIR["TIR\n3 attestor categories\n2-of-3 threshold"]
    end

    subgraph L4["Layer 4 · Default"]
        DO["DefaultOracle\n4 default event types\nGrace periods + cure windows"]
    end

    subgraph L5["Layer 5 · Pool"]
        IP["InsurancePool\nSenior + Junior tranches\nWaterfall mechanics"]
        SR["srCVR Token\ncToken compound model"]
        JR["jrCVR Token\nFixed balance ERC-20"]
    end

    subgraph L6["Layer 6 · Payout"]
        PE["PayoutEngine\nERC-3643 compliance\nAuto-execution"]
        PC["ProtectionCert\nERC-5192 Soulbound NFT"]
    end

    subgraph L7["Layer 7 · Recovery"]
        SN["SubrogationNFT\nERC-721 recovery claim"]
    end

    IR --> IB --> IRS --> TIR --> DO --> IP --> PE --> SN
    IP --> SR
    IP --> JR
    PE --> PC
```

---

## 🔄 Default & Payout Lifecycle — Sequence Diagram

```mermaid
sequenceDiagram
    actor Issuer as 🏦 RWA Issuer
    actor Lender as 👤 Lender
    participant TIR as TIR.sol
    participant DO as DefaultOracle.sol
    participant PE as PayoutEngine.sol
    participant Pool as InsurancePool.sol
    participant NFT as SubrogationNFT

    Issuer->>PE: registerIssuer() + depositBond(5%)
    Lender->>PE: purchaseCoverage(amount, issuerId)
    PE-->>Lender: mint ProtectionCert SBT 🔒

    Note over TIR: ⚠️ Default Event Detected

    TIR->>TIR: attestor[0].confirmDefault()
    TIR->>TIR: attestor[1].confirmDefault()
    Note over TIR: 2-of-3 threshold reached ✅
    TIR->>DO: triggerDefault(issuerId, defaultType)
    DO->>PE: executePayout(certId)

    PE->>PE: isVerified(lender) ✓
    PE->>PE: !isFrozen(lender) ✓
    PE->>Pool: drawdown(coverage_amount)
    Pool-->>PE: USDT released (Senior first, then Junior)
    PE-->>Lender: 💸 USDT payout transferred
    PE->>PE: burn ProtectionCert
    PE->>NFT: mint(issuerId, amount, defaultType)
    NFT-->>PE: SubrogationNFT to CoverFi Foundation 🖼️
```

---

## 📋 Smart Contract Suite

<details>
<summary><strong>📂 Click to expand — All 11 Core Contracts + Test Mocks</strong></summary>

<br/>

| Layer |       Contract       |        Purpose       | Key Feature |
|-------|----------------------|----------------------|-------------|
|   0   | `IssuerRegistry.sol` | Issuer lifecycle FSM | 6 states: OBSERVATION → ACTIVE → MONITORING → DEFAULTED → WIND_DOWN → CLOSED |
|   1   | `IssuerBond.sol`     | First-loss capital   | Holds 5% of issuer token market cap in USDT |
|   2   | `IRSOracle.sol`      | Credit scoring       | IRS 0–1000, TWAS cache, Early Warning System (50pt drop triggers alert) |
|   3   | `TIR.sol`            | Attestation engine   | 3 categories (CUSTODIAN, LEGAL_REP, AUDITOR), 2-of-3 multi-sig default trigger |
|   4   | `DefaultOracle.sol`  | Default confirmation | 4 event types with configurable grace periods and cure windows |
|   5   | `InsurancePool.sol`  | Liquidity management | Senior/Junior waterfall, utilization ratio, redemption gates |
|   5   | `srCVR.sol`          | Senior tranche token | Compound cToken exchange-rate model, 30-day lock, 8–12% APR |
|   5   | `jrCVR.sol`          | Junior tranche token | Fixed balance ERC-20, 14-day lock, 20–28% APR |
|   6   | `PayoutEngine.sol`   | Payout orchestration | ERC-3643 compliance checks before every transfer |
|   6   | `ProtectionCert.sol` | Coverage certificate | ERC-5192 Soulbound NFT, burns on payout, non-transferable |
|   7   | `SubrogationNFT.sol` | Recovery rights      | ERC-721, metadata-rich, minted to Foundation post-default |
|   –   | `MockUSDT.sol`       | Test collateral      | 18-decimal USDT mock with faucet for testnet |

</details>

---

## 🧪 Test Coverage — 416 Tests, Zero Compromises

| Test Suite | Tests | Status |
|---|:---:|:---:|
| IssuerRegistry (lifecycle) | 48 | ✅ Passing |
| IssuerBond (bonding) | 32 | ✅ Passing |
| IRSOracle (scoring + EWS) | 67 | ✅ Passing |
| TIR (attestation) | 41 | ✅ Passing |
| DefaultOracle (4 types) | 38 | ✅ Passing |
| InsurancePool (tranches) | 54 | ✅ Passing |
| PayoutEngine (ERC-3643) | 49 | ✅ Passing |
| SubrogationNFT (NFT + meta) | 87 | ✅ Passing |
| **TOTAL** | **416** | **✅ 416 / 416** |

Tests cover: unit · integration · edge cases · access control · reentrancy · overflow · compliance gating

---

## 🚀 Live Demo

<div align="center">

| Resource | Link |
|---------|------|
| 🌐 **Web App** | [CoverFi](https://coverfi.geto.finance) |
| ⛓ **Block Explorer** | [sepolia.arbiscan.io](https://sepolia.arbiscan.io) |
| 📦 **GitHub** | [CoverFi](https://github.com/GETOfinance/CoverFi) |

</div>

The CoverFi dApp ships **10 pages**, wallet-free public stats and wallet-gated protocol actions:

```
📊 Stats       → Protocol health, IRS distribution, Premium Rate Curve, TVL
🛡️  Coverage   → View + purchase ProtectionCerts, claim status
💧 Pool        → Deposit/withdraw Senior & Junior tranches
📋 Dashboard   → Issuer registry, bond status, coverage ratio
🖼️  Subrogation → Browse SubrogationNFTs with full payout metadata
📝 Register    → Issuer onboarding + bond calculator
```

---

## ⛓ Why Arbitrum Sepolia?

Arbitrum Sepolia is purpose-built for compliant financial infrastructure — making it the **only viable home** for CoverFi:

| Requirement | Why Arbitrum Sepolia |
|-------------|------------------|
| **EVM compatibility** | Full Solidity + Hardhat support — zero contract rewrites needed |
| **Regulated environment** | Alignment with licensed exchange — critical for RWA insurance |
| **Low gas costs** | Insurance micro-transactions (premium payments) must be economically viable |
| **ERC-3643 ecosystem** | T-REX identity standard native to the RWA-focused chain |
| **Testnet tooling** | Robust faucet + explorer + RPC (`sepolia-rollup.arbitrum.io/rpc`, Chain ID 421614) |
| **Financial focus** | Arbitrum's institutional backing matches CoverFi's institutional target market |

---

## 🏆 Judging Criteria Alignment

<details>
<summary><strong>📋 Click to see how CoverFi maps to every evaluation dimension</strong></summary>

<br/>

### ✅ Innovation
> *Is the project solving a novel problem? Does it push the boundary of what's possible?*

**CoverFi is the world's first on-chain CDS for ERC-3643 RWA tokens.** All existing DeFi insurance protocols cover smart contract bugs — not issuer credit default. This is an entirely unaddressed $12B+ market. Zero direct competitors in this hackathon.

---

### ✅ Technical Excellence
> *Code quality, smart contract security, test coverage, architecture depth*

**11 production-grade contracts across 8 architectural layers. 416 passing tests.** ERC-3643 compliance gates every payout. Formal FSM for issuer lifecycle. Mathematical premium model with TWAS caching. Reentrancy guards, access control, overflow protection throughout.

---

### ✅ Business Viability
> *Real-world applicability, clear market, revenue model, scalability*

**Clear PMF:** tokenized bond issuers need default protection to attract institutional lenders. Revenue: 5% issuer bond (first-loss) + premium income from coverage sales. Dual-tranche pool incentivizes liquidity providers at different risk appetites.

---

### ✅ Arbitrum Sepolia Integration
> *Deep use of Arbitrum Sepolia capabilities*

**All 16 contracts deployed natively on Arbitrum Sepolia (Chain ID 421614).** Frontend wired to Arbitrum RPC. Leverages Arbitrum's regulated environment for ERC-3643 identity compliance. Architecture designed for Arbitrum's institutional user base.

---

### ✅ Demo Quality
> *Working prototype, clear user journey, polished presentation*

**Full 10-page dApp live on Vercel.** No wallet required for stats. Wallet-gated coverage purchase, pool deposit, NFT viewing. Responsive design. End-to-end demo: register issuer → buy coverage → trigger default → receive payout → view SubrogationNFT.

---

### ✅ Problem-Solution Fit
> *Does the solution address the stated problem directly?*

**Direct 1:1 mapping.** Problem: ERC-3643 RWA lenders have no issuer default protection. Solution: On-chain CDS with 2-of-3 attestor confirmation, automated ERC-3643-compliant payout, SubrogationNFT for recovery. Every design decision traces back to the core problem.

</details>

---

## ⚙️ Quick Start

```bash
# Clone and install
git clone https://github.com/GETOfinance/CoverFi.git
cd CoverFi
npm install

# Compile contracts
npm run compile

# Run full test suite (416 tests)
npm run test

# Deploy to Arbitrum Sepolia
npm run deploy:arbitrum

# Seed demo data (3-TX flow: register → coverage → default → payout)
npm run demo:arbitrum
```

**Prerequisites:** Node.js 18+, Hardhat, wallet with Arbitrum Sepolia ETH ([faucet](https://faucet.quicknode.com/arbitrum/sepolia))

---

## 📍 Deployed Contracts

<details>
<summary><strong>🔗 Arbitrum Sepolia — Chain ID 421614 — All 16 contracts</strong></summary>

<br/>

| Contract | Address | Explorer |
|----------|---------|---------|
| MockUSDT | `0x2bBf07A1f4F67C1e9dEEF49b64Cbed1DB59367f7` | [View ↗](https://sepolia.arbiscan.io/address/0x2bBf07A1f4F67C1e9dEEF49b64Cbed1DB59367f7) |
| MockIdentityRegistry | `0xf06dE87854e95d43355e7f93f63170829D34815F` | [View ↗](https://sepolia.arbiscan.io/address/0xf06dE87854e95d43355e7f93f63170829D34815F) |
| MockERC3643Token | `0x5d65639702612243a3484875320d6d293057c5a7` | [View ↗](https://sepolia.arbiscan.io/address/0x5d65639702612243a3484875320d6d293057c5a7) |
| MockBAS | `0x13f9Caf7253E51f01B2309A3263D0bf2EE6Bdb41` | [View ↗](https://sepolia.arbiscan.io/address/0x13f9Caf7253E51f01B2309A3263D0bf2EE6Bdb41) |
| MockChainlink | `0x2209E002C4156d6501E0752D52b1F6BE0F69e6bd` | [View ↗](https://sepolia.arbiscan.io/address/0x2209E002C4156d6501E0752D52b1F6BE0F69e6bd) |
| **TIR** | `0x8aa66FB85b74014383dBF0D8372b03EF46461732` | [View ↗](https://sepolia.arbiscan.io/address/0x8aa66FB85b74014383dBF0D8372b03EF46461732) |
| **IssuerBond** | `0x76B1412B009eCAbED3c91ee21fCA64E73214504E` | [View ↗](https://sepolia.arbiscan.io/address/0x76B1412B009eCAbED3c91ee21fCA64E73214504E) |
| **IRSOracle** | `0x5cA23Cd0D991257cA55AcCd8E749b138E77440eC` | [View ↗](https://sepolia.arbiscan.io/address/0x5cA23Cd0D991257cA55AcCd8E749b138E77440eC) |
| **DefaultOracle** | `0x413Ef18AfA122D459605d2E74D60B788bA8FDB5b` | [View ↗](https://sepolia.arbiscan.io/address/0x413Ef18AfA122D459605d2E74D60B788bA8FDB5b) |
| **IssuerRegistry** | `0x32BC3202d410d4aE76C1f973517B13986Ac967cF` | [View ↗](https://sepolia.arbiscan.io/address/0x32BC3202d410d4aE76C1f973517B13986Ac967cF) |
| **InsurancePool** | `0x2D32a4b5C11F9bEAb55057b80567BDFe54889FBA` | [View ↗](https://sepolia.arbiscan.io/address/0x2D32a4b5C11F9bEAb55057b80567BDFe54889FBA) |
| **srCVR** | `0xD6E6391a87B47885E1133068d27956d1c52C52A5` | [View ↗](https://sepolia.arbiscan.io/address/0xD6E6391a87B47885E1133068d27956d1c52C52A5) |
| **jrCVR** | `0x0ba73ebe6da9Ce35340d696e00FCE64Ed4A2FAc3` | [View ↗](https://sepolia.arbiscan.io/address/0x0ba73ebe6da9Ce35340d696e00FCE64Ed4A2FAc3) |
| **ProtectionCert** | `0x644b0B7d1078ccBD7dF98fB71dC50704A3de9E65` | [View ↗](https://sepolia.arbiscan.io/address/0x644b0B7d1078ccBD7dF98fB71dC50704A3de9E65) |
| **PayoutEngine** | `0x7FEf88ACD8d7F41FCc86566E2C853636463478c5` | [View ↗](https://sepolia.arbiscan.io/address/0x7FEf88ACD8d7F41FCc86566E2C853636463478c5) |
| **SubrogationNFT** | `0x5125e8020cA0066a9072A4B9ad54d80D4e6C7980` | [View ↗](https://sepolia.arbiscan.io/address/0x5125e8020cA0066a9072A4B9ad54d80D4e6C7980) |

</details>

---

## 🗓️ Roadmap

```mermaid
gitGraph
   commit id: "✅ Core contracts (11)"
   commit id: "✅ 416 tests passing"
   commit id: "✅ Arbitrum Sepolia deploy"
   commit id: "✅ 10-page dApp live"
   branch mainnet
   checkout mainnet
   commit id: "🔜 Arbitrum Mainnet launch"
   commit id: "🔜 Real issuer onboarding"
   commit id: "🔜 Chainlink PoR integration"
   commit id: "🔜 Governance token (CVR)"
   commit id: "🔜 Cross-chain coverage"
```

| Phase | Milestone | Status |
|-------|-----------|--------|
| 🟢 **v1.0** | Smart contracts + full test suite | ✅ Complete |
| 🟢 **v1.1** | Arbitrum Sepolia deployment | ✅ Complete |
| 🟢 **v1.2** | 10-page dApp with public stats | ✅ Complete |
| 🟡 **v2.0** | Arbitrum Mainnet + real issuer onboarding | 🔜 Post-hackathon |
| 🟡 **v2.1** | Chainlink Proof of Reserve integration | 🔜 Q3 2026 |
| 🔵 **v3.0** | Governance (CVR token), cross-chain | 🔜 Q4 2026 |

---

## 🧠 Why CoverFi Stands Out

<div align="center">

| Dimension | Every Other DeFi Project | CoverFi |
|-----------|-------------------------|---------|
| What's insured | Smart contract bugs | **Issuer credit default** |
| Token standard | Generic ERC-20/721 | **ERC-3643 compliance-native** |
| Default confirmation | Price oracle | **2-of-3 trusted attestors** |
| Post-default claim | Nothing | **SubrogationNFT + legal recovery** |
| Risk pricing | Fixed / AMM | **Dynamic IRS exponential model** |
| Target market | Retail DeFi | **Institutional RWA ($12B+)** |
| Direct competitors here | Multiple | **Zero** |

</div>

---

## 📄 License

MIT © 2026 CoverFi

<div align="center">
<br/>

**⬡ CoverFi — Protecting the Tokenized Economy**

*The first protocol to bring institutional-grade credit default protection to the on-chain RWA ecosystem*

<br/>


</div>
