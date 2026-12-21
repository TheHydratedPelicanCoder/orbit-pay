# AGENTS.md — OrbitPay Engineering & Run Guide

This file documents the workspace layout, team lane boundaries, security invariants, and exact run commands for both human collaborators and AI coding agents working on **OrbitPay** (Stellar Hacks: Full Orbit).

---

## How to Run

### Prerequisites
- Node.js `>= 20` and `npm`
- *(Optional, for Soroban contract changes only)* Rust (`stable` + `wasm32v1-none`) and `stellar-cli` (`v30.1.0+`)

### Single-Command Local Dev
```bash
npm install
npm run dev
```
- **API Gateway:** `http://localhost:4020` (auto-provisions a Friendbot-funded Stellar Testnet merchant if `STELLAR_RECIPIENT_PUBLIC_KEY` is omitted)
- **Web Dashboard:** `http://localhost:5173` (proxies `/api/*` to `:4020` locally; uses `VITE_API_BASE_URL` in production)

### Automated Tests & Production Build
```bash
npm run build
npm test
```

### Standalone Live Testnet CLI Agent
With `npm run dev` running in one terminal:
```bash
npm run demo:cli
```

---

## Workspace & Lane Boundaries (Avoid Merge Clashes)

| Lane | Owner / Scope | Directory | Notes |
| --- | --- | --- | --- |
| **Lane A** | Soroban Smart Contract | `contracts/agent-vault/`, `scripts/` | Protocol 30 (`soroban-sdk v30.1.0`). Deployed Hardened Testnet ID: `CAJONEJXXVE64YQCIHJNLYIGIDPGH6OSR4DKGHM4W6IOMYM5OYA5NJMB` |
| **Lane B** | Protocol & API Gateway | `packages/mpp-core/`, `server/` | Express HTTP 402 gateway, HMAC challenge auth, Horizon Testnet verifier, live Mainnet telemetry & account auditor |
| **Lane C** | Web Dashboard & UX | `web/` | React 19 + Vite UI, live wire inspector, SDK snippets, responsive layout |

### Branching Convention
- Create a feature branch per lane (`feat/web-...`, `feat/server-...`, `feat/contract-...`) and open a PR into `main` so teammates don't overwrite each other.
- Append notable milestones, tx hashes, or decisions to `DEVLOG.md`.

---

## Security & Architecture Invariants (Do Not Break)
1. **Payments are Testnet-only (`stellar:testnet`):** Never prompt users for Mainnet private keys. Read-only Horizon telemetry (`stellar-intel.ts`) and the On-Chain Account Auditor may read Mainnet or Testnet safely.
2. **Never expose secret keys:** Agent `secretKey` values stay strictly inside server memory; never serialize them into HTTP responses, logs, or commits.
3. **HMAC-bound challenges + Replay Lock:** Every 402 challenge ID (`mpp_<12hex><8hmac>`) is verified with `timingSafeEqual` and locked single-use by both `challengeId` and `txHash` (`HTTP 409 Conflict` on replay).
4. **CORS headers:** Always expose `WWW-Authenticate` and `Payment-Receipt` via `Access-Control-Expose-Headers`.

---

## Lane A Status (2026-12-19, merged via PR #7 & redeployed)

- **`@orbit-pay/mpp-core`:** hardened and fail-closed. Existing exports and signatures are unchanged, so `server/` still compiles and passes its tests. New additive exports: `isChallengeExpired`, `challengeMemoMatches`, `MAX_STROOPS`, `MAX_MEMO_TEXT_BYTES`, and policy code `INVALID_POLICY`. Parsers return `null` instead of throwing. `xlmToStroops` rejects float drift, scientific notation and sub-stroop precision, so pass decimal strings or numbers rounded with `toFixed(7)`. Expiry is not checked at parse time; call `isChallengeExpired`.
- **`AgentVaultContract`:** `NotOwner = 7` and `NonceOverflow = 8` added, owner-only policy updates that preserve `spent`, persistent `ChallengeUsed` with TTL extension. `cargo test` has 10 tests. **Redeployed live on Stellar Testnet as `CAJONEJXXVE64YQCIHJNLYIGIDPGH6OSR4DKGHM4W6IOMYM5OYA5NJMB`.**
- **Gotchas:** `cargo test` regenerates `contracts/agent-vault/test_snapshots/`. Persistent contract entries incur rent and can be archived.

