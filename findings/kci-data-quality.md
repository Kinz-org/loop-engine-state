# KCI data quality — analyst findings

Updated by the `kinz-competitor-analyst` scheduled task. Same headings every
run so diffs are meaningful; counts first, then the specific rows that changed.

## Run: 2026-12-29

**Fresh data.** The 2026-12-28 scheduled scrape (run 52261137270, `main` at
dd4e412) succeeded in all three jobs and refreshed the `weekly-scrape-data`
release: "Last updated 2026-12-28 09:30 UTC" (about 15 hours old at check
time). **The 2026-12-22 market-watch run did not happen**, so the
2026-12-21 snapshot was never checked (its scrape run 50755911538 was green;
the release now holds only the 12-28 DB). Changes below are against the
2026-12-15 run (2026-12-14 data), two weeks back.

### State
- Competitors: 77 total, 77 active, 49 active with a website. *(unchanged)*
- Products: **1,293** (1,264 priced), across 8 of 77 competitors.
  *(was 1,288 / 1,259 across 8)*
- Price history: 1,264 rows, one snapshot (2026-12-28). *(still no history
  carried across weeks)*
- Newest `products.scraped_at`: 2026-12-28 10:19 (as stored). *(new week)*
- Catalogues: BIO TUNISIA MAHDIA 1,035 (+8), BAHIA COSMETIC 98, HERBÉOS 77
  (−5), FLORAISON 43 (+2), Asmin 15, BAYA BEAUTY 13, BIO VALLEY 7, AZATIM 5.
  BIOMED and AGROLINE still absent.

### Scrape coverage
- `scraping_logs`: 25 rows, all 2026-12-28, 10 `success`, 15 `failed`
  *(unchanged split)*. All 25 are batch-1 competitors.
- Failures: 11 `NS_ERROR_UNKNOWN_HOST` (**BIO GATRANA new**, BIOMED left
  the list), 1 timeout (HERBES DE TUNISIE), 1 `NS_ERROR_NET_RESET` (GREEN
  ALOE), 1 parked domain (HEAVENLY BIO), **new: LABO DES SENTEURS `HTTP 403`**
  (used to log a false `success` with 0 products).
- **Zero-product scrapes logged as `success`: AGROLINE (DERMAFIG) and
  BIOMED** *(changed: AGROLINE was HTTP 402 last run, now back to false
  success; BIOMED was unknown host, now resolves but yields nothing)*. Cause
  unchanged: `scripts/manual_scrape.py` ~line 280 adds
  `ScrapingLog(status="success")` unconditionally. Proposed fix
  (agent-fixable, with a test): log `status="empty"` (or `failed` with
  `error_message="0 products"`) when `result.product_count == 0`.
- 41 of 49 active competitors with a website have no products *(unchanged)*;
  24 have no `scraping_logs` row at all — still exactly the batch-2 list.
- **Batch-2 persistence bug: still present, confirmed in this week's log**
  (job 161627191970). Batch 2 scraped **359 products** — ORGANICA 136,
  KARINA 69, ECOVILLAGE 64, STÉ KINZ (kinzoils.com) 40, MELIORA 14, PUNICA
  13, TVH 11, RIVILIA 7, NURESSENCE 5 — and the published DB holds none of
  them. Cause and fix unchanged: `.github/workflows/scrape.yml` lines
  ~220-231 call `scrape_multiple_competitors()` from an inline `python -c`
  with `.offset(25)` that never saves; replace with
  `python scripts/manual_scrape.py --type web --offset 25`. (`scrape.yml`
  last changed 2026-08-02.)
- New in batch 2 (not persisted anyway): **PERFECT BIO now `HTTP 404`**
  (it gave ~126 products on 12-14) and PHYTOESSENTIA `HTTP 403`. MED EXOIL
  and NOPALISSE NATURE still `SSL_ERROR_BAD_CERT_DOMAIN`. Nothing to fix in
  code.
- Playwright: pip and `npx` both installed **1.66.1**, no mismatch. PR #7
  (fix, `hold`) still open.

### Data quality
- missing price 29 · missing category 161 · missing description 16
  *(all unchanged)* · price = 0: 0 · prices < 1 or > 1,000 TND: 0.
- Unpriced: FLORAISON 16/43 *(was 14/41)*, BIO VALLEY 7/7, BIO TUNISIA
  MAHDIA 3, HERBÉOS 2, BAHIA 1. BAYA BEAUTY now fully priced *(was 2)*.
