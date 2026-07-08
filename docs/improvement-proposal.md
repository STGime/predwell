# Predwell — Source & Improvement Proposal

*Investigation date: 2026-07-08. Covers the current codebase, the Berlin source
landscape, the competitive field, and a phased improvement plan.*

---

## 1. Where Predwell stands today

| Area | Current state | Gap |
|------|--------------|-----|
| Sources | WG-Gesucht (hourly, first page of 2 categories), inberlinwohnen.de (hourly), OpenImmo push intake (no partners yet) | ~3 effective sources; landing page claims 37 monitored feeds |
| Latency | Hourly scrape → match cron (5 min) → notify cron (5 min) | Worst case **~70 minutes** source-to-alert; competitors claim **&lt; 30 seconds** |
| Channels | Email only (Scaleway TEM) | No Telegram, no push — email is the slowest channel to be seen on a phone |
| Prediction | `free-report` heuristic (affordability + 28-day supply, floored at 35%, capped at 95%); `ForecastMap` is an unwired CSS mock; `listing_history.median_hours_live` never populated | No real forecasting despite it being the brand promise ("find it before it's listed") |
| Enrichment | Mistral classification (WBS/furnished/sublet/swap…), OSM amenity distances | Genuinely good — keep and extend |
| Monetization | Pro €19/mo via Mollie | Underpriced vs. SnapFlat (€49/4 weeks) *if* we deliver comparable speed |

**The honest conclusion:** the pipeline architecture is sound (adapter
convention, backoff, dedup, enrichment, RLS) but the product does not yet
deliver its two headline promises — speed and prediction. Both are fixable,
and the prediction angle is genuinely unoccupied territory (no competitor
found offers supply forecasting).

---

## 2. Source landscape (researched July 2026)

### Tier 1 — fast, legal, unprotected: Berlin's municipal landlords

The six/seven landeseigene Wohnungsbaugesellschaften (~350k flats) publish
listings on their own sites and the shared portal inberlinwohnen.de. Under the
2024 Kooperationsvereinbarung, **63% of their annual re-lettings must go to
WBS-eligible households** — this segment is large, affordable, and
structurally under-served by IS24-centric tools.

Verified structured endpoints (all polled today by open-source projects, some
as fast as every 90 seconds, with plain HTTP — no bot walls):

| Company | Endpoint | Format |
|---|---|---|
| degewo | `https://immosuche.degewo.de/de/search.json` (filter params incl. `wbs_required`) | JSON |
| HOWOGE | `https://www.howoge.de/?type=999&tx_howrealestate_json_list[action]=immoList` | JSON |
| Stadt und Land | `https://d2396ha8oiavw0.cloudfront.net/sul-main/immoSearch` (POST) | JSON |
| Gewobag | `gewobag.de/fuer-mieter-und-mietinteressenten/mietangebote/` | HTML |
| WBM | `wbm.de/wohnungen-berlin/angebote/` | HTML |
| Gesobau | `gesobau.de/mieten/wohnungssuche.html` | HTML |
| inberlinwohnen.de | Livewire `wire:snapshot` (already implemented) | HTML/JSON |

These are the **highest-value, lowest-risk sources** and should be polled on a
1–2 minute fast lane. They are also where speed matters most: the
SnapFlat/Mietbot/Wohnungsbot ecosystem exists specifically to race these
listings.

### Tier 2 — worth adding, moderate effort

- **Large private landlords**: Deutsche Wohnen (HTML, community-scraped),
  Vonovia (site backed by an internal search API; endpoint needs direct
  inspection), Covivio/Adler/Heimstaden (uninspected). Own ~15% of Berlin's
  rental stock, no bot walls observed.
- **ohne-makler.net, Wohnungsboerse** — small private-listing portals, plain
  HTML, community-scraped.
- **Immowelt** — materially easier to scrape than IS24; also has a
  broker-facing API (AVIV). Partner program worth applying to.
- **WG-Gesucht** (already covered) — extend beyond page 1 of 2 categories;
  keep the polite hourly-to-15-min cadence and backoff.
- **Genossenschaften** — ~80 sites, tiny volume each, often member-gated. A
  long-tail adapter effort; do selectively (NEUES BERLIN, EVM, GeWoSüd) and
  market it ("we watch 40 coop sites so you don't").

### Tier 3 — do NOT scrape; pursue partnerships

- **ImmobilienScout24**: AWS WAF + fingerprinting; scraping requires
  circumvention (legally the risky act — see §5). Worse: free private
  listings are **visible only to paying MieterPlus subscribers for the first
  72 hours**, so even perfect scraping delivers stale private listings.
  Correct move: apply for the official **content-partner API** (application
  via api.immobilienscout24.de), as the business plan already intended.
- **Kleinanzeigen.de**: Akamai Bot Manager, TLS fingerprinting, geo-blocking.
  Same conclusion — official OpenImmo partnership route only.

### Tier 4 — grow the push intake

