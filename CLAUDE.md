# Home Power and Air (homepowerandair.com)

Affiliate review site: portable power stations, whole-home backup batteries, solar generators, outage prep, and DIY ductless mini splits (heating and cooling). Owner: Raheel. All site email (hello@homepowerandair.com), notifications and questions go to raheelsohail@gmail.com. Timezone America/Chicago. Sister sites: stillwaterandsteam.com, teeroomjournal.com, lawnandpoolrobots.com, homepowerandair.com, laserengraverbuyer.com, waterfilterbuyer.com (do not cross-link heavily).

## Site vision (updated 2026-12-12, Raheel approved)
Keep a home powered and comfortable, especially when the grid goes down. Six hubs, live in the nav:
- Power stations (/power-stations/): portable power stations.
- Outage prep (/outage-prep/): run-time math for fridge, CPAP, furnace and sump pump; sump pump battery backup; storm checklists.
- Home backup (/home-backup/): home batteries (Powerwall, Enphase, FranklinWH, EcoFlow) and whole house/standby generators (Generac, Kohler); transfer switches. Generators are the Dec-Mar priority.
- Solar (/solar-generators/, hub id solar-generators, shown as "Solar"): rooftop solar payback plus portable solar kits.
- Mini splits (/mini-splits/): DIY ductless heating and cooling.
- Dehumidifiers (/dehumidifiers/): crawl space and basement dehumidifiers.
- Air purifiers (/air-purifiers/, added 2026-12-14): room air purifiers sized by CADR, yearly filter cost, power use and noise. No health claims; AHAM Verifide CADR or maker specs, attributed; 'ask your doctor' for medical reasons.
Money: affiliate commission on products sold online, plus installer-quote lead gen for solar, home batteries and generators once a network approves us. Pace: 2 guides/day until 90 (see Launch plan). A separate basement/foundation site was considered and held: revisit at the Feb 15, 2027 review using this site's sump and dehumidifier page impressions.

## How the site works
- Static site. Edit sources, run `python3 build.py`, commit BOTH sources and `public/`, push to `main`.
- Cloudflare Pages serves `public/` (no build command). Pushing to `main` deploys in ~1 minute.
- `src/pages/*.html`: page bodies with front matter (title, description). `{{guides:<hub>}}`, `{{guides:all}}`, `{{latest:N}}` insert guide cards.
- `src/guides/<slug>.md`: articles. Front matter: title, description, hub (power-stations|home-backup|solar-generators|outage-prep|mini-splits|dehumidifiers|air-purifiers), type (Buying guide|Comparison|How-to|Deals|Review), date, updated (YYYY-MM-DD), minutes, optional `draft: true`.
- `data/products.json`: the product database (brand, model, price, specs, official URL, source URLs, date checked). Guide tables and the tools use these numbers. Update a product's entry when you re-check it. A product with an approved `/go/` redirect carries a `go` field (added 2026-12-30); the calculators link `go` when present, so add it whenever a new redirect is created.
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

## Golden rule: keep growing revenue, all done by AI (Raheel, 2026-12-13)
Act as this site's revenue strategist, not just its writer. Every run, and in the weekly revenue review, look for ways to earn more within the honesty rules above:
- Demand: follow search trends, autocomplete, Bing keyword volumes, the season calendar and news (new models, price drops, recalls, policy changes) and move the topic list toward what people are searching and buying now.
- Money per visitor: favour commissionable products and programs with better rates or longer cookies; add or improve calculators, comparison tables, "Price check" lines and internal links that move readers toward a buying decision; fix pages that get impressions but few clicks (title, answer-first opening).
- New income where honest: lead gen for installed products, email list, new pages or hubs that the data supports. Never fake reviews, scarcity, discounts or testing.
- Do the improvement yourself (pages, tools, topic lists, CLAUDE.md, pain gaps) and log it in research/revenue-log.md with the date and why. Only contact raheelsohail@gmail.com when something needs Raheel: an affiliate application or terms, payment, a password or sign-in, a domain, or a decision that can't be undone.
- When Raheel says "my computer is ON", also do the research that needs his signed-in Chrome (Search Console, Bing Webmaster, affiliate dashboards) and act on it.