- **Non-products with neither price nor URL: 12 rows** *(was 13)*.
  FLORAISON 7 ("Vente30%", "Dans le duo", "Dans le pack", "Dans la gamme",
  "Commandez Maintenant", "Les soins les plus choisis…", **"Épuisé" (new)**;
  "Floraison" gone), BIO VALLEY 3 (numbered marketing bullets), HERBÉOS 2
  ("Fermer", truncated SERENITY mist title). Cause unchanged:
  `src/scrapers/web_scraper.py` accepts candidates with neither price nor
  `product_url`. Proposed fix: drop such candidates before saving, with a
  test using these strings.
- Pagination regression: **not present** (no competitor at exactly 100).
- **FLORAISON cluster moved: the 350 TND cluster is gone, replaced by
  150.0 TND ×9** — and the 9 include a `/blogs/news/` post, a card titled
  "Meilleures ventes", a `/collections/offres-fin-annee` URL, a rose
  hydrolate and a single oil at the same price. Same page-level-price bug
  (a listing page's price applied to every card), now on a different page.
  Proposed fix in `src/scrapers/web_scraper.py`: when one listing page
  yields ≥5 cards with an identical price and the cards' product URLs
  differ, treat the price as page-level and drop it (set NULL), with a test
  built from these rows. BAHIA 20 ×16 / 30 ×11 / 25 ×9 and BIO TUNISIA
  MAHDIA 40.55 ×10 still look like genuine price points.
- `/blogs/` pages saved as products: 2 at FLORAISON *(unchanged)*.

### Price movements
- Not measurable: one snapshot (2026-12-28), 0 products with more than one
  recorded price.

### Workflow health
- `scrape.yml`: **2026-12-28 ✅** · **2026-12-21 ✅** · 2026-12-14 ✅ ·
  2026-12-07 ✅ · 2026-11-30 ✅. "Success" still hides the batch-2 data loss.
- `main` moved: #14 (category gap report) and #15 (UTC look-back windows)
  merged. CI on `main` (dd4e412): Tests and Lint green.

### Needing owner decision
1. **CRITICAL, unchanged: batch 2 saves nothing** — the 24 N-Z competitors,
   including KINZ's own kinzoils.com, have been missing from every weekly
   release (359 products thrown away this week). Edit the batch-2 step in
   `scrape.yml` (~lines 220-231) to
   `python scripts/manual_scrape.py --type web --offset 25`.
2. **Merge PR #7** (Playwright via `python -m playwright`): versions matched
   again, but the drift will recur.
   https://github.com/Kinz-org/kinz-competitor-intelligence/pull/7
3. Seed hygiene: 11 competitors fail on unknown hosts (batch 1), plus
   PERFECT BIO now 404 in batch 2; mark the dead ones `"is_active": false`
   in the seed and the `COMPETITORS_SEED_JSON` secret.
4. Price history: decide whether the release should keep history across
   weeks.

---

## Run: 2026-12-15

**Fresh data.** The 2026-12-14 scheduled scrape (run 49335279872, `main` at
95f34b8) succeeded in all three jobs and refreshed the `weekly-scrape-data`
release: "Last updated 2026-12-14 16:52 UTC" (about 8 hours old at check
time). GitHub queued the cron to 16:28 UTC, later than usual; no impact. The
DB is rebuilt from scratch each week, so every figure is the 2026-12-14
snapshot. Changes are against the 2026-12-08 run (2026-12-07 data).

### State
- Competitors: 77 total, 77 active, 49 active with a website. *(unchanged)*
- Products: **1,288** (1,259 priced), across **8** of 77 competitors.
  *(was 1,281 / 1,253 across 9)*
- Price history: 1,259 rows, one snapshot (2026-12-14). *(still no history
  carried across weeks)*
- Newest `products.scraped_at`: 2026-12-14 17:41 (as stored). *(new week)*
- Catalogues: BIO TUNISIA MAHDIA 1,027, BAHIA COSMETIC 98, HERBÉOS 82 (+6),
  FLORAISON 41 (+2), Asmin 15, BAYA BEAUTY 13, BIO VALLEY 7, AZATIM 5.
  **BIOMED dropped out** (was 1; now `NS_ERROR_UNKNOWN_HOST`). AGROLINE still
  absent (5th week).

### Scrape coverage
- `scraping_logs`: 25 rows, all 2026-12-14, **10 `success`, 15 `failed`**
  *(was 12/13)*. All 25 are batch-1 competitors.
- Failures: 11 `NS_ERROR_UNKNOWN_HOST` (**BIOMED new**), 1 timeout (HERBES DE
  TUNISIE), 1 `NS_ERROR_NET_RESET` (GREEN ALOE), 1 parked domain (HEAVENLY
  BIO), and **new: AGROLINE (DERMAFIG) `HTTP 402` for www.dermafig.com** —
  it used to log a false `success` with 0 products; the site now answers
  402 Payment Required (hosting likely lapsed).
- 41 of 49 active competitors with a website have no products *(was 40)*;
  24 have no `scraping_logs` row at all — still exactly the batch-2 list.
- **Batch-2 persistence bug: still present, confirmed in this week's log**
  (job 151825257192). Batch 2 scraped ORGANICA ~137, PERFECT BIO ~126,
  kinzoils.com (STÉ KINZ) ~50 on its homepage plus category pages, MELIORA,
  RIVILIA, PUNICA, TVH and others, and the published DB holds none of them.
  Cause and fix unchanged: `.github/workflows/scrape.yml` lines ~220-231
  call `scrape_multiple_competitors()` from an inline `python -c` with
  `.offset(25)` that never saves; replace with
  `python scripts/manual_scrape.py --type web --offset 25`.
- New in batch 2 (not persisted anyway): MED EXOIL and NOPALISSE NATURE fail
  with `SSL_ERROR_BAD_CERT_DOMAIN` — their certificates don't match the
  domain. Nothing to fix in code.
- **Zero-product scrapes still logged as `success`:** BIO GATRANA, LABO DES
  SENTEURS *(AGROLINE moved to failed, see above)*. Cause unchanged:
  `scripts/manual_scrape.py` ~line 280 adds `ScrapingLog(status="success")`
  unconditionally. Proposed fix (agent-fixable, with a test): log
  `status="empty"` (or `failed` with `error_message="0 products"`) when
  `result.product_count == 0`.
- Playwright: pip and `npx` both installed **1.66.0** this week, so no
  mismatch. Lines 85 and 176 still use `npx playwright install`; PR #7 (fix,
  `hold`) still open.

