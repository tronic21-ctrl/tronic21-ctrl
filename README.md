<div align="center">

  <img src="./Banner-v3.png" 
       alt="RIKO TRONIC Banner" 
       width="1000" 
       style="border-radius: 12px; margin-bottom: 25px;">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=500&lines=Web3+Developer+%7C+Smart+Contracts;Economics+%C3%97+Blockchain+%E2%86%92+DeFi+Tooling;Kocok%3A+On-Chain+Arisan+on+QIE+Mainnet;BanSOSChain%3A+Public+Audit+Trail+for+Social+Aid)](https://git.io/typing-svg)

</div>

---

### Hi, I'm Riko

Self-directed Web3 developer from **Indonesia** with a background in **Development Economics**. I build on-chain tools that make money flows easy to check, combining economic thinking with smart contract engineering.

---

### What I Build

| Layer | Stack |
|---|---|
| **Frontend** | Next.js · React · Vite · GSAP · wagmi · viem · Reown AppKit |
| **Smart Contracts** | Solidity · Foundry (unit, fuzz, invariant) · Hardhat · OpenZeppelin |
| **Backend & Bots** | Node.js · TypeScript · SQLite · Telegram Bot API |
| **Indexing** | Ponder · The Graph (Subgraph) · GraphQL |
| **Oracles & AI** | Chainlink Price Feeds · 0G Compute · 0G Storage |
| **Networks** | QIE Mainnet · BNB Chain Testnet · Sepolia |
| **Deployment** | Vercel · Railway · BscScan · Blockscout |

---

### Featured Project: Kocok

*An on-chain arisan (rotating savings group) on QIE Mainnet. The contract holds the money, so the organizer never does.*

**[Live App](https://kocokarisan-mainnet.vercel.app)** · **[Repo](https://github.com/tronic21-ctrl/kocok)**

![Tests](https://img.shields.io/badge/tests-186%20passing-38bdf8?style=flat-square&labelColor=060d1a)
![Contract](https://img.shields.io/badge/contract-verified%20on%20QIE%20Mainnet-38bdf8?style=flat-square&labelColor=060d1a)
![Token](https://img.shields.io/badge/token-QUSDC-38bdf8?style=flat-square&labelColor=060d1a)
![Hackathon](https://img.shields.io/badge/QIE%20Hackathon%203.0-participant-818cf8?style=flat-square&labelColor=060d1a)

```mermaid
flowchart LR
    A[Join with collateral] --> B[Contribute and seal a secret]
    B --> C[Open secrets]
    C --> D[Draw]
    D --> E[Winner withdraws]
    E -->|next round| B
```

- The contract has no admin. Contributions and collateral stay in the contract until a winner or a member withdraws
- Fair draw: each member seals a secret with their contribution, and the opened secrets are combined into one seed with XOR, so no single person picks the winner
- Collateral, held payouts and a queue protect the members still waiting if an early winner stops paying
- A keeper bot calls the draw at the deadline and a Telegram bot sends reminders. Neither has special power: anyone can call the draw
- Mainnet group 1 ran 3 rounds with real QUSDC and the contract balance went back to 0. The members were test wallets I own, not a user pilot

| Contract | Network | Explorer |
|---|---|---|
| Kocok | QIE Mainnet | [0x1De5...bdCe](https://mainnet.qie.digital/address/0x1De5501321A6AE82Dc24cd7Aa9F34d2bC2d8bdCe) |

---

### Also Built: BanSOSChain

*A public audit trail for social aid disbursement in Indonesia.*

**[Live Dashboard](https://bansoschain.vercel.app)** · **[Repo](https://github.com/tronic21-ctrl/bansoschain)** · **[Demo Video](https://youtu.be/pInnk8Y3iyA?si=ID2fqVHPpZUyqGFH)**

![Tests](https://img.shields.io/badge/tests-22%20passing-38bdf8?style=flat-square&labelColor=060d1a)
![Coverage](https://img.shields.io/badge/contract%20coverage-100%25-38bdf8?style=flat-square&labelColor=060d1a)
![Contracts](https://img.shields.io/badge/contracts-2%20verified%20on%20BscScan-f0b90b?style=flat-square&labelColor=060d1a)
![Hackathon](https://img.shields.io/badge/Indonesia%20Web3%20Hackathon%202026-participant-818cf8?style=flat-square&labelColor=060d1a)

```mermaid
flowchart LR
    A[Submitted] --> B[AI review]
    B --> C[Approved]
    C --> D[24h objection window]
    D --> E[Disbursed]
```

- Every step, from application to payout, is recorded on-chain and can be checked by anyone on BscScan
- An AI reviews each application and writes its verdict on-chain, followed by a 24-hour window in which anyone can object and a verifier can suspend the recipient
- Funds go only to the wallet registered for that recipient and cannot be redirected
- Recipient names are masked, and recipients are identified on-chain by an ID hash
- Bilingual (EN/ID) dashboard with a BscScan link for each step

| Contract | Network | Verified on BscScan |
|---|---|---|
| BeneficiaryRegistry | BNB Chain Testnet | [0xf726...970C](https://testnet.bscscan.com/address/0xf726b1978003DB342492e29D3396C9Fe9271970C#code) |
| DisbursementPool | BNB Chain Testnet | [0x58Cb...28BC](https://testnet.bscscan.com/address/0x58Cb1E7Cc9C5812afb586E77c72bc452D3a528BC#code) |

---

### Projects

| Project | Description | Stack | Live |
|---|---|---|---|
| **Kocok** | On-chain arisan with collateral and a fair draw | Solidity · Foundry · React · Vite · viem · QIE Mainnet | [↗](https://kocokarisan-mainnet.vercel.app) |
| **BanSOSChain** | Public audit trail for social aid disbursement | Solidity · Foundry · Next.js · Ponder · BNB Chain Testnet | [↗](https://bansoschain.vercel.app) |
| **TronicLens** | Analytics dashboard for DeFi staking | React · The Graph · Chainlink · 0G | [↗](https://troniclens.vercel.app) |
| **DeFi Dashboard** | Protocol analytics powered by the Dune API and custom SQL | React · Dune API | [↗](https://defi-dashboard-pi.vercel.app) |
| **Crypto Tracker** | Crypto price tracker | React · Vite · REST API | [↗](https://crypto-tracker-pi-silk.vercel.app) |
| **foundry-troniclens** | Smart contract test suite for TronicLens (107 tests) | Foundry · Solidity | [↗](https://github.com/tronic21-ctrl/foundry-troniclens) |
| **solidity-contracts** | Collection of deployed Solidity contracts | Solidity · Sepolia | [↗](https://github.com/tronic21-ctrl/solidity-contracts) |

---

### GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats-phi-seven-18.vercel.app/api?username=tronic21-ctrl&show_icons=true&theme=tokyonight&hide_border=true&bg_color=060d1a&title_color=38bdf8&icon_color=38bdf8&text_color=e0f7ff)

![GitHub Streak](https://streak-stats.demolab.com?user=tronic21-ctrl&theme=tokyonight&hide_border=true&background=060d1a&ring=38bdf8&fire=f59e0b&currStreakLabel=38bdf8)

</div>

---

### Tech Stack

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-060d1a?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-060d1a?style=flat-square&logo=react&logoColor=38bdf8)
![Vite](https://img.shields.io/badge/Vite-060d1a?style=flat-square&logo=vite&logoColor=a855f7)
![TypeScript](https://img.shields.io/badge/TypeScript-060d1a?style=flat-square&logo=typescript&logoColor=3178c6)
![JavaScript](https://img.shields.io/badge/JavaScript-060d1a?style=flat-square&logo=javascript&logoColor=f59e0b)
![Node.js](https://img.shields.io/badge/Node.js-060d1a?style=flat-square&logo=nodedotjs&logoColor=5fa04e)
![GSAP](https://img.shields.io/badge/GSAP-060d1a?style=flat-square&logo=greensock&logoColor=88ce02)
![Foundry](https://img.shields.io/badge/Foundry-060d1a?style=flat-square&logo=ethereum&logoColor=f59e0b)
![Ponder](https://img.shields.io/badge/Ponder-060d1a?style=flat-square&logoColor=38bdf8)
![The Graph](https://img.shields.io/badge/The_Graph-060d1a?style=flat-square&logo=thegraph&logoColor=38bdf8)
![Chainlink](https://img.shields.io/badge/Chainlink-060d1a?style=flat-square&logo=chainlink&logoColor=375bd2)
![GraphQL](https://img.shields.io/badge/GraphQL-060d1a?style=flat-square&logo=graphql&logoColor=e10098)
![SQLite](https://img.shields.io/badge/SQLite-060d1a?style=flat-square&logo=sqlite&logoColor=38bdf8)
![QIE](https://img.shields.io/badge/QIE_Blockchain-060d1a?style=flat-square&logoColor=38bdf8)
![BNB Chain](https://img.shields.io/badge/BNB_Chain-060d1a?style=flat-square&logo=bnbchain&logoColor=f0b90b)
![Wagmi](https://img.shields.io/badge/Wagmi-060d1a?style=flat-square&logo=ethereum&logoColor=38bdf8)
![viem](https://img.shields.io/badge/viem-060d1a?style=flat-square&logo=ethereum&logoColor=fbbf24)
![Reown](https://img.shields.io/badge/Reown_AppKit-060d1a?style=flat-square&logo=walletconnect&logoColor=3b99fc)
![Telegram](https://img.shields.io/badge/Telegram_Bot-060d1a?style=flat-square&logo=telegram&logoColor=26a5e4)
![Dune Analytics](https://img.shields.io/badge/Dune_Analytics-060d1a?style=flat-square&logo=dune&logoColor=ff5e00)
![Vercel](https://img.shields.io/badge/Vercel-060d1a?style=flat-square&logo=vercel&logoColor=white)

---

### Connect with me

[![Portfolio](https://img.shields.io/badge/Portfolio-060d1a?style=flat-square&logo=vercel&logoColor=38bdf8&label=rikotronic.vercel.app)](https://rikotronic.vercel.app)
[![X](https://img.shields.io/badge/X-060d1a?style=flat-square&logo=x&logoColor=white&label=%40rikotronic)](https://x.com/rikotronic)
[![GitHub](https://img.shields.io/badge/GitHub-060d1a?style=flat-square&logo=github&logoColor=white&label=tronic21-ctrl)](https://github.com/tronic21-ctrl)

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=tronic21-ctrl&color=38bdf8&style=flat-square&label=Profile+Views" alt="Profile Views"/>
</div>
