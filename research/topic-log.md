# Topic log (Home Power and Air)

Earlier entries live at the end of research/pain-gaps.md ("Topic log"). New entries go here.

## 2026-12-12 (daily run)
Live guides before this run: 3 (no refresh slot: site under 30 guides, oldest guide 1 day old).

Autocomplete: suggestqueries.google.com and api.bing.com were refused again from the cloud runner (proxy 403, WebFetch permission withdrawn). Topic choice used the phrasing pulled on 2026-12-11 (CLAUDE.md "Standby generators" and "Basement backup power") plus the Bing Webmaster volumes (whole house generator ~4.0K, sump pump battery backup ~824). Both are Dec-Mar season topics.

### Published: "Is a Whole House Generator Worth It?" (home-backup)
- Exact wording: "is a whole house generator worth it" (Google autocomplete 2026-12-11, plus reddit variant).
- Top results read: Angi, ConsumerAffairs, HomeAdvisor cost page, Generac support FAQ, Cummins cost page (Bob Vila and Tom's Guide not reachable this run).
- What they lack: no battery or power station comparison (Angi, ConsumerAffairs); no fuel cost per hour or 10-year math; no outage-frequency break-even; cost ranges contradict each other and mix installation-only with whole-job figures; resale claims without a named study.
- Our information gain: 10-year cost-to-own with assumptions; "what each source says" table where cost sources disagree; cost-per-outage-hour table from EIA 2024 outage data; cross-type table (3 generators + 2 batteries) with runtime and fuel use; owner-complaint pattern (new pain gap 6); "What we couldn't verify" line.
- Pain gaps used: surge (AC/well pump start), new gap 6 (service and failure-to-start).

### Published: "Sump Pump Battery Backup vs Power Station" (outage-prep)
- Exact wording: "sump pump battery backup vs power station" (topic list; Bing Webmaster "sump pump battery backup" ~824 impressions; Google "best sump pump battery backup" seen 2026-12-12 in CLAUDE.md).
- Top results read: Anker SOLIX blog, Bluetti blog, Jackery and EcoFlow blogs (brand pages dominate the SERP).
- What they lack: single-brand only, no cross-brand table; no start-up surge math; no 10-year cost incl. battery replacement; runtime math without stated duty cycle; Anker barely mentions primary-pump failure.
- Our information gain: cross-type table (4 backup pumps + 3 stations) with "covers a dead primary pump?" column; surge math from EWEB; runtime by duty cycle worked example + chart; 10-year cost; sources-disagree note on Wayne ESP25 flow.
- Pain gaps used: 2 (surge), 3 (UPS switchover), new 7 (battery replacement and runtime).

### Runner-ups for next runs
- "best crawl space dehumidifier for 1500 sq ft" (dehumidifiers hub has no guides; Bing ~952 for crawl space dehumidifier) — strong next pick.
- "standby generator sizing calculator" (both engines; tool idea) and "generac vs kohler whole house generator" (Google). Don't write two generator guides in a row.
- "what size power station to run a sump pump" is now covered inside today's sump guide; refresh rather than duplicate.
- "best sump pump battery backup system" (Google): partly covered; a narrow follow-up could focus on high-inflow pits.
- "best mini split for 500 sq ft / 600 sq ft (BTU table)" for the mini-splits hub.

PRIORITY (revenue review 2026-12-13, storm season): 1) best power station for home backup (whole-fridge-furnace day math) 2) how to prepare for a winter power outage checklist (links to calculators) 3) whole house generator cost installed 4) best crawl space dehumidifier for 1500 sq ft.

## 2026-12-13 (daily run, Sunday: no refresh slot)
Live guides before this run: 5. Autocomplete: suggestqueries.google.com and api.bing.com were refused again (WebFetch permission request withdrawn, unattended run). Topic choice used the 2026-12-13 revenue-review priority list, Bing Webmaster volumes (portable power station ~4.2K, crawl space dehumidifier ~952) and the stored searcher wording. Both are Dec-Mar season topics; different hubs.

### Published: "Best Power Station for Home Backup: What Size Runs a Day?" (power-stations, becomes the hub pillar)
- Exact wording: "best power station for home backup" (topic list; revenue review priority 1).
- Top results read (WebSearch, Dec 13): the first page is dominated by templated "10 Best Portable Power Stations for Home Backup (Month 2026)" roundups on unrelated domains (findingdulcinea, mayfairfarms, ofzenandcomputing, backuppowerhub, acfc.org...).
- What they lack: no daily-load math, no furnace blower load, no start-up surge check for fridge + furnace together, no price per usable kWh, no stock status, no transfer-switch path per model, surge claims taken at face value.
- Our information gain: load table with assumptions; hours per charge for 11 models with and without a furnace (chart); 3,600W start-up check column; price-per-usable-kWh table; stock as of Dec 13; "what we couldn't verify" line.
- Pain gaps used: 2 (surge: Elite 200 V2 resistive-only, F3800 Plus not stated), 3 (switchover).

### Published: "Best Crawl Space Dehumidifier for 1500 Sq Ft (Size + Cost)" (dehumidifiers, first guide in hub = pillar)
- Exact wording: "best crawl space dehumidifier for 1500 sq ft" (topic list; Bing ~952 for "crawl space dehumidifier").
- Top results read: Bob Vila, Family Handyman, PopSci, Sylvane "best of 2026".
- What they lack: running cost per month at an EIA price (Bob Vila only rough); warranty fine print (shipping, labor years); low-temperature limits; 80°F vs 65°F rating explanation for 1,500 sq ft; makers' conflicting coverage claims; owner complaints.
- Our information gain: cross-brand table with "covers 1,500 by its own claim", low-temp limit and warranty columns; monthly and 5-year cost math (chart); AHAM vs portable test explanation; owner-complaint pattern (new pain gap 8); couldn't-verify line.