### Data quality
- missing price 29 *(was 28)* · missing category 161 *(unchanged)* · missing
  description 16 *(unchanged)* · price = 0: 0 · prices < 1 or > 1,000 TND: 0.
- Unpriced: BIO VALLEY 7/7, FLORAISON 14/41 *(was 12/39)*, BIO TUNISIA
  MAHDIA 3, BAYA BEAUTY 2, HERBÉOS 2, BAHIA 1.
- **Non-products with neither price nor URL: 13 rows** *(was 12)*.
  FLORAISON 7 ("Vente30%", "Dans le duo", "Dans le pack", **"Dans la
  gamme" (new)**, "Floraison", "Commandez Maintenant", "Les soins les plus
  choisis…"), BIO VALLEY 3 (numbered marketing bullets), HERBÉOS 2
  ("Fermer", plus a truncated SERENITY mist title — may be a real product
  without its link), BAYA BEAUTY 1 ("Pack Bye Bye Poux", likely real but
  unlinked). Cause unchanged: `src/scrapers/web_scraper.py` accepts
  candidates with neither price nor `product_url`. Proposed fix: drop such
  candidates before saving, with a test using these strings.
- Pagination regression: **not present** (no competitor at exactly 100).
- **FLORAISON 350.0 TND cluster up to 15** *(was 12)* — likely a page-level
  price applied to every card on a listing page. BAHIA 20 TND ×16 / 30 ×11 /
  25 ×9 and BIO TUNISIA MAHDIA 40.55 ×10 look like genuine price points.
- `/blogs/` pages saved as products: 2 at FLORAISON *(unchanged)*.
- Low outliers at BIO TUNISIA MAHDIA (3.80–4.50 TND vs 49.85 median) are
  small items, plausible *(unchanged)*.

### Price movements
- Not measurable: one snapshot (2026-12-14), 0 products with more than one
  recorded price.

### Workflow health
- `scrape.yml`: **2026-12-14 ✅** · 2026-12-07 ✅ · 2026-11-30 ✅ · 2026-11-23
  ✅ · 2026-11-16 ✅. Five green in a row; "success" still hides the batch-2
  data loss.
- `main` moved: #13 merged (market_analyzer tests). CI on `main`: green.

### Needing owner decision
1. **CRITICAL, unchanged: batch 2 saves nothing** — the 24 N-Z competitors,
   including KINZ's own kinzoils.com, have been missing from every weekly
   release. Edit the batch-2 step in `scrape.yml` (~lines 220-231) to
   `python scripts/manual_scrape.py --type web --offset 25`.
2. **Merge PR #7** (Playwright via `python -m playwright`): versions matched
   this week but the drift will recur.
   https://github.com/Kinz-org/kinz-competitor-intelligence/pull/7
3. Seed hygiene: 11 competitors now fail on unknown hosts and AGROLINE
   answers HTTP 402; mark the dead ones `"is_active": false` in the seed and
   the `COMPETITORS_SEED_JSON` secret.
4. Price history: decide whether the release should keep history across
   weeks.

---

## Run: 2026-12-08

**Fresh data.** The 2026-12-07 scheduled scrape (run 47802228342, `main` at
9f56fd4) succeeded in all three jobs and refreshed the `weekly-scrape-data`
release: "Last updated 2026-12-07 11:09 UTC" (under 1 day old at check time).
The DB is rebuilt from scratch each week, so every figure is the 2026-12-07
snapshot. No analyst run covered the 2026-11-30 scrape, so changes below are
against 2026-11-23.

### State
- Competitors: 77 total, 77 active, 49 active with a website. *(unchanged)*
- Products: **1,281** (1,253 priced), across **9** of 77 competitors.
  *(was 1,294 / 1,264 across 9)*
- Price history: 1,253 rows, one snapshot (2026-12-07). *(still no history
  carried across weeks)*
- Newest `products.scraped_at`: 2026-12-07 11:58 (as stored). *(new week)*
- Catalogues: BIO TUNISIA MAHDIA 1,027 (+2), BAHIA COSMETIC 98, HERBÉOS 76
  (−12), FLORAISON 39 (−2), Asmin 15, BAYA BEAUTY 13, BIO VALLEY 7, AZATIM 5,
  BIOMED 1 (−1). AGROLINE still absent (4th week).

### Scrape coverage
- `scraping_logs`: 25 rows, all 2026-12-07, 12 `success`, 13 `failed`
  *(unchanged)*. All 25 are batch-1 competitors.
- 40 of 49 active competitors with a website have no products; 24 have no
  `scraping_logs` row at all — still exactly the batch-2 list.
- **Batch-2 persistence bug: still present, confirmed in this week's log**
  (job 146582130579). Batch 2 scraped ORGANICA 136, PERFECT BIO 126,
  ECOVILLAGE 64, KARINA 50, STÉ KINZ 40, MELIORA 14, PUNICA 13, TVH 11,
  RIVILIA 7, NURESSENCE 5 (**466 products**, was 443) and the published DB
  holds none of them. Cause and fix unchanged: `.github/workflows/scrape.yml`
  (~lines 218-235) calls `scrape_multiple_competitors()` from an inline
  `python -c` that never saves; replace with
  `python scripts/manual_scrape.py --type web --offset 25`.
- **Zero-product scrapes still logged as `success`** (unchanged): AGROLINE
  (DERMAFIG), BIO GATRANA, LABO DES SENTEURS. Cause: `scripts/manual_scrape.py`
  ~line 280 adds `ScrapingLog(status="success")` unconditionally. Proposed
  fix (agent-fixable, with a test): log `status="empty"` (or `failed` with
  `error_message="0 products"`) when `result.product_count == 0`.
- Failures: 10 `NS_ERROR_UNKNOWN_HOST`, 1 timeout, 1 `NS_ERROR_NET_RESET`,
  1 parked/for-sale domain. *(unchanged)*
- **Playwright drift is back, harmlessly this week:** pip installed
  `playwright` 1.65.3, `npx` installed 1.65.2. No "Executable doesn't exist"
  error in either batch, so the Firefox build matched. PR #7 (fix, `hold`)
  still open.

### Data quality
- missing price 28 *(was 30)* · missing category 161 *(was 163)* · missing
  description 16 *(was 17)* · price = 0: 0 · prices < 1 or > 1,000 TND: 0.
- Unpriced catalogues: BIO VALLEY 7/7, BIOMED 1/1; FLORAISON 12/39.
- **Non-products with neither price nor URL: 12 rows** *(was 6, all
  FLORAISON)*. FLORAISON 6 ("Vente30%", "Dans le duo", "Dans le pack",
  "Floraison", "Commandez Maintenant", "Les soins les plus choisis…"),
  **NEW:** BIO VALLEY 3 (numbered marketing bullets, "1. Texture sèche…"),
  HERBÉOS 1 ("Fermer", a close button). Cause unchanged:
  `src/scrapers/web_scraper.py` accepts candidates with neither price nor
  `product_url`. Proposed fix: drop such candidates before saving, with a
  test using these strings.
- Pagination regression: **not present** (no competitor at exactly 100).
- **FLORAISON 350.0 TND cluster back up to 12** *(was 5)*; includes clear
  non-products ("Meilleures ventes", "Read about our client's experiences",
  "Deux routines éclat…") next to real items. 350 is likely a page-level price
  picked up for every card on a listing page. BAHIA 20 TND ×16 / 30 ×11 still
  look genuine.
- `/blogs/` pages saved as products: 2 at FLORAISON *(unchanged)*.

### Price movements
- Not measurable: one snapshot (2026-12-07), 0 products with more than one
  recorded price.

### Workflow health
- `scrape.yml`: **2026-12-07 ✅** · 2026-11-30 ✅ · 2026-11-23 ✅ · 2026-11-16
  ✅ · 2026-11-09 ❌ (Playwright mismatch). "Success" still hides the batch-2
  data loss.
- `main` moved: #9-#12 merged since last run (edit_competitor, social handles
  tests, KINZ price positioning report).

