# Home Power and Air: pain gaps (researched 2026-12-11)

Method: owner complaints that recur across several brands, from owner forums (DIY Solar Forum, brand communities, motorhome and radio forums), app-store reviews, tested reviews (StorageReview) and brand explainers. Summarized in our own words; links are evidence. Never present these as our testing.

## 1. Fan noise at night (CPAP and bedroom use)
- Evidence: owners report fans running for the whole recharge on Bluetti units even when the brand said they shouldn't (https://www.motorhomefun.co.uk/forum/threads/any-fan-noise-from-ecoflow-portable-power-stations.266761); "still noisy even in silent mode" on a Bluetti EB3A (https://community.bluettipower.com/t/eb3a-buying-advice/4851); CPAP buyers comparing EcoFlow and Bluetti worry about noise and nights per charge (https://diysolarforum.com/threads/tell-me-about-delta-ecoflow-1300-noise-and-lack-of-support.9058/post-97440). Brands publish noise only sometimes (EcoFlow DELTA 3 Plus "<30 dB at 600W", Jackery 1000 v2 "30 dB", Bluetti AC180 "45 dB in silent charging", all on maker pages checked 2026-12-11).
- Why underserved: dB figures are rare, measured differently, and usually at light load.
- More evidence (2026-12-21): Notebookcheck measured the Anker C1000 Gen 2 at 45 dB at 1 m under high output against Anker's "20 dB under 200W" (https://www.notebookcheck.net/Lighter-stronger-and-faster-but-Anker-Solix-C1000-Gen-2-power-station-review.1190194.0.html); T3 found DELTA 3 Plus fans running at tiny loads (https://www.t3.com/active/outdoor-tech/ecoflow-delta-3-plus-review); EcoFlow RIVER 2 owner fan swap (https://ctrl-alt-rees.com/2022-11-17-ecoflow-river-2-loud-noisy-fan-fix.html). Only 4 of 12 makers state load and distance for their dB claim. Covered in the quietest-portable-power-station-for-bedroom guide.
- What we do: database field `noise` (maker figure, attributed); guide "Quietest power station for a bedroom / CPAP"; note that a bigger station at a small load usually runs its fan less (common owner advice, say so as a pattern, not a test).

