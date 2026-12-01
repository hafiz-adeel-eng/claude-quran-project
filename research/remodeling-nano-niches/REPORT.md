# US Remodeling Nano-Niche Research — Phase 1 (Niche Economics Audit)

Research date: 2026-12-01. Status: **Phase 1 only.** Reports A, B (provisional), G and H (provisional) are delivered. Reports C, D, E, F and the final 0–100 niche+city scores are **not** delivered, because they need data this environment cannot reach (see "What is missing and why").

## 1. Honest scope statement

| Requirement | Status |
|---|---|
| Audit all 134 CSV rows | Done — `report_A_csv_audit.csv` (134 rows, none skipped, original group names kept) |
| Search volume, CPC by keyword, city-level volume | **Unavailable.** No Keyword Planner, Ahrefs, Semrush or Trends access here. Every volume cell is marked "Unavailable". No number invented. |
| Payout and project value | Partly done. Published benchmarks only, each with a URL (section 2). |
| Google Maps top-10 and organic SERP top-10 | **Not done.** Needs live Maps/SERP/Ahrefs access. |
| 50-state city screening | **Not done.** Needs Census/ACS pulls plus live Maps checks. A city list without those would be guesswork. |
| Real contractor buyer list | **Not done.** Same reason. I will not name businesses I have not verified. |

## 2. Verified benchmarks (what the web sources actually say)

Important: these are **publisher payouts and vendor marketing figures**, not guaranteed direct-to-contractor prices. CPC is not payout.

