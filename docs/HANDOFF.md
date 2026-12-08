# Handoff — how to resume Vitamine D

*Written 2026-11-24 when work was paused after milestone M1. Read this first, then [SPEC.md](SPEC.md). Everything needed to continue is in this repository; nothing depends on a previous chat.*

## 1. Where things stand (one minute)

| | State |
|---|---|
| Spikes S1–S4 (de-risking) | ✅ all done, all verdict GO: [S1](spikes/S1-shadow-renderer.md) · [S2](spikes/S2-horizon-profiles.md) · [S3](spikes/S3-terrace-positions.md) · [S4](spikes/S4-pipeline-hosting.md) |
| **M1 Shadows on Brussels** | ✅ built, tested, pushed (commit `4caae5c`, CI green): [result](M1-shadows-on-brussels.md). **Phone test not done** (owner chose to skip for now) |
| S5 Panoramax photos spike | ⏳ not started (small; fits inside M2) |
| **M2 "Sun now"** (suggestions) | ⏳ **next**, not started. This is the heart of the product |
| M3 Community · M4 Seasons/shade/open data · M5 Launch | ⏳ not started ([SPEC §11](SPEC.md#11-delivery-plan)) |

The app today: a static, mobile-first PWA that shows live shadows of every building and tree in Brussels, with a time scrubber, date picker, "Now", play, address search, locate-me, 5 languages, offline shell. It does **not** yet suggest places.

## 2. The product in five lines
- **Name:** Vitamine D. **Goal:** answer "where can I sit outside in the sun, near me, now (or at a chosen time)?" by **suggesting** places, unlike jeveuxdusoleil, which is a manual map.
- **Launch area:** Brussels-Capital Region. **Languages:** FR, NL, EN, DE, ES. **Mobile first**, PWA.
- **Sun only** (geometric shadows from 2021 LiDAR); no weather in v1.
- **Hard rule: nothing may cost money.** No paid service, no card on file, no purchased domain, no LLM/API with a bill. Prefer services that throttle instead of billing.
- **No monetisation planned** (a "buy me a coffee" link is a grey area on Vercel Hobby, see [SPEC §13](SPEC.md#13-legal--licensing-notes)). **The owner is the only moderator.** No requests to the communes.

## 3. About the owner and how to work with them
- Owner: Eloi, Brussels. Mac (Apple M3, **only ≈16 GiB free disk**), **Pixel 8** (Chrome), uses VS Code, Chrome and Brave.
- Not a specialist in web graphics or tooling. **Explain jargon in plain words** (they asked "what is a spike?", "what is the smoothing?", "why is Brave different from Chrome?") and keep answers short.
- Prefers **structured choices** over open questions, and said: *"use option 1 for all the questions without answers"*, so when a question is not answered, take the first (recommended) option. Often says "do whatever you think is best" or "go" to approve a recommendation.
- Wants things **verified**, not assumed (screenshots, measurements, tests), and honest limits stated.
- Ask before: new logins/deploys on Cloudflare, anything public, anything that could cost money.
- Git: the owner's repo is public, `https://github.com/Caspaaa/vitamine-d`, branch `main`. The local git identity is already configured. Commit messages end with the trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` when an AI wrote them.

## 4. Repository map
```
README.md                      run / check / build instructions
docs/SPEC.md                   master spec (product rules §3, stack §5, engines §6, data §7, architecture §8,
                               terraces §9, backlog §10, plan §11, tests §12, legal §13, risks §14)
docs/M1-shadows-on-brussels.md what M1 built, how it was verified, limits, not-tested list
docs/spikes/S1…S4 *.md         spike results (numbers and decisions)
apps/web/                      Next.js 16 static export: src/components (AppShell, MapView, TimePanel, SearchBox,
                               LocaleSwitcher), src/lib (config, urlState, geo, photon), src/messages/{fr,nl,en,de,es}.json,
                               sw/sw.template.js (service worker), scripts/, e2e/ (Playwright)
packages/sun/                  sun position + Brussels time handling (suncalc), 18 tests
packages/shadow/               WebGL 2 shadow engine: window.ts (ring-buffer maths), tiles.ts, heightWindow.ts (GPU),
                               shadowProgram.ts (shader), shadowMask.ts, shadowLayer.ts (MapLibre layer),
                               harness/ (GPU test world), e2e/
spikes/                        s1-shadow, s2-horizon, s3-terraces, s4-pipeline: experiments with their own tooling.
                               Reusable code for M2 lives here (see §7)
.github/workflows/             ci.yml (typecheck, tests, build) · s4-tiles.yml · s4-snapshot.yml
```
Workspace: pnpm 12 monorepo (`apps/*`, `packages/*`); spikes are outside it. TypeScript 7, Vitest 5, Playwright 1.65, Next 16.4, React 19, MapLibre GL 6, Tailwind 4, `use-intl` (ICU messages).

## 5. Getting a working environment back

Prerequisites: Node 22+, pnpm 12, Python 3.13 (for the data pipeline only), a GPU-capable browser.

```bash
pnpm install
pnpm typecheck && pnpm test                        # 58 unit tests
pnpm --filter @vitamine/shadow e2e                 # GPU harness (needs: pnpm exec playwright install chromium)
```

**The height tiles are not in git** (≈233 MB, 9,862 files, git-ignored). To run the real app you must rebuild them once:
```bash
cd spikes/s4-pipeline                              # python = a venv with requirements.txt installed
python fetch_raw.py --kind dsm dtm --codes all     # 4.5 GB, resumable, ≈ 13 min on the Mac
python build_tiles.py --kind dsm dtm               # → out/{dsm,dtm}/17/x/y.png + index.json, ≈ 2 min
cd ../.. && pnpm --filter @vitamine/web data:link  # dev only: symlinks the tiles into the dev server
pnpm dev                                           # http://localhost:3000
pnpm --filter @vitamine/web exec playwright install chromium webkit   # once, then: pnpm --filter @vitamine/web e2e
```
Delete `spikes/s4-pipeline/data/raw` afterwards if disk is tight (3 GB; the tiles are enough to run). The S1 virtualenv (`spikes/s1-shadow/.venv`) is git-ignored; recreate one and `pip install -r spikes/s4-pipeline/requirements.txt`. Spike S2/S3 tools need `npm install` in their folders. Place snapshot (`spikes/s4-pipeline/snapshot/`, git-ignored) is rebuilt with `seed_places.py --fetch-venues` then `horizons.mts` (see [S4 "Reproduce"](spikes/S4-pipeline-hosting.md)); the `S4 snapshot` workflow also produces it as a build artifact.

**State of external things (as of the pause):**
- GitHub: public repo above; CI green on `4caae5c`. No secrets in the repo.
- Cloudflare: the S4 test project was **deleted** and `wrangler` is **logged out**. No real hosting project exists yet. `TILES_URL` (repo variable used by `s4-snapshot.yml`) is **not set**; the workflow falls back to the deleted test URL.
- Supabase, Vercel: **no project created**. Nothing is deployed anywhere.
- Locally: no servers running; the dev tile link `apps/web/public/data/urbis-2021` points at `spikes/s4-pipeline/out`.

## 6. Decisions already made (do not reopen without a reason)
- **Stack** ([SPEC §5](SPEC.md#5-chosen-stack)): Next.js static export + MapLibre + OpenFreeMap basemap; Photon search; Panoramax photos; Supabase Free (auth Google first, Postgres/PostGIS, RLS) for contributions only; **static data on Cloudflare Pages Free** (R2 dropped: it can bill); app host Vercel Hobby vs Cloudflare Pages still **open** (decide before the donation link, [SPEC §13](SPEC.md#13-legal--licensing-notes)); data jobs on free GitHub Actions or the Mac.
- **Shadows:** exact hierarchical ray traversal on the GPU over z17 height tiles (0.75 m/px); streaming through a 16 × 16-tile ring buffer; layer drawn under labels with **opaque** 3D buildings; **never decode data through a canvas or `readPixels`** (Brave randomises canvas reads: wrong heights, streaks. The rule is in SPEC risk R13).
- **Place ranking:** horizon profiles (144 directions × 1 byte, precomputed per sample point, evaluated in the browser): sunny = ≥ 50 % of a 3 × 3 point grid lit, hysteresis down to 35 %, windows ≥ 30 min, gaps ≤ 5 min merged; score `0.55·sun + 0.30·near + 0.15·quality`; travel = straight line × 1.3 ÷ speed ([SPEC §3](SPEC.md#3-key-product-rules)).
- **Terraces:** seeded automatically (method A: 12 × 6 m rectangle on the free side of the nearest facade, ≈ 3 m error, ≈ 89 % of sun-minutes right), always labelled "estimated"/approximate; fixed by humans (≈ 1 m, ≈ 96 %) via a community editor (M3) and a bootstrap review of the top ≈ 200 ([SPEC §9](SPEC.md#9-terrace-positions-the-hard-data-problem)). Satellite/aerial view only inside the editor.
- **Time:** UTC internally, Europe/Brussels for display, 24-hour clock everywhere.
- **Privacy:** the user's position never leaves the device; no trackers; search sends only typed text to Photon.

## 7. What to do next: M2 "Sun now"

Goal (from [SPEC §11](SPEC.md#11-delivery-plan)): *place import, terraces seeded with method A, horizon profiles, `packages/sun` ranking, cards with sun windows (approximate wording for `seeded`), opening hours, walk/bike, place detail with photo.* Suggested order, each step testable on its own:

1. **Publish the data (needs the owner).** Create the real Cloudflare Pages project(s) for tiles + place snapshot (the owner runs `wrangler login`; follow the deploy notes in [S4](spikes/S4-pipeline-hosting.md): `404.html`, `_headers` CORS + immutable caching, ≤ 20,000 files, ≤ 25 MiB each, plain `z/x/y` files). Set the `TILES_URL` repo variable. This also unlocks the **phone test** (HTTPS) that M1 still owes.
2. **Port the sun-window logic to `packages/sun`** from `spikes/s2-horizon/` (horizon loading and evaluation, window finder with hysteresis, ranking per SPEC §3.1–3.2), with Vitest tests that reproduce S2's numbers (0.76 % point-minutes wrong; edge error median 2 min). Pure TypeScript, no DOM/canvas, so it runs in a Web Worker and in Node.
3. **Load the place snapshot in the app** (`snapshot/places/15/x/y.json`, 204 files, 863 B per terrace; format written by `spikes/s4-pipeline/horizons.mts`), only for the tiles near the viewport; evaluate nearby places in a worker for the chosen time.
4. **UI:** bottom sheet with the best three cards ("Sunny now · 2h35 left · 6 min walk · open until 23:00"), sort Best/Closest/Longest, walk/bike toggle, markers on the map, empty-state ("Next sun: …"), place detail with the day timeline bar. Seeded terraces use approximate wording ("sunny until about 15:30"). All new texts go in the 5 catalogs (a test enforces identical keys and placeholders).
5. **Opening hours:** pick and licence-check an OSM `opening_hours` parser ([SPEC §5, marked **[?]**](SPEC.md#5-chosen-stack)).
6. **S5 (Panoramax photo by azimuth) inside M2** for the place detail; attribution is required (CC-BY-SA).
7. Tests: unit (ranking), e2e on a fixed time/position with a small fixture snapshot, update the M2 result doc and SPEC.

Done when: from a position in Brussels at a chosen time, the app shows the top suggestions with correct, honestly-worded sun windows, on a real phone.

## 8. Lessons that will save you time
- **Brave ≠ Chrome for WebGL data:** same engine, but Brave's "farbling" alters canvas/`readPixels` reads. Keep data off canvases (done in `png.ts`).
- **Cloudflare Pages quirks (tested):** no range requests; a missing file returns **200 + HTML** unless there is a `404.html`; `_headers` rules **add up** (`! Header` detaches); CORS preflight answers 405; 20,000-file and 25 MiB limits are hard. Keep only one tile version published.
- **GitHub runners are IPv4-only;** public Overpass servers were flaky from CI, so the venue extract is cached; public-repo cron jobs are disabled after 60 idle days (needs a second keep-alive).
- **MapLibre 6:** ships an ES-module worker + shared chunk that must be served (`scripts/copy-vendor.mjs` + `setWorkerUrl`); attribution is a `<details>` (use the `open` attribute); the Liberty style needs a `styleimagemissing` handler; `highway-shield` filter warnings are upstream and harmless.
- **Shadow layer is hidden below zoom 15** and covers ≈ ±800 m around the map centre. Tests that open the map lower never reach state `ready`.
- **Service worker:** needs the data URL stamped in (`stamp-sw.mjs` reads `NEXT_PUBLIC_DATA_URL`); production only. Tiles are cache-first (the URL is versioned `urbis-2021`).
- **Playwright headless needs SwiftShader flags** for WebGL 2 (see both `playwright.config.ts`); keep the e2e tests on `/en/` URLs with an explicit `t=` for deterministic shadows.
- **`next dev` rewrites `apps/web/AGENTS.md`** (a notice that Next 16 differs from older versions: read `node_modules/next/dist/docs/` before changing Next APIs). It is committed on purpose.
- **`.gitignore` patterns with a slash in the middle are anchored to the repo root**: use full paths (`apps/web/public/vendor/`).
- **The browser tool/headless viewport can misreport its size;** set it explicitly and wait for the debounced URL sync (300 ms) before reading the address bar.
- Time-box experiments and write down the result (numbers + verdict) before moving on; that is how the spikes were run and the owner values it.

## 9. Open decisions for the owner
1. App host: Vercel Hobby (free, non-commercial) or Cloudflare Pages/Workers (free, no commercial clause found) — needed before adding a donation link.
2. Donation link yes/no (plain external link, no gating).
3. Open-dataset licence: ODbL recommended (the data derives from OSM).
4. When to run the **Pixel 8 / iPhone test** of M1 (needs an HTTPS preview: a temporary Cloudflare quick tunnel from the Mac, or the real Pages projects).
5. Whether to do S5 before or inside M2 (recommended: inside).

## 10. A prompt to resume with another AI model
> I am building **Vitamine D**, a free mobile web app that shows live sun/shadow in Brussels and will suggest sunny terraces. The repository is `Caspaaa/vitamine-d` (cloned at the current directory). Read `docs/HANDOFF.md`, then `docs/SPEC.md` and `docs/M1-shadows-on-brussels.md`. Rules: nothing may cost money; explain jargon simply; ask me before logging in anywhere, deploying, or publishing; verify with tests and screenshots, not assumptions. Start by re-creating the environment (HANDOFF §5), run `pnpm typecheck && pnpm test`, then propose a plan for **M2 "Sun now"** following HANDOFF §7 and ask me the questions in §9 that block it.
