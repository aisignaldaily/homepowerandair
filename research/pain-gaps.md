# Home Power and Air: pain gaps (researched 2026-12-11)

Method: owner complaints that recur across several brands, from owner forums (DIY Solar Forum, brand communities, motorhome and radio forums), app-store reviews, tested reviews (StorageReview) and brand explainers. Summarized in our own words; links are evidence. Never present these as our testing.

## 1. Fan noise at night (CPAP and bedroom use)
- Evidence: owners report fans running for the whole recharge on Bluetti units even when the brand said they shouldn't (https://www.motorhomefun.co.uk/forum/threads/any-fan-noise-from-ecoflow-portable-power-stations.266761); "still noisy even in silent mode" on a Bluetti EB3A (https://community.bluettipower.com/t/eb3a-buying-advice/4851); CPAP buyers comparing EcoFlow and Bluetti worry about noise and nights per charge (https://diysolarforum.com/threads/tell-me-about-delta-ecoflow-1300-noise-and-lack-of-support.9058/post-97440). Brands publish noise only sometimes (EcoFlow DELTA 3 Plus "<30 dB at 600W", Jackery 1000 v2 "30 dB", Bluetti AC180 "45 dB in silent charging", all on maker pages checked 2026-12-11).
- Why underserved: dB figures are rare, measured differently, and usually at light load.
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