## 2. "Will it start my fridge?" (surge)
- Evidence: inverters tripping on fridge compressor start (https://forum.solar-electric.com/discussion/comment/77327); appliances that run on grid but won't start on an inverter (https://www.edecoa.com/blogs/technical-resources/surge-start-failure); Anker's own explainer says surge, not running watts, decides whether a fridge starts (https://www.ankersolix.com/uk/blogs/power-station/can-a-portable-power-station-run-a-fridge); owner story of a station shutting down when the fridge kicked on (https://batteryskills.com/why-can-t-my-portable-power-station-handle-the-surge-load-for-my-refrigerator/).
- Why underserved: many listings publish continuous watts but not surge (Anker C1000, Jackery 2000 v2, Bluetti AC200L pages show no surge figure, checked 2026-12-11).
- What we do: `surge_w` field ("not stated" when missing); size calculator adds the largest motor's start-up watts (done); guide "What size power station do I need to run a refrigerator?".

## 3. UPS/EPS switchover time (PCs, routers, CPAP)
- Evidence: StorageReview measured station cutover and lists brand claims (EcoFlow <30 ms, Bluetti <20 ms) against a typical UPS's 2-6 ms (https://www.storagereview.com/review/portable-power-stations-actuall); a Bluetti owner reports switchover time rising at higher load (https://community.bluettipower.com/t/elite-30v2-ups-switching-time-increases-above-certain-load/38946/1); EcoFlow itself says ~20 ms is the usual tolerance and that EPS is for non-critical loads (https://www.ecoflow.com/us/blog/optical-switch-speed-latency-sensitive-electronics); Anker explains 10 ms vs 20-30 ms (https://www.ankersolix.com/blogs/portable-power-station/10ms-ups-portable-power-station).
- What we do: `ups_ms` field (maker claim, attributed); guide "Can a power station work as a UPS for a computer?"; finder note.

## 4. App and firmware dependence
- Evidence: EcoFlow app-store reviews describe Wi-Fi setup and firmware updates failing (App Store listing https://apps.apple.com/us/app/ecoflow/id1506693140); a Reddit-reported beta firmware push left a home system non-functional (https://www.thecooldown.com/green-tech/ecoflow-beta-firmware-solar-battery-issues/); Bluetti community complaints about app/firmware problems and devices showing offline (https://community.bluettipower.com/t/new-mobile-app-on-android/5246?page=3, https://community.bluettipower.com/t/my-device-is-offline-in-app-version-2-3-9-since-several-days/34298).
- What we do: guide angle "Does a power station need the app or Wi-Fi to work?" (check which settings are only in the app); FAQ items.

## 5. DIY mini split install surprises
- Evidence: pre-charged MRCOOL line sets come in fixed lengths and can't be cut, so buying the wrong length stops the install (https://www.acdirect.com/blog/mrcool-diy-installation-mistakes); cutting a pre-charged line releases refrigerant and voids the warranty (https://thefurnaceoutlet.com/blogs/hvac-tips/avoid-these-common-diy-mistakes-when-working-with-mrcool-pre-charged-linesets); warranty rules differ by brand, e.g. Senville requires certain refrigerant steps by a licensed pro (https://thefurnaceoutlet.com/diy-mini-split-warranties-explained-can-self-installation-affect-your-coverage/); MRCOOL says its Tech-Install units are not for self-installation (https://support.mrcool.com/hc/en-us/articles/36828528767892).
- What we do: guides "Pre-charged DIY mini split: can you really install it yourself?" and "MRCOOL DIY vs Pioneer vs Senville" with a warranty-rules column and line-set length column; always note the dedicated circuit and local code.

## Topic log (chosen / runner-up)
- 2026-12-11 published: "What size power station do I need to run a refrigerator?" (seeds "what size power station to run a refrigerator" and "power station to run refrigerator" appear on both Google and Bing autocomplete).
- Runner-ups: "power station to run refrigerator and freezer" (Google), "best power station for camping fridge" / "power station to run 12v fridge" (both engines), "how much power to run a refrigerator" (Bing).
- (daily task appends here)
- 2026-12-11 (run 2) published: "Best Portable Power Station for CPAP" (pain gap 1, fan noise; topic list wording "best portable power station for CPAP (nights per charge, with the math)") and "Best DIY Mini Split for a Garage" (topic list wording "best DIY mini split for garage"; mini-splits hub had no guides; pain gap 5 line-set and warranty column). Autocomplete check could not run this run: suggestqueries.google.com and api.bing.com are blocked from the cloud runner and WebFetch was refused, and Semrush had no API units, so topics came from the stored searcher-wording topic list plus pain gaps. Re-check autocomplete next run if access allows.
- Runner-ups for next runs: "portable power station vs generator for home backup", "best mini split for 500 sq ft / 600 sq ft (BTU table)", "best mini split for 2-car garage" (partly covered by the garage guide: refresh rather than duplicate), "quietest power station for bedroom (fan noise)" (partly covered by the CPAP guide), "can a power station or home battery run a mini split".
- 2026-12-11 (night) autocomplete pull via WebFetch worked (Google suggestqueries + Bing osjson). Standby generator phrasing saved in CLAUDE.md "Standby generators". Next generator candidates in order: "is a whole house generator worth it" (Google, plus reddit variant), "standby generator sizing calculator" (both; tool), "generac vs kohler whole house generator" (Google), "whole house generator cost installed" (Google, head term: only with original math).
- 2026-12-12 Bing Webmaster keyword research (US impressions, Sep 11-Dec 8 2026): whole house generator 4.0K, portable power station 4.2K, standby generator 218, sump pump battery backup 824, crawl space dehumidifier 952, basement dehumidifier 332. Next topics: "is a whole house generator worth it" (vs a home battery / power station, honest math), then "sump pump battery backup vs power station", then "best crawl space dehumidifier for 1500 sq ft".

## 6. Standby generator service and failure-to-start (added 2026-12-12)
- Evidence: recurring themes across recent ConsumerAffairs owner reviews of Generac (https://www.consumeraffairs.com/homeowners/generac-power-systems.html?page=2: failure to start or shut down in outages, weeks-long dealer and parts waits, warranty disputes, repair bills on top of maintenance plans) and Kohler (https://www.consumeraffairs.com/homeowners/kohler-generators.html?page=2: seized/failed engines in outages, slow dealer response, warranty refusals); detailed Kohler 14kW owner thread with missed self-tests and failed starts (https://forum.solar-electric.com/discussion/comment/421019); Generac 48kW owner thread "DOA, unable to repair" (https://www.tractorbynet.com/forums/goto/post?id=5822431). Review sites skew negative: a pattern, not a failure rate.
- What we do: in generator guides, an "owners complain about" section plus installer questions (who services it, response time, whether a maintenance plan is required for warranty); column ideas: warranty years/hours, transfer switch included.

## 7. Sump backup battery replacement and real runtime (added 2026-12-12)
- Evidence: HomeServe advises replacing backup batteries every 3-5 years (https://www.homeserve.com/blog/home-improvement/how-long-will-battery-backup-sump-pump-last); a Big Dog buyer asked whether it lasts 24 h and got no answer, another mentions a 6-hour battery (https://www.powerequipmentdirect.com/Basement-Watchdog-BWD12120C/p1853.html); Wayne publishes no runtime claim and its spec sheet and retailer disagree on flow (spec https://www.powerequipmentdirect.com/manuals/2014_ESP25_Spec.pdf vs https://powerequipmentdirect.com/wayne-esp25-sump-pump/p1171.html).
- What we do: runtime by duty cycle (min/hour), battery replacement in 10-year cost, "covers a dead primary pump?" column.

## 8. Dehumidifier sealed-system failures and warranty shipping (added 2026-12-13)
- Evidence: Heating Help thread with owners of Aprilaire (E4 shutdown and lost charge; 1850F lost charge at 6 years on a 5-year warranty), Friedrich (pinhole leaks at 1-3 years), SoleusAir (charge lost at 3 years) and Frigidaire 70-pint (F1 error at ~2 years) units (https://forum.heatinghelp.com/discussion/183952/reliable-dehumidifiers); Santa Fe refrigerant loss at ~9 months (https://www.tractorbynet.com/forums/threads/santa-fe-dehumidifier-quit-working.438681/post-6025511); AlorAir E4 pump/float clogs (https://www.alorair.com/community/e4-error-code-on-hd55); AlorAir warranty for orders since May 14, 2026: labor and replacement only years 1-2, refrigeration parts only years 3-6, owner pays shipping after 6 months in some periods, install/removal never covered (https://alorair.com/page/product-warranty). Sylvane lists different (1/3/5-yr) terms for the same units.
- What we do: warranty fine-print column (labor years, shipping, pro-install requirement) and low-temperature limit column in dehumidifier guides; tell readers to confirm which warranty terms the seller honors.

## 9. Generator neutral bonding and GFCI trips on house hookup (added 2026-12-15)
- Evidence: bonded, GFCI-protected portable trips on a 500 ft well pump run, and a DuroMax 9000iH owner hunting for the 3-pole switch DuroMax recommends but doesn't sell (https://tractorbynet.com/forums/threads/bonded-or-floating-neutral-for-generator.462304/post-6456808); Champion 201176 owners describe a hard-to-reach bond wire (Home Depot https://www.homedepot.com/p/325556659, Lowe's https://www.lowes.com/reviews/Champion-Power-Equipment-9000-Watt-Tri-Fuel-Open-Frame-Inverter-Generator-with-CO-Shield/5015828933); Generac explains the cause (https://support.generac.com/s/article/Why-Does-the-Generator-GFCI-Breaker-Trip-on-Some-Generators-When-Used-With-a-Transfer-Switch).
- What we do: `neutral` field in products.json and a "Neutral" column in every portable generator guide; three fixes via an electrician; never defeat a GFCI.

## 10. Air purifier filter bills (added 2026-12-15)
- Evidence: Blueair owners on Trustpilot (https://ca.trustpilot.com/review/blueair.com, Nov 30 and Dec 4, 2026) and Best Buy (211i Max reviews) call filters too expensive; subscription cancel trouble; a Levoit Core 300 filter buyer names recurring cost as the main downside (https://bestbuy.com/site/reviews/levoit-3-stage-original-filter-for-core-300-white/6481078). Levoit says its filter light is a timer, not a sensor.
- What we do: `filter_cost_year` [low, high] in products.json; filter cost per 100 cfm; CADR at a quiet speed (HouseFresh sub-45 dBA, attributed).

## 11. Furnace lights, then quits, on battery or inverter power (added 2026-12-16)
- Evidence: Garage Journal thread (furnace dead on a 3,500W Champion inverter through a 52-hour outage; replies report the same symptom on a 2,000W unit cured by bonding the neutral, plus frequency and ECO-mode causes) https://www.garagejournal.com/forum/threads/furnace-wont-run-on-generator.508605/; EcoFlow itself describes ignition for about two seconds then a grounding error https://www.ecoflow.com/us/blog/portable-power-station-for-gas-furnace; Lennox EL180 manual needs polarity, earth ground, <5% THD (codes E111/E112) https://www.lennox.com/dA/77615f5ada/508545-01.pdf; Goodman: neutral-to-burner under 10 ohms https://mobile.goodmanmfg.com/mobileapp/stellent/pdf/infoPdf/Lit/RS6621003R3.pdf. More threads exist on diychatroom.com (new Trane, new Lennox) but could not be opened.
- Why underserved: no station product page we read on Dec 16 states floating or bonded; Anker and Jackery furnace pages don't explain it.
- What we do: neutral section in furnace guides; tell readers to ask the maker in writing; electrician-set single-circuit transfer switch; never advise a DIY jumper.

## 12. Mini split nameplate BTU vs heat at 5°F (added 2026-12-16)
- Evidence (spec gap, not an owner pattern): ENERGY STAR certified 5°F output of "12K" units runs 8,400-12,000 BTU (https://compare.ac/guides/best-mini-split-for-cold-climates); most retailer pages (Sylvane, HVACDirect, SupplyHouse) show only the nominal figure and a minimum operating temperature.
- What we do: `heat_5f` and `heat_range` fields in products.json; a "Heat at 5°F" column in every mini split guide.

## 13. Air purifier boxes quote rooms at one air change an hour (added 2026-12-17)
- Evidence (spec gap, not an owner pattern): Levoit Core 600S-P page lists 2,909 sq ft at 1 ACH and 606 at 4.8 (https://levoit.com/products/core-600s-p-smart-air-purifier); Blueair 211i Max 3,235 vs 674 (https://www.blueair.com/products/blue-pure-211i-max); Winix 5520 1,882 vs 392 (https://www.winixamerica.com/product/5520/). Coway's Airmega 400 claim (3,120) implies ~416 cfm, not its 328 smoke CADR.
- What we do: `room_sqft_claim` and `quiet_cadr_cfm` in products.json; show box, 4.8 ACH and quiet-speed rooms side by side.

## 14. Idle draw eats a small power station (added 2026-12-18)
- Evidence: owner metering a fridge on a 1,260Wh EcoFlow Delta got just under 24 hours with only 266Wh reaching the fridge (https://blog.didierstevens.com/2025/06/10/my-fridge-my-portable-power-station/); several Bluetti community threads on AC200/AC200P/AC200L/AC300 standby drain (titles seen in search Dec 18; the forum now redirects, so not read); Jackery says about 12W (https://www.jackery.com/blogs/power-station/why-is-my-power-station-losing-charge-quickly-is-this-normal).
- Why underserved: most product pages don't state idle watts.
- What we do: `idle_w`, `delivered_wh` and `delivered_source` in products.json; add idle draw to fridge hours (12W assumed when not published).

## 15. Dehumidifier pump lift not stated (added 2026-12-18)
- Evidence (spec gap, not a proven owner pattern): Midea's pump model pages and Frigidaire's FHDP5033 listing give no lift; Dri-Eaz PHD 200 is 3 ft. Pump failure reports: one GE owner at Best Buy, AlorAir E4 threads. Sam's Club and Home Depot review pages could not be read.
- What we do: pump lift and hose columns; compare with an add-on condensate pump.

## 16. Portable generators that won't start after sitting (added 2026-12-19)
- Evidence: one Tractor By Net thread where owners of a Honda-engined Power Stroke, an ETQ 8250 and a small import describe hard starts or a quit during an outage, with stale fuel and clogged jets as the usual advice (https://tractorbynet.com/forums/goto/post?id=5897396). Champion: untreated gasoline can go bad within a month, treated lasts up to 24 months (https://www.championpowerequipment.com/news-updates/your-generator-the-essential-safe-storage-checklist/).
- What we do: yearly upkeep in generator cost math; stabilizer, carburetor and exercise advice; mention propane as the fuel that stores.

## 17. Small generators waste fuel at light loads (added 2026-12-19)
- Evidence (spec gap, not an owner pattern): Honda EU2200i runtimes work out to 3.8 kWh/gal at quarter load and 6.1 at rated load. Makers don't publish use at a 100W load, and the comparison pages we read give at most an unsourced "60 to 70%" saving for pairing with a battery.
- What we do: `runtime_h_100pct` field; gallons-per-week comparison with and without a battery.

## 18. Mini split drain pan ice, and pan heaters sold separately (added 2026-12-20)
- Evidence: Green Building Advisor owners: Mitsubishi FH12 in northern New Hampshire with 1/4 to 1/2 inch of ice after six days (https://greenbuildingadvisor.com/question/minisplit-ice-and-pan-heaters-3); Fujitsu 24K with bent lower fins (https://greenbuildingadvisor.com/question/minisplit-on-ice); Fujitsu 18RLFCD in Delaware, fixed by raising the unit (https://greenbuildingadvisor.com/question/fujitsu-outdoor-unit-freezing-up-in-not-too-cold-weather). Counter-view: https://greenbuildingadvisor.com/question/minisplit-base-pan-heater-add-or-not.
- Why underserved: Pioneer, Senville, Cooper & Hunter and MRCOOL retailer pages don't mention it. MRCOOL's is a $95.81 extra; a Daikin Aurora retailer says the unit needs one to heat below 5°F.
- What we do: `pan_heater` field in products.json; a pan heater column in every heating guide.

## 19. Power stations that won't charge below 32°F (added 2026-12-20)
- Evidence (spec gap, not a proven owner pattern; owner forums could not be opened): 9 of 12 models checked stop charging at 32°F. Third-party pages disagree on which have battery heaters. EcoFlow's DELTA Pro Ultra manual describes automatic heating below 32°F. Jackery's HomePower 3600 Plus manual says -4°F while its store FAQ says 32°F.
- What we do: `charge_min_f` and `discharge_min_f` fields in products.json; say "charge it indoors" in every winter guide.
