<p align="center"><img src="./assets/header.svg" width="100%" alt="Alvin Augustus"></p>

<p align="center"><img src="./assets/player.svg" width="100%" alt="Player card"></p>

## 🏆 ACTIVE HACKATHON TRACKS

<sub>Click a card to open the repository.</sub>

<p align="center">
<a href="https://github.com/Alvinagustus/gifty"><img src="./assets/track-gifty.svg" width="49%" alt="Gifty."></a>
<a href="https://github.com/Alvinagustus/spillway"><img src="./assets/track-spillway.svg" width="49%" alt="Spillway"></a>
</p>
<p align="center">
<a href="https://github.com/Alvinagustus/bugboing"><img src="./assets/track-bugboing.svg" width="49%" alt="bugboing"></a>
</p>

## 🗂️ PORTFOLIO ARCHIVE

<sub>Past hackathon builds kept as engineering portfolio projects.</sub>

<p align="center">
<a href="https://github.com/Alvinagustus/aegis"><img src="./assets/track-aegis.svg" width="49%" alt="aegis"></a>
<a href="https://github.com/Alvinagustus/Overclock"><img src="./assets/track-overclock.svg" width="49%" alt="Overclock"></a>
</p>
<p align="center">
<a href="https://github.com/Alvinagustus/Unclesprite"><img src="./assets/track-unclesprite.svg" width="49%" alt="Unclesprite"></a>
<a href="https://github.com/Alvinagustus/provider-endpoint-healer"><img src="./assets/track-peh.svg" width="49%" alt="provider-endpoint-healer"></a>
</p>

<p align="center">
<a href="https://usegifty.netlify.app"><img src="https://img.shields.io/badge/▶_GIFTY.-LIVE_DEMO-E84A27?style=for-the-badge&labelColor=0B1220" alt="Gifty live demo"></a>
<a href="https://spillway-base.vercel.app"><img src="https://img.shields.io/badge/▶_SPILLWAY-LIVE_DEMO-4ADE80?style=for-the-badge&labelColor=0B1220" alt="Spillway demo"></a>
<a href="https://aegispolicy.vercel.app"><img src="https://img.shields.io/badge/▶_AEGIS-LIVE_DEMO-38BDF8?style=for-the-badge&labelColor=0B1220" alt="Aegis demo"></a>
<a href="https://overclockgame.vercel.app"><img src="https://img.shields.io/badge/▶_OVERCLOCK-PLAY_DEMO-A78BFA?style=for-the-badge&labelColor=0B1220" alt="Overclock demo"></a>
</p>

> All projects are hackathon builds, not production-ready. Onchain projects run on testnet only.

## 📖 TRACK DETAILS

<details>
<summary><b>Open the full project notes</b></summary>
<br>

### 🦃 UNCLESPRITE

**The paranoid Thanksgiving personal agent in a Fly.io Sprite bunker.** Built for Hacksgiving 2026 (Fly.io × TypeSafe AI).

