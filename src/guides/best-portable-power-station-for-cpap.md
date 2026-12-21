---
title: Best Portable Power Station for CPAP (Nights per Charge, With the Math)
description: A CPAP uses about 7-34W depending on the humidifier and heated tube, so a 288Wh station lasts about 1-4 nights and a 1,000Wh station about 3-15. Eight quiet models compared, with the math and the fan-noise figures makers publish.
hub: power-stations
type: Buying guide
date: 2026-12-11
updated: 2026-12-11
minutes: 10
---

The best portable power station for a CPAP is one with **at least 500Wh of LiFePO4 battery, a published low fan-noise figure, and a 12V DC port** so you can skip the inverter. Turn the humidifier off and a 500Wh station runs a typical machine for about a week of nights; leave the humidifier and heated tube on and the same station gives you less than two. This guide is researched from maker specifications, prices checked on December 11, 2026, and owner feedback; we have not tested these units in person.

Medical note: a power station is not a medical device, and EcoFlow's own page says its UPS function is not meant for medical or life-support equipment. Confirm your machine's power needs and backup plan with your doctor or the CPAP maker, especially if you rely on it every night.

## How many watts does a CPAP machine use?

A CPAP uses roughly **7W on its own, about 22W with the humidifier, and about 34W with the humidifier plus a heated tube**. Those are ResMed's measured figures for the AirSense 10 (AutoSet mode, 8-15 cm H2O, humidity 6, tube at 28°C). ResMed's battery guide shows the same pattern at 12V: current roughly triples to quintuples once the humidifier and heated tube are switched on.

Your machine will differ. Higher pressure, a higher humidity setting and a cold bedroom all raise the draw, and other brands publish their own figures in the user manual. Use your machine's manual number if it gives one; otherwise these three are reasonable planning figures.

## How many nights will a power station run a CPAP?

Nights per charge ≈ battery Wh × 0.85 ÷ (CPAP watts × 8 hours). The 0.85 is our estimate of usable capacity after inverter and conversion losses, not a maker figure.

Worked example for a 512Wh station with the humidifier on (22W): 512 × 0.85 ÷ (22 × 8) = 435 ÷ 176 ≈ **2.5 nights**. With the humidifier off (7W): 435 ÷ 56 ≈ 7.8 nights.

That's why the single biggest lever is not the station but the humidifier. ResMed's battery guidance says the converter route is also more efficient than an inverter, so running the CPAP from a DC port with the maker's DC converter usually stretches these numbers a little further. Try your own figures in the [outage run-time calculator](/outage-runtime-calculator/).

## Which power stations are best for a CPAP? (8 models compared)

Nights assume 8 hours a night and 85% usable capacity. Noise and UPS switchover are the makers' own claims, and makers measure noise differently (distance and load vary), so treat them as a rough guide.