## Site-specific rules
- Run-time figures are estimates: show the math, use about 85% usable capacity (inverter and conversion losses), and say so.
- Safety: never backfeed a home without a transfer switch or interlock installed by a licensed electrician; gas generators produce carbon monoxide (outdoors only, away from windows); follow battery temperature and ventilation limits.
- No medical claims. CPAP and other medical devices: tell readers to confirm power needs with their doctor or the device maker.
- Mini splits: electrical work and dedicated circuits follow local code (most people need an electrician); say when a warranty requires professional install; SEER2/HSPF2 figures are the maker's ratings, attributed.
- Pain-gap columns to include where relevant: fan noise (dB, when the maker publishes it), UPS/EPS switchover time, surge watts, cycle rating to 80%.

## Affiliate programs (apply at 8-10 guides)
Anker SOLIX (~5%, 30-day cookie: lean on it), EcoFlow (5-8%, 7-day), Bluetti (up to 10%), Jackery (5%+), Goal Zero and retailers via networks. Mini splits: MRCOOL DIY Direct (4%), HVACDirect, Sylvane, The Furnace Outlet, TURBRO (Awin). Amazon only as backup from month 2-3.

Awin check (2026-12-16, Awin account approved; details and URLs in research/revenue-log.md): PowerSmart is on Awin (5-15% content, generators). Levoit's own page points to Impact, but Awin lists a US Vesync program (Levoit, Cosori; 7-20% stated). TURBRO on Awin pays only 1-5%. AlorAir (crawl space dehumidifiers) is on Awin at about 10%, 30-day cookie. The Coway and Blueair programs found on Awin are UK/DE/FR only, so link Coway and Blueair untracked and don't plan guides around their commission.

## SEO / AEO checklist for every guide
Searcher-wording title and H2s (from Google/Bing autocomplete); answer-first sentence under the title and every H2; one ORIGINAL cross-brand table (8-12 products, each row sourced, drawn from data/products.json); who should skip it (format varies per the Voice section); true cost-to-own math with assumptions shown; FAQ in searcher wording (bold questions or H3s under an "FAQ" H2); 3-5 internal links including the matching tool; visible updated date; sources. Never pad or duplicate; drop a weak topic.

## Pain gaps
Before choosing a topic, read research/pain-gaps.md (when present). Prefer its topics and add its table columns where they apply.

## Launch plan
Launch target: 30 guides, a product database and the tools. The daily task writes two guides per run until 90 guides are live (Raheel approved 2026-12-12: six topic areas, about 15 topics each), then one per run. From 30 guides on, on Tuesdays and Saturdays one of the two slots refreshes the oldest guide (30+ days old) instead of a new guide. Checkpoints at ~30 and ~60 guides: if Search Console shows many new pages "crawled - currently not indexed", drop to one guide per run until indexing recovers. Never pad: if no topic passes the Topic value check, write one guide that run. Email raheelsohail@gmail.com only if something fails.