## Lane C (`web/`) Agent Notes
- Run web checks from the repo root: `npm -w web test` (vitest + testing-library) and `npm -w web run build`.
- Tests mock `fetch` with `vi.stubGlobal`. Never call the live API or Stellar from tests or screenshots.
- `web/src/` layout: `App.tsx` (state + handlers), `types.ts`, `api.ts`, `format.ts`, `components/` (WalletCard, PolicyCard, EndpointsCard, Inspector, Ledger), each with a `*.test.tsx`.
- API calls in `App.tsx` go through `requestJson` / `readJson` (`web/src/api.ts`); never call `res.json()` directly. Failed `/api/status` polls drive the "API server offline — retrying…" notice (`pollFailures` state). Test it with `vi.useFakeTimers` and a mocked `fetch`.
- `web/src/wire.ts` holds pure header decoders (base64url, `WWW-Authenticate`, `Authorization`, `Payment-Receipt`); they never throw (return `null`) and must not import `@orbit-pay/mpp-core`. `components/WireTrace.tsx` prefers the server's `decodedChallenge` / `decodedCredential` / `decodedReceipt` and falls back to decoding the raw header.
- `Inspector.tsx` tabs use the ARIA tabs pattern (ids `inspector-tab-<id>`, panel `inspector-panel`, roving tabindex, arrow keys select). Keep it when adding a tab: add it to the `TABS` array. Banner live regions in `App.tsx` stay mounted even when empty so announcements work.
- Only edit `web/` (plus `DEVLOG.md` and `AGENTS.md`). Needs for other lanes go in `web/LANE_C_NOTES.md`.
- Deploy: `VITE_API_BASE_URL` is baked in at build time (public, never a secret). Steps for Vercel and Cloudflare Pages are in `web/LANE_C_NOTES.md`.
- Settings: contract ID, RPC address, network passphrase and API address come only from `VITE_` variables via `web/src/config.ts`; never hardcode them in `web/src`. Add a setting in `web/.env.example`, `config.ts` and `web/LANE_C_NOTES.md`, then run `npm -w web run check:settings`.
- Product name: change `PRODUCT_NAME` in `web/src/brand.ts` only (currently `StroopGate`). Never type the product name in JSX or `index.html` (use `%PRODUCT_NAME%`). Package names, folders, setting names and URLs keep their own names.
- Explorer links: build them only with `ExplorerLink` / `web/src/explorer.ts` (Testnet account, contract, tx paths, `rel="noopener noreferrer"`) from values the API returns; never hardcode IDs or hashes. The page shows `—` with no link when a value is missing. `web/README.md` names every script it uses and `web/src/readmeScripts.test.ts` checks them.
- Shared UI (day 5): use `StatusBadge`, `CopyButton`, `ShortId` and the CSS tokens (`--space-*`, `--text-*`, `--status-*`) instead of new one-off styles; status colors and the 767px Ledger cards are tested (`sharedStyles.test.ts`, `stackedLedgerCss.test.ts`). Raw network error text is shown through `web/src/errors.ts` (`plainError`). The notes cite source lines: after moving code, update the citations (`apiWakeupNotes`, `wordingList`, `demoPath`, `uiAudit` tests fail otherwise).
- Wording: if you add or change UI text that mentions mainnet, audit or auditor, update the "Wording for Glory" list in `web/LANE_C_NOTES.md` in the same change (`web/src/wordingList.test.ts` fails otherwise).

## Lane B (`server/`) Status (2026-12-19, merged via PR #9)

- `isChallengeExpired` and `challengeMemoMatches` are WIRED in `server/src/mpp-middleware.ts` (402 `challenge_expired` / `memo_mismatch`). Verifiers must return the on-chain `memo`; `stellar.ts` only accepts `memo_type === 'text'`.
- Render builds with `npm ci --include=dev` (`NODE_ENV=production` omits devDependencies, so `tsc` and `@types/node` would be missing for `packages/mpp-core`); follow-up (still open): declare `@types/node` in `packages/mpp-core/package.json`; this also needs a `package-lock.json` update (the lockfile mirrors that workspace's devDependencies, so `npm ci` would fail otherwise). CI now also runs `npm -w web run check:settings`. Root `npm test` also runs the `web` Vitest suite (CI builds first).
- Deploy config is fail-closed: outside `NODE_ENV=development` the server refuses to start without explicit `CORS_ORIGIN` (comma-separated, no `*`) and `MPP_SECRET_KEY`. Under `npm run dev`, `NODE_ENV` defaults to `development` unless exported in the shell; a `NODE_ENV` value inside `.env` is ignored there because `server/scripts/dev.mjs:5` sets it before `dotenv/config` loads at `server/src/index.ts:1`. Setting `NODE_ENV=development` in `.env` only applies when running `tsx src/index.ts` directly. `GET /health` exists, the server binds `0.0.0.0`, and `TRUST_PROXY_HOPS` defaults to 1.
- Render env var names: `NODE_ENV`, `STELLAR_NETWORK`, `STELLAR_HORIZON_URL`, `MPP_SECRET_KEY` (generated), `CORS_ORIGIN` (`sync: false`; placeholder `https://pending-web.invalid` until the web URL is shared), `STELLAR_RECIPIENT_PUBLIC_KEY` and `ORBIT_VAULT_CONTRACT_ID` (`sync: false`). Gateway state is in-memory only.
- The read-only Mainnet telemetry/auditor stays; only payment settlement is Testnet-only.
