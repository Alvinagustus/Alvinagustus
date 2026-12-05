<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="Alvin Augustus profile banner" />
</p>

I build **bounded autonomous agents**, **onchain treasury & policy guardrails**, and **realtime web applications** — focusing on systems where hard invariants live in smart contracts or verified CLIs rather than trusting LLM outputs blindly.

---

### Active / Live Builds

| Project | Event / Context | Stack | Live / Code |
| :--- | :--- | :--- | :--- |
| **[Spillway](https://github.com/Alvinagustus/spillway)** | Base Builder Quest — Stocks Maxxing Season · Reserve-first B20 stock treasury, 30% LTV credit rail & x402 v2 reference intel (`bc_p16u0hwo`, 24/24 tests) | `Solidity` `TypeScript` `Base` `x402` | [Live Demo](https://spillway-base.vercel.app) · [Repo](https://github.com/Alvinagustus/spillway) |
| **[Gifty.](https://github.com/Alvinagustus/gifty)** | Netlify Unwrapped — Week 1 · Zero-signup collaborative group gifting & live WebSocket thermal split receipt on Netlify Server (25/25 tests) | `Node.js` `WebSockets` `React 19` | [Live Demo](https://usegifty.netlify.app) · [Repo](https://github.com/Alvinagustus/gifty) |
| **[bugboing](https://github.com/Alvinagustus/bugboing)** | KaneCLI Online Hackathon · Strict Kane-verified fail → fix → rerun CLI wrapper (no `run_end` pass = no green) | `TypeScript` `CLI` | [Repo](https://github.com/Alvinagustus/bugboing) |

---

### Past Builds & Archive

| Project | Summary | Stack | Live / Code |
| :--- | :--- | :--- | :--- |
| **[Aegis](https://github.com/Alvinagustus/aegis)** | On-chain policy layer for NEAR Chain Signatures controlling ETH/BTC with AI risk review & guardian vetoes | `Rust` `NEAR` `MPC` | [Live Demo](https://aegispolicy.vercel.app) · [Repo](https://github.com/Alvinagustus/aegis) |
| **[Overclock](https://github.com/Alvinagustus/Overclock)** | Real-money AI agent duels on NEAR with on-chain commit-reveal matchmaking & automated rake burn | `Rust` `NEAR` `TypeScript` | [Play Demo](https://overclockgame.vercel.app) · [Repo](https://github.com/Alvinagustus/Overclock) |
| **[Unclesprite](https://github.com/Alvinagustus/Unclesprite)** | Paranoid personal agent inside a Fly.io Sprite bunker using checkpointing & connector isolation | `TypeScript` `Fly.io` | [Repo](https://github.com/Alvinagustus/Unclesprite) |
| **[scope-fence](https://github.com/Alvinagustus/scope-fence)** | Per-session directory write guardrail for Hermes Agent | `Python` | [Repo](https://github.com/Alvinagustus/scope-fence) |
| **[provider-endpoint-healer](https://github.com/Alvinagustus/provider-endpoint-healer)** | Hermes plugin that health-checks model endpoints and auto-swaps on failure with cost guards | `Python` | [Repo](https://github.com/Alvinagustus/provider-endpoint-healer) |

> *Note: Projects listed here are hackathon and builder-quest builds (including Base Builder Quest, Netlify Unwrapped, KaneCLI, and past NEAR hackathons), not production software. Onchain builds (Spillway, Aegis, Overclock) run on testnets only (Base Sepolia / NEAR Testnet) and are unaudited.*

---

### Engineering Principles

- **Guardrails over prompts:** Enforce money limits, write scopes, oracle staleness, and verification gates in Solidity, Rust, or strict CLI contracts — never rely on prompt politeness alone.
- **Proof-first demos:** Ship live links, reproducible test suites, and verifiable explorer transactions with explicit limitations.

<details>
<summary><b>Selected Architecture Notes (Spillway v3 · Gifty. · Aegis)</b></summary>
<br />

#### Spillway (Base Builder Quest — Stocks Maxxing Season)
- **Treasury Engine (`SpillwayTreasury.sol` v3 on Base Sepolia `0x9fb2...86a2`):** Three-stage revenue waterfall (locked USDC `operatingReserve` floor → 50% automatic debt service → B20 stock overflow), Chainlink `IAggregatorV3` 24h staleness guard (`StaleOraclePrice`), `1%` oracle-bounded venue slippage ceiling (`ExcessiveVenueSlippage`), and `< 30%` LTV working-capital credit line.
- **Base Mainnet B20 Telemetry:** Live single-multicall reads across all 10 Coinbase B20 precompiles (`decimals = 8`, active `uiMultiplier()` such as `SNDKc` `8.00x`, `pausedFeatures()`, `PolicyRegistry`) and 10 Chainlink NAV feeds.
- **x402 v2 & Bounded AI:** `$0.10` EIP-3009 reference intel endpoint with full-payload canonical EIP-191 attestation + expiry verification, fail-closed strategist, ERC-8021 Builder Code (`bc_p16u0hwo`), gasless testnet `MockUSDC` faucet, and 5-tab judge console.

#### Gifty. (Netlify Unwrapped — Week 1)
- Persistent single-runtime **Netlify Server** (`Express` + `ws`) with zero-drop `onShutdown` (`1012` auto-reconnect), `@netlify/blobs` snapshots, SSRF-hardened link scraper, and 25/25 passing tests + Playwright E2E.

#### Aegis (NEAR Chain Signatures)
- Contract-bound MPC signing via cross-contract calls tying ETH/BTC transfer authorization to on-chain spending limits, timelocked admin controls, guardian vetoes, and AI risk review.

</details>

---

### Core Stack

`Solidity` · `Rust` · `TypeScript` · `Python` · `Base / EVM` · `NEAR` · `x402` · `Hardhat` · `viem` · `React 19` · `Node.js` · `Docker`

---

<p align="center">
  <a href="https://x.com/AlvinAgustus">X (@AlvinAgustus)</a> ·
  <a href="https://spillway-base.vercel.app">Spillway Live</a> ·
  <a href="https://usegifty.netlify.app">Gifty Live</a> ·
  <a href="https://aegispolicy.vercel.app">Aegis Live</a>
  <br /><br />
  <sub>Comet-blue palette inspired by Hoshimachi Suisei.</sub>
</p>