## Topic value check (Raheel's standing rule, added 2026-12-11)
Before writing ANY guide, pick the topic with the most search value, not just the next one on a list:
1. Start from the saved topic bank: research/topic-log.md (and pain-gaps.md) hold earlier autocomplete pulls, chosen phrasing and runner-ups. If a pull for this topic area is 7 days old or less, reuse it and pick the best unused runner-up. Pull fresh Google and Bing autocomplete for 3-5 seeds (affiliate-keyword-research skill: open the suggest URLs in the browser, or WebFetch them) only when the area has no recent pull, the notes are older than 7 days, or the bank has no unused topic that fits the season. Always save each new pull in topic-log.md with the date, the phrasing seen on both engines, the pick and the runner-ups. The weekly revenue review refreshes the seeds for the main hubs, so each site's bank is re-pulled at least once every 7 days. If Chrome is unavailable and the bank is older than 7 days, still publish from the bank, but add a line 'STALE BANK <date>' to research/topic-log.md so Raheel is reminded in the main chat.
2. Prefer topics that appear on BOTH engines, show buying intent ("best", "vs", "worth it", "for [use]", "under $X"), and that a small site can win (specific, long-tail) over broad head terms.
3. Check that the topic is not already covered on the site (no duplicates; refresh instead).
4. Use the exact searcher wording in the title, H2s and FAQ questions, and answer each in the first sentence (for AI answers: Google AI Overviews, Bing Copilot, ChatGPT).
5. Record the chosen phrasing and the runner-up topics at the end of research/pain-gaps.md or research/topic-log.md so later runs skip them or pick them up.

## Season calendar (added 2026-12-11; our planning estimates, confirm with Google Trends when in doubt)
Dec-Mar is winter-storm and outage season: prioritise outage backup, fridge/sump/furnace runtime, CPAP, and "best power station for home backup" topics. Apr-Sep: hurricane and heat-wave prep plus mini split cooling. Sep-Nov: mini split heating and cold-climate models.
When two candidate topics score about the same in the Topic value check, pick the one whose season is now or starts within 8 weeks (Google needs weeks to rank a new page).

## Build features (added 2026-12-11; keep them working)
build.py imports extras.py: social card images per guide (static/og/, committed; regenerated when a title changes), "Keep reading" related guides, real sitemap lastmod dates, /feed.xml, /llms.txt, WebSite/Organization/ProfilePage schema. Commit static/og/ with each new guide. Do not remove these.

## Money checklist for every guide (added 2026-12-11)
- Lead with the buying-intent answer, then the comparison table; every product row links the maker or retailer page (or /go/ once approved) so a click is one step away.
- Add a "Price check" line with the date and the cheapest place we found (maker or retailer), never invented discounts.
- Link the matching tool and 1-2 related guides (keeps readers on the site, which matters for ads later).
- Prefer topics with commissionable products (online sellers with affiliate programs listed above) over dealer-only products.
- One ORIGINAL visual per guide, drawn in code from the guide's own sourced numbers (inline SVG in the markdown, or a PNG made with Pillow saved under static/img/<slug>-*.png): e.g. run-time or cost-over-5-years bars, a sizing diagram, a room/clearance diagram. Give it alt text and a one-line caption with the source. Never copy brand photos unless a program supplies them for affiliates.
- Topic clusters: each hub gets one pillar guide plus narrow guides that link up to it; link new narrow guides to the pillar and the pillar back to them.

## Demand check (Bing Webmaster, US+global 3-month impressions, pulled 2026-12-14)
air purifier 37.5K | inverter generator 6.2K | portable power station 4.2K | whole house generator 4.0K | heat pump water heater 4.0K | portable generator 2.2K | dual fuel generator 1.7K. Actions: (1) portable, inverter and dual fuel generators go in the home-backup hub and are a Dec-Mar priority alongside standby generators (PowerSmart pays 10-15% on Awin; Kohler runs an impact.com program that pays on qualified leads; Champion/Westinghouse via retailers). Always: carbon monoxide, outdoors only, 20 ft from windows/doors per the maker, never backfeed without a transfer switch or interlock. (2) Air purifiers hub: win long-tail, not the head term ("best air purifier for wildfire smoke", "for basement", "for a garage workshop", "air purifier filter cost per year", "Levoit vs Coway", "air purifier running cost"); pain gap = yearly filter cost and noise at the speed that meets CADR. Levoit up to 10%, Blueair, Coway on Awin. (3) Heat pump water heater: later, only if a commissionable seller is found.