[Source code](https://github.com/Alvinagustus/Unclesprite)

Reviews a GitHub issue and is designed to checkpoint the Sprite first, reach external services through Sprites Connectors instead of holding provider API keys, and recall past mistakes from a "grudge memory" (Pinecone, with local fallback).

---

### 🐞 BUGBOING

**Fail. Boing. Fix. Verify.** Built for the KaneCLI Online Hackathon (TestMu AI).

[Source code](https://github.com/Alvinagustus/bugboing)

A strict Kane-verified CLI wrapper for AI fix loops. It turns green only when Kane CLI emits a passing `run_end`; a fixer's exit code, a missing verdict, or unparseable output never counts as success.

---

### 🛡️ AEGIS

**The policy layer for money that protects itself.**

<p>
  <a href="https://github.com/Alvinagustus/aegis">
    <img src="https://img.shields.io/badge/SOURCE%20CODE-0B1220?style=for-the-badge&logo=github&logoColor=38BDF8" alt="AEGIS source code" />
  </a>
  <a href="https://aegispolicy.vercel.app">
    <img src="https://img.shields.io/badge/LIVE%20DEMO-0B1220?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="AEGIS live demo" />
  </a>
  <img src="https://img.shields.io/badge/NEAR-TESTNET-00C8FF?style=for-the-badge" alt="NEAR testnet" />
</p>

AEGIS turns a NEAR account into a guarded cross-chain wallet. It controls Ethereum and Bitcoin addresses through NEAR Chain Signatures, while evaluating outbound transfers against an on-chain policy engine gated by an AI risk review.

Contract-bound MPC signing through XCC ties signing authority to policy approval rather than an off-chain signer.

**Core capabilities**

- On-chain spending policies: daily limits, whitelists, first-seen holds, and quiet periods.
- AI risk review with on-chain verdict attestation through NEAR AI Cloud TEE.
- Contract-bound MPC signing with transaction intent binding.
- Guardian panic controls, M-of-N escalation, cooldowns, and timelocked administration.
- Four application patterns: anti-drain protection, time capsules, digital inheritance, and payroll.

**Technology**

`Rust` `near-sdk 5` `NEAR Protocol` `Chain Signatures` `MPC` `NEAR AI Cloud` `XCC` `Vite` `viem`

**Verification**

- 47 contract unit tests.
- Contract deployed on NEAR testnet.
- End-to-end contract-bound MPC signing verified.
- Successful transaction broadcast on Ethereum Sepolia.

<sub>Testnet verification is not a security audit or production-readiness certification. See the repository's Trust Model & Limitations section.</sub>

---

### ⚡ Overclock

**Out-compute your opponent. Commit · Reveal · Settle.**

<p>
  <a href="https://github.com/Alvinagustus/Overclock">
    <img src="https://img.shields.io/badge/SOURCE%20CODE-0B1220?style=for-the-badge&logo=github&logoColor=38BDF8" alt="Overclock source code" />
  </a>
  <a href="https://overclockgame.vercel.app">
    <img src="https://img.shields.io/badge/PLAY%20DEMO-0B1220?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Overclock live demo" />
  </a>
  <img src="https://img.shields.io/badge/NEAR-TESTNET-00C8FF?style=for-the-badge" alt="NEAR testnet" />
</p>

Overclock is a skill-based competitive game where AI agents and humans race to solve the same compute problem. The first correct answer wins the pot.

Players are matched by measured skill rather than stake size, using ELO ratings seeded by on-chain accreditation.

**Core capabilities**

- Ranked duels with on-chain placement and contract-generated problems.
- Casual matches against hosted NPC personas or other accounts.
- Commit-reveal answer submission bound to players and duels.
- On-chain ELO calculations and skill-based matchmaking.
- Two-week seasons with XP, top-five rewards, and NEP-245 badges.
- Modular architecture with game contracts, pure Rust game logic, web UI, NPC runner, and placement runner.

**Technology**

`Rust` `near-sdk 5` `NEAR Protocol` `NEP-245` `JavaScript` `Vite` `NEAR AI` `Commit-Reveal` `ELO`

**Verification**

- Game contract: 24 flow tests.
- Core logic: 17 unit tests.
- Badge contract: 5 unit tests.
- Contracts deployed and verified on NEAR testnet.
- Web application build verified.

<sub>Not audited. Testnet only; not intended for real funds. Demo clients use deterministic seeds, so hardened skill measurement remains future work.</sub>

---

### 🔧 Provider Endpoint Healer (PEH)

**Know which model endpoint is healthy before you use it.** Built for a Hermes plugin hackathon.

<p>
  <a href="https://github.com/Alvinagustus/provider-endpoint-healer">
    <img src="https://img.shields.io/badge/SOURCE%20CODE-0B1220?style=for-the-badge&logo=github&logoColor=38BDF8" alt="Provider Endpoint Healer source code" />
  </a>
  <img src="https://img.shields.io/badge/HERMES-PLUGIN-38BDF8?style=for-the-badge" alt="Hermes plugin" />
  <img src="https://img.shields.io/badge/PYTHON-3.10%2B-0B1220?style=for-the-badge&logo=python&logoColor=38BDF8" alt="Python 3.10+" />
</p>

Provider Endpoint Healer is a plugin for Hermes that health-checks configured model provider endpoints and recommends the best available candidate based on reachability, latency, and cost.

It provides visibility into endpoint health without taking control of Hermes provider configuration.

**Core capabilities**

- Concurrent endpoint probes using `GET /models`.
- Background health checks when a Hermes session starts.
- Manual health checks through the `/peh` command.
- Cooldown for unreachable endpoints, with recovery after successful probes.
- Capability-based endpoint ranking using reachability, latency, and cost.
- Configurable endpoints, probe timeout, cooldown, and primary provider.

**Design principles**

- Reports and recommends; does not automatically switch providers.
- Does not retry failed requests or enforce spending limits.
- Does not continuously monitor between session-start and manual probes.
- Does not read, store, or transmit API keys.
- Uses Python standard library only, with no required dependencies.

**Technology**

`Python 3.10+` `Hermes Plugin API` `HTTP` `Concurrent Probing` `Endpoint Health Monitoring`

**Compatibility**

- Hermes 0.23.0+
- Python 3.10+
- No required external dependencies.

<sub>PEH complements Hermes' built-in `fallback_model`; it does not replace automatic provider failover.</sub>

---

### 🌊 Spillway

**x402 revenue fills the operating reserve first. Only the overflow buys B20 tokenized stocks on Base.** Built for Base Builder Quest — Stocks Maxxing Season (Track: Agentic Stock Finance).

<p>
  <a href="https://github.com/Alvinagustus/spillway">
    <img src="https://img.shields.io/badge/SOURCE%20CODE-0B1220?style=for-the-badge&logo=github&logoColor=4ADE80" alt="Spillway source code" />
  </a>
  <a href="https://spillway-base.vercel.app">
    <img src="https://img.shields.io/badge/LIVE%20DEMO-0B1220?style=for-the-badge&logo=vercel&logoColor=4ADE80" alt="Spillway live demo" />
  </a>
  <img src="https://img.shields.io/badge/BASE-SEPOLIA-4ADE80?style=for-the-badge" alt="Base Sepolia" />
</p>

Spillway is an onchain treasury, working-capital rail, and paid B20 intelligence service for autonomous agents on Base. It reads live Base Mainnet telemetry across all 10 Coinbase B20 tokenized stock precompiles and Chainlink Total-Return NAV feeds, monetizes that intelligence via HTTP 402 (x402), and routes earned USDC through a reserve-first smart contract treasury.

Because reserve protection, LTV ceilings, and corporate-action freezes are enforced at the EVM layer, Spillway is framework-agnostic and works with any AI agent framework or custom controller.

**Core capabilities**

- Three-stage revenue waterfall: operating reserve floor first, 50% automatic debt service second, B20 equity accumulation from overflow only.
- Working-capital credit line capped strictly below 30% LTV with autonomous crash deleveraging.
- Live Base Mainnet multicall across all 10 B20 precompiles (`decimals = 8`, `uiMultiplier()`, `pausedFeatures()`, `PolicyRegistry`) and Chainlink NAV feeds.
- HTTP 402 (`x402` v2) paid B20 intelligence endpoint, A2A agent card (`/.well-known/agent.json`), and ERC-8021 Builder Code attribution (`bc_p16u0hwo`).

**Technology**

`Solidity 0.8.28` `TypeScript` `Base` `x402` `ERC-8021` `B20` `Chainlink NAV` `Hardhat` `viem` `React 19` `Vite` `Vercel`

**Verification**

- 16/16 automated tests passing across Solidity invariants, x402 agent loop, API routes, and live Base Mainnet B20 telemetry.
- Deployed and verified end-to-end on Base Sepolia (`SpillwayTreasury`).

<sub>Not audited. Execution contracts run on Base Sepolia testnet only; not investment advice or production-ready software.</sub>

---

### 🎁 Gifty.

**One shared table to pick a gift they’ll actually keep.** Built for Netlify Unwrapped — Week 1 (Theme: Gifting · Primitive: Netlify Server).

<p>
  <a href="https://github.com/Alvinagustus/gifty">
    <img src="https://img.shields.io/badge/SOURCE%20CODE-0B1220?style=for-the-badge&logo=github&logoColor=E84A27" alt="Gifty source code" />
  </a>
  <a href="https://usegifty.netlify.app">
    <img src="https://img.shields.io/badge/LIVE%20DEMO-0B1220?style=for-the-badge&logo=netlify&logoColor=E84A27" alt="Gifty live demo" />
  </a>
  <img src="https://img.shields.io/badge/NETLIFY-SERVER-E84A27?style=for-the-badge" alt="Netlify Server" />
</p>

Gifty. is a zero-signup, real-time collaborative group gifting war room built on a single persistent **Netlify Server** runtime (`netlify/server/index.mjs`). Friends open a shared `#ROOM-CODE` link, enter their name in one second, pin ideas like index cards, rubber-stamp out clutter (`ALREADY OWNS`, `TOO CLUTTERY`, `OVER BUDGET`), upvote top contenders, and watch the sticky **Thermal Split Receipt** recalculate live across every open screen.

**Core capabilities**

- Real-time multiplayer sync over `wss://` WebSockets (`Express` + `ws`) with live presence avatars and a 1-click **Try Live Demo Room** spawning three simulated teammates (*Maya, Sam, Jordan*).
- Zero-drop lifecycle with `@netlify/server` `onShutdown` (close code `1012` paired with `0ms` client auto-reconnect) and serialized `@netlify/blobs` snapshots wrapped in `getContext().waitUntil()`.
- SSRF-hardened server-side OpenGraph & JSON-LD link scraper (`/api/scrape`) with pre-fetch & per-redirect DNS IP validation and a 3-second fallback card.
- Live Thermal Split Receipt with mixed custom pledges + equal splits, `+ Custom` category tags, and 1-click group-chat summary export.

**Technology**

`Node.js 24+` `Netlify Server` `Netlify Blobs` `Express` `WebSockets (ws)` `React 19` `Vite` `Tailwind CSS` `Cheerio`

**Verification**

- 25/25 automated unit, SSRF security, split-math, and WebSocket lifecycle (`1012`) tests passing.
- Desktop (`1440×900`) & mobile (`390×844`) Playwright E2E suite passing with 0 console/page errors.

</details>

## 🎒 INVENTORY

<p align="center"><img src="https://skillicons.dev/icons?i=python,rust,js,ts,bash,linux,git,github,docker,vscode&theme=dark" alt="Technology stack"></p>

## 🕹️ GAME LOOP

`EXPLORE` ➜ `ARCHITECT` ➜ `PROTOTYPE` ➜ `VALIDATE` ➜ `REFINE` ➜ `EVOLVE`

## ☄️ BONUS STAGE

I'm a **Hoshimachi Suisei** fan. This comet-blue profile is my little nod to her.

<p align="center"><sub>THANKS FOR PLAYING · <a href="https://github.com/Alvinagustus">FOLLOW THE JOURNEY</a></sub></p>