### Needing owner decision
1. **CRITICAL, unchanged: batch 2 saves nothing** — 466 scraped products from
   the 24 N-Z competitors (including KINZ's own site) were thrown away this
   week. Edit the batch-2 step in `scrape.yml` (~lines 218-235) to
   `python scripts/manual_scrape.py --type web --offset 25`.
2. **Merge PR #7** (Playwright via `python -m playwright`): pip and npm
   versions already differ again (1.65.3 vs 1.65.2).
   https://github.com/Kinz-org/kinz-competitor-intelligence/pull/7
3. Seed hygiene: ~10 competitors fail every week on unknown hosts; mark them
   `"is_active": false` in the seed and the `COMPETITORS_SEED_JSON` secret.
4. Price history: decide whether the release should keep history across
   weeks (AGROLINE's catalogue is gone for the 4th week in a row).

---

## Run: 2026-11-24

**Fresh data.** The 2026-11-23 scheduled scrape (run 45151378616, `main` at
4780945) succeeded in all three jobs and refreshed the `weekly-scrape-data`
release: "Last updated 2026-11-23 10:23 UTC" (under 1 day old at check time).
The run started at 09:55 UTC, about 7 hours later than usual (GitHub queued
the cron); no impact. The DB is rebuilt from scratch each week, so every
figure is the 2026-11-23 snapshot.

### State
- Competitors: 77 total, 77 active, 49 active with a website. *(unchanged)*
- Products: **1,294** (1,264 priced), across **9** of 77 competitors.
  *(was 1,304 / 1,279 across 9)*
- Price history: 1,264 rows, one snapshot (2026-11-23). *(still no history
  carried across weeks)*
- Newest `products.scraped_at`: 2026-11-23 11:13 (as stored). *(new week)*
- Catalogues: BIO TUNISIA MAHDIA 1,025, BAHIA COSMETIC 98, HERBÉOS 88,
  FLORAISON 41 (−7), Asmin 15 (−3), BAYA BEAUTY 13, BIO VALLEY 7, AZATIM 5,
  BIOMED 2. AGROLINE still absent (2nd week).

### Scrape coverage
- `scraping_logs`: 25 rows, all 2026-11-23, 12 `success`, 13 `failed`
  *(was 11/14)*. All 25 are batch-1 competitors.
- 40 of 49 active competitors with a website have no products; 24 have no
  `scraping_logs` row at all — still exactly the batch-2 list.
- **Batch-2 persistence bug: still present, confirmed in this week's log**
  (job 137622524580). Batch 2 scraped ORGANICA 132, PERFECT BIO 126,
  ECOVILLAGE 62, STÉ KINZ 40, KARINA 33, MELIORA 14, PUNICA 13, TVH 11,
  RIVILIA 7, NURESSENCE 5 (**443 products**, was 438) and the published DB
  holds none of them. Cause and fix unchanged: `.github/workflows/scrape.yml`
  (~lines 218-235) calls `scrape_multiple_competitors()` from an inline
  `python -c` that never saves; replace with
  `python scripts/manual_scrape.py --type web --offset 25`.
- **NEW: a zero-product scrape is logged as `success`.** AGROLINE (DERMAFIG)
  this week: "Discovered 0 category page(s) … 0 unique products (0 raw)",
  yet its `scraping_logs` row says `success`. Same for BIO GATRANA and LABO
  DES SENTEURS (success, 0 products). Cause: `scripts/manual_scrape.py`
  ~line 280 adds `ScrapingLog(status="success")` unconditionally after the
  save loop. Proposed fix (agent-fixable, with a test): log
  `status="empty"` (or `failed` with `error_message="0 products"`) when
  `result.product_count == 0`, so a silently broken site stops looking
  healthy.
- Failures: 10 `NS_ERROR_UNKNOWN_HOST` (dead domains), 1 timeout, 1
  `NS_ERROR_NET_RESET`, 1 parked/for-sale domain.
- Playwright drift: **did not recur, by luck again** (pip `playwright`
  1.65.2, `npx` installed 1.65.1, same Firefox build). PR #7 (fix, `hold`)
  still open.

### Data quality
- missing price 30 *(was 25)* · missing category 163 *(unchanged)* · missing
  description 17 *(unchanged)* · price = 0: 0 · prices < 1 or > 1,000 TND: 0.
- Unpriced catalogues: BIO VALLEY 7/7, BIOMED 2/2 (unchanged); FLORAISON now
  13/41 unpriced *(new)*.
- **NEW: FLORAISON section headings saved as products.** 6 rows with no price
  and no `product_url`: "Vente30%", "Dans le duo", "Dans la gamme", "Dans le
  pack", "Floraison", "Les soins les plus choisis par nos clients". Cause:
  the HTML extractor in `src/scrapers/web_scraper.py` accepts candidates with
  neither price nor link (`ScrapedProduct.product_url` is Optional, line 45).
  Proposed fix: drop candidates that have neither a price nor a
  `product_url` before saving, with a test using these strings.
- Pagination regression: **not present** (no competitor at exactly 100).
- FLORAISON 350.0 TND cluster: **5 products** *(was 15)*; still FLORAISON's
  maximum price. BAHIA 20 TND ×16 and 30 ×11 look like genuine price points.
- `/blogs/` pages saved as products: 2 at FLORAISON *(unchanged)*.

### Price movements
- Not measurable: one snapshot (2026-11-23), 0 products with more than one
  recorded price.

### Workflow health
- `scrape.yml`: **2026-11-23 ✅** · 2026-11-16 ✅ · 2026-11-09 ❌ (Playwright
  mismatch) · 2026-11-02 ✅ · 2026-10-26 ✅. "Success" still hides the
  batch-2 data loss.
- CI on `main`: green (2026-11-20). PR #9 (edit_competitor ambiguity) green,
  waiting to be merged.

### Needing owner decision
1. **CRITICAL, unchanged: batch 2 saves nothing** — 443 scraped products from
   the 24 N-Z competitors (including KINZ's own site) were thrown away this
   week. Edit the batch-2 step in `scrape.yml` (~lines 218-235) to
   `python scripts/manual_scrape.py --type web --offset 25`.
2. **Merge PR #7** (Playwright via `python -m playwright`): passed again only
   because npm and PyPI versions happen to match.
   https://github.com/Kinz-org/kinz-competitor-intelligence/pull/7
3. Seed hygiene: ~10 competitors fail every week on unknown hosts; mark them
   `"is_active": false` in the seed and the `COMPETITORS_SEED_JSON` secret.
4. Price history: decide whether the release should keep history across
   weeks (AGROLINE's catalogue is gone for the 2nd week in a row).

---

## Run: 2026-11-17

**Fresh data.** The 2026-11-16 scheduled scrape (run 43793823035, `main` at
3fca27e) succeeded in all three jobs and refreshed the `weekly-scrape-data`
release: "Last updated 2026-11-16 03:05 UTC" (under 1 day old at check time).
The database is rebuilt from scratch each week, so every figure below is the
2026-11-16 snapshot.

### State
- Competitors: 77 total, 77 active, 49 active with a website. *(unchanged)*
- Products: **1,304** (1,279 priced), across **9** of 77 competitors.
  *(was 1,312 / 1,280 across 10)*
- Price history: 1,279 rows, one snapshot (2026-11-16). *(was one 2026-11-02
  snapshot; history is still not carried across weeks)*
- Newest `products.scraped_at`: 2026-11-16 03:55 (as stored). *(new week)*
- Catalogues: BIO TUNISIA MAHDIA 1,025, BAHIA COSMETIC 98, HERBÉOS 88 (+9),
  FLORAISON 48 (+4), Asmin 18 (+3), BAYA BEAUTY 13, BIO VALLEY 7, AZATIM 5,
  BIOMED 2. **AGROLINE dropped out (was 24)**: its page timed out after 30 s
  this week, and because the DB is rebuilt weekly, a single failed fetch
  erases a competitor's catalogue.

### Scrape coverage
- `scraping_logs`: 25 rows, all 2026-11-16, 11 `success`, 14 `failed`
  *(was 12/13)*. All 25 are batch-1 competitors.
- 40 of 49 active competitors with a website have no products; 24 have no
  `scraping_logs` row at all — exactly the batch-2 list (ALMAFLORE through
  TVH sarl, including KINZ's own site).
- **Batch-2 persistence bug: still present and confirmed in this week's log**
  (job 133061779884). Batch 2 ran and the log shows real yields — ORGANICA
  132, PERFECT BIO 126, ECOVILLAGE 59, STÉ KINZ 40, KARINA 31, MELIORA 14,
  PUNICA 13, TVH 11, RIVILIA 7, NURESSENCE 5 (**438 products**) — yet the
  published DB holds no batch-2 product and no batch-2 log row. Cause:
  `.github/workflows/scrape.yml` lines ~218-235 call
  `scrape_multiple_competitors()` from an inline `python -c` (`.offset(25)`),
  which returns results but never saves products or `ScrapingLog` rows. Fix
  (unchanged): replace that step with
  `python scripts/manual_scrape.py --type web --offset 25` (`--offset` exists
  since PR #3).
- Batch-1/2 failures are mostly `NS_ERROR_UNKNOWN_HOST` (dead domains, ~20
  competitors), plus 2 `SSL_ERROR_BAD_CERT_DOMAIN` (MED EXOIL, NOPALISSE),
  PHYTOESSENTIA HTTP 403, and timeouts (AGROLINE, HERBES DE TUNISIE). The
  dead domains are a seed-data question (see owner item 3), not code.
- Playwright drift (last week's failure): **did not recur, by luck.** The
  runner got Python `playwright` 1.65.2 and `npx` installed 1.65.1, which
  share Firefox build 1572. `scrape.yml` lines 85 and 176 still use
  `npx playwright install`; PR #7 (fix, `hold` label) is still open, unmerged,
  last updated 2026-11-10.

### Data quality
- missing price 25 *(was 32)* · missing category 163 *(unchanged)* · missing
  description 17 *(unchanged)* · price = 0: 0 · prices < 1 or > 1,000 TND: 0.
- Unpriced catalogues: BIO VALLEY 7/7 and BIOMED 2/2 have no price at all
  (HTML scraper finds names but no price selector).
- Pagination regression: **not present** (no competitor at exactly 100).
- FLORAISON 350.0 TND cluster: **15 products** *(was 11)*, FLORAISON's maximum
  price — still looks like a placeholder/"from" price, not real. Other repeated
  prices (BAHIA 20 TND ×16, 30 ×11) look like genuine price points.
- `/blogs/` pages saved as products: 2 at FLORAISON *(was 3)*. Proposed fix
  unchanged: in the save path skip any `product_url` containing `/blogs/`,
  with a test.

### Price movements
- Not measurable: `price_history` holds a single snapshot (2026-11-16), and 0
  products have more than one recorded price. The release replaces the DB
  each week, so no week-over-week comparison is possible from it.

### Workflow health
- `scrape.yml`: **2026-11-16 ✅** · 2026-11-09 ❌ (Playwright mismatch) ·
  2026-11-02 ✅ · 2026-10-26 ✅ · 2026-10-19 ✅. Note "success" still hides the
  batch-2 data loss.
- CI on `main`: green (push run 2026-11-12, 3fca27e = PR #5 seed `is_active`).

### Needing owner decision
1. **CRITICAL, unchanged: batch 2 saves nothing** — this week 438 scraped
   products from 24 competitors were thrown away. Edit the batch-2 step in
   `scrape.yml` (~lines 218-235) to
   `python scripts/manual_scrape.py --type web --offset 25`.
2. **Merge PR #7** (Playwright installed via `python -m playwright`): this
   week passed only because npm and PyPI happened to ship matching versions.
   https://github.com/Kinz-org/kinz-competitor-intelligence/pull/7
3. Seed hygiene: ~20 competitors fail every week on unknown hosts. Mark them
   `"is_active": false` in the seed and the `COMPETITORS_SEED_JSON` secret
   (honoured since PR #5).
4. Price history: decide whether the release should keep history across weeks
   (today one failed fetch also wipes a competitor's catalogue, e.g. AGROLINE).

## Run: 2026-11-10

**No new data this week.** The 2026-11-09 scheduled scrape (run 42552227167)
failed in batch 1 after 1 s of scraping, so batch 2 was skipped and the
`weekly-scrape-data` release was not refreshed: it still says "Last updated
2026-11-02 03:18 UTC (run 41378690899)" (7.9 days old at check time). The
downloaded `competitors.db` gives exactly the same figures as last week, so
every number below is the 2026-11-02 snapshot again.

### State
- Competitors: 77 total, 77 active, 49 active with a website. *(unchanged)*
- Products: 1,312 (1,280 priced), across 10 of 77 competitors. *(unchanged)*
- Price history: 1,280 rows, one snapshot (2026-11-02). *(unchanged)*
- Newest `products.scraped_at`: 2026-11-02 04:04 (as stored). *(unchanged,
  now 8 days stale)*
- Catalogues: BIO TUNISIA MAHDIA 1,025, BAHIA COSMETIC 98, HERBÉOS 79,
  FLORAISON 44, AGROLINE 24, Asmin 15, BAYA BEAUTY 13, BIO VALLEY 7, AZATIM 5,
  BIOMED 2. *(unchanged)*

### Scrape coverage
- `scraping_logs`: 25 rows from 2026-11-02, 12 `success`, 13 `failed`.
  *(unchanged — no 2026-11-09 rows exist anywhere)*
- **This week: zero competitors scraped** *(new)*. Cause, from the batch-1 log
  of run 42552227167 (job 128950118615): `npx playwright install --with-deps
  firefox` (`.github/workflows/scrape.yml` line 85) fetched the newest Node
  Playwright, 1.65.0, and installed Firefox build `firefox-1572`; the scraper
  runs the Python package `playwright-1.64.1` (requirements.txt allows
  `>=1.41,<2.0`), which looks for `firefox-1555` →
  `BrowserType.launch: Executable doesn't exist at
  /home/runner/.cache/ms-playwright/firefox-1555/firefox/firefox`. Same drift
  class as the 2026-10-12 failure. Fix: PR #7 (open, `hold` label) changes
  lines 85 and 176 to `python -m playwright install --with-deps firefox`, so
  the browser build always matches the installed Python package.
- **Batch-2 persistence bug: still present on `main`** (9b364df), not
  exercised this week because batch 2 was skipped. `scrape.yml` lines ~220-231
  still run the inline `python -c` with `.offset(25)` that never writes to the
  DB. PR #7 does not touch it. Fix (unchanged): replace that step with
  `python scripts/manual_scrape.py --type web --offset 25`.

### Data quality
- missing price 32 · missing category 163 · missing description 17 ·
  price = 0: 0. *(unchanged, same snapshot)*
- Pagination regression: not present (no competitor at exactly 100).
- FLORAISON 11× 350.0 TND cluster and 3 `/blogs/` pages still present
  *(unchanged)*. Proposed fix unchanged: skip any `product_url` containing
  `/blogs/` before saving, with a test.

### Price movements
- Not measurable: one `price_history` snapshot, and no new release to compare.

### Workflow health
- `scrape.yml`: **2026-11-09 ❌** (Playwright browser mismatch) · 2026-11-02 ✅
  · 2026-10-26 ✅ · 2026-10-19 ✅ · 2026-10-12 ❌ (same cause). 2 of the last 5
  failed on the same drift.
- CI on `main`: green (push run 42170769580, 2026-11-06). PR #7's CI was
  still running at check time.

### Needing owner decision
1. **Merge PR #7 (Playwright install fix) and re-run the scrape** — without it
   next Monday's scrape fails the same way and the data goes two weeks stale.
   https://github.com/Kinz-org/kinz-competitor-intelligence/pull/7
2. **CRITICAL, unchanged: batch 2 saves nothing.** Change the batch-2 step in
   `scrape.yml` (~lines 220-231) to
   `python scripts/manual_scrape.py --type web --offset 25` (can go in the
   same edit as #1).
3. Price history: decide whether the release should keep history across weeks.
