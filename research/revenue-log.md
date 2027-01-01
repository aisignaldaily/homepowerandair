# Revenue log

Dated record of revenue improvements (what changed and why). Newest at the bottom.

- 2026-12-13: Golden rule added to CLAUDE.md; weekly revenue review scheduled.

## 2026-12-13: revenue review (manual, in chat)
- Demand: Winter Storm Fern (Jan 2026) cut power to ~800,000 customers at peak; El Nino winter; NERC flagged elevated winter risk. Outage and generator searches peak Dec-Mar.
- Money: 5 live guides; Anker SOLIX 30-day cookie is the best program to lean on; apply at 8-10 (needs Raheel).
- Changed: priority topics below.

## 2026-12-13: daily run
- Published the power-stations pillar ("best power station for home backup", the highest-volume head topic on Bing, ~4.2K) and the first dehumidifiers guide (crawl space, ~952). Both link the matching calculator; older fridge, CPAP, generator and sump guides now link to them (topic clusters).
- Added 13 products to data/products.json (5 power stations incl. Anker C2000 Gen 2, Jackery 3000 v2/5000 Plus; 8 dehumidifiers) so tools and future tables share numbers. Dehumidifier entries carry watts and L/kWh for running-cost math.
- Noted: many big stations sold out mid-December (DELTA Pro 3, Jackery 3000 v2, Apex 300). Stock moves fast in storm season; re-check before publishing "best" picks and consider a "what's in stock" refresh in January.

## 2026-12-13 (computer on): Search Console + Bing Webmaster check
- Google: indexing report still processing (site added Dec 11); sitemap read Dec 13, 28 URLs.
- Sitemaps submitted and read on both Google and Bing. Bing: 0 impressions yet. Nothing to fix; next check at the weekly review.

## 2026-12-14: daily run
- Published "What size standby generator do I need?" (home-backup): gives the existing standby generator calculator its first supporting guide (both-engine "sizing calculator" wording) and adds 9 generators to data/products.json (12 total) for a future "Generac vs Kohler" guide and installer-quote lead gen.
- Published "How to prepare for a winter power outage" (outage-prep, revenue-review priority 2): storm-season traffic page that routes readers to the run-time and size calculators and the power station pillar.
- Follow-up found: the standby generator calculator uses 7,500 starting W for a 3-ton AC; real nameplate LRA (~77 A, ~18.5 kVA) is far higher. The guide explains the surge check; next tool pass should add an LRA note/field.

- 2026-12-14: Bing demand check (computer on). Added priorities from search volumes; see CLAUDE.md 'Demand check' and topic-log.md.

## 2026-12-15: daily run
- Published the first portable generator guide (Bing "inverter generator" ~6.2K) and the first air purifiers guide (hub was empty; Bing "air purifier" ~37.5K, long-tail angle). Five older guides and the home-backup hub now link to them.
- Added 12 generators and 10 air purifiers to data/products.json, plus one updated generator, for later "interlock vs transfer switch", "Levoit vs Coway" and wildfire-smoke guides.
- 11 guides live: past the 8-10 mark, so affiliate applications (Anker SOLIX, EcoFlow, Levoit, PowerSmart on Awin) are ready for Raheel.

## 2026-12-16: daily run
- Published the furnace power station guide: peak-season, both-engine buying phrase, and it leads to Anker SOLIX (30-day cookie) and BLUETTI. Linked from the power station pillar, the winter checklist and the fridge guide.
- Published the 500 sq ft mini split guide: second page in a thin hub, linked from the garage guide and the mini split calculator.
- products.json: 10 new products (4 stations, 6 mini splits) and 10 rechecked; mini splits now carry `heat_5f` and `heat_range` for a future cold-climate guide.
- Stock note: most 2kWh+ stations are sold out or shipping from January to March. Guides now show delivery dates; re-check in January.

