## Summary

Rarebox shows US market prices. This adds an optional box with what a raw Pokémon card sells for in the UK, in pounds, for collectors who buy and sell there. We make WhatTrack, where the prices come from, and we built this change with Claude Code.

Your guide asks for an issue first for bigger changes. We went straight to working code so you can judge the real thing. If it does not fit Rarebox, just close it.

- **Off by default.** Without a key nothing is requested and nothing is shown. A collector switches it on with their own free WhatTrack API key under Settings → Price Data Sources.
- **What is sent.** When that collector opens a Pokémon card: its set, number and language, and its name if those find too much. It goes from the browser straight to WhatTrack. No quantities, purchase prices or shelf contents, and no Rarebox server in between.
- **Display only.** Shelf values, price history, alerts, snapshots, exports and backups do not change. Pounds are not converted or added to dollar totals.
- **Exact printing or no price.** Set, number and name must point to exactly one card. A shelf copy only shows the price of its saved variant. Shadowless, Master Ball and other patterns get no box.
- **Label.** Each price says "UK sales" or "Estimate". The box links to our site, which our free plan asks for.
- **Limits.** The free plan has 100 requests a day and 10 a minute, with prices a day old. Usually one request per opened card, kept for 12 hours. A reached limit pauses further requests.

The spec is in `docs/harness/specs/uk-prices-whattrack.md`.

**For you to decide:** we added WhatTrack to the third-party lists in Terms and Privacy, because the browser contacts it once a key is saved. Please check that wording. We did not touch the version or the "last updated" dates.

## Type of change

- [x] Feature

## Agentic engineering checklist

- [x] I read the relevant files and traced touched symbols before editing.
- [x] I did not remove or degrade existing features without explicit direction.
- [x] I checked whether this affects user data, imports, backups, snapshots, or IndexedDB. Answers are cached in the existing `state` table under `uk:`, with no schema change. The key is in `localStorage` and in no backup or device transfer.
- [x] Search/browse still works before background preload finishes, or this PR does not touch search/preload.
- [x] External API calls are cached/batched/timed out and degrade gracefully, or this PR does not touch APIs.
- [x] UI changes follow Tactile tokens, hard-shadow/press rules, mobile touch targets, and no horizontal scroll.
- [x] User-facing copy says "shelves" instead of "portfolios" where applicable.
- [x] I updated AGENTS.md, docs, skills, or evals if this PR taught a durable lesson.

## Verification

- [x] `npm run eval:harness`: all pass, including the new `scripts/evals/uk-prices.mjs`. `npm run eval:danger`: no danger-zone files touched.
- [x] `npm run build`: passes (Node 22.24.0)
- [ ] `npm run smoke:browser`: `browser-smoke`, `local-sync-race-smoke` and `restore-quota-smoke` pass. `deck-share-smoke` usually times out on our machine at line 199 (waiting for a card image), in the same way on `main` without this change, so please rely on your CI for that one.
- By hand in Chrome at 1280, 390 and 280 px: no key, a refused key, a right key, English and Japanese cards in search, two shelf cards, removing the key.
- Matching: every English and Japanese card in Rarebox Data run through our search and compared with a card list we had checked before. No card got a different match.
- A few lookups against a test copy of our API.

## Caveats / unverified areas

- Our API answers browser requests from `https://rarebox.io` only. On a preview deployment or localhost the box says "WhatTrack could not be reached". For that reason we could not test it on rarebox.io itself.
- Older Japanese cards without a printed number, and a few promo sets, are not matched yet and show no box.
- The WhatTrack answers in the screenshots are samples, and the price history is empty because the test did not load it.

## Screenshots

**Card in search**

<img src="https://raw.githubusercontent.com/tmhensler/rarebox/pr-screenshots/card-Lugia-desktop.png" width="720">

**Card on a shelf**

<img src="https://raw.githubusercontent.com/tmhensler/rarebox/pr-screenshots/shelf-desktop.png" width="720">

**Settings**

<img src="https://raw.githubusercontent.com/tmhensler/rarebox/pr-screenshots/settings-desktop.png" width="720">

**Phone: card**

<img src="https://raw.githubusercontent.com/tmhensler/rarebox/pr-screenshots/card-Lugia-mobile.png" width="300">

**Phone: settings**

<img src="https://raw.githubusercontent.com/tmhensler/rarebox/pr-screenshots/settings-mobile.png" width="300">

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01LPYFEye6VBufX6EbbtFtJq
