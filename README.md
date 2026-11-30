# Rebuilding ISO New England's Net ICR from public data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillEdwards42/isone-resource-adequacy/blob/main/net_icr_2027_28.ipynb)

Every year ISO New England works out how much capacity the region needs so that load is shed no more than one day in ten years. For the 2027–28 third annual reconfiguration auction, its Net Installed Capacity Requirement (Net ICR) is **29,670 MW**.

I wanted to see how close I could get to that number using only the files ISO-NE posts publicly, with a model small enough that I can explain every line of it. This repository is that attempt: one notebook, [`net_icr_2027_28.ipynb`](net_icr_2027_28.ipynb), a Monte Carlo simulation in plain Python.

## What came out

| | ALCC, MW | Net ICR, MW | vs. published |
|---|---:|---:|---:|
| Peak exactly as forecast | 5,917 | 28,180 | −5.0% |
| With load uncertainty | 4,020 | **29,928** | **+0.9%** |
| ISO-NE, published | 4,286 | 29,670 | |

ALCC is the additional load carrying capability: how much the peak load can rise before the system is at the one-day-in-ten criterion. The Net ICR follows from it.

**Load uncertainty is most of the story.** If the summer peak always comes in exactly at the forecast, the system looks like it needs about 1,500 MW less than ISO-NE says. Once the peak is allowed to vary (nine load levels, fitted to the published 50/50 and 90/10 peaks), the requirement rises by about 1,750 MW and lands within 1% of the published figure.

**But the match is at the criterion, not along the whole curve.** ISO-NE publishes its LOLE at every level of capacity, so I drew mine next to it.

![LOLE at each level of capacity: this model beside ISO-NE's](figures/lole_curve.png)

The two curves cross near 0.1 days a year, and mine is clearly steeper. At 27,350 MW I get 2.5 days a year where ISO-NE has 0.74; at 31,908 MW I get 0.0016 where ISO-NE has 0.011. The likely reason is that their model has more sources of variation than my nine load levels (each unit's own outage rate, maintenance, behind-the-meter solar, load levels that change through the year), so its shortages are spread over more conditions. So I don't read the 0.9% as "the model is right". I read it as: a simple model with a plausible spread of load lands in the right place, and this chart shows where it stops agreeing.

**Big units are worth less than their availability.** The last part of the notebook applies the accreditation method of ISO-NE's proposed capacity market reform, the relative Marginal Reliability Impact (rMRI), to the same system. For a unit that is either working or out, rMRI comes down to the share of the shortage hours in which the unit is working.

![rMRI against unit size](figures/rmri_by_unit_size.png)

The largest unit on the system (1,249 MW) is available 96.7% of the time, but it is working in only 82.7% of the shortage hours, because its own outage is one of the main reasons there is a shortage. Small units score almost exactly their availability. ISO-NE describes the same effect in its own material. My values come from today's single-season system with one outage rate per category, so they show the pattern, not ISO-NE's numbers.

## How it works

1. **Load.** ISO-NE's metered hourly load for 2002, the load shape ISO-NE itself uses for the ICR, scaled so that its peak is the 2027–28 forecast of 26,544 MW.
2. **Supply.** 407 generators from the 2026 CELT report (everything that is not solar, wind or run-of-river hydro), each given one of ISO-NE's nine resource categories, scaled to the category's 2027–28 total and given the category's outage rate. The four tie lines that carry tie benefits join them as units. Everything else (intermittent resources, demand resources, imports, operator actions) is 6,044 MW that is the same in every hour.
3. **Simulation.** 5,000 years. On each day every unit is drawn working or out. An hour is short when load is above what is available, and LOLE is the average number of days a year with a short hour.
4. **Requirement.** The system has more capacity than it needs, so the load is raised in every hour until LOLE is 0.1 days a year. The increase at the peak is the ALCC, and Net ICR = capacity ÷ (1 + ALCC ÷ peak), which is ISO-NE's formula.
5. **Check.** Before running it on New England I ran it on a three-unit system that I had solved by hand: 0.10223 of days short in the simulation, 0.10225 exactly.

## What I assumed, and what is missing

These choices are mine, not ISO-NE's:

- **The shape of load uncertainty.** Only the 50/50 and 90/10 peaks are public. I assume a normal spread through those two points, nine levels, cut at two standard deviations. This is the assumption that matters most: the hottest level, 4% of summers, carries 65% of the shortage hours.
- **Which category each generator belongs to.** ISO-NE does not publish that mapping. Mine reproduces the combined cycle, nuclear and hydro totals within about 1%, and every category is then scaled to ISO-NE's total.
- **Outages last a whole day, and days are independent.** That gives the right LOLE, and it understates how much one year differs from the next.

The model leaves out:

- planned maintenance (4.6 weeks a unit a year on average in ISO-NE's assumptions);
- each unit's own outage rate, and its actual size in 2027–28;
- behind-the-meter solar as an hourly profile (I scale the 2002 load shape to the forecast peak);
- imports and active demand response as separate units;
- the zonal requirements, and energy limits on batteries.

## Run it

Open the notebook in Colab with the badge at the top and choose *Runtime → Run all*. It downloads three files from iso-ne.com and needs nothing else. A full run takes about 25 minutes; two cells do most of the waiting (the search with load uncertainty, and the LOLE curve). Every run is seeded, so you should get exactly the numbers above. The notebook is saved here with all of its output, so you can also just read it. To run it on your own machine you need Python with numpy, pandas, matplotlib and openpyxl.

## Sources

All from iso-ne.com:

- [Hourly system load, 2002](https://www.iso-ne.com/static-assets/documents/markets/hstdata/hourly/syslds_eei/2002_eei_loads.txt), in EEI format
- [2026 CELT report](https://www.iso-ne.com/static-assets/documents/100035/2026_celt.xlsx): the generator list
- [ICR-related values for the 2027–28 ARA 3](https://www.iso-ne.com/static-assets/documents/100040/a07_hqiccs_icr_related_values.zip): the results presentation, and the demand-curve workbook with ISO-NE's LOLE curve
- [ICR-related values: assumptions](https://www.iso-ne.com/static-assets/documents/100038/a02_icr_related_values_development_presentation.pdf): forecast peaks, resource categories, outage rates
- [ICR Reference Guide](https://www.iso-ne.com/static-assets/documents/2021/06/icr-reference-guide.pdf): the method, including the 2002 load shape and load forecast uncertainty
- [Capacity auction reforms: overview and summary of design updates, September 2026](https://www.iso-ne.com/static-assets/documents/100039/a04a_mc-rc-tc_2026_09_08-10_overview_summary_design_updates.pdf): how rMRI is calculated (p. 38)
- [Non-energy-limited thermal modeling and accreditation, October 2025](https://www.iso-ne.com/static-assets/documents/100028/a03.1c_mc_rc_10.15-16_car-sa_non-energy-limited-thermal-memo.pdf): the effect of unit size (section 5.3)

Corrections are welcome: please open an issue.
