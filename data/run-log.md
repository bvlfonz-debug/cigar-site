# Nightly run log

This file is your window into what the automation does each night. Each entry
is dated, plain English, and short — no code, no jargon. Skim it whenever
you're curious; you don't need to check it daily.

## 2026-09-26 — nightly run (in progress)

Weekday, lean budget. Day-of-month rotation (26 mod 3 = 2) points at
**lounges** tonight. Cigar-growth batch is flagged ON for tonight too (that
runs independently of the rotation) — see below.

**Lounges — pushing thin scores over the 3-source line:** two of our lounges
had exactly 2 cited ratings (one short of the LoungeScore minimum): Casa de
Montecristo by JR Cigar in Mooresville, NC, and Churchill's Fine Cigars in
Phoenix, AZ.

- **Mooresville**: found a real TripAdvisor listing for this exact address
  (4.4/5 from 16 reviews, "#2 of 11 Nightlife in Mooresville"). Added it as a
  third source — this lounge now has a published LoungeScore (88.3) for the
  first time.
- **Phoenix (Churchill's)**: could not find a genuine third *numeric* rating
  for this specific location (there's a separate Churchill's location on E
  Ray Rd and another in Scottsdale — different addresses, so their reviews
  don't count for this one). Did find that this location was voted "Best
  Cigar Bar" by Phoenix New Times, but that's a title/award with no numeric
  score attached, so it can't be entered into a scored-source slot without
  inventing a number. Left this one as-is (still 2 sources, still
  "insufficient data") rather than guess.
- Didn't get to the several lounges sitting at exactly 1 rating (Iwan Ries
  Chicago, Debonair LA, Holt's Philadelphia, both Manhattan and Boca Raton
  Casa de Montecristo locations, King Corona Tampa, Casa de Montecristo
  Austin) — each of those needs two more sources, not one, so lower payoff
  for tonight's lean budget. Good target for a future lounges night.
- Didn't touch the Louisville, KY new-lounge-city proposal already sitting
  in the review queue (`new_lounge_city`, undecided) — new cities/lounges
  stay queue-gated even on a lounges-focus night; that one's still waiting
  on the owner's decision, not something I can approve myself on a weekday.

`npm run build` passed cleanly (21,708 pages) after this change. Committed
and pushed right after this step.

## 2026-08-27 — nightly run (in progress)

Weekday, lean budget. Day-of-month rotation (27 mod 3 = 0) points at
**cigars** tonight. Cigar-growth batch was flagged off for tonight, so no
new brand/line/vitola additions this run — just refreshing existing catalog
data.

**Price refresh:** checked five never-priced vitolas (Room101 Farce It Is a
Robusto, Cohiba Black Robusto, Partagas Classic No. 10, CAO Brazilia Amazon,
Illusione Epernay Le Ferme). Only one had a price I was confident enough to
publish: CAO Brazilia Amazon (6x60) at $10.89 single from Smoking Pipes,
size confirmed against the listing. Skipped the rest: Room101 Farce (no
price surfaced anywhere), Partagas No. 10 (only a vague "average price"
figure, no specific retailer quote), Illusione Epernay Le Ferme (couldn't
confirm whether the price I found was for this cigar or the newer "Tuonela"
variant), Cohiba Black Robusto (the only listing was for a "Crystal"
packaging variant, currently out of stock, and it wasn't clear if that's
the same blend as our catalogued plain Robusto).

**News ingest:** added one real news item — Emilio Suave Sumatra, a new
two-vitola limited edition with an Indonesian Sumatra-seed wrapper, released
August 25, 2026 (capped at 5,000 cigars per vitola), per halfwheel. Emilio
isn't a brand in our catalog yet, so no related-cigar link. Checked for
duplicates against Camacho's Limited Edition 2026 and other items already
logged from a prior run — nothing else new needed adding.

Build verified clean (`npm run build`) before committing. Committed and
pushed in one batch so far; more to come below if turns allow.

**Score recompute:** tried to push three thin-sourced cigars (Cohiba Black
Robusto, Davidoff Nicaragua Robusto, H. Upmann 1844 Reserve Toro — each sat
at 2 critic sources, one short of publishing) over the 3-source line with a
fresh Cigar Aficionado citation for each. Caught myself before committing:
all three "new" citations turned out to be the exact same Cigar Aficionado
review (same score, date, and URL) already on file for that cigar — I
hadn't checked existing citations before searching. Deleted the three
duplicate rows and recomputed their scores back to their correct prior
state (still "insufficient data," unchanged) rather than let inflated
source counts slip through. No harm done — caught before anything was
committed — but flagging it here for transparency. These three still need
one genuinely new, independent source before they can publish a score.

**Wrapping up:** stopping here on a lean weekday budget rather than
starting new research. Nothing was queued tonight. No unreachable sources
or errors beyond the citation mistake above, which was self-corrected.
Build verified clean before this final commit.

## 2026-08-25 — accessories night
Tuesday (weekday, lean run). Day-of-month rotation (25 mod 3 = 1) landed on
accessories tonight. Cigar-growth flag was off tonight (odd day-of-month),
so no new cigar batch. Not Sunday, so no queue triage this run.

- **Tried to push three near-3-source accessories over the AccScore line**
  (NewAir CC-300H Humidor, Xikar Volta table lighter, Colibri Quasar table
  lighter — each already had 2 independent sources on file): found several
  more written reviews (Xikar Volta via Blind Man's Puff, NewAir CC-300H via
  SmokeDock and CigarWeekly) but none of them gave an actual numeric score or
  star rating — just qualitative verdicts like "Great, Highly Recommend" —
  and the scoring system requires a real number to aggregate. A halfwheel
  review of the Colibri Quasar and a couple of retailer rating-count pages
  (Cigar.com, Neptune Cigar, CigarWeekly) also either errored out or didn't
  expose their star rating in a fetchable way. Skipped all three rather than
  invent a number — still sitting at 2 sources ("insufficient data") for now.
- **Price refresh**: checked a handful of accessories that had never had a
  price recorded. Confirmed and added two: Xikar Cigar Stand at $13.49 from
  Xikar's own site, and the Colibri Quasar Cigar Ashtray at $195.00 from
  Northwoods Humidors (this one had no price on file at all before tonight).
  Checked three more (Mantello Royal Glass-Top Humidor, NewAir CC-300H
  Humidor, Visol Arnold Crystal Ashtray) but skipped all of them — Mantello's
  own site had an expired SSL certificate, the NewAir humidor had
  conflicting prices across sources ($599.95 vs $549.99) with no single page
  loading cleanly to settle it, and the ashtray retailer page didn't surface
  a price for that specific item in the fetch.
- No new brands/lines/accessory categories/lounges proposed tonight, so
  nothing went to the review queue.

Build verified clean (`npm run build`) before committing. No errors, nothing
queued, no NEEDS-ATTENTION items.

## 2026-08-23 — Sunday run: lounges night (heavier catalog pass allowed)
Day-of-month rotation (23 mod 3 = 2) landed on lounges tonight. Cigar-growth
flag was off tonight, so no new brand/line/vitola batch. Sunday, so a
weekly queue triage follows this section further down the log.

- **Lounge ratings push**: went through existing lounges sitting at 0-2
  cited external ratings (below the 3-source LoungeScore minimum) and
  tried to push several over the line:
  - **Shelly's Back Room (Washington, DC)** — found three independently
    verifiable platform ratings: TripAdvisor (4.0/5, 261 reviews, fetched
    and cross-checked via two separate searches), Restaurantji (4.4/5, 306
    reviews, confirmed by direct page fetch), and Google as mirrored by
    Sluurpy's aggregator page (4.5/5, 1,609 reviews, confirmed by direct
    page fetch, which also independently cross-checked the TripAdvisor
    number). That's 3 independent sources — **published its first
    LoungeScore: 86.0.**
  - **Boston Cigar Club & Shop** — added a second source (TripAdvisor,
    5.0/5) alongside the existing Google rating. Still short of the
    3-source minimum (couldn't find a genuinely independent third platform
    — Restaurant Guru's number there looked like the same Google figure
    re-mirrored, not a distinct source, so it wasn't counted separately) —
    stays "insufficient data" for now, one source closer than before.
  - **Casa de Montecristo by JR Cigar (Mooresville, NC)** — tried again
    for a third source (has Google + Foursquare). Yelp and TripAdvisor
    both returned blocked/403 fetches again, and a Chamber of Commerce
    mirror with a plausible number also returned blocked. Same outcome as
    last lounges night — nothing added, left for a future pass.
  - **The Debonair Cigar Lounge (Los Angeles)** — turned out to be
    ambiguous: search results surfaced what looks like two different LA
    locations (La Brea and a newer Downtown LA spot) under similar names
    with inconsistent rating figures between them, and Yelp/TripAdvisor/
    Foursquare pages all returned blocked fetches. Skipped rather than
    risk attributing the wrong location's rating.
  - **Casa de Montecristo (Boca Raton, FL)** and **Casa de Montecristo
    (Southfield, MI)** — found plausible Yelp figures in search snippets
    but couldn't independently confirm them via a direct page fetch (both
    blocked), so nothing added. Boca Raton's only other lead (Restaurant
    Guru) also looked like a re-mirrored Google number, not independent.
  - Recompute happens automatically when a rating call crosses the
    3-source threshold — no separate step needed.

Build checked clean (`npm run build`) before committing. Committed and
pushed as its own commit right after this research pass, per tonight's
"commit after each major step" instruction.

- **Weekly queue triage** (Sundays only): went through all 255 entries in
  `data/review-queue.json` looking specifically for genuinely-new-entity
  proposals (new brand/line/lounge/factory/accessory-category candidates)
  — the kind that need an approve/reject/leave-for-owner decision. Found
  **none**. Every single entry tonight falls into the informational/
  gap-note category this triage explicitly skips: mostly
  `insufficient_sources` (169 of them), plus `conflicting_facts`,
  `vitola_dimension_conflict`, `unconfirmed_citation_details`,
  `unverified_vitola`, `unverified_award`, `omitted_from_submission`,
  missing-sourced-fact notes, and a handful of `fabricated_award`/
  `fabricated_product`/`vitola_name_mismatch` entries documenting things
  that were already correctly rejected and left out (not new items
  waiting on a decision). Double-checked a sample of those last few by
  hand to be sure they weren't disguised new-entity asks — they aren't,
  they're records of "we checked, it wasn't real, nothing was added."
  Nothing to approve, reject, or resolve tonight. No `queue-resolve` calls
  made since none of tonight's items matched the triage's scope. Queue
  stays at 255 informational entries, same as before.

**Stopping here for tonight.** Tonight's rotation focus (lounges) and the
Sunday queue triage are both done and pushed. No cigars/accessories
rotation work tonight (day-of-month picked lounges) and no cigar-growth
batch (flag was off). No errors, nothing newly queued, no
NEEDS-ATTENTION items — just one published LoungeScore, one lounge moved
a source closer, and several honest dead ends on sites that wouldn't let
an automated fetch through. Next lounges-focus night: Boston Cigar Club
still needs a genuinely independent 3rd source; Casa de Montecristo
Mooresville, Boca Raton, and Southfield are all one or two verifiable
sources away too, just blocked by 403s tonight.

## 2026-08-21 — Friday run: cigars night
Day-of-month rotation (21 mod 3 = 0) landed on cigars tonight. Weekday, so
kept it lean; not a Sunday, so no queue triage. Cigar-growth flag was off
tonight, so no new brand/line/vitola batch this run — just the regular
cigars-focused nightly work below.

- **News + release calendar**: found three genuine, currently-live
  halfwheel reports on new releases and added all three as news briefs,
  each cross-linked to a matching new release-calendar entry: Camacho's
  "Boldly Built by Masters" Limited Edition 2026 perfecto (shelves Sept 3,
  linked to the existing Camacho brand), HVC's Pan Caliente 10th
  Anniversary blend (already shipping), and Lure Cigars' "The Fat Matt"
  (already shipping). HVC and Lure Cigars aren't brands in our catalog yet,
  so those two releases are recorded without a brand link for now — that's
  fine, a release entry doesn't require one.
- **Price refresh**: checked current prices for 12 well-known vitolas
  across JR Cigars, Famous Smoke Shop, Neptune Cigar, and Atlantic Cigar
  (smaller than the usual ~30 to stay lean on a weekday). 7 real prices
  came back clean and were added: Montecristo White Series Churchill,
  Arturo Fuente Hemingway Classic, Ashton VSG Torpedo, Perdomo 20th
  Anniversary Sun Grown Churchill, Drew Estate Liga Privada T52 Flying
  Pig, Drew Estate Undercrown Maduro Corona Doble, and Crowned Heads Le
  Careme Hermoso No. 1 (this last one's JR Cigars listing shows sold out
  right now, but the listed price itself was real, so it's on record for
  price history). 5 were skipped rather than risk bad data: Cohiba Black
  Robusto's Atlantic Cigar price looked like a listing error (a box
  "sale" price wildly out of line with its own "was" price); Davidoff
  Nicaragua Robusto and AJ Fernandez New World Robusto only turned up
  different product variants (Box-Pressed and "Navegante" respectively),
  not the exact vitolas we have catalogued; Romeo y Julieta Añejo
  Piramide wasn't found at any of the four retailers; and H. Upmann 1844
  Reserve Toro's Famous Smoke figure looked like it might be a mislabeled
  multi-pack price rather than a true single-stick price. Neptune Cigar's
  pages didn't return usable price data at all (JS-rendered), so it
  contributed nothing tonight. No price swings over 25% were triggered.
- **Score recompute**: no new critic reviews were added tonight, so no
  StickScores needed recomputing.

- **Chasing insufficient-data cigars**: separately searched for extra
  independent sources on 5 cigars that have been sitting at "insufficient
  data" in the queue (Fuente Fuente OpusX Robusto, Padrón 1926 Serie No.
  35 Maduro, My Father Le Bijou 1922 Toro, Liga Privada T52 Toro, Arturo
  Fuente Añejo Reserva No. 48). Found and added two genuine, verified
  retailer customer-review averages: JR Cigars (4.0/5 from 5 reviews) for
  the Padrón 1926 No. 35 Maduro, and Atlantic Cigar Company (4.5/5 from 2
  reviews) for the Liga Privada T52 Toro. Both now sit at 2 independent
  sources — one more each and a StickScore will publish. Couldn't verify
  an exact-vitola score for the other three (OpusX Robusto, Le Bijou 1922
  Toro, Añejo Reserva No. 48) from any acceptable source this pass — left
  as-is in the queue rather than guess.

Build checked clean (`npm run build`) before committing. No errors,
nothing left half-done — this is everything planned for tonight's lean
weekday run.

## 2026-08-12 — Wednesday run: cigars night
Today is a "cigars" night on the 3-way rotation with accessories and
lounges (see CLAUDE.md). Weekday, so kept it light. Not a Sunday, so no
queue triage this run.

- **News/releases**: found a real halfwheel report that a new Diesel line,
  "Diesel Uncaged," recently arrived at stores (Nicaraguan habano criollo
  wrapper, three vitolas, roughly $6.29–$7.39 per cigar). Didn't add it to
  the news feed or release calendar tonight — halfwheel's own pages
  returned "payment required" errors when I tried to fetch the article
  directly to confirm an exact date, and I won't publish a dated claim I
  couldn't verify against the actual source page myself. Leaving this for
  a future run to pick back up with a working fetch.
- **Prices checked** (3 vitolas, all first-ever checks so nothing to
  compare against yet): Punch Rare Corojo Magnum, $11.39/single at Famous
  Smoke Shop; Sobremesa Cervantes Fino (Dunbarton Tobacco & Trust), $13.65/
  single at Cigars Direct (currently sold out there, but that's a
  stock-status detail, not a price change); Macanudo Café Hyde Park,
  $15.00/single at El Cigar Shop. Two more were attempted and skipped:
  Romeo Añejo Piramide (search results kept surfacing a different,
  similarly-named "Romeo by Romeo y Julieta" product line — skipped rather
  than risk recording the wrong product's price) and Hoyo de Monterrey
  Excalibur No. III (the JR Cigars product page 404'd).
- **Score recompute**: nothing to recompute tonight — no new critic
  reviews were confirmed.
- Site builds cleanly with these changes (`npm run build`, 18,697 pages).

## 2026-08-11 — Tuesday run: lounges night
Today is a "lounges" night on the 3-way rotation with cigars and
accessories (see CLAUDE.md). Weekday, so kept it light. Not a Sunday, so no
queue triage this run.

- **Ratings**: tried again to push our two closest lounges (Casa de
  Montecristo by JR Cigar, Mooresville NC, and BURN by Rocky Patel,
  Atlanta GA — both sitting at 2 sources) over the 3-source LoungeScore
  threshold. Yelp and TripAdvisor blocked automated access (403) on every
  page tried for both, same pattern as recent lounge nights, and search
  summaries gave numbers I couldn't confirm directly from the source page
  itself — so nothing was recorded rather than publishing a guessed
  number. Still no LoungeScore for either.
- **New lounge/city proposed**: San Francisco has no lounges in our
  directory yet. Found The Occidental Cigar Club, a well-known, long-
  standing SF cigar bar — one of the few venues in the city legally
  permitting indoor smoking. Confirmed its address, phone, hours, and
  walk-in policy directly from its own site, plus independent editorial
  coverage from Cigar Journal. Queued it (reason: new_lounge_city) rather
  than adding it directly, per the new-city rule — still needs your
  sign-off, and would need 3 independent cited ratings before any
  LoungeScore could show.
- **Errors**: none. Site builds cleanly (18,697 pages).

## 2026-08-10 — Monday run: accessories night
Today is an "accessories" night on the 3-way rotation with cigars and
lounges (see CLAUDE.md). Monday, not Sunday, so no queue triage this run.
Weekday, so kept it light.

- **Reviews**: tried to push a handful of accessories sitting at 2 review
  sources over the 3-source AccScore threshold (NewAir CC-300H humidor,
  Xikar Volta lighter, Colibri Quasar lighter, Xikar EX, Nathan Scott
  Lester's Cigar Log Book, Xikar PuroTemp hygrometer, Cigars International
  HYG7 hygrometer, Case Elegance Flint travel case). No luck tonight —
  candidate sites either didn't publish a numeric score (just prose), were
  blocked from fetching, or would have duplicated a source already on file.
  Nothing added; these stay at "insufficient data."
- **Prices checked** (4 accessories, first-ever checks for all of them):
  Colibri Julius lighter, $135.00 direct from colibri.com; Boveda 65% RH
  Size 60 single humidification pack, $45.99 at Famous Smoke; Visol Legend
  Leather 3-Finger Cigar Case (no cutter), $50.00 at eLighters.com; Cigar
  Caddy 5-Count Travel Humidor, $35.99 at Northwoods Humidors. A 5th
  attempt (Xikar PuroTemp rectangular hygrometer) was dropped after
  several retailer pages either blocked fetching or didn't expose a price
  in the page content.
- **Errors**: none otherwise. Site builds cleanly (18,697 pages).


Today is a "lounges" night on the 3-way rotation with cigars and
accessories (see CLAUDE.md). Saturday, not Sunday, so no queue triage this
run.

- **Ratings**: worked through lounges sitting at 1-2 sources, trying to
  push them over the 3-source publish threshold. Found one genuine new
  citation: BURN by Rocky Patel (Atlanta) now has a confirmed Foursquare
  rating, 7.9/10 from 10 ratings — recorded it. That brings Atlanta to 2
  sources (Google + Foursquare), still short of 3, so no score published
  yet. Tried hard for a 3rd source there and for Casa de Montecristo by JR
  Cigar (Mooresville, already at 2) — Yelp and TripAdvisor both blocked
  direct page access (403) for every lounge tried, same pattern as recent
  nights, and search-result summaries for those two sites wouldn't
  reliably surface the actual star number, just review counts — so nothing
  guessed or published from an unconfirmed figure. Also checked a
  Chamber-of-Commerce listing for Iwan Ries & Co. (Chicago) but skipped it
  as a source since it appears to just re-publish Google's rating rather
  than being independently sourced.
- **New lounge/city**: nothing new queued tonight. Washington, DC (Shelly's
  Back Room) is still sitting in the queue from 2026-08-05 awaiting your
  decision — no update needed there, just a reminder it's still waiting on
  you.
- **Errors**: none. Site builds cleanly (18,499 pages). Stopping here for
  tonight given the weekday budget.

## 2026-08-07 — Weekday run: accessories night
Today is an "accessories" night on the 3-way rotation with cigars and
lounges (see CLAUDE.md). Kept it light since it's a weekday. Not a Sunday,
so no queue triage this run.

- **Scores**: went looking for a 3rd independent source on accessories
  stuck at exactly 2 sources. Found one clean hit: SmokeInn's product page
  for the Boveda 65% RH Two-Way Humidification Pack (Size 60) shows a real
  customer rating breakdown (141 reviews: 117 five-star, 17 four-star, 3
  three-star, 3 two-star, 1 one-star — works out to about 4.7/5), giving it
  a 3rd independent source alongside Boveda's own site and Cigars
  International. AccScore is now live at 97.3/100 and the item is off the
  review queue. Tried the same for Xikar Volta and Xikar PuroTemp
  hygrometer (both also stuck at 2 sources) but couldn't confirm a 3rd —
  Neptune Cigar's pages didn't expose a review section in what was
  fetched, and Cigars International (403) and HumidorDiscount (404)
  blocked/removed the pages tried. Both stay queued for a future pass.
- **Prices checked**: picked two accessories with no price history yet.
  Most retailer pages tried 403'd or 404'd (same pattern as recent runs),
  but two came through clean: Xikar Ash Can (Portable Stainless Steel),
  $26.99 at CigarsCrafter (marked down from $29.99); Prestige Import Group
  Onyx 50-Count High Gloss Humidor, $94.95 at Humidor Enthusiast (currently
  listed as backordered/unavailable there, but that's a stock-status
  detail, not a price detail — recorded as usual).
- **NEEDS-ATTENTION**: ran out of turns before reaching the news-ingest
  step (looking for new accessory reviews/roundups to brief, and any
  new-product/category candidates for the queue) and the broader page
  regeneration pass. Nothing was left half-done — everything above is
  fully committed. Site builds cleanly (18,499 pages). Stopping here for
  tonight given the weekday budget.

## 2026-08-06 — Weekday run: cigars night
Today is a "cigars" night on the 3-way rotation with accessories and lounges
(see CLAUDE.md). Kept it light since it's a weekday. Not a Sunday, so no
queue triage this run.

- **News**: added one brief — AJ Fernandez's new Diesel Uncaged, a
  full-time addition to the Diesel line (Nicaraguan habano criollo wrapper
  over Nicaraguan binder/filler, medium-full body), launching in Robusto
  (5.5x52), Toro (6x52), and Gigante (6x60) at roughly $6.29-$7.39/cigar,
  via halfwheel. This specific line isn't in our database yet, so the brief
  stands alone with no linked cigar page for now, same as past similar
  briefs.
- **Prices checked**: picked three never-before-checked vitolas. Brick
  House Maduro Toro was skipped — every retailer page tried either 403'd
  or wouldn't show an exact price/box-count. The other two came back
  clean, both first-ever checks so nothing to compare against: Oliva Serie
  O Maduro Double Toro, $80.42/box of 10 at Atlantic Cigar Company;
  Padrón Family Reserve No. 44, $366.99/box of 10 at JR Cigar.
- **Scores**: looked for a third independent source on the queued Ashton
  VSG Robusto (stuck at 2 sources: Cigar Aficionado, Stogies on the Rocks).
  Found a halfwheel review, but it's for the "Robusto Especial" size and
  halfwheel blocked automated fetching (402 error) before I could confirm
  whether that's the same vitola as our 5.5x50 Robusto or a distinct size —
  left it queued rather than guess at a match.
- **Errors**: none. Site builds cleanly (18,499 pages).

## 2026-08-04 — Weekday run: accessories night
Today is an "accessories" night on the 3-way rotation with cigars and lounges
(see CLAUDE.md). Kept it light since it's a weekday.

- **Scores**: looked for a genuine third independent source for ten
  accessories stuck at 2 sources. Most leads didn't pan out — Developing
  Palates' and Cigar Advisor's Palio/PuroTemp write-ups turned out to be
  pros/cons pieces with no numeric score, and a JR Cigars Boveda link
  404'd — but Holt's Cigar Co.'s product page gave a clean customer-rating
  average (4.75/5, 2 reviews) for the Palio Cutter, a source distinct from
  its existing CigarInspector.com and Amazon entries. Added it and
  recomputed: Palio Cutter now has a published AccScore of 85.25 (3
  sources) instead of "insufficient data." The other nine (NewAir CC-300H
  humidor, Xikar Volta, Colibri Quasar Table Lighter, Xikar EX, Nathan Scott
  Lester's cigar log book, Xikar PuroTemp hygrometer, CI Large Analog
  Hygrometer, Boveda 65% RH pack, Case Elegance Flint travel case) stay at 2
  sources — nothing usable and unambiguously-matching found tonight.
- **Prices checked**: tried five never-before-checked accessories (Prestige
  Import Group Onyx 50-Count Humidor, Boveda 65% RH Size 60 pack, Zico ZD-60
  lighter) and none produced a clean, trustworthy price. Famous Smoke's page
  for the Boveda pack showed $45.99 for what it labeled a single 60g pack —
  far above the normal street price for that item, so likely a scraping/page
  mismatch rather than a real single-pack price — skipped rather than record
  a number that looks wrong. Shades of Havana (Onyx humidor) and Cigars
  International (Boveda) returned 403/429 errors; Neptune Cigar's Boveda
  page 404'd; no clean listing found for the Zico lighter. Nothing added to
  price history tonight rather than guess.
- **News**: no accessory news item added. Searches turned up only generic
  "2026 trends" blog roundups, not a specific dated product launch from a
  citable source, so nothing met the bar to add.
- **Queue**: nothing owner-approved was waiting to act on tonight.
- **Errors**: none fatal — several retailer pages blocked or 404'd (noted
  above), each skipped rather than guessed at. Site builds cleanly (18,204
  pages). Stopping here for tonight given the weekday budget.

## 2026-08-03 — Weekday run: cigars night
Today is a "cigars" night on the 3-way rotation with accessories and lounges
(see CLAUDE.md). Kept it light since it's a weekday.

- **News**: added one brief — Micallef is adding an "Orange" cigar to its
  Color Series (Connecticut wrapper, San Andrés binder, Nicaraguan/Dominican
  filler), premiering at Two Guys Cigars on Aug. 27, 2026 and going
  nationwide Sept. 5 in Robusto (5x52) and Toro (6x52). Micallef isn't yet
  in our brand catalog, so this is news-only for now, no linked cigar page.
  Also logged it on the release calendar (`/calendar`) since it's reporting
  a specific upcoming release, cross-linked to the news brief.
- **Prices checked**: two clean prices found and recorded, both first-ever
  checks for these vitolas so nothing to compare against yet — Crowned
  Heads Le Pâtissier Canonazo, $11.50/stick ($207 box of 20) at Cigars
  Direct; Viaje Honey & Hand Grenades The Shiv, $274/box of 25 at Atlantic
  Cigar Company (no single-stick price listed there). Skipped Dunbarton
  Sobremesa Cervantes Fino — every retailer page tried (JR Cigars 404'd,
  Neptune/Caribbean Cigars/Tobaccology either blocked the fetch or didn't
  expose a price, Smokingpipes shows it sold out) so nothing clean to record.
- **Scores**: no new critic reviews were confirmed tonight, so score recompute
  had nothing to act on. The big review queue (266 items, none yet decided
  by you) stayed untouched tonight — nothing new was proposed, and nothing
  was added directly since nothing there is marked approved.
- **Errors**: none. Site builds cleanly (18,040 pages). Stopping here for
  tonight given the weekday budget — accessories and lounges get their turn
  on the next two nights per the 3-way rotation.

## 2026-08-02 — Sunday run: lounges night

Today is a "lounges" night on the 3-way rotation with cigars and accessories
(day-of-month 2). Sunday, so a heavier catalog pass was allowed — spent it
chasing a third independent rating source for lounges still stuck below the
3-source LoungeScore minimum, since none of the pending lounge/city queue
proposals (Phoenix, Boston, Highlands Ranch) have an owner decision yet.

- **Scores**: found real TripAdvisor (4.5/5, 62 reviews) and Foursquare
  (8.7/10, 169 ratings) ratings for Corona Cigar Company & Diamond Crown
  Lounge (Orlando), joining its existing Google rating — that's 3
  independent sources now, so it has a published LoungeScore (91) for the
  first time. Also found a real Foursquare rating (8.1/10, 31 ratings) for
  Casa de Montecristo by JR Cigar (Mooresville, NC), which now has 2 of the
  3 needed sources — still "insufficient data," one more source away.
- Tried the same for five more lounges close to the threshold (The
  Debonair Cigar Lounge in LA, Casa de Montecristo's NYC 2nd Ave and Boca
  Raton locations) and three at zero ratings (Iwan Ries in Chicago, Holt's
  Cigar Company in Philadelphia, BURN by Rocky Patel in Atlanta) — Yelp and
  TripAdvisor both blocked automated access tonight, and Foursquare needs a
  login to show its rating page, so no usable numeric score came back for
  any of those. No guessed numbers were recorded; they stay as they were.
- **Queue**: checked for owner decisions on the three pending new-lounge
  proposals (Phoenix, Boston, Highlands Ranch) and the two pending factory
  profiles (Padrón's Tabacos Cubanica, AVO's OK Cigars) — all still
  awaiting your review, nothing new added or changed.
- One more found after that first pass: a Google rating (4.5/5, 1,008
  reviews) for BURN by Rocky Patel (Atlanta), via a cigar-lounge directory
  site that cited it — its first recorded source, still 2 away from
  publishing.
- Build passed cleanly before committing.

## 2026-08-01 — Weekday run: accessories night

Today is another "accessories" night on the 3-way rotation with cigars and
lounges (day-of-month 1, same slot as yesterday's 31 — this is expected,
not a bug). Kept it light since it's a weekday.

- **Scores**: chased a third independent numeric source for five accessories
  stuck below the 3-source AccScore minimum — NewAir CC-300H Humidor, Xikar
  Volta table lighter, Colibri Quasar Table Lighter, Xikar EX lighter, and
  Palio Cutter. Found plenty of real editorial coverage (CigarWeekly, Cigar
  Advisor, halfwheel, retailer pages) but nothing with an actual number
  attached — several retailer pages (Cigar Advisor, halfwheel, Cigars
  International) also blocked or paywalled the automated fetch. Since a
  guessed number isn't allowed, none of these got a new review. All five
  stay "insufficient data," still queued.
- **Prices checked**: three fresh price points recorded, all first-ever
  checks for these items so nothing to compare against yet — HUMI-CARE
  Crystal Gel Humidification Jar ($10.49, Thompson Cigar), Xikar 10-Cigar
  Travel Humidor ($47.49, Walmart), and Palio Cutter ($21.99, Thompson
  Cigar). No swings to flag.
- **Queue**: no new items added or resolved tonight.
- Build passed cleanly before committing.

## 2026-07-31 — Weekday run: accessories night

Today is an "accessories" night on the 3-way rotation with cigars and
lounges (see CLAUDE.md). Kept it light since it's a weekday.

- **Scores**: looked for a third independent scored source on four
  accessories stuck at 2 reviews — NewAir CC-300H Humidor, Xikar Volta
  table lighter, Palio Cutter, and Xikar PuroTemp Digital (Rectangle)
  Hygrometer. Found real, on-topic editorial reviews for all four (Blind
  Man's Puff on the Volta, Developing Palates on the Palio Cutter,
  SmokeDock on the NewAir, Cigar Advisor on the PuroTemp) — but every one
  of them gave a categorical verdict ("Great — Highly Recommend", an
  enthusiastic writeup, etc.) rather than a numeric score. Since AccScore
  requires a real number and inventing one isn't allowed, none were added.
  All four stay at "insufficient data," same as before.
- **Prices checked**: one clean price found and recorded — Xikar EX Single
  Lighter (Black), $74.99 at Watch City Cigar, first-ever check for this
  item so nothing to compare against yet. Cigars International, CIGAR.com,
  and Best Cigar Prices all blocked the automated fetch (403) for the other
  candidates tried (Palio Cutter, PuroTemp Hygrometer), so those were
  skipped rather than guessed at.
- **News**: no accessory news search done tonight — ran out of easy runway
  after the score/price research above, so didn't start a new search this
  late in the weekday budget.
- **Queue**: nothing new proposed tonight; no owner-approved items were
  waiting to act on.
- **Errors**: none. Site builds cleanly (17,467 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-29 — Weekday run: lounges night

Today is a "lounges" night on the 3-way rotation (see CLAUDE.md). Keeping it
light since it's a weekday.

- **Ratings research**: looked for new cited ratings on the five lounges
  sitting at exactly 1 source (Debonair Cigar Lounge in LA, Casa de
  Montecristo Manhattan 2nd Ave, Corona Cigar & Diamond Crown Lounge in
  Orlando, Casa de Montecristo by JR Cigar in Mooresville NC, and Casa de
  Montecristo Boca Raton) to try to push them over the 3-source minimum for a
  LoungeScore. No new ratings were added tonight — Yelp and TripAdvisor both
  blocked direct access to their pages, and the secondary sites that mirror
  their numbers either didn't clearly say which platform (Google/Yelp/
  TripAdvisor) their number came from, or turned out to just be repeating a
  rating we'd already recorded. Rather than guess, nothing was written for
  these five — they stay as-is until a source that can be confidently cited
  turns up.
- **New lounge queued**: found The Smoking Cave, a real cigar lounge and
  retailer in Highlands Ranch, CO (south Denver metro), not yet in our
  directory. Added it to the review queue for your approval rather than
  publishing directly — a couple of details (exact walk-in vs. membership
  split, and firm confirmation that indoor smoking is legally permitted
  there) need a quick human check first. See `data/review-queue.json`.
- **Nothing queued or skipped due to errors** beyond the above — the site
  build was verified clean before this was pushed.

## 2026-07-27 — Weekday run: cigars night

Today is a "cigars" night on the 3-way rotation (see CLAUDE.md). Keeping it
light since it's a weekday.

- **Prices checked**: seven Padrón 1964 Anniversary Series Maduro vitolas
  that had never been price-checked before (Diplomatico, Hermoso, Imperial,
  Monarca, Principe, Pyramide, Torpedo), all from Famous Smoke Shop. First
  check for all seven, so nothing to compare against and nothing flagged.
- **Reviews**: looked for a third independent source to clear the 3-source
  StickScore minimum on two queued cigars — Rocky Patel Decade Toro and
  Arturo Fuente Añejo Reserva No. 48 (both currently sit at 2 sources). Found
  plenty of general coverage of both lines, but nothing that was a numeric
  score for that *exact* vitola from a source we don't already have — close
  matches were for different sizes (e.g. a Cigar Dojo review of the Añejo
  No. 888, not the No. 48) or different products entirely (a Cigar Coop
  review of a 2012 Limited Edition Decade, not the regular Toro). Didn't use
  any of them rather than guess at a match. Both stay at 2 sources.
- **News**: added one brief — halfwheel's report that Habanos S.A. is
  moving the Cohiba Talismán into regular production as part of Cohiba's
  60th anniversary. Note this is the Cuban Habanos S.A. Cohiba, a different
  company from the General Cigar-made Cohiba already in our database, so no
  existing catalog entry was linked.
- **Queue**: skimmed data/review-queue.json (235 items) — nothing has an
  owner decision yet, so nothing to action from it tonight.
- **Errors**: none. Site builds cleanly (301,819 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-26 — Sunday run: lounges night (heavier catalog pass)

Today was a "lounges" night on the 3-way rotation (see CLAUDE.md). Since it's
Sunday, I spent more time on this than a weekday run, focused on pushing
existing lounges over the 3-source minimum for a real LoungeScore, or adding
a first source to ones that had none.

- **BURN by Rocky Patel (Naples, FL)**: added a Yelp rating (4.0/5, ~196
  reviews) alongside its existing Google and TripAdvisor ratings. That's now
  3 independent sources, so it has a real LoungeScore for the first time
  (~84.7/100).
- **The Debonair Cigar Lounge (Los Angeles)**: added its first rating —
  Yelp, 4.8/5, 105 reviews. Still only 1 source, so it stays "insufficient
  data" for now; needs 2 more independent sources before a score can publish.
- Spent a good amount of research time trying to find clean, verifiable
  second/third ratings for several other lounges that only have one source
  today (Orlando's Corona Cigar/Diamond Crown, Mooresville's Casa de
  Montecristo, Boca Raton's Casa de Montecristo, the Manhattan Casa de
  Montecristo). Yelp and TripAdvisor block automated page fetches directly,
  and search results for these gave inconsistent or unclear numbers (several
  low-quality directory sites disagreed with each other on the same venue's
  rating) — rather than guess, I left these alone tonight. Same for a
  handful of "best cigar lounge" list sites (aicigarexplorer.com,
  flavoredtimes.com, cigarworld.com) that turned up in search — I don't know
  these publications well enough to vouch for them as credible, so I didn't
  cite them; if the owner recognizes any of these as legitimate, that'd be
  useful to know.
- **New lounges/cities**: none proposed tonight — didn't find a candidate I
  was confident enough in to write up properly given time spent above.
- **Queue**: nothing new proposed tonight; no owner-approved items were
  waiting to act on.
- **Errors**: none. Site builds cleanly (301,819 pages).

## 2026-07-24 — Weekday run: cigars night

Today was a "cigars" night on the 3-way rotation with accessories and
lounges (see CLAUDE.md). Kept it light since it's a weekday.

- **News**: added one brief — halfwheel's coverage of J.C. Newman shipping
  the fourth LeRoy Neiman Collector's Edition (a 6 1/2 x 56 toro grande,
  same blend as the first three releases, new box art depicting Marilyn
  Monroe serenading President Kennedy). Also logged it on the release
  calendar and cross-linked the two, since J.C. Newman is already a brand
  in our catalog (added a few nights back) — no matching "LeRoy Neiman"
  line exists yet, so nothing to link to the main catalog.
- **Prices checked**: Aging Room Quattro Nicaragua Maestro ($143.99/10-pack,
  Thompson Cigar) and CAO Brazilia Gol! ($152.99/box of 20, Thompson Cigar)
  — both first-ever checks, nothing to compare against, nothing flagged.
  Also looked at Romeo y Julieta Añejo Piramide, but the only pricing found
  online was for the Cuban Habanos "Piramides Añejados" line (a different
  product from our domestic Altadis USA "Romeo Añejo"), so skipped it
  rather than record a mismatched price. Couldn't find a size-matched price
  for Plasencia Alma Fuerte Generación V either, so skipped that too.
- **Scores**: no new critic reviews came in tonight, so nothing needed
  recomputing. (Note for the owner: several queued items, like the Arturo
  Fuente Añejo Reserva No. 48, show up with 3 total review rows but still
  only 2 truly *independent* sources — Cigar Aficionado reviewed it twice.
  That's why they're still sitting at "insufficient data" rather than a
  bug.)
- **Queue**: nothing new proposed tonight; no owner-approved items were
  waiting to act on.
- **Errors**: none. Site builds cleanly (174,073 pages).

## 2026-07-23 — Weekday run: lounges night

Today was a "lounges" night on the 3-way rotation with cigars and
accessories (see CLAUDE.md). Kept it light since it's a weekday. Lounges
have no prices, so the Price refresh step doesn't apply — skipped.

- **Ratings**: tried again to push BURN by Rocky Patel (Naples) — currently
  Google + TripAdvisor, needs just 1 more independent source — over the
  3-source minimum. Yelp and TripAdvisor's own pages both blocked automated
  fetching (403s), and a "Postcard" aggregator site showing 4.5 stars from
  960 reviewers didn't hold up as a genuine independent source since its
  own methodology isn't disclosed (same caution as the Colibri V-Cut
  sentiment-aggregator site skipped on accessories night). Also tried
  Casa de Montecristo (Manhattan 2nd Ave) and Corona Cigar Company &
  Diamond Crown Lounge (Orlando), both at 1 source and needing 2 more —
  found TripAdvisor listings for both but couldn't retrieve the actual
  star numbers (blocked). Nothing recorded rather than guess; all three
  stay at their current source counts, still "insufficient data."
