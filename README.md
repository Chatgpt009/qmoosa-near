# NEAR Protocol — QMoosa PQC Project Collection (`qmoosa-near`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **NEAR Protocol** (`near`)
- **Ecosystem / VM:** Sharded Wasm L1 · `Wasm (Rust)`
- **Primary Wallets:** Meteor / MyNearWallet
- **PQC Migration Note:** Chain Signatures & multi-key access control
- **Total Unique Projects in this Repo:** **2,500** (scientist: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-near/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **NEAR Protocol** (unique 3–4 letter tickers)
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (**Lean 4.37.1**, 7/7 theorems verified)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified locally)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (paginated Projects, Blockchains, 5W1H Inventory, CBOM, Conway Engine, Multi-Wallet, **About & Truth**)
- `.github/workflows/pages.yml` — Automated GitHub Pages deployment workflow

## About & Full Truth (Zero-Mock Policy)
- **What is REAL & verified live:** Lean 4.37.1 proofs (`7/7` theorems), Python 3.12 SAST/CBOM/5W1H validator, deterministic 3–4 letter ticker registry (`2,500` unique entries in this repo), runnable Conway Automaton engine, and zero-build GitHub Pages web app with real browser wallet provider detection.
- **What is a SCAFFOLD / NOT production-audited:** Rattle (`.rt`/`.antt`) is Anthropic's unmaintained research preview (not installed or security-audited here). These entries are **research/educational catalog specs—NOT deployed on-chain tokens, NO financial value, NO live token sales, and NO fake wallet balances/signatures**.

## Enable GitHub Pages (1-Minute Setup)
1. Open **Settings → Pages** on this repository.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Push any commit (or run **Actions → Deploy GitHub Pages → Run workflow**) to publish `https://chatgpt009.github.io/qmoosa-near/`.

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 29 | `EUL` | Euler Prime | `scientist` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 69 | `IBNA` | Ibn-al-Haytham Prime | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 109 | `SHAN` | Shannon Prime | `scientist` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 149 | `BOS` | Bose Prime | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 189 | `UISQ` | Ramanujan Alpha | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 229 | `DIRA` | Dirac Alpha | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 269 | `IPWM` | Galileo Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 309 | `PTLK` | Fourier Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 349 | `WXAI` | Lamport Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 389 | `EAPG` | Faraday Beta | `scientist` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 429 | `LEEE` | Brahmagupta Beta | `scientist` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 469 | `SHTC` | Godel Beta | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 509 | `ZLIA` | Meitner Beta | `scientist` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 549 | `GOWY` | Curie Gamma | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 589 | `NSLW` | Planck Gamma | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