| Metric | Figure | Type | Source |
|---|---|---|---|
| Bathroom remodeling pay-per-call payout | $35–$90 per qualified call (another listing $25–$80, 90 s minimum) | Marketplace publisher payout | [CallScaler bathroom](https://callscaler.com/marketplace/bathroom-remodeling), [offer page](https://v3.callscaler.com/marketplace/offers/bathroom-remodeling) |
| Walk-in tub pay-per-call payout | $25–$65 typical; an OfferVault "Walk-in Tubs Bundle" lists $44 | Marketplace payout | [CallScaler walk-in tubs](https://callscaler.com/marketplace/walk-in-tubs) |
| Bathtub repair call payout (not replacement) | $15–$40 | Marketplace payout | [CallScaler bathtub repair](https://callscaler.com/marketplace/bathtub-repair) |
| Exclusive bathroom lead (contractor pays) | $150–$180; shared (2–3 contractors) $80–$120 | Vendor marketing claim | [Fixr](https://fixr.com/pros/bathroom-remodeling-leads) |
| Shared bath remodel lead | $25–$100; exclusive can run $150+ | Vendor guide | [Block Renovation](https://www.blockrenovation.com/guides/buying-leads-for-remodeling-projects-what-to-know) |
| Kitchen/bath Google Ads CPC | ~$8–$18 (planning range, agency blogs) | Agency estimate, directional | [Valley Marketing Group](https://thevalleymarketinggroup.com/blog/bathroom-remodel-google-ads-cost-per-lead-2026/), [Graphed](https://www.graphed.com/blog/google-ads-for-bathroom-remodelers) |
| Google Ads cost per lead, kitchen/bath | $150–$400 | Agency estimate | [Pipeline On](https://pipelineon.com/blog/marketing-for-remodeling-companies/) |
| LSA lead cost, home services blended | ~$53–$63 | Benchmark, not remodel-specific | [Enrich Labs](https://www.enrichlabs.ai/blog/local-services-ads-complete-guide-2026) |
| Tub-to-shower conversion cost | $2,000–$12,000 (2026 survey); walk-in $3,500–$15,000 | Cost guides | [This Old House](https://www.thisoldhouse.com/bathrooms/tub-to-shower-conversion-cost), [HomeGuide](https://www.homeguide.com/costs/tub-to-shower-conversion-cost) |
| Walk-in tub install cost | avg ~$6,000 (range $3,500–$10,000) Fixr; $4,000–$15,000 Angi | Cost guides | [Fixr](https://fixr.com/costs/walk-in-tub-installation), [Angi](https://angi.com/articles/walk-in-bathtub-cost.htm) |
| Cabinet refacing vs replacement | refacing $4,000–$15,000; replacement $15,000–$35,000+ | Cost guides | [Block Renovation](https://www.blockrenovation.com/guides/refacing-vs.-replacing-kitchen-cabinets?hsLang=en), [Angi](https://www.angi.com/articles/reface-cabinets-or-replace-them.htm) |
| Accessible bathroom remodel cost | HomeAdvisor avg $8,400; JLC 2025 avg $42,183 (huge spread, not comparable) | Cost guides | [HomeAdvisor](https://www.homeadvisor.com/cost/additions-and-remodels/accessible-bathroom) |

**Gaps found:** no independent payout figure for accessible bathrooms, kitchen cabinet refacing, or tub-to-shower specifically. The kitchen CallScaler page could not be opened (page-fetch tool unavailable), so **kitchen payouts are unverified**. The $150–$180 "exclusive" figure comes from a lead vendor selling leads, so treat it as a ceiling to test, not a promise.

## 3. Report A — Complete CSV Analysis

File: `report_A_csv_audit.csv`. Tier counts across all 134 entries (my provisional judgement from verified ticket size and payout evidence, **not** from search volume or competition, which I could not measure):

| Tier | Entries |
|---|---|
| High | 27 |
| Medium | 63 |
| Low | 43 |
| Not worth pursuing | 1 (Commercial remodeling) |

CSV quality findings you should know about:
- **18 rows are literal `[city]` placeholders** (the last keyword of each of the 18 groups). They are templates, not queries.
- The "Approved niches" group (44 rows) contains duplicate-intent variants (bathroom remodel / remodeling / renovation; kitchen remodel / remodeling / renovation). They are one keyword cluster, not separate niches.
- Several groups overlap (small-bath shower replacement vs tub-to-shower conversion; primary vs hall bath). Do not build separate sites for overlapping intents.

Group-level tiers (18 groups):

| Group | Tier | Why |
|---|---|---|
| Bathtub to walk-in shower conversion | High | Single clear service, $2k–$12k ticket, senior/urgent buyers |
| Walk-in tub installation | High | Highest verified ticket among call-friendly services; payout source exists |
| Walk-in shower projects for access needs | High | Needs-driven buyers; payout unverified |
| Kitchen cabinet refacing project | High | Specialist service, defined $4k–$15k ticket; payout unverified |
| Shower replacement in a small bathroom | Medium | Overlaps tub-to-shower |
| Acrylic shower replacement | Medium | Lower ticket, franchise competition likely |
| Tile shower remodel | Medium | Higher ticket, longer cycle |
| Bathtub replacement within existing bathroom | Medium | Real demand, overlaps conversions |
| Primary bathroom wet-area remodel | Medium | Strong ticket, broad competition |
| Hall bathroom tub and shower renovation | Medium | Same buyers as primary bath |
| Small kitchen full renovation | Medium | High ticket, unverified payout |
| Cabinet replacement during kitchen remodel | Medium | Folded into full remodels |
| Shower surround replacement | Low | Handyman-grade, low ticket |
| Shower door replacement within a shower project | Low | Buyer is a glass shop |
| Bath liner installation | Low | Low ticket, franchise-dominated |
| Kitchen island installation within remodel | Low | Rarely standalone |
| Kitchen layout changes | Low | Design/permit heavy, long cycle |
| Countertop backsplash and flooring package | Low | Commodity trades |

## 4. Report B — Top nano-niches (PROVISIONAL, not a Top 30)

I can honestly rank only on ticket size and payout evidence. Ranking on competition and demand needs the data in section 1. Provisional shortlist to validate first:

1. Tub-to-shower / walk-in shower conversion
2. Walk-in tub installation
3. Accessible / senior bathroom remodel (aging-in-place)
4. Kitchen cabinet refacing
5. Walk-in shower installation (standalone)
6. Tile shower remodel
7. Bathtub replacement
8. Acrylic shower replacement
9. Primary bathroom wet-area remodel
10. Small kitchen full renovation

**Candidate niches not in your CSV (hypotheses only, nothing validated):** curbless / zero-threshold shower, grab-bar and bathroom safety install, stairlift install (aging-in-place), mobile-home bathroom remodel, basement finishing, garage conversion/ADU, shower pan/waterproofing repair after a leak (links to your leak-detection site), kitchen cabinet painting/refinishing, quartz/granite countertop install. Each needs the same volume, SERP, Maps and payout check before it earns a place.

## 5. Reports C, D, E, F — not produced

I will not list "top 30 cities", "top 50 niche+city combinations", gold opportunities or a contractor buyer list from memory. Those would be invented numbers presented as research, which breaks your own rule (never fabricate volume, payout or contractor details). They need: Keyword Planner/Ahrefs volume per keyword and city, Census/ACS homeownership and income data for towns of 10k–70k, and live top-10 Maps and SERP checks.

## 6. Report G — Rejected / avoid (evidence-based)

- **Commercial remodeling:** B2B, bid-based, long cycles, not a call-driven consumer vertical.
- **Bath liner installation, shower surround, shower door only:** low ticket, handyman/glass-shop/franchise buyers.
- **Kitchen island, layout change, backsplash, flooring:** rarely standalone purchases; leads bundle into full remodels.
- **Bathtub refinishing:** different, low-ticket trade; call payout evidence is closer to the $15–$40 repair range.
- **`[city]` placeholder rows:** not keywords.

## 7. Report H — Provisional recommendation

Start validation with these three (hypotheses, to be proven with data before building):
1. **Tub-to-shower / walk-in shower conversion** — clean service, $2k–$12k ticket, $35–$90 call payout evidence, senior and urgent demand.
2. **Walk-in tub installation** — higher ticket, payout sources exist; check national-brand SERP dominance.
3. **Accessible / senior bathroom remodel** — high ticket; confirm CAPS-credentialed contractors exist locally.

**How to validate before investing heavily (cheapest first):**
1. Pull volume for the group keywords in Google Keyword Planner (free with an Ads account) and Trends; discard anything under what your target cities can support.
2. For each candidate city, search the primary keyword and check the top 10 Maps listings (reviews, website, service page) and top 10 organic results (directory dominance, DR via Ahrefs free checker).
3. Call 5–10 local contractors in that city: ask if they do the service, take small jobs, and what they pay per exclusive call. This is the only real payout number.
4. Test with a $100–$200 Google Ads or LSA call test to measure real call volume before building a rank-and-rent site.
5. Do not commit to daily-lead claims until step 2–4 produce evidence.

## 8. What I need from you to finish Phase 2

Any one of: Ahrefs/Semrush exports (keywords + SERP overview), a Keyword Planner CSV, or access through a connected tool. With keyword volumes and a city shortlist I can produce C, D, E and F with scoring.