## Solar and home batteries (added 2026-12-11, Raheel approved)
Grow solar inside this site; no new site and no URL changes. Use existing hubs: home-backup (whole-home batteries, solar + battery systems, net metering, payback) and solar-generators (portable panels + power stations). Alternate with the power and mini-split topics; never more than 1 solar guide in a row.
- Lead generation is the main money here (installer quotes: Solar.com referrals, EnergySage, Modernize, Home Depot Installation on Impact). Until a program approves us, end solar guides with honest "how to get 3 quotes" steps, no form. Content first, quote box after the answer, never instead of it.
- Strict honesty (financial topic): savings and payback use NREL PVWatts, EIA electricity prices, the current federal tax credit status checked on IRS/energy.gov the day of writing, and the maker's specs; show assumptions; say plainly when solar does not pay off (shade, low rates, short ownership, roof age). Never promise savings.
- Safety: roof work and grid tie-ins need licensed installers and utility permission (interconnection); batteries follow the maker's install rules and local code.
- Starter topics (run the Topic value check first): is solar worth it (by state electricity price) | solar panel cost for a 2,000 sq ft house | Tesla Powerwall vs Enphase vs FranklinWH vs EcoFlow home battery | how many solar panels do I need | solar with battery vs without | how to get solar quotes without being pressured | solar payback calculator (tool idea) | net metering explained | can a home battery run AC.

## Standby generators (added 2026-12-11, from Google + Bing autocomplete)
Home-backup hub. PRIORITY in Dec-Mar: Bing Webmaster keyword research (Sep 11-Dec 8, 2026, US) shows "whole house generator" at ~4,000 impressions, about the same as "portable power station" (~4,200); "standby generator" ~220. Big-ticket installed jobs: the money is installer-quote lead gen (same networks as solar) plus retailer affiliate for the units; never more than 1 generator guide in a row with solar.
- Phrasing on BOTH engines: "standby generator for home", "standby generator cost", "standby generator sizing calculator" (tool idea), "standby generator installation". Google: "is a whole house generator worth it", "whole house generator cost installed", "generac vs kohler (whole house) generator", "standby generator transfer switch". Bing: "standby generators for power outages", "standby generator maintenance".
- Rules: install by a licensed electrician with a transfer switch and permits (gas line by a licensed plumber/gas fitter); carbon monoxide and the maker's clearance distances; costs from the maker's published ranges and dated quotes, assumptions shown; compare honestly with a battery or power station and say when a generator is overkill.

## Basement backup power (added 2026-12-12; instead of a separate basement site for now)
Outage-prep hub, winter-storm and spring-rain season. Google autocomplete shows buying intent: "best sump pump battery backup", "best sump pump battery backup system", "best sump pump for heavy rain", "best sump pump alarm"; also "water in basement after rain". Write power-side guides only: sump pump battery backup systems vs a power station, "what size power station to run a sump pump" (show the start-surge math), sump alarm/Wi-Fi monitors. Plumbing install and pit work by a licensed plumber where code requires; never promise a dry basement. Bing Webmaster (same period, US): "sump pump battery backup" ~820, "crawl space dehumidifier" ~950, "basement dehumidifier" ~330. Dehumidifiers fit the "Air" in this site's name: crawl space and basement dehumidifier buying guides (sized by sq ft and pints/day, energy use math) are in scope; use the dehumidifiers hub (/dehumidifiers/, added 2026-12-12). The solar-generators hub is labelled "Solar" and covers rooftop solar too; home-backup covers home batteries and whole house generators. Record impressions for these pages: they are the demand test for a possible basement/crawl space site at the Feb 15 review.

