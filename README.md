
# ☄️ ALVIN AUGUSTUS

### AI Systems Builder · Autonomous Agents · Blockchain Infrastructure

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:050816,50:102A56,100:00C8FF&height=220&section=header&text=ALVIN%20AUGUSTUS&fontSize=48&fontColor=FFFFFF&fontAlignY=45&desc=Building%20beyond%20the%20ordinary.&descSize=16&descAlignY=65&animation=fadeIn" width="100%" alt="Alvin Augustus - Blue Comet banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Building+intelligent+systems.;Engineering+autonomous+AI+agents.;Exploring+blockchain+infrastructure.;Turning+ideas+into+working+software." alt="Developer introduction" />
</p>

<p align="center">
  <a href="https://github.com/Alvinagustus">
    <img src="https://img.shields.io/badge/GitHub-Alvinagustus-0B1220?style=for-the-badge&logo=github&logoColor=38BDF8" alt="GitHub" />
  </a>
  <img src="https://img.shields.io/badge/Focus-AI%20%26%20Infrastructure-0B1220?style=for-the-badge&logo=openai&logoColor=38BDF8" alt="AI and Infrastructure" />
  <img src="https://img.shields.io/badge/Building-Experimental%20Systems-0B1220?style=for-the-badge&logo=rocket&logoColor=38BDF8" alt="Experimental Systems" />
</p>

---

## `$ whoami`

I'm Alvin — an independent developer interested in building intelligent systems, autonomous AI agents, and experimental infrastructure.

My work explores the intersection of artificial intelligence, blockchain, automation, and software engineering.

I enjoy taking ideas beyond the conceptual stage: designing architectures, implementing working prototypes, testing real-world behavior, and refining systems through experimentation.

**Areas of interest**

- 🤖 AI Agents & Autonomous Systems
- 🧠 LLM Integration & Agent Architectures
- 🔗 Blockchain & Cross-chain Infrastructure
- ⚙️ Automation & Developer Tools
- 🛡️ Security, Reliability & Policy Enforcement
- 🚀 Experimental Software Engineering

---

## 🛰️ Featured Projects

Three independent projects exploring different aspects of intelligent systems, decentralized applications, and infrastructure engineering.

> **Development status:** All three projects are functional prototypes and experimental builds. They are not production-ready. See individual repositories for implementation details, verification, and limitations.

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

**Know which model endpoint is healthy before you use it.**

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

## ⚡ Technology & Ecosystem

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,rust,js,ts,bash,linux,git,github,docker,vscode&theme=dark" alt="Technology stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI%20Agents-0B1220?style=for-the-badge&logo=openai&logoColor=74C7FF" alt="AI Agents" />
  <img src="https://img.shields.io/badge/LLM%20Ecosystem-0B1220?style=for-the-badge&logo=googlegemini&logoColor=74C7FF" alt="LLM Ecosystem" />
  <img src="https://img.shields.io/badge/NEAR%20Protocol-0B1220?style=for-the-badge&logo=near&logoColor=74C7FF" alt="NEAR Protocol" />
  <img src="https://img.shields.io/badge/Blockchain-0B1220?style=for-the-badge&logo=ethereum&logoColor=74C7FF" alt="Blockchain" />
  <img src="https://img.shields.io/badge/Automation-0B1220?style=for-the-badge&logo=n8n&logoColor=74C7FF" alt="Automation" />
</p>

---

## 🧪 Engineering Philosophy

I believe good software comes from experimentation, iteration, and continuous improvement.

My approach to building:

| Stage | Approach |
|---|---|
| 01 · Explore | Identify problems and opportunities |
| 02 · Architect | Design systems and technical foundations |
| 03 · Prototype | Build functional implementations |
| 04 · Validate | Test behavior, assumptions, and limitations |
| 05 · Refine | Improve reliability, security, and maintainability |
| 06 · Evolve | Work toward production-grade software |

I value working implementations, transparent limitations, and engineering decisions that can be tested and verified.

---

## 📊 GitHub Statistics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Alvinagustus&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0B1220&title_color=38BDF8&icon_color=38BDF8&text_color=C9D1D9" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Alvinagustus&layout=compact&theme=tokyonight&hide_border=true&bg_color=0B1220&title_color=38BDF8&text_color=C9D1D9" alt="Most used languages" />
</p>

<p align="center">
  <img width="90%" src="https://github-readme-streak-stats.herokuapp.com/?user=Alvinagustus&theme=tokyonight&hide_border=true&background=0B1220&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8" alt="GitHub contribution streak" />
</p>

---

## 🌌 Beyond the Code

> "The future isn't something we wait for. It's something we build."

Inspired by the stars, driven by curiosity, and always chasing the next breakthrough.

<p align="center">
  <a href="https://github.com/Alvinagustus">
    <img src="https://img.shields.io/badge/Follow%20the%20Journey-0B1220?style=for-the-badge&logo=github&logoColor=38BDF8" alt="Follow on GitHub" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C8FF,100:050816&height=110&section=footer" width="100%" alt="Blue Comet footer" />
</p>