| Model | Battery | Nights: no humidifier (7W) / humidifier (22W) / + heated tube (34W) | Fan noise (maker) | UPS switchover (maker) | Price checked Dec 11, 2026 |
| --- | --- | --- | --- | --- | --- |
| [BLUETTI Elite 30 V2](https://bluettipower.com/products/elite-30-v2-portable-power-station) | 288Wh LFP | 4.4 / 1.4 / 0.9 | below 30 dB | ≤10 ms | $289.99 |
| [Jackery Explorer 300 v2](https://www.jackery.com/products/jackery-explorer-300-v2-portable-power-station) | 288Wh LFP | 4.4 / 1.4 / 0.9 | not stated | ≤20 ms | $299 (unit sold out; $419 with 40W panel) |
| [EcoFlow RIVER 520 Gen4](https://us.ecoflow.com/products/river-520-gen-4) | 512Wh LFP | 7.8 / 2.5 / 1.6 | about 30 dB at 0.5 m, 200W | <10 ms | $309 pre-order (regular $569), ships mid-Jan 2027 |
| [BLUETTI AC70](/go/bluetti-ac70) | 768Wh LFP | 11.7 / 3.7 / 2.4 | 45 dB in silent charging | 20 ms | $359 |
| [Jackery Explorer 1000 v2](https://www.jackery.com/products/jackery-explorer-1000-v2) | 1,024Wh LFP | 15.5 / 4.9 / 3.2 | 30 dB | <20 ms | $559 |
| [EcoFlow DELTA 3 Plus](https://us.ecoflow.com/products/delta-3-plus-portable-power-station) | 1,024Wh LFP | 15.5 / 4.9 / 3.2 | <30 dB at 600W | <10 ms | $719 (regular $799) |
| [Anker SOLIX C1000](https://www.anker.com/products/a1761) | 1,056Wh LFP | 16.0 / 5.1 / 3.3 | not stated | not stated | price not shown on page |
| [BLUETTI AC180](/go/bluetti-ac180) | 1,152Wh LFP | 17.5 / 5.6 / 3.6 | 45 dB in silent charging | not stated | $499 (regular $549) |

A few things the table doesn't show:

- **DC ports.** The Jackery Explorer 300 v2 lists a 12V 10A car port and the EcoFlow RIVER 520 Gen4 a 12.6V 10A car port. BLUETTI's Elite 30 V2 page lists a car port but its rating is unclear, so check before buying a DC cable. Most CPAP makers sell a DC converter or cable for their machine.
- Charging noise. BLUETTI's 45 dB figures are for "silent charging" mode. Owners across brands often say the fan is loudest while the station is recharging, so recharge during the day, not beside the bed at night.
- Pre-order. The RIVER 520 Gen4 isn't shipping until mid-January 2027, per EcoFlow's page.

## Why does fan noise matter for a CPAP power station?

Fan noise matters because the station sits a few feet from your head all night. It's one of the most common complaints we found: owners on the [DIY Solar Forum](https://diysolarforum.com/threads/tell-me-about-delta-ecoflow-1300-noise-and-lack-of-support.9058/post-97440) and [BLUETTI's community](https://community.bluettipower.com/t/eb3a-buying-advice/4851) describe fans that run more than expected, even in quiet modes.

What helps, based on that owner feedback (a pattern, not our test):

- **A bigger station at a small load usually runs its fan less.** A 30W CPAP is a tiny load for a 1,000Wh unit.
- Don't charge it overnight. Charging generates more heat than a light load.
- Use the DC port. Leaving the AC inverter off can reduce heat and idle draw on many stations.

For every maker's noise claim side by side, with the load and distance each one was measured at, see [the quietest power station for a bedroom](/guides/quietest-portable-power-station-for-bedroom/).

## What size power station do I need for a CPAP?

For most people, **500-1,000Wh** is the sweet spot:

- One or two nights camping, humidifier off: a 288Wh unit (BLUETTI Elite 30 V2, Jackery Explorer 300 v2) is enough and weighs under 10 lb.
- A long weekend, or outages with the humidifier on: 512-768Wh (EcoFlow RIVER 520 Gen4, BLUETTI AC70).
- Multi-day outages, or CPAP plus phone, lights and a fan: about 1,000Wh (Jackery Explorer 1000 v2, EcoFlow DELTA 3 Plus, BLUETTI AC180), or a smaller unit with a solar panel.

Running a fridge too? See [what size power station you need for a refrigerator](/guides/what-size-power-station-to-run-a-refrigerator/), then add everything up in the [power station size calculator](/power-station-size-calculator/). Backing up the whole kitchen and the furnace blower too? Our [best power station for home backup](/guides/best-power-station-for-home-backup/) guide does that math.

### Good for / Skip it if

- 288Wh class (Elite 30 V2, Explorer 300 v2). Good for: travel and camping without the humidifier. Skip it if: you need the humidifier and heated tube; you get less than one night.
- 512-768Wh class (RIVER 520 Gen4, AC70). Good for: weekend trips and short outages with the humidifier on low. Skip it if: you need it this month (the RIVER 520 Gen4 is a pre-order), or noise matters most to you (BLUETTI lists 45 dB for the AC70 in silent charging mode).
- 1,000Wh class (Explorer 1000 v2, DELTA 3 Plus, C1000, AC180). Good for: several nights in an outage, plus other small loads. Skip it if: you're carrying it far; these weigh about 24-35 lb.

## What does a CPAP power station cost to own?

Recharging is pennies: refilling a 512Wh station at the US average residential price of 18.17 cents per kWh (EIA, September 2026) costs about 0.512 × 0.1817 ≈ **$0.09**, before charging losses. The real cost is the station spread over its life. All eight models use LFP cells rated for 3,000-4,000 cycles, so a $309-$559 station used for a few dozen nights a year should outlast its warranty by a long way. Over 10 years, a $559 unit works out to about $56 a year. If you're weighing a gas generator for longer outages, compare fuel and upkeep in our [battery vs generator cost calculator](/battery-vs-generator-cost-calculator/).

## Safety notes

- Keep the station on a hard, flat surface with clear airflow, within the maker's temperature limits. Don't put it on the bed or cover it.
- Never connect a power station to your home's wiring without a transfer switch or interlock installed by a licensed electrician.
- Gas generators produce carbon monoxide: outdoors only, far from windows and doors. Never run one near a bedroom to power a CPAP.
- Have a backup plan. If you can't go a night without therapy, ask your doctor what to do if the battery runs out.

## FAQ

**Can a portable power station run a CPAP all night?** Yes. Even a 288Wh station runs a typical CPAP for about 4 nights with the humidifier off (7W), or about 1.4 nights with it on (22W), using 85% of the battery.

**How many nights will a 1000Wh power station run a CPAP?** About 15 nights with the humidifier off, about 5 with it on, and about 3 with a heated tube too, based on ResMed's AirSense 10 figures and 85% usable capacity.

**Should I run my CPAP on DC or AC from a power station?** DC, if your CPAP maker sells a DC converter or cable for your model. ResMed says its converter is more efficient than an inverter, and it lets you leave the station's AC inverter off.

**Is a power station's UPS mode safe for a CPAP?** Many stations switch over in 10-20 ms, which most CPAPs ride through, but makers don't promise it for medical devices (EcoFlow's page says so explicitly). Ask your doctor or the CPAP maker before relying on it.

**What is the quietest power station for a CPAP?** Among the models here, BLUETTI says the Elite 30 V2 runs below 30 dB, EcoFlow lists under 30 dB for the DELTA 3 Plus at 600W, and Jackery lists 30 dB for the Explorer 1000 v2. These are makers' figures measured their own way.

**Do I need to turn off the CPAP humidifier on battery?** You don't have to, but it roughly triples the power use (7W to 22W on ResMed's AirSense 10 figures), so turning it off is the easiest way to get more nights per charge.

## Sources

- ResMed, [AirSense 10 power consumption](https://document.resmed.com/documents/products/machine/air10-lumis-series/Power+consumption+Air10+devices.pdf) (7W, 22W and 34W configurations) and [ResMed battery guide](https://document.resmed.com/en-au/documents/products/serviceandsupport/battery-guide/battery-guide_glo_eng.pdf) (12V current draw; converter more efficient than an inverter).
- Maker product pages for each model, linked in the table (checked December 11, 2026), including EcoFlow's note that the RIVER 520 Gen4's UPS is not for medical or life-support devices.
- U.S. EIA, [Average residential electricity price by state](https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a) (September 2026).
- Owner feedback on fan noise: [DIY Solar Forum](https://diysolarforum.com/threads/tell-me-about-delta-ecoflow-1300-noise-and-lack-of-support.9058/post-97440), [BLUETTI community](https://community.bluettipower.com/t/eb3a-buying-advice/4851), [Motorhome Fun forum](https://www.motorhomefun.co.uk/forum/threads/any-fan-noise-from-ecoflow-portable-power-stations.266761).