## 2026-12-16: weekly revenue review
Found:
- Demand: autocomplete (Google suggest, Bing osjson) was refused again, so no fresh suggestion pull; used WebSearch. "air purifier" stays the largest Bing term (37.5K) with one guide and, until today, no tool. Storm season runs to March.
- Tax credits: IRS FAQ (FS-2025-05, Aug 21, 2025, no later update shown) still says section 25D is not allowed for expenditures after Dec 31, 2025 and 25C not for property placed in service after Dec 31, 2025. The solar calculator and the generator guide already say this; nothing changed. https://www.irs.gov/newsroom/faqs-for-modification-of-sections-25c-25d-25e-30c-30d-45l-45w-and-179d-under-public-law-119-21-139-stat-72-july-4-2025-commonly-known-as-the-one-big-beautiful-bill-act-obbb
- News: Cummins Onan P5000iDF EFI recall (CPSC 27-087, Nov 12, 2026, about 2,960 units, fuel-tank venting). Generac GP-series portable recall (about 149,400 US units sold May 2025 to Feb 2026, carburetor fuel leak; the CPSC page didn't load, details from Generac's recall page). Neither model is in our guides. URLs in topic-log.md.
- Winix's store no longer lists the 5510, our filter-cost guide's top pick; it lists the 5520 at $199.99 (regular $259.99). Sylvane: 5510 at $229.99, backordered.
- Levoit's own pages state lower CADR than our guide for two models (Core 400S-P 231 vs 247; Vital 200S-P 250 vs 254). The guide's figures were taken from makers or HouseFresh on Dec 15; left as they are and flagged for the next refresh.
- Affiliate terms read today (nothing applied for; Bluetti US and EcoFlow Awin requests from Dec 16 not re-flagged):
  - PowerSmart, Awin 98121: 5-15% for content publishers per the Awin profile (PowerSmart's own page says 10-15%), cookie shown as both 14 days and 30 days on the same profile, accessories and parts excluded. https://ui.awin.com/merchant-profile/98121 and https://powersmartusa.com/pages/affiliate-program
  - Vesync (Levoit, Cosori, Etekcity), Awin 94393, ships to the US: 7-20% stated, cookie shown as both 7 days and 30 days. https://ui.awin.com/merchant-profile/94393 . Levoit's own affiliate page names Impact instead: up to 10%, 30 days, last click. https://levoit.com/pages/affiliates
  - AlorAir (dehumidifiers), Awin 124284: about 10% (the page's sentence is cut off), 30-day cookie, no brand bidding. https://ui.awin.com/merchant-profile-terms/124284
  - TURBRO, Awin 46463: 1-5%, cookie shown as both 7 and 30 days. Low; not worth leaning on. https://ui.awin.com/merchant-profile/46463
  - Coway on Awin is UK (79336), DE/GB/NL (79332) and FR (131754) only: up to 7.5%, 30 days, filters not commissionable. Blueair on Awin is UK only (122208): 3%, 30 days. No US Awin program found for either.
  - Windmill (air purifiers, window ACs), Awin 74772: 5%+, 30 days. https://ui.awin.com/merchant-profile/74772
  - Not verified: Anker SOLIX on Awin (no US Awin profile found today), and the Awin commission-group pages, which wouldn't load.
- Competitors: HouseFresh's CADR calculator and Sylvane's room size guide return a CADR or a room size only. None adds yearly filter cost, electricity, or a list of models that clear the number with prices.

Changed:
- New tool /air-purifier-room-size-calculator/ (src/pages/air-purifier-room-size-calculator.html): CADR by AHAM's two-thirds rule or its wildfire-smoke rule, ceiling-height scaling (our math, labelled), yearly filter and electricity cost, and the models in products.json that clear the number, each with its checked date and a maker link. Linked from the tools page, home page, the air purifiers hub and the filter-cost guide. Why: biggest search term on the site had no tool and no path from "what size" to a product.
- Standby generator calculator: optional LRA field. It shows LRA x 240 V plus the other running loads in kVA and tells the reader to compare that with the generator's motor-starting rating, closing the follow-up from Dec 14.
- Filter-cost guide: Winix row and opening now say 5510 / 5520 with the Dec 16 store status, a "What changed" line, and two links to the new tool. Price check re-dated to Dec 16 (Levoit, Coway, Winix, Blueair re-checked; Honeywell, IQAir, Airmega 400 filter and Chewy not re-checked).
- products.json: seven air purifiers re-checked today and given `cadr_checked` (cfm, source, date); Winix entry renamed 5510 / 5520.
- CLAUDE.md: one paragraph on which programs are on Awin. topic-log.md: new priority list.

Watch next week:
- Search Console and Bing impressions for the new calculator and the air purifier hub.
- Winix 5510 stock and whether the 5520 price holds; Blueair 211i Max showed a "notify me" form next to its cart button.
- January restock of 2kWh+ power stations (still open from Dec 16 daily run).
- Needs Raheel: Awin join requests for PowerSmart (98121), Vesync/Levoit (94393) and AlorAir (124284).

## 2026-12-16 Alorair approved on Awin, first /go/ links live
Awin approved "Alorair the dry air" (merchant 124284) instantly. Added /go/alorair and /go/alorair-hdi65s (deep link to the HDi65S page) in static/_redirects and pointed the HDi65S table row in the crawl space guide at it. HDi90 pick still links Sylvane (no program). Also applied to AlorAir Crawlspace on Awin (pending). Why: first commissionable dehumidifier link; Alorair EPC about USD 3 on Awin.

## 2026-12-17 Fix: AlorAir links now use the Crawlspace program (mid 104549)
Live test showed /go/alorair-hdi65s (mid 124284, "Alorair the dry air") redirected to thedryair.com, the commercial flood-restoration site, not the HDi65S product page. Repointed /go/alorair and /go/alorair-hdi65s to the AlorAir Crawlspace program (mid 104549, 99.7% approval, EPC USD 3.50). Re-test after deploy. Lesson: always click-test each new /go/ link; Awin sends deep links to the program's own domain.

## 2026-12-17 Levoit/VeSync on Awin not available
Awin merchant 94393 (VeSync) now returns "account not active", and a directory search for Levoit/VeSync finds nothing (only unrelated Levity/LEVO). Levoit's own page points to Impact. Air purifier guides keep linking Levoit untracked; revisit via Impact only if Raheel reopens that network (impact.com application was declined 17 Dec). Honiture (Awin 116377, 5-12%, air purifiers and robot vacuums) is the Awin alternative to check.

## 2026-12-17 Amazon Associates: decision to wait (revisit in weekly review)
Amazon's rate page (stored copy Dec 16): Home Improvement, Home, Sports, Tools 3%; Kitchen 4.5%; Health and Personal Care 1%; all other 4%. Cookie 24 hours (cart items can extend it). New accounts need 3 qualifying sales in 180 days or are closed. Required line: "As an Amazon Associate I earn from qualifying purchases". Email-link and price-display rules not verified (policies page did not load). Decision: do not join until a guide gets steady clicks on a product no brand program covers and traffic makes 3 sales in 180 days realistic; Raheel does the tax and sign-in. Brand programs on Awin/CJ pay 5%+ with longer cookies.

## 2026-12-17: daily run
- Published the interlock vs transfer switch guide: both-engine comparison phrase in storm season; every generator buyer needs one. Linked from five older guides/pages and it replaces two "we couldn't price the hookup" lines with a sourced range.
- Published the air purifier size guide: supports the room size calculator (biggest Bing term on the site). Linked from the calculator and the filter-cost guide.
- products.json: new `transfer-equipment` category (11 items); eight purifiers rechecked with box and quiet room sizes. Filter-cost guide CADR for two Levoits now matches Levoit's pages (closes the Dec 16 note).
- Program gap: no affiliate program checked yet for Reliance, Connecticut Electric or GenerLink. DuroMax, Power Equipment Direct and Zoro sell this gear: check their programs at the weekly review.
## 2026-12-17 EcoFlow approved on Awin (not wired yet)
Awin approved us for EcoFlow (Awin merchant 59181, email at 9:50 PM CT). Terms read from public listings, not the signed-in Awin page (Chrome was offline): Awin lists 5% commission and a 7-day cookie; EcoFlow's own page says "minimum 5%" and "up to 5%"; a third-party listing shows 8%; FlexOffers shows 4-6.4% and 7 days. Treat 5% as the floor, rates unverified. No /go/ link yet: add /go/ecoflow only after a Chrome click-test confirms the destination is ecoflow.com. Use it only where an EcoFlow product is a real pick in a guide (portable power, home battery, solar). Why: EcoFlow is the largest brand on this site; AOV is about $1,000+ per the listings, so 5% is roughly $50 per sale.
Open items: read the rate and cookie on the Awin page (needs signed-in Chrome); confirm the commission per product category.


## 2026-12-18 Pinterest API access rejected (Social Poster app)
Pinterest emailed hello@homepowerandair.com at 08:38 UTC: "we weren't able to approve your request for API access", no reason given; appeals go through a ticket under Pinterest API and Developer Tools. Decision (Raheel agreed): do not reapply, do not appeal, and do not create new Pinterest developer or business accounts (ban-evasion risk). Pinterest stays a side channel: when Chrome is on, queue 1-2 pins a day per account using Pinterest's own publish-later option, and Raheel presses Schedule on each. No Buffer. Revenue effort goes to guides and affiliate links (EcoFlow and Clearlight approved on Awin, not yet wired, need a Chrome click-test).


## 2026-12-18 EcoFlow and Clearlight wired (click-tested in Chrome)
Awin terms read on the merchant pages today. EcoFlow (59181): 5% base, page also says 5-8%; 7-day cookie; US, CA, ES, IT, EU, ZA stores only. Clearlight (101701): 5% base, 90-day cookie, media only (no coupon/cashback/code sites). Clearlight does NOT pay on Sanctuary 1-5, Sanctuary Outdoor OD2/OD5, Premieur IS-1-3, custom builds or the Plunge; it pays on the Red Light Therapy towers (Personal, Core, Full Body), Mask, CURVE Dome, Amethyst PEMF mat, HALO ONE, SUN ONE, AROMA ONE, VRT and UV Wands.
Links tested: /go/ecoflow, /go/ecoflow-delta-3-plus, /go/ecoflow-delta-pro-3, /go/ecoflow-delta-pro-ultra (Home Power) and /go/clearlight-red-light-towers (Stillwater, not used in a guide yet; the Sanctuary sauna guide pick earns nothing, so do not send it through the link). Each landed on the right page with source=aw and our publisher ID 3190435. Swapped the three EcoFlow links in best-power-station-for-home-backup to /go/ and removed a stray ?aff=149 tag that was not ours.
Fix: five build.py files now add rel="sponsored nofollow noopener" to every /go/ link (waterfilterbuyer already did).


## 2026-12-18 Pinterest posting method decided
Tested Pinterest's Create Pin tools in Chrome. Save-from-URL accepts our /pins/<slug>.jpg image but locks the destination link to the image URL, so it is not usable. The regular Create Pin page has "Publish at a later date" but needs the image uploaded from the computer. Decision (Raheel: "follow your lead"): no daily Pinterest routine; keep Pinterest as an occasional batch only, and put effort into guides and affiliate approvals. Created the board "Home Backup Power and Mini Split Guides" on the Home Power and Air Pinterest account; no pins are published.

## 2026-12-18: daily run
- Published the under-$1,000 power station guide: buying-intent page for the site's biggest commissionable brand group in storm season. EcoFlow uses tested links only (/go/ecoflow, /go/ecoflow-delta-3-plus). The picks (Anker S2000, BLUETTI AC180) follow the data and are untracked until those programs approve us.
- Published the basement dehumidifier with pump guide: AlorAir HDi65S and HDi90 carry /go/ links (about 10% on Awin).
- Crawl space guide pick (HDi90) is now cheapest at AlorAir's own store, $1,032.39, so it links /go/alorair. It earned nothing before through Sylvane.
- Next time Chrome is on: add and click-test deep links for DELTA 3, DELTA 3 Classic, DELTA 3 Max and the HDi90 product page, then swap them into these guides.
## 2026-12-18 Awin approvals check and /go/ click-test
Awin 18 Dec: EcoFlow, AlorAir Crawlspace approved; BLUETTI US pending. Alorair the dry air (124284) stays unused because it lands on the commercial site thedryair.com; /go/alorair uses mid 104549. Re-check /go/alorair after the next deploy.

## 2026-12-19: daily run
- Published Levoit vs Coway: brand comparison for the site's largest search term, feeds the room size calculator. Added the Coway Mighty2 to products.json, so it now shows in the calculator. No US program for either brand yet (Levoit is on Impact, Coway's Awin programs are UK/EU).
- Published portable power station vs generator: supports the battery vs generator calculator and uses /go/ecoflow and /go/ecoflow-delta-pro-3. The pick (BLUETTI AC180) is untracked until BLUETTI US approves us on Awin (pending). PowerSmart pays 10-15% on Awin if approved: add a link then.
- Next time Chrome is on: click-test deep links for DELTA 3 and DELTA 3 Max, which now appear untracked in two guides.

## 2026-12-20: daily run
- Published the cold climate mini split guide: big-ticket buying page ($1,363 to $3,205 units), linked from the 500 sq ft and garage guides and the mini split calculator. No mini split program has approved us yet, so links are untracked. MRCOOL DIY Direct (4%) and HVACDirect are the ones to apply to: this hub now has three guides.
- Published the cold-weather power station guide: uses /go/ecoflow-delta-pro-ultra and /go/ecoflow-delta-3-plus. The Pioneer Na and AC180 picks start earning if BLUETTI US approves us on Awin (pending).
- Linked the cold guide from the winter outage checklist and the gas furnace guide.
- Gap to close: the Solar hub still has no guide. Give it one of the next slots.

## 2026-12-21: BLUETTI US approved on Awin
- Awin emailed 21 Dec 2026 (about 02:00 CT) that BLUETTI US approved us. Awin shows 9 joined now (was 8 on 18 Dec).
- The email gives no rate, cookie or merchant ID. Awin was signed out on 20-21 Dec, so I could not read the merchant ID or terms from the directory.
- Next: when Raheel signs in to Awin, read BLUETTI US's merchant ID, rate and cookie from the Joined tab, build an awin1.com deep link, add /go/bluetti (and per-product links) to static/_redirects, click-test, then link the Pioneer Na and AC180 picks. Do not wire /go/bluetti until the merchant ID is confirmed.

## 2026-12-21: BLUETTI US wired
- Awin merchant ID 59271 (read from the merchant profile). Terms: tiered 5% to 10% commission, 30-day cookie, 45-day auto validation, 66-day average payment time. Rules: no bidding on BLUETTI or its trademarks, no direct linking in paid ads, only coupon codes BLUETTI provides, FTC disclosure.
- Added /go/bluetti, /go/bluetti-ac180, -ac70, -elite-200-v2, -elite-400, -apex-300, -pioneer-na (Awin deep links to bluettipower.com) and swapped the plain product links in 9 guides to them.
- Removed the stray "?aff=2" parameter from Elite 200 V2 links: it was a BLUETTI affiliate tag that is not ours.
- Next: click-test each /go/ link after deploy, then add BLUETTI picks to products.json "Price check" lines where missing.
- Click-test 2026-12-21 (live site): /go/bluetti-ac180 -> bluettipower.com/products/ac180 and /go/bluetti-pioneer-na -> .../sodium-ion-battery-pioneer-na, both carrying Awin tracking (utm_source=Awin, publisher 3190435). Awin pending list is now 19 (BLUETTI moved to joined, 9 joined).

## 2026-12-21
- Added Awin deep links /go/bluetti-elite-30-v2, /go/bluetti-elite-100-v2, /go/ecoflow-delta-3-max, /go/ecoflow-delta-3-classic, /go/ecoflow-delta-3000-gen4, /go/ecoflow-river-520-gen4 (same tracking format as existing EcoFlow and BLUETTI links). Why: the new bedroom power station guide recommends these models, so most table rows now earn. Click-test them at the next weekly review.
- Generac vs Kohler guide ends with "how to get 3 quotes" steps: the page to put an installer-quote box on first once a lead network (Kohler impact.com, Modernize, EnergySage) approves us.
## 2026-12-22: BLUETTI link click-tests
All seven /go/bluetti* links click-tested on the live site (home, ac180, ac70, elite-200-v2, elite-400, apex-300, pioneer-na): each lands on the right bluettipower.com page with Awin tracking (utm_source=Awin, sv_campaign_id=3190435, awc).

## 2026-12-23 (daily run)
- Published "Can a Power Station Run a Mini Split?" with /go/ (Awin) links on 7 of 10 rows (EcoFlow and BLUETTI) and a cost-per-hour-of-heat column that points readers to the 2kWh tier (Elite 200 V2, DELTA 3 Max). Why: bridges mini split readers to commissionable power stations.
- Published "Standby Generator Maintenance Cost" and linked it from the generator pillar and Generac vs Kohler page. Why: keeps generator buyers on site, and the dealer-plan section is a natural spot for installer lead gen once a network approves us.

## 2026-12-23: weekly revenue review
Found:
- Click-test of the six Dec 21 deep links. The Awin hop itself (awin1.com) could not be followed from this session: the shell proxy blocks awin1.com, us.ecoflow.com and bluettipower.com, and WebFetch only reads the destination. So this test covers the destination pages, not the tracking parameters. All six `ued=` targets are live single-product pages, none 404 and none a category page:
  - /go/bluetti-elite-30-v2 -> https://www.bluettipower.com/products/elite-30-v2-portable-power-station ("BLUETTI Elite 30 V2 | 288Wh 600W", $299.99, some colors ship early January)
  - /go/bluetti-elite-100-v2 -> https://www.bluettipower.com/products/elite-100-v2-portable-power-station ($549, out-of-stock label, ships Jan 20 for orders from Dec 22)
  - /go/ecoflow-delta-3-max -> https://us.ecoflow.com/products/delta-3-max-series-portable-power-station ($949, $1,199 list, sold out, pre-order; the page also sells the Max Plus)
  - /go/ecoflow-delta-3-classic -> https://us.ecoflow.com/products/delta-3-classic-portable-power-station (read through the same product's /collections/delta-series/ URL: "EcoFlow DELTA 3 Classic Portable Power Station", 1,024Wh, pre-order; $529 on EcoFlow's category page)
  - /go/ecoflow-delta-3000-gen4 -> https://us.ecoflow.com/products/delta-3000-gen4 ($1,499, $1,699 list, ships before Feb 10, 2027)
  - /go/ecoflow-river-520-gen4 -> https://us.ecoflow.com/products/river-520-gen-4 ($309, $569 list, pre-order mid-January; page copy dated Dec 22)
  No redirect target changed. Still open: one real click on each from Raheel's Chrome to see the Awin parameters (awc, sv_campaign_id=3190435) on the landing URL.
- BLUETTI AC180 price and stock changed: $549 with no sale price, "expected to ship in last January" (https://www.bluettipower.com/products/ac180; $549 also on https://www.bluettipower.com/collections/elite-portable-power-stations). It was $499 and our "need it this month" pick in the under-$1,000, furnace, vs-generator and pillar guides.
- Jackery Explorer 1000 v2: $559, "in stock", cart button live (https://www.jackery.com/products/jackery-explorer-1000-v2). Jackery 5000 Plus alone $3,499, pre-order, ships by Jan 8 (https://www.jackery.com/products/jackery-explorer-5000-plus-10kwh). Jackery's 3000 v2 page is now titled HomePower 3000, $1,499, sold out (https://www.jackery.com/products/explorer-3000-v2-portable-power-station).
- EcoFlow: DELTA Pro Ultra $4,399, now pre-order for early January 2027 (https://us.ecoflow.com/products/delta-pro-ultra); DELTA Pro 3 $2,799 sold out, restock TBD; DELTA 3 Plus $719 sold out, pre-order; DELTA 3 $629, orders from Dec 28 ship mid-January (https://us.ecoflow.com/collections/portable-power-stations). BLUETTI Apex 300 $1,699, out of stock, pre-order banner early February (https://www.bluettipower.com/products/apex-300-home-battery-backup). Elite 200 V2 $949, ships Jan 20.
- Anker: C2000 Gen 2 page shows no price, orders ship in 8-15 weeks (https://www.ankersolix.com/products/c2000-gen2). A Dec 20 copy of Anker's 2-3kWh category page showed $1,199.99, which we did not use because it is not today's page. S2000 $699.99, 7-13 weeks (Dec 22 copy).
- Tax credits: IRS FS-2025-05 (Aug 21, 2025) unchanged. 25D not allowed for expenditures after Dec 31, 2025; 25C not for property placed in service after Dec 31, 2025. No page touched that mentions them. https://www.irs.gov/newsroom/faqs-for-modification-of-sections-25c-25d-25e-30c-30d-45l-45w-and-179d-under-public-law-119-21-139-stat-72-july-4-2025-commonly-known-as-the-one-big-beautiful-bill-obbb
- Recalls: nothing new found. Goal Zero Yeti 3000X (CPSC 26-712, Aug 20, 2026, about 46,200 units, firmware repair) is not in our guides; the cold guide lists the Yeti 1500, a different model. https://www.cpsc.gov/Recalls/2026/Goal-Zero-Recalls-YETI-3000X-Power-Stations-Due-to-Serious-Risk-of-Injury-from-Fire-and-Burn-Hazards
- Programs (read only, nothing applied for): Jackery US is on Awin, merchant 59183, 30-day cookie (profile copy dated Oct 26; rate on a commission-groups page that was not read). Jackery's own affiliate page says "at least 5%" and lists Awin, Affiliatly, Impact, CJ and AvantLink. https://ui.awin.com/merchant-profile/59183 and https://www.jackery.com/pages/affiliate-program
- CES 2027 is in early January; Jackery sent a teaser release on Dec 21. New model names will land in the week of Jan 4-10.
- Autocomplete refused again (see topic-log.md).

Changed:
- best-portable-power-station-under-1000: quick pick moved from the AC180 to the in-stock Jackery Explorer 1000 v2; AC180 row now $549, $533 per delivered kWh, late January; nine rows re-read; DELTA 3 Max, DELTA 3 Classic and Elite 100 V2 rows now use their /go/ links; "What changed" note; price check re-dated; updated Dec 23.
- best-power-station-for-home-backup (pillar): ten of eleven rows re-read; AC180 $549 and $561 per usable kWh; DELTA Pro Ultra and Jackery 5000 Plus stock lines; HomePower 3000 name note; "What changed" note; price check re-dated; updated Dec 23. Removed two affiliate tags that are not ours (?aff=1363 on a Jackery link, ?aff=149 on an EcoFlow source link).
- AC180 price corrected in eight more guides (dated note in the first four, dated table cell in the rest): gas furnace (quick pick now the Jackery; AC180 48 cents/Wh), power station vs generator (pair $849 and $1,179; ten-year $552, $1,110, $1,172; 61 outage days), cold weather (Pioneer Na gap now $150, $30 a year), winter outage checklist, CPAP, fridge, sump, bedroom. These were corrections, not full refreshes, so their `updated` dates were left alone.
- Money: 16 plain EcoFlow/BLUETTI links in table rows of seven older guides now go through /go/ links that already existed (delta-3-plus, delta-pro-3, delta-pro-ultra, delta-3-max, delta-3000-gen4, river-520-gen4, elite-30-v2, elite-200-v2). No new redirects were created.
- products.json: AC180 549; status and checked date for Explorer 1000 v2, Explorer 3000 v2, Elite 100 V2, Elite 30 V2, DELTA 3000 Gen4, DELTA 3 Classic, RIVER 520 Gen4.
- topic-log.md: new priority list and data notes.

Watch next week:
- CES week: model renames and price moves (Jackery HomePower line, EcoFlow, Anker, BLUETTI). Re-read the pillar and under-$1,000 tables on Jan 8-10.
- Whether the Explorer 1000 v2 stays in stock and whether the AC180 returns to $499.
- January restocks: DELTA Pro 3 (TBD), Apex 300 (early February), Elite 200 V2 and Elite 100 V2 (Jan 20), DELTA Pro Ultra (early January).
- Full refreshes due: gas furnace (Dec 16), winter checklist (Dec 14), sump (Dec 12), fridge and CPAP (Dec 11). Several now carry mixed dates.
- Needs Raheel: (1) Awin join request for Jackery US (59183): three of our top picks are Jackery and earn nothing. (2) One Chrome click on each of the six Dec 21 /go/ links to confirm Awin tracking on the landing URL. (3) A browser autocomplete pull; the bank is 11 days old.

## 2026-12-26 (daily run)
- Added /go/alorair-cleanshield-550 (Awin, AlorAir mid 104549, same publisher id as the existing AlorAir links) for the AlorAir CleanShield HEPA 550 row in the new basement air purifier guide. Why: AlorAir is approved on Awin at about 10%, and basement/crawl readers already reach us through the dehumidifier hub. The guide recommends it only for unfinished-basement cleanup (213W, 73.7 dBA measured by HouseFresh), not as a living-space purifier.
- New MRCOOL vs Pioneer vs Senville comparison links retailers untracked (Sylvane, HVACDirect, P.C. Richard, WebstaurantStore). MRCOOL DIY Direct (4%), HVACDirect and Sylvane programs still need applying for; that needs Raheel. Once approved, swap these rows to /go/ links.

## 2026-12-27 (daily run)
- New transfer switch guide: HVACDirect (already on our mini split program list) sells the Briggs & Stratton 071270 ($883, in stock) and 071257 ($2,171). Rows link HVACDirect untracked; if HVACDirect approves us, swap those two rows to /go/ links. Generac and Kohler switches are mostly sold through dealers and Home Depot (no program in our notes).
- New charging guide links Jackery's $269 DC-DC Alternator Charger untracked. Jackery US is on Awin (merchant 59183) and still needs Raheel's join request; once approved, the 1000 v2, 2000 v2 and alternator charger rows can become /go/ links. Possible follow-up topic: "best alternator charger for power station" (check autocomplete).

## 2026-12-29 (daily run)
- Corrected the dehumidifier calculator's capacity note: it said an old 70-pint is "roughly a newer 50-pint"; ENERGY STAR says 40-45, retailers say 50. Now shows both and links the new sizing guide. Why: a wrong conversion pushes readers to undersize, and undersized units are the top owner complaint we found (pain gap 23).
- New sizing guide sends whole-home buyers to /go/alorair-hdi65s (Awin) as the cheapest low-temperature pick. Portable rows (Home Depot, Best Buy, Staples) are untracked; no program in our notes for Midea, Frigidaire, GE or hOmeLabs. Worth checking Awin/Impact for Midea US and hOmeLabs at the next review.
- New solar pillar "is solar worth it" carries the honest 3-quote steps; it's the page to put an installer-quote box on once Solar.com, EnergySage or Modernize approves us (needs Raheel to apply).

## 2026-12-30
- Published "whole house generator cost installed" (home-backup, Dec-Mar priority, installer lead-gen topic; honest 3-quote steps, no form) and "DIY mini split 110V vs 220V" (mini-splits; rows link Sylvane, where MRCOOL/Pioneer/Senville sell). Why: both stored buying-intent wordings; generator cost pages rank with undated, unsourced ranges, so dated unit-level prices plus the meter-upgrade warning is our edge.
- Linked the new guides from the generator size calculator, the mini split calculator, the worth-it and size guides, and the 500 sq ft and garage mini split guides (keeps readers moving toward the buying pages).
- Lead-gen note: the installed-cost guide is the natural home for an installer-quote box once a network (Modernize, EnergySage, Home Depot Installation on Impact) approves us.

## 2026-12-30 (weekly revenue review)
Found:
- Tax credits: IRS FS-2025-05 (Aug 21, 2025) read today, unchanged and no later dated update: 25C "will not be allowed for any property placed in service after December 31, 2025"; 25D "will not be allowed for any expenditures made after December 31, 2025". All seven places that mention them (four solar/battery guides, generator worth-it, cold-climate mini split, solar payback calculator) already say this. Nothing to correct for 2027. https://www.irs.gov/newsroom/faqs-for-modification-of-sections-25C-25D-25E-30C-30D-45L-45W-and-179D-under-public-law-119-21-139-stat-72-july-4-2025-commonly-known-as-the-one-big-beautiful-bill-obbb
- EcoFlow DELTA category page (read today): DELTA 3 Plus $719 ($799 list), DELTA 3 $629 (orders from Dec 28 ship mid-January), DELTA 3 Classic $529, DELTA 3 Max $949 ($1,199 list), DELTA 3000 Gen4 $1,499 pre-order. No price moved since Dec 23. New on the page: DELTA 3800 Gen4 $1,899 ($2,199 list), sold out, restock TBD; DELTA 3 Ultra $1,499 "will not be restocked" (neither is in our guides). https://us.ecoflow.com/collections/delta-series?view=new-filters-26
- Jackery Explorer 1000 v2 still $559 with a live cart button, no sale price (https://jackery.com/products/jackery-explorer-1000-v2). It stays the in-stock pick.
- Anker: 9to5Toys (Dec 28) has the C1000 Gen 2 at $529.99 against a $700 list, Christmas sale "slated to end soon". Our C1000 Gen 2 $530, C2000 Gen 2 $1,000 and S2000 $700 rows are sale prices that may jump; Anker's own pages were not readable today, so they were not changed. https://9to5toys.com/2026/12/28/anker-1024wh-c1000-gen2-power-station/
- CES is Jan 6-9, 2027 (media days Jan 4-5). StationArena's Dec 21 preview: BLUETTI launch event Jan 7 (Pioneer 3000 hybrid generator, Apex 300 V2, Pioneer 5000 on Indiegogo), EcoFlow TITAN 5000 Plus on US pre-order, no US price published for any CES model yet. Nothing written about them, per the maker-price-page rule. https://stationarena.com/news/ces-2027-power-stations-what-to-expect
- New model already on sale: BLUETTI Elite 200 mini (2,009.6Wh, 1,500W, 10ms UPS, 35dB claimed). BLUETTI's page shows $849 in one place and $0.00 in the buy box, ships from Jan 18; StationArena says $899. No surge, weight or warranty on the page. Not added to the database until one clean price is readable. https://www.bluettipower.com/products/elite-200-mini-portable-power-station and https://stationarena.com/new-releases (also lists Pecron F2000LFP $599, EcoFlow DELTA 4 from $1,699)
- Recalls: nothing new found. The Generac GP-series recall (CPSC 26-407, Apr 16, 2026) is already in the dual fuel guide.
- Competitor tools: Jackery and Anker run their own power calculators that only recommend their own models; StationArena keeps a dated "new and upcoming" tracker. Our edge is the cross-brand list with a dated stock note, which the calculators did not show until today.
- Not readable from this session: Google and Bing autocomplete (403 from the shell, WebFetch approval not answered), bluettipower.com AC180 and collection pages, ankersolix.com, Awin profile pages. So no AC180 re-read, no program terms read this week.

Changed:
- Calculators now earn. The power station size calculator, the run-time calculator and the air purifier calculator linked every model to the maker untracked, although 17 of them have approved Awin /go/ links. data/products.json has a new `go` field on those 17 (15 EcoFlow/BLUETTI power stations, AlorAir HDi65S and CleanShield 550); the tools use `go` when present (rel="sponsored nofollow") and say so in the text. No new redirects were created.
- Size calculator: each row now shows the dated stock note under the model name, and discontinued models (AC200L) are dropped. Why: most stations are on pre-order this winter, and a storm buyer needs the ship date more than the spec.
- Run-time calculator: a line under the result links the chosen model with its price, check date and stock note. The dropdown is keyed by model, not by watt-hours (three 1,024Wh models used to collide), and typing your own watt-hours switches it to "Enter my own".
- products.json: checked date moved to Dec 30 for the five EcoFlow rows and the Explorer 1000 v2 (prices unchanged); DELTA 3 stock note corrected from "mid to late December" to mid-January.
- Playwright on all three tools at 390px and 1280px: no horizontal overflow, no page errors (the only console errors are Google Fonts and Tag Manager, blocked in the test sandbox). Size calculator: 30 rows at the default load, 13 through /go/.
- topic-log.md: priority list for Dec 31-Jan 13.

Watch next week:
- Jan 7-10: CES prices. Add Apex 300 V2, Pioneer 3000, Elite 200 mini, DELTA 4 or TITAN 5000 Plus to products.json only from a maker page with one clear US price; then re-read the pillar and under-$1,000 tables.
- Anker prices after the Christmas sale (C1000 Gen 2, C2000 Gen 2, S2000) and the AC180 ($549, late January?): neither could be read today.
- January restocks from last week's list (Elite 200 V2 and Elite 100 V2 Jan 20, DELTA Pro Ultra early January, Apex 300 early February).
- First 30-day refreshes fall due Jan 10-16 (fridge and CPAP Dec 11, sump Dec 12, winter checklist Dec 14, gas furnace Dec 16).
- Click-test the calculator /go/ links on the live site (same redirects as the guides, so low risk).
- Needs Raheel (unchanged from Dec 23): Awin join request for Jackery US (merchant 59183, 30-day cookie; Jackery's page says at least 5%): our in-stock picks are Jackery and earn nothing. A browser autocomplete pull: the bank is 18 days old.

## 2026-12-31 (daily run)
- Published "Best Sump Pump Battery Backup System: 10 Priced" (outage-prep) and "Best Alternator Charger for a Power Station (8 Compared)" (power-stations). Both from PRIORITY 2026-12-30.
- Added three /go/ links on approved Awin programs: /go/ecoflow-800w-alternator-charger (EcoFlow 59181), /go/bluetti-charger-1 and /go/bluetti-charger-2 (BLUETTI 59271). Why: accessory buyers who already own a station convert with little friction, and these were linked untracked before. Products carry `go` fields.
- Linked the alternator guide from the power station pillar and the charging guide; the sump guide from the winter checklist (outage-prep pillar) and the sump vs power station guide.
- Jackery's DC-DC charger dropped to $259 (was $269 on Dec 27); still untracked until Raheel requests Jackery on Awin (merchant 59183).
- Sump pump brands (Basement Watchdog/Glentronics, Zoeller, Wayne, Liberty, Basepump) have no program noted here; all rows link Home Depot or retailers untracked. Worth a check at the next weekly review: Home Depot runs an Impact program.

## 2027-01-01 (daily run)
- Added /go/alorair-hdi90 (Awin deep link to AlorAir's HDi90 page) and the `go` field in products.json, so the cold-basement guide's bigger pick and the dehumidifier calculator link through our approved AlorAir program. Why: the HDi90 is now a named pick and was linked untracked.
- New cold-basement guide leads with the AlorAir HDi65S (/go/) as the pick on specs (33.8°F rating, pump, price), not on commission; Aprilaire and Santa Fe stay in the table untracked.
- Net metering guide ends with honest 3-quote steps (no form), per the Solar section; it's a lead-gen candidate once an installer-quote network approves us.
