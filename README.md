<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="Alvin Augustus profile banner" />
</p>

<p align="center">
  <img src="./assets/player-card.svg" width="100%" alt="Builder specifications and engineering principles" />
</p>

### Active / Live Builds

<sub>Click any card to open the repository, or launch a live deployment below.</sub>

<p align="center">
  <a href="https://github.com/Alvinagustus/spillway"><img src="./assets/card-spillway.svg" width="49%" alt="Spillway" /></a>
  <a href="https://github.com/Alvinagustus/gifty"><img src="./assets/card-gifty.svg" width="49%" alt="Gifty." /></a>
</p>
<p align="center">
  <a href="https://github.com/Alvinagustus/bugboing"><img src="./assets/card-bugboing.svg" width="49%" alt="bugboing" /></a>
</p>

<p align="center">
  <a href="https://spillway-base.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-SPILLWAY-4ADE80?style=for-the-badge&labelColor=090F1D" alt="Spillway live demo" /></a>
  <a href="https://usegifty.netlify.app"><img src="https://img.shields.io/badge/LIVE_DEMO-GIFTY.-FB923C?style=for-the-badge&labelColor=090F1D" alt="Gifty live demo" /></a>
  <a href="https://aegispolicy.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-AEGIS-60A5FA?style=for-the-badge&labelColor=090F1D" alt="Aegis live demo" /></a>
  <a href="https://overclockgame.vercel.app"><img src="https://img.shields.io/badge/PLAY_DEMO-OVERCLOCK-A78BFA?style=for-the-badge&labelColor=090F1D" alt="Overclock live demo" /></a>
</p>

---

### Past Builds & Archive

<p align="center">
  <a href="https://github.com/Alvinagustus/aegis"><img src="./assets/card-aegis.svg" width="49%" alt="Aegis" /></a>
  <a href="https://github.com/Alvinagustus/Overclock"><img src="./assets/card-overclock.svg" width="49%" alt="Overclock" /></a>
</p>
<p align="center">
  <a href="https://github.com/Alvinagustus/Unclesprite"><img src="./assets/card-unclesprite.svg" width="49%" alt="Unclesprite" /></a>
  <a href="https://github.com/Alvinagustus/provider-endpoint-healer"><img src="./assets/card-peh.svg" width="49%" alt="provider-endpoint-healer" /></a>
</p>

> *Note: Projects listed here are hackathon and builder-quest builds (including Base Builder Quest, Netlify Unwrapped, KaneCLI, and past NEAR hackathons), not production software. Onchain builds (Spillway, Aegis, Overclock) run on testnets only (Base Sepolia / NEAR Testnet) and are unaudited.*

---

<details>
<summary><b>Selected Architecture Notes (Spillway v3 · Gifty. · Aegis)</b></summary>
<br />

#### Spillway (Base Builder Quest: Stocks Maxxing Season)
- **Treasury Engine (`SpillwayTreasury.sol` v3 on Base Sepolia `0x9fb2...86a2`):** Three-stage revenue waterfall (locked USDC `operatingReserve` floor -> 50% automatic debt service -> B20 stock overflow), Chainlink `IAggregatorV3` 24h staleness guard (`StaleOraclePrice`), `1%` oracle-bounded venue slippage ceiling (`ExcessiveVenueSlippage`), and `< 30%` LTV working-capital credit line.
- **Base Mainnet B20 Telemetry:** Live single-multicall reads across all 10 Coinbase B20 precompiles (`decimals = 8`, active `uiMultiplier()` such as `SNDKc` `8.00x`, `pausedFeatures()`, `PolicyRegistry`) and 10 Chainlink NAV feeds.
- **x402 v2 & Bounded AI:** `$0.10` EIP-3009 reference intel endpoint with full-payload canonical EIP-191 attestation + expiry verification, fail-closed strategist, ERC-8021 Builder Code (`bc_p16u0hwo`), gasless testnet `MockUSDC` faucet, and 5-tab judge console.

#### Gifty. (Netlify Unwrapped: Week 1)
- Persistent single-runtime **Netlify Server** (`Express` + `ws`) with zero-drop `onShutdown` (`1012` auto-reconnect), `@netlify/blobs` snapshots, SSRF-hardened link scraper, and 25/25 passing tests + Playwright E2E.

#### Aegis (NEAR Chain Signatures)
- Contract-bound MPC signing via cross-contract calls tying ETH/BTC transfer authorization to on-chain spending limits, timelocked admin controls, guardian vetoes, and AI risk review.

</details>

---

### Core Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=solidity,rust,ts,py,nodejs,react,vite,linux,git,github,docker,vscode&theme=dark" alt="Core technology stack" />
</p>

<p align="center">
  <code>Base / EVM</code> · <code>NEAR</code> · <code>x402</code> · <code>Hardhat</code> · <code>viem</code> · <code>WebSockets</code>
</p>

---

<p align="center">
  <a href="https://x.com/AlvinAgustus">X (@AlvinAgustus)</a> ·
  <a href="https://spillway-base.vercel.app">Spillway Live</a> ·
  <a href="https://usegifty.netlify.app">Gifty Live</a> ·
  <a href="https://aegispolicy.vercel.app">Aegis Live</a>
  <br /><br />
  <sub>Comet-blue palette inspired by Hoshimachi Suisei.</sub>
</p>
