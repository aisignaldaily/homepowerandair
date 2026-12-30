---
title: What Size Standby Generator Do I Need? kW by Home and Load
description: A gas-heat home with a 3-ton AC usually needs a 14kW standby generator; an all-electric home with a 5-ton AC, well pump and electric water heater needs 18-22kW. Two checks decide it: running load on natural gas, and the AC's start-up surge. Worked examples and 12 generators compared.
hub: home-backup
type: Buying guide
date: 2026-12-14
updated: 2026-12-14
minutes: 11
---

Most gas-heated homes with a 3-ton central AC need a **14kW** standby generator. An all-electric home with a 5-ton AC, a well pump and an electric water heater needs 18-22kW, or a smaller unit plus a load manager that keeps the water heater off while the AC starts. Square footage is a weak guide. What decides it is your running load on natural gas (most generators lose some output on gas) and the start-up surge of your biggest motor, almost always the AC compressor.

This guide is researched from specs, prices and owner feedback, checked on December 14, 2026. We haven't installed or run these generators ourselves.

Want a number for your own house? Tick your appliances in our [standby generator size calculator](/standby-generator-size-calculator/), then come back for the surge check below, which a simple sum misses.

## How do I calculate what size generator I need?

Do two checks, not one. Most guides add running watts plus the biggest starting watts and stop there. That one number mixes two different limits a generator has.

Check 1 is running load. Add the running watts of everything that will be on at once, then multiply by 1.25. That's the headroom [Cummins recommends](https://www.cummins.com/news/2023/09/18/how-do-i-calculate-what-size-generator-i-need); Briggs & Stratton suggests [20-30%](https://energy.briggsandstratton.com/en-us/resources/article-categories/resource-articles/motor-starting-101-how-generators-power-up-your-home-appliances). Compare the result with the generator's natural gas rating if you're on gas, not the bigger propane number on the box.

Check 2 is start-up surge. A compressor pulls its locked rotor amps (LRA) for a split second when it starts. Multiply LRA by 240 volts to get the surge in kVA, add whatever else is already running, and compare that with the generator's motor-starting rating. Generators can deliver far more than their rated kW for that moment, which is why a 14kW unit can start a 3-ton AC that briefly wants 18kW or more.

We treat kW and kVA as roughly equal here to keep the math readable. An installer's load calculation does it properly.

## How much power does a central air conditioner need to start?

More than most charts say. Here's what each source says about a 3-ton central AC, checked today:

| Source | Running | Starting |
| --- | --- | --- |
| [Goodman GSX13 3-ton spec sheet](https://iwae.com/media/manuals/goodman/gsx13-specs.pdf) (a real nameplate) | 14.1A x 240V = about 3,400W | 77 LRA x 240V = about 18,500W |
| [Generac sizing article](https://www.generac.com/resources/home-management/what-size-generator-do-i-need/) | 3,500-5,000W | Up to 15,000-18,000W |
| [PowerOutage.us chart](https://poweroutage.us/generators/what-size-generator-do-i-need-for-my-house) | 3,500W | 7,000W |
| [Bob Vila](https://www.bobvila.com/articles/how-big-of-a-generator-do-i-need) | 2,000-4,000W (any central AC) | Pairs a 3-ton AC with a 10,000W generator |

The charts that say 7,000W are describing a typical surge, not the worst case. The Goodman nameplate and Generac agree on the high figure. Go by your own outdoor unit's label: it lists RLA and LRA. The same Goodman sheet puts a 5-ton unit at 25.0A running and 134 LRA, which is about 32,000W for that first instant.

A soft-start kit on the compressor cuts that surge. Generac's article recommends one, or a load manager, before you jump a size.

## Worked example 1: gas heat, 3-ton AC, city water

This is the common suburban case. Running watts from the [Eugene Water & Electric Board chart](https://www.eweb.org/documents/emergency-preparedness/generator-sizing-considerations.pdf) except the AC, which uses the Goodman nameplate:

| Load | Running W |
| --- | --- |
| Refrigerator | 700 |
| Furnace blower (1/3 HP) | 700 |
| Sump pump (1/2 HP) | 1,050 |
| 15 LED bulbs, TV, Wi-Fi, laptop | 700 |
| Microwave (1,000W) | 1,000 |
| 3-ton central AC | 3,384 |
| **Total** | 7,534 |

Check 1: 7,534W x 1.25 = 9.4kW needed on natural gas.
Check 2: 18,480W AC surge + 4,150W of everything else already running = about 22.6 kVA.

A Kohler 14RCAL passes both: 12kW on natural gas and a 33 kVA motor-starting rating on [Kohler's page](https://www.kohlerhomeenergy.rehlko.com/products/home-generators/14rcal). Generac says its [14kW unit can back up a 3-ton AC](https://www.generac.com/residential-products/standby-generators/gaseous/14kw-standby-generator-wifi-enabled-7223/). A 10kW unit is too tight: the Generac 10kW makes only 9kW on gas.

Our pick for this house: a 14kW. Spending $1,550 more for Generac's 22kW over its 14kW (MSRP) buys headroom you won't use, and it needs a bigger gas supply: 327 cubic feet per hour at full load versus 256.

## Worked example 2: all-electric, 5-ton AC, well pump

Same lights, fridge and microwave (2,400W), plus a 1/3 HP well pump (1,000W), a 4,500W electric water heater and a 5-ton AC at 25A x 240V = 6,000W running.

Check 1: 13,900W x 1.25 = 17.4kW on natural gas, or on propane if that's your fuel.
Check 2: 32,160W AC surge + 7,900W already running = about 40 kVA.

Now you're in 18-22kW territory. The Briggs & Stratton PowerProtect 18kW makes 18kW on either fuel and lists 45 kVA motor starting, so it squeaks through both checks. Generac's 18kW makes 17kW on gas, just under. A 22kW gives room for an electric range or dryer, which we left out. If you want those too, check their labels and plan on a load manager that keeps them off while the AC starts.

<figure><img src="/img/what-size-standby-generator-do-i-need-surge.png" alt="Bar chart of published motor-starting ratings: Kohler 14RCAL 33 kVA, Briggs and Stratton 13kW 37 kVA, Briggs 18kW and 22kW 45 kVA, Generac 26kW 55.2 kVA, with lines at 22.6 kVA for a gas-heat home with a 3-ton AC and 40 kVA for an all-electric home with a 5-ton AC" width="1200" height="620" loading="lazy"><figcaption>Motor-starting ratings from Kohler, Briggs &amp; Stratton and Generac pages; demand lines from our two worked examples (Goodman GSX13 LRA, EWEB running watts). Checked Dec 14, 2026.</figcaption></figure>

## Which standby generators fit which size of home?

Twelve air-cooled units from 10kW to 26kW, checked Dec 12-14, 2026. A few maker pages only loaded as saved copies, so confirm the price on the quote. "Gas kW" is the natural gas rating; propane is usually higher. The last column adds $900 for a transfer switch where one isn't included (the middle of [Cummins' $600-1,200 range](https://selfscreening.cummins.com/na/generators/home-standby/how-much-does-it-cost)), so the units compare fairly.

| Generator | Price (checked Dec 12-14) | Switch included? | Propane / gas kW | Motor starting (maker) | Noise | Warranty | $ per gas kW with switch |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Generac 10kW (7257)](https://www.abt.com/Generac-Guardian-10KW-Home-Backup-Generator-WiFi-Enabled-71710/p/142740.html) | $3,699 at Abt | Unclear | 10 / 9 | Not stated | 61 dB(A) at 23 ft | 5 yr | $511 |
| [Generac 14kW (7223)](https://www.generac.com/residential-products/standby-generators/gaseous/14kw-standby-generator-wifi-enabled-7223/) | $4,569 MSRP | No | 14 / 14 | "3-ton AC" | Not published | 5 yr | $391 |
| [Generac 18kW (7226)](https://www.generac.com/residential-products/standby-generators/gaseous/18kw-standby-generator-wifi-enabled-7226/) | $5,379 MSRP | No | 18 / 17 | "5-ton AC" | Not published | 5 yr | $369 |
| [Generac 22kW (7042)](https://www.supplyhouse.com/Generac-7042-Guardian-22kW-Aluminum-Home-Standby-Generator-w-Wi-Fi) | $6,119 MSRP; $7,050.87 at SupplyHouse, backordered | No | 22 / 19.5 | "5-ton AC" | 67 dB at 7 m | 5 yr | $360 |
| [Generac 26kW (7290)](https://www.generac.com/residential-products/standby-generators/gaseous/26kW-Standby-Generator-WiFi-Enabled-7290/) | $6,989 MSRP | No | 26 / 22.5 | 55.2 kVA (230 LRA) | Not published | 5 yr | $351 |
| [Kohler 14RCAL-200SELS](https://www.fergusonhome.com/kohler-power-systems-14rcal-200sels/s2111067) | $5,839 at Ferguson Home | Yes, 200A | 14 / 12 | 33 kVA | 62-67 dB(A) at 7 m | 5 yr / 2,000 h | $487 |
| [Kohler 20RCAL-200SELS](https://www.fergusonhome.com/kohler-power-systems-20rcal-200sels/s2111069) | $6,649 at Ferguson Home | Yes, 200A | 20 / 18 | Not stated | 64-69 dB(A) at 7 m | 5 yr / 2,000 h | $369 |
| [Kohler 26RCAL-200SELS](https://fergusonhome.com/kohler-power-systems-26rcal-200sels/s2111076) | $8,249 at Ferguson Home | Yes, 200A | 26 / 24 | Not stated | 56-67 dB(A) at 7 m | 5 yr / 2,000 h | $344 |
| [Briggs & Stratton PowerProtect 13kW](https://energy.briggsandstratton.com/en-us/products/powerprotect-13kw-home-standby-generator) | $4,460 MSRP | No | 13 / 11.5 | 37 kVA | 69 dB(A) | 7 yr | $466 |
| [Briggs & Stratton PowerProtect 18kW](https://energy.briggsandstratton.com/en-us/products/powerprotect-18kw-home-standby-generator) | $5,746 MSRP | No | 18 / 18 | 45 kVA | 68 dB(A) | 7 yr | $369 |
| [Briggs & Stratton PowerProtect 22kW](https://energy.briggsandstratton.com/na/en_us/product-catalog/standby-generators/powerprotect-22kw-standby-generator.html) | $6,037 MSRP | No | 22 / 22 | 45 kVA | 68 dB(A) | 7 yr | $315 |
| [Briggs & Stratton PowerProtect+ 26kW](https://energy.briggsandstratton.com/en-us/products/powerprotectplus-26kw-home-standby-generator) | $7,336 MSRP | Not stated | 26 / 24 | "5-ton AC" | 67 dB(A) | 7 yr (parts, labor, travel) | $343 |

Two things jump out. The gas derate ranges from nothing (Briggs 18kW and 22kW, Generac 14kW) to 14% (Kohler 14RCAL), so a "14kW" label can mean 12kW in a gas home. And bigger units cost less per kW, which is how people talk themselves into a 26kW they don't need. The cheaper number is per kW, not per outage.

Price check (Dec 14, 2026): cheapest unit that passes worked example 1 on natural gas is the Generac 14kW at $4,569 MSRP plus a transfer switch; the Kohler 14RCAL at $5,839 from Ferguson Home includes its switch. For example 2, the Briggs & Stratton PowerProtect 18kW at $5,746 MSRP is the lowest-priced unit that clears both checks by its published numbers. Installation is extra: Generac's support page puts it at [$5,000-10,000](https://support.generac.com/s/article/How-Much-Does-the-Installation-of-a-Home-Standby-Generator-Typically-Cost).

## Is a 14kW generator big enough for a whole house?

For a gas-heated house up to a 3-ton AC, usually yes. It won't run central AC, an electric dryer, an electric range and a water heater all at once, and it doesn't need to if the installer adds load management (most transfer switches above, including Kohler's RXT, can shed big loads).

Size up to 18-22kW when any of these are true: electric heat or a heat pump that has to run in an outage, an AC larger than 3 tons, a well pump plus an electric water heater, or two AC units. Generac's own article puts a typical 2,000 sq ft home at 18-22kW, but adds that identical floor plans can differ by 8kW. That's the reason to do the load math instead of trusting square footage.

## When is a standby generator overkill?

When your outages are a few hours and you don't need AC or a well pump through them. (For a well pump without AC, look at a [240V inverter generator](/guides/best-inverter-generator-for-home-backup/).) Then the job is a fridge, a furnace blower, a sump pump and Wi-Fi, about 3,200W running in example 1 without the AC and microwave. A large power station or home battery covers that without a gas line or a weekly self-test. Our [home backup power station picks](/guides/best-power-station-for-home-backup/) size it hour by hour, and the pillar guide [is a whole house generator worth it](/guides/is-a-whole-house-generator-worth-it/) runs the 10-year cost against a battery.

The [battery vs generator calculator](/battery-vs-generator-cost-calculator/) does the same math with your numbers.

## What do owners complain about after the install?

Two things, and neither is the kW rating. The first is surge: [inverters and small generators that trip](https://forum.solar-electric.com/discussion/comment/77327) when a compressor kicks on, which is what check 2 above is for. The second is service. Recent owner reviews of [Generac](https://www.consumeraffairs.com/homeowners/generac-power-systems.html?page=2) and [Kohler](https://www.consumeraffairs.com/homeowners/kohler-generators.html?page=2) keep returning to units that failed to start in an outage, weeks-long waits for a dealer or parts, and warranty disputes. Review sites skew negative, so read this as a pattern, not a failure rate. It's a reason to pick the dealer as carefully as the size.

## How do I get 3 quotes without the sales pressure?

1. Do the two checks above first and write down your target kW on natural gas or propane. You'll spot an upsell fast.
2. Ask your gas utility whether your meter can supply the generator's full-load draw on top of your furnace and water heater. If not, the meter upgrade belongs in every quote.
3. Ask each installer for a written load calculation, the motor-starting rating of the unit they propose, whether a soft starter or load manager is included, the transfer switch model, permits, the concrete pad and the gas line run.
4. Ask who services it, how fast they respond in a storm, and whether the warranty requires their maintenance plan.
5. Compare totals only after each quote lists the same items. Don't sign on the first visit.

We're not paid for referrals and there's no form here.

## What safety rules apply to a standby generator?

A standby generator connects to your home only through a transfer switch installed by a licensed electrician, with a permit. Never backfeed through an outlet; it can kill a line worker. The gas or propane line goes in by a licensed plumber or gas fitter. Generators make carbon monoxide: the unit sits outdoors at the maker's clearance distances from windows, doors and vents, and you need working CO alarms inside.

What we couldn't verify: motor-starting ratings for Generac's 10-22kW units and Kohler's 20kW and 26kW (the makers give AC tons or "PowerBoost" instead of a kVA figure); Generac's 22kW natural gas rating, which SupplyHouse lists as 19.5kW while Generac's page showed 21kW when we checked on Dec 12 (Generac's page didn't load today); whether Abt's 10kW listing includes a transfer switch; and current pricing for Champion's 14kW aXis kit, which retailers list as discontinued.

## FAQ

**What size generator do I need for a 2,000 sq ft house?** Usually 14kW with gas heat and a 3-ton AC, or 18-22kW if the house is all-electric. Your AC's locked rotor amps and your fuel type matter more than the square footage.

**Can a 22kW generator run a whole house?** Most houses, yes, including a 5-ton AC. All-electric homes with electric heat strips can still exceed it and need load management.

**Will a 14kW generator run central air?** Up to about 3 tons, by Generac's own rating for its 14kW unit and our surge math. Bigger units need an 18kW or larger generator, or a soft-start kit.

**Does a generator make less power on natural gas?** Often. Kohler's 14kW drops to 12kW on natural gas and Generac's 26kW to 22.5kW; Briggs & Stratton's 18kW and 22kW lose nothing by their specs.

**Is a bigger standby generator better?** No. It costs more, needs more gas, and runs lightly loaded most of the time. Size it to your load with some headroom.

**How much does a standby generator cost installed?** Units run $4,460 to $8,249 in our table, and installation adds $5,000-10,000 by Generac's estimate. Our [installed cost guide](/guides/whole-house-generator-cost-installed/) adds up 11 units, and the [worth-it guide](/guides/is-a-whole-house-generator-worth-it/) builds the full 10-year number.

## Sources

- Maker pages checked Dec 14, 2026: Generac [14kW](https://www.generac.com/residential-products/standby-generators/gaseous/14kw-standby-generator-wifi-enabled-7223/), [18kW](https://www.generac.com/residential-products/standby-generators/gaseous/18kw-standby-generator-wifi-enabled-7226/), [26kW](https://www.generac.com/residential-products/standby-generators/gaseous/26kW-Standby-Generator-WiFi-Enabled-7290/); [Kohler 14RCAL](https://www.kohlerhomeenergy.rehlko.com/products/home-generators/14rcal); Briggs & Stratton [13kW](https://energy.briggsandstratton.com/en-us/products/powerprotect-13kw-home-standby-generator), [18kW](https://energy.briggsandstratton.com/en-us/products/powerprotect-18kw-home-standby-generator), [22kW](https://energy.briggsandstratton.com/na/en_us/product-catalog/standby-generators/powerprotect-22kw-standby-generator.html), [26kW](https://energy.briggsandstratton.com/en-us/products/powerprotectplus-26kw-home-standby-generator).
- Retailer pages checked Dec 14, 2026: [SupplyHouse (Generac 22kW)](https://www.supplyhouse.com/Generac-7042-Guardian-22kW-Aluminum-Home-Standby-Generator-w-Wi-Fi), [Abt (Generac 10kW)](https://www.abt.com/Generac-Guardian-10KW-Home-Backup-Generator-WiFi-Enabled-71710/p/142740.html), Ferguson Home [Kohler 14RCAL](https://www.fergusonhome.com/kohler-power-systems-14rcal-200sels/s2111067), [20RCAL](https://www.fergusonhome.com/kohler-power-systems-20rcal-200sels/s2111069), [26RCAL](https://fergusonhome.com/kohler-power-systems-26rcal-200sels/s2111076).
- Goodman, [GSX13 condensing unit specifications](https://iwae.com/media/manuals/goodman/gsx13-specs.pdf) (RLA and LRA by size).
- Eugene Water & Electric Board, [Generator sizing considerations](https://www.eweb.org/documents/emergency-preparedness/generator-sizing-considerations.pdf).
- Generac, [What size generator do I need?](https://www.generac.com/resources/home-management/what-size-generator-do-i-need/) and [installation cost FAQ](https://support.generac.com/s/article/How-Much-Does-the-Installation-of-a-Home-Standby-Generator-Typically-Cost); Cummins, [sizing steps](https://www.cummins.com/news/2023/09/18/how-do-i-calculate-what-size-generator-i-need) and [cost page](https://selfscreening.cummins.com/na/generators/home-standby/how-much-does-it-cost); Briggs & Stratton, [Motor starting 101](https://energy.briggsandstratton.com/en-us/resources/article-categories/resource-articles/motor-starting-101-how-generators-power-up-your-home-appliances).
- Sizing charts compared: [PowerOutage.us](https://poweroutage.us/generators/what-size-generator-do-i-need-for-my-house), [Bob Vila](https://www.bobvila.com/articles/how-big-of-a-generator-do-i-need).
- Owner feedback: ConsumerAffairs reviews of [Generac](https://www.consumeraffairs.com/homeowners/generac-power-systems.html?page=2) and [Kohler](https://www.consumeraffairs.com/homeowners/kohler-generators.html?page=2); [Northern Arizona Wind & Sun forum](https://forum.solar-electric.com/discussion/comment/77327).
