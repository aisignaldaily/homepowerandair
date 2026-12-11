# Home Power and Air (homepowerandair.com)

Affiliate review site: portable power stations, whole-home backup batteries, solar generators, outage prep, and DIY ductless mini splits (heating and cooling). Owner: Raheel. All site email (hello@homepowerandair.com), notifications and questions go to raheelsohail@gmail.com. Timezone America/Chicago. Sister sites: stillwaterandsteam.com, teeroomjournal.com, lawnandpoolrobots.com, homepowerandair.com, laserengraverbuyer.com, waterfilterbuyer.com (do not cross-link heavily).

## How the site works
- Static site. Edit sources, run `python3 build.py`, commit BOTH sources and `public/`, push to `main`.
- Cloudflare Pages serves `public/` (no build command). Pushing to `main` deploys in ~1 minute.
- `src/pages/*.html`: page bodies with front matter (title, description). `{{guides:<hub>}}`, `{{guides:all}}`, `{{latest:N}}` insert guide cards.
- `src/guides/<slug>.md`: articles. Front matter: title, description, hub (power-stations|home-backup|solar-generators|outage-prep|mini-splits), type (Buying guide|Comparison|How-to|Deals|Review), date, updated (YYYY-MM-DD), minutes, optional `draft: true`.
- `data/products.json`: the product database (brand, model, price, specs, official URL, source URLs, date checked). Guide tables and the tools use these numbers. Update a product's entry when you re-check it.
- `static/`: style.css, favicon, robots.txt, `_redirects` (affiliate short links `/go/<name>`). `ga_id.txt` holds the Google Analytics ID.
- `social/<slug>.md`: social kit per guide (not published). `research/`: not published.
- Commit as "Home Power and Air" <aisignaldaily.news@gmail.com>; push with `git -c push.negotiate=true push origin HEAD:main`.

## Content rules (non-negotiable)
- Author byline is Raheel (real person). Never invent personas, testimonials, reviews, or claim hands-on testing that did not happen. Say "researched from specs, prices and owner feedback" unless Raheel tried it.
- Every price, spec and warranty is checked against its source on the day of writing; link sources.
- Affiliate links only through `/go/<name>` redirects once a program approves us; otherwise link to the brand or retailer page without tracking.
- Disclosure near the top of every page (template handles it). Discount codes only if provided by the brand or network. Never offer cashback or rebates from our commission.
- Never bid on brand names in paid ads.
- Guides are published on a schedule and not read by a person first; the How we review page says so. Keep it true.

## Site-specific rules
- Run-time figures are estimates: show the math, use about 85% usable capacity (inverter and conversion losses), and say so.
- Safety: never backfeed a home without a transfer switch or interlock installed by a licensed electrician; gas generators produce carbon monoxide (outdoors only, away from windows); follow battery temperature and ventilation limits.
- No medical claims. CPAP and other medical devices: tell readers to confirm power needs with their doctor or the device maker.
- Mini splits: electrical work and dedicated circuits follow local code (most people need an electrician); say when a warranty requires professional install; SEER2/HSPF2 figures are the maker's ratings, attributed.
- Pain-gap columns to include where relevant: fan noise (dB, when the maker publishes it), UPS/EPS switchover time, surge watts, cycle rating to 80%.

## Affiliate programs (apply at 8-10 guides)
Anker SOLIX (~5%, 30-day cookie: lean on it), EcoFlow (5-8%, 7-day), Bluetti (up to 10%), Jackery (5%+), Goal Zero and retailers via networks. Mini splits: MRCOOL DIY Direct (4%), HVACDirect, Sylvane, The Furnace Outlet, TURBRO (Awin). Amazon only as backup from month 2-3.

## SEO / AEO checklist for every guide
Searcher-wording title and H2s (from Google/Bing autocomplete); answer-first sentence under the title and every H2; one ORIGINAL cross-brand table (8-12 products, each row sourced, drawn from data/products.json); "Good for / Skip it if"; true cost-to-own math with assumptions shown; FAQ in searcher wording (bold questions or H3s under an "FAQ" H2); 3-5 internal links including the matching tool; visible updated date; sources. Never pad or duplicate; drop a weak topic.

## Pain gaps
Before choosing a topic, read research/pain-gaps.md (when present). Prefer its topics and add its table columns where they apply.

## Launch plan
Launch target: 30 guides, a product database and the tools. The daily task writes two guides per run until 10 guides are live, then one per run until 30 and after; refresh the oldest guide (30+ days) on Tuesdays and Saturdays. Email raheelsohail@gmail.com only if something fails.

## Topic value check (Raheel's standing rule, added 2026-12-11)
Before writing ANY guide, pick the topic with the most search value, not just the next one on a list:
1. Pull Google and Bing autocomplete for 3-5 seeds around the candidate topics (affiliate-keyword-research skill: open the suggest URLs in the browser, or WebFetch them).
2. Prefer topics that appear on BOTH engines, show buying intent ("best", "vs", "worth it", "for [use]", "under $X"), and that a small site can win (specific, long-tail) over broad head terms.
3. Check that the topic is not already covered on the site (no duplicates; refresh instead).
4. Use the exact searcher wording in the title, H2s and FAQ questions, and answer each in the first sentence (for AI answers: Google AI Overviews, Bing Copilot, ChatGPT).
5. Record the chosen phrasing and the runner-up topics at the end of research/pain-gaps.md or research/topic-log.md so later runs skip them or pick them up.