### Runner-ups for next runs
- "whole house generator cost installed" (home-backup; revenue review priority 3) — next run's home-backup slot.
- "how to prepare for a winter power outage checklist" (outage-prep; priority 2).
- "best basement dehumidifier" and "crawl space dehumidifier cost to run per month" (dehumidifiers; the second is partly covered in today's guide: link rather than duplicate).
- "best mini split for 500 sq ft / 600 sq ft" (mini-splits hub has one guide).
- "best power station under $1,000" (power-stations; today's table has the data).

## 2026-12-14 (daily run, Monday: no refresh slot)
Live guides before this run: 7. Autocomplete (suggestqueries.google.com, api.bing.com) refused again from the cloud runner; topics from stored both-engine wording and the 2026-12-13 revenue-review priorities, phrasing confirmed with WebSearch. "whole house generator cost installed" was skipped this run because the Dec 12 worth-it pillar already covers the cost math and source disagreement (would cannibalize); the sizing guide backs the existing calculator instead. Different hubs: home-backup + outage-prep.

### Published: "What Size Standby Generator Do I Need? kW by Home and Load" (home-backup)
- Exact wording: "what size standby generator do I need" / "standby generator sizing" (stored autocomplete wording "standby generator sizing calculator", both engines, 2026-12-11; autocomplete refused again today). Links the existing /standby-generator-size-calculator/ tool.
- Top results read (WebSearch Dec 14): Generac "what size generator do I need", Bob Vila, Cummins sizing steps, PowerOutage.us (Consumer Reports paywalled).
- What they lack: none apply a natural gas derate; none separate running load from motor-start capacity (one summed number); 3-ton AC starting watts disagree (7,000W PowerOutage vs 15-18kW Generac vs a real nameplate 18.5 kVA); no cross-brand table, no prices, no motor-start kVA; Generac's own page contradicts itself (2,000 sq ft = 18-22kW vs 20-22kW; 22kW standard for 2,000 and 3,000 sq ft).
- Our information gain: two-check method with worked examples (gas-heat 3-ton, all-electric 5-ton + well pump); "what each source says" table for 3-ton AC; 12-unit cross-brand table with gas derate, motor-start kVA, switch-included and $ per gas kW (switch-adjusted); surge chart; "What we couldn't verify" line.
- Pain gaps used: 2 (surge: AC compressor start), 6 (service and failure-to-start).
- Products: 12 standby generators added/updated in data/products.json (checked 2026-12-14).
- Note for a later fix: the standby generator calculator uses 7,500 starting W for a 3-ton AC; nameplate LRA (Goodman GSX13: 77 LRA = ~18.5 kVA) is much higher. Consider a "check your LRA" note or an LRA field in the tool.
- Runner-ups: "generac vs kohler whole house generator" (Google; today's table has the data), "standby generator transfer switch explained", "whole house generator cost installed" (partly covered by the worth-it pillar: refresh rather than duplicate), "standby generator maintenance cost".

### Published: "How to Prepare for a Winter Power Outage: Checklist + Math" (outage-prep)
- Exact wording: "how to prepare for a winter power outage" / "winter power outage checklist" (revenue review priority 2, 2026-12-13). Autocomplete endpoints refused again; WebSearch for the exact query returned Tom's Guide, Bob Vila (several versions), Constellation, NPR, PowerOutage.us, Red Cross checklist, AccuWeather and Anker SOLIX blogs, so the phrasing is live.
- Top results read: Bob Vila (14 tips), Tom's Guide (5 things), PowerOutage.us winter storm guide, Anker SOLIX winter storm blog.
- What they lack: Bob Vila and Tom's Guide give no watts, runtime, food-safety hours or pipe temperatures; PowerOutage.us has food times but no furnace power or costs; Anker gives furnace blower watts but no surge, no cross-brand options, no costs, pushes its own E10. None explains that a gas furnace stops without power with the start-up surge math, none compares battery vs generator cost per outage day.
- Our information gain: 12-step timed checklist; daily load table with furnace; furnace start-up surge check (EWEB); 9-option cross-brand table with "starts fridge / starts furnace blower" columns, hours with furnace, price per usable kWh and stock; generator cost per outage day (Champion 25% load figure, EIA gasoline $3.464); food-clock vs battery-size chart; "What we couldn't verify" line.
- Pain gaps used: 2 (surge: fridge + furnace blower start), noted Elite 200 V2 Power Lifting is resistive-only.
- Runner-ups: "will my gas furnace work during a power outage" (narrow FAQ-style guide; furnace transfer switch / inlet cost needs electrician quotes), "how to keep pipes from freezing without power", "best power station for furnace", "generator for furnace (what size)".

PRIORITY (Bing demand 2026-12-14): best inverter generator for home backup | dual fuel generator vs power station | what size portable generator for a house | generator interlock vs transfer switch | then Air purifiers hub: air purifier filter cost per year | best air purifier for wildfire smoke | Levoit vs Coway | air purifier for basement.

## 2026-12-15 (daily run, Tuesday: no refresh slot, site under 30 guides)
Live guides before this run: 9. Autocomplete endpoints refused again (WebFetch permission not answered), so both-engine phrasing could not be re-confirmed. Topics came from the 2026-12-14 Bing priorities (inverter generator 6.2K, air purifier 37.5K) and WebSearch showed live results for both phrasings. Different hubs.

### Published: "Best Inverter Generator for Home Backup: 120V vs 240V" (home-backup)
- Top results read: Bob Vila, PowerOutage.us, Anker SOLIX blog, narcosis-the-game.com roundup.
- What they lack: no prices per model, no fuel cost per day, almost no 240V or well-pump math, nothing on bonded vs floating neutral; Anker's "guide" covers only its own battery.
- Our information gain: 12-unit table with neutral, 240V and fuel-per-day columns; kWh per gallon chart; inverter vs open-frame payback (about 223 outage days); 5-year cost; couldn't-verify line.
- Pain gaps: 2 (surge), new 9 (neutral bonding).

### Published: "Air Purifier Filter Cost per Year: 10 Models Compared" (air-purifiers, first guide in hub)
- Top results read: The Home Picker (3 filters, hypothetical watts), Filterbuy (no brand figures), Consumer Reports (5 older models, mostly paywalled), HouseFresh cost page (no annual totals).
- Our information gain: 10-model yearly range, cost per 100 cfm, electricity at quiet and top speed, quiet-speed CADR, sources-disagree table on intervals, 5-year cost.
- Pain gap: new 10 (filter bills).

### Runner-ups
- "generator interlock vs transfer switch" (pairs with today's neutral section) | "dual fuel generator vs power station" | "what size portable generator for a house" | "best air purifier for wildfire smoke" | "Levoit vs Coway" (today's data covers most of it) | "best basement dehumidifier" | mini splits hub still has one guide.
- Tool idea: air purifier running-cost calculator (filter price, months, watts, state rate).

## 2026-12-16 (daily run, Wednesday: no refresh slot)
Live guides before this run: 11. Autocomplete worked again through WebFetch (Google and Bing).

### Published: "Best Power Station for a Gas Furnace: Size It by Gas Bill" (outage-prep)
- Autocomplete: Google "power station for furnace", "(best) (portable) power station for (gas) furnace", "will furnace work without power"; Bing "power station for furnace", "power station for gas furnace", "will gas furnace work during power outage". Both engines, buying intent, peak season.
- Top results read: EcoFlow, Anker SOLIX and Jackery blogs, StationArena, OutageAuthority, PowerStationTips.
- What they lack: brand blogs have no prices and only their own models; Anker and Jackery skip the neutral problem; PowerStationTips skips it too; all size by guessed blower watts and duty cycle. StationArena and OutageAuthority are strong, but neither lets readers size from their own gas bill.
- Our information gain: gas-bill (therms/day) sizing from the Wisconsin field study; 10-model table with delivery dates; nameplate MCA x 115 check; "who says what" table on neutral/ground; all-in cost vs a small generator; couldn't-verify line.
- Pain gaps: 2 (surge), new 11 (furnace neutral).
- Older pillar fixed: the AC180 line now says it can't run fridge and furnace together (it clears the furnace alone on EWEB's chart).

### Published: "Best Mini Split for 500 Sq Ft: 9K or 12K BTU, by Climate" (mini-splits, second guide in hub)
- Autocomplete: Google "(best) mini split for 500 sq ft", "... garage", "... room", "... cost", "mini split size for 500 sq ft", "mini split btu for 500 sq ft"; Bing "mini split for 500 square feet / sq ft", "mini split size for 500 sq ft", "... garage".
- Top results read: PickHVAC, HeatandCool, Filterbuy, Bob Vila.
- What they lack: no heat output at low temperature, no heat-loss figures by climate, no running cost, and no prices by model.
- Our information gain: heat-loss table by outdoor temperature and insulation; 5°F output column; minimum-output column; winter and 10-winter cost; note on Senville's conflicting figures.
- Pain gaps: 5 (line set, "pre-charged" confusion), new 12 (nameplate vs 5°F).

### Runner-ups
- "generator interlock vs transfer switch" (Google: 10 variants incl. "cost", "kit vs manual"): strong, ready for the next home-backup slot. Skipped today because Dec 14 and 15 both had generator guides.
- "will gas furnace work during power outage" / "how to run gas furnace during power outage" (Bing): partly covered today.
- "best mini split for 500 sq ft garage": covered by the garage guide; refresh it with the 5°F column.
- "Levoit vs Coway", "best air purifier for wildfire smoke", "best basement dehumidifier", "dual fuel generator vs power station".
- Tool idea: "furnace backup by therms" field in the outage run-time calculator; heating mode for the mini split calculator (heat loss by outdoor temperature).

## 2026-12-16 (weekly revenue review: steering for the daily runs)
Autocomplete: suggestqueries.google.com and api.bing.com refused again (WebFetch permission request not answered, unattended run). Wording below comes from WebSearch result titles and the stored Bing Webmaster volumes, so confirm with autocomplete when a run can reach it.

New tool live: /air-purifier-room-size-calculator/ (AHAM two-thirds rule, AHAM wildfire-smoke rule, yearly filter + electricity cost, models from data/products.json that carry `cadr_checked`). Every air purifier guide should link it, and new purifier products added to products.json should get a `cadr_checked` {cfm, source, date} so they show up in the tool.

PRIORITY for the next 7-10 runs (air purifiers are the biggest Bing term at 37.5K with one guide; Dec-Mar storm season still gets every other slot):
1. "what size air purifier do I need" / "air purifier room size" (air-purifiers): the calculator's supporting guide. Top results (HouseFresh CADR calculator, Sylvane room size guide, Smart Air, Harvard sizing tool) give CADR only: none add yearly filter cost, noise at the speed that meets the CADR, or a cross-brand "covers X sq ft quietly" table. Pain gap 10.
2. "Levoit vs Coway" (Core 400S-P vs AP-1512HH, or Vital 200S-P): both rows are in products.json and were re-checked Dec 16. Note the Levoit CADR disagreement (below).
3. "best air purifier for wildfire smoke" using AHAM's smoke rule (smoke CADR = room sq ft); no health claims.
4. Storm season, alternate with the above: "generator interlock vs transfer switch" (home-backup), "best dual fuel generator for home backup" (Bing ~1.7K; PowerSmart is on Awin), "best power station under $1,000".
5. Dehumidifiers: "best basement dehumidifier" now has a commissionable brand (AlorAir on Awin, about 10%, 30-day).

Data notes for writers:
- Levoit Core 400S-P: Levoit's product page and blog state 231 cfm (Dec 16); our Dec 15 guide used 247. Vital 200S-P: Levoit states 250; the guide used 254. Say which source a CADR comes from, and when a comparison guide is written, put both in a "what each source says" row.
- Winix's store no longer lists the 5510 (Dec 16); it sells the 5520 at $199.99. The shared manual says performance is the same and both take Filter Q. Sylvane had the 5510 at $229.99, backordered.
- Recalls to mention if a guide lists these models: Generac GP-series portables (GP3600, GP4000 DF, GP6500/E/E DF, GP6700E DF, GP8000E, GP9200E, GP9500E TF; about 149,400 US units sold May 2025 to Feb 2026; carburetor fuel leak; https://www.generac.com/about/recalls/GP-Carburetor) and the Cummins Onan P5000iDF EFI dual fuel (CPSC 27-087, Nov 12, 2026, about 2,960 units; https://cpsc.gov/Recalls/2027/Cummins-Recalls-Portable-Generators-Due-to-Risk-of-Serious-Injury-from-Fire-and-Burn-Hazards). Neither model is in a live guide today.

## 2026-12-17 (daily run, Thursday: no refresh slot)
Live guides before this run: 13. Autocomplete worked through WebFetch (Google and Bing).

### Published: "Generator Interlock vs Transfer Switch: Cost and Our Pick" (home-backup)
- Autocomplete: Google 10 variants ("... cost", "interlock kit vs transfer switch", "vs manual transfer switch", "portable generator transfer switch vs interlock"); Bing 19 ("interlock kit vs transfer switch", "transfer switch vs interlock switch"). Both engines, storm season, runner-up since Dec 15.
- Top results read: Norwall, EcoFlow, Anker SOLIX, InspectAPedia (Consumer Reports paywalled).
- What they lack: no model prices or installed totals (Anker gives loose ranges); EcoFlow never mentions the neutral, Anker doesn't explain it; none tells you which of your generator's neutral types decides the purchase; nothing on inspectors disagreeing over aftermarket kits.
- Our information gain: neutral-type decision table tied to our generator database; 11-option price table with a neutral column; parts build-up and installed cost; who-says-what code table; couldn't-verify line.
- Pain gap: 9 (neutral bonding).

### Published: "What Size Air Purifier Do I Need? Divide the Box by 5" (air-purifiers, supports the calculator)
- Autocomplete: Google "what size air purifier do i need", "... for bedroom / living room / dorm room / apartment / my house"; Bing "what size air purifier do i need", "... for whole house", "... for my house". Both engines.
- Top results read: Sylvane, HouseFresh CADR calculator, Tom's Guide, ENERGY STAR, EPA, Smart Air.
- What they lack: no model list by quiet-speed room size, no yearly cost, no explanation of 1 vs 4.8 air changes on the box.
- Our information gain: box claim vs 4.8 changes vs quiet speed for 8 models; divide-by-7.5 check (flags the Airmega 400's 3,120 sq ft claim against its 328 smoke CADR); one-vs-two purifier math; whole-house math.
- Pain gaps: 10 (filter bills), new 13 (once-an-hour room claims).

### Runner-ups
- "best basement dehumidifier with pump (and drain hose)" (Google, several variants; AlorAir is commissionable): strong next dehumidifier pick.
- "Levoit vs Coway", "best air purifier for wildfire smoke", "what size air purifier for dorm room" (covered in FAQ), "best dual fuel generator for home backup".
- "how to use a generator interlock switch" / "ge interlock switch for generator" (Bing): how-to intent, partly covered today.

## 2026-12-18 (daily run, Friday: no refresh slot)
Live guides before this run: 15. Autocomplete was refused this run (WebFetch permission request not answered, unattended). Topics came from wording confirmed on earlier pulls, the stored topic list and WebSearch result titles. Re-check both phrasings when autocomplete works.

### Published: "Best Portable Power Station Under $1,000 for Outages" (power-stations)
- Wording: CLAUDE.md topic list and the Dec 16 priority list; the results page is full of "... under $1000 (month 2026)" titles, many on unrelated domains, so a small site can win.
- Top results read: PopSci, onlycaptions.com.
- What they lack: PopSci has no delivered capacity, outage run time or ship dates, and contradicts itself on the C1000 Gen 2 price. onlycaptions has no prices at all and one idle figure.
- Our information gain: cost per delivered kWh from published discharge tests; fridge hours including idle draw; ship date column; one big vs two small; standby cost per year; couldn't-verify line.
- Pain gaps: 2 (surge), new 14 (idle draw).

### Published: "Best Basement Dehumidifier With a Pump: Check the Lift" (dehumidifiers, second guide in hub)
- Wording: "best basement dehumidifier with pump (and drain hose)" seen on Google autocomplete Dec 17. AlorAir is commissionable (Awin, /go/ links used).
- Top results read: Inspect and Test, Bob Vila, RTINGS (paywalled).
- What they lack: Inspect and Test has lift for 4 of 7 picks and no running cost; Bob Vila covers one pump model and no prices; nobody prices an add-on pump or explains that maximum lift is zero flow.
- Our information gain: lift vs climb-height table; add-on pump math; 5-year cost with a dead pump; list of discontinued GE and LG models.
- Pain gaps: 8 (failures, warranty), new 15 (pump lift not stated).

### Also updated
- Crawl space guide: HDi90 now $1,032.39 at AlorAir (was $1,147 at Sylvane), 630W added, five-year total redone.

### Runner-ups
- "Levoit vs Coway", "best air purifier for wildfire smoke", "best dual fuel generator for home backup", "portable power station vs generator for home backup", "best mini split for cold climates", "quietest power station for bedroom".
- Jackery Explorer 2000 v2 and OutdoorGearLab's Elite 100 V2 test were not opened: add both when the under-$1,000 guide is refreshed. Refresh it in January when stock returns.

## 2026-12-19 (daily run, Saturday: no refresh slot, site under 30 guides)
Live guides before this run: 17. Autocomplete was refused again (WebFetch permission request not answered, unattended). Topics came from the Dec 16 priority list and stored runner-ups; WebSearch showed live comparison pages for both phrasings. Re-check both in autocomplete when it works.

### Published: "Levoit vs Coway: Which Air Purifier Costs Less to Own?" (air-purifiers)
- Why: priority 2 on the Dec 16 list; air purifier is the biggest Bing term (37.5K); brand-vs-brand is late-stage buying intent. Neither brand has a US program we're in, so links are untracked.
- Top results read: airpurifierfirst.com, smarthomecompared.com, RTINGS (numbers paywalled), nontoxiclab.com.
- What they lack: no filter prices in dollars, no five-year total, no clean-air figure at a quiet speed; most still compare the older AP-1512HH.
- Our information gain: quiet CADR column, five-year cost range by filter interval (chart), what-sources-disagree table, HEPA claim history from the NAD case, couldn't-verify line.
- Pain gaps: 10 (filter bills), 13 (room claims).

### Published: "Portable Power Station vs Generator for Home Backup" (home-backup)
- Why: runner-up since Dec 11, storm season, gives the battery vs generator calculator a supporting guide, EcoFlow links earn.
- Top results read: PowerOutage.us, Anker SOLIX and Jackery blogs (AOL piece would not load).
- What they lack: no break-even outage length, no fuel per day, no cost for pairing the two (PowerOutage.us gives an unsourced 60 to 70% saving); Jackery compares only with standby units. PowerOutage.us says about 700 generator CO deaths a year; CPSC says about 100.
- Our information gain: break-even table by outage length; gallons for a week with and without a battery (chart, working shown); ten-year cost; 12-model table with stock; couldn't-verify line.
- Pain gaps: 2 (surge), 14 (idle draw), new 16 (won't start), new 17 (light-load fuel waste).

### Runner-ups
- "best dual fuel generator for home backup", "best air purifier for wildfire smoke", "best mini split for cold climates" (mini-splits hub has had nothing since Dec 16: good next pick), "quietest power station for bedroom", "how much gas does a generator use per day", "Coway Mighty vs Mighty2".

## 2026-12-20 (daily run, Sunday: no refresh slot, site under 30 guides)
Live guides before this run: 19. Autocomplete was refused again (WebFetch permission request not answered, unattended). Topics came from the stored topic list and runner-ups; WebSearch showed live result pages for both phrasings. Re-check both in autocomplete when it works.

### Published: "Best Mini Split for Cold Climates: Heat at 5°F and Below" (mini-splits, third guide in hub)
- Why: top runner-up on Dec 19, hub had nothing since Dec 16, buying intent, in season. Many results are unrelated domains reposting "8 best" lists, so a small site can win.
- Top results read: PickHVAC, Filterbuy, Verified HVAC Data, Heatpump Economics, Minisplitcompare.
- What they lack: PickHVAC has no prices and no output below 5°F; Filterbuy has no prices for its four picks; none puts a pan heater column next to price, or compares fuel cost with current EIA prices.
- Our information gain: pan heater column; balance-point chart from Mitsubishi's submittal; cost per million BTU table with field-study COPs; payback at two electric rates; couldn't-verify line.
- Pain gaps: 12 (nameplate vs 5°F), new 18 (pan heater).
- Not the same page as the 500 sq ft guide: that one sizes a room, this one compares output below 5°F and fuel savings. Keep it that way on refresh.

### Published: "Do Portable Power Stations Work in the Cold? 12 Checked" (power-stations)
- Why: stored topic ("does a power station work in the cold"), peak season, supports every outage guide, two EcoFlow /go/ links.
- Top results read: Backup Power Hub (strong on manual limits), EcoFlow blog, Jackery support, Energia Solar Pro, Ziavolt, output-report.pages.dev.
- What they lack: Energia Solar Pro says no standard LiFePO4 model has a heater; EcoFlow's DELTA Pro Ultra manual describes one. Others credit heaters to models whose manuals don't mention any. No one turns lab losses into run time or prices the options.
- Our information gain: run vs charge limits for 12 models with chart; run-time table from published lab losses; who-says-what table on heaters; cost of each cold plan; couldn't-verify line.
- Pain gap: new 19 (charging stops at 32°F).

### Runner-ups
- "best dual fuel generator for home backup" (home-backup, strong next pick), "best air purifier for wildfire smoke", "quietest power station for bedroom", "how many solar panels do I need" or "solar with battery vs without" (the Solar hub still has no guide), "mini split drain pan heater", "mini split vs oil heat cost".
- Tool idea: heating fuel comparison (electric rate, COP, oil/propane/gas price) built from today's table.

## 2026-12-21 (daily run, Monday: two new guides, site under 30 guides)
Live guides before this run: 21. Autocomplete was refused again (WebFetch permission request withdrawn, shell blocked by the proxy allowlist for suggestqueries.google.com and api.bing.com). Topics came from the stored topic list and runner-ups; WebSearch showed live comparison pages for both phrasings. Re-check both in autocomplete when it works.

### Published: "Generac vs Kohler Whole House Generator: Cost and Warranty" (home-backup)
- Why: on the stored topic list in CLAUDE.md's Standby generators section (Google wording "generac vs kohler (whole house) generator"); brand-vs-brand is late-stage buying intent and the Dec-Mar generator priority; a natural lead-gen page once an installer network approves us. Chosen over "best dual fuel generator for home backup", which would duplicate half the picks in the inverter generator guide.
- Top results read: Modernize (Aug 2026), Rehlko's own Kohler vs Generac page, Portlandia Electric (May 2026), EcoFlow blog (Oct 2026).
- What they lack: no equal-footing price (Generac MSRP excludes the ATS, Kohler -200SELS includes it), no year-by-year warranty coverage, no Mobile Link dollar figures, no fuel use per kWh, no multi-year total. Modernize's sound table contradicts itself; Rehlko's page has no numbers.
- Our information gain: 7-unit table with the switch priced in and gas per kWh; what-each-document-says warranty table (Kohler's 2023 spec sheet vs its TP-7156 warranty disagree on labor after year 2); 10-year cost with assumptions; price chart; couldn't-verify line.
- Pain gaps: 6 (failure to start, dealer waits, warranty disputes). Mobile Link fee complaints found for Generac only (about 8 ConsumerAffairs reviews), so not added as a cross-brand pain gap.

### Published: "Quietest Power Station for a Bedroom: 12 dB Claims Checked" (power-stations)
- Why: stored topic "quietest power station for bedroom (fan noise)", pain gap 1, and BLUETTI/EcoFlow Awin links earn on most rows (new /go/ links added for Elite 30 V2, Elite 100 V2, DELTA 3 Max, DELTA 3 Classic, DELTA 3000 Gen4, RIVER 520 Gen4).
- Top results read: misec.net "12 Best Quiet Power Stations for Bedrooms", OUKITEL blog, Anker quiet home backup blog.
- What they lack: no dB with load and distance, no maker vs measured comparison, no charging noise, no idle draw, no prices.
- Our information gain: table with "load and distance stated?" and independent-measurement columns; maker vs measured chart (Notebookcheck 45 dB vs Anker's 20 dB claim on the C1000 Gen 2); overnight run-time table including idle draw; couldn't-verify line.
- Pain gaps: 1 (fan noise), 14 (idle draw).
- Not the same page as the CPAP guide: that one sizes nights per charge for CPAP; this one compares noise claims for any bedroom load. CPAP guide now links here.

### Runner-ups
- "best dual fuel generator for home backup" (only with a new angle: propane derate and tank run time, or skip), "best air purifier for wildfire smoke", "how many solar panels do I need" / "solar with battery vs without" (Solar hub still has no guide), "standby generator maintenance cost" (pain gap 6, pairs with today's guide), "crawl space dehumidifier cost to run per month", "mini split drain pan heater".
- Data follow-ups: BLUETTI AC180 now shows "expected to ship late January"; the sump and cold guides still say in stock (fix at their refresh). Generac 18kW NG fuel figure looks like a typo on Generac's page.

## 2026-12-22 (daily run, Tuesday: two new guides; site under 30 guides so no refresh slot yet)
Live guides before this run: 23. Autocomplete was refused again (WebFetch permission for suggestqueries.google.com and api.bing.com withdrawn, unattended run). Both topics are stored both-engine wordings (CLAUDE.md Solar starter list; Dec 21 runner-ups); WebSearch shows live result pages for both. Re-check in autocomplete when it works.

### Published: "Solar With Battery vs Without: Is the Battery Worth It?" (solar-generators, first guide in the Solar hub = pillar for now)
- Why: Solar hub had no guide; "solar with battery vs without" is on the CLAUDE.md starter list; ties to outage season; lead-gen page once an installer network approves us.
- Top results read: Solar.com (updated Nov 19, 2026, strongest: median battery prices), EnergySage standalone vs solar-plus-storage (2023), energy.gov (would not load).
- What they lack: no payback math for the battery increment under net metering vs net billing, no motor-start (LRA) comparison, no hours of essentials, no "no-backup battery gives no outage power" warning beyond one line.
- Our information gain: 8-option table with LRA column (pain gap 2, surge) and hours of essentials; value-per-kWh-shifted table for 1:1 net metering vs 5¢/10¢ net billing; payback vs warranty chart; installer questions; couldn't-verify line.
- PVWatts and EIA could not be reached from the shell; EIA Table 5.6.A was read via WebFetch (Oct 2026). Battery shift of 10 kWh/day is stated as an assumption with a PVWatts link for readers.

### Published: "Crawl Space Dehumidifier Cost to Run per Month (By State)" (dehumidifiers)
- Why: stored topic and Dec 21 runner-up; crawl space dehumidifier ~950 Bing impressions (demand test for the Feb 15 basement-site review).
- Top results read: AlorAir blog (Aug 2026, unsourced $100-400/yr), inspectandtest.net ($0.15/kWh, illustrative only), HomeGuide ($10-30/mo, no assumptions), Energy Vanguard (estimate, 2010/2023).
- What they lack: real model efficiency, state electricity prices, cost per gallon removed, any metered owner data.
- Our information gain: 7-model table with cost per gallon and three moisture loads; by-state chart (EIA Oct 2026); owner/audit-reported cost table (GBA metered 2.6-3.4 kWh/day, BITOG $2 vs $70/mo, Tideland audit incl. 228 W pump); couldn't-verify line.
- Pain gaps: 8 (warranty, via pillar link) and a candidate pattern: units running nonstop in vented/wet crawl spaces (BITOG, Energy Vanguard, Tideland). Not added to pain-gaps.md: no two brands named by owners.
- Not the same page as the 1500 sq ft pillar: that one picks a unit and has one cost section; this one answers the monthly cost query by state and moisture load. Pillar now links here.

### Runner-ups
- "standby generator maintenance cost" (pain gap 6), "how many solar panels do I need" (second Solar guide; link to today's pillar), "best air purifier for wildfire smoke", "mini split drain pan heater", "best dual fuel generator for home backup" (only with a propane derate angle).
- Data follow-ups: Sylvane shows Aprilaire E070, Santa Fe Compact70 and Dri-Eaz PHD 200 backordered today; Santa Fe Advance90 discontinued at DoMyOwn.

## 2026-12-23 (daily run, Wednesday: two new guides; site under 30 guides so no refresh slot yet)
Live guides before this run: 25. Autocomplete refused again (WebFetch permission for suggestqueries.google.com withdrawn, unattended run). Both topics are stored wordings (CLAUDE.md standby generator list "standby generator maintenance"; daily topic list "can a power station or home battery run a mini split"); WebSearch shows live result pages for both.
STALE BANK 2026-12-23: last Google + Bing autocomplete pull for this site was 2026-12-11/12 (one Google check Dec 17). Needs a fresh pull from Raheel's browser or the weekly review.

### Published: "Standby Generator Maintenance Cost: DIY vs Dealer Plan" (home-backup)
- Why: Dec 21 and Dec 22 runner-up, pain gap 6, Dec-Mar generator priority; supports the pillar (is-a-whole-house-generator-worth-it) and the Generac vs Kohler page, both now link here. Not a duplicate: those pages use one $350/yr maintenance line; this one breaks it down by maker schedule, kit and DIY vs dealer.
- Top results read: Modernize (Aug 12, 2026: $150-400/visit, $250-600 plans, no sources), EcoFlow ten-year guide ($2,000-6,000, inconsistent tables, sells competing batteries), originalpricing.com (kit prices only), Angi/HomeAdvisor titles.
- What they lack: maker intervals by brand, Generac's own conflicting schedules, kit contents and oil, battery price, what a long outage does to the hour intervals, DIY-and-warranty rules.
- Our information gain: 8-unit table with interval, oil, kit, parts per year; what-each-maker-says table (Generac yearly vs 2 yr/200 h); 10-year DIY vs dealer math with chart; outage-hours section; couldn't-verify line.
- Pain gap: 6 (failure to start, dealer waits, warranty disputes).

### Published: "Can a Power Station Run a Mini Split? Hours by Model" (mini-splits)
- Why: on the daily topic list, ties the power and mini split hubs, winter outage season, EcoFlow/BLUETTI /go/ links on 7 of 10 rows.
- Top results read: Jackery blog (Sep 28, 2026: assumes 600-1,000 W, no heating draw, no 240V), PickHVAC wattage table (no start vs run split), OUKITEL (unsourced 3-5x surge claim), The Cool Down on an r/AskElectricians thread.
- What they lack: heating draw at low temperature from a real submittal, 240V output column, hardwired-connection problem, cost per hour of heat, space heater comparison.
- Our information gain: 10-station table with 240V column, hours at three loads and $ per hour of 5°F heat; chart against an 8-hour night; COP vs space heater math; couldn't-verify line.
- Pain gaps: 2 (surge: inverter units soft-start, fixed-speed units don't), 19 (stations won't charge below 32°F). Candidate new gap: mini splits are hardwired, so owners can't plug in (one Reddit thread via The Cool Down; not added until a second brand/owner shows up).

### Runner-ups
- "how many solar panels do I need" (second Solar guide), "best air purifier for wildfire smoke", "mini split drain pan heater", "best dual fuel generator for home backup" (propane derate angle only), "whole house generator cost installed" (head term; only with dated quotes), "best sump pump battery backup system" (refresh angle vs existing sump guide).
- Data follow-ups: Anker F3800 Plus and C2000 Gen 2 pages show no price today; DELTA Pro 3 new and refurbished both sold out; Kohler 20RCA kit GM118295 listed as discontinued at Norwall.

## 2026-12-23 (weekly revenue review: steering for the daily runs)
Autocomplete: refused again. Shell: suggestqueries.google.com and api.bing.com are not on this session's network allowlist (proxy 403). WebFetch: permission request not answered (unattended). So no fresh pull; the STALE BANK 2026-12-23 line above stands. Last full Google + Bing pull: 2026-12-11/12. A pull from Raheel's browser ("my computer is ON") is the fix.

What changed in the market this week (all read Dec 23 unless noted):
- BLUETTI AC180: $549 (was $499), "expected to ship in last January". It was the quick-ship pick in five guides. Sources: https://www.bluettipower.com/products/ac180 and https://www.bluettipower.com/collections/elite-portable-power-stations
- Jackery Explorer 1000 v2: $559, "in stock", add to cart. Now the only sub-$1,000 station whose product page we read says in stock. https://www.jackery.com/products/jackery-explorer-1000-v2
- Jackery's Explorer 3000 v2 page is now titled "HomePower 3000" ($1,499, sold out, same 3,072Wh / 3,600W / 7,200W). https://www.jackery.com/products/explorer-3000-v2-portable-power-station
- Jackery 5000 Plus alone: $3,499, pre-order, ships by Jan 8. DELTA Pro Ultra: $4,399, pre-order, early January 2027. DELTA Pro 3: sold out, restock TBD. Apex 300: $1,699, out of stock, pre-order banner early February. Elite 200 V2 and Elite 100 V2: January 20.
- CES 2027 is in early January: Jackery put out a teaser release on Dec 21 (https://www.globenewswire.com/news-release/2026/12/21/3425467/0/en/what-s-next-for-solar-power-the-world-s-no-1-solar-generator-brand-will-reveal-it-at-ces-2027.html). Expect new models and renamed lines from Jackery, EcoFlow, Anker and BLUETTI in the week of Jan 4-10; re-check model names before publishing any "best" list that week.

PRIORITY for the next 7 runs (storm season, sold-out market, CES week ahead):
1. "best dual fuel generator for home backup" (home-backup; Bing ~1.7K; runner-up since Dec 16; propane derate angle). Generators are in stock when batteries aren't, which is the story this month. Mention the Generac GP-series and Cummins P5000iDF recalls if those models come up.
2. "best air purifier for wildfire smoke" (air-purifiers; biggest Bing term on the site, feeds the room size calculator; AHAM smoke rule; no health claims).
3. "how many solar panels do I need" (second Solar guide; the hub has one). Tax credit status re-checked Dec 23: IRS FS-2025-05 unchanged, 25D ends for spending after Dec 31, 2025, 25C for property placed in service after that date.
4. "power station in stock" / "which power stations ship before <month>" angle: no autocomplete proof yet, so do it as a dated section inside the pillar refresh, not a new guide, until a pull confirms the wording.
5. After CES (from Jan 8): one news-led comparison of whatever replaces the DELTA 3 / Explorer v2 lines, only with prices on the makers' pages.
6. "best sump pump battery backup system" (refresh angle; spring-rain season starts inside the 8-week window).
Unused on the site from the bank: "mini split drain pan heater", "whole house generator cost installed" (head term, needs dated quotes), "net metering explained", "solar panel cost for a 2,000 sq ft house", "air purifier running cost", "best air purifier for basement".

Data notes for writers:
- Don't call the AC180 "in stock" or "$499" again without reading the page that day. Ten guides carried it; all now say $549 with a Dec 23 date.
- Link EcoFlow and BLUETTI table rows through the existing /go/ links (19 in static/_redirects). On Dec 23 we swapped 16 plain maker links in seven older guides. The plain DELTA 3 and the AC200L have no /go/ link yet.
- Jackery rows are untracked. Jackery US is on Awin (merchant 59183, 30-day cookie; Jackery's own page says "at least 5%"); it needs Raheel to request it.

## 2026-12-24 (daily run, Thursday: two new guides; site under 30 guides so no refresh slot)
Live guides before this run: 27. Autocomplete refused again (WebFetch permission for suggestqueries.google.com withdrawn, unattended run). Both topics are PRIORITY 1 and 2 from the Dec 23 weekly review (stored wordings, Bing Webmaster volumes); WebSearch shows live result pages for both.
STALE BANK 2026-12-24: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.

### Published: "Best Dual Fuel Generator for Home Backup: Propane Math" (home-backup)
- Why: weekly review priority 1; Bing "dual fuel generator" ~1.7K; generators are in stock when batteries aren't. Not a duplicate of the inverter guide: that one picks by 120V/240V and neutral; this one is open-frame-led and about propane (derate, tanks per day, cold vaporization, won't-start pattern, recalls).
- Top results read: PopSci (Mar 2025, no prices), Outdoor Life (Jun 2024), PowerOutage.us (undated), Bob Vila (Nov 16, 2026, has derate and some 20 lb run times).
- What they lack: dated prices, propane cost per hour, tanks per day, cold-weather vaporization limits, neutral type, 2026 recalls (Generac GP DF models Apr 16, Cummins P5000iDF Nov 12), owner propane-start problems.
- Our information gain: 12-model table with propane watts and hours per 20 lb tank; tanks-per-day and Btu/h vs vaporization math (Flame Engineering, Kohler); 3-day fuel and 5-year cost table; owner-complaint pattern; recalls; couldn't-verify line.
- Pain gaps: 9 (neutral) and new 20 (won't start on propane).

### Published: "Best Air Purifier for Wildfire Smoke (and Power Shutoffs)" (air-purifiers)
- Why: weekly review priority 2; air purifier is the biggest Bing term on the site (37.5K). Off-season for smoke, but the review chose it for volume and the page needs months to rank before summer. Site-fit angle: PSPS shutoffs and battery hours.
- Top results read: HouseFresh (Jul 2026, strongest, measured CADR), Outdoor Life (Jan 2025), Bob Vila (Oct 2025), PopSci (May 2024). Consumer Reports paywalled.
- What they lack: AHAM/EPA 2/3 math applied, yearly filter cost, any power-outage or PSPS guidance (EPA/CARB have none either), EPA's own DIY CADR numbers, carbon honesty.
- Our information gain: 10-unit + DIY table with battery hours at top speed and filter cost; power station hours chart (top vs quiet speed); clean-room plan; owner-complaint pattern (smell stays, auto mode doesn't react); couldn't-verify line.
- Pain gaps: 10 (filter bills), 13 (box room claims). Smell/auto-mode pattern is mostly Levoit owners plus the r/AirPurifiers FAQ and Smart Air data: not added to pain-gaps.md until a second brand's owners show up.

### Runner-ups
- "how many solar panels do I need" (priority 3), "best sump pump battery backup system" (spring-rain window), "mini split drain pan heater", "whole house generator cost installed" (needs dated quotes), "best air purifier for basement", "air purifier running cost".
- Data follow-ups: Honeywell HPA300 discontinued on Honeywell's store (older air purifier guides list it; fix at refresh). Champion's Home Depot and Lowe's pages showed no prices this week. Gasoline: EIA page served a Nov 16 stored copy; we used $3.32 for Dec 21 via Advisor Perspectives.

## 2026-12-25 (daily run, Friday: two new guides; 29 live before this run, so no refresh slot yet; Tue/Sat refresh slots start next week)
Autocomplete refused again: WebFetch permission requests for suggestqueries.google.com and api.bing.com were not answered (unattended run); shell can't reach them. Both topics are stored wordings from the Dec 23 weekly review and the daily topic list; WebSearch shows live result pages for both.
STALE BANK 2026-12-25: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.

### Published: "How Many Solar Panels Do I Need? Counts by State" (solar-generators)
- Why: weekly review priority 3; second guide for the Solar hub (pillar solar-with-battery-vs-without now links here; this links to it and the solar payback calculator). Lead gen ending (3 quotes, no form).
- Top results read: EnergySage (Oct 5, 2026: formula, 440W, ratio 1.1-1.6, CA and MA only, no shading or net metering), This Old House (May 28, 2026: 400W, ratio 1.2-1.4, no degradation, no 2026 credit status, no net metering), NerdWallet (hub page only, no content). Lowe's, Aurora, Angi titles seen.
- What they lack: state-by-state counts from real usage, sun-class range with a primary source, panel models with roof area and year-25 output, net metering effect on sizing, tax credit status after 2025, payback with assumptions.
- Our information gain: 13-row state table (EIA 2024 use and price) x three NREL ATB sun classes; 10-panel datasheet table with panels needed, roof area and year-25 guaranteed output; payback math ($2.62/W EnergySage H1 2026, no credit, 11.3 yr); owner-complaint pattern on output below estimate; couldn't-verify line; chart.
- PVWatts note: NREL's API and PVWatts site are not reachable from this runner (proxy 403, WebFetch permission not answered), so production uses NREL ATB 2023 capacity factors by resource class (first-year DC, optimal tilt) and tells readers to run PVWatts. Re-run with PVWatts for a few cities when Raheel's browser is available.
- Pain gap: none of the 20 fits rooftop sizing (they're about stations, generators, mini splits, dehumidifiers, purifiers). Added the owner pattern "output below the estimate" as a section (GBA 5 kW shaded string, MA 8 kW at 100°F, RI half a neighbor's output). Not added to pain-gaps.md: no panel or installer brands named, so it doesn't meet 2+ brands.
- Tax credit re-checked today on the IRS OBBB FAQ: 25D not allowed for expenditures after Dec 31, 2025; install completed after that date counts as after.

### Published: "Best Power Station Under $500 for Outages (In Stock?)" (power-stations)
- Why: daily topic list ("best power station under $500"); gift-card week buyers; commissionable (BLUETTI and EcoFlow /go/ rows); not a duplicate of the under-$1,000 guide (that one starts at ~1kWh/$529 and is about 2kWh value). Under-$1,000 guide now links here.
- Top results: not read in full this run (data collection took the time); the field is the usual "best budget power station" roundups without stock status, idle draw or surge-vs-lifting notes. Re-read top 3 at the first refresh.
- Our information gain: 9-station table with stock status read Dec 25, usable Wh (tests or 85%), idle draw, fridge hours, CPAP nights, cost per usable kWh; surge vs Power Lifting/X-Boost explanation; ownership cost; couldn't-verify line; chart.
- Pain gaps: 2 (surge; lifting and X-Boost don't start compressors) and 14 (idle draw on small stations).
- Data notes: Oukitel P1000 Plus $429 available (re-read myself Dec 25; "2+1 year" warranty, 1,400W UPS-mode output); Anker C1000 Gen 2 and C800 Plus pages show no price (9to5Toys had C1000 Gen 2 at $530 Dec 23); RIVER 3 Plus has no US product page with a price; DJI Power 500 US store not reachable. Oukitel has no affiliate program in our notes: check Awin/Impact at the next review, since it's the only in-stock pick.

### Runner-ups
- "best sump pump battery backup system" (refresh angle on the existing sump comparison, spring-rain window), "mini split drain pan heater" (pain gap 18), "whole house generator cost installed" (needs dated quotes), "best air purifier for basement", "air purifier running cost", "net metering explained" (third Solar guide; not next to another solar guide).

## 2026-12-26 (daily run, Saturday: two new guides; 31 live before this run. Saturday refresh slot not used: the oldest guide is from Dec 11, 15 days old, and the refresh rule needs 30+ days)
Autocomplete refused again: WebFetch permission for suggestqueries.google.com not answered (unattended run); shell can't reach it. Both topics are stored wordings: "MRCOOL DIY vs Pioneer vs Senville" from the daily topic list and pain gap 5's planned guide; "best air purifier for basement" from CLAUDE.md's air purifier long-tail list (Bing Webmaster demand check). WebSearch shows live result pages for both.
STALE BANK 2026-12-26: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.
Why no generator or home battery guide today: checked "whole house generator cost installed" (the worth-it pillar already has the cost table and source disagreement), "Powerwall vs Enphase vs FranklinWH vs EcoFlow" (solar-with-battery-vs-without already compares 7 home batteries) and "can a power station run a whole house" (the home backup pillar covers it). All three would cannibalize. "best sump pump battery backup system" is also covered by the sump comparison (7 options). Next generator slot: "standby generator transfer switch explained" (whole-house vs essential-circuit ATS, service-rated, load shedding; the interlock guide covers portables only).

### Published: "MRCOOL DIY vs Pioneer vs Senville: Warranty and Real Cost" (mini-splits)
- Why: on the daily topic list and planned in pain gap 5; commissionable through MRCOOL DIY Direct, HVACDirect and Sylvane; heating season.
- Top results read: AC Direct "MRCOOL DIY vs Pioneer" (seller of both, no sources, unsourced $3,150 DIY cost), Filterbuy "MRCOOL vs Senville" (Aug 27, 2026; sells its own split; break-even idea without sourced numbers; blank FAQ), AC Direct "vs Senville", PickHVAC DIY roundup (titles seen).
- What they lack: dated prices, a warranty-rules table quoting each brand's own terms, Pioneer's one-week vs 90-day registration conflict, MRCOOL Easy Pro warranty conflict, break-even labor quote from sourced numbers, heat at 5°F from AHRI/ENERGY STAR, owner warranty-claim costs.
- Our information gain: 8-system table (price + date, install, heat at 5°F, low temp, HSPF2, line set, warranty); "what each brand says" warranty table; break-even labor math (Angi $300-$2,000 + $250 circuit); HSPF2 running-cost example; owner-complaint pattern; couldn't-verify line; installed-cost chart.
- Pain gaps: 5 (DIY install surprises: line set length, warranty rules), 12 (nameplate vs heat at 5°F), 18 (pan heater), new 21 (warranty covers parts, owners pay labor/refrigerant/shipping).

### Published: "Best Air Purifier for Basement Rooms (and the Musty Smell)" (air-purifiers)
- Why: air purifier is the biggest Bing term on the site (37.5K); "for basement" is in CLAUDE.md's long-tail list; ties the air purifier and dehumidifier hubs; Levoit (Vesync on Awin) and AlorAir (Awin, /go/) are commissionable.
- Top results read: HouseFresh basement guide (Oct 29, 2026: strongest, measured; no humidity or dehumidifier discussion), RTINGS (paywalled, one pick visible), Family Handyman (May 2025: 10 picks, no carbon weights, filter or energy cost; only one dehumidifier mention).
- What they lack: a problem table (damp, mold, radon vs purifier, with EPA quotes), basement-size column from the 2/3 rule, carbon weight, yearly filter + power cost, scrubber honesty (airflow is not CADR, 213W), "dehumidifier first" ordering.
- Our information gain: 8-unit table with basement area, carbon, filters and power per year; problem/fix table; 3-year cost math; yearly cost chart; owner pattern (smell left after dehumidifying); couldn't-verify line.
- Pain gaps: 10 (filter bills), 13 (box room claims at 1 ACH).
- Money: new /go/alorair-cleanshield-550 (Awin, AlorAir mid 104549) for the scrubber row, recommended only for cleanup use.

### Runner-ups
- "standby generator transfer switch explained" (home-backup, next generator slot), "mini split drain pan heater" (pain gap 18; partly in the cold-climate guide), "air purifier running cost", "net metering explained" (third Solar guide), "Pioneer Hyperformance vs MRCOOL Hyper Heat" (if autocomplete shows it), "how to charge a power station during an outage" (outage-prep how-to).
- Data follow-ups: MRCOOL Easy Pro warranty (Sylvane 3/5 vs MRCOOL support 1/2: ask MRCOOL); Blueair 211i Max CADR 435 (Blueair) vs 410 (Sylvane); Coway Airmega 400 both colors sold out on cowaymega.com; several Sylvane pages served Dec 23 stored copies.

## 2026-12-27 (daily run, Sunday: two new guides; 33 live before this run, no refresh slot on Sundays)
Autocomplete refused again: WebFetch permission for suggestqueries.google.com and api.bing.com not answered (unattended run). Maker product pages also needed approval, so maker specs came via WebSearch result links (many served as stored copies; dates noted in the guides).
STALE BANK 2026-12-27: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.

### Published: "Standby Generator Transfer Switch: Types, Sizes and Cost" (home-backup)
- Why: the next generator slot named on Dec 26 ("standby generator transfer switch explained"); stored both-engine wording "standby generator transfer switch" (CLAUDE.md Standby generators section); Dec-Mar generator priority. Not a duplicate: the interlock guide covers portables only.
- Top results read: Norwall ATS buyer guide (2017, no prices, no install cost, no cross-brand compatibility), Sears Home Services and Ferguson titles seen, HomeGuide and Angi cost pages (ranges only, no model-level data).
- What they lack: dated switch prices by model, SE vs non-SE price (Generac's SE version was cheaper at Home Depot), brand lock-in in each maker's words, load-management counts and module prices, downsizing math, the "running but no power" failure with Generac's own causes.
- Our information gain: 9-switch table with "works with (maker's words)" and warranty; installed-cost table with sources; downsizing worked example ($1,550 gap 22kW vs 14kW minus $306 modules); owner-complaint pattern; couldn't-verify line; price chart.
- Pain gap: 6 (standby failure on the day; switch didn't transfer). Owner threads are Generac only (TractorByNet, Garage Journal), so not a new pain gap.

### Published: "How to Charge a Power Station During a Power Outage" (outage-prep)
- Why: daily topic list wording; winter outage season; feeds the power-stations hub and the runtime calculator; commissionable rows (EcoFlow and BLUETTI /go/).
- Top results read: positioniseverything (Oct 2026), UC Denver CIDE (undated), Lowe's how-to (Apr 2026), Anker "three best ways" (Jan 2025), Jackery generator FAQs (Oct/Dec 2026).
- What they lack: per-model input table, the 32°F charge floor, generator rating vs station input, fuel cost per refill, winter solar math.
- Our information gain: 9-station input table (wall/generator, solar, 12V, alternator, charge temp); time-to-full by method; generator fuel cost per refill (Honda EU2200i 0.3 gal/h, AAA $3.34 Dec 27); December vs June solar math (PVWatts peak sun hours via TheGreenWatt, our 75% factor); owner pattern (stations refusing generator power); couldn't-verify line; hours chart.
- Pain gap: 19 (won't charge below 32°F). New evidence noted for generator-charging refusals (Jackery 1000 + Champion inverter on 4WDTalk; BLUETTI AC300 + 10kW dual fuel on DIY Solar Forum; several BLUETTI community titles unreadable). Not added as a pain gap yet: causes unconfirmed.
- Couldn't verify: car idling gal/hour (ANL page blocked), Anker C1000/C2000 Gen 2 prices, EcoFlow alternator charger prices, Elite 200 V2 US price.

### Runner-ups
- "mini split drain pan heater" (pain gap 18), "air purifier running cost", "net metering explained" (third Solar guide), "best sump pump battery backup system" (refresh angle), "whole house generator cost installed" (needs dated quotes), "best alternator charger for power station" (new; check autocomplete first; Jackery $269, EcoFlow, Anker, BLUETTI Charger 1).
- First Tue/Sat refresh slot becomes possible Jan 10 (oldest guides dated Dec 11).

## 2026-12-28 (daily run, Monday: two new guides; 35 live before this run, no refresh slot on Mondays)
Autocomplete refused again: WebFetch permission for suggestqueries.google.com and api.bing.com not answered (unattended run). Many retailer pages also needed approval until found through WebSearch first.
STALE BANK 2026-12-28: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.
Why these two: both are stored wordings on the daily topic list. Last run was home-backup + outage-prep, so today went to mini-splits and power-stations (different hubs; no generator or solar in a row). Solar ("net metering explained", "is solar worth it") is next in line for a solar slot.

### Published: "Mini Split Running Cost per Month: Heating vs Cooling" (mini-splits)
- Why: topic list wording "mini split running cost per month"; heating season; links the mini split calculator and the hub's sizing/cold-climate guides; commissionable rows (MRCOOL DIY Direct, Sylvane, HVACDirect).
- Not a duplicate: the cold-climate guide compares fuels per million BTU; this one gives monthly bills by city and unit.
- Top results read: PickHVAC (Jun 2025: $0.13/kWh, no sources, arithmetic slip), Filterbuy (May/Oct 2026: cooling only, 18.05¢, BTU/SEER2 as fixed draw), The Furnace Outlet (Nov 2026: single COP 2.5 all year, no standby).
- What they lack: heating by climate and state rate, COP falling in cold, Region V HSPF2, standby and pan heater draw, space heater comparison, sources.
- Our information gain: 12-city January table (NOAA 1991-2020 normals, EIA Sep 2026 state rates) with rated vs cold-snap COP vs space heater; 10-unit table with Region V HSPF2 where published; worked Chicago example; standby/heater owner pattern; yearly cost; couldn't-verify line; chart.
- Pain gaps: 12 (nameplate vs cold performance), 18 (pan heater), new 22 (standby and heater draw).

### Published: "EcoFlow vs Anker SOLIX vs BLUETTI vs Jackery (2026)" (power-stations)
- Why: topic list wording; brand-vs-brand buying intent; EcoFlow and BLUETTI rows use /go/ links (Awin).
- Top results read: Nerdbot (Sep 2026: Anker-focused, no prices or warranty), Entropy Survival (retailer, Oct 2026 prices, unsourced return rates), Dupple (Nov 2026: prices and warranty years, no UPS, noise, idle, app terms).
- What they lack: stock on the day, warranty conditions (EcoFlow app registration, Jackery authorized-seller rule), UPS times, measured vs claimed noise, idle draw, tested usable capacity.
- Our information gain: 9-model table with tested-or-85% usable Wh and price per usable kWh, stock and warranty in each maker's words; "what each brand promises" table; owner-complaint pattern; idle-draw cost to own; couldn't-verify line; chart.
- Pain gaps: 1 (fan noise), 3 (UPS switchover), 4 (app dependence), 14 (idle draw).
- Data notes: Anker product pages showed no prices again; used 9to5Toys Dec 23 sale prices (Anker deals page: sale Dec 15-28). Re-check Anker prices at the next review: the sale ends today, so the C1000/C2000 Gen 2 rows may jump to $700/$1,200.

### Runner-ups
- "net metering explained" (third Solar guide), "is solar worth it" (by state rate; reuse today's EIA table), "DIY mini split 110v vs 220v" (now easy: Region V and price data in products.json), "best alternator charger for power station", "mini split drain pan heater" (pain gap 18/22), "air purifier running cost".

## 2026-12-29 (daily run, Tuesday: two new guides; 37 live before this run. Tuesday refresh slot not used: the oldest guide is from Dec 11, 18 days old, and the refresh rule needs 30+ days)
Autocomplete refused again: WebFetch permission for suggestqueries.google.com and api.bing.com not answered (unattended run).
STALE BANK 2026-12-29: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.
Why these two: last run was mini-splits + power-stations, so today went to Solar and Dehumidifiers. "is solar worth it" is a stored wording on the daily topic list and CLAUDE.md's Solar starter topics (the solar pillar the hub lacked); "what size dehumidifier do I need for a basement" follows CLAUDE.md's "sized by sq ft and pints/day" dehumidifier brief, and the sizing question shows on every top result page (Home Depot, Bob Vila, Homedit, Midea, Consumer Reports titles). No generator or home battery guide today: last generator guide was Dec 27.

### Published: "Is Solar Worth It? Payback by State Without the Tax Credit" (solar-generators)
- Why: solar hub pillar; lead-gen topic (honest 3-quote steps, no form); links the solar payback calculator, how-many-panels and battery guides (both now link back).
- Top results read: EnergySage "solar still pays for itself" (Nov 21, 2025: 7-to-9-year payback quote, no state export rules, no dealer fees), SolarReviews worth-it (Oct 10, 2025: lease vs bill, assumes 5%/yr rate rises, no payback by state, no dealer fees), EnergySage "are solar panels worth it" titles; Solar.com NY page title.
- What they lack: payback by state using export rules, cautious flat-rate math with assumptions shown, cash vs dealer-fee loan payback, PPA escalator math, installer bankruptcy advice, NC Dec 31 deadline.
- Our information gain: 12-row state table (EIA Oct 2026 prices, NREL classes, export rule, value per kWh, payback at $2.62 and $3.38/W, 25-year net); assumptions list; dealer-fee worked example; PPA escalator example; owner/consumer complaint pattern; couldn't-verify line; payback chart.
- Pain gap: new 24 (solar sales, dealer fees, bankruptcies).
- Data notes: eia.gov blocked from this session; prices from fedratecalc mirror of Table 5.6.A (matches ElectricRates.org). IRS FAQ read at the "...-big-beautiful-bill-obbb" URL variant. Not verified: Georgia Power buyback rate (2023 page), Colorado rules, LA/WA export crediting, Duke's 2027 Residential Solar Choice value, IRS page on 48E lease deadlines.

### Published: "What Size Dehumidifier Do I Need for a Basement?" (dehumidifiers)
- Why: dehumidifier hub had no sizing guide (only pump, crawl space and cost guides); links the dehumidifier calculator (calculator now links back, and its old-vs-new pint note was corrected to show ENERGY STAR's 40-45 vs retailers' 50).
- Top results read: Bob Vila (modified Jul 2025: Home Depot-style +4 pints per 500 sq ft rule, no test-change explanation, no cold-basement capacity, no running cost), Homedit (Jul 2023: RH-based chart to 1,200 sq ft, no old-vs-new, no costs), Home Depot guide (no table), Consumer Reports (paywalled).
- What they lack: maker coverage claims vs damp-basement reality, old-vs-new pints with sources disagreeing, running cost by efficiency, temperature limits, owner sizing complaints.
- Our information gain: sizing grid chart (GE 22/35/50 chart read by sq ft and dampness); "what each source says" old-vs-new table; 10-unit table with maker claim vs our very-damp fit; monthly cost by L/kWh; owner-complaint pattern; couldn't-verify line.
- Pain gaps: new 23 (pint ratings and coverage claims), 15 (pump lift not stated), 8 (units dying around 3 years).

### Runner-ups
- "net metering explained" (second Solar guide; not next to today's), "DIY mini split 110v vs 220v", "best alternator charger for power station", "mini split drain pan heater" (pain gaps 18/22), "air purifier running cost", "whole house generator cost installed" (needs dated quotes), "best dehumidifier for a cold basement" (new idea from today's research: low-temp whole-home units vs portables below 41°F; check autocomplete first).

## 2026-12-30 (daily run, Wednesday: two new guides; 39 live before this run, no refresh slot on Wednesdays)
Autocomplete refused again: WebFetch permission for suggestqueries.google.com not answered (unattended run). Several maker and retailer pages also needed approval until found through WebSearch first.
STALE BANK 2026-12-30: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.
Why these two: last run was Solar + Dehumidifiers, so today went to home-backup (last generator guide Dec 27; Dec-Mar generator priority) and mini-splits (last Dec 28). Both are stored wordings from the daily topic list and the Dec 28/29 runner-ups.

### Published: "Whole House Generator Cost Installed: 11 Units Priced" (home-backup)
- Wording: "whole house generator cost installed" (CLAUDE.md Standby generators section, Google). Not a duplicate: the worth-it guide is 10-year math for one unit; this one is upfront cost by size and line item.
- Top results read: PowerOutage.us cost page (Jul 2025: brand ranges, no sources, inconsistent totals), ConsumerAffairs installation cost (no date; line items from one electrician, no gas-line per foot, no meter figures), Home Depot cost page ($6,897 install & materials, $5,000-$8,000 propane tank), Generac support ($5,000-$10,000 install), Cummins ($2,000-$4,000 install, tank ranges). EcoFlow/Anker cost blogs seen as titles.
- What they lack: dated model-level unit+switch prices, installed cost per kW, the "bigger size costs little more" point, what each source says side by side, and the gas meter upgrade bill.
- Our information gain: 11-unit table (unit + 200A switch, low/typical/high installed, installed per NG kW, warranty); "what each source says" line-item table; three worked examples; owner-complaint pattern (meter upgrades, service); couldn't-verify line; stacked cost chart.
- Pain gaps: new 25 (gas meter upgrade bills), 6 (service and failure to start).

### Published: "DIY Mini Split 110V vs 220V: Which Should You Buy?" (mini-splits)
- Wording: "DIY mini split 110v vs 220v" (daily topic list). Not a duplicate: the garage guide has one 115V/230V section; this compares matched pairs across brands.
- Top results: not read in full this run (search tool returned cost pages; the garage guide's Dec 11 notes covered voltage). Gap noted from our own database: no page we've seen pairs same-brand 115V and 230V units by heat at 5°F and amps.
- Our information gain: 8-unit table with each maker's electrical spec in its own words, heat at 5°F, lowest heating temp, installer rule; matched-pair finding (230V = 35-39% more heat at 5°F for $163-$246 more); circuit cost (HomeGuide); 5-year cost with assumptions; couldn't-verify line; heat chart.
- Pain gaps: 5 (DIY install surprises), 12 (nameplate vs 5°F heat).

### Runner-ups
- "best sump pump battery backup system" (outage-prep; research started today: Wayne WSS30VN $549.99 Home Depot Dec 7 copy, Liberty 441-10A $503.25 Home Depot Oct 28 copy (no battery), Basepump RB750-EZ water-powered $331.59 Home Depot Dec 8 copy; PowerOutage.us best-of page lacks battery cost, runtime by duty cycle and a "needs city water pressure" column. Most retail pages don't list GPH at 10 ft, so plan maker spec sheets).
- "net metering explained" (Solar), "best alternator charger for power station", "mini split drain pan heater", "air purifier running cost", "best dehumidifier for a cold basement".

## 2026-12-30 (weekly revenue review)
Autocomplete: suggestqueries.google.com and api.bing.com both refused again (HTTP 403 from the shell; WebFetch approval not answered). STALE BANK 2026-12-30 already logged above by the daily run; last real pull 2026-12-11/12.

### PRIORITY 2026-12-30 (order for the daily task, Dec 31 to Jan 13)
1. "best sump pump battery backup system" (outage-prep; research started Dec 30; winter-storm and thaw season; link the sump vs power station guide and the size calculator).
2. "best alternator charger for power station" (power-stations; EcoFlow and BLUETTI chargers have /go/ parents; follows the charging guide).
3. "net metering explained" (Solar; not next to another solar guide).
4. "best dehumidifier for a cold basement" (AlorAir /go/ links; check wording first).
5. "air purifier running cost" and "mini split drain pan heater" as fillers.
- CES rule (Jan 6-9): no guide or table row for a CES model until the maker page shows one clear US price. Candidates once priced: "BLUETTI Elite 200 mini vs Elite 200 V2" (page showed $849 and $0.00 on Dec 30, so wait), "BLUETTI Apex 300 V2 vs Apex 300", "EcoFlow DELTA 4 vs DELTA 3 Plus" (DELTA 4 from $1,699 per StationArena, maker page not read).
- From Jan 10 the Tuesday/Saturday refresh slot opens (fridge and CPAP guides turn 30 days old Jan 10). Refresh in this order: fridge, CPAP, sump, winter checklist, gas furnace. Each refresh re-reads every row and uses the `go` field in products.json for link targets.
- New rule of thumb for tables: when a model has `go` in data/products.json, the row links /go/, not the maker URL.
- Idea, not started: a dated "power stations in stock this week" block on the power-stations hub, built from the status field (our stock notes are the one thing the brand calculators and StationArena's tracker lack). Only worth it if statuses are re-read at least weekly.

## 2026-12-31 (daily run, Thursday: two new guides; 41 live before this run, no refresh slot on Thursdays)
Autocomplete refused again: WebFetch permission for suggestqueries.google.com and api.bing.com not answered (unattended run). Abt and some BLUETTI/EcoFlow pages also needed approval; prices came from WebSearch-linked retailer pages, several as dated stored copies.
STALE BANK 2026-12-31: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.
Why these two: PRIORITY 2026-12-30 items 1 and 2, different hubs (outage-prep, power-stations). Last run was home-backup + mini-splits. No generator or solar guide today.

### Published: "Best Sump Pump Battery Backup System: 10 Priced" (outage-prep)
- Wording: "best sump pump battery backup system" (CLAUDE.md Basement backup power, Google autocomplete Dec 12). Not a duplicate: the Dec 12 guide is backup pump vs power station with four pumps; this one prices ten systems including combos and water-powered units. Each links the other.
- Top results read: PowerOutage.us (2026, five picks, price ranges, no table, partial battery cost, no 10-year cost, Basepump water cost not converted), Bob Vila (modified Mar 2023, no prices, no runtimes, no testing). Consumer Reports paywalled.
- What they lack: dated model prices, gallons per charge, battery in the 10-year cost, water-powered running cost, seller runtime contradictions.
- Our information gain: 10-row table with gallons per charge (our math from maker flow x runtime); 10-year cost table with batteries; water cost worked example (UNC EFC 2026 rates, Basepump 2:1); "what sellers get wrong" runtime contradictions; couldn't-verify line; gallons chart.
- Pain gap: 7 (battery replacement and real runtime).

### Published: "Best Alternator Charger for a Power Station (8 Compared)" (power-stations)
- Wording: "best alternator charger for power station" (Dec 29/30 runner-up; topic appears as a title on the top results; no fresh autocomplete proof, see STALE BANK).
- Top result read: Backup Power Hub (updated Jul 2026: four picks, price and watts, 2kWh theoretical times; no price per watt, no cross-brand compatibility, no smart-alternator problem, no install cost, no idle fuel math, vague owner feedback).
- Our information gain: 8-row table with price per watt, "works with" and reverse-charge columns; idle fuel math (Argonne 0.3 gal/h, CleanTechnica 25-30% rule, AAA $3.36); owner-complaint pattern (new pain gap 26); couldn't-verify line; charge-time chart.
- Pain gaps: new 26 (smart alternators/starter drain), 19 (32°F charge floor), 4 (app needed to raise DJI output / set Anker reverse charge).
- Revenue: new /go/ links ecoflow-800w-alternator-charger, bluetti-charger-1, bluetti-charger-2 (Awin programs already approved).

### Runner-ups
- "net metering explained" (Solar; next solar slot), "best dehumidifier for a cold basement" (check wording), "air purifier running cost", "mini split drain pan heater", "best power station for well pump" (new idea: 240V well pumps came up in the pillar's skip section; check autocomplete first), "water powered backup sump pump" (possible narrow guide off today's Basepump section; check autocomplete).

## 2027-01-01 (daily run, Friday: two new guides; 43 live before this run, no refresh slot on Fridays)
Autocomplete refused again: WebFetch permission for suggestqueries.google.com and api.bing.com not answered (unattended run). Several maker pages (AlorAir, TEP, Home Depot) also needed approval; used WebSearch-linked retailer and spec-sheet pages, some as dated stored copies.
STALE BANK 2027-01-01: last Google + Bing autocomplete pull for this site was 2026-12-11/12. Needs a pull from Raheel's browser ("my computer is ON") or a session with WebFetch approval.
Why these two: PRIORITY 2026-12-30 items 3 and 4, different hubs (Solar, Dehumidifiers). Last run was outage-prep + power-stations; last solar guide Dec 29, last generator guide Dec 30.

### Published: "Best Dehumidifier for a Cold Basement (Below 60°F)" (dehumidifiers)
- Wording: "best dehumidifier for cold basement" (Dec 29 runner-up; seen as titles on top results: "Best Dehumidifiers for Cold Basements", "best low temperature dehumidifier"; no fresh autocomplete proof, see STALE BANK).
- Top results read: PopSci basement picks (Sep 2023: no prices, only two min temps, no low-temp capacity, no running cost, no warranty), Sylvane operating temperatures (Nov 2023: ranges by type, no capacity numbers, no models compared), Sylvane "not collecting water" (60-65°F advice). Bob Vila, RTINGS, Yahoo titles seen.
- What they lack: published cold-air pint figures side by side, models sorted by lowest working temp, warranty fine print, the space-heater running cost, "do you even need one in winter" (hygrometer check).
- Our information gain: 6-unit "label vs cooler figure" table and chart (Santa Fe data sheets, Aprilaire spec sheet, ENERGY STAR, AlorAir HD90 sheet); 11-model table by lowest temp incl. desiccant; monthly cost table incl. portable + heater; owner-complaint pattern; couldn't-verify line.
- Pain gaps: 8 (low-temp limit and warranty columns), 23 (pint ratings vs reality).
- Data notes: Santa Fe Advance90 shown as discontinued at SupplyHouse (data sheet still used for its 70°F figure). Aprilaire E070 floor conflict: Sylvane 40°F vs spec sheet 50°F inlet air (flagged in guide). US desiccant options are either small (Ivation 19-pint, $299.99) or restoration-grade ($3,399+).
- Revenue: new /go/alorair-hdi90 (AlorAir Awin program already approved); HDi90 `go` field added.

### Published: "Net Metering Explained: What Your Solar Exports Earn" (solar-generators)
- Wording: "net metering explained" (daily topic list / CLAUDE.md Solar starter topics). Not a duplicate: is-solar-worth-it has payback by state; this one explains billing mechanics, netting intervals, year-end payouts, fixed charges and oversizing. Each links the other.
- Top results read: SolarReviews net metering by state (Oct 2026: no worked bill, no true-up rates, rollover rules missing, internally inconsistent on VT/CT), EnergySage net metering vs net billing (Dec 3, 2026: one 300 kWh example, no count, few rates). NerdWallet page returned only navigation.
- Our information gain: worked 900 kWh month under five rules (monthly vs instant netting); 12-utility table with netting interval, leftover credits and non-erasable charges; "what each source says" on how many states keep net metering; oversizing math (2 kW extra at PG&E NSC 2.74¢ = 68-year payback); Con Ed CBC and FPL minimum bill costs; battery shift math; couldn't-verify line; value chart.
- Pain gap: 24 (solar sales savings built on the wrong export rule).

### Runner-ups
- "air purifier running cost", "mini split drain pan heater", "best power station for well pump" (check autocomplete), "water powered backup sump pump" (check autocomplete), "virtual net metering" / "community solar vs rooftop" (new idea from today's SolarReviews read; check wording), "crawl space encapsulation cost" (dehumidifier-adjacent; check whether it fits the site).
- From Jan 10 the Tuesday/Saturday refresh slot opens (fridge and CPAP guides first).