The existing `ingest-openimmo` endpoint is the sleeper asset: property
managers' CRMs export OpenImmo to all portals, and adding Predwell as a target
delivers listings **before the portals render them**. Proposal: a small
landlord-facing page ("List with us for free, reach pre-qualified applicants
with complete dossiers") + outreach to Hausverwaltungen. Also evaluate
**EstateSync** (unified listing-push API used by advertisers) as a channel to
receive feeds.

---

## 3. Latency: from ~70 minutes to under 2 minutes

Competitors' benchmark: SnapFlat claims scans "multiple times per minute" and
auto-application **&lt; 30 s** after a listing goes live. Open-source
inberlinwohnen watchers poll every 90 s. Our chain today:

```
scrape (cron hourly) → match-engine (cron 5min) → notify (cron 5min) → email
```

Proposed changes:

1. **Fast lane pollers** — the Tier-1 JSON endpoints every 1–2 minutes
   (they are light JSON GETs; keep per-source `scrape_state` backoff).
   WG-Gesucht stays slow-lane (15–60 min) — it's fragile and hostile.
2. **Event-driven pipeline, not cron hops.** After `upsertListings()` inserts
   *new* rows, the ingest function should immediately run matching for just
   those rows and send notifications inline (shared `#include` module).
   The existing match/notify crons remain as sweepers for profile edits and
   missed runs. Target: **p50 poll-to-notification &lt; 60 s**.
3. **Instrument it.** Store `first_seen_at → notified_at` per match and expose
   the histogram. "Median alert 87 seconds after publication" is both an
   internal SLO and the single most credible marketing claim we can make.
4. **Fix the honesty gap** meanwhile: `MONITORED_FEEDS = 37` in
   `free-report.js` and the README's "15-minute schedule" don't match reality.
   Either ship the sources or lower the claim — a premium product can't be
   caught lying about its core metric.

---

## 4. Notifications: add channels users actually race with

Email (current) is the slowest channel to reach a phone lock screen. Priority
order, all EU-constraint-compatible:

1. **Telegram bot** — free, effectively instant, no app store, and it is what
   every existing apartment-bot user already uses. Bot token in Vault; users
   link via a `/start` deep-link code stored on `notify_prefs`. Rate limits
   (~30 msg/s broadcast) are far above our volume. *Lowest effort, highest
   impact — ship first.*
2. **Web Push (VAPID)** for the existing PWA — works on Android Chrome and on
   iOS ≥16.4 for home-screen-installed PWAs. Payload can be minimal
   ("new match — open app"), keeping content on EU servers. Note honestly:
   the browser push transport for Chrome rides through FCM infrastructure;
   for hard-line sovereignty positioning, document this and offer
   **UnifiedPush/ntfy** as a power-user option.
3. **Email stays** as the fallback + daily digest channel.

Native apps (and thus APNs/FCM proper) remain a later decision; there is no
EU-sovereign path to native iOS push — that's a fact to design around, not
fight.

---

## 5. Legal guardrails (informed by research)

- **BGH I ZR 224/12 (2014, "Screen Scraping")**: automated reading of a public
  site is not unfair competition per se, *as long as no technical protective
  measures are circumvented*. Our line: **never** deploy captcha solvers,
  residential proxies, or fingerprint spoofing. Tier-1/2 sources need none of
  that; IS24/Kleinanzeigen would — hence partnership-only.
- **CJEU C-762/19 (CV-Online v Melons)**: database-right claims against
  aggregators require demonstrated harm to the maker's investment; market
  transparency weighs in our favor. Still: keep per-source volumes modest,
  link out to the source (we do — the listing URL is the CTA), don't
  republish full content.
- **§44b UrhG (TDM)**: if we train prediction models on scraped listings,
  machine-readable opt-outs must be honored — check robots/ToS signals per
  source and record the check.
- **GDPR**: store no lister personal data beyond what the listing card needs
  (we currently store title/address/price — fine). Auto-apply features (later)
  process the *user's* data under contract basis.

---

## 6. Prediction: from cosmetic to moat

No competitor found offers "where will supply appear" forecasting — this is
the open differentiator and the brand name (*Pred*well) demands it. Three
layers, in order of effort:

### 6a. Deterministic pipeline intel (no ML, ship first)

- **Erstbezug radar.** The state-owned companies publish new-construction
  project lists with addresses, unit counts, and completion dates (Gewobag
  ~2,500 units to 2027; WBM: 8 Friedrichshain projects starting 2026; HOWOGE
  and GESOBAU equivalent pages). Scrape these into a `construction_projects`
  table → "**176 units complete at Wilhelmsruher Damm 150 in Q3 — applications
  will open weeks earlier; get your dossier ready**". High perceived value,
  purely factual, zero model risk. Amt für Statistik's monthly
  Baugenehmigungen series (13,754 permits in 2025, +40.7%) gives the
  district-level backdrop.
- **Kündigungsrhythmus timing.** §573c BGB: tenant notice must reach the
  landlord by the 3rd Werktag of the month, ending the tenancy 3 months
  later. Professional landlords therefore re-list in predictable
  early-month waves ~2–3 months before vacancy. We can verify and quantify
  this from our own `first_seen_at` data within weeks of running the fast
  lane — and then tell users *"most Degewo listings drop Tuesday–Thursday in
  the first week of the month; that's when to be ready"*.
- **Seasonality curve** (Mar–May and Sep–Oct supply peaks, WG churn before
  the Oct 1 semester) — derive from our own history + IBB report priors
  rather than blog folklore.

### 6b. Real forecast numbers (replace the heuristic)

- Populate `listing_history` properly: per-listing lifecycle
  (first_seen → delisted = **time-to-let**, currently `median_hours_live` is
  never computed), counts per district *and per source*.
- Move from 12 districts to **LOR Bezirksregionen** (143 areas, open WFS
  geodata, CC-BY) — "Neukölln" is too coarse to be an edge;
  "Rixdorf vs. Britz" is not.
- Forecast = per-area Poisson base rate × month-of-year × day-of-month
  factors, with IBB Wohnungsmarktbericht (40,014 listings recorded 2025,
  +25% YoY) and Zensus 2022 vacancy (1.97%) as priors. Honest output:
  "expected 4–7 qualifying listings in your search area in the next 14 days,
  most likely early next week." Wire `ForecastMap` to this instead of CSS
  pins.

### 6c. Price intelligence (premium alert ranking)

- **Mietspiegel 2026 fairness score.** The address→Wohnlage layer is open
  data (WFS, DL-DE Zero) and the Mietspiegel table gives the lawful
  comparative rent per size/age/Wohnlage cell. Compute for every geocoded
  listing: *"€1,180 warm — ≈ €160 under Mietspiegel midpoint for this
  Wohnlage"*. Underpriced listings get top alert priority — this is exactly
  the "edge over normal users" the product promises.
- **Mietpreisbremse flag.** The Bremse was re-extended for all of Berlin
  through 2029 (new-lease rent ≤ Vergleichsmiete +10%, with Erstbezug-after-
  2014 and modernization exceptions). Flag likely-non-compliant asking rents:
  informational for the user, and a defensible "worth negotiating" signal.
- Milieuschutz overlay (82 areas, open WFS) as a further context chip.

---

## 7. Premium packaging

What justifies paying when flathunter is free and SnapFlat charges €49/4wk:

| Tier | Price | Contents |
|---|---|---|
| Free | €0 | 1 profile, daily digest email, delayed (15-min) alerts |
| Pro (existing) | €19/mo | 3 profiles, fast-lane instant alerts (Telegram/push/email), fairness score, velocity stats ("flats like this go in 4 h") |
| Edge (new) | €39/mo | Everything + forecast reports per search area, Erstbezug radar, WBS-aware municipal fast lane, application dossier PDF (later: one-tap apply) |

Near-term product tasks that support this:
- **WBS as a first-class profile field** (we already classify `requires_wbs`;
  63% of municipal re-lettings need it — WBS holders are an underserved,
  high-retention segment).
- Latency badge on every alert ("listed 74 s ago").
- Keep auto-apply out of scope for now: it's ToS-risky (WG-Gesucht bans it),
  and speed+intelligence is a cleaner legal position; revisit once the
  OpenImmo/landlord channel gives us sanctioned application flows.

---

## 8. Suggested build order

1. **Week 1–2 — Fast lane + event-driven chain**: degewo/HOWOGE/Stadt-und-Land
   JSON ingesters (one adapter function each, shared core), 1–2 min schedules,
   inline match+notify after upsert, latency instrumentation. Fix the
   37-feeds claim.
2. **Week 2–3 — Telegram + Web Push**, notify_prefs linking flow.
3. **Week 3–4 — Remaining Tier-1/2 HTML sources** (Gewobag, WBM, Gesobau,
   Deutsche Wohnen, ohne-makler), time-to-let computation into
   `listing_history`.
4. **Week 4–6 — Price intelligence**: Wohnlage WFS import, Mietspiegel table,
   fairness score in enrichment + alert ranking.
5. **Week 6–8 — Prediction v1**: LOR migration, per-area base-rate forecast,
   Erstbezug radar, wire ForecastMap to real numbers; launch the Edge tier.
6. **Parallel, ongoing**: IS24 content-partner application, Immowelt partner
   application, landlord OpenImmo outreach.

## 9. Key risks

- **Source fragility**: municipal endpoints are unofficial; the auto-apply
  arms race may bring bot walls. Mitigation: many small sources + the
  OpenImmo direct channel + partner APIs; per-source backoff already exists.
- **IS24 blind spot**: without the partner API we miss the largest portal
  (~60% of market). The 72 h MieterPlus paywall means *everyone* scraping it
  is late on private listings — positioning ("we win where speed is decided:
  municipal + direct feeds") covers the interim, but the partner application
  should start now.
- **Forecast credibility**: never show a fake-precise percentage. Ranges +
  drivers ("early-month wave + 2 Erstbezug projects") keep trust.