- **New lounge proposed**: found Boston Cigar Club & Shop (73 Main St,
  Charlestown, MA — a Boston neighborhood), a real cigar lounge and shop.
  Boston isn't in our directory yet. Queued it for your review rather than
  adding it directly, since it's a new city — and flagged in the queue item
  itself that public sources are unclear on walk-in vs. membership access
  and don't explicitly confirm indoor smoking is allowed, so that needs a
  quick confirmation before publishing either way. No ratings for it yet.
- **Errors**: none. Site builds cleanly (133,689 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-21 — Weekday run: cigars night

Today is a "cigars" night on the 3-way rotation (see CLAUDE.md). Keeping it
light for the weekday.

- **News**: added one brief — halfwheel's report that General Cigar is
  bringing the Cohiba Talismán (a 6 1/8 x 54 double toro with a pigtail cap)
  back as a standing, regular-production release as part of Cohiba's 60th
  anniversary celebrations, after previously only appearing in limited runs.
- **Prices checked** (first-ever checks for all four, so nothing to compare
  against and nothing flagged): Davidoff Yamasá Toro ($314.65/case of 12,
  Binny's Beverage Depot), Perdomo 20th Anniversary Sun Grown Epicure
  ($229.99/box of 24, Famous Smoke Shop), E.P. Carrillo Encore Majestic
  ($205.00/box of 20, Windy City Cigars), La Flor Dominicana Double Ligero
  Chisel ($216.97/box of 20, The Cigar Shop).
- **Reviews / scores**: looked for a third source on the queued Padrón 1926
  Serie No. 35 Maduro (currently only Cigar Aficionado). Found a 2011 Cigar
  Coop review of "Padrón 1926 Serie Maduro" and a Leaf Enthusiast score, but
  couldn't confirm the Cigar Coop review was specifically the No. 35 vitola
  (the page returned a 403 to automated fetching) and Leaf Enthusiast isn't
  one of our established sources — didn't use either rather than guess.
  Stays queued.
- Site builds cleanly (38,781 pages). Stopping here for tonight given the
  weekday turn budget — accessories and lounges sit out this rotation, and
  no new brands/lines/scores needed the human review queue tonight beyond
  what was already there. Nothing else needs your attention.

## 2026-07-19 — Sunday run, part 1: accessories night — 3 accessories crossed into a published score
Today is an "accessories" night on the 3-way rotation with cigars and lounges
(day-of-month mod 3 = 1, see CLAUDE.md). Since it's Sunday, a heavier catalog
pass was allowed, so tonight's focus was clearing out accessories stuck at
"2 of 3 sources" in the review queue — a batch of new accessories was added
recently and many are sitting just short of a published AccScore.

- **Scores published for the first time** (found a genuine, independent 3rd
  source — Holt's Cigar Company's own customer-rating average, distinct from
  the retailers already on file for each item — and recomputed):
  - Xikar 009 Punch Cutter: AccScore 95.8 (Holt's: 4.67/5 across 3 reviews)
  - HUMI-CARE Crystal Gel Humidification Jar (4 oz): AccScore 96.7 (Holt's:
    5.00/5 across 8 reviews)
  - Colibri V-Cut Cutter: AccScore 97.3 (Holt's: 5.00/5 across 5 reviews,
    listed there in a Black/Gold finish rather than the Black/Chrome variant
    already on file — same underlying product line)
- **Researched but not used**: tried to find a genuine 3rd numeric source for
  Xikar Volta, Xikar EX, Xikar PuroTemp Digital Hygrometer, Boveda 65% RH
  Size 60, Xikar 10-Cigar Travel Humidor, and the Nathan Scott Lester Cigar
  Log Book. Found real editorial write-ups (Blind Man's Puff, Developing
  Palates) but they gave only qualitative "highly recommend"-style verdicts
  with no numeric score to record — recording a made-up number to hit the
  minimum would violate the "never invent a score" rule, so these stay
  queued. A couple of retailer pages that might have had star ratings
  blocked the fetch (Thompson Cigar, Cigars International, Neptune Cigar on
  some pages). One Blind Man's Puff hygrometer review turned out to cover a
  different (wireless) Xikar product, not the one in our database, so it
  wasn't used either.
- **Errors**: none otherwise. Site builds cleanly (3,309 pages).

- **Prices checked** (5 accessories, all first-ever checks so nothing to
  compare against and nothing flagged): Xikar 009 Punch Cutter ($113.00,
  Humidor Discount), Colibri Quasar Table Lighter ($155.00, Walmart), Vertigo
  Cyclone by Lotus ($14.99, Lotus's own site), Xikar Volta tabletop lighter
  ($164.99, eLighters.com), Colibri V-Cut Cutter ($80.00, Humidor Discount).
  Tried a few more (Palio Cutter, Prestige Import Group Onyx Humidor, Mantello
  Royal Glass-Top Humidor, NewAir CC-300H, HUMI-CARE Crystal Gel Jar) but
  every retailer page tried for those either blocked the fetch or didn't
  show a price in what came back — skipped rather than guess.
- **News**: added one brief — Biz New Orleans' coverage of CigarBros
  unveiling the FreshBox, a roughly 50-cigar desktop humidor system (made
  from recyclable expanded polypropylene, magnetic stacking, 69% Boveda
  humidification) at the April 2026 PCA Trade Show, priced $99.99-$199
  depending on series. It's a whole new system/brand rather than a single
  product we already catalog, so the brief stands alone with no linked
  accessory page for now.
- **Review queue**: unchanged tonight (108 items still waiting on you,
  mostly accessories sitting at "1 or 2 of 3 sources" after last week's
  batch of new additions — no rush, skim whenever you have a few minutes).
- **Errors**: none. Site builds cleanly (3,309 pages) after every step
  tonight. That's everything for tonight's accessories-focus run.

## 2026-07-18 — Weekday run: cigars night — 1 news brief, 3 price checks, 1 release logged
Today was a "cigars" night on the 3-way rotation with accessories and
lounges (day-of-month mod 3 = 0, see CLAUDE.md). Kept it light since it's
a weekday.

- **News**: added one brief — halfwheel's coverage of E.P. Carrillo's new
  Encore Noir II, an all-Nicaraguan limited blend built in the same
  Celestial No. 2 size as our existing Encore Celestial vitola but a
  genuinely different product (mainly international, with a 250-box U.S.
  allotment going to Two Guys Cigars in New Hampshire at $17/cigar for a
  July 24-25 launch event). Didn't link it to the existing Encore Celestial
  page since it's a distinct blend, not the same cigar.
- **Prices checked** (all first-ever checks for these three, so nothing to
  compare against and nothing flagged): Davidoff Nicaragua Toro
  ($306.00/box of 12, Atlantic Cigar Company), Foundation Charter Oak
  Rothschild ($127.99/box of 20, Cigars.com), H. Upmann 1844 Reserve
  Robusto ($207.99/box of 25, Thompson Cigar).
- **Release calendar**: the Encore Noir II news brief is itself a release
  report, so it's now also logged on `/calendar` (E.P. Carrillo Encore Noir
  II, expected July 2026), cross-linked back to the news brief.
- **Reviews / scores**: looked for a third source on the queued Arturo
  Fuente Añejo Reserva No. 48 (currently 2: Cigar Aficionado, Stogies on
  the Rocks). Found general Añejo-line coverage from halfwheel and Cigar
  Dojo, but nothing with a numeric score for this exact No. 48 vitola, and
  no retailer user-rating average either — didn't use it, stays queued.
- **Errors**: none. Site builds cleanly (2770 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-17 — Weekday run: lounges night — 1 lounge crosses LoungeScore threshold
Today was a "lounges" night on the 3-way rotation with cigars and
accessories (see CLAUDE.md). Kept it light since it's a weekday. Lounges
don't have a price-refresh step (no pricing on lounge pages), so tonight's
work focused on finding new cited ratings for existing lounges.

- **Ratings found**: added a TripAdvisor rating for Grand Havana Room
  (Beverly Hills) — 5.0/5 from 7 reviews, cited via OverlookMaps.com. That
  was its third independent source (it already had Google and Yelp), so it
  published a LoungeScore for the first time tonight: 94.7.
- **Tried and couldn't confirm**: looked for a third source on BURN by
  Rocky Patel (Naples, currently at 2: Google + TripAdvisor). Found a 2020
  Cigar Journal editorial feature on the lounge, but it carries no numeric
  score, so it can't feed the aggregate — skipped rather than force a
  number that isn't there. Also tried to confirm exact Yelp/TripAdvisor
  star ratings for Casa de Montecristo's Manhattan (2nd Ave) location
  (currently at 1: Google only) and Corona Cigar Company & Diamond Crown
  Lounge in Orlando (also at 1), but couldn't verify exact numbers from
  what was reachable tonight — several review sites blocked automated
  fetches. Left both queued as before rather than guess at a figure.
- **New lounges/cities**: none proposed tonight — stayed focused on
  pushing existing "insufficient data" lounges toward the 3-source minimum
  given the weekday budget.
- **Errors**: TripAdvisor and Yelp blocked direct page fetches (403) for
  a couple of lookups tonight; worked around it via search snippets and an
  aggregator site (OverlookMaps.com) where the numbers could be
  cross-confirmed, and skipped anywhere they couldn't be. Site builds
  cleanly (2287 pages). Stopping here for tonight given the weekday budget.

## 2026-07-16 — Weekday run, part 1: cigars night — 1 news brief, 2 price checks
Today was a "cigars" night on the even/odd alternation with the accessories
side (see CLAUDE.md).

- **News**: added one brief — halfwheel's coverage of E.P. Carrillo's Deep
  Blue Limited Edition 2026, a single 6 x 56 "Hades" toro extra (Jalapa,
  Nicaragua wrapper, Honduran binder, Nicaraguan filler), $22/stick, capped
  at 2,500 numbered boxes of 20. E.P. Carrillo is already in our database
  but this Deep Blue line isn't yet, so the brief stands alone with no
  linked cigar page.
- **Prices checked** (both first-ever checks for these two, so nothing to
  compare against and nothing flagged): Camacho Corojo Robusto ($185.99/box
  of 20, JR Cigars), Alec Bradley Prensado Robusto ($292.99/box of 24, JR
  Cigars). Couldn't pin down a clean box price for Davidoff Nicaragua Toro
  (most retailers listed it in boxes of 12 without a clear box total, or the
  page 404'd) — skipped rather than guess.
- Site builds cleanly (1448 pages) after these additions.

**Update, same run**: found a genuine third source for the queued Oliva
Serie V Maduro Toro (only 2 sources before) — a Holt's Cigar Company staff
review (92/100, dated 2021-05-20) confirmed to carry a real numeric score.
That brings it to 3 independent sources, so StickScore is now published:
95.3. Rewrote its summary review and consensus tasting notes to reflect the
new score (all three sources single out consistent construction and
maduro-driven sweetness). Removed it from the review queue. Didn't attempt
sub-scores (flavor/construction/complexity/value) — the source text doesn't
give enough detail to back all four honestly, so left them unset rather than
guess. Site still builds cleanly (1448 pages).

If an entry starts with **NEEDS-ATTENTION**, something didn't go cleanly and
is worth a look. Otherwise, everything below was routine.

Check `data/review-queue.json` weekly for anything waiting on your approval —
new brands/lines, unusual price swings, and low-confidence scores all land
there instead of publishing automatically.

---

## 2026-07-15 — Weekday run: accessories night
Today was an "accessories" night on the even/odd alternation with the cigar
side (see CLAUDE.md). Kept it light since it's a weekday.

- **News**: added one brief — Cigar Aficionado's coverage of Les Fines
  Lames' Flying Tigers Limited Edition accessories for America's 250th
  anniversary: a $199 Le Petit cigar knife and a $125 Duo leather cigar
  case, both finished in black with the WWII squadron's shark-mouth motif,
  only 250 of each made. Neither product is in our database yet, so the
  brief stands alone.
- **Prices checked**: Quality Importers Capri Glasstop Desktop Humidor —
  $20.00 (on sale from $49.99) at Wilke Pipe Tobacco, the first-ever price
  check for this item, so nothing to compare against and nothing flagged.
  Tried to also price the Prestige Import Group Onyx humidor and the Xikar
  Xi1 cutter, but every retailer page I tried (Walmart, Pipes and Cigars,
  Best Cigar Prices, Humidor Enthusiast, Xikar's own site) either blocked
  the fetch (403/429) or didn't render pricing — skipped both rather than
  guess.
- **Reviews / scores**: found a genuine third independent source for the
  queued Xikar Xi2 cutter — Holt's Cigar Co. (4.71/5, 7 verified-buyer
  ratings), joining HumidorDiscount.com and Famous Smoke Shop. That crosses
  the 3-source minimum, so it now has a published AccScore of 88.7 and has
  been removed from the review queue. Also looked for a third source on the
  Xikar Volta table lighter (still stuck at 2: Holt's, Wayfair) but didn't
  find anything new — stays queued as before.
- **Errors**: none. Site builds cleanly (1,427 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-13 — Weekday run, part 1: accessories night — 1 news brief, 2 price checks
Today was an "accessories" night on the even/odd alternation with the cigar
side (see CLAUDE.md).

- **News**: added one brief — Cigar Aficionado's coverage of J.C. Newman's
  America250 Cigar Humidor, a $2,750, 50-piece limited run made with Milwaukee
  Humidor Co. featuring a marquetry map of the U.S. and shipping with 50 of a
  new all-American cigar, The American Perfecto. Neither the humidor nor
  J.C. Newman is in our database yet, so the brief stands alone with no linked
  product page.
- **Prices checked** (both first-ever checks, so nothing to compare against
  and nothing flagged): TISFA Acrylic Desktop Cigar Humidor ($19.98 at XIFEI,
  the maker's own site) and Blazer PB207 "The Torch" ($49.00 at Simrell
  Collection). Tried three different retailer pages for the Xikar Volta table
  lighter (Cigar.com, CigarPlace.biz, Quality Importers, BestCigarPrices) —
  all blocked the fetch (403) or didn't show a usable price, so it was
  skipped rather than guessed.
- **Reviews / scores**: looked for a genuine third source for the Xikar Volta
  (currently has 2: Holt's Cigar Co., Wayfair). Found a listing on
  humidorenthusiast.com and a Neptune Cigar product page, but neither carries
  a customer rating or review — just retailer listings with no reviews
  submitted. A "cigaraccessories.review" result from search didn't resolve to
  a real site, so it wasn't used. No new score added; stays queued as
  insufficient sources.
- **Errors**: none otherwise. Site builds cleanly.

## 2026-07-12 — Sunday catalog pass, part 1: 1 news brief, 6 price checks
Today's Sunday, so a heavier catalog pass was allowed — more price checks than
a typical weekday.

- **News**: one brief — nine premium cigar makers (including Arturo Fuente,
  Oliva, My Father Cigars, Padrón, and Rocky Patel, all brands we carry) sued
  the FDA in the U.S. Court of Federal Claims for $10M+ in user-fee refunds,
  following the industry's earlier win exempting premium cigars from FDA
  regulation. Source: halfwheel, July 10.
- **Prices checked** (all recorded, none flagged as unusual swings):
  AJ Fernandez New World Toro ($167.99/box of 21, JR Cigars, first-ever
  check), AJ Fernandez San Lotano Requiem Toro ($174.99/box of 20, JR Cigars,
  first-ever check — matched to the Habano wrapper variant specifically,
  since that's the one that's actually 6"x54 like our record), Montecristo
  Classic No. 2 Torpedo ($415.99/box of 20, JR Cigars, first-ever check),
  Padrón 1964 Anniversary Exclusivo Maduro ($409.99/box of 25, JR Cigars),
  Arturo Fuente Hemingway Short Story ($178.99/box of 25, JR Cigars), Rocky
  Patel Decade Toro ($256.99/box of 20, JR Cigars).
- **Skipped, not guessed**: Davidoff Yamasa Toro — two retailers' pages
  wouldn't reveal a clean price tied to a specific box size. Romeo Añejo
  Piramide — kept finding a same-named-but-different "Romeo by Romeo y
  Julieta" line instead of the actual Añejo line; skipped rather than record
  a mismatched price. Oliva Serie V Melanio Robusto — found the right JR
  Cigars product page but couldn't get pricing off it. None of these were
  guessed at.
## 2026-07-12 — Sunday catalog pass, part 2: spec conflict resolved, no new scores
- **Davidoff Nicaragua Toro spec conflict resolved**: last night's queue item
  flagged that JR Cigars showed 5.5"x50 while our database says 5.5"x54.
  Checked two more independent sources (Neptune Cigar's listing and a
  broader search including Davidoff's own specs) — both confirm 5.5"x54.
  Our database was right; JR Cigars' page appears to be the outlier (maybe
  a mislabeled listing). Removed the queue item — nothing for you to decide
  here. Didn't record a new price against it tonight since I couldn't get a
  clean price from a source I'd already confirmed matches on size; that can
  happen another night.
- **Reviews / scores**: tried to find genuine third sources for two
  cigars close to the 3-source threshold — AJ Fernandez New World Toro
  (needs 1 more) and Rocky Patel Decade Toro (needs 1 more). For New World,
  everything findable was for different sub-lines (Dorado, Connecticut,
  Puro Especial) rather than the plain Toro in our database. For Decade,
  found a Holt's Cigar Co. staff review but its score covered the whole
  Decade line, not the Toro vitola specifically. Didn't use either — same
  "must match the exact vitola" standard as previous nights. No new scores
  added; both stay queued as before.
- **Errors**: none. Site builds cleanly (380 pages). That's everything for
  tonight's heavier Sunday pass — a fuller batch of price checks than usual,
  one industry news brief, and one queue item cleared.

## 2026-07-04 — Weekday run: 1 price, 1 news brief
Kept it light since it's a weekday. What happened:

- **Prices checked**: Oliva Serie V Melanio Robusto — $98.95 for a box of 10
  from Famous Smoke Shop (currently on a 35%-off sale). This is the first
  price ever recorded for this one, so there was nothing to compare against
  and nothing got flagged.
- **Also checked but skipped**: Rocky Patel Vintage 1990 Toro (the retailer
  page showed a suspiciously high single-stick price with box options that
  wouldn't resolve, so I didn't trust it) and Davidoff Nicaragua Toro (the
  site that had a clear price blocked the request). Rather than guess, both
  are left for another night.
- **News**: added one brief — halfwheel's report that Drew Estate's CEO,
  Glenn Wolfson, passed away on June 29 at age 70. No changes expected to
  Liga Privada or Undercrown lines.
- **Reviews / scores**: no new critic reviews found tonight, so no
  StickScores changed.
- **Errors**: none. Site builds cleanly.
- Nothing new was added to `data/review-queue.json` this run — it still has
  23 items waiting on you whenever you have a few minutes.

## 2026-07-04 — NEEDS-ATTENTION: fallback commit
The nightly run left uncommitted changes (Claude exit code: 1).
Committed automatically so nothing is lost; please check this run's logs in the Actions tab.

## 2026-07-04 — Weekday run: 3 prices, 1 news brief
Kept it light since it's a weekday. What happened:

- **Prices checked**: Padron 1964 Anniversary Exclusivo Maduro ($409.99/box of
  25), Arturo Fuente Hemingway Short Story ($178.99/box of 25), and Rocky
  Patel Decade Toro ($256.99/box of 20) — all from JR Cigars. These are the
  first price checks ever recorded for these three, so there was nothing to
  compare against and nothing got flagged.
- **Also checked but skipped**: Oliva Serie V Melanio Robusto and Liga Privada
  No. 9 Toro — the retailer pages I could reach didn't clearly state the box
  size for the price shown, so rather than guess I skipped both. They can be
  rechecked another night.
- **News**: added one brief — Cigar Aficionado's report that Casa Carrillo is
  bringing back its "Pledge of Allegiance" Toro for July 4th this year.
- **Reviews / scores**: no new critic reviews were added tonight. I looked for
  additional independent sources for a few of the cigars sitting in your
  review queue (waiting on a 3rd source) but couldn't confirm real scores
  with dates and links I was confident in, so I left the queue as-is rather
  than risk adding shaky data. That catch-up work is better suited to the
  heavier Sunday session.
- **Errors**: none. Site builds cleanly.
- Nothing new was added to `data/review-queue.json` this run — it still has
  23 items waiting on you whenever you have a few minutes.

## 2026-07-04 — NEEDS-ATTENTION: fallback commit
The nightly run left uncommitted changes (Claude exit code: 1).
Committed automatically so nothing is lost; please check this run's logs in the Actions tab.

## 2026-07-06 — NEEDS-ATTENTION: run did not finish cleanly
This is a quota issue, not a bug: the nightly automation shares your Claude Pro usage limit with your own daytime use, and tonight's budget was already used up. Nothing to fix — it'll work again once your quota resets. Nothing was changed or committed tonight.

## 2026-07-07 — Weekday run: 3 prices, 1 news brief
Kept it light since it's a weekday. What happened:

- **Prices checked**: Padrón 1926 Serie No. 35 Maduro ($391.99/box of 24),
  My Father Flor de las Antillas Toro ($166.99/box of 20), and Montecristo
  White Series Toro ($412.99/box of 27) — all from JR Cigars. These are the
  first price checks ever recorded for these three, so there was nothing to
  compare against and nothing got flagged.
- **News**: added one brief — halfwheel's report that Arturo Fuente's 2026
  Father & Son sampler (shipped June 12, $275 MSRP) includes two new cigars:
  a Fuente Fuente OpusX 25 Double Robusto and a new Don Carlos The Man
  honoring the line's 50th anniversary.
- **Reviews / scores**: tried to find a third independent source for a few
  cigars sitting in your review queue (waiting on one more source each), but
  halfwheel's site blocked every page fetch tonight (a "payment required"
  response, same kind of block seen on other sites in past runs). Rather
  than guess at a score, I left the queue as-is. Worth another try on a
  future night, ideally the heavier Sunday session.
- **Errors**: none otherwise. Site builds cleanly.
- Nothing new was added to `data/review-queue.json` this run — it still has
  23 items waiting on you whenever you have a few minutes.

## 2026-07-08 — Weekday run: 3 prices, 1 news brief
Kept it light since it's a weekday. What happened:

- **Prices checked**: Rocky Patel Vintage 1990 Toro ($216.99/box of 20),
  Liga Privada No. 9 Toro ($429.99/box of 24), and Romeo y Julieta Reserva
  Real Toro ($253.99/box of 25) — all from JR Cigars. These are the first
  price checks ever recorded for these three, so there was nothing to
  compare against and nothing got flagged.
- **News**: added one brief — Cigar Aficionado's report that Davidoff's
  parent company posted 2.5% sales growth for 2025 (545.3 million Swiss
  francs, about $680 million) and made over 36 million cigars, crediting
  the Davidoff and Zino lines plus expanded production in the Dominican
  Republic and Honduras.
- **Reviews / scores**: found a lead on a possible new Cigar Aficionado
  score for My Father Le Bijou 1922 Toro (93 points, May/June 2026 issue),
  but when I checked the cigar's actual rating page directly it still
  showed the same 90-point review from 2021 already in the database — so
  the "93" wasn't a confirmed, distinct data point and I didn't add it
  rather than risk a wrong score. No new critic reviews added tonight, and
  no vitola had enough new sources to recompute its StickScore. halfwheel
  was blocked again tonight (payment-required response), same as recent
  runs.
- **Errors**: none. Site builds cleanly.
- Nothing new was added to `data/review-queue.json` this run — it still has
  23 items waiting on you whenever you have a few minutes.

## 2026-07-06/08 — Manual catch-up session (owner-requested, not automated)
The automation had been failing (quota limits, then a scheduling bug, both
now fixed), so the owner asked to do a session of the same work by hand
instead of waiting further. The automation started succeeding on its own
partway through this session and kept running nightly while this work was
in progress — this entry's numbers are reconciled against all of that,
not just a single snapshot.

- **New reviews found**: 8 of 13 cigars stuck at "2 of 3 sources" got a
  genuine 3rd independent review and now have real StickScores for the
  first time, with sub-scores and rewritten summaries: Hemingway Short
  Story, Serie V Melanio Robusto, Flor de las Antillas Toro, My Father
  Robusto, Rocky Patel Vintage 1990 Toro, Liga Privada No. 9 Toro,
  Undercrown Maduro Gran Toro, and Davidoff Nicaragua Toro. The other 5
  (Añejo Reserva No. 48, Serie V Maduro Toro, Decade Toro, New World Toro,
  Montecristo White Series) stay queued.
- **Prices checked**: 8 more vitolas got a price check. A few turned out to
  overlap with prices the automation checked independently on its own
  nightly runs around the same time — all landed on the same real prices,
  a good consistency signal. Both are kept; price history is meant to
  accumulate checks over time.
- **News**: added two more briefs (Wildfire Cigar Co.'s Radio Octave, and a
  new AJ Fernandez-made Romeo y Julieta Reserva Real Nicaragua Profundo —
  a different product from the Reserva Real already in this database, not
  linked to it).
- **Review queue**: 23 → 15 items.
- Lesson for future sessions: when doing manual work alongside an active
  automation, `git fetch` and reconcile immediately before every commit,
  not just once — real work can land from either side at any time, and
  price/critic-review data is additive by design so overlaps are rarely
  a real conflict, just something to check for.

## 2026-07-09 — NEEDS-ATTENTION: run did not finish cleanly
This is a quota issue, not a bug: the nightly automation shares your Claude Pro usage limit with your own daytime use, and tonight's budget was already used up. Nothing to fix — it'll work again once your quota resets. Nothing was changed or committed tonight.

## 2026-07-09 — Weekday run, part 1: 3 prices, 1 news brief, 1 spec conflict queued
Quota was available for a second try tonight. Kept it light since it's a weekday.

- **News**: added one brief — Cigar Aficionado's report from the 2026 PCA
  Trade Show that Oliva will release a Serie V Melanio Edición Año 2026 in a
  tapered Perfecto Round shape, expected this fall.
- **Prices checked**: My Father Le Bijou 1922 Toro ($261.99/box of 23),
  Liga Privada T52 Toro ($429.99/box of 24), and Montecristo Epic Toro
  ($172.99/box of 10) — all from JR Cigars, all first-ever price checks for
  these three, so nothing to compare against and nothing flagged.
- **Spec conflict found and queued, not guessed**: tried to check a price
  for Davidoff Nicaragua Toro, but JR Cigars lists that vitola as 5.5" x 50
  ring gauge while our database has it as 5.5" x 54. Rather than record a
  price against a size that might not match, I skipped it and added it to
  the review queue for you to confirm which is correct.
- **Reviews / scores**: looked for a third source on a couple of queued
  cigars (Arturo Fuente Añejo Reserva No. 48, Montecristo Epic Toro).
  Found a Cigar Dojo review, but it turned out to be for a different
  sub-line (Epic Vintage 12, not the regular Epic) so I didn't use it.
  Another candidate source (CigarSense.com) blocked the fetch. No new
  scores added tonight.
- **Errors**: none otherwise. Site builds cleanly. That's everything for
  tonight — kept it deliberately light since it's a weekday.

## 2026-07-10 — Weekday run: 1 news brief, 3 first-ever price checks
Kept it light again since it's a weekday. Today was a "cigars" night on the
even/odd alternation with the accessories side (see CLAUDE.md).

- **News**: added one brief — halfwheel's review of the E.P. Carrillo (Casa
  Carrillo) Deep Blue Limited Edition 2026, a 6 x 56 toro extra with a
  Jalapa, Nicaragua wrapper. This brand isn't in our database yet, so the
  brief stands alone with no linked cigar page.
- **Prices checked** (all first-ever checks for these three, so nothing to
  compare against and nothing flagged): My Father No. 1 Robusto ($232.99/box
  of 23, JR Cigars), Undercrown Maduro Gran Toro ($225.99/box of 25, JR
  Cigars), Romeo y Julieta 1875 Bully ($177.99/box of 25, JR Cigars).
- **Reviews / scores**: tried to find a genuine third source for a couple of
  queued "insufficient sources" cigars (Montecristo Epic Toro, Rocky Patel
  Decade Toro). For Epic, everything findable was for the Vintage 12 or
  Craft Cured sub-lines, not the plain Epic Toro already in our database —
  didn't use it, since it's a different product. For Decade, only saw an
  unverifiable secondhand mention of a Cigar Snob score with no reviewable
  page behind it — skipped rather than record a score I couldn't confirm
  firsthand. No new scores added tonight; both stay queued as before.
- **Errors**: none. Site builds cleanly. Stopping here for tonight given the
  weekday budget — nothing left mid-task.

## 2026-07-11 — Weekday run, part 1: accessories night — 1 news brief, 1 price check
Today was an "accessories" night on the even/odd alternation with the cigar
side (see CLAUDE.md).

- **News**: added one brief — halfwheel's coverage from the PCA 2026 trade
  show of a Brizard & Co. collaboration with Arturo Fuente, Florence
  marquetry artisan Christian Maccarrone, and S.T. Dupont: a $5,700
  limited-edition (99 pieces) Le Grand lighter. No accessory in our database
  yet to link it to, so the brief stands alone.
- **Prices checked**: Case Elegance Renzo Glass Top Humidor — $97.65 on the
  maker's own site (on sale from $114.99), the first-ever price check for
  this item, so nothing to compare against and nothing flagged. Couldn't
  find a listed price on Bespoke Post to add a second retailer.
- **Reviews / scores**: the Renzo already has 3 sources and a published
  AccScore (99.4); didn't go looking for more since it already clears the
  minimum.
- **Errors**: none. Site builds cleanly.

## 2026-07-13 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-07-14 — Weekday run: cigars night
Today was a "cigars" night on the even/odd alternation with the accessories
side (see CLAUDE.md). Kept it light since it's a weekday.

- **News**: added one brief — halfwheel's coverage of CAO's limited-edition
  America 250th Anniversary, an all-American-tobacco 5.5 x 55 box-pressed
  robusto (broadleaf/Connecticut shade wrapper, Connecticut habano binder,
  broadleaf/Pennsylvania filler) rolled in Nicaragua, $9.99/stick in boxes
  of 10. CAO is already in our database but this America line isn't yet, so
  the brief stands alone with no linked cigar page.
- **Prices checked** (all first-ever checks for these three, so nothing to
  compare against and nothing flagged): Ashton VSG Robusto ($353.28/box of
  24, Casa de Montecristo), Tatuaje Black Label Corona Gorda ($189.00/box of
  20, Atlantic Cigar Company), Illusione Epernay Le Taureau ($324.00/box of
  25, Atlantic Cigar Company).
- **Reviews / scores**: looked for a third source on the queued Liga Privada
  T52 Toro (currently only 1 source, Cigar Aficionado). Found halfwheel
  reviews, but for different vitolas (Parejo, Double Corona) not the Toro in
  our database, and a Cigar Coop mention with no numeric score attached —
  didn't use either. No new scores added tonight; stays queued.
- **Errors**: none. Site builds cleanly (916 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-17 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-07-20 — Weekday run: lounges night
Today was a "lounges" night on the 3-way rotation with cigars and
accessories (see CLAUDE.md). Kept it light since it's a weekday. Lounges
have no prices, so the Price refresh step doesn't apply on a lounges night —
skipped, nothing to check.

- **Ratings**: tried to push two lounges that already have 2 sources or
  close to it over the 3-source minimum needed to publish a LoungeScore.
  For BURN by Rocky Patel (Naples) — currently Google + TripAdvisor, needs
  just 1 more — checked Yelp, Facebook, and a couple of aggregator sites for
  a third independent number, but Yelp's real page blocked automated
  fetching and the aggregator sites either didn't disclose where their
  rating came from or gave inconsistent counts, so nothing was recorded
  rather than guess. Also checked Casa de Montecristo (Manhattan 2nd Ave)
  for a second source; same problem — Yelp shows 217 reviews but the actual
  star number wasn't retrievable. Both stay at their current source counts,
  still "insufficient data."
- **New lounge proposed**: found Churchill's Fine Cigars in Phoenix, AZ (a
  real, walk-in, indoor-smoking-welcomed cigar lounge — address, phone, and
  hours confirmed from the lounge's own site) — Phoenix isn't in our
  directory yet. Queued it for your review rather than adding it directly,
  per the rules for a brand-new city. No ratings for it yet either way.
- **Errors**: none. Site builds cleanly (12,981 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-22 — Weekday run: accessories night
Today was an "accessories" night on the 3-way rotation with cigars and
lounges (see CLAUDE.md). Kept it light since it's a weekday.

- **Reviews / scores**: went looking for a third independent source on a
  batch of accessories that already have 2 sources and just need 1 more to
  clear the 3-source minimum (Xikar Volta, NewAir CC-300H humidor, Palio
  Cutter, Boveda 65% RH Size 60, Colibri V-Cut). Found several candidate
  review pages, but none held up: two gave only qualitative verdicts with no
  numeric score to record (Blind Man's Puff on the Xikar Volta, SmokeDock and
  CigarWeekly on the NewAir — the latter also blocked automated fetching),
  one product-identity match was too uncertain to use (a "CAO Palio Cutter"
  page that may or may not be the same item as our "Palio Cutter"), one only
  had reviews for a different pack size (HumidorDiscount's Boveda 320g, not
  our Size 60), and one looked like an automated sentiment-aggregator site of
  uncertain credibility rather than a genuine editorial source (a "9.88/10"
  figure on bestviewsreviews.com for the Colibri V-Cut). Didn't use any of
  them rather than guess. All five stay at their current source counts,
  still "insufficient data."
- **Prices checked** (both first-ever checks for these two, so nothing to
  compare against and nothing flagged): Xikar Xi1 cutter ($67.99, Cigars
  International), Lotus Brawn torch lighter ($46.99, Cigars International).
  Tried a few more (NewAir CC-300H, Zico ZD-60, Xikar EX) but couldn't get a
  clean current price from a reachable page, so skipped them rather than
  guess.
- **News**: added one brief — Cigar Journal's coverage of Quality Importers'
  April 2026 PCA trade-show lineup (redesigned Xikar Allume lighters, a $199
  leather travel case, two new cabinet humidor models, new Stinky ashtray
  colorways). No specific new SKUs added to the catalog yet since exact model
  names and independent reviews aren't confirmed.
- **Queue**: nothing new proposed tonight; no owner-approved items were
  waiting to act on.
- **Errors**: none. Site builds cleanly (67,819 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-24 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-07-25 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 0. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-07-25 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 0. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-07-25 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 0. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-07-25 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 0. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-07-25 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 0. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-07-26 — NEEDS-ATTENTION: run did not finish cleanly
This is a quota issue, not a bug: the nightly automation shares your Claude Pro usage limit with your own daytime use, and tonight's budget was already used up. Nothing to fix — it'll work again once your quota resets. Nothing was changed or committed tonight.

## 2026-07-28 — Weekday run: accessories night
Tonight was an "accessories" night on the 3-way rotation with cigars and
lounges (see CLAUDE.md). Kept it light since it's a weekday.

- **Scores**: looked for a genuine 3rd independent numeric-score source for
  three accessories stuck at 2 sources (Xikar EX soft-flame lighter, Xikar
  PuroTemp Digital Hygrometer — rectangular model, and Xikar Crystal Gel
  Humidifier Jar 4oz). Retailer product pages (Neptune Cigar) didn't expose
  ratings to an automated fetch, and Amazon blocked the request outright, so
  none of the three could be confirmed tonight. All three stay "insufficient
  data" rather than guessing at a number.
- **Prices checked**: one clean price found and recorded — Zippo Yellow Flame
  Butane Lighter Insert, $16.96 at Chicago Knife Works (first-ever check for
  this item, so nothing to compare against). Also tried the Palio Cutter and
  Visol Arnold Crystal 4-Cigar Ashtray, but couldn't get a clean current price
  from a reachable page (and for Palio, couldn't confirm which specific Palio
  cutter model our listing matches), so skipped both rather than guess.
- **News**: no accessory news item added tonight. The one clearly-sourced
  candidate found (Daniel Marshall's two humidor collaborations with Arnold
  Schwarzenegger) turned out to be from October 2025, not new. A more recent
  lead (CigarBros' FreshBox humidor system, via halfwheel) couldn't be
  confirmed with a real publish date after the article itself returned a
  paywall error, so it was left out rather than guessing at a date.
- **Queue**: nothing new proposed tonight; no owner-approved items were
  waiting to act on.
- **Errors**: none. Site builds cleanly (334,507 pages). Stopping here for
  tonight given the weekday budget.

## 2026-07-30 — Weekday run: cigars night
Today is a "cigars" night on the 3-way rotation with accessories and lounges
(see CLAUDE.md). Kept it light since it's a weekday.

- **News**: added one brief — Cigar Aficionado's coverage of My Father's new
  Le Bijou 1922 100 Años Corona Especial, a 6 1/2 x 44 limited edition
  ($14/cigar, boxes of 22, limited to 1,922 boxes, rolled in Estelí,
  Nicaragua). Le Bijou 1922 is already in our database but this specific
  limited-edition size isn't yet cataloged, so the brief stands alone with
  no linked cigar page for now.
- **Scores**: looked for a third independent source on the queued Liga
  Privada T52 Toro (stuck at 1 source, Cigar Aficionado). Found only a
  Cigar Coop piece confirming it was their 2009 Cigar of the Year, with no
  numeric score attached, and no Cigar Dojo/Cigar Snob review of the Toro
  size specifically — stays queued, nothing added.
- **Prices checked**: picked three never-before-checked vitolas. Romeo y
  Julieta Romeo Añejo Piramide was skipped — every retailer page tried
  (Cigar Country, Atlantic Cigar) either 403'd or returned data that looked
  like a fetch/parsing error (identical single and box price). The other
  two came back clean, both first-ever checks so nothing to compare
  against: Crowned Heads Le Carême Robusto, $238.99/box of 24 at JR Cigars
  (currently listed as sold out, but that's a stock-status detail our price
  history doesn't track); Plasencia Alma Fuerte Generación V, $247.99/box of
  10 (their current sale price) at Famous Smoke Shop.
- **Errors**: none. Site builds cleanly. Stopping here for tonight given the
  weekday budget — score recompute had nothing new to act on since no new
  critic reviews were confirmed tonight.

## 2026-08-05 — Weekday run: lounges night
Today is a "lounges" night on the 3-way rotation with cigars and accessories
(see CLAUDE.md). Kept it light since it's a weekday. Not a Sunday, so no
queue triage this run.

- **Ratings**: tried to find a 3rd independent numeric-score source for
  lounges sitting at 1-2 sources — closest was Casa de Montecristo by JR
  Cigar (Mooresville, NC), already at 2 (Google, Foursquare) and just
  needing one more. Yelp and TripAdvisor both blocked automated access
  (403) for every lounge tried, same pattern as accessory retailer pages in
  past runs, and search-summary tools gave inconsistent, unverifiable
  numbers for the same listing on repeat queries — since a rating is a
  factual claim I won't publish a number I can't confirm directly from the
  source page. No lounge scores changed tonight.
- **New lounge/city proposed**: Washington, DC has no lounges in our
  directory yet. Found Shelly's Back Room, a well-known DC cigar lounge
  covered by Cigar Aficionado, and confirmed its address/phone directly
  from the business's own site plus DC's official tourism listing. Queued
  it (reason: new_lounge_city) rather than adding it directly, since new
  cities always need your sign-off first — hours, walk-in-vs-membership,
  and smoking policy still need sourcing before it could actually be added.
- **Errors**: none. Site builds cleanly (18,390 pages). Stopping here for
  tonight given the weekday budget.

## 2026-08-09 — Sunday run: cigars night (heavier catalog pass, plus weekly queue triage)
Today is a "cigars" night on the 3-way rotation with accessories and lounges
(see CLAUDE.md). It's Sunday, so a heavier catalog pass was allowed, and
this is also queue-triage day — more on that below. Writing this in pieces
as the run goes, per tonight's instructions, so nothing gets lost if the
turn budget runs out.

- **News**: added one brief — Room101's 17th Anniversary cigar (an
  AJ Fernandez-blended all-Nicaraguan puro, 6 x 52 toro, $15.89/cigar),
  which began shipping August 7, 2026, confirmed via Cigar Snob Magazine.
  Also logged it on the release calendar and linked the two together.
- **Scores**: looked for a third independent source on Ashton VSG Robusto
  (stuck at 2 sources). Found a halfwheel review and a Cigar Dojo review,
  but on closer look the halfwheel one was for the "Robusto Especial" and
  the Cigar Dojo one was for the Belicoso — different vitolas, so neither
  could be counted without risking mixing data across products. Stays
  queued, nothing added.
- **Prices checked** (4 vitolas, all first-ever checks so nothing to
  compare against yet): Liga Privada No. 9 Robusto, $406.99/box of 24 at JR
  Cigars; Fuente Fuente OpusX Double Corona, $74.99 single / $2,399.99/box
  of 32 at Cigars Direct (currently sold out there, but that's a
  stock-status detail our price history doesn't track); Montecristo
  Classic Robusto, $309.99/box of 20 at JR Cigars; Rocky Patel Decade
  Robusto, $111.99 for a 10-count pack at JR Cigars (also currently sold
  out there); My Father Flor de las Antillas Robusto, $161.99/box of 20 at
  JR Cigars. Two more were attempted and skipped: Davidoff Nicaragua
  Robusto (couldn't find a working current product page after several
  tries) and Undercrown Maduro Corona Doble (the only "Corona Doble" page
  found at JR was actually the Undercrown 10th Anniversary line — 7 x 50,
  different wrapper spec from our catalog's 7 x 54 Mexican San Andrés
  Corona Doble — so it was skipped rather than risk recording the wrong
  product's price).
- **Score recompute**: nothing to recompute tonight — no new critic reviews
  were confirmed.
- **Weekly queue triage** (Sundays only): the queue had 256 items, but only
  one was a genuinely-new-entity proposal needing a decision — everything
  else was informational (insufficient-sources gap notes, conflicting-facts
  notes, etc.) and left alone as instructed. The one decision:
  - **Approved and added**: Shelly's Back Room, a cigar tavern in
    Washington, DC, queued last Sunday (2026-08-05). Re-checked all three
    of that entry's sources tonight — the venue's own site, Cigar
    Aficionado's feature, and DC's official tourism listing — and all
    three are still live and still say what the queue entry claimed:
    real address (1331 F Street NW), real phone, a genuine cigar lounge.
    Nothing in git history or past run-log entries conflicts with adding
    it. Added it as our first Washington, DC lounge with the facts that
    were cleanly sourced (address, phone, website, overview, and indoor
    smoking marked "allowed" — DC's tourism site describes the venue's own
    ventilation system as built "for smokers & non-smokers alike," and
    Cigar Aficionado's writer describes smoking there). Two things stayed
    unset rather than guessed: hours and walk-in-vs-membership status —
    the venue's own site doesn't state either, and two secondary listing
    sites gave conflicting hours, so I queued a small follow-up note
    (not a decision item, just a gap tracker, same pattern as a missing
    factory founded_year) instead of picking one arbitrarily. No LoungeScore
    yet — that needs 3 independent cited ratings, none gathered tonight.
  - Nothing was rejected, and nothing was left for you to decide on tonight
    — the one item was clear enough to act on directly.

## 2026-08-10 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-08-13 — accessories night: 2 price checks
Tonight's rotation focus (day-of-month 13 mod 3 = 1): accessories.

**Price refresh:**
- Case Elegance Renzo Glass Top Humidor — added a current price of $91.99 from the manufacturer's own site (caseelegance.com), a sale price off the $114.99 regular price.
- Xikar 009 Punch Cutter — added a current price of $61.99 from CIGAR.com.

Several other retailer pages (Thompson Cigar, Cigars International, Pipes and Cigars) blocked automated fetches (403), so those price checks were skipped rather than guessed at.

**New sources (score recompute):** looked for a 3rd independent source to push the NewAir CC-300H Climate-Controlled Cabinet Humidor (currently 2 sources: Cigar Dojo, Amazon) over the 3-source AccScore minimum, and for a scoreable numeric rating on the Colibri Julius soft-flame lighter (currently qualitative-only sources). Neither turned up a source with a clear, confirmable numeric score — smaller review blogs found in search either gave no explicit rating or couldn't be verified by direct fetch. Both remain queued as insufficient_sources; no score published.

No new brands/lines/categories proposed tonight, so nothing new went to the review queue. This is a lean weekday run — keeping it to price checks and source-hunting within budget.

## 2026-08-14 — Friday run: lounges night
Today is a "lounges" night on the 3-way rotation with cigars and
accessories (day-of-month 14 mod 3 = 2, see CLAUDE.md). Weekday, so kept
it lean. Not a Sunday, so no queue triage this run.

**Pushing existing lounges over the 3-source LoungeScore minimum:** looked
for a new cited rating on the five lounges closest to the 3-source
threshold — The Debonair Cigar Lounge (LA, 1 source), Casa de Montecristo
Manhattan (1), Casa de Montecristo Boca Raton (1), Casa de Montecristo
Mooresville (2), and BURN by Rocky Patel Atlanta (2). No luck tonight:
Yelp and TripAdvisor both blocked automated fetches (403) for every one of
these venues, same problem the accessories run hit with retailer sites two
nights ago. Secondary aggregator sites (Wanderlog, RestaurantGuru,
Chamber of Commerce listings) that did load turned out to just be
re-reporting the same Google number already on file for that lounge, not
an independent source, so nothing new was added. Cigar Aficionado has a
real 2019 feature on BURN Atlanta but it doesn't carry a numeric score, so
it's not usable for LoungeScore either. All five stay queued as
insufficient_sources — nothing published, nothing lost.

**New lounge/city proposal:** found that Casa de Montecristo (already in
our directory in five other cities) has a real location in Southfield, MI
(metro Detroit), a city we have no lounge for yet. Queued it rather than
adding it directly, per the new-entity rule — item is "Casa de Montecristo
Southfield (Southfield/Detroit, MI)" in the review queue, with the
address/phone/hours sourced from the chain's own site. Left indoor-smoking
status unset rather than guessing — the official page doesn't state it,
and a secondary search surfaced an unsourced, conflicting claim not solid
enough to record as fact. Only one rating source was found for it so far
(a single review on CigarScore.com), well short of the 3 needed for a
LoungeScore even after approval.

No ratings added, no lounges added directly (both would need either your
approval or Sunday triage first). Build checked clean before committing.

## 2026-08-15 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-08-16 — Sunday: accessories night + weekly queue triage
Today is an "accessories" night on the 3-way rotation (day-of-month 16 mod
3 = 1, see CLAUDE.md). It's Sunday, so a heavier catalog pass plus the
weekly queue triage is allowed — committing progress after each major
step tonight since the turn budget is tight for everything on the list.

**Price refresh:**
- Case Elegance Flint Travel Leather Cigar Case — added a current price of
  $99.77 from the manufacturer's own site (caseelegance.com).
- Cigar Oasis Magna 3.0 Electronic Humidification System — added a current
  price of $269.00 (sale price, down from $289.00) from the manufacturer's
  own site (cigaroasis.com).

Several other candidates were attempted (NewAir CC-300H, Xikar PuroTemp
Digital Hygrometer, Xikar Executive Ashtray Can, Quality Importers
Traveler 20, IM Corona Old Boy) but every retailer page either blocked the
automated fetch (403), 404'd, or — for IM Corona — only showed prices for
different finishes/variants that couldn't be confidently matched to our
exact catalog entry, so those were skipped rather than guessed at.

**New sources (score recompute):** looked for a 3rd independent review
source on four accessories currently sitting at 2 sources each — NewAir
CC-300H Humidor, Xikar Volta table lighter, Xikar EX lighter, and Cigars
International Large Analog Hygrometer (HYG7). Found several real,
independent review blogs (smokedock.com, cigarcraig.com, blindmanspuff.com)
that hadn't been used as sources before, but none of them published an
actual numeric or star rating — just qualitative writeups ("Great,
Highly Recommend" with no number attached) — so nothing was added rather
than inventing a score to match a qualitative verdict. knifecenter.com and
thompsoncigar.com (candidates for the EX and HYG7) both blocked the fetch.
All four remain at 2 sources, queued as insufficient_sources.

Build checked clean (`npm run build`) before this commit.

## 2026-08-16 — Sunday weekly queue triage
The queue had 255 items after tonight's price-check commit, but only two
were genuinely-new-entity proposals needing a decision — everything else
was informational (insufficient-sources gap notes, conflicting-facts
notes, unverified-award notes, etc.) and left alone, as instructed.

Both decisions:
- **Approved and added**: The Occidental Cigar Club, San Francisco, CA
  (queued 2026-08-11). Re-checked both of its sources tonight — the
  venue's own site and Cigar Journal's coverage — both still live and
  still say what the queue entry claimed (real Financial District address,
  legal indoor smoking as an owner-operated tobacconist business). Added
  with the facts the sources supported. No LoungeScore yet — needs 3 cited
  ratings, none gathered tonight.
- **Approved and added**: Casa de Montecristo Southfield, MI (queued
  2026-08-14). Re-checked the chain's own Southfield page and the
  CigarScore.com listing tonight — both still live and matching. Added
  with address/phone/hours/website sourced. Left indoor_smoking_status
  unset, same as the original queue entry recommended — Michigan's
  smoke-free law exemption for this specific venue wasn't independently
  confirmed (our other Casa de Montecristo locations each have a
  researched jurisdiction-specific note; this one doesn't yet). Queued a
  small follow-up gap-note for that instead of guessing. No LoungeScore
  yet either.

Nothing was rejected, and nothing was left for you to decide on tonight —
both items cleared the same live-source bar as everything else on the
site and neither raised a legal/scope question only you could settle.

Build checked clean (`npm run build`) before this commit.

## 2026-08-16 — news brief: XIKAR Allume 2/3 shipping
One accessory news item added tonight: XIKAR has begun shipping its
redesigned Allume 2 (double-jet, $69.99) and Allume 3 (triple-jet, $99.99)
lighters, per an August 1, 2026 Cigar Journal report. A single-jet Allume 1
is expected by end of month. This is a real product launch from an
established outlet, so it's an auto-published news brief — not yet added
as a full catalog accessory entry, since no independent review sources
exist yet for a lighter that just started shipping (AccScore needs 3
independent sources, and pros/cons need real review content to synthesize
from, not just a manufacturer announcement). Worth revisiting once
reviews start appearing.

## 2026-08-17 — lounge night: one LoungeScore published, two lounges nudged forward
Tonight's rotation (day-of-month mod 3) landed on lounges. Weekday, so no
weekly queue triage — that's Sundays only. Focus was the folding
instruction: look for new cited ratings on existing lounges rather than
propose new ones.

- **The Occidental Cigar Club (San Francisco, CA)** — was sitting at zero
  ratings. Found three independent, currently-live platform aggregates on
  a single RestaurantGuru listing: Google (4.6/5, 550 reviews),
  Foursquare (8.6/10, 106 reviews), and TripAdvisor (4/5, 45 reviews) —
  skipped the same listing's Facebook figure since it only had 3 reviews
  behind it, too thin to trust. That's 3 independent sources, so
  LoungeScore is now live for this lounge: **86**.
- **Boston Cigar Club & Shop (Boston, MA)** and **Churchill's Fine Cigars
  (Phoenix, AZ)** — each got one verified Google rating added (4.8/5,
  510 reviews via RestaurantGuru; 4.7/5, 191 reviews via Wanderlog,
  respectively). Both still sit at "insufficient data" — only 1 of the
  required 3 independent sources each so far. Left as-is rather than
  guessing at more; worth another pass on a future lounge night.
- Tried to find a third independent source for two lounges that were
  already at 2 (BURN by Rocky Patel Atlanta, Casa de Montecristo
  Mooresville) to push them over the line tonight. No luck: Yelp,
  TripAdvisor, and Chamber of Commerce all blocked automated access
  (403) for both, and the only extra numbers I could find (via search
  summaries, not a verified page) weren't something I was willing to
  record without confirming them directly. Left both as-is rather than
  publish an unverified number — worth a retry with different sources
  next lounge night.
- No new lounges/cities were proposed to the queue tonight — turn budget
  went to nudging existing thin entries forward instead, per tonight's
  priority.

Build checked clean (`npm run build`) before each commit tonight.

Build checked clean (`npm run build`) before this commit.

## 2026-08-18 — Tuesday run: cigars night
Day-of-month rotation (18 mod 3 = 0) landed on cigars tonight. Weekday, so
kept this run lean, and today's turn budget was unusually small — spent it
on a couple of small, real, fully-verified items rather than stretching
thin across everything the cigars rotation normally covers.

- **News**: added one auto-published brief — AJ Fernandez has launched a
  new full-time Diesel line, "Uncaged," a Nicaraguan puro (habano criollo
  wrapper, all Fernandez-grown leaf) in three sizes under $8, shipping to
  stores this month. Sourced from halfwheel, cross-checked against Cigar
  Aficionado, Cigar Coop, and Cigar Dojo coverage for the same facts before
  writing it up. Diesel isn't yet a brand in our catalog, so this is a news
  brief only — no catalog entry was added.
- **Trying to clear queued "insufficient data" items**: looked for a third
  independent source on the Fuente Fuente OpusX Robusto (queued at 0
  sources) and a second/third on the My Father Le Bijou 1922 Toro (queued
  at 1 source). For OpusX, every halfwheel/Cigar Coop review I could find
  was for a different variant (Angel's Share, Rosado Oscuro Oro) — not the
  standard Robusto our page is actually about, so nothing was added rather
  than risk attributing the wrong cigar's review. For Le Bijou 1922, I
  could only find matches for other sizes (Toro Fino, Torpedo, Robusto) or
  sources outside the site's named critic list (Stogie Guys, CigarScore).
  Left both queued as-is rather than force a match.
- **Price refresh**: checked 2 vitolas against current retailer listings —
  Padrón 1964 Anniversary Exclusivo Maduro (JR Cigar, $409.99/box of 25,
  ~$16.40/stick) and Liga Privada T52 Toro (Famous Smoke Shop, $428.99/box
  of 24, ~$17.87/stick). Both added as new price_point rows, no swing
  flags. A third check (Romeo y Julieta 1875 Bully at Famous Smoke) turned
  up a sale price with an ambiguous pack size on the page, so it was
  skipped rather than recorded as a guess.
- No score recomputes were needed tonight (no new critic reviews cleared
  the sourcing bar). No new brands/lines/lounges/categories were queued or
  added.

Build checked clean (`npm run build`) before this commit.

## 2026-08-19 — Wednesday run: accessories night
Day-of-month rotation (19 mod 3 = 1) landed on accessories tonight.
Weekday, so kept it lean; not a Sunday, so no queue triage. Cigar-growth
flag was off tonight, so no new cigars were added either.

- **Price refresh**: checked live prices for three accessories. The Xikar
  PuroTemp Digital Hygrometer (rectangular) had never had a price
  recorded — confirmed $36.99 at Famous Smoke Shop and added it. Also
  re-checked the Boveda 65% RH (Size 60) pack and the Colibri Quasar
  Table Lighter; both matched their existing on-file prices exactly (a
  search summary had suggested a much lower Boveda figure, but fetching
  the actual retailer page directly confirmed the on-file $45.99 was
  still correct — worth flagging that search snippets can be misleading
  and the direct page fetch is what actually matters), so no new price
  rows were needed for those two.
- **Trying to clear "insufficient data" accessories**: several accessories
  sit at 2 of the required 3 independent AccScore sources (Xikar Volta
  table lighter, Xikar PuroTemp hygrometer, Case Elegance Flint travel
  case, among others). Looked for a third source for each. Found real
  editorial reviews for the Volta (Blind Man's Puff) and the PuroTemp
  (Famous Smoke's Cigar Advisor), but neither gives a numeric score —
  just a qualitative verdict — and AccScore requires a real numeric
  score, so nothing was added rather than invent one. Retailer
  star-rating pages that might have supplied a numeric third source
  (Walmart, Neptune Cigar, Cigars International, Amazon) either blocked
  automated access, 404'd, or had zero reviews yet on the specific page
  checked. None of these three accessories moved off "insufficient data"
  tonight — worth another pass with different sources on a future
  accessories night.
- No new accessory categories, accessories, or news items were queued or
  added tonight — turn budget went to the price/review work above.

Build checked clean (`npm run build`) before this commit.

## 2026-08-20 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-08-20 — Thursday run: lounges night + cigar growth
Day-of-month rotation (20 mod 3 = 2) landed on lounges tonight. Weekday, so
kept it lean; not a Sunday, so no queue triage. Cigar-growth flag was on
(even day), so that ran independently too — see below. (Yesterday's run
exited uncleanly with nothing committed; this is a fresh run.)

- **Lounges — pushing thin entries over the 3-source line**: BURN by Rocky
  Patel (Atlanta) was sitting at 2 independent sources (Google via
  cigarlounges.co, Foursquare). Found a third, genuinely independent
  platform aggregate — Restaurantji, 4.2/5 from 422 ratings — and added
  it. That's enough to publish a LoungeScore for this lounge: **84.3**.
  Tried the same for Casa de Montecristo by JR Cigar (Mooresville, NC),
  also at 2 sources, but couldn't land a clean third: Yelp and TripAdvisor
  both blocked automated fetches, and search snippets only offered vague
  figures ("4.6 based on 58 reviews on another platform") without a
  reliably attributable source page, so nothing was added there rather
  than risk a fuzzy citation. Left for a future lounges night.

- **New cigar growth (target 3, cigar-growth flag on tonight)**: added 3
  new vitolas, each extending a brand already in the catalog with a real
  size it actually offers that we didn't have on file — checked directly
  against the DB first for exact-slug and near-duplicate collisions, then
  verified each is real via live search before adding:
  - **Alec Bradley Prensado Torpedo** (6⅛ x 52) — the brand's flagship
    Honduran-puro-adjacent blend (Trojes Corojo wrapper, Nicaraguan
    binder, Honduran/Nicaraguan filler); we already had the Robusto and
    Churchill, this size was clearly missing. Tasting notes drawn from
    retailer/reviewer consensus (cinnamon toast, dark chocolate, espresso,
    leather). Also landed a real critic citation — Cigar Aficionado, 91/100
    (Oct 2020) — though the vitola still shows "insufficient data" until
    2 more independent sources are found, same rule as everywhere else.
  - **AVO XO Preludio** (6 x 40) — a slim size in AVO's XO line (Dominican
    filler/binder, Ecuadorian Connecticut wrapper); we only had the
    Intermezzo (5 x 50) on file, and Preludio's dimensions are far enough
    from it to be a clean, non-duplicate addition. Tasting notes from
    reviewer consensus (earth, leather, toasted bread, cedar, sweet fruit).
  - **Camacho Corojo Toro** (6 x 50) — we only had the Robusto (5 x 50);
    Corojo is Camacho's three-priming Honduran puro. Tasting notes from
    reviewer consensus (black/red pepper, cedar, leather, earth, cinnamon).
    Found real Cigar Aficionado scores (93-94) for "Camacho Corojo" in
    general but couldn't confirm they were rated for the Toro vitola
    specifically, so no critic citation was added for this one rather than
    risk attributing the wrong size's score.
  - **Skipped as too close to an existing entry**: AVO XO "Notturno/Nocturne"
    (5 x 54) — same 5" length as our existing Intermezzo (5 x 50) with only
    a 4-ring-gauge difference, inside this project's near-duplicate risk
    band, so left uncatalogued rather than risk it actually being a
    tubos/packaging variant of Intermezzo rather than a distinct blend.
  - No cigar_release entries were waiting on any of these three
    brand/lines, so no calendar links were needed.

Build checked clean (`npm run build`) before this commit.

**Stopping here for tonight.** Both of tonight's focus items (lounges
rotation night, cigar growth) are done and pushed in the two commits
above. Skipped the general price-refresh/news-ingest pass this run to
stay within a lean weekday budget after the research/verification work
above — no swings or brand-new news items were checked tonight. No
errors, nothing left half-done. Next lounges-focus night: revisit Casa de
Montecristo by JR Cigar (Mooresville) for a clean third source, and
consider proposing a new lounge/city candidate via the queue.

## 2026-08-22 — nightly run

**Cigar growth (independent of rotation):** Added 3 new vitolas, all extending
brands already in the catalog (cheaper to verify, lower duplicate risk):
- AVO XO Maestoso (7 x 48, churchill) — dimensions and consensus tasting notes
  (cedar, earth, leather, toasted bread, dried fruit, vanilla) confirmed
  against CigarObsession, Gotham Cigars, and JR Cigar listings.
- Camacho Corojo Churchill (7 x 48) — confirmed via JR Cigar and Cigar
  Aficionado; also found Cigar Aficionado rated it 94/100 (#5 in their Top 25
  of 2010) but skipped adding that as a critic_review since no exact
  publication date could be confirmed (only the year) — didn't want to guess
  a day/month. Left as best-effort; still shows "insufficient data" until a
  dated citation turns up.
- Alec Bradley Prensado Corona Gorda (5 5/8 x 46) — confirmed via Famous
  Smoke, Mike's Cigars, and Cigar Coop; flavor notes (dark-roasted coffee,
  pepper, chocolate, leather, spice) drawn from those listings.

Checked all three against existing vitolas on file for exact-slug and
near-duplicate collisions (within ~0.25" length / a few ring-gauge points)
before adding — none were close enough to flag. Skipped Alec Bradley
Prensado "Gran Toro" (6 x 54) as a likely near-duplicate of the existing
Torpedo (6 1/8 x 52) — too close on both length and ring gauge to feel safe
adding without a stronger differentiator.

Build verified clean (`npm run build`) before committing.

**Accessories (tonight's rotation focus — day-of-month 22 mod 3 = 1):**
Tried to push a few 2-source accessories over the 3-source AccScore minimum
(Xikar Volta, Colibri Quasar) and refresh stale prices on a couple of
never-priced items (Mantello Royal Glass-Top Humidor, NewAir CC-300H
Humidor). Search snippets turned up plausible extra sources (a halfwheel
review of the Colibri Quasar, a CIGAR.com customer rating for the Xikar
Volta, listed prices for the other two), but the actual pages returned
402/403/expired-certificate errors on fetch, so none of it could be
independently confirmed — per the "never invent a score/price, skip
unreachable sources" rule, none of it was added. No accessory-side database
changes tonight; still exactly where they were yesterday. Today's slice of
the turn budget went entirely to research that didn't pan out — nothing
broken, just no new accessory data to show for it.

**Cigars/lounges rotation:** not this run's focus (day-of-month picked
accessories); no cigar-side or lounge-side rotation work beyond the
independent cigar-growth batch above.

**Weekly queue triage:** skipped — today (Saturday) isn't Sunday.

No errors, nothing queued tonight, no NEEDS-ATTENTION items. Turn budget
mostly spent; stopping here rather than starting a new line of work.

## 2026-08-24 — nightly run

**Cigar growth (independent of rotation, standing owner-approved exception):**
Added 3 new vitolas, all extending brands already in the catalog (cheaper to
verify, lower duplicate risk than a brand-new brand):
- Tatuaje Black Label Robusto (5 x 50) — confirmed via Fox Cigar, Neptune
  Cigar, and Stogie Guys listings/reviews; tasting notes (oak, cinnamon,
  smoked almond, cocoa, black cherry, cedar, coffee, leather) drawn from
  Holt's and Stogie Guys reviews.
- Illusione Original Documents Corojo Robusto (5 x 52) — confirmed via
  Neptune Cigar and Illusione's own site; tasting notes (leather, black
  cherry, earthy spice, nuts, cedar, cream, white pepper, toffee, cocoa)
  drawn from retailer/review copy. Found a Cigar Aficionado score (93) for
  an Illusione Original Documents Corojo, but couldn't confirm it was
  specifically for the Robusto vitola (vs. Corona Gorda/Toro) or pin an
  exact review date, so skipped adding it as a critic_review rather than
  guess — still shows "insufficient data" until a clearly-dated,
  vitola-specific citation turns up.
- Crowned Heads Le Carême Cosacos (5 3/8 x 42) — confirmed via Cigars.com
  and Blind Man's Puff review; tasting notes (vegetal, caramel, leather,
  espresso, cedar, burnt toast, bitter coffee) drawn from that review.

Checked all three against existing vitolas on file for exact-slug and
near-duplicate collisions (within ~0.25" length / a few ring-gauge points)
before adding — none were close enough to flag (e.g. Le Carême Cosacos at
5 3/8 x 42 is well clear of the existing Robusto at 5 x 50 and Hermoso No. 1
at 6.5 x 48). Checked cigar_release for unlinked entries matching these
brands — none found, nothing to link.

Build verified clean (`npm run build`) before committing.

**Cigars rotation (day-of-month 24 mod 3 = 0) — price refresh:** targeted a
handful of never-priced vitolas rather than the full 30-vitola slice tonight,
to leave headroom for the cigar-growth batch above on a lean weekday budget.
Added one confirmed price: Diesel Unholy Cocktail (5 x 56) at $31.99 single
from Famous Smoke Shop, dimensions and retailer both confirmed against the
listing. Checked three more candidates but skipped all of them rather than
risk bad data: Romeo y Julieta Añejo Piramide (the only price found was for
a differently-sized 4½ x 52 pyramid, not our catalogued 6⅛ x 52 — dimension
mismatch), RoMa Craft CroMagnon Knuckle Dragger (search results mixed
several different wrapper variants — Aquitaine, PA Broadleaf, V2 — at
different price points and couldn't confidently isolate the plain
Connecticut Broadleaf Maduro blend actually on file), and Hoyo de Monterrey
Excalibur No. III (no specific price surfaced in search results).

**News ingest:** found real August 2026 cigar news via halfwheel search
results (Camacho Limited Edition 2026, Creekside's Queen of the West launch,
Tatuaje Creature Monster Series release, Undercrown 15th-anniversary LE,
among others) but the halfwheel article page itself returned an HTTP 402
error on fetch when trying to confirm an exact publish date and full
details, so per the "skip unreachable sources, don't guess" rule, no
news_item was added tonight — didn't want to invent a publish date. Worth
another look on a future cigars-focus night.

No errors otherwise. Nothing queued tonight beyond what was already in the
queue. Turn budget spent conservatively on a weekday — stopping here with
everything committed and pushed rather than starting new work.

## 2026-08-26 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-08-28 — nightly run (in progress)

Weekday, lean budget (40 turns). Day-of-month rotation (28 mod 3 = 1) points
at **accessories** tonight. Cigar-growth flag is on (28 is even), so an
independent cigar batch follows below regardless of rotation. Not Sunday, so
no queue triage this run.

**Accessories (tonight's rotation focus):** a rough night for new data,
consistent with recent accessories nights — several sites that carry our
thinner-sourced items (cigarsinternational.com, pipesandcigars.com) returned
403s on fetch again tonight. Tried to push Xikar EX (2 reviews) over the
3-source line — found plenty of customer commentary but no actual numeric
score/star rating to aggregate, so skipped rather than invent one. Also
checked "The Cigar Log Book" (2 reviews on file: Amazon.sg, Goodreads) —
found an Amazon.com reviews page, but that's the same platform as the
Amazon.sg citation already on file, not a genuinely independent source, so
skipped it (learning from the duplicate-citation near-miss logged on
2026-08-27). Checked prices for S.T. Dupont Ligne 2 (too many finish/price
variants — $1,395 to $8,450+ — with no way to confirm which matches our
catalogued item, skipped) and IM Corona Old Boy (same problem: $114-$170
across untracked finish variants). Heartfelt Industries humidity beads: a
search snippet suggested $43/4oz but the actual product page wouldn't
surface a confirmed price on fetch, so skipped rather than guess.

One accessory price point did land cleanly: **Vertigo by Lotus Attaché 2**
(soft-flame lighter) at $17.99 from Lotus's own official site
(lotuslighters.com), confirmed via direct fetch — this accessory had zero
price points on file before tonight.

Build verified clean (`npm run build`). Committing this now; cigar-growth
batch follows in a separate commit below.

**Cigar growth (independent of rotation, standing owner-approved exception):**
Targeted 3, landed 2 verified additions this run — stopped early on turn
budget rather than rushing a third. Both extend brands already in the
catalog (cheaper to verify, lower duplicate risk):
- Southern Draw Jacob's Ladder Robusto (5.5 x 54) — confirmed via a Blind
  Man's Puff review (Pennsylvania Broadleaf wrapper, Ecuadorian Maduro
  binder, Nicaraguan filler); tasting notes (dark chocolate, espresso,
  black pepper, cedar, rich leather) drawn from that review. The line
  already had Toro (6x52) and Gordo (6.5x60) on file — checked both for
  near-duplicate collision against this 5.5x54 Robusto and it's clear on
  both length (0.5"+ ) and ring gauge. The review also gave the cigar a
  score (92, "Great") but didn't include a specific review date, so per
  the "never guess a date" rule no critic_review citation was added —
  still shows "insufficient data" until a dated citation turns up.
- Espinosa Murcielago Toro (6 x 52, box-pressed) — size corroborated by
  three independent retailer listings (Neptune Cigar, Corona Cigar,
  CigarCountry.com) though several of their full product pages returned
  403/522 errors on fetch. Blend (Mexican San Andrés Capa Negra wrapper,
  Nicaraguan binder/filler) is already recorded at the line level from the
  existing Robusto vitola. No vitola-specific tasting notes could be
  confirmed for the Toro specifically (sources describing flavor were all
  unreachable), so per the "write a plainer summary from the confirmed
  blend rather than invent descriptors" rule, this entry's summary
  describes the blend/construction only, no invented tasting notes.
  Checked against the existing Robusto (5x54) on file — clear on both
  length (1") and ring gauge (2pt, plus the length gap already clears it).

Checked cigar_release for unlinked entries matching Southern Draw or
Espinosa — none found, nothing to link.

Build verified clean (`npm run build`) before this commit.

**Wrapping up:** stopping here on turn budget. No queue additions tonight
(weekday, cigar-growth exception is the only unqueued catalog growth, both
items independently verified per that exception's sourcing bar). No
NEEDS-ATTENTION items — everything attempted either landed cleanly or was
skipped with a documented reason above, nothing left half-finished.

## 2026-08-29 — NEEDS-ATTENTION: run did not finish cleanly
This is a quota issue, not a bug: the nightly automation shares your Claude Pro usage limit with your own daytime use, and tonight's budget was already used up. Nothing to fix — it'll work again once your quota resets. Nothing was changed or committed tonight.

## 2026-08-29 — nightly run (retry, in progress)

Weekday, lean budget (40 turns). This is a fresh attempt for tonight after
the earlier quota-exhaustion entry above. Day-of-month rotation (29 mod 3 =
2) points at **lounges** tonight. Cigar-growth flag is off tonight (29 is
odd, matching the every-other-day cadence), so no independent cigar batch
this run. Not Sunday, so no queue triage.

**Price refresh:** kept small tonight since lounges is the focus. Checked
five never-before-priced vitolas (Romeo Añejo Piramide, RoMa Craft
CroMagnon Knuckle Dragger, Hoyo de Monterrey Excalibur No. III, Room101
Farce "It Is a Robusto", Cohiba Black Robusto). Only one produced a clean,
unambiguous single-retailer price: **Hoyo de Monterrey Excalibur No. III**
— box of 20 for $151.92 at Atlantic Cigar (one of our tracked retailers),
confirmed by direct fetch of their product page, matching our line's
Connecticut Shade wrapper (their "Natural" listing). The other four were
skipped: RoMa Craft's Neptune Cigar page loaded but didn't expose a price
in the fetched content, and JR Cigars' CroMagnon listing 404'd; Room101
Farce's Famous Smoke page confirmed the right size (5x52) but couldn't
confirm whether their "Original" wrapper matches our line's Ecuadorian
Habano-seed wrapper, so skipped rather than guess; Romeo Añejo Piramide and
Cohiba Black Robusto only turned up prices from retailers outside our
tracked list (JR Cigars, Famous Smoke, Neptune Cigar, Atlantic Cigar), so
skipped per the "never guess/never substitute" rule.

Build verified clean (`npm run build`). Committing this now; lounge-focus
work follows in a separate commit below.

**Lounges (tonight's rotation focus):** tried to push two lounges that are
just one source short of the 3-source minimum over the line — Casa de
Montecristo by JR Cigar (Mooresville, NC; has Google + Foursquare) and
Boston Cigar Club & Shop (has Google + TripAdvisor already). Neither
landed: Yelp returned 403 Forbidden on direct fetch for both, and
Foursquare's venue page required a login to see the actual score (only a
"Log in to Foursquare" wall came back). Also tried Iwan Ries & Co.
(Chicago) — currently zero ratings on file — hoping for an easy TripAdvisor
or Yelp number; TripAdvisor's page also 403'd on fetch, and search-result
snippets described individual reviews but never surfaced the actual
aggregate star count, so nothing citable was captured. This is the same
site-blocking pattern noted on recent accessories nights
(cigarsinternational.com, pipesandcigars.com returning 403s) — tonight it
hit the lounge platforms instead. No new lounge ratings added, no new
lounges/cities queued (didn't get far enough to identify a good candidate
before running low on turns).

**NEEDS-ATTENTION: ran out of turns before finishing cigar news ingest.**
With this much of the budget spent on price refresh and blocked lounge
research, there wasn't enough left to safely start the news-ingest step
without risking a hard cutoff mid-write. Skipping it cleanly tonight rather
than starting something that might get killed half-done. No cigar-growth
batch tonight (flag off, matching the every-other-day/even-day cadence —
today is odd). No queue triage (not Sunday).

Build verified clean (`npm run build`) before this commit. Everything
above is committed and pushed; nothing is left half-written in the repo.

## 2026-08-30 — Sunday run: cigars night (heavier catalog pass + queue triage)

Sunday, larger budget (90 turns). Day-of-month rotation (30 mod 3 = 0)
points at **cigars** tonight. Cigar-growth flag is on tonight, so a
new-cigar batch runs independently of the rotation too (target 6, Sunday
size) — see below. Sunday also means the weekly queue triage runs after
the regular work.

**Price refresh:** checked a batch of never-before-priced vitolas against
our four tracked retailers (JR Cigars, Famous Smoke Shop, Neptune Cigar,
Atlantic Cigar). Landed clean, size/wrapper-confirmed prices on 10:

- Illusione Epernay Le Ferme — box of 25, $267.75 (Atlantic Cigar)
- Hoyo de Monterrey Excalibur No. II (Natural) — box of 20, $153.32 (Atlantic Cigar)
- Partagás Classic No. 10 — box of 10, $88.99 (JR Cigars)
- New World by AJ Fernandez Robusto (Oscuro) — box of 21, $101.87 (Atlantic Cigar)
- Liga Privada No. 9 Belicoso — box of 24, $452.58 (Atlantic Cigar)
- Crowned Heads Le Pâtissier Senadores — box of 20, $104.95 (Atlantic Cigar)
- Padrón 1926 Series No. 9 Maduro — box of 10, $245.00 (Atlantic Cigar)
- Dunbarton Tobacco & Trust Sobremesa Short Churchill — box of 14, $168.99 (Famous Smoke Shop)
- Plasencia Alma Fuerte Nestor IV — box of 10, $224.99 (Famous Smoke Shop)
- E.P. Carrillo Encore Celestial — box of 20, $259.99 (Famous Smoke Shop)

All ten matched exact length/ring-gauge (and wrapper, where relevant)
against what's already on file — no guessing on ambiguous sizes. Skipped
Davidoff Nicaragua Robusto: the only listing found was a "Box-Pressed"
variant at 5x48, while our line's vitola is a plain (non-box-pressed)
5x50 — different product, not our SKU, so left alone rather than risk
mixing data across two distinct Davidoff Nicaragua releases. H. Upmann
1844 Reserve Toro also skipped: the only price surfaced ($46.95 "single")
was implausible for a single stick and looked like a bundle price
mislabeled by the search summary — not confident enough to publish.

No price swung >25% off trailing averages, so nothing went to the queue
from this step.

Build verified clean (`npm run build`) before this commit.

**News + cigar growth (7 new vitolas, target was 6):** found four real,
independently-sourced new products and added all of them — extending
existing brands where possible, per the preference in CLAUDE.md:

- **Brick House Maduro — The Commodore** (5.5x70 gordo, new widest vitola
  for an existing line) — confirmed shipping via halfwheel; tasting notes
  drawn from a June 2026 review (cocoa, charred wood, espresso, dark
  tobacco, molasses-like sweetness, black pepper). This also resolved the
  existing queue item that had flagged this exact vitola as unverified —
  it's real, so the queue entry is now removed. Linked to a matching
  release-calendar entry.
- **Diesel Uncaged** (new line, 3 vitolas: Robusto 5.5x52, Toro 6x52,
  Gigante 6x60) — a new full-time blend for the existing Diesel brand,
  confirmed via halfwheel and Cigar Coop. Nicaraguan habano criollo
  wrapper, made by A.J. Fernandez.
- **Knuckle Sandwich Avant-Garde** (new line under the existing Espinosa
  Premium Cigars brand, 1 vitola: Toro 6x54) — a deliberately milder blend
  in Erik Espinosa's Guy Fieri collaboration, confirmed via halfwheel.
- **United Cigars — Independence** (brand-new brand, 1 new line, 2
  vitolas: Robusto 4.875x50, Toro 5.875x50) — United Cigars wasn't in our
  catalog at all; confirmed the company's real background (owned by David
  Garofalo of Two Guys Cigars, multi-factory) via Cigar Journal and
  Premium Cigar Association coverage before adding it. `founded_year` left
  null — no source gave a founding date for the modern company, so it's
  not guessed. Independence began as a limited "Firecracker" tin and just
  became a regular-production line; rolled at Magia Cubana, Dominican
  Republic.

Each addition got a matching news brief (citing halfwheel/Cigar Dojo) and
a cigar_release entry linked to its vitola. Checked all four against
existing catalog entries for exact and near-duplicate dimensions first —
no collisions. None of these have a critic score yet (best-effort search
for Brick House Commodore found no numeric rating from our tracked
sources), so all show "insufficient data," same as any other
freshly-added vitola — no invented scores.

**Skipped as unverifiable:** the queued "Nub Maduro 466 (4x66)" candidate
— couldn't find any source confirming this specific size exists, and even
if it did, 4x66 sits within a few ring-gauge points of the already-catalogued
464 Torpedo (4x64), the exact near-duplicate pattern this file warns about.
Left the queue entry as-is rather than resolve it without real confirmation.

Build verified clean (`npm run build`) before this commit.

**Score recompute:** found a real third independent source for
Montecristo White Series Toro (a JR Cigars customer-review average, 4.45/5
across 352 reviews) — it previously had only Cigar Aficionado and The
Cigar Authority, one short of the 3-source minimum. Added it, which
published a StickScore of 89.1 for the first time; also filled in sub-scores
from the same review text (flavor/construction/complexity/value) and
rewrote the summary to drop the old "insufficient data" framing. Removed
the matching queue entry since the gap it flagged no longer exists. Tried
the same move for Arturo Fuente Añejo Reserva No. 48 (also one source
short) but couldn't find a usable third source — Famous Smoke's product
page 404'd and no other tracked retailer showed a review average — so
that one stays queued.

**Weekly queue triage (Sunday):** read through all 253 items currently in
data/review-queue.json looking specifically for genuinely-new-entity
proposals (new brand/line/lounge/city/factory/accessory-category
candidates) per this week's triage instructions. Found none — every item
in the queue right now is one of: insufficient-source tracking notes,
conflicting-fact notes, missing brand/factory citation gaps, or
fact-verification flags from an old submission audit (unverified/
mismatched vitolas and awards on cigars already in the catalog). None of
those are "propose a new catalog entity" decisions — they're informational
gap-tracking the way this file describes as fine to leave alone. So there
was nothing to approve, reject, or explicitly bounce to the owner this
week; the two resolutions above (Brick House Commodore, Montecristo White
Series Toro) happened as part of the regular cigars work, not the triage
pass. Queue count net change tonight: 255 → 253 (two resolved, as noted
above; no new items added).

Build verified clean (`npm run build`) before this commit — final check
for tonight. Everything above is committed and pushed. No NEEDS-ATTENTION
items: every step planned for tonight (ingest/news, price refresh, score
recompute, cigar growth, weekly triage) was completed, not cut short by
the turn budget.

## 2026-08-31 — accessories night (price refresh + review sourcing)

Weekday, lean run. Tonight's rotation slot (day-of-month mod 3) landed on
**accessories**; the cigar-growth flag was off tonight so that batch was
skipped entirely, and it's a weekday so no weekly queue triage either.

**Price refresh:** added real, sourced current prices for three
accessories that had never had a price checked before: Visol Arnold
Crystal 4-Cigar Ashtray (Home Depot, $36.00), Cigars International Large
Analog Hygrometer (CI's own site, $15.39, marked down from $21.99), and
Mantello Royal Glass-Top Cigar Humidor (Walmart, $39.99 — Walmart shows it
out of stock right now, but that's still the real listed price). All
three are brand-new price_point rows, nothing overwritten.

**Review sourcing — caught my own mistake before it shipped:** tried to
push two accessories over the 3-source minimum (NewAir CC-300H humidor
and the Colibri Quasar table lighter, both sitting at 2 sources). For
both, the "new" source I found turned out to be the same retailer already
on file under a slightly different name — JR Cigars' customer-review
average for the Quasar was already recorded, and I nearly recorded it a
second time as "JR Cigars (customer reviews)," which would have
incorrectly counted as a third *independent* source when it's really the
same citation twice. Caught it by checking the existing rows before
trusting the search results, deleted both erroneous entries immediately
(same run, before any commit — not touching real historical data), and
recomputed both scores back to their correct "insufficient data" state.
Also tried a genuine third source for the Case Elegance Flint Travel
Leather Cigar Case and the Xikar PuroTemp hygrometer; found real editorial
coverage (Blind Man's Puff) for two of tonight's candidates but neither
gave an explicit numeric score/rating to record, and Amazon's page for the
Case Elegance case wouldn't load for a star-rating check — so those stay
queued at their current source count rather than guessing at a score. Net
effect: no new reviews added tonight, but no bad data went in either.

Build verified clean (`npm run build`) before this commit. Nothing left
outstanding from tonight's slice — no NEEDS-ATTENTION.


## 2026-09-01 — nightly run (accessories focus, weekday)

Day-of-month rotation (1 mod 3 = 1) picked **accessories** as tonight's focus vertical. Not Sunday, so no weekly queue triage. `cigar_growth_today` was false, so no new-cigar growth work this run.

**Price refresh (accessories):**
- Quality Importers Crystal Tobacco Leaf 4-Cigar Ashtray: added a price point from Cigars Boston ($55.99) — this item had never had a price checked before.
- Western Humidor (Cigar Oasis) Caliber IV Digital Hygrometer: added a price point from HumidorPros.com ($29.00) — also never priced before.
- Tried NewAir CC-300H Climate-Controlled Cabinet Humidor and IM Corona Old Boy lighter too: skipped both. NewAir appears to have renamed/restructured this product line on its own site (no longer listed under the "CC-300H" name), so I couldn't confirm a current price against the exact catalogued item with confidence. IM Corona Old Boy has many finish variants ($73–$200) and I couldn't confirm which finish matches our catalogued item, so I left it rather than guess.
- Zico ZD-60: no retailer listing with a clear price surfaced in search; skipped.

Build verified clean (`npm run build`, 20,943 pages) before committing.

## 2026-09-01 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-09-02 — lounges night (weekday)

Day-of-month rotation (2 mod 3 = 2) picked **lounges** as tonight's focus. Not Sunday, so no weekly queue triage.

**New cited ratings on existing lounges:** the directory has quite a few lounges (about 60) still sitting at zero ratings, more than this weekday's lean turn budget could meaningfully dent, so I picked four well-known ones and looked for real, currently-live platform ratings rather than spreading thin:
- Iwan Ries & Co. (Chicago) — added a Yelp rating, 4.7/5 from 207 reviews.
- Holt's Cigar Company (Philadelphia, Walnut St) — added a Yelp rating, 4.5/5 from 111 reviews.
- King Corona Cigars Cafe and Bar (Tampa) — added a Google rating (via Wanderlog, which mirrors Google's live figure), 4.7/5 from 1,147 reviews.
- Casa de Montecristo (Austin) — added a CigarScore.com rating, 3.0/5 from a single review.

None of these clear the 3-source minimum yet (each only had 0 or 1 source before tonight), so all four still show "insufficient data" — this is real progress toward that bar, not a finished score. I tried to find a second citable number for Iwan Ries and Holt's beyond Yelp, but the other listings I found (Chamber of Commerce, Shisha.com) looked like they were just re-publishing the same underlying Yelp data rather than an independent source, so I left those out rather than double-count them.

**cigar_growth_today was true** (day-of-month 2 is even) — see the entry below for that work, done in the same run.

Build verified clean (`npm run build`, 20,943 pages) before this commit.

## 2026-09-02 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-03 — cigars night (weekday, in progress)

Day-of-month rotation (3 mod 3 = 0) picked **cigars** as tonight's focus. Not
Sunday, so no weekly queue triage. Tonight's cigar-growth flag was off, so no
new brand/line/vitola batch — just refreshing existing catalog data. Weekday,
lean turn budget.

**Price refresh:** added real, sourced prices for three vitolas that had
never had a price checked before:
- Romeo y Julieta Añejo Piramide — Cigar Country, box of 21 for $153.09.
- Cohiba Black Robusto — Pipes and Cigars, $23.99 single.
- H. Upmann 1844 Reserve Toro — Thompson Cigar, box of 25 for $238.99.

Also tried three more never-priced vitolas (Aging Room Quattro Nicaragua
Vibrato, Arturo Fuente Añejo Reserva No. 46, Davidoff Nicaragua Robusto) but
every retailer page I tried for those three (CigarPlace, Best Cigar Prices,
Neptune, Atlantic, Cigar Country, Cigars International, Thompson) either
blocked the fetch (403) or returned a page with no price text extractable —
so per the "skip rather than guess" rule, none of those three got a price
point tonight. Will retry on a future price-refresh night.

Build verified clean (`npm run build`, 20,950 pages) before this commit.

**News + release calendar:** added one news brief citing halfwheel —
Espinosa Premium Cigars has begun shipping its new Laranja Hybrid blend
(Ecuadorian habano oscuro wrapper, Nicaraguan binder, Brazilian/Nicaraguan
filler). Since this brief is itself reporting a new release, also added a
matching entry to the release calendar (`/calendar`), cross-linked to the
news item. The Laranja Hybrid isn't a catalogued vitola yet (no specific
size/pricing confirmed), so the release shows as "upcoming" for now with no
linked cigar page — today's cigar-growth flag was off, so it wasn't added
as a full catalog entry either.

**Score recompute:** nothing to recompute tonight — no new critic reviews
were added (only price points and a news/release entry), so no vitola's
StickScore changed.

**Stopping here for tonight** — this weekday run stayed within its lean
turn budget by covering price refresh + news/release ingest and skipping
everything else in the normal cigar-night scope (no brand/factory sourcing
pass, no pairing-citation search, no push on the three-source-minimum queue
items). Nothing was left half-done: every step above is fully committed and
pushed, and `npm run build` passed after each change. No NEEDS-ATTENTION —
this is a deliberate lean stop, not a failure.

## 2026-09-04 — accessories night + cigar growth (weekday, in progress)

Day-of-month rotation (4 mod 3 = 1) picked **accessories** as tonight's focus. Not Sunday, so no weekly queue triage. Day-of-month 4 is even, so `cigar_growth_today` is true — see the follow-up entry below for that batch.

**Price refresh (accessories):** added real, sourced prices for two accessories that had never had a price checked before:
- Visol Stinger (soft-flame lighter) — Visol's own official site, $30.00.
- Xikar Crystal Gel Humidifier Jar, 4 oz — Walmart, $12.49.

Tried Heartfelt Industries Humidity Beads (65% RH) too: the item is sold in several bag sizes (0.5-1 lb) and I couldn't pin a single current retailer price that clearly matched our catalogued size — the only concrete numbers I found were years-old forum posts, not a live listing — so per the "skip rather than guess" rule, no price point went in for it tonight.

**Review sourcing:** tried to push Nathan Scott Lester's "The Cigar Log Book" (2 sources: Amazon, Goodreads) over the 3-source minimum. The only additional hits were Amazon's own regional storefronts (amazon.sg, amazon.in, amazon.com.au) mirroring the same underlying Amazon rating — not a genuinely independent third source, same trap flagged on 2026-08-31 — so nothing was added; it stays at 2 sources.

Build verified clean (`npm run build`, 20,950 pages) before this commit.

## 2026-09-04 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-05 — lounges night (weekday, in progress)

Day-of-month rotation (5 mod 3 = 2) picked **lounges** as tonight's focus. Not Sunday, so no weekly queue triage. Today's cigar-growth flag was off, so no new brand/line/vitola batch.

**Lounges (tonight's rotation focus):** tried to push two lounges that already sit at exactly 2 external ratings (Boston Cigar Club & Shop — Google + TripAdvisor; Casa de Montecristo by JR Cigar, Mooresville — Google + Foursquare) over the 3-source minimum with a genuinely independent third source. Every platform I tried to verify directly blocked the fetch tonight: Yelp (403 on both listings), TripAdvisor (403), Foursquare (login wall), the BBB page for Boston Cigar Club (has an A+ accreditation grade, not a comparable star rating), and a Wheree mirror (403). The only page that did load (Wanderlog, for the Mooresville listing) just mirrored the same Google figure already on file, so it wasn't independent and wasn't added. Per the "skip rather than guess" rule, no new lounge ratings went in tonight — both stay at 2 sources, still short of publishing a LoungeScore. Will retry with different platforms on a future lounge night. No new lounges/cities were proposed either — turn budget went to verifying these two first.

**Price refresh (cigars):** added real, sourced prices for two vitolas that had never had a price checked before:
- Ashton Classic Sovereign — Fox Cigar, $15.60 single / $350.99 box of 25 (size confirmed matching, 6¾ x 55).
- Romeo y Julieta Reserva Real Belicoso No. 2 — JR Cigars, $40.80 for a 5-pack (size confirmed matching, 6.12 x 52).

Build verified clean (`npm run build`, 20,954 pages) before this commit.

**News + release calendar:** added one news brief citing halfwheel — Camacho has begun shipping its 2026 Limited Edition (part of the "Boldly Built by Masters" series), in the brand's signature 11/18 perfecto shape (6x56), Ecuadorian wrapper over a Honduran binder and Honduran/Nicaraguan/Dominican filler, medium-plus, limited to 4,000 boxes worldwide at $17 SRP. Cross-linked to a matching release-calendar entry (release date confirmed as 2026-09-03 via a corroborating industry roundup, since the halfwheel article itself is paywalled past the headline/snippet). Camacho already exists as a brand in the catalog but this specific limited edition isn't a catalogued vitola — today's cigar-growth flag was off, so it shows as "upcoming" on `/calendar` with no linked cigar page, same treatment as the Espinosa Laranja Hybrid brief on 2026-09-03.

**Score recompute:** nothing to recompute tonight — no new critic reviews were added, only price points and a news/release entry.

Build verified clean (`npm run build`, 20,954 pages) before this commit.

## 2026-09-05 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-09-06 — cigars night + cigar growth (Sunday, heavier pass)

Day-of-month rotation (6 mod 3 = 0) picked **cigars** as tonight's focus. Today's cigar-growth flag is true (day-of-month 6 is even), so a 6-cigar growth batch runs too, and it's Sunday so a weekly queue triage follows the regular work.

**News + cigar growth (first batch):** Cigar Coop and halfwheel both reported Perdomo is repackaging its 30th Anniversary line (Connecticut, Maduro, Sun Grown) from 30-count to 20-count boxes. Added a news brief citing Cigar Coop. Perdomo already exists as a brand but the 30th Anniversary line wasn't catalogued at all, so — since tonight's cigar-growth flag is on — added it properly: three new lines (one per wrapper variant, mirroring how the existing 20th Anniversary is already split into Maduro/Sun Grown lines), each with its Epicure (6x54) vitola, sourced from Perdomo's own official product page for blend/dimensions. Added real Cigar Coop critic scores where found: Maduro Epicure 92pts (later named Cigar Coop's #1 Cigar of the Year for 2024), Connecticut Epicure 91pts, Sun Grown Epicure 90pts — each still short of the 3-source minimum, so all three show "insufficient data" for now. That's 3 of tonight's 6 growth cigars.

Also added the Camacho Limited Edition 2026 (11/18 Perfecto, 6x56) as a real catalog vitola — this was reported as upcoming news on 2026-09-05 but not catalogued yet. Re-verified specs tonight against five independent retailers (Neptune Cigar, Cigars Direct, Cigar Thief, Mardo Cigars, Vitola Fine Cigars) plus Cigar Aficionado: Ecuadorian wrapper, Honduran binder, Honduran/Nicaraguan/Dominican filler, medium-full, $17/stick, 15-count boxes, capped at 4,000 boxes worldwide. Linked both existing (previously-duplicated) release-calendar entries to the new vitola. That's cigar #4 of tonight's 6.

While researching Camacho's factory, found a real citable source (halfwheel's 2018 factory-opening coverage, corroborated by Cigar Aficionado and Cigar Coop) confirming Camacho is rolled at Diadema Cigars de Honduras — a factory already profiled in our database but not yet linked to the Camacho brand record. Added the citation and linked brand.factory_id.

Build verified clean (`npm run build`, 21,041 pages) before this commit. More growth cigars and price refresh to follow in this same run.

**Cigar growth (batch complete, 6/6):** Rounded out tonight's growth batch with two more real vitolas added to brands already in the catalog — cheaper to verify, lower duplicate risk, per the standing preference:
- Macanudo Gold Label "Gold Bullion" — a new box-pressed toro gordo (6x54, ~$13.49, 20-count boxes) added for 2026, confirmed via Cigar Aficionado, Cigar Coop, Cigar Journal, and Cigar Snob Magazine. The existing Gold Label line only had the 5.25x54 Duke of York, so this isn't a near-duplicate (0.75" longer).
- Diamond Crown Classic "No. 9" — a 6x50 belicoso that J.C. Newman had only ever given away for promotional purposes, now moved to regular production for the brand's 130th anniversary, confirmed via Cigar Aficionado and Cigar Coop (MSRP $17, same Connecticut Shade/Dominican/Dominican blend already on file for the rest of the Classic line, rolled at Tabacalera A. Fuente). Distinct from the existing No. 6 (6x64) by 14 ring-gauge points, so not a near-duplicate.

No critic score found for either yet (checked halfwheel, Cigar Aficionado, and general review searches) — both show "insufficient data," same as any freshly-catalogued vitola.

**Skipped as likely duplicate/unverifiable tonight:** nothing else was seriously chased once 6 solid, well-sourced candidates were found — stopped there rather than reaching for weaker candidates.

Build verified clean (`npm run build`, 21,082 pages) before this commit.

**Price refresh (cigars):** added real, sourced prices for four vitolas that had never had a price checked before:
- Arturo Fuente Don Carlos No. 4 — Cigars Direct, $11.55 single / $288.75 box of 25 (size confirmed matching, 5.125 x 43).
- Rocky Patel White Label Robusto — Casa de Montecristo, $398.05 for a box of 20 (no single price listed on the page, so only the box price was recorded).
- Nub Connecticut 354 — Mike's Cigars, $10.45 single / $185.50 box of 24 (size confirmed matching, 3.75 x 54).
- Foundation Olmec Maduro Toro — Smoke Inn, $165.95 for a box of 12 (sale price; no single price listed).

Build verified clean (`npm run build`, 21,082 pages) before this commit.

## 2026-09-06 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-07 — nightly run (accessories focus, weekday)

Tonight's rotation pick: day-of-month 7 mod 3 = 1 → **accessories** focus.
Cigar-growth flag was off tonight, so no new cigar catalog additions this run.
Not a Sunday, so no queue triage pass.

- **Xikar Volta (torch lighter)**: found a third independent source
  (CIGAR.com customer rating, 5/5) to go with the two already on file
  (Holt's Cigar Co. 2.67/5, Wayfair 4.6/5). That clears the 3-source
  minimum, so AccScore is now published: **81.8**. Removed its
  "insufficient_sources" queue entry since it's resolved.
- Checked a few other queue items sitting at 2 sources (NewAir CC-300H
  humidor, Palio Cutter, Xikar PuroTemp hygrometer) but couldn't find a
  distinct third source with an actual verifiable numeric rating this
  pass — left those queued rather than guess at a score.

- **Price refresh (accessories, small slice)**: checked current prices for
  two accessories that had never had one recorded — Xikar Executive
  Ashtray Can (Leather Wrapped): $14.95 at Binny's, and Visol Iris Metal
  and Wood Cigar Ashtray: $30.00 at Amazon (page will show "Check price on
  Amazon" per the Amazon-pricing rule, not the dollar figure). Zico ZD-60
  and IM Corona Old Boy were checked too, but pricing across sources was
  too inconsistent/model-ambiguous to record with confidence, so skipped.
- `npm run build` passed after each change tonight.
- No cigar-side ingest/news/lounge work tonight — this run's rotation slot
  was accessories, and staying focused on one vertical (rather than a
  thin pass at all three) is the deliberate tradeoff behind the rotation.
  Cigars and lounges will get their turn on upcoming rotation nights.
- Nothing hit the review queue tonight beyond the one item resolved above.
- Run finished cleanly, well under the 40-turn budget for tonight.

## 2026-09-08 — nightly run (lounges focus, weekday)

Tonight's rotation pick: day-of-month 8 mod 3 = 2 → **lounges** focus.
Cigar-growth flag is on tonight (even day-of-month), so that independent
batch also runs this session. Not a Sunday, so no queue triage pass.

- **Lounge ratings**: Boston Cigar Club & Shop (Boston) had two ratings on
  file (Google 4.8/5, TripAdvisor 5.0/5) — one short of the 3-source
  minimum. Found a genuine third, independent platform rating: OpenTable,
  4.0/5 (1 review). That clears the threshold, so LoungeScore is now
  published: **92**.
- Checked Casa de Montecristo by JR Cigar (Mooresville, also at 2 sources)
  for a third source too. A Chamber of Commerce directory page claimed a
  rating but wouldn't load for verification (403), and Yelp/TripAdvisor
  pages for it wouldn't return a clean star figure either — left it queued
  at 2 sources rather than guess.
- `npm run build` passed (21,248 pages) before this commit.

## 2026-09-08 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-09 — nightly run (cigars focus, weekday)

Tonight's rotation pick: day-of-month 9 mod 3 = 0 → **cigars** focus.
Cigar-growth flag is off tonight, so no new brand/line/vitola additions this
run. Not a Sunday, so no queue triage pass.

- **News**: Drew Estate opened a six-month "DE30" rewards program (Sept 2026
  through March 2027) for its 30th anniversary, with two new limited samplers
  (Box-Pressed Feral Flying Pig and Supremas) shipping late September. Added
  a news brief citing Cigar Dojo.
- **Score recompute**: Arturo Fuente Añejo Reserva No. 48 had only 2
  independent sources (Cigar Aficionado, Stogies on the Rocks) and was sitting
  in the review queue as "insufficient data." Found a third — Holt's Cigar
  Company's staff review (97/100, published 2018, still live on their site) —
  and added it. StickScore is now published: **93.2**. Removed its queue
  entry.
  - Also checked Ashton VSG Robusto for a third source; the only extra hit
    (halfwheel's "Robusto Especial" review) is a different vitola than our
    plain Robusto, so left it queued rather than risk mixing up two products.
- **Price refresh (cigars, small slice)**: recorded first-ever prices for
  three vitolas that had never had one checked:
  - RoMa Craft CroMagnon Knuckle Dragger (4x52) — Binny's, $10.25 single /
    $221.95 box of 24 (size confirmed matching).
  - Cohiba Black Toro (6x54) — CigarsCity, $598.95 box of 25 (no single
    price listed; size confirmed matching).
  - Romeo y Julieta 1875 Churchill (7x50) — Binny's, $14.25 single / $320.95
    box of 25 (size confirmed matching).
  - Skipped Davidoff Nicaragua Robusto (5x50) — couldn't find a clean price
    for the plain (non-tubo, non-box-pressed) version specifically, and
    didn't want to risk recording a price for the wrong sub-variant.
- `npm run build` passed (21,303 pages) before this commit.
- No accessories or lounges work tonight — this run's rotation slot was
  cigars, and staying focused on one vertical is the deliberate tradeoff
  behind the rotation. Well under the 40-turn budget for tonight.

## 2026-09-10 — nightly run (accessories focus, weekday)

Tonight's rotation pick: day-of-month 10 mod 3 = 1 → **accessories** focus.
Cigar-growth flag is on tonight (even day-of-month), so that independent
batch runs too — see below. Not a Sunday, so no weekly queue triage.

- **Housekeeping**: the Colibri V-Cut Cutter was still sitting in the review
  queue as "insufficient sources" from an old check, but it actually already
  has 4 independent reviews on file now (HumidorDiscount, Amazon, Holt's,
  Cigars Daily) and a published AccScore of 97.3. Removed the stale queue
  entry — nothing to do here, just cleanup.
- **Score research (accessories)**: spent some time trying to find a
  genuine third numeric rating for several 2-source items still stuck at
  "insufficient data" (NewAir CC-300H humidor, Colibri Quasar table
  lighter, Xikar PuroTemp Digital Hygrometer, Nathan Scott Lester's *The
  Cigar Log Book*). No luck tonight — the extra sources I found either had
  no numeric score (just prose reviews), were paywalled, or turned out to
  be a different product variant than what's on file. Left all of these
  queued rather than force a mismatched or scoreless "source."
- **Price refresh (accessories)**: recorded a first-ever price for the Les
  Fines Lames Le Petit cigar cutter — $142.95 at Holt's Cigar Company
  (currently marked down from its $159 MSRP; out of stock in most finishes
  there, but the price itself is real and current). Tried a few other
  never-priced accessories (NewAir CC-300H humidor, Zico ZD-60, Prestige
  Import Group's 3-cigar leather travel case) but couldn't pull a reliable
  current price — mostly Amazon listings whose pages didn't return price
  data, so skipped rather than guess.
- `npm run build` passed (21,303 pages) before this commit.

## 2026-09-10 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-09-11 — nightly run (lounges focus)

Friday (weekday, lean budget). Day-of-month rotation (11 mod 3 = 2) points
at **lounges** tonight. Cigar-growth batch was flagged off for tonight, so
no new brand/line/vitola additions. Not a Sunday, so no queue triage pass.

**Lounge ratings — no new ratings published tonight.** I tried to push a
few thin lounges (only 1-2 cited sources today) over the 3-source minimum:
Casa de Montecristo by JR Cigar (Mooresville, NC — has Google + Foursquare,
needed one more independent platform) and Iwan Ries & Co. (Chicago — has
Yelp only, needed two more). Both Yelp and TripAdvisor blocked every
automated page fetch tonight (HTTP 403), so I couldn't read an actual
star-rating number off either site — only vague search-summary text I
didn't trust enough to record as a real score. A couple of aggregator
sites (Wanderlog) turned out to just be re-displaying the same Google
rating we've already got on file, not an independent source. I also found
a 2011 Cigar Aficionado profile of King Corona Cigars (Tampa) but it's a
prose writeup with no numeric score, so nothing to add there either. Rather
than guess at a number, I left all of these as-is — logging this as a real
access limitation, not a "nothing to do" night.

**New lounge/city — queued, not added.** Found a strong candidate for a
new city we don't have any lounges in yet: Stogies On Grand, 961 Grand
Ave, St. Paul, MN — a Diamond Crown Lounge (J.C. Newman award), open since
1998, confirmed still operating via its own official site
(stogiesongrand.com) plus a 2014 CBS Minnesota "best cigar bars" feature
for the address/description. Queued it (`new_lounge_city`) rather than
adding it directly, per the rule that new cities/lounges need your
sign-off (or a Sunday triage pass) first — it's sitting in the review
queue for you whenever you want to take a look.

- `npm run build` passed (21,303 pages) before this commit.
- Nothing was added, changed, or removed in the live database tonight —
  only the review queue got a new entry.

## 2026-09-12 — nightly run (cigars focus + cigar-growth batch)

Weekday tonight, so a lean-budget run. Day-of-month rotation (12 mod 3 = 0)
points at **cigars** tonight. Not a Sunday, so no queue triage pass.
Cigar-growth was flagged on for tonight, so 3 new vitolas went in — all
extending brands already in the catalog (cheaper to verify, lower
duplicate risk than a brand-new brand).

**New cigars added (3):**
1. **Tatuaje Cabaiguan Imperiales (7 x 47)** — confirmed directly on
   Tatuaje's own site as one of the line's five sizes; the existing
   catalog only had the Belicoso Fino (5.5 x 52), so this is clearly a
   different, real size, not a near-duplicate. No specific tasting notes
   exist for it beyond Tatuaje's own "flavorful yet medium bodied,
   Cuban-style" description, so I wrote a plainer summary from that and
   the confirmed blend rather than inventing flavor descriptors.
2. **Southern Draw Rose of Sharon Robusto (5.5 x 54)** — confirmed via
   Cigars Daily's product page; existing catalog only had the Toro
   (6.0 x 52), a full half-inch longer, so no duplicate risk. Tasting
   notes (cedar, buttered almonds, vanilla, white pepper, toasty burn)
   come from that page's customer-review text and the manufacturer's own
   description.
3. **Foundation El Güegüense Churchill (7 x 48)** — confirmed via Holt's
   Cigar Company's product page; existing catalog only had the Corona
   Gorda (5.625 x 46), over an inch shorter. Tasting notes (cedar,
   paprika, earth, leather, baking spices) come straight from that page.

All three are freshly added with zero critic reviews yet, so they
correctly show "insufficient data" for StickScore — same as any other new
vitola.

**Critic citation — tried, couldn't verify.** A search turned up what
looks like a Cigar Coop review of the El Güegüense Churchill (score 91),
but Cigar Coop's site returned a 403 Forbidden when I tried to open the
actual page and read the number myself, so I couldn't confirm it
first-hand. Per the "never substitute guessed data" rule, I skipped adding
it rather than trust an AI-summarized search snippet I couldn't verify
directly. No other critic reviews turned up for the other two new sizes
in a search or two each (best-effort only, per the rules for this batch).

**Skipped as likely duplicates / not pursued:** E.P. Carrillo "Pledge of
Allegiance" looked promising at first (a Toro 6x54 is already on file),
but research showed the line has separate annual limited editions (2024,
2025) each with their own Toro plus extra sizes (a 2025 "Rockets"
perfecto, a 2024 "Salomon") and it wasn't clear which edition's Toro is
already in our database — rather than risk mixing up two different
releases under one line entry, I skipped this brand entirely tonight.

**Regular cigars-rotation work (news/prices/scores) — not reached.**
Turn budget went to verifying and adding the growth batch above; no news
ingest, price refreshes, or score recomputes happened tonight.
NEEDS-ATTENTION: carry these over to the next cigars-focus night.

- `npm run build` passed (21,343 pages, up from 21,303) before this commit.

## 2026-09-13 — nightly run (accessories focus + Sunday queue triage)

Sunday tonight, so a heavier catalog pass is allowed, plus the weekly queue
triage. Day-of-month rotation (13 mod 3 = 1) points at **accessories**
tonight. Cigar-growth was flagged off for tonight, so no new cigar
brand/line/vitola batch this run.

**Weekly queue triage (done first).** Reviewed all 249 entries in
`data/review-queue.json`. All but one were informational gap-notes
(insufficient_sources, conflicting_facts, unverified_award/vitola, missing
founded_year, etc.) that don't need a decision — left alone, as intended.

The one genuinely-new-entity proposal was **Stogies On Grand (St. Paul,
MN)**, queued two nights ago. Re-verified independently tonight:
- `stogiesongrand.com` is live (confirmed via direct fetch), matches the
  address/phone already on file (961 Grand Ave, St. Paul, MN 55105,
  (651) 222-8700), and its own Contact page gave clean current hours
  (Mon-Thu 10am-8pm, Fri-Sat 10am-10pm, Sun 12pm-6pm) that weren't in the
  original queue note.
- Its About Us page confirms it's a walk-in retail lounge (explicitly
  invites people to "stop by... for a smoke"), a Davidoff dealer, a TAA
  member, and an official Diamond Crown Lounge (J.C. Newman) — matching
  the 2014 CBS Minnesota feature already cited.
- The site's own founding date is slightly inconsistent (About Us says
  1998, the History page says the shop opened in September 1997) so I
  described it in the overview as "since the late 1990s" rather than
  asserting one disputed year.

**Decision: approved and added.** Added as lounge id 73
(`/lounges/st-paul-mn/stogies-on-grand`) with sourced facts only — no
LoungeScore yet (needs 3+ independent cited ratings, same rule as
everywhere else), so it correctly shows "insufficient data" for now.
Resolved the queue entry.

`npm run build` passed (21,345 pages) before this commit.

**Accessories rotation — price refresh.** Checked the 18 accessories that
had never had a price point recorded. Found two clean, confirmable prices
from single-SKU, non-ambiguous listings:
- Cigar Oasis Ultra 4.0 Electronic Humidifier — $159.00 on the
  manufacturer's own site (cigaroasis.com), down from $169.00.
- Kevin Maguire's "Cigar Journal: Aficionado Tasting Notebook" — $20.81 via
  AbeBooks (a specific ISBN-matched listing).

**Skipped, not guessed:** S.T. Dupont Ligne 2 and IM Corona Old Boy both
cover a whole family of finishes/colors at very different price points
($878-$20,000+ for the Dupont; $73-$180 for the Old Boy) and our catalog
entries don't specify which finish, so recording a single number would
misrepresent the product — left unpriced rather than guess. Zico ZD-60,
Nathan Scott Lester's "The Cigar Log Book," Quality Importers Traveler 20,
and several others turned up real retailers but Amazon's product pages
returned server errors to direct fetch tonight (a repeatable access
limitation, not a missing product) and other retailer pages didn't
surface a clean current price in the time available — left for a future
accessories-focus night. NEEDS-ATTENTION: 14 accessories still have zero
price history; worth another pass.

**Ingest (accessory reviews).** Tried to push several accessories that
already had exactly 2 independent sources over the 3-source AccScore
minimum (NewAir CC-300H, Colibri Quasar Table Lighter, Xikar EX/PuroTemp,
Cigars International HYG7, Case Elegance Flint case). Found real
additional coverage for most of them (halfwheel review of the Colibri
Quasar, several independent humidor-review blogs for the NewAir), but
none of them publish a numeric score/rating the way cigar critic reviews
do — they're pros/cons or prose verdicts only. Since a fabricated number
would violate the "never invent a score" rule, none were added. This
looks like a structural gap worth flagging: most accessory review sites
outside of retailer star ratings don't publish comparable numeric scores,
which may be why so many catalog accessories are stuck at 1-2 sources.
No accessory scores changed tonight as a result.

- `npm run build` passed (21,345 pages) before this commit.

## 2026-09-14 — nightly run (lounges focus + cigar-growth batch, weekday)

**Rotation focus: lounges** (day-of-month 14 mod 3 = 2). Reviewed the queue
first — no genuinely-new lounge/city proposals are currently pending (the
only lounge-related queue item is an informational "missing hours" gap-note
on Shelly's Back Room, which already has a published LoungeScore and needs
no decision).

Looked for lounges close to the 3-source LoungeScore minimum. Casa de
Montecristo by JR Cigar (Mooresville, NC) was the best candidate — already
had 2 independent ratings (a Google figure via Wanderlog, a Foursquare
figure) and just needed one more to publish a score. Tried to find a
cleanly-attributable third rating (Yelp, TripAdvisor, or an editorial
ranking):
- Yelp and TripAdvisor both returned HTTP 403 to direct fetch tonight
  (same access limitation noted on 2026-09-11's lounges run).
- Search-result summaries mentioned Yelp review counts (61 reviews) but
  never surfaced a clean, independently-sourced star figure I could stand
  behind — one aggregator's "4.6/58 reviews" figure didn't clearly cite
  which platform it was pulled from, and re-fetching Wanderlog directly
  only reconfirmed the same Google figure already on file, not a distinct
  source.
- No dated editorial "best cigar lounges" ranking mentioning this venue
  turned up.
Rather than record a rating I couldn't cleanly attribute, left this lounge
at 2 sources / insufficient data. NEEDS-ATTENTION: Yelp/TripAdvisor direct
access has now been blocked on multiple lounge-focus nights in a row —
may be worth the owner checking whether there's a better way to reach
those two platforms, since they'd unlock several near-threshold lounges.

No changes made to the lounge tables tonight as a result — moving on to
the cigar-growth batch below to make better use of the turn budget.

**Cigar-growth batch (independent of rotation, flag true on this even
calendar day).** Target was 3 new cigars, weekday batch size. All three
verified via live search before adding, each extending a brand already in
the catalog (cheaper to verify, lower duplicate risk, per the standing
growth rules):

1. **Southern Draw Firethorn — Toro (6" x 52)**, new line + vitola under
   the existing Southern Draw brand. Habano Rosado wrapper, Mexican San
   Andres binder, Nicaraguan filler, medium-full. Confirmed real and
   currently sold via cigars.com, halfwheel-adjacent Blind Man's Puff,
   Stogie Review, Cigar Coop, and Developing Palates coverage; tasting
   notes (cream, caramel, toasted nuts, dark fruit, baking spice) drawn
   from the cigars.com staff review. No critic score added — the numeric
   scores I found (Holt's staff, CigarWeekly, CigarScore.com) aren't on
   our established source list, so this correctly shows "insufficient
   data" rather than a fabricated aggregate.
2. **Crux Guild — Robusto (5" x 50)**, new line + vitola under the
   existing Crux Cigars brand. Ecuadorian Habano wrapper, Nicaraguan
   binder/filler, medium, rolled at Plasencia S.A. in Esteli. Confirmed
   via halfwheel and Cigar Coop coverage of the Guild line (both
   established sources, though their specific reviews covered the
   Robusto Extra and Toro Extra "Marblehead" sizes, not this exact
   Robusto, so I didn't attach a score to the wrong vitola). Tasting
   notes (cedar, orange citrus, brown sugar, nutmeg, leather, black
   coffee) from a dedicated Robusto 5x50 review.
3. **La Palina Bronze Label — Robusto (5.5" x 50)**, new line + vitola
   under the existing La Palina brand. Honduran Habano-seed wrapper,
   Honduran binder, Honduran/Nicaraguan filler, medium, a Rocky
   Patel/La Palina collaboration rolled at Plasencia's El Paraiso
   factory. Confirmed via Cigar Aficionado, Cigar Coop, and Developing
   Palates coverage. Developing Palates reviewed this exact vitola but
   as three separate reviewer scores on a scale I couldn't confidently
   normalize to our 100-point system without risking a misread — left
   uncited rather than guess at the conversion; shows "insufficient
   data" for now.

**Skipped as likely duplicates:** Illusione "88" — turned out, on
verification, to be the *same* cigar already catalogued as "Illusione
Original Documents Corojo Robusto" (5x52, same Corojo wrapper, same
factory story) under a different display name, not a new product.
Crowned Heads Four Kicks Piramide (6.125x52) and Diamond Crown Maximus
"Petite No. 6" (5x46) were both close enough in dimensions to existing
vitolas already on file in those exact lines (within the ~0.25"/few-RG
near-duplicate zone this project has been burned by before) that I
skipped both rather than risk it, even though queue notes from a prior
night flagged them as candidates. Tatuaje Anarchy was skipped as
unverifiable-enough-to-catalog-cleanly — it's real, but its multiple
limited releases (2010, 2015, Kaos, NFT) have inconsistent, irregularly-
tapered figurado dimensions across sources, and I didn't want to lock in
a single length/ring-gauge pair that might not match any specific real
release.

No cigar_release entries were waiting on any of these three brand/line
names, so nothing needed linking via `update-release`.

- `npm run build` passed (21,361 pages) before this commit.

## 2026-09-14 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Nothing was changed or committed tonight.

## 2026-09-15 — nightly run (cigars focus, weekday)

Tonight's rotation pick: day-of-month 15 mod 3 = 0 → **cigars** focus.
Cigar-growth flag is off tonight, so no new brand/line/vitola additions this
run. Not a Sunday, so no queue triage pass.

- **News**: J.C. Newman began shipping the 2026 edition of Brick House
  Bricktoberfest on September 9 — an annual limited-release Churchill Extra
  (7 3/4 x 48) that returns unchanged from its 2025 debut. Added a news
  brief citing halfwheel, and logged it on the release calendar
  (`brick-house-brick-house-bricktoberfest-2026`), cross-linked to the news
  item. This is a new limited line under the existing Brick House brand with
  no vitola in our catalog yet, so it's calendar-only for now — no line/vitola
  added tonight since cigar-growth is off.
- **Score recompute**: tried to push two long-queued "insufficient data"
  items over the 3-source line — Liga Privada T52 Toro and Padrón 1926 Serie
  No. 35 Maduro. Found plenty of coverage of both cigars in general, but
  nothing that gave a clean, attributable numeric score for this *exact*
  vitola from an established source I could confidently normalize — so both
  stay queued rather than risk a misattributed score. No recompute performed.
- **Price refresh (cigars, small slice)**: recorded first-ever prices for two
  vitolas that had never had one checked:
  - Arturo Fuente Añejo Reserva No. 46 (5 5/8 x 46) — Cigars.com, $8.47
    single / $308.99 box of 20 (size and Connecticut Broadleaf Maduro wrapper
    confirmed matching; note the listing currently shows sold out, but the
    price itself is real and current).
  - AJ Fernandez San Lotano Requiem Gran Toro, Habano wrapper (6 x 60) — El
    Cigar Shop, $13.50 single / $225.00 box of 20 (wrapper and size confirmed
    matching — this line also ships in Maduro/Connecticut, so I made sure not
    to cross-attribute a price from the wrong wrapper).
  - Checked four more never-priced vitolas but couldn't confirm a clean price
    for the exact cataloged variant, so skipped rather than guess: Room101
    Farce "It Is a Robusto" (5x52), Davidoff Nicaragua Robusto (5x50 — same
    non-tubo/non-box-press ambiguity flagged on 2026-09-09), Aging Room
    Quattro Nicaragua Vibrato (6x54), and Davidoff Yamasá Robusto (5x50 —
    only a bundled "as low as" price found, not broken out by package size).
- `npm run build` passed (21,361 pages) before this commit.
- No accessories or lounges work tonight — cigars was tonight's rotation
  slot. Well under the 40-turn budget for tonight.

## 2026-09-16 — nightly run (accessories focus, weekday)

Tonight's rotation pick: day-of-month 16 mod 3 = 1 → **accessories** focus.
Cigar-growth is on its own every-other-day schedule (independent of the
rotation) and today is an even day-of-month, so that ran too — see below.
Not a Sunday, so no queue triage pass.

- **Accessory price refresh** (small slice, weekday-lean): recorded
  first-ever prices for two accessories that had never had one checked:
  - 33 Books Co. 33 Cigars Pocket Journal — $7.00, straight from the
    manufacturer's own site (33books.com).
  - HUMI-CARE Rectangle Digital Hygrometer — $24.99, Thompson Cigar.
  - Checked three more but skipped rather than guess: NewAir CC-300H
    Humidor (search results kept conflating it with the older, cheaper
    CC-300 model — didn't want to attribute the wrong model's price), Zico
    ZD-60 and IM Corona Old Boy and S.T. Dupont Ligne 2 lighters (these
    last three all come in multiple finishes at very different price
    points, and our catalog entries don't record which finish — recording
    a price would risk attaching the wrong variant's number, same reason
    prior nights have skipped similarly ambiguous cigar wrapper variants).
- **Accessory review sourcing**: tried to find a third independent review
  for two items currently stuck on "insufficient data" (2 sources each) —
  the Colibri Quasar Table Lighter and the Xikar PuroTemp Digital
  Hygrometer. Found genuine independent write-ups for both (halfwheel
  covers each), but halfwheel's site is paywalled and I couldn't get to
  the actual numeric score behind it, so I didn't record anything rather
  than guess at a number. Both stay queued as-is.
- `npm run build` passed (21,361 pages) before this commit.

## 2026-09-16 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-17 — nightly run (lounges focus, weekday)

Tonight's rotation pick: day-of-month 17 mod 3 = 2 → **lounges** focus.
Cigar-growth flag is off tonight, so no new brand/line/vitola additions.
Not a Sunday, so no queue triage pass.

- **Existing-lounge rating research**: tried to push three "insufficient
  data" lounges (Iwan Ries & Co. in Chicago, The Debonair Cigar Lounge in
  Los Angeles, King Corona Cigars Cafe and Bar in Tampa) toward the
  3-source minimum with real Google/Yelp/TripAdvisor numbers. No ratings
  were recorded tonight — Yelp and TripAdvisor both blocked direct,
  verifiable access (403), and the numbers surfaced through general search
  were inconsistent or ambiguous enough that I didn't trust them: Iwan
  Ries showed two different total-review counts across sources, Debonair
  has two separate Yelp listings for two different addresses (one marked
  closed), and King Corona's numbers were a Facebook "94% recommend"
  figure rather than a clean star score I could normalize. Rather than
  guess at a number, all three stay queued as-is.
- **New lounge candidate**: found a real 4th location of BURN by Rocky
  Patel (already in our catalog for Naples, Atlanta, and Indianapolis) in
  Pittsburgh, PA — confirmed address, phone, and hours directly from
  their own site. Pittsburgh isn't yet one of our cities, so this went
  through `queue-add` as a new-lounge-city proposal rather than being
  added directly, with a note that the page didn't state an indoor
  smoking policy, so that fact still needs a second source before
  publishing.
- `npm run build` passed (21,402 pages) before this commit.
- No cigars or accessories work tonight — lounges was tonight's rotation
  slot. Well under the 40-turn budget for tonight.

## 2026-09-18 — nightly run (cigars focus, weekday)

Tonight's rotation pick: day-of-month 18 mod 3 = 0 → **cigars** focus.
Cigar-growth is on its own every-other-day schedule and today (the 18th) is
an even day, so that ran too. Not a Sunday, so no queue triage pass.

- **New cigar growth (3 added, extending brands already in the catalog)**:
  checked the database directly for near-duplicates first, then verified
  each candidate with a live search before adding — no brand-new brands,
  all three are sizes an existing line genuinely offers that we didn't have
  on file yet.
  - Padrón 1926 Serie Natural — added the No. 6 (4.75x50), confirmed via
    Neptune Cigar, Fox Cigar, and Casa de Montecristo. This is the size that
    took the #2 spot on Cigar Aficionado's 2019 Top 25 (97 points) — added
    that as its critic citation.
  - Davidoff Nicaragua — added the Short Corona (3.75x46), confirmed via
    Corona Cigar Co. and Neptune Cigar. Cigar Aficionado's original April
    2014 review (89 points) added as its critic citation.
  - Montecristo Classic — added the Churchill (7x54), confirmed via Casa de
    Montecristo/Altadis USA. Cigar Aficionado's April 2017 review (87
    points) added as its critic citation.
  - All three show "insufficient data" for now (each has only the one
    critic citation above — StickScore needs three independent sources)
    — same as any other freshly-added vitola.
  - Checked and skipped as too ambiguous to safely add: Rocky Patel Sun
    Grown (couldn't pin down a clean, uncatalogued size — search results
    kept surfacing sizes we already have), and an "Aganorsa Leaf
    Connecticut" candidate (search results mixed up three different
    sub-lines — Aniversario, Validación, and the original 2018 Connecticut
    — with conflicting dimensions for the same size names, so I didn't
    trust attaching a new size to our existing "connecticut" line without
    real risk of it being the wrong sub-line's data).
- `npm run build` passed (21,483 pages) after these additions.
- Rest of tonight's cigars-rotation work (news ingest, price refresh, score
  recompute) still to come — continuing below in this same run.

## 2026-09-18 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-19 — nightly run (accessories focus, weekday)

Tonight's rotation pick: day-of-month 19 mod 3 = 1 → **accessories** focus.
Cigar-growth batch was flagged off for tonight, so no new cigar
brand/line/vitola work. Not a Sunday, so no queue triage pass.

**Reviews (pushing accessories toward the 3-source minimum):** checked every
accessory sitting at exactly 2 sources and searched for a legitimate third.
- NewAir CC-300H Climate-Controlled Cabinet Humidor: added a Cigars Daily
  review (90/100, praised the precise 60-74°F dial-in and airtight door
  seal) as its third source, joining the existing Cigar Dojo critic score
  and Amazon community average. It now shows a real Codex Score (90.2)
  instead of "insufficient data."
- Checked and skipped (couldn't find a trustworthy third source): Colibri
  Quasar Table Lighter (a halfwheel review exists but is paywalled — I
  won't guess at a score I can't see; other retailer pages had no visible
  rating data), Xikar EX (candidate blog reviews turned out to cover a
  different Xikar model, and KnifeCenter's review page blocked access),
  and Xikar PuroTemp Rectangular Hygrometer (the only detailed blog review
  I found was for the wireless 837XI model, a different product from our
  rectangular 833XI listing — didn't want to misattribute it). These stay
  queued as insufficient data rather than risk an invented or
  wrong-product score.

**Price refresh (never-priced accessories):** picked four accessories with
zero price history and looked for a real current price.
- Heartfelt Industries 65% RH Humidity Beads: $62.58 from Heartfelt's own
  site (official retailer for their own product).
- IM Corona Old Boy: $145 (Black Matte & Chrome finish, the standard/base
  model) from eLighters.com.
- Skipped: Zico ZD-60 (found retailers carry it, but couldn't confirm a
  specific current price from a page I could actually read) and S.T.
  Dupont Ligne 2 (our catalog entry doesn't record which finish, and real
  prices for this line range from about $1,000 to $20,000+ depending on
  finish — too ambiguous to attach a number without risking a wildly wrong
  price on a luxury item).

`npm run build` passed (21,483 pages) after these changes.

No lounges or cigar-brand/factory work tonight — accessories was tonight's
rotation slot, and cigar-growth was off. Well under the 40-turn budget.

## 2026-09-20 — Sunday run: lounges night (heavier catalog pass allowed)
Day-of-month rotation (20 mod 3 = 2) landed on **lounges** tonight. Today's
also an even day-of-month, so the independent cigar-growth batch runs too
(see further down), and it's Sunday, so a weekly queue triage follows.

**Lounge ratings push:** went through lounges sitting below the 3-source
LoungeScore minimum.
- **Churchill's Fine Cigars (Phoenix, AZ)** — added a confirmed Yelp rating
  (4.5/5, 103 reviews) alongside the existing Google rating already on
  file. Double-checked the address on the Yelp listing (5041 N 44th St)
  against our own record before adding — there's a second, different
  Churchill's Fine Cigars Yelp page in Phoenix at a different address, so
  this needed a careful address match, not just a name match. Still only 2
  sources (insufficient data, one closer than before) — didn't find a
  clean third tonight.
- **Casa de Montecristo by JR Cigar (Mooresville, NC)** — already at 2
  sources (Google, Foursquare), tried for a third. Yelp and TripAdvisor
  both blocked the fetch (403, same as prior lounges nights). Found a
  "5/5, 58 reviews" figure on a small aggregator site (SageMenu) but its
  review count (58) sat suspiciously close to Yelp's own count (61) with no
  way to confirm it wasn't just a re-mirrored Yelp number — skipped rather
  than risk double-counting a source, same caution as skipping Restaurant
  Guru mirrors on past runs.
- **Holt's Cigar Company (Philadelphia)** and **Iwan Ries & Co. (Chicago)**
  — both already have one Yelp source. Found Chamber of Commerce listings
  quoting higher ratings (4.8/500 and 4.8/370 respectively) but the review
  counts didn't line up cleanly with any single platform we could verify
  independently, so treated them as likely blended/estimated figures, not
  a clean second source. CigarScore.com listings existed for both but
  returned blocked (403) fetches. No additions for either tonight.
- Many other lounges (mostly the Thailand batch — Bangkok, Phuket, Chiang
  Mai, Pattaya) still sit at 0 sources; didn't start on those tonight to
  leave room for the queue triage and cigar-growth batch below.

**Queue triage — new lounge candidate:** re-verified last week's queued
Pittsburgh BURN candidate before adding it. Fetched
https://www.burnbyrockypatel.com/pittsburgh directly tonight — still live,
and every detail in the queue entry (address, phone, hours, humidor
description) matched the page exactly. Added it as our 4th BURN by Rocky
Patel location (**BURN by Rocky Patel (Pittsburgh)**, 346 North Shore
Drive, Pittsburgh, PA), with no ratings yet (insufficient data, same as any
freshly-added lounge) and `indoor_smoking_status` left null — the page
still doesn't state a smoking policy, and I didn't chase a second source
for it tonight, same as the queue note flagged. Resolved the queue entry
since it's now added.

Build checked clean (`npm run build`). Committing this section now, per
tonight's "commit after each major step" instruction, before moving on.

**Weekly queue triage (Sundays only):** scanned all 249 entries in
`data/review-queue.json` for genuinely-new-entity proposals (new brand/
line/lounge/factory/accessory-category candidates needing a decision).
Found exactly **one** — the Pittsburgh BURN lounge above, already handled
(re-verified, added, and resolved). Every other entry falls into the
informational/gap-note categories this triage explicitly skips:
`insufficient_sources` (163), `conflicting_facts` (18), `unverified_vitola`
(19), `unverified_award` (9), `omitted_from_submission` (7), missing-
sourced-fact notes (7), `conflicting_sources` (5), `vitola_dimension_conflict`
(5), `unconfirmed_citation_details` (5), `vitola_award_mismatch` (2),
`fabricated_award`/`unclear_current_availability` (2 each), and a handful of
single `fabricated_product`/`vitola_name_mismatch`/`fabricated_or_
misattributed_award`/`unconfirmed_or_fabricated_award` entries documenting
things already correctly rejected. No other `queue-resolve` calls made
tonight. Queue now sits at 248 entries.

**Cigar growth (independent of tonight's rotation — today's an even
day-of-month):** targeted 6 new cigars, all new sizes added to brands
already in the catalog (cheaper to verify, lower duplicate risk than a
brand-new brand). Checked each against existing sizes on file for
near-duplicate dimensions (within ~0.25" length or a few ring-gauge points)
before adding — all 6 below cleared that check by a comfortable margin.
Verified each via live search first; added a critic citation where one
surfaced without extra digging.

- **H. Upmann 1844 Reserve Corona** (5.5" x 44) — confirmed via Neptune
  Cigar and Windy City Cigars listings. Distinct from our existing Robusto
  (5.0x50) and Toro (6.0x54).
- **Montecristo Classic Especial No. 1** (6 5/8" x 44, lonsdale) —
  confirmed via multiple retailers (Corona Cigar, Casa de Montecristo,
  Mike's Cigars). Added its Cigar Aficionado citation too (88 points, Oct.
  2022 issue) — found while verifying the size, so no extra searching
  needed.
- **Romeo y Julieta 1875 Exhibicion No. 3** (6.0" x 50, toro) — confirmed
  via Neptune Cigar, Corona Cigar, and Cigar King. Sits cleanly between our
  existing Bully (5.0x50) and Churchill (7.0x50).
- **AVO Classic Piramides** (7.0" x 36, pyramid) — confirmed via multiple
  retailers and Davidoff's own site. Distinct shape and dimensions from our
  existing No. 2 (6.0x50).
- **AVO Heritage Robusto** (5.0" x 50) — confirmed via Stogie Review and
  Smoke Inn. Distinct from our existing Toro (6.0x50) by a full inch of
  length.
- **AVO Syncro Nicaragua Robusto** (5.0" x 50) — confirmed via Cigar Coop
  and Cigar Dojo reviews. Distinct from our existing Toro (6.0x54).

**Skipped as too risky:** AVO Classic "Robusto" (listed by retailers as
6.0" x 48) — sits at the exact same length as our existing No. 2 (6.0x50)
with only a 2-point ring-gauge difference, which is exactly the
near-duplicate pattern this project has been burned by before, so left it
out rather than risk it.

All 6 additions still show "insufficient data" for StickScore (need 3
independent sources) except none received extra citations beyond the one
noted above — same as any other freshly-catalogued vitola. Checked for
matching unlinked release-calendar entries for all three brands/lines
touched (H. Upmann, Montecristo, Romeo y Julieta, AVO) — found one
unrelated AVO release ("EXPRESIVO", a different line) that didn't match
any of tonight's additions, so nothing to link.

`npm run build` passed (21,561 pages) after these additions.

**Stopping here for tonight.** All of tonight's planned work is done and
pushed: the lounges rotation (one new source, one new lounge from the
queue), the Sunday queue triage (one item resolved, rest confirmed
informational), and the cigar-growth batch (6 new vitolas, all sourced and
duplicate-checked). No cigars/accessories price refresh or general news
ingest tonight — lounges was this rotation's focus slot, matching how past
lounges-focus nights have run. No errors, nothing left half-finished, no
NEEDS-ATTENTION items.

## 2026-09-21 — nightly run

Weekday, lean budget. Day-of-month rotation (21 mod 3 = 0) points at
**cigars** tonight. Cigar-growth batch was flagged off for tonight, so no
new brand/line/vitola additions this run — just news and price refresh on
the existing catalog. Not a Sunday, so no queue triage tonight either.

**News ingest:** two real items, both auto-published (established outlets,
nothing new-brand or uncertain):
- **Oliva "Year of the Goat"** — a new limited-edition Double Toro (6x60,
  Cameroon wrapper) in Oliva's Lunar New Year series, unveiled at InterTabac
  2026. Capped at 2,000 boxes worldwide, distributed in Asia/Europe/Middle
  East only (not the U.S.). Source: Cigar Journal. Also added to the
  `/calendar` release tracker since it's a real reported release with a
  named brand already in our catalog — linked to its news brief.
- **Plasencia "Born of This Land"** — a brand campaign (not a new blend)
  marking 160 years of the Plasencia family growing tobacco, spotlighting
  the people behind their tobacco and cigar operations. News-only, no
  release-calendar entry since there's no new product attached. Source:
  Cigar Journal.

**Price refresh:** targeted a small slice of never-priced vitolas rather
than the full 30, given tonight's tight turn budget — better to get a few
right than rush many. Confirmed and published three:
- **Liga Privada No. 9 Corona Doble** — $20.85 single / $475.38 box of 24,
  Atlantic Cigar.
- **Macanudo Café Duke of Windsor** — $269.99 box of 25 (no single-cigar
  price listed), JR Cigars.
- **Cohiba Black Churchill** — $668.03 box of 25 (no single-cigar price
  listed), Casa de Montecristo.

None of these tripped the 25% price-swing check (all were first-ever price
points for their vitola, so there was no prior average to compare against).
Skipped: Davidoff Nicaragua Robusto and RoMa Craft CroMagnon Anthropology
(search results gave conflicting/ambiguous numbers I couldn't pin to one
retailer with confidence) and Perdomo Reserve 10th Anniversary Box-Pressed
Maduro Robusto (the retailer page I tried to check returned an access error).
Left all three for a future price-refresh night rather than guess.

**Score recompute:** nothing to recompute tonight — no new critic reviews
were added this run, so no StickScores changed.

**Accessories / lounges:** none tonight — cigars was this rotation's focus
slot, matching the alternation rule (cover one vertical well per night
rather than all three thinly).

`npm run build` passed (21,561 pages) after each change tonight, committed
and pushed in three steps (news, price refresh, this log entry) rather than
in one batch at the end, per tonight's tighter turn budget. No errors, no
NEEDS-ATTENTION items — everything planned for tonight's cigars-focus slot
is done.

## 2026-09-22 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-23 — nightly run

Weekday, lean budget. Day-of-month rotation (23 mod 3 = 2) points at
**lounges** tonight. Cigar-growth batch was flagged off for tonight, so no
new brand/line/vitola additions. Not a Sunday, so no queue triage either.

**Pushing existing lounges over the 3-source line:** checked the two
lounges closest to publishing a LoungeScore (each already had 2 cited
sources) — Casa de Montecristo by JR Cigar (Mooresville, NC) and
Churchill's Fine Cigars (Phoenix, AZ). Tried to find a real third
platform rating for each (Yelp, TripAdvisor, Foursquare), but every one of
those sites either blocked direct access in tonight's environment or gave
a number that changed between two separate lookups of the same page
(8.7 vs. 8.6 on one Foursquare listing) — not solid enough to write down
as fact given the "never invent a score" rule, so I left both alone rather
than guess. Re-confirmed their existing Google ratings are still live and
roughly consistent with what's already on file. No new ratings added
tonight.

**New lounge/city proposal (queued, not added):** found a real, walk-in
cigar lounge/tobacconist — The Louisville Cigar Company, 967 Baxter Ave.,
Louisville, KY — via its official site. Louisville isn't in our directory
yet, so per the rules this goes through the review queue rather than
being added directly. Logged its address, phone, hours, and amenities
(bourbon bar, heated patio, big humidor) with the official site as the
source. Left indoor-smoking status blank on purpose — Louisville has a
citywide smoke-free ordinance per a Cigar Aficionado piece I also cited,
but tobacco retailers are commonly exempt and the lounge's own site
doesn't say either way, so that's a fact for a future run to confirm
rather than guess at. Sitting in data/review-queue.json for your review
(or a future automated pass) whenever you get to it.

**Cigars / accessories:** none tonight — lounges was this rotation's
focus slot.

`npm run build` passed (21,619 pages) after tonight's change. Committed
and pushed once (the queue addition is the only database change tonight).
No errors, no NEEDS-ATTENTION items.

## 2026-09-24 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-24 — Thursday run: cigars night (re-run after the earlier failed attempt above)

Weekday, lean budget. Day-of-month rotation (24 mod 3 = 0) points at
**cigars** tonight. Cigar-growth batch was flagged ON for tonight (it runs
on its own every-other-day cadence, independent of the rotation), so this
run combined both: the regular cigars-focus work and the cigar-growth
batch. Not a Sunday, so no queue triage.

**Cigar growth (3 new vitolas, all extending brands already in the
catalog rather than new brands — lower duplicate risk per the standing
rule):**
- **Alec Bradley Black Market — Gordo (6 x 60)**, new size added to a line
  that only had the Toro (6 x 50) on file. Confirmed real via Cigar
  Aficionado's own ratings page for this exact vitola, Neptune Cigar, and
  Atlantic Cigar's 20-count listing. Tasting notes (cocoa, coffee, spice,
  earth, white pepper) drawn from Bespoke Unit's and CigarsLover's written
  reviews of this size specifically.
- **AVO Classic Maduro — Robusto (5 x 50)**, new size added to a line that
  only had the Piramides (7 x 54) on file. Confirmed via Cigar Dojo's
  dedicated review of this size. Tasting notes (dark fruit, black pepper,
  campfire smoke, cream) drawn from that review.
- **AVO Syncro Caribe — Special Toro (6 x 60)**, new size added to a line
  that only had the Toro (6 x 52) on file. Confirmed via Cigar Coop,
  halfwheel, and JR Cigars listings for the Syncro Caribe range. No
  review specifically of the Special Toro turned up, so its tasting notes
  use the blend's consensus profile (cream, earth, cedar, citrus, toast)
  drawn from halfwheel's and Cigar Dojo's reviews of the Toro/Robusto
  sizes in the same blend, per the "write from the confirmed blend
  composition" rule.
- Checked all three against existing vitolas in their lines for the
  near-duplicate pattern (same brand+line within ~0.25" length or a few
  ring-gauge points) before adding — none were close enough to risk a
  duplicate (ring-gauge gaps of 8-10 points from the nearest existing
  size in each case).
- **Critic citations**: did a best-effort search (a search or two each)
  for a numeric critic score on all three exact vitolas. Found general
  praise and a Cigar Aficionado ratings-page link for the Black Market
  Gordo, but couldn't pull an actual number out of what came back — so
  all three show "insufficient data" for now rather than a guessed score,
  same as any other freshly-added vitola.
- No unlinked release-calendar entries matched Alec Bradley or AVO, so
  nothing needed linking there.
- Skipped as candidates before settling on the three above: an "Aganorsa
  Leaf Connecticut" size — turned out the search results kept surfacing a
  separate "Aniversario Connecticut" and "La Validacion Connecticut"
  sub-line instead, and I couldn't confirm those are the same product as
  our catalogued "Connecticut" line rather than a different blend under a
  similar name, so I left it alone rather than risk cataloguing the wrong
  thing.

`npm run build` passed cleanly (21,708 pages) after these additions.
Committed and pushed right after this step.

**Regular cigars-focus rotation work**: given the lean weekday turn
budget was already substantially spent on the cigar-growth verification
above, stopping here for tonight rather than starting a second research
pass (price refresh / news ingest) that risked being left half-finished.
No price checks or news briefs tonight — next cigars-focus night can pick
those up. No errors otherwise, nothing queued, no NEEDS-ATTENTION beyond
the earlier failed attempt already noted above (unrelated to tonight's
work, which completed and pushed cleanly).

## 2026-09-24 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.


## 2026-09-25 — Friday run: accessories night

Weekday, lean budget. Day-of-month rotation (25 mod 3 = 1) points at
**accessories** tonight. Cigar-growth batch was flagged off for tonight
(it runs every other day and today wasn't its day), so no cigar growth
work. Not a Sunday, so no queue triage.

**Accessories focus — pushed 3 queued items over the 3-source AccScore
minimum**, all by finding one more genuinely independent, currently-live
source for items that were already sitting at 1-2 sources in the review
queue:
- **Colibri Quasar Table Lighter** — added Northwoods Humidors' retailer
  rating (5.0/5, 9 reviews) alongside the existing Walmart and JR Cigars
  figures. AccScore now published at 95.3. Queue entry resolved.
- **Xikar 009 Punch Cutter** — added Holt's Cigar Company's retailer
  rating (4.67/5, 3 reviews) alongside the existing HumidorDiscount.com
  and BestCigarPrices.com figures. AccScore now published at 95.2. Queue
  entry resolved.
- **Palio Cutter** — added Holt's Cigar Company's retailer rating
  (4.75/5, 2 reviews) alongside the existing CigarInspector.com and
  Amazon figures. AccScore now published at 85. Queue entry resolved.

**Tried and couldn't find a 3rd source for:** NewAir CC-300H
Climate-Controlled Cabinet Humidor — checked Cigar Aficionado, a
dedicated humidor-review blog (SmokeDock), and CigarWeekly (blocked the
automated fetch); none had an actual numeric score to add, only
qualitative writeups, so this one stays queued at 2 sources rather than
being force-published.

There's still a long tail of accessories sitting at 1-2 sources in the
queue (about a dozen at 2 sources, and many more at 0-1) — tonight's
budget only allowed a few of those to be worked through; more can be
picked up on the next accessories-focus night.

**Skipped tonight to stay within the lean weekday budget:** accessory
price refresh and news ingest. No lounges or cigars work (not tonight's
rotation slot, and cigar-growth wasn't flagged on).

`npm run build` passed cleanly (21,708 pages) after each change tonight.
Committed and pushed twice, right after each batch of accessory reviews.
No errors, nothing newly queued, no NEEDS-ATTENTION (the two
NEEDS-ATTENTION notes above are from the prior failed run attempts on
2026-09-24 and are unrelated to tonight's work).

## 2026-09-26 — NEEDS-ATTENTION: run did not finish cleanly
The run exited with code 1. Check this run's logs in the Actions tab for details. Whatever partial work was done is committed below.

## 2026-09-27 — Sunday run: cigars night + weekly queue triage

Day-of-month rotation (27 mod 3 = 0) points at **cigars** tonight.
Cigar-growth batch was flagged off for tonight (today's flag was false),
so no new brand/line/vitola growth work. Sunday, so a heavier catalog
pass was allowed and the weekly queue triage ran too.

**Queue cleanup**: found two `insufficient_sources` entries that were
stale — E.P. Carrillo Encore Celestial and AJ Fernandez New World
Robusto already had 3+ critic sources and a published StickScore from
an earlier run, but nobody had cleared their queue entries. Resolved
both.

**News + release calendar**: added two cited news briefs, each linked
to a matching `cigar_release` entry:
- **Crowned Heads Starwood** — a 5x50 event-only Robusto honoring
  Nashville's old Starwood Amphitheater (Ecuadorian Habano Oscuro
  wrapper, Nicaraguan binder/filler, made at NACSA). Source: halfwheel,
  2026-09-09. Sold only at select in-store Crowned Heads events; no
  pricing or schedule announced yet.
- **Fuente Fuente OpusX "Por Amor al Tío"** — a one-off charity
  collaboration between Carlito Fuente Jr. and Romeo Santos (6 3/4x50,
  500 twenty-count chests), honoring Santos's late uncle. Source: Cigar
  Aficionado, 2026-09-23. Debuts at a December 3, 2026 gala in
  Hollywood, FL benefiting the Los Santos Foundation and the Cigar
  Family Charitable Foundation — fundraiser/auction only, not a normal
  retail release.

**Price refresh: skipped tonight.** Tried to check current prices for
a slice of never-yet-priced vitolas (Room101 Farce, Davidoff Nicaragua,
Aging Room Quattro Nicaragua, and others), but every retailer page
loads its actual per-stick price through a JS pack-size selector
(Single/5-pack/Box) that the fetch tooling couldn't read — several
sites also returned 402/403 blocks outright. Rather than guess whether
a number on the page was a single-stick or box price, I recorded
nothing. Next cigars night should retry, ideally with a source that
prints itemized pricing as plain text.

**Tried and found no easy win on**: a same-source-name-twice quirk in
the review queue meant several "2 sources" entries (Ashton VSG Robusto,
Cohiba Black Robusto, Macanudo Café Hyde Park, H. Upmann 1844 Reserve
Toro) are genuinely still short a *third independent* source, not just
a bookkeeping gap. Searched for one more each; ran into a halfwheel
paywall and no clean numeric score elsewhere for any of the four, so
none were pushed over the line tonight. The cigar-side insufficient-
sources backlog is still large (~90 entries) — most will need this same
one-more-source treatment over future cigars nights.

**Weekly queue triage** (Sundays only): scanned the full queue for
genuinely-new-entity proposals — everything else (insufficient_sources,
conflicting_facts, vitola_dimension_conflict, fabricated_product/award
notes, etc.) is a gap-note, not a decision, so those were left alone.
Only one new-entity item was pending: **The Louisville Cigar Company**
(a proposed new lounge city). Re-verified both cited sources myself:
- The venue's own site (address, phone, hours, walk-in, bourbon bar,
  heated patio, parking) — still live and matches the queued facts.
- Cigar Aficionado's piece on smoking in the Louisville area — still
  live; it confirms Louisville's 2008 smoke-free ordinance bans indoor
  cigar smoking citywide, but does **not** say whether a retail
  tobacconist like this one carries an exemption.

Added the lounge (`/lounges/louisville-ky/the-louisville-cigar-company/`)
with `indoor_smoking_status` left null and a note explaining why —
neither source settles it, so I didn't guess. Queue entry resolved.
No other new-entity items were sitting in the queue, so nothing was
left for the owner's judgment this week.

No accessories or lounges rotation work otherwise (not tonight's slot).
`npm run build` passed cleanly after each change tonight (21,815 pages
after the lounge addition). Committed and pushed after each step: queue
cleanup, news/calendar batch, and the lounge triage. No errors, no new
NEEDS-ATTENTION — the two NEEDS-ATTENTION notes above are from prior
runs on 2026-09-24 and 2026-09-26, unrelated to tonight.

## 2026-09-28 — weekday: accessories night + cigar growth batch

Day-of-month rotation (28 mod 3 = 1) points at **accessories** tonight.
Weekday, so this was a lean pass — no full ingest sweep, just a couple
of focused, cheap wins plus the standing cigar-growth batch.

**Cigar growth (3 of 3 targeted)** — all three extend lines already in
the catalog rather than introducing brand-new brands, and all three
were confirmed real via live search before adding:
- **Foundation The Wise Man Corojo** — added the Toro (6 x 52). This
  line already existed with real wrapper/blend data but zero vitolas
  cataloged; the Toro size is confirmed across several retailer
  listings, and Cigar Coop has reviewed this exact vitola, though I
  couldn't pin down a clean numeric score from what I could see of
  their review, so it shows "insufficient data" rather than a guess.
- **Tatuaje El Triunfador Original** — added the Robusto (5 x 50),
  another line that already existed with zero vitolas on file.
  halfwheel and Blind Man's Puff have both reviewed this exact size,
  again without a numeric score I could confidently cite.
- **Tatuaje Havana VI** — added Verocu No. 2 (5 1/2 x 54), sitting
  alongside the already-cataloged Verocu No. 1 (6 1/4 x 54 — a
  genuinely different size, not a near-duplicate). Double-checked this
  is the plain "Verocu No. 2," not the separate "Verocu Blue No. 2"
  sub-line that several review sites cover instead — those are a
  different blend and I kept them out.

No critic scores were added this round: every review I found was
qualitative commentary or star-review pages without a clean, confirmable
composite number, and the rule here is never guess one. All three new
vitolas show "insufficient data" until a real numeric score turns up.
No candidates were skipped as likely duplicates tonight — the three I
picked were specifically chosen because they were gaps in lines already
verified, which kept duplicate risk low.

**Accessories rotation** — found and cleared three stale review-queue
entries: **NewAir CC-300H Climate-Controlled Cabinet Humidor**,
**HUMI-CARE Crystal Gel Humidification Jar (4 oz)**, and **Xikar
10-Cigar Travel Humidor** had all already crossed the 3-source minimum
and had a live AccScore from an earlier run, but nobody had resolved
their queue entries (same pattern as the stale cigar entries cleared on
2026-09-27). Resolved all three.

I also spent some effort trying to push a few more borderline
accessories (Xikar PuroTemp Digital Hygrometer, Case Elegance Flint
Travel Leather Cigar Case, Nathan Scott Lester's Cigar Log Book) over
the 3-source line, and to refresh prices on two popular cutters
(Colibri V-Cut, Xikar 009 Punch). None of that panned out cleanly —
search turned up plenty of product pages but nothing with a clean,
attributable numeric score or a confirmed current price at a named
retailer, so rather than guess a number I left all of that as-is for a
future pass.

`npm run build` passed cleanly after both changes tonight (21,863 pages
after the cigar-growth batch). Committed and pushed after each step:
the cigar-growth batch, then the accessory queue cleanup. No errors, no
lounges work tonight (not this rotation's slot), nothing new queued.

## 2026-09-29 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 29, modulo 3 = 2). Cigar growth was
off today, so no new cigars were added.

I tried to find cited star ratings for Casa de Montecristo (Dallas) and
Empire Social Lounge (Miami). Search confirmed both have Yelp and
TripAdvisor pages (Casa de Montecristo: 126 Yelp reviews). Yelp refused
to let me open the page (HTTP 403), and the search summaries never
showed an actual star number. Since ratings must be real and cited, I
added none. No lounge ratings, no new lounges, nothing queued.

NEEDS-ATTENTION: none urgent. Lounge ratings remain hard to gather
automatically because Yelp blocks page fetches.
No database changes, so no build was needed.

## 2026-09-30 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 30, modulo 3 = 0) and cigar growth was on.

**Added 3 new verified vitolas**, all Alec Bradley (an existing brand), checked
against the maker's own pages (alecbradley.com/cigars/prensado and
/prensado-lost-art): **Prensado Double Toro (6 x 62)**, **Prensado Lost Art
Robusto (5 x 52)** and **Prensado Lost Art Churchill (7 x 50)**. Summaries use
only the maker's blend and flavor description. No critic citation was
searched for, so they show "insufficient data".

**Skipped:** Prensado Gran Toro (6 x 54) — real, but within 0.25" and 2 ring
gauge of the existing Torpedo (6.125 x 52), so I treated it as a likely
near-duplicate. Lost Art Torpedo and Double T were left for a later run.

No prices, news, or score work tonight (kept lean). Nothing queued.

## 2026-10-01 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 1, modulo 3 = 1). Cigar growth was
off today, so no new cigars were added.

**Xikar PuroTemp Digital Hygrometer now has a Codex Score (87.3).** It had two
sources; I added a third, the Neptune Cigar customer rating (4.5/5 from 61
reviews on the rectangular model), which meets the 3-source minimum.

**Xikar EX cutter:** searched, but could not find any product by that name
(only the XO, Xi1, Xi2 and X8), so I added nothing rather than guess. It
still shows "insufficient data".

No prices, news, or queue changes. No errors.

## 2026-10-02 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 2, modulo 3 = 2) and cigar growth was on.

**Lounges:** looked for a third rating for Churchill's Fine Cigars (Phoenix),
which has Google and Yelp. Search turned up no TripAdvisor/Foursquare figure,
so I added nothing rather than guess. No new lounges, nothing queued.

**Added 3 new verified vitolas** (all Alec Bradley, checked against the
maker's own pages): **Prensado Lost Art Double T (6 x 60)**, plus a new line,
**Black Market Estelí**, with its **Robusto (5 x 52)** and **Toro (6 x 52)**.
Summaries use only the maker's blend and flavor description. No critic
citations were searched, so they show "insufficient data".

**Skipped:** Lost Art Torpedo (6.5 x 52) — within 0.25" and the same ring
gauge as the existing Lost Art Gran Toro, so a likely near-duplicate. Prensado
Gran Toro (6 x 54) skipped again for the same reason as last time. Black
Market Estelí Punk, Gordo, Torpedo, Churchill left for later runs.

No prices, news, or score work tonight. No errors.

## 2026-10-03 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 3, modulo 3 = 0). Cigar growth was off, so
no new cigars were added.

**News:** added 2 briefs from halfwheel — Tatuaje The Jason Redux 6 (shipping
early October) and Apostate Death Mask (limited edition, first made at Fábrica
Oveja Negra). Both also went on the release calendar, linked to their briefs.
The halfwheel pages themselves would not open for me (payment-required error),
so the details come only from the search-result summaries. I kept them to the
basics (size, wrapper, timing) and gave no exact ship date for Death Mask.

No prices or score work tonight. Site builds cleanly. No errors.

## 2026-10-04 — accessories rotation + cigar growth + queue triage (Sunday)

Tonight was an accessories night (day 4, modulo 3 = 1), cigar growth was on,
and it's Sunday so queue triage ran too.

**Accessories:** the Case Elegance Flint Travel Leather Cigar Case had two
sources; I added a third (Amazon buyer rating, 4.5 of 5 from 75 ratings, shown
as a rating only, no price), so its Codex Score is now published (98.5). Note:
the Amazon listing I cited is the Klaro-branded Flint case sold by Case
Elegance — the same product, but a different color listing than the one on
their own site. The Cigar Log Book only has Amazon and Goodreads, so no third
independent source; Xikar EX still has two. Nothing else changed.

**Added 6 new verified vitolas (Alec Bradley, checked on the maker's site):**
Black Market Estelí Punk (4¼ x 42), Gordo (6 x 60), Torpedo (6½ x 52) and
Churchill (7 x 50); Kintsugi Toro (6 x 52); Gatekeeper Toro (6 x 52). Summaries
use only the maker's blend and flavor description; no critic citations were
searched, so they show "insufficient data". Torpedo is 0.5" longer than the
Toro, so I treated it as a different size. Skipped: Kintsugi Corona Gorda
(5⅝ x 46) — Alec Bradley already has a Prensado one at that size, left for
later; Kintsugi/Gatekeeper Gordo and Gatekeeper Robusto left for later runs.

**Queue triage:** I went through the queue. There are no pending proposals
for a brand-new brand, line, lounge, city, factory or accessory category right
now — everything open is an informational gap note (missing sources, unverified
facts) — so there was nothing to approve or reject. Nothing was left for you.

No prices or news tonight. Site builds cleanly. No errors.

## 2026-10-05 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 5, modulo 3 = 2). Cigar growth was off today.

**Empire Social Lounge (Miami):** added three cited ratings — Yelp 4.6/5
(186 reviews), TripAdvisor 3.7/5 (only 7 reviews, so thin), and Google 4.5/5
(252 votes, as reported by Restaurant Guru, not read from Google directly).
It now has 3 sources, so its Codex Score is published (85.3). Note the
TripAdvisor figure is much lower than the others but based on very few reviews.

**Casa de Montecristo (Dallas):** added a Yelp rating, 4.5/5 (126 reviews).
Only one source so far — still "insufficient data". The TripAdvisor pages
I found were for other cities' locations, so I did not use them.

No new lounges proposed, no prices, news, or queue changes. Site builds
cleanly. No errors.

## 2026-10-06 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 6, modulo 3 = 0), and cigar growth was on.

**Added 3 new verified vitolas (Alec Bradley, confirmed via retailer pages):**
Kintsugi Gordo (6 x 60, blend only — no flavor descriptors found, so none
given); Gatekeeper Robusto (5 x 50) and Gatekeeper Gordo (6 x 60), with
flavor notes taken from retailer descriptions. No near-duplicates (existing
sizes differ in ring gauge). I skipped adding critic citations: sources
disagreed on the Gatekeeper's Cigar Aficionado score (87 vs 95), so I left
all three as "insufficient data" rather than guess.

No prices, news, queue changes or new brands tonight. No errors.

## 2026-10-07 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 7, modulo 3 = 1). Cigar growth was off today.

I tried to find a third independent rating for the Xikar EX lighter (it has
Amazon and Walmart ratings, needs one more to publish a Codex Score). A search
summary mentioned a 4.1/5 average from 122 reviews, but I couldn't tell which
retailer it came from (the page that might say was blocked, and Neptune's page
showed no rating), so I did not record it. The only other result was a single
eBay review, which isn't an aggregate. Nothing was added.

No prices, news, queue changes or new items tonight. No errors. Site builds
cleanly.

## 2026-10-08 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 8, modulo 3 = 2), and cigar growth was on.

**Lounges:** I looked for a third rating for Churchill's Fine Cigars in
Phoenix (it has Google and Yelp). Tripadvisor blocked my lookup and search
found no listing, so nothing was added. The only other thing I found was an
older Phoenix New Times "Best Cigar Bar" mention, which is an award, not a
numeric score, so I didn't record it as a rating.

**Cigar growth — added 2 verified vitolas (Crowned Heads Jericho Hill):**
Willy Lee (6 x 54, flavor notes from reviews) and Jack Brown (5 x 56, added
in the 2025 rebrand; blend only, no flavor notes since none were found).
Skipped: Le Pâtissier No. 2 (6 1/8 x 52 is within a quarter-inch of the
existing Canonazo, likely duplicate) and Le Pâtissier No. 50 / No. 54
(sources disagree on their lengths, so I couldn't verify them). Target was 3;
I stopped at 2 rather than guess.

No prices, news, or queue changes. No errors.

## 2026-10-09 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 9, modulo 3 = 0). Cigar growth was off
(odd day), so no new cigars were added.

**News ingest:** I ran one news search. Results were mostly older trade-show
(PCA) coverage with no clear October dates, and the one possible new item
(a Hooten Young Midnight Hammer fall re-release) only appeared in a search
summary with no article I could open and confirm. I didn't add anything
rather than guess. **Prices / scores:** not refreshed tonight (lean run, no
new reviews found). Nothing queued. No errors.

## 2026-10-10 — accessories rotation + cigar growth (weekday, lean run)

Tonight was an accessories night (day 10, modulo 3 = 1), and cigar growth
was on (even day).

**Accessories:** I searched for a third source for the Xikar EX lighter (it
has Amazon and Walmart). The search found nothing specific to the EX, only
reviews of other Xikar lighters, so I didn't add a rating.

**Cigar growth — added 0.** I checked Crowned Heads Mil Dias: all five
regular sizes are already in the catalog, and the other sizes are limited
editions, which I left alone. I didn't have a verified candidate beyond
that, so I stopped rather than guess.

No prices, news, or queue changes. No errors.

## 2026-10-11 — lounges rotation + Sunday queue triage

Tonight was a lounges night (day 11, modulo 3 = 2). Cigar growth was off
(odd day), so no new cigars were added.

**Lounges:** I looked for a third cited rating for Churchill's Fine Cigars
(Phoenix) and Casa de Montecristo (Boca Raton), the two that already had two
sources. I found nothing usable. The only extra figures came from
mall-directory pages resting on one vote, or from listings with a different
address, so I added no ratings.

**Queue triage:** I went through the whole queue. Every undecided item is a
gap-note (missing sources, unverified vitolas or awards, missing founding
years). There are no proposals for new brands, lines, lounges, factories or
accessory categories, so there was nothing to approve or reject. No
`queue-resolve` calls were needed.

No prices, news, or score changes. No errors.

## 2026-10-12 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 12, modulo 3 = 0), and cigar growth was on
(even day).

**Cigar growth — added 0.** I searched for new October releases. Two leads
came up: Crowned Heads Las Calaveras Décimo 2026 and the Hooten Young
Midnight Hammer fall re-release. Neither is in the catalog. The halfwheel
article for Las Calaveras returned an error when I opened it, and the
Midnight Hammer lead only appeared in a search summary. I couldn't confirm
blend or sizes for either, so I added nothing rather than guess. Both are
limited editions anyway.

No prices, news, scores, or queue changes. Only this log changed. No errors.

## 2026-10-13 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 13, modulo 3 = 1). Cigar growth was
off (odd day), so no new cigars were added. No strength backfill (that runs
on cigars nights only).

**Accessories:** Many accessories still have no sources. I searched for
reviews of the Xikar Crystal Gel Humidifier Jar and found only retailer
listings and two old testimonials, so I added nothing for it. For the Colibri
Julius lighter I added two buyer-rating aggregates (Drop, 4.6/5 from 18
reviews; Shop, 5.0/5 from 15 ratings). That is two sources, so it still shows
"insufficient data". A 2015 Cigar Aficionado write-up exists but I could not
confirm a numeric score for it, so I did not record it.

No prices, news, or queue changes. No errors.

## 2026-10-14 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 14, modulo 3 = 2), and cigar growth was on
(even day). No strength backfill (that runs on cigars nights only).

**Lounges:** Many lounges still have no ratings. I searched for Yelp, Google
or TripAdvisor ratings for Single Malt Cigar Bar (Nashville) and found only
pre-opening news articles, no rating pages. I recorded nothing rather than
guess. No new lounges were proposed.

**Cigar growth — added 0.** A search for October releases turned up Hooten
Young Midnight Hammer 2026 (a re-release of last year's limited edition) and
NUb Mexico. Neither had confirmed sizes and blend details from a manufacturer
or retailer page, only trade-news snippets, so I added nothing.

No prices, news, scores, or queue changes. No errors. Only this log changed.

## 2026-10-15 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 15, modulo 3 = 0). Cigar growth was off
(flag false), so no new cigars were added. No prices, news, scores or queue
changes were made.

**Strength backfill:** Filled Casa de Garcia Sumatra as "mild" (JR Cigars
describes it as mellow). Skipped: Bandolero Serie T (retailers split between
Full and Medium-Full, and none name Serie T specifically), Casa de Garcia
Nicaragua (only a loosely matching retailer page saying medium-to-full), and
Asylum "Serenity Now, Insanity Later" and DBL Baseball Bat (each has two
wrapper variants, so one value would be a guess). Left as "Not yet sourced".

No errors.

## 2026-10-16 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 16, modulo 3 = 1), and cigar growth was on
(even day). No strength backfill (that runs on cigars nights only).

**Accessories:** I looked for buyer ratings for the Xikar Crystal Gel Humidifier
Jar (4 oz). Walmart shows 4.5 of 5 stars with no review count, and Neptune shows
about 104 reviews with no visible average. I couldn't confirm a usable average
from a second or third source, so I recorded nothing rather than guess. The item
stays at "insufficient data".

**Cigar growth — added 0.** I checked Oliva (the Serie V Melanio 2026 Perfecto
turned up in search) and it is already in the catalog, as are the other Oliva
Serie V Melanio sizes. I skipped it as a duplicate and did not start a second
candidate.

No prices, news, scores, or queue changes. No errors. Only this log changed, so
no site build was needed.

## 2026-10-17 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 17, modulo 3 = 2). Cigar growth was off
(odd day), and the strength backfill only runs on cigars nights.

**Lounges:** I looked for more cited ratings for Iwan Ries & Co. (Chicago),
which has only one rating on file. The only new figure I found was a Foursquare
snippet (8.7/10, about 17 tips) in a search result, which I couldn't open on
the page itself. A Forevervacation page had a 5.0 from a single vote, which is
too thin to use. Even with Foursquare it would only be two sources, so I
recorded nothing rather than guess. The lounge stays at "insufficient data".
No new lounges were proposed.

No prices, news, scores or queue changes. No errors. Only this log changed, so
no site build was needed.

## 2026-10-18 — cigars rotation + cigar growth (Sunday, heavier run)

Tonight was a cigars night (day 18, modulo 3 = 0), cigar growth was on (even
day), and it is Sunday.

**Cigar growth — added 6 new sizes to brands already in the catalog**, each
confirmed by live searches (Cigar Aficionado listings, retailer specs, halfwheel):
- Punch Rare Corojo: Rapido (5 x 40), El Doble (5 7/8 x 60), Champion (4 1/2 x 60).
  Rapido also got its Cigar Aficionado score (90) recorded; the others have no
  citation yet and show "insufficient data".
- Tatuaje Black Label: Petite Lancero (6 x 38), Petite Robusto (4 x 50).
- Cuesta-Rey Centenario: Aristocrat (7 1/4 x 48).
Summaries use only the confirmed blend and the few flavor notes retailers/reviewers
gave. Skipped: Tatuaje Black Label Cazadores (6 3/8 x 43) because sources mixed it
up with a 2025 limited release of nearly the same size; Punch Elite/Pitas/En Crystale
because the retailer pages blocked me from confirming them.

**Strength backfill:** filled Casa de Garcia Nicaragua (medium-full, JR Cigars lists
the Nicaraguan Blend as medium-to-full with a Habana 2000 wrapper) and E.P. Carrillo
Short Run 2016 Edicion Nicaragua (medium-full, per Cigar Aficionado). Left blank:
Bandolero Serie T (retailers don't tie the strength to that series), Asylum and DBL
(two wrapper variants each).

**Queue triage:** I went through data/review-queue.json. Every open item is an
information/gap note (insufficient sources, conflicting facts, etc.); there are no
new-brand/line/lounge/factory proposals waiting, so nothing needed a decision.

No prices, news, or lounge/accessory work tonight. The site builds cleanly. No errors.

## 2026-10-19 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 19, modulo 3 = 1). Cigar growth was off
(odd day), and the strength backfill only runs on cigars nights.

**Accessories:** I looked for more cited ratings for the TISFA Acrylic Desktop
Humidor, which has one source on file (Plush Cigars, 85/100). Search turned up
only an AI-summarized owner-review roundup and a CherryPicks listing with no
score for this model (its 9.6 score belongs to a different TISFA product, the
cedar humidor). Nothing usable, so I recorded nothing. It stays at
"insufficient data".

No prices, news, scores, or queue changes. No errors. Only this log changed, so
no site build was needed.

## 2026-10-20 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 20, modulo 3 = 2), and cigar growth was on (even day).

**Lounges:** Churchill's Fine Cigars (Phoenix) has 2 cited ratings (Google, Yelp) and
needs a third. I searched for TripAdvisor, Foursquare and Restaurantji pages and found
no usable rating, so I recorded nothing. It stays at "insufficient data". No new
lounges were proposed.

**New cigars (3 added):** Oliva Connecticut Reserve Robusto (5.0x50), Torpedo (6.5x52)
and Churchill (7.0x50). All three sizes and the blend (Ecuadorian Connecticut wrapper,
Nicaraguan binder and filler) are confirmed by the Stogie Review 2009 article. The
Robusto is also listed by a Hilands Cigars retailer page. The summaries use only what
that review described. No critic scores were added, so they show "insufficient data".
Skipped: Lonsdale and Petit Corona, because sources disagree on their dimensions.

No prices, news or queue changes. Strength backfill only runs on cigars nights. No errors.

## 2026-10-21 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 21, modulo 3 = 0). Cigar growth was off (odd day).

**Strength backfill:** I searched for 5 lines and filled none. Sources either gave
no strength for that exact line or disagreed:
- Asylum "Serenity Now, Insanity Later": two blends in one box (mild-medium vs. fuller), no single value.
- Bandolero Serie T (Traficantes): retailers split between medium-full and full.
- Grand Prize by E.P. Carrillo: no strength stated anywhere found.
- Tabacalera La Alianza Natural: no strength stated for this line.
- DBL Baseball Bat: no strength stated.
All remain "Not yet sourced".

No new cigars, prices, news, scores or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-10-22 — accessories rotation + cigar growth (weekday, lean run)

Tonight was an accessories night (day 22, modulo 3 = 1), and cigar growth was on (even day).

**Accessories:** The Xikar EX lighter had 2 sources (Amazon 3.4/5, Walmart 2.5/5). I added a
third: Neptune Cigar buyer reviews, 4.52/5 from 12 reviews (confirmed on the page). It now
has a Codex Score of about 69. That third source is a small sample, so treat it as rough.

**New cigars (3 added):** My Father Connecticut Robusto (5.25x52), Toro Gordo (6x60) and
Corona Gorda (6x48). Sizes and blend (Ecuadorian Connecticut wrapper, Nicaraguan binder and
filler) come from the 2014 launch coverage at Cigar Coop and halfwheel, with retailers
listing it as mild-medium. No critic scores added, so they show "insufficient data".
No near-duplicates (only a 6.5x54 Toro was on file). One retailer listed a Habano wrapper
for the Robusto; every other source says Connecticut, so I ignored it as a likely error.

No prices, news or queue changes. No errors.

## 2026-10-23 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 23, modulo 3 = 2). Cigar growth was off.

**Lounges:** Churchill's Fine Cigars (Phoenix) is the closest to a score, with Google (4.7) and
Yelp (4.5) on file. I searched for a third source (TripAdvisor) and found no confirmed page for
this exact venue, only a look-alike listing I couldn't match to it. So I added nothing, and it
stays at "insufficient data". Every other lounge has 1 or 0 sources.

No new cigars, prices, news, scores or queue changes. No errors. Only this log changed, so no
site build was needed.

## 2026-10-24 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 24, modulo 3 = 0), and cigar growth was on (even day).

**New cigars (1 added, target was 3):** Oliva Serie V Melanio Toro (6x52). Cigar Coop and Cigar
Aficionado launch coverage (2021) confirm it with the Ecuadorian Sumatra wrapper and Nicaraguan
binder/filler. I couldn't open the Cigar Coop page itself (blocked), so I relied on the search
summaries. Skipped: Melanio Double Toro, Churchill and Torpedo (sources disagree on whether they
belong to the regular or Maduro line), and a Maduro Figurado (too close to the Torpedo already on
file). I stopped at one rather than risk duplicates.

**Strength backfill:** Searched E.P. Carrillo Grand Prize and La Alianza Natural; no source gave
a strength for either, so both stay "Not yet sourced". The other three listed lines were not tried.

No prices, news, scores or queue changes. No errors.

## 2026-10-25 — accessories rotation + Sunday queue triage (heavier day)

Tonight was an accessories night (day 25, modulo 3 = 1). Cigar growth was off (odd day), and the
strength backfill only runs on cigars nights, so neither ran.

**Accessories:** Two items sit at 2 sources, one short of a Codex Score. I searched for a third
source for each and found nothing usable, so both stay at "insufficient data":
- Colibri Julius: Cigar Aficionado and Cigar Inspector have written reviews but no numeric score,
  so I can't turn them into a rating. No third score was added.
- The Cigar Log Book (Nathan Scott Lester): searched and found no additional ratings page.

**Queue triage:** I read all 240 queue entries. All are informational gap-notes (insufficient
sources, conflicting facts, missing founding years, unverified awards and similar). None
proposes a new brand, line, lounge, factory or accessory category, so there was nothing to approve
or reject, and I called no queue-resolve.

No prices, news, scores or releases changed. No errors. Only this log changed, so no site build
was needed.

## 2026-10-26 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 26, modulo 3 = 2). Cigar growth was on (even day).

**Lounges:** Churchill's Fine Cigars (Phoenix) has 2 ratings (Google, Yelp), one short of a Codex Score.
I searched for a third; the search found only press write-ups with no numeric rating, and the Phoenix New
Times page returned 403. Nothing was added, so it stays "insufficient data". The other single-rating
lounges were not searched tonight.

**New cigars (0 added, target was 3):** I looked at extending Rocky Patel Vintage 1990 (Gordito 4x60,
Petite Corona 4.5x44, Toro Tubos 6x50). Sources disagreed on the size list; the retailer page I opened
listed sizes that match the Vintage 1999 line (Perfecto, Short Gordo, Juniors), so it seemed to be mixing
lines. The Petite Corona, Short Gordo and Perfecto sizes are already on file under 1999, and Toro Tubos is
close to the existing Toro. Nothing could be confirmed, so I added nothing rather than risk a bad or duplicate entry.

Strength backfill is cigars-night only, so it did not run. No prices, news, scores, releases or queue
changes. No errors. Only this log changed, so no site build was needed.

## 2026-10-27 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 27, modulo 3 = 0). New-cigar growth was off tonight (odd day), so no cigars were added.

**Strength backfill (0 filled, 4 searched, all left blank):**
- Asylum "Serenity Now, Insanity Later": it is two blends in one line (mild-medium vs. full), so no single value applies.
- Bandolero Serie T (Traficantes): retailers disagree (Full vs. Medium-Full), and none tie the figure to Serie T specifically.
- Grand Prize by E.P. Carrillo: no source states a strength.
- Tabacalera La Alianza Natural: no source states a strength.
Nothing was guessed. The fifth and later lines were not searched, to keep the run lean.

No news, prices, scores, releases or queue changes tonight. No errors. Only this log changed, so no site build was needed.

## 2026-10-28 — accessories rotation + cigar growth (weekday, lean run)

Tonight was an accessories night (day 28, modulo 3 = 1), and cigar growth was on (even day).

**Accessories:** Colibri Julius (lighter) has 2 sources (Drop, Shop buyer ratings). I searched for a third. Cigar Inspector (Feb 2024) and Cigar Aficionado (2015) both reviewed it, but I found no numeric score for either (the Cigar Inspector page returned 403), so nothing was added and it stays "insufficient data". Nothing was invented.

**New cigars (2 added, target was 3):** both under Oliva Serie V Melanio.
- Churchill 7x50: confirmed by Cigar Aficionado (93 pts, Top 25 of 2018, No. 8). Rating added. Only 1 source, so no aggregate score yet.
- Double Toro 6x60: confirmed by several retailer listings (Neptune, Cigars Direct). No critic score found for the natural version (the 95 pts I saw belongs to the Maduro), so no citation added.
- Skipped: Petit Corona 4.5x46 — only 2012-era sources, not confirmed as current. Cigars International and halfwheel pages were unreachable (403/402).

No prices, news, scores, releases or queue changes. The site builds cleanly. No errors.

## 2026-10-29 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 29, modulo 3 = 2). New-cigar growth was off tonight (odd day), so no cigars were added.

**Lounges:** Churchill's Fine Cigars (Phoenix) has 2 ratings (Google, Yelp). I searched twice for a third. The only candidates were a Phoenix New Times "Best of" listing from 2008 (too old and tied to a different Tempe address) and sites showing no rating for this location. Nothing was added, so it stays "insufficient data". Nothing was invented.

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-10-30 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 30, modulo 3 = 0), and cigar growth was on (even day).

**Strength backfill (0 filled, 1 newly searched):**
- DBL Baseball Bat: no source states a strength for this specific cigar, so it stays blank.
- The other four unsourced lines (Asylum, Bandolero Serie T, Grand Prize, La Alianza Natural) were already searched on 2026-10-27 with no result, so I didn't repeat them.

**New cigars (0 added, target was 3):** I looked at Arturo Fuente Hemingway Between the Lines (4.5x54). Sources disagree on the wrapper (Cameroon vs. Connecticut broadleaf) and a couple of retailers list different sizes. It isn't safe to add without a clear source, so I skipped it. I didn't want to rush the other candidates, so nothing was added tonight. Nothing was guessed.

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-10-31 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 31, modulo 3 = 1). New-cigar growth was off tonight (odd day), so no cigars were added.

**Accessories:** I looked for more sources for the Xikar Xi1 cutter (1 source on file). The only extra ratings were retailer reviews of different colour editions (Bestcigarprices Silver, 4.5/5 from 6 ratings; Red, 1 rating) and one lone Neptune review of a Tommy Bahama edition. Those are not clearly the same product, so nothing was added and it stays "insufficient data". The Colibri Julius and The Cigar Log Book were already searched on earlier nights with no new sources, so I didn't repeat them. Nothing was invented.

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-01 — accessories rotation + weekly queue triage (Sunday)

Tonight was an accessories night (day 1, modulo 3 = 1). New-cigar growth was off tonight, so no cigars were added and the strength backfill (cigars nights only) did not run.

**Accessories:** I looked for a third source for the Lotus Brawn torch lighter (1 source on file: Cigars International 4.0/5). The only other coverage is a halfwheel review that recommends it but gives no numeric score, plus a retailer page with no customer rating. Ratings I saw for other Lotus models don't count for this one. Nothing was added, so it stays "insufficient data". Nothing was invented.

**Weekly queue triage:** I went through all 240 queue entries. None of them proposes a new brand, line, lounge, city, factory or accessory category. They are all gap-notes (thin sources, unconfirmed sizes or awards, missing founding years, missing lounge hours). Per the rules those need no decision, so I approved, rejected and resolved nothing and left them as they are.

No prices, news, scores or releases changed. No errors. Only this log changed, so no site build was needed.

## 2026-11-02 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 2, modulo 3 = 2), and cigar growth was on (even day).

**Lounges:** I looked for a third rating for Churchill's Fine Cigars in Phoenix (2 on file: Google and Yelp). The only other ratings are mall-directory listings with a single vote each, and a Phoenix New Times "Best of" award for a different (Tempe) location. None of these is a usable third source, so nothing was added and it stays "insufficient data". Nothing was invented.

**New cigars (0 added, target was 3):** I checked Oliva Serie O Maduro and the Serie V Maduro/Melanio Maduro lines. The one size not on file, a Melanio Maduro Figurado (6.5 x 52), has the same dimensions as the Melanio Maduro Torpedo already catalogued. It is almost certainly the same cigar, so I skipped it as a duplicate. I found no verifiable Serie O Maduro size that is missing. Nothing was guessed.

Strength backfill did not run (not a cigars night). No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-03 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 3, modulo 3 = 0). New-cigar growth was off tonight, so no cigars were added.

**Strength backfill:** I searched for two of the five unsourced lines: Grand Prize by E.P. Carrillo and Tabacalera La Alianza Natural. Neither search found a strength figure for that exact line. It only turned up ratings for other E.P. Carrillo lines, which don't count. Both stay "Not yet sourced" and nothing was guessed. I did not search for the other three (Asylum Serenity Now/Insanity Later, Bandolero Serie T, DBL Baseball Bat). Their entries cover several variants, so a single value would be a guess.

I did not run a news or review ingest or a price refresh tonight, so no prices, news, scores or releases changed and nothing new went to the review queue. No errors. Only this log changed, so no site build was needed.

## 2026-11-04 — accessories rotation + cigar growth (weekday, lean run)

Tonight was an accessories night (day 4, modulo 3 = 1), and cigar growth was on (even day).

**Accessories:** The Colibri Julius soft-flame lighter had 2 sources on file (Drop 4.6/5, Shop 5.0/5). I added a third: Neptune Cigar's buyer-rating average, 4.74/5 from 22 reviews, read directly from their product page. A search snippet had quoted 4.81 from 20 reviews, but the page itself says 4.74 from 22, so I used the page. With 3 sources the Julius now has a Codex Score of 95.6. It is built only from retailer buyer ratings, and is labelled as community-based.

**New cigars (0 added, target was 3):** I checked My Father and Rocky Patel lines already in the catalog. Nearly every standard size is on file, so any remaining candidate would very likely be a near-duplicate of something catalogued. I could not verify a clearly missing size in a lean run, so I skipped rather than guess.

Strength backfill did not run (not a cigars night). No prices, news, releases or queue changes. No errors.

## 2026-11-05 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 5, modulo 3 = 2). New-cigar growth was off tonight, so no cigars were added.

**Lounges:** I looked for more ratings for Iwan Ries & Co. in Chicago (1 rating on file: Yelp). The search turned up a Google figure that contradicted itself on the same page (4.9 from 619 reviews, but also "no reviews yet"), a Better Business Bureau grade (not a customer rating), and an unlabeled 9.7 score from Atly. I couldn't confirm any of these, so nothing was added. It stays "insufficient data". Nothing was invented.

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-06 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 6, modulo 3 = 0), and cigar growth was on (even day).

**Strength backfill:** Filled 1: Grand Prize by E.P. Carrillo is now "medium" (one retailer listing, Mike's Cigars, states Medium; that listing is marked discontinued, but strength is unaffected). Skipped Bandolero Serie T: retailers disagree (several say Full, others Medium-Full), so it stays "Not yet sourced". I did not search the other three (Asylum, DBL Baseball Bat, Tabacalera La Alianza Natural) since earlier nights found nothing or they cover multiple variants.

**New cigars (0 added, target was 3):** The only candidate I looked at was Arturo Fuente Hemingway Between the Lines. Retailers disagree on its size (4.5 x 54 vs 4.25 x 46), and the 4.5 x 54 reading is within one ring gauge of the Best Seller (4.5 x 55) already catalogued, so I skipped it as an unverifiable and likely near-duplicate. Nothing was guessed.

No prices, news, scores, releases or queue changes. No errors.

## 2026-11-07 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 7, modulo 3 = 1). New-cigar growth was off tonight, so no cigars were added.

**Accessories:** I looked for a third source for The Cigar Log Book (2 on file: Amazon, Goodreads). The search returned only other, differently named cigar journals, and nothing for this title and author. I added nothing, so it stays "insufficient data". Nothing was invented.

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-08 — lounges rotation + cigar growth + Sunday triage (heavier run)

Tonight was a lounges night (day 8, modulo 3 = 2), and cigar growth was on.

**Lounges:** Churchill's Fine Cigars in Phoenix has 2 ratings on file (Google, Yelp). I looked for a third. The only extra figures were a Foursquare 8.6/10 from about 5 tips, and aggregator pages mixing different Churchill's locations. I couldn't tie any of them cleanly to this shop, so I added nothing. It stays "insufficient data".

**New cigars (7 added, target was 6):**
- Joya de Nicaragua Silver: the line was already catalogued with no sizes. I added all four: Ultra 6.25x46, Toro 6x52, Corona 5.25x42, Robusto 5x50. The sizes, wrapper, binder and filler all come from Cigar Aficionado's launch article, and the maker's "medium- to full-bodied" description matches the line's strength.
- Joya de Nicaragua Antaño CT: added Robusto 5x52, Belicoso 6x54, Corona Gorda 5.25x46 (launch coverage and retailer listings agree on these). The existing Toro (6x50) was already on file. The old queue note guessed the Robusto at 5x50. Sources say 5x52, so I used that.
- No flavor notes were found, so summaries are plain, blend-based, and say a Codex Score isn't available yet. None of these has a critic citation yet, so all show "insufficient data".
- Nothing was skipped as a duplicate. The only existing sizes in these lines were checked first.

**Weekly queue triage:** I went through the whole queue. No item proposes a genuinely new brand, line, lounge, city, factory or accessory category. The unresolved items are all gap-notes (missing founding years, unverified awards or sizes, source conflicts). Per the rules those need no decision, so I resolved nothing. The Shelly's Back Room gap (hours and walk-in/membership status) is still open.

**Strength backfill:** Not a cigars night, so I skipped it.

No prices, news, scores or releases changed. No errors. The site build passed.

## 2026-11-09 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 9, modulo 3 = 0). New-cigar growth was off tonight, so no cigars were added.

**Strength backfill:** I searched for three of the five lines on the list and filled none of them.
- Bandolero Serie T (Traficantes): retailers disagree. Some say full, some medium-full, and one says medium. Left blank.
- DBL Baseball Bat: the only source I found describes a limited-edition version, not the standard one. Left blank.
- E.P. Carrillo La Alianza Natural: the only source covers one size, not the whole line. Left blank.
- Asylum "Serenity Now, Insanity Later" and La Alianza Rosado: not searched, to keep the run lean.

Nothing was guessed. No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-10 — accessories rotation + cigar growth (weekday, lean run)

Tonight was an accessories night (day 10, modulo 3 = 1), and cigar growth was on (even day).

**Accessories:** I looked for a third source for "The Cigar Log Book" (it has Amazon and Goodreads ratings). A search found no reviews or other ratings tied to this book, so nothing was added. It stays "insufficient data". No prices or new accessories.

**New cigars (3 added):** a new line, Hoyo de Monterrey Excalibur Black (2021), under the existing Hoyo de Monterrey brand. Sizes: Robusto 5x50, Toro 6x52, No. 1 7.25x54. The sizes, wrapper (Connecticut Broadleaf), binder (Ecuador Sumatra) and fillers (Honduras, Nicaragua) come from Cigar Aficionado's launch article, and retailer listings agree on the sizes. I set strength to medium-full. The article says "medium body" but also "fuller-bodied" and stronger than the regular Excalibur, so that is a judgment call. No flavor notes were found, so the summaries are plain and blend-based. No critic citations yet. Nothing skipped as a duplicate; the existing Excalibur line's sizes (No. II, No. III) don't overlap.

No news, scores, releases or queue changes. No errors.

## 2026-11-11 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 11, modulo 3 = 2). New-cigar growth was off tonight, so no cigars were added.

**Lounge ratings:** I looked for a third rating for the two lounges closest to the 3-source minimum.
- Churchill's Fine Cigars (Phoenix): the searches found no TripAdvisor rating. The other listings were third-party sites that disagree with each other, or they were for a different branch. Nothing added.
- Iwan Ries & Co. (Chicago): it has one rating on file. The new figures came from aggregator sites that contradict themselves (one page shows 619 Google reviews and also "no reviews yet"), and one was last updated in 2022. Nothing added.

Nothing was guessed. They stay "insufficient data". No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-12 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 12, modulo 3 = 0), and cigar growth was on (even day).

**New cigars (3 added):** a new line, Perdomo Lot 23 Connecticut, under the existing Perdomo brand. Sizes: Robusto 5x50, Toro 6x50, Churchill 7x50. The wrapper (Ecuadorian Connecticut), binder and filler (Cuban-seed Nicaraguan), strength (mild to medium) and the cedar/honey/creamy notes all come from Perdomo's own Lot 23 page. Not added: Gordito 4.5x60 and Belicoso 6x54, to keep the run small. No critic citations yet, so they show "insufficient data". The existing Lot 23 Maduro line only has a Robusto and doesn't overlap. Only 1 line / 3 sizes were added (the target was 3).

**Strength backfill:** I searched only for La Alianza Rosado (E.P. Carrillo). The only strength found was Cigar Aficionado's "medium-full" for a single size (Churchill Extra), not the whole line. Left blank. The other four lines were not searched, to keep the run lean.

No prices, news, scores, releases or queue changes. No errors.

## 2026-11-13 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 13, modulo 3 = 1). New-cigar growth was off tonight, so no cigars were added.

**Accessories:** The only unscored accessory sitting at 2 sources is "The Cigar Log Book" (Amazon, Goodreads). I searched for a third source on the 10th and found none, so I did not repeat it. Every other unscored accessory has 1 or 0 sources, too far from the 3-source minimum to close in a lean run. Nothing added, nothing guessed. They stay "insufficient data".

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-14 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 14, modulo 3 = 2), and cigar growth was on (even day).

**New cigars (2 added):** two new sizes of the existing Oliva Serie G line: Torpedo (6.5x52) and Figurado (6.5x60). Sizes, Cameroon wrapper, Nicaraguan filler, medium strength and cedar/coffee notes come from Famous Smoke's Serie G page (it lists no binder). Skipped as a likely duplicate: Double Robusto 5x54 (too close to the existing Belicoso 5x52). Skipped as not needed: Cigarillo and Tubos. The target was 3, but I stopped at 2 rather than add a risky near-duplicate. No critic citations, so they show "insufficient data".

**Lounges:** No new ratings searched. The two lounges nearest the 3-source minimum were already checked on 2026-11-11 with nothing usable found, so I didn't repeat it. No prices, news, scores, releases or queue changes. No errors.

## 2026-11-15 — cigars rotation + weekly queue triage (Sunday)

Tonight was a cigars night (day 15, modulo 3 = 0). New-cigar growth was off tonight, so no cigars were added.

**Strength backfill:** I searched two lines and filled none. E.P. Carrillo La Alianza Natural: no source gave a strength for the line, so it stays blank. Asylum "Serenity Now, Insanity Later": it is two blends in one box (a mild-medium one and a full one), so no single value is honest. Left blank. The other three unsourced lines (Bandolero Serie T, DBL Baseball Bat, La Alianza Rosado) were not searched; Rosado was already checked on 11-12 with nothing usable.

**Weekly queue triage:** I read all 240 open queue entries. None proposes a brand-new brand, line, lounge, city, factory or accessory category. They are all gap notes (not enough sources, unverified sizes or awards, missing founding years, and so on). Per the rules, these need no decision, so nothing was approved, rejected or resolved, and nothing is waiting on you from this triage.

No prices, news, scores, releases or database changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-16 — accessories rotation + cigar growth (weekday, lean run)

Tonight was an accessories night (day 16, modulo 3 = 1), and cigar growth was on (even day).

**New cigars (2 added):** two new sizes of the existing Perdomo Lot 23 Maduro line: Toro (6x50) and Churchill (7x50). Sizes, Nicaraguan maduro wrapper and Cuban-seed Nicaraguan binder/filler come from Perdomo's own site (retailers conflicted on the Churchill wrapper, so I used the maker's description). No flavor notes were found that I trusted, so tasting notes are blank and the summaries stick to the blend facts. No critic citations, so both show "insufficient data". The target was 3; I stopped at 2 rather than add a doubtful one (Oliva Serie G Maduro is already covered and its sources conflict on wrapper/binder, so I skipped it).

**Accessories:** Nothing new searched. The only accessory near the 3-source minimum was already checked on 11-10 with nothing found, so I did not repeat it.

No prices, news, scores, releases or queue changes. No errors.

## 2026-11-17 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 17, modulo 3 = 2). Cigar growth was off tonight, so no cigars were added.

**Lounges:** I searched once more for a third rating for Churchill's Fine Cigars (Phoenix), which has 2 on file (Google, Yelp). I found no TripAdvisor listing. The other figures were aggregator sites (Atly, CigarFinder), which only repeat the Google number or mix up locations. Nothing was added, so it stays "insufficient data". Nothing was invented.

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-18 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 18, modulo 3 = 0), and cigar growth was on (even day).

**New cigars (2 added):** two new sizes of the existing Aging Room Quattro Connecticut line: Espressivo (5x50 robusto) and Concerto (7x50 churchill). Sizes and the Ecuadorian Connecticut wrapper over Dominican binder and filler come from Neptune Cigar and Cigar Aficionado listings. Skipped: Maestro torpedo (no dimensions found). The target was 3; I stopped at 2 rather than guess. No flavor notes were found, so tasting notes are blank. No critic citations were added, so both show "insufficient data". No unlinked release entries matched.

**Strength backfill:** I searched one line, Bandolero Serie T (Traficantes). Retailers conflict (some say Full, others Medium-Full), so I left it blank. The other four lines were not searched.

No prices, news, scores or queue changes. No errors.

## 2026-11-19 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 19, modulo 3 = 1). Cigar growth was off tonight, so no cigars were added.

**Accessories:** The Cigar Log Book (the only one at 2 sources) was already checked with nothing found, so I skipped it. I searched once for a third source for the Quality Importers Capri Glasstop Humidor (it has 1). I found only retailer listings and a few unverifiable customer snippets, with no rating I could cite. Nothing was added, so it stays "insufficient data". Nothing was invented.

No prices, news, scores, releases or queue changes. No errors. Only this log changed, so no site build was needed.

## 2026-11-20 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 20, modulo 3 = 2), and cigar growth was on (even day).

**Lounges:** The only lounge at 2 sources (Churchill's Fine Cigars, Phoenix) has been searched on 11-11, 11-14 and 11-17 with no usable third rating, so I did not repeat it. No ratings added.

**New cigars (3 added):** three new sizes of the existing Camacho Ecuador line: Toro (6x50), Churchill (7x48) and Gordo (6x60). Sizes and blend (Ecuadorian Habano wrapper, Brazilian Mata Fina binder, Honduran/Dominican filler) agree across Cigars International, Cigar Aficionado and a halfwheel launch post. Skipped: the Figurado (listed in a 2014 launch post but absent from current retailers, so I couldn't confirm it still exists), and Rocky Patel Conviction (only ever one size). No flavor notes found, so tasting notes are blank; no critic citations added, so all show "insufficient data". No unlinked release entries matched.

No prices, news, queue changes or errors. Site build passed.

## 2026-11-21 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 21, modulo 3 = 0). Cigar growth was off tonight, so no cigars were added.

**Strength backfill:** Filled two lines from one Cigar Aficionado rating each: E.P. Carrillo Tabacalera La Alianza Natural (Sabrosos Toro) and La Alianza Rosado (Churchill Extra), both Medium-Full. Each is a single-size rating, so treat them as lighter evidence. Skipped: DBL Baseball Bat (only a limited edition has a stated strength, and the wrapper variants differ). Asylum and Bandolero were not searched; Bandolero's sources conflicted on 11-18.

No prices, news, scores, releases or queue changes. No errors. Only the database and this log changed.

## 2026-11-22 — accessories rotation + cigar growth + Sunday triage (heavier run)

Tonight was an accessories night (day 22, modulo 3 = 1), and cigar growth was on (even day).

**Accessories:** Every unscored accessory has 0 or 1 sources (the two at 2 were already searched with nothing found), too far from the 3-source minimum to close tonight. I added nothing and invented nothing.

**New cigars (5 added, target was 6):** Macanudo Cru Royale Gigante (6x60); Perdomo Lot 23 Maduro Gordito (4.5x60) and Belicoso (6x54); Rocky Patel Vintage 1990 Petit Corona (4.5x44) and Juniors (4x38). Sizes come from retailer, manufacturer and Cigar Aficionado listings. The Belicoso size rests mainly on Perdomo's own site, so treat it as lighter evidence. No flavor notes found, so tasting notes are blank; no critic citations added, so all show "insufficient data". Skipped: Perdomo Lot 23 Maduro Robusto at 5.5x52 (one retailer's listing, a near-duplicate of the existing 5x50); Oliva Serie V Melanio Torpedo (near-duplicate of the existing Figurado 6.5x52); Rocky Patel Vintage 1990 Perfecto and Gordo (single source or no dimensions); Crowned Heads Jericho Hill Toro and Double Corona (no dimensions found). No unlinked release entries matched.

**Weekly queue triage:** I read the open queue. Every undecided entry is a gap note (thin sources, unverified sizes or awards, missing founding years). None proposes a new brand, line, lounge, city, factory or accessory category, so nothing was approved, rejected or resolved, and nothing is waiting on you.

Strength backfill is not part of an accessories night, so it was skipped. No prices, news, scores or errors. Site build passed.

## 2026-11-23 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 23, modulo 3 = 2). Cigar growth was off tonight, so no cigars were added.

**Lounges:** I searched once for ratings on Excalibur Cigar & Scotch Lounge (San Diego). Search results showed a Yelp figure (4.5 from 211 reviews) on a MapQuest page, a Google figure (4.7 from 335 reviews) on CigarFinder, and a 9.3 score on Atly. All three are third-party copies, not the platforms' own pages, and none has a date I could confirm. I did not add them as ratings because I couldn't verify them at the source. No ratings were added tonight. Next time, open Yelp and Google directly for this lounge before recording anything.

No prices, news, scores, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-11-24 — cigars rotation + cigar growth (weekday, lean run)

Tonight was a cigars night (day 24, modulo 3 = 0), and cigar growth was on (even day).

**Strength backfill:** Filled none. Garofalo La Famiglia: the three wrappers (Connecticut, Maduro, Sun Grown) differ in strength and the Sun Grown has no rating, so I can't give one value for the whole line. Gispert: retailers split between mild-medium and medium, and the Maduro variants are fuller, so I left it blank. Asylum, Bandolero and DBL were not re-searched (all conflicted on earlier nights).

**New cigars (2 added, target was 3):** Davidoff Nicaragua Diadema (6.5x50, from Cigar Aficionado and several retailers) and Montecristo White Series Rothschilde (5x52, from retailer listings; sources disagree on calling it Rothschilde or Robusto, so treat it as lighter evidence). No flavor notes found, so tasting notes are blank; no critic citations, so both show "insufficient data". Skipped as near-duplicates of sizes already on file: Arturo Fuente Hemingway Between the Lines (4.5x54, vs Best Seller 4.5x55), Alec Bradley Prensado Gran Toro (6x54, vs Torpedo 6.125x52), Montecristo White Series No. 2 Belicoso (6.125x52, vs Toro 6x54). No unlinked release entries matched.

No prices, news, scores, queue changes or errors.

## 2026-11-25 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 25, modulo 3 = 1). Cigar growth was off tonight, so no cigars were added.

**Accessories:** I did one search for the Case Elegance Renzo Glass Top Humidor, which has 3 sources on file but no score yet. The results were retailer listings and affiliate-style "best of" roundups. I found nothing independent and dated that I could cite, and one roundup quoted a "90-day test" I couldn't verify. I added no reviews, prices or scores. The other accessories are still at 0–2 sources.

No news, prices, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-11-26 — lounges rotation + cigar growth (weekday, lean run)

Tonight was a lounges night (day 26, modulo 3 = 2), and cigar growth was on (even day).

**Lounges:** No new ratings were added. Last night's note said to check Yelp and Google directly for Excalibur, and I spent my search effort on cigar growth instead, so lounges are unchanged.

**New cigars (1 added, target was 3):** Padrón 1964 Anniversary Natural Imperial (6x54, all-Nicaraguan, boxes of 25), confirmed by several retailers and Cigar Aficionado's database. The line only had the 5.5x50 Exclusivo before. No tasting notes added (none found for the Natural specifically). I did not add a critic citation: Cigar Aficionado's entries disagree (91, 92, 93 points) and I could not tell which review is the right one, so it shows "insufficient data". The summary notes that sources disagree on strength. I stopped at one because the catalog's popular lines are already well covered and finding more safe, non-duplicate candidates was taking too long for a lean run. Padrón 3000 Natural was already on file (skipped). No unlinked release entries matched.

Strength backfill was not attempted (the 5 remaining lines all had conflicting sources on earlier nights). No prices, news, scores, queue changes or errors.

## 2026-11-27 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 27, modulo 3 = 0). Cigar growth was off tonight, so no cigars were added.

**News/releases:** One news brief (HVC 500 Years Lancero, sixth Only Legends release) and two calendar entries: HVC 500 Years Lancero and My Father Le Bijou 1922 Connecticut (both November 2026, per halfwheel search results). NEEDS-ATTENTION: halfwheel blocked my page fetch (403), so I could not open the My Father article. Its source link points to halfwheel's Nov 9 listing page, not the exact article, and its announced date (Nov 1) is approximate. Please check it, or let me correct it later. The update tool can't change a source link.

**Strength backfill:** Skipped. All 5 remaining lines had conflicting sources on earlier nights.

No price refresh tonight (kept lean), no score changes, no queue changes, no errors.

## 2026-11-28 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 28, modulo 3 = 1). Cigar growth was on (even day), but I did not attempt it tonight.

**Accessories:** Only one accessory (The Cigar Log Book) sits at 2 sources. I ran one search for a cutter review as a possible third-source lead. It found nothing specific or citable for that item. I added no reviews, prices or scores.

**Skipped:** Cigar growth (0 of 3 added) and strength backfill. Earlier nights found the remaining catalog candidates hard to verify without risking duplicates, and the remaining unsourced-strength lines all had conflicting sources. I chose to add nothing rather than guess.

No news, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-11-29 — lounges rotation + weekly triage (Sunday)

Tonight was a lounges night (day 29, modulo 3 = 2). Cigar growth was off tonight, so no cigars were added. The strength backfill only runs on cigars nights, so I skipped it.

**Lounges:** Last time I noted I should check Yelp directly for Excalibur Cigar & Scotch Lounge (San Diego). Yelp refused the request (403 blocked), so I could not verify any rating at the source. I added no ratings and invented nothing. It stays "insufficient data". Also, `find-lounge` crashed when I gave it a name, so it may need a different input format. I did not dig into it.

**Weekly queue triage:** I read all 240 open queue entries. 51 are not plain "insufficient sources" notes. I checked those and they are all gap notes (unverified sizes or awards, missing founding years, possible discontinued items). None proposes a new brand, line, lounge, city, factory or accessory category. Nothing was approved, rejected or resolved, and nothing is waiting on you from this triage.

No prices, news, scores, releases or queue changes. Only this log changed, so I did not run a site build.

## 2026-11-30 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 30, modulo 3 = 0). Cigar growth was on (even day), but I did not attempt it tonight. Earlier nights found remaining candidates hard to verify without risking near-duplicates, and I chose to add nothing rather than guess.

**Releases:** One new calendar entry: Queen of the West Noir (second blend, the brand's first maduro and first box-pressed release), per a halfwheel search result dated Nov 16. The source link points to halfwheel's Nov 16 listing page, not the exact article, and no shipping month was stated, so I left the month blank. I wrote no news brief.

**Strength backfill:** Skipped. The 5 lines still unsourced had conflicting or missing sources on earlier nights, and I did not re-search them.

No price refresh, score changes, queue changes or errors.

## 2026-12-01 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 1, modulo 3 = 1). Cigar growth was off tonight, and the strength backfill only runs on cigars nights, so I skipped both.

**Accessories:** I ran one search for a third-source lead on the Xikar Crystal Gel Humidifier Jar (4 oz). It turned up only retailer listings and customer reviews, with no independent review. The one usable figure is a Neptune Cigar retailer average (4.53 from 107 reviews), but that is a single source and the listing may not be the exact same product. I added no reviews, prices or scores, because it can't reach the 3-source minimum and I won't guess.

No news, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-02 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 2, modulo 3 = 2). Cigar growth was on (even day), but I did not attempt it tonight. The catalog already has many sizes for the big brands I checked (Oliva, My Father, Arturo Fuente), so a new size is likely to be a near-duplicate. I added nothing rather than risk it. The strength backfill only runs on cigars nights, so I skipped it.

**Lounges:** Churchill's Fine Cigars (Phoenix) has 2 ratings (Google, Yelp) and needs a third to show a Codex Score. A search found only a Foursquare listing (8.6/10 from a handful of tips) and no TripAdvisor page. I couldn't open the Foursquare page to confirm the figure, and it is a very thin sample. I added no rating and invented nothing. It stays "insufficient data".

No prices, news, scores, releases, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-03 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 3, modulo 3 = 0). Cigar growth was off tonight (odd day), so I added no new cigars.

**Strength backfill:** I checked two lines and filled none, because sources disagree and I won't guess.
- Garofalo La Famiglia: reviewers say Connecticut is mild-to-medium and Maduro is medium to medium-full. Sun Grown has no rating, and the line covers all three wrappers.
- Bandolero Serie T: retailers split between Full, Medium-Full and Medium.
Asylum, DBL and Gispert were not attempted. Asylum and DBL are multi-variant lines, and Gispert has no wrapper sourced.

No prices, news, scores, releases, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-04 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 4, modulo 3 = 1). Cigar growth was on (even day), but I did not attempt it. Earlier nights found remaining candidates hard to verify without risking near-duplicates, so I added nothing rather than guess. The strength backfill only runs on cigars nights, so I skipped it.

**Accessories:** I did no new research tonight. The Xikar Crystal Gel Humidifier Jar still has only one usable source, so it stays "insufficient data". I added no reviews, prices or scores.

No news, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-05 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 5, modulo 3 = 2). Cigar growth was off tonight, so I added no new cigars. The strength backfill only runs on cigars nights, so I skipped it.

**Lounges:** Churchill's Fine Cigars (Phoenix) is the only lounge with 2 ratings (Google 4.7, Yelp 4.5). I searched again for a third source and found no TripAdvisor page. The other hits were directory listings and an old Phoenix New Times award, which don't count as an independent rating. I added no rating and invented nothing. It stays "insufficient data".

No prices, news, scores, releases, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-06 — cigars rotation (Sunday, heavier run)

Tonight was a cigars night (day 6, modulo 3 = 0), and cigar growth was on.

**New cigars added (2 of the 6 targeted):**
- Padrón Dámaso No. 32 (5.25x52). It is confirmed on Padrón's own site, halfwheel and several retailers. It is a Cigar Aficionado 89 (Oct 2025), but that is one source, so it shows "insufficient data".
- Ashton Heritage Puro Sol Double Corona (7x52). It is confirmed by many retailers. It is a Cigar Aficionado 89 (Aug 2008), also one source. Retailers disagree on the wrapper (Ecuadorian Habano vs Cameroon). I left the line's wrapper as it was.
- Both sizes sit close to an existing size in their lines. I added them because they are separate, officially named SKUs.

**Skipped:**
- Four Kicks Piramide: discontinued, and only an old retailer page lists it.
- Joya Silver: all four sizes were already catalogued.
- I stopped at 2 rather than rush the rest, since other queued leads had no live sources.

**Strength backfill:** I filled none. All 5 lines on the list are the same multi-variant or unsourced ones that conflicted on 3 Dec.

**Queue triage:** I scanned the queue (about 240 items). There were no new-brand, new-line, new-lounge or new-factory proposals needing a decision. The rest are informational gaps, which I left alone.

No price, news or release changes. No errors.

## 2026-12-07 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 7, modulo 3 = 1). Cigar growth was off tonight, and the strength backfill only runs on cigars nights, so I skipped both.

**Accessories:** I searched for a second source on the TISFA Acrylic Desktop Cigar Humidor (it has 2 so far: Plush Cigars and Amazon). The only hits were a Swiss Cuban Cigars blog pick, auto-generated review-aggregator pages and a Fakespot summary. None gives a clear, independent, dated score I could cite honestly. I added no reviews, prices or scores, so it stays "insufficient data".

No news, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-08 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 8, modulo 3 = 2). Cigar growth was on tonight. The strength backfill only runs on cigars nights, so I skipped it.

**Lounges:** I looked for a third rating for Holt's Cigar Company (Philadelphia), which has 1. I found Foursquare (8.7/10, 95 ratings) and an unclaimed Birdeye page, but no TripAdvisor page. Birdeye doesn't say which location it covers. I added no rating, so it stays "insufficient data".

**New cigar added (1 of the 3 targeted):**
- Oliva Serie V Melanio Petit Corona (4.5x46). It is confirmed by halfwheel's launch coverage, JR Cigars, Cigars International and others. It is a Cigar Aficionado 89, but I couldn't confirm the date, so I added no critic citation. It shows "insufficient data". It is well away from every existing Melanio size.

**Skipped:** The Melanio yearly limited editions and the Desocio are either already in the catalog or too thinly sourced. I stopped at 1 rather than rush.

No prices, news, queue changes or errors.

## 2026-12-09 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 9, modulo 3 = 0). Cigar growth was off tonight, so I added no new cigars.

**Strength backfill:** I filled none. I checked two lines and left both unsourced:
- Bandolero Serie T (Traficantes): retailers disagree (some say full, others medium-full), and it varies by size.
- Gispert: sources range from mild-medium to medium, and the Intenso variant is stronger. That is too mixed to call.
- Asylum, DBL Baseball Bat and Garofalo La Famiglia: not checked, because they are multi-variant lines that conflicted before.

I did not run price refreshes or news ingestion tonight, to keep the run lean. No queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-10 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 10, modulo 3 = 1). Cigar growth was on tonight.

**Accessories:** I added no reviews, prices or scores. I didn't research new sources for the thinly-sourced items, so they all stay "insufficient data".

**Cigar growth (0 of the 3 targeted):** I checked My Father's lines already in the catalog, Le Bijou 1922 and The Judge. One search for Le Bijou returned only unrelated results. A second search for The Judge turned up no size that isn't already catalogued. Every size I found was already on file or only appeared in other My Father lines. I added nothing rather than risk a near-duplicate.

No prices, news, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-11 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 11, modulo 3 = 2). Cigar growth was off tonight, so I added no new cigars.

**Lounges:** Churchill's Fine Cigars (Phoenix) is the only lounge with 2 ratings (Google, Yelp). I looked for a third and found no TripAdvisor page. The only other hits were MapQuest and Phoenix New Times, which are not clean independent rating aggregates. I added no rating, so it stays "insufficient data".

No prices, news, queue changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-12 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 12, modulo 3 = 0). Cigar growth was on tonight.

**Cigar growth (1 of the 3 targeted):** I added Oliva Connecticut Reserve Lonsdale (6.5 x 44). Retailers (JR Cigar, Cigar Aficionado, Cigar Place) confirm the size. It is far enough from every size already on file that it isn't a near-duplicate. A few retailers list it at 6.25", so I noted that in its summary. I didn't find a critic score for it, so it shows "insufficient data".
- Skipped: Oliva Connecticut Reserve Petite Corona. The only source I found lists it at 4 x 38, and I couldn't cross-check that.
- Skipped: Oliva Serie G Maduro Toro. Sources conflict on the binder and no source confirmed its exact specs.
- Cigars International and Famous Smoke refused my page requests (403/406), so I relied on search results from other retailers.

**Strength backfill:** I filled none. The five unsourced lines (Asylum, Bandolero, DBL, Garofalo, Gispert) are multi-variant lines whose sources conflicted on earlier nights, so I didn't re-check them.

I did not run price refreshes or news ingestion tonight, to keep the run lean. No queue changes or errors.

## 2026-12-13 — accessories rotation (Sunday run)

Tonight was an accessories night (day 13, modulo 3 = 1). Cigar growth was off tonight, so I added no new cigars and ran no strength backfill (that only runs on cigars nights).

**Accessories:** The Cigar Log Book (Amazon and Goodreads) is the closest to the 3-source minimum, with 2 sources. One search for a third found no listing or rating, so I added nothing. It and the other thin accessories stay "insufficient data".

**Weekly queue triage:** I checked all 240 queued items. None proposes a new brand, line, lounge, city, factory or accessory category. They are all gap-notes on things already in the catalog (thin sources, unverified sizes or awards, conflicting facts, missing founding years). Those need no decision, so I approved, rejected and added nothing, and the owner has nothing to decide from this pass.

No prices, news, score changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-14 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 14, modulo 3 = 2). Cigar growth was on tonight.

**Cigar growth (1 of the 3 targeted):** I added Liga Privada T52 Robusto (5 x 54, Drew Estate). Drew Estate's own page, Neptune and Cigar Aficionado all confirm the size, and it is far from the T52 sizes already on file (Toro 6 x 52, Flying Pig). No flavor description or critic score found, so the summary covers the blend only and it shows "insufficient data".
- Skipped: more Oliva Connecticut Reserve sizes. Every confirmed size is already catalogued; the only others I know of were skipped on earlier nights.
- I stopped at one to keep the run lean.

**Lounges:** I did not search for new ratings tonight. The 12-11 search for a third Churchill's Fine Cigars rating found nothing, and I did not repeat it. No lounge changes.

No prices, news, queue changes or errors. The site build passed.

## 2026-12-15 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 15, modulo 3 = 0). Cigar growth was off tonight, so I added no new cigars.

**Strength backfill:** I filled none. I ran one search for Gispert. Retailers and reviewers say mild-to-medium or medium, and the Maduro and Intenso variants read fuller, so the sources conflict and I left it unsourced. Asylum, Bandolero, DBL and Garofalo are multi-variant lines that conflicted on earlier nights, so I skipped them.

I did not run price refreshes or news ingestion tonight, to keep the run lean. No queue changes, score changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-16 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 16, modulo 3 = 1). Cigar growth was on tonight.

**Accessories:** I searched for a second rating for the Lotus Brawn table lighter (it has 1 source). I found only a retailer listing and a comparison article that gave no score for it, so I added nothing. All thin accessories stay "insufficient data".

**Cigar growth (0 of the 3 targeted):** I looked at My Father Flor de las Antillas for a missing size. Sources disagree on the Toro (6 x 52 or 6.5 x 52). The other sizes found are either already on file or are retailer or club exclusives (Benelux Robusto Grande, TAA Lancero). That isn't a clean, verifiable candidate, so I added nothing rather than risk a duplicate or a wrong spec.

No prices, news, queue changes, score changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-17 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 17, modulo 3 = 2). Cigar growth was off tonight, so I added no new cigars.

**Lounges:** Churchill's Fine Cigars (Phoenix) is still the only lounge with 2 ratings. I checked it on 12-11 and found no clean third source. Every other lounge has only 1 rating. I did not repeat those searches, so no lounge changes. All of them stay "insufficient data".

No prices, news, queue changes, score changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-18 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 18, modulo 3 = 0). Cigar growth was on tonight.

**Cigar growth (1 of the 3 targeted):** I added Liga Privada T52 Belicoso (6 x 52, Drew Estate). Drew Estate's own page, Cigar Aficionado, Neptune and J&R all confirm the size and blend. It is a new size on the T52 line (Toro, Robusto and Flying Pig were already on file). Retailers disagree on the wrapper wording (sun-grown or not), so I used only the Drew Estate blend description. Cigar Aficionado says medium-full, some retailers say full. No flavor notes or critic score were catalogued, so it shows "insufficient data". I stopped at one to keep the run lean.

**Strength backfill:** I filled none. The 5 remaining lines (Asylum, Bandolero, DBL, Garofalo, Gispert) are multi-variant lines whose sources conflicted on earlier nights, so I skipped them rather than search again.

No prices, news, queue changes, score changes or errors. The site build passed.

## 2026-12-19 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 19, modulo 3 = 1). Cigar growth was off tonight, so I added no new cigars.

**Accessories:** The Cigar Log Book is still the only item with 2 sources. I did one more search for a third rating and found no listing or score for it, only other cigar journals. I added nothing. All thin accessories stay "insufficient data".

No prices, news, queue changes, score changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-20 — lounges rotation (Sunday, heavier run)

Tonight was a lounges night (day 20, modulo 3 = 2). Cigar growth was on tonight.

**Lounges:** I searched for a third rating for Casa de Montecristo in Boca Raton. I found Yelp and Google figures, but no TripAdvisor page, and the Yelp listing's address may be out of date. I added nothing, so it stays "insufficient data".

**Cigar growth (3 of the 6 targeted):** I added three sizes to Drew Estate Undercrown Maduro: Robusto (5 x 54), Gordito (6 x 60) and Corona Viva (5 5/8 x 46). Drew Estate's own product page lists all three, and none was on file. Gran Toro and Corona Doble were already catalogued, and no existing size is close in dimensions. Retailers disagree on the Robusto (5 x 52 or 5 x 54), so I used the Drew Estate figure. The summaries use only the blend and flavor description on the official page. No critic scores were catalogued, so all three show "insufficient data". I stopped at three to keep the run lean.

**Queue triage:** The queue has no new-entity proposals. Every open item is an informational gap note, so I resolved nothing.

**Strength backfill:** I filled none. The 5 remaining lines (Asylum, Bandolero, DBL, Garofalo, Gispert) are multi-variant lines whose sources conflicted on earlier nights, so I skipped them.

No prices, news, score changes or errors. The site build passed.

## 2026-12-21 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 21, modulo 3 = 0). Cigar growth was off tonight, so I added no new cigars.

**News/releases:** I ran one search for new releases. The only December 2026 item was the Villiger de Nicaragua Edición Limitada 2026, with a U.S. launch reported for December. I found no exact date or primary-source page I could open, so I added no release or news entry.

**Strength backfill:** I filled none. The 5 remaining lines (Asylum, Bandolero, DBL, Garofalo, Gispert) are multi-variant lines whose sources conflicted on earlier nights, so I skipped them.

No prices, queue changes, score changes or errors. Only this log changed, so I did not run a site build.

## 2026-12-22 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 22, modulo 3 = 1). Cigar growth was on tonight.

**Cigar growth (3 of 3):** I added three sizes to Drew Estate Undercrown Shade: Robusto (5 x 54), Gordito (6 x 60) and Corona Doble (7 x 54). All are listed on Drew Estate's own page. I skipped Gran Toro (6 x 52) because it matches the "Toro" already on file, and left Corona Viva and Coronets for another night. No critic scores were catalogued, so all three show "insufficient data".

**News and calendar:** I added one brief and one calendar entry for the Vegueros 30th Anniversary cigar (Cigar Aficionado). I also saw a Lure "Last Cast III" item, but the page was blocked (403), so I left it out.

**Accessories:** I searched again for a third rating for The Cigar Log Book and found none. Nothing added.

**Prices:** I checked four JR Cigars listings (Padrón 1926 No. 35 Maduro, My Father Flor de las Antillas Toro, Montecristo White Toro, Rocky Patel Vintage 1990 Toro). All four show the same box price as the July check, and I recorded each as a new history point. I did only four of the usual 30 to keep the run lean.

**Other:** No score changes, queue changes or strength backfill (that runs on cigar nights). The site build passed.

## 2026-12-23 — lounges rotation (weekday, lean run)

Tonight was a lounges night (day 23, modulo 3 = 2). Cigar growth was off, so I added no new cigars. Strength backfill only runs on cigar nights.

**News and calendar:** I added one news brief and one calendar entry for J.C. Newman's The American Speaker Cannon (Cigar Dojo, released December 22). Cigar Coop pages were blocked (403), so I left out the Lure "Last Cast III" item I saw there.

**Prices:** I recorded three JR Cigars box prices (Romeo y Julieta Reserva Real Toro, Liga Privada T52 Toro, Montecristo Epic Toro), all unchanged since July. I skipped My Father Le Bijou 1922 Toro because JR shows it as sold out. I did a few checks instead of 30 to keep the run lean.

**Lounges:** I looked for more ratings for Iwan Ries (Chicago) and King Corona (Tampa), which have one each. Search results showed Foursquare figures for both and a Google figure for Iwan Ries, but I couldn't open those pages to confirm them (login wall or 403). I found no TripAdvisor listing for either. I added nothing, so both stay "insufficient data".

No score changes, queue changes or errors. The site build passed.

## 2026-12-24 — cigars rotation (weekday, lean run)

Tonight was a cigars night (day 24, modulo 3 = 0). Cigar growth was on tonight.

**Cigar growth (3 of 3):** I added three sizes to Drew Estate Liga Privada T52: Corona Doble (7 x 54), Corona Viva (6 x 46) and Coronets (4 x 32). All are listed on Drew Estate's own T52 page, and none was close in size to one already on file. No critic scores were catalogued, so all three show "insufficient data".

**Prices:** I recorded three JR Cigars box prices (Romeo y Julieta 1875 Bully $177.99, AJ Fernandez San Lotano Requiem Toro $174.99, Undercrown Maduro Toro $225.99), all unchanged since July. I skipped My Father No. 1 Robusto because JR shows it as sold out. I did a few checks instead of 30 to keep the run lean.

**News and calendar:** I added one news brief and one calendar entry for the Davidoff Year of the Sheep Limited Edition 2027 (Cigar Aficionado, published November 18, so about five weeks old but not yet on the site). The halfwheel weekly news page was blocked (403), and I could not confirm the other December releases I saw in search summaries, so I left them out.

**Other:** No new critic reviews were added, so no scores changed. Strength backfill: I filled none. The 5 remaining lines (Asylum, Bandolero, DBL, Garofalo, Gispert) are multi-variant or had conflicting sources on earlier nights, so I skipped them. Nothing was queued.

The site build passed.

## 2026-12-25 — accessories rotation (weekday, lean run)

Tonight was an accessories night (day 25, modulo 3 = 1). Cigar growth was off, so I added no new cigars.

**News and calendar:** I added one news brief and one calendar entry for the Foundation Tabernacle Knight Commander 2026 (Cigar Aficionado, December 4). I left out the CigarSmiths launch: the Cigar Coop page was blocked (403) and I could not confirm it elsewhere.

**Accessory ratings:** I searched again for a third rating for The Cigar Log Book and found none, so it stays "insufficient data".

**Accessory prices:** I recorded three current prices: Vertigo Cyclone lighter $14.99 (Lotus Lighters, unchanged), Xikar Volta lighter $164.99 (eLighters, unchanged) and Xikar 009 punch $115.00 (Humidor Discount, up from $113). I skipped the Case Elegance Renzo humidor, Blazer PB207 lighter and Tisfa acrylic humidor because those shops refused the requests (429, too many requests). I did a few checks instead of 30 to keep the run lean.

No score changes or queue changes, so no scores were recomputed. The site build passed.

## 2026-12-26 — lounges rotation (lean run)

Tonight was a lounges night (day 26, modulo 3 = 2). Cigar growth was on. Strength backfill only runs on cigar nights. It is Saturday, so no queue triage.

**News and calendar:** I added one news brief and one calendar entry for the reblended Lampert 1593 Edición Oscura (Cigar Dojo, December 23).

**Lounges:** I looked for more ratings for Iwan Ries (Chicago, one on file) and Churchill's Fine Cigars (Phoenix, two on file, one short of a score). Search summaries showed figures from Tripadvisor, Foursquare, MapQuest and Yahoo, but those pages would not open for me to confirm them (403, login wall or blank page). Churchill's own website shows a 4.7 figure, which I did not count as independent. I added nothing.

**Cigar growth (3 of 3):** I added Drew Estate Undercrown Shade Corona Viva (5 5/8 x 46) and Coronets (4 x 32), both listed on Drew Estate's own page. I also added Herrera Estelí Norteño Short Corona Gorda (4 3/4 x 48), with its Cigar Aficionado rating of 86. One rating is not enough for a score, so all three show "insufficient data". I skipped the Norteño Toro Especial because shops disagree on its size (6 x 50 or 6 x 52), and left the Lonsdale Deluxe for another night.

**Prices:** I recorded two JR Cigars box prices, both unchanged since July (Montecristo Classic No. 2 $415.99, AJ Fernandez New World Toro $167.99). I skipped My Father Le Bijou 1922 Toro because JR shows it as sold out. I did a few checks instead of 30 to keep the run lean.

**Other:** Nothing was queued. The site build passed before each commit.

## 2026-12-27 — cigars rotation (Sunday)

Tonight was a cigars night (day 27, modulo 3 = 0). Cigar growth was off, so I added no new cigars.

**News and calendar:** I added three news briefs, each with a calendar entry: Lure's The Last Cast 2026 (Cigar Journal), the CigarSmiths debut (Cigar Dojo) and Sinistro's Mr. Black Gold (Cigar Dojo). I left out a Wendell Cigar Co. single-shop exclusive. A Cigar Coop page was blocked (403), so I used Cigar Dojo for CigarSmiths.

**Prices:** I recorded six JR Cigars box prices: Padrón 1964 Exclusivo Maduro $409.99, Rocky Patel Decade Toro $256.99, Flor de las Antillas Robusto $161.99, Montecristo White Churchill $450.99, Partagas No. 10 $88.99 and Macanudo Duke of Windsor $269.99.

**Strength backfill:** I filled two: Henry Clay (medium-full, from JR Cigars) and Kristoff TAA Exclusive 2023 (mild, from Neptune Cigar). I skipped Hightower (sources disagree) and both Kristoff PCA 2024 and Joya Cuatro Cinco Europa (no strength found).

**Price checks not recorded:** This run got well short of the usual 30. JR shows My Father Le Bijou 1922 Toro, Hemingway Short Story, Decade Robusto and Le Careme Hermoso No. 1 as sold out. Five JR listing pages (Camacho Corojo, Alec Bradley Prensado, Le Careme, Liga Privada No. 9, Montecristo Classic) came back empty, the older No. 9 Toro address I tried returned "not found", and the Reserva Real Belicoso page did not make clear which pack its price was for.

**Weekly queue triage:** No queued item proposes a new brand, line, lounge, city, factory or accessory category, so I approved, rejected and added nothing. Many open items do suggest extra sizes or awards for cigars already on file; I did not work through those tonight, and they stay in the queue.

**Other:** No new critic reviews, so no scores changed. Nothing new was queued. The site build passed.

## 2026-12-28 — accessories rotation (lean run)

Tonight is an accessories night (day 28, modulo 3 = 1). Cigar growth is on. It is Monday, so no queue triage.

**News:** Added a brief on Cigar Aficionado naming the La Aroma de Cuba Mi Amor Churchill its 2026 Cigar of the Year, and recorded the 97 rating on that cigar. No calendar entry, since it is an award and not a new release. I left out an OpusX 25th sizes item and a Pangea release because a second search could not confirm them.

**Cigar growth (3 of 3):** Added Plasencia Alma del Cielo Celeste (4 7/8 x 52), My Father La Lealtad Robusto (5 1/4 x 52) and Tatuaje Havana VI Almirantes (7 x 47), each with its Cigar Aficionado Top 25 rating (96, 95, 94). One rating is not enough for a score, so all three show "insufficient data". Sources disagree on the Havana VI wrapper origin; the new size says so.

**Accessory rating:** Added a Neptune Cigar customer average (4.3 of 5, 10 reviews) and price ($244.95) for the Cigar Oasis Magna 3.0. It now has two sources, one short of a score. Famous Smoke, Cigars International and Best Cigar Prices refused the requests. I found nothing new for The Cigar Log Book.

**Accessory prices:** Recorded two current prices: the Magna 3.0 above and the Colibri Firebird Afterburner lighter ($9.99, JR Cigars). I skipped the Case Elegance Flint case (429, too many requests) and the Xikar hygrometer at Famous Smoke (406, refused). This is far short of the usual 30, to keep the run lean.

**Other:** No scores changed. Nothing new was queued. The site build passed before the earlier commits.

## 2026-12-29 — lounges rotation (lean run)

Tonight was a lounges night (day 29, modulo 3 = 2). Cigar growth was off, so I added no new cigars. It is Tuesday, so no queue triage, and strength backfill only runs on cigar nights.

**News and calendar:** I added one news brief and one calendar entry for Plasencia's El Año de la Cabra, the Year of the Goat limited edition (Cigar Aficionado, November 3). A halfwheel weekly news page was blocked (403), so I did not use it.

**Prices:** I recorded one JR Cigars box price: Padrón Family Reserve 44 Years $366.99 (unchanged). JR shows Rocky Patel Decade Robusto and My Father No. 1 Robusto as sold out, so I recorded neither. This is far short of the usual 30, to keep the run lean.

I also checked My Father Le Bijou 1922 Toro, Hemingway Short Story and Le Careme Hermoso No. 1 at JR. All three show as sold out, so I recorded no price for them.

**Lounges:** I added no new ratings, so no lounge scores changed. I looked at Churchill's (Phoenix), The Louisville Cigar Company, Stogies on Grand (St. Paul), Cigar Factory New Orleans and The Smoking Cave (Highlands Ranch). Search summaries quoted scores for some of them, but I could not confirm those on the pages themselves: Tripadvisor and CigarFinder refused access (403), Foursquare showed only a login page, and the MapQuest pages I opened showed review counts but no star score.

**For you to know:** MapQuest labels The Louisville Cigar Company "Closed" at the top of its page. This may only mean closed at the time it was viewed, so I changed nothing.

**Other:** No new critic reviews, so no cigar or accessory scores changed. Nothing was queued. The site build passed before the earlier commit, and nothing but this log has changed since.

## 2026-12-30 — cigars rotation (lean run)

Tonight is a cigars night (day 30, modulo 3 = 0). Cigar growth is on. It is Wednesday, so no queue triage.

**News and calendar:** I added one news brief and one calendar entry for Reinado's new Patria y Vida toro (Cigar Dojo, December 29).

**For you to know:** Cigar Dojo also reports (December 28) a U.S. military strike on Cuba. This is a serious claim that I did not verify with a general news outlet, and it is not really a cigar product story, so I did not publish anything about it.

**Prices:** I recorded nine JR Cigars box prices, all the same as last checked in July. I skipped Montecristo Epic Toro (page did not clearly say it was in stock). This is short of the usual 30, to keep the run lean.

**Strength backfill:** Filled Gispert (mild-medium). Skipped Asylum, Garofalo and DBL (strength differs between versions or none is stated) and Bandolero Serie T (shops disagree).

**Cigar growth (3 of 3):** Added Foundation The Wise Man Maduro Lancero (7 x 40), Romeo y Julieta Reserva Real Nicaragua Profundo Churchill (7 x 50, new line) and Espinosa's 601 Blue Label Maduro 20th Anniversary (6 3/4 x 56, new line). Each has its Cigar Aficionado Top 25 rating of 95. One rating is not enough for a score, so all three show "insufficient data". The Top 25 pages give only the year, so I dated the ratings December 17, the day the list's winner was announced.

**Queued:** One note on the Wise Man Lancero, where sources disagree on wrapper and length. The new page says so.

**Scores:** No published scores changed. The site build passed.

## 2026-12-31 — accessories rotation (lean run)

Tonight is an accessories night (day 31, modulo 3 = 1). Cigar growth is off. It is Thursday, so no queue triage, and strength backfill only runs on cigar nights.

**News and calendar:** Added two news briefs, each with a calendar entry: Blackbird's 10th anniversary cigar, due at PCA 2027 (Cigar Dojo), and Principle's Time-to-Burn: Codex, due January 1 (Cigar Journal).

**Accessory prices:** Recorded four current prices from the sellers' own sites: Colibri Julius lighter $135, Prestige Onyx humidor $95, Case Elegance Flint case $99.77 and TISFA acrylic humidor $19.98. Blazer PB207 is sold out at Simrell, so I did not record it. A few other product pages returned "not found". This is far short of the usual 30, to keep the run lean.

**Queued:** The Cigar Caddy travel humidor at Northwoods now shows $22.99, down from $35.99. That is a big change, so it is waiting for your look and is not on the site.

**Accessory ratings:** No new ratings, so no scores changed. The Cigar Oasis Magna 3.0 still needs one more source. Cigars International and Thompson refused the page requests and Northwoods said "too many requests", so I did not use numbers that only appeared in search summaries. I found nothing for The Cigar Log Book.

## 2027-01-01 — accessories rotation (lean run)

Tonight is an accessories night (day 1, modulo 3 = 1). Cigar growth is off. It is Friday, so no queue triage, and strength backfill only runs on cigar nights.

**News and calendar:** Added one news brief and one calendar entry: Davidoff's Winston Churchill Limited Edition 2027, due January 21 (Premium Cigar Association).

**Accessory prices:** Recorded three current prices: Colibri V-cut cutter $81 (Humidor Discount), Xikar EX lighter $74.99 (Watch City), Xikar Xi1 cutter $68 (Neptune, black). This is far short of the usual 30, to keep the run lean. The Capri humidor page and the Zippo insert search returned "not found". The Xikar Ash Can page did not say whether it was in stock, so I recorded nothing for it.

**Score:** The Xikar Xi1 cutter now has a score of 98, after adding customer averages from Neptune Cigar (81 reviews) and Holt's (3 reviews). Please note that all three sources are shop customer ratings, with no professional critic. The page summary now says so.

**A small code change:** I added one command (`update-accessory-copy`) to the database tool, because there was no way to correct that summary.

**Skipped:** halfwheel and Cigar Coop refused page requests (403), as did two pages with Xi1 reviews. Nothing was queued.

## 2027-01-02 — lounges rotation (lean run)

Tonight is a lounges night (day 2, modulo 3 = 2). Cigar growth is on. It is Saturday, so no queue triage, and strength backfill only runs on cigar nights.

**News and calendar:** Added two news briefs (both from Cigar Dojo): J.C. Newman's The American Speaker Cannon (December 22) and the Kelner LE 81 (December 1). I linked the Speaker Cannon brief to its existing calendar entry and added a new entry for the Kelner. halfwheel refused the page request (403).

**Prices:** Recorded four Atlantic Cigar box prices: Tatuaje Black Label Corona Gorda $183.75 (was $189), Illusione Epernay Le Taureau $324, Davidoff Nicaragua Toro $306 and Oliva Serie O Maduro Double Toro $80.42 (last three unchanged). I skipped Viaje The Shiv because its page says both "In Stock" and "Sold Out". This is far short of the usual 30, to keep the run lean.

**Cigar growth (3 of 3):** Added J.C. Newman The American Speaker Cannon (6 x 60), Plasencia El Año de la Cabra (6 1/4 x 60, new line, medium-full per the company) and Kelner LE 81 (7 x 52, new brand and line, medium per Cigar Dojo, one source). I found no flavor reviews I could use, so the pages describe size and blend only, and show "insufficient data". All three calendar entries now link to their pages.

**Queued:** (1) Our page for The American lists a Connecticut Shade wrapper, but J.C. Newman's own site says Florida Sun Grown, with a different binder and filler too. I did not change the existing line; please approve the correction. The new Speaker Cannon page mentions the difference. (2) The database automatically noted that Kelner's founding year is not yet sourced.

**Lounges:** No new ratings, so no lounge scores changed. Churchill's (Phoenix) has two ratings and needs one more. Foursquare showed only a login page, and Atly shows a score without saying how it is worked out, so I used neither. I did not look for new lounges.

**Other:** I added a source note for the Kelner brand. No new critic reviews. The site build passed.