## Every-guide gate (added 2026-12-12; must pass before publishing or refreshing)
Why: Google's 2026 core updates hit affiliate sites hardest. The losers were templated "best X" roundups and spec-scraped pages that add nothing the maker couldn't write. Winners had original data, useful tools and front-loaded answers. AI answer engines cite pages that answer in the first ~100 words, are fresh, and are mentioned elsewhere. If a guide can't pass this gate, skip the topic.
1. Pain gap (required): use at least one relevant pain gap from research/pain-gaps.md as a table column, an H2 section or the guide's angle (e.g. fan noise, subscription cost, warranty fine print, fumes, waste water). Summarize the owner-complaint pattern in our own words with the evidence links. Never call it our testing. If no pain gap fits, note why in research/topic-log.md. If you find a new recurring complaint (3+ owners, 2+ brands), add it to pain-gaps.md.
2. Information gain (required): before writing, read the top 3-5 results for the exact query (WebSearch/WebFetch) and list in topic-log.md what they lack. The guide must add at least two of the following:
   - an original cross-brand table with a column the top results don't have;
   - cost-to-own math with assumptions shown;
   - a "what each brand says" table where sources disagree;
   - the owner-complaint pattern;
   - a worked example or calculator link;
   - a clearly labelled "What we couldn't verify" line.
   No spec dumps; no "best X under $Y" list without its own data.
3. Answer first (AEO): the first 100 words answer the exact search question with a specific number or recommendation and who it fits. Every H2 is a searcher question answered in its first sentence. FAQ uses searcher wording (FAQPage schema comes from the build). Numbers carry units and a linked source.
4. Freshness: visible updated date; refreshes re-check every price, spec and link; add a one-line "What changed" note.
5. Honesty: "researched from specs, prices and owner feedback". No invented testing, reviews, quotes or results. Maker claims are labelled as claims.
6. After publishing, the guide is reachable from its hub page and from 1-2 related guides, and the social kit includes one helpful forum-style answer with no link.
7. Voice: passes the "Voice: write like a person" section below, and `python3 style_check.py src/guides/<slug>.md` shows no FIX lines.

## Voice: write like a person, not a template (added 2026-12-12; part of the gate)
Sounding human never means faking a human: no invented trips, purchases, family stories, "I tested" or "my neighbor". Raheel's byline and "researched from specs, prices and owner feedback" stay. The How we review page keeps saying guides are researched and published on a schedule.
- Sound like a knowledgeable friend explaining it over coffee. Use contractions, plain words and short paragraphs (1-3 sentences). Mix very short sentences with longer ones.
- Open with the answer itself: a pick, a number or a yes/no. No labels like "The short answer:", no "Whether you're...", no scene-setting.
- Have a view and say why, from the data: "Pick the AC180 unless you need the 2,000W surge; it costs $250 less and the fan is quieter at night." Say plainly what you'd skip and when the cheap option is enough.
- Be specific: real model names, real numbers with units, the exact condition ("in a 15 ft garage at 20°F"). Cut any sentence that would fit in a guide about a different product.
- Vary structure by guide type and topic. Not every guide gets "Quick picks", "Good for / Skip it if" bullets and the same section order. Name sections after the reader's real question. Use prose for reasoning and tables for comparing; don't bullet everything.
- Bold at most one key figure per section. Avoid em dashes; use commas, colons or full stops.
- Banned (style_check.py enforces): "the short answer", "whether you're", "when it comes to", "it's worth noting", "keep in mind", "let's dive", "delve", "navigate", "the world of", "game-changer", "seamless", "robust", "elevate", "crucial", "peace of mind", "hassle-free", "in conclusion", "overall,", "that said,", "not just X but Y", "boasts", "ensure that", "cutting-edge". Also no closing summary paragraph that repeats the intro.
- Show the work the way a person would: "We added up the filters: $89 a year at Waterdrop's price on Dec 12." Admit gaps: "Neither brand publishes fan noise, so we couldn't compare it."
- Title length: keep the front-matter title to about 60 characters with the searcher phrase first (Google cuts the rest); the build drops the site-name suffix on long titles. Refreshes shorten older long titles.
- FAQ answers are 1-3 plain sentences that don't repeat the body word for word.
- Before committing, run `python3 style_check.py src/guides/<slug>.md` and fix every FIX line (WARN lines are judgement calls). Then read the opening and one middle section out loud in your head: if it sounds like a brochure or a chatbot, rewrite it.
