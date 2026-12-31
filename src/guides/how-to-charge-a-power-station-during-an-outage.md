---
title: How to Charge a Power Station During a Power Outage
description: An inverter generator refills a 1kWh station in about an hour for roughly $1 of gas; a car's 12V socket takes about 12 hours; one 200W panel takes three December days in Minneapolis. Nine stations' charging inputs compared, plus the 32°F rule.
hub: outage-prep
type: How-to
date: 2026-12-27
updated: 2026-12-27
minutes: 8
---

The fastest way is a small inverter generator outdoors: it refills a 1,000Wh station in about an hour for **roughly $1 of gas**. The next best is a car with an alternator charger (about 3 hours of driving). A car's 12V socket works but takes about 12 hours, and one 200W solar panel needs around three sunny December days in Minneapolis to fill the same battery.

One rule beats all of them in winter. Every station in our table below stops charging below 32°F, so bring it indoors to charge, whatever the source.

Researched from specs, prices and owner feedback, checked December 27, 2026. We haven't tested these ourselves.

## How long does each charging method take?

For a typical 1kWh station, from an hour to several days. Here's the same battery, a 1,024Wh unit like the EcoFlow DELTA 3 Plus or Jackery Explorer 1000 v2, filled five ways.

| Method | Time to full (1kWh) | What it needs | Cost per refill | Works in a storm? |
| --- | --- | --- | --- | --- |
| Inverter generator | About 1 h at 1,500W (EcoFlow: 56 min on wall power) | A generator rated above the station's input | About $1 (0.3 gal) | Yes, outdoors only |
| Alternator charger | About 3 h of driving (Jackery's claim for the 1000 v2) | A $269 Jackery DC-DC charger or similar, wired to the car battery | Fuel you'd burn driving anyway | Yes, if roads are open |
| Car 12V socket | About 12 h (Jackery and BLUETTI both list 12 h at ~100W) | The car cord, usually included | Fuel while idling: we couldn't verify a figure | Only with the engine on, outdoors |
| 200W solar panel, June | About 1 day (our math, below) | Panel and cable | $0 | Not in a storm |
| 200W solar panel, December | About 3 days in Minneapolis | Same | $0 | Rarely |

<figure><img src="/img/how-to-charge-a-power-station-during-an-outage-hours.png" alt="Bar chart of hours to refill a 1kWh power station: inverter generator about 1 hour, alternator charger about 3 hours, car 12V socket about 12 hours, one 200W solar panel about 26 hours of June sun-days and 76 hours of December sun-days in Minneapolis" width="1200" height="640" loading="lazy"><figcaption>Generator and car times from EcoFlow, Jackery and BLUETTI specs; solar from PVWatts peak sun hours for Minneapolis (via TheGreenWatt) with our 75% loss assumption, shown as 24-hour days. Dec 27, 2026.</figcaption></figure>

The generator figure: Honda says its EU2200i runs 3.2 hours at rated load on a 0.95 gallon tank, about 0.3 gallons an hour. Charging a station at 1,500W keeps it near that load for about an hour. At AAA's national average of $3.34 a gallon on December 27, that's about $1. Smaller stations charge more slowly and cost less.

## Can you charge a power station with a gas generator?

Yes, and it's the method that keeps a fridge going through a long outage. The catch is that some stations refuse power from some generators. Jackery's guidance is two lines: the generator's rated output has to be higher than the station's input, and its AC output has to be stable. Anker goes further: inverter generators usually hold total harmonic distortion under 3%, conventional open-frame generators may run higher, and some can't hold a steady 60 Hz.

Owners run into it. A Jackery 1000 owner on [4WDTalk](https://www.4wdtalk.com/forum/threads/champion-2000-watt-portable-inverter-generator-to-charge-jackery-1000.2961) couldn't get it to accept a charge from a Champion 2,000W inverter generator, and a BLUETTI AC300 owner on [DIY Solar Forum](https://diysolarforum.com/threads/help-i-dont-kno-what-im-doing-wrong.75461) had the same problem with a 10,000W dual fuel unit. Neither thread names a confirmed cause. BLUETTI's own community has several threads titled the same way for the AC180, AC200PL and AC500, but we couldn't open them.

What we'd do, from the makers' advice:

1. Use an inverter generator if you have the choice. Our [inverter generator guide](/guides/best-inverter-generator-for-home-backup/) lists models with a published THD figure.
2. Check the numbers. A Honda EU2200i makes 1,800W running, which clears the DELTA 3 Plus's 1,500W input but not the Jackery 2000 v2's 1,800W (±50W). Turn the station's charge rate down in its app or settings: BLUETTI's AC180 has a 260W silent mode, and Anker's C1000 Gen 2 defaults to 1,200W unless you switch on UltraFast.
3. Let the generator warm up before plugging in, and let it stop under no load. Jackery says to let the generator power down before you unplug.
4. Run the generator outdoors, far from windows and doors. Then run a heavy extension cord inside to the station.

EcoFlow sells its own Smart Generators that plug into the DELTA 3 Plus and DELTA 3 Max battery port and start themselves when the station runs low. That's handy, but it's a closed system: it only charges the station.

## Which power stations charge fastest from a car, solar or generator? (9 compared)

The Anker SOLIX C2000 Gen 2 has the most complete set of inputs, including a listed 1,800W gas generator rating and 800W alternator charging. Among 1kWh units, the DELTA 3 Plus takes the most solar (1,000W), and the Jackery 1000 v2 is the one we found in stock.

| Station | Price and stock (Dec 27) | Wall/generator input | Max solar | 12V car input | Alternator option | Charges from |
| --- | --- | --- | --- | --- | --- | --- |
| [EcoFlow DELTA 3 Plus](/go/ecoflow-delta-3-plus), 1,024Wh | $719, sold out, pre-order | 1,500W, 56 min | 1,000W (2 × 500W, 11-60V) | None listed | 800W Alternator Charger, full in 1.3 h (EcoFlow) | 32°F |
| [Jackery Explorer 1000 v2](https://www.jackery.com/products/jackery-explorer-1000-v2), 1,070Wh | $559, in stock | 1.25 h; 50 min emergency mode | 400W (2 ports) | Car adapter, 12 h | Jackery DC-DC, about 3 h | 32°F |
| [BLUETTI AC180](/go/bluetti-ac180), 1,152Wh | $549, sold out | 1,440W turbo, 1.3-1.8 h | 500W (12-60V) | 12/24V, 12-12.5 h at 100W | Charger 1 (bundle only) | 32°F |
| [Anker SOLIX C1000 Gen 2](https://www.ankersolix.com/products/c1000-gen2), 1,024Wh | No price on Anker's page | 1,600W UltraFast, 49 min; 1,200W standard | 600W | None listed | "Upcoming," per Anker | 32°F |
| [EcoFlow RIVER 2 Pro](https://us.ecoflow.com/products/river-2-pro-portable-power-station), 768Wh | $389, sold out, pre-order | 940W, 70 min | 220W | 12/24V, 100W max | Not listed | 32°F |
| [BLUETTI AC70](/go/bluetti-ac70), 768Wh | $359, sold out | 950W turbo, about 1.5 h | 500W | 12/24V | Not listed | 32°F |
| [EcoFlow DELTA 3 Max](/go/ecoflow-delta-3-max), 2,048Wh | $949, sold out; $899 special order at [B&H](https://www.bhphotovideo.com/c/product/1926046-REG/ecoflow_efd3m_g_us_delta_3_max_portable.html) | 1,800W, 80% in 68 min | 500W | None (car port is output only) | 500W Alternator Charger | 32°F |
| [Jackery Explorer 2000 v2](https://www.jackery.com/products/explorer-2000-v2-portable-power-station-series), 2,042Wh | $1,499, stock not shown | 1,800W, about 2 h | 400W | 8A, about 24 h | Jackery DC-DC, about 5.6 h | 32°F |
| [Anker SOLIX C2000 Gen 2](https://www.ankersolix.com/c2000-gen2), 2,048Wh | No price on Anker's page | 1,800W, 1 h 28 min; gas generator listed at 1,800W | 800W, full in 3 h | 100W, 23 h | 800W, full in 3 h | 32°F (page also says -4°F) |

Specs and stock from each maker's page, several of them stored copies from Dec 27; AC70 input from BLUETTI's page on Dec 25. Charging temperatures from the maker pages or manuals: EcoFlow and Jackery 32-113°F, BLUETTI and Anker 32-104°F.

Look at the 12V column before you count on your car. On a 2kWh station, 100W from a lighter socket means a full day of idling for one refill. That's why the alternator chargers exist: Jackery's DC-DC unit is $269 and pushes up to 600W from the car's electrical system. We compared eight of them, with brand compatibility and the smart-alternator catch, in [the best alternator charger for a power station](/guides/best-alternator-charger-for-power-station/).

## Why won't my power station charge in the cold?

Because the battery is below 32°F, and every station above is built to refuse a charge there. EcoFlow's own advice is to bring the station inside before trying to charge it; below freezing they "charge very slowly or not at all." Lithium cells can be damaged by charging when frozen, so the battery management system blocks it.

This catches people in winter outages more than any other limit. The station sits in a cold garage or car, the solar panel is out in the sun, and nothing goes in. Charge it in a heated room and run a cord or the solar cable to it. If it's been in the cold, give it time to warm up before plugging in.

The exception is BLUETTI's sodium-ion [Pioneer Na](/go/bluetti-pioneer-na), which BLUETTI rates to charge down to 5°F. Our guide to [power stations in the cold](/guides/do-portable-power-stations-work-in-the-cold/) covers it and the few lithium models with battery heaters.

## How much can solar charge a power station in winter?

About a third of what it does in June. PVWatts puts Minneapolis at 2.16 peak sun hours a day in December against 6.20 in June, per [TheGreenWatt's December 2026 run](https://www.thegreenwatt.com/minnesota-peak-sun-hours/). We knock off 25% for panel heat, angle, wiring and conversion losses, which is our estimate, not a maker figure.

The math for one 200W panel:

- December: 200W × 2.16 h × 0.75 = **324Wh a day**. A 1,024Wh station takes about 3.2 sunny days.
- June: 200W × 6.20 h × 0.75 = 930Wh a day, a little over one day.

Clouds and snow cut it further, and a thin overcast can drop the panel below the voltage the station needs to start charging at all, Jackery says. Owners on an [iRV2 thread](https://www.irv2.com/posts/23945205/) in Minnesota report flat 400W roof arrays making 140W to 200W at peak in October and November. That's an RV setup, not a power station, but it's the same sun.

So solar keeps a small load topped up in winter. It won't refill a big station during a storm. In the south or in summer it pulls far more weight, which our [solar with battery vs without guide](/guides/solar-with-battery-vs-without/) covers for whole-home systems.

## What's the best plan for a long outage?

Mix two methods. For a multi-day winter outage with a fridge on the station, we'd plan on a small inverter generator for the bulk refills and the car as the backup. Our [runtime calculator](/outage-runtime-calculator/) tells you how many hours a full charge buys, which sets how often you'll need to refill. For a 68W-average fridge, a 1kWh station at 85% usable lasts about 13 hours, so one generator hour per day covers it.

If you don't own a generator and don't want one, plan around the car with an alternator charger, and size the station so one charge covers a night. The [power station size calculator](/power-station-size-calculator/) helps with that, and our [home backup station picks](/guides/best-power-station-for-home-backup/) start at the sizes that make sense for a house. For the rest of the prep list, see [how to prepare for a winter power outage](/guides/how-to-prepare-for-a-winter-power-outage/).

## Who shouldn't bother with all this?

If your outages are an hour or two, a charged station is enough on its own; recharge it from the wall when power returns. And if you lose power for days every winter, a station you refill by hand gets old fast. That's when a [portable generator with an interlock or a standby unit](/guides/portable-power-station-vs-generator/) starts to make more sense.

## Safety notes

Generators and idling cars make carbon monoxide. Run them outdoors only, away from windows, doors and vents, never in a garage even with the door open, and keep CO alarms working inside. Plug the station into the generator's outlet with a properly rated outdoor cord; never connect anything to house wiring without a transfer switch or interlock installed by a licensed electrician. Keep the station dry and its vents clear, and follow the maker's temperature limits. If a medical device such as a CPAP depends on it, confirm its power needs with your doctor or the device maker.

**Price check (Dec 27, 2026):** the cheapest 1kWh station we found in stock was the Jackery Explorer 1000 v2 at $559 from Jackery. Jackery's DC-DC alternator charger was $269 on Jackery's store.

**What we couldn't verify:** fuel use while idling a car (the DOE pages we read give national totals, not gallons per hour); a current price for either Anker station or for EcoFlow's alternator chargers; BLUETTI's car input rating in amps; and the cause in the owner threads where generators wouldn't charge a station.

## FAQ

**How do you charge a power station without electricity?** Use a gas generator outdoors, a car (12V socket or alternator charger) or solar panels. A generator is fastest, at about an hour for 1kWh.

**Can I charge my power station from my car while idling?** Yes, with the engine running and the car outside, never in a garage. Through the 12V socket it adds only about 100W, so a 1kWh station takes around 12 hours.

**Will a regular generator charge a power station?** Often, but not always. Makers want stable AC output above the station's input rating, and an inverter generator meets that more reliably than an open-frame one.

**Can you use a power station while it's charging?** Most of these support pass-through, so you can run the fridge while the generator refills the battery. Jackery lists a bypass mode of up to 1,500W on the 1000 v2.

**Why is my solar panel not charging my power station?** In winter, check the battery temperature first, then the light: below 32°F the station won't accept a charge, and thin cloud can drop the panel below the voltage it needs.

**How many solar panels do I need to charge a power station in winter?** For a 1kWh station in one December day in the northern US, about 650W of panels on a clear day, by the math above. Most people use solar to top up, not refill.

## Sources

- Maker pages read Dec 27, 2026: linked in the table (EcoFlow, Jackery, BLUETTI and Anker; several were stored copies). [EcoFlow DELTA 3 Plus FAQ](https://www.ecoflow.com/ca/blog/ecoflow-delta-3-plus-faq); [Jackery Explorer 2000 v2 FAQ](https://www.jackery.com/blogs/jackery-faqs/explorer-2000-v2-basic-information); [Jackery DC-DC Alternator Charger](https://www.jackery.com/products/jackery-dc-dc-alternator-charger).
- Generator charging: [Jackery on generator charging](https://www.jackery.com/blogs/product-guides/can-i-charge-my-jackery-with-a-generator); [Jackery outage FAQ](https://www.jackery.com/blogs/jackery-faqs/during-a-power-outage-can-i-use-a-generator-to-charge-a-portable-power-station); [Anker on clean power from portable generators](https://www.ankersolix.com/blogs/portable-power-station/how-to-generate-clean-power-using-portable-generator).
- Fuel: Honda [EU2200i specs](https://powerequipment.honda.com/Generators/models/eu2200i); [AAA national average](https://gasprices.aaa.com/?stream=topGas), Dec 27, 2026.
- Cold charging: [EcoFlow on cold weather](https://www.ecoflow.com/us/blog/portable-power-stations-cold-weather); [Backup Power Hub manual roundup](https://backuppowerhub.com/power-station-freezing-temperatures-charging-storage/).
- Winter solar: [TheGreenWatt, Minnesota peak sun hours from PVWatts](https://www.thegreenwatt.com/minnesota-peak-sun-hours/); [Jackery troubleshooting](https://www.jackery.com/blogs/product-guides/why-is-my-jackery-not-charging-common-causes-and-fixes); [iRV2 owner thread](https://www.irv2.com/posts/23945205/).
- Owner threads: [4WDTalk](https://www.4wdtalk.com/forum/threads/champion-2000-watt-portable-inverter-generator-to-charge-jackery-1000.2961); [DIY Solar Forum](https://diysolarforum.com/threads/help-i-dont-kno-what-im-doing-wrong.75461).
