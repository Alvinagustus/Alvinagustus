<p align="center"><img src="./assets/header.svg" width="100%" alt="Alvin Augustus"></p>

<p align="center"><img src="./assets/player.svg" width="100%" alt="Player card"></p>

## 🏆 HACKATHON TRACKS

<sub>Click a card to open the repository.</sub>

<p align="center">
<a href="https://github.com/Alvinagustus/Unclesprite"><img src="./assets/track-unclesprite.svg" width="49%" alt="Unclesprite"></a>
<a href="https://github.com/Alvinagustus/bugboing"><img src="./assets/track-bugboing.svg" width="49%" alt="bugboing"></a>
</p>
<p align="center">
<a href="https://github.com/Alvinagustus/aegis"><img src="./assets/track-aegis.svg" width="49%" alt="aegis"></a>
<a href="https://github.com/Alvinagustus/Overclock"><img src="./assets/track-overclock.svg" width="49%" alt="Overclock"></a>
</p>
<p align="center">
<a href="https://github.com/Alvinagustus/provider-endpoint-healer"><img src="./assets/track-peh.svg" width="49%" alt="provider-endpoint-healer"></a>
</p>

<p align="center">
<a href="https://aegispolicy.vercel.app"><img src="https://img.shields.io/badge/▶_AEGIS-LIVE_DEMO-38BDF8?style=for-the-badge&labelColor=0B1220" alt="Aegis demo"></a>
<a href="https://overclockgame.vercel.app"><img src="https://img.shields.io/badge/▶_OVERCLOCK-PLAY_DEMO-A78BFA?style=for-the-badge&labelColor=0B1220" alt="Overclock demo"></a>
</p>

> All projects are hackathon builds, not production-ready. NEAR projects run on testnet only.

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

</details>

## 🎒 INVENTORY

<p align="center"><img src="https://skillicons.dev/icons?i=python,rust,js,ts,bash,linux,git,github,docker,vscode&theme=dark" alt="Technology stack"></p>

## 🕹️ GAME LOOP

`EXPLORE` ➜ `ARCHITECT` ➜ `PROTOTYPE` ➜ `VALIDATE` ➜ `REFINE` ➜ `EVOLVE`

## ☄️ BONUS STAGE

I'm a **Hoshimachi Suisei** fan. This comet-blue profile is my little nod to her.

<p align="center"><sub>THANKS FOR PLAYING · <a href="https://github.com/Alvinagustus">FOLLOW THE JOURNEY</a></sub></p>
