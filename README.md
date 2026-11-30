# Rebuilding ISO New England's Net ICR from public data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillEdwards42/isone-resource-adequacy/blob/main/net_icr_2027_28.ipynb)

Every year ISO New England works out how much capacity the region needs so that load is shed no more than one day in ten years. For the 2027–28 third annual reconfiguration auction, its Net Installed Capacity Requirement (Net ICR) is **29,670 MW**.

I wanted to see how close I could get to that number using only the files ISO-NE posts publicly, with a model small enough that I can explain every line of it. This repository is that attempt: one notebook, [`net_icr_2027_28.ipynb`](net_icr_2027_28.ipynb), a Monte Carlo simulation in Python.

## What came out

| | ALCC, MW | Net ICR, MW | vs. published |
|---|---:|---:|---:|
| Peak exactly as forecast | 5,917 | 28,180 | −5.0% |
| With load uncertainty | 4,020 | **29,928** | **+0.9%** |
| ISO-NE, published | 4,286 | 29,670 | |

ALCC is the additional load carrying capability: how much the peak load can rise before the system is at the one-day-in-ten criterion. The Net ICR follows from it.

**Load uncertainty is most of the story.** If the summer peak always comes in exactly at the forecast, the system looks like it needs about 1,500 MW less than ISO-NE says. Once the peak is allowed to vary (nine load levels, fitted to the published 50/50 and 90/10 peaks), the requirement rises by about 1,750 MW and lands 0.9% above the published figure.

**That 0.9% is not a precision claim.** On ALCC, which is what the simulation actually produces, I am 6% low (4,020 against 4,286 MW), and at ISO-NE's own Net ICR my model's LOLE is about 0.15, not 0.1. The result also moves with how I cut off the hot end of the load distribution, where most of the shortage hours are. A quick check outside the notebook, with the same simulated outages, gives 0.2% under the published figure if the tail is cut at 1.5 standard deviations and 1.7% over if it is cut at 3. So "within about 2%, whichever tail I assume" is the fair summary. That check is the next thing to go into the notebook.

**And the match is near the criterion, not along the whole curve.** ISO-NE publishes its LOLE at every level of capacity, so I drew mine next to it.

![LOLE at each level of capacity: this model beside ISO-NE's](figures/lole_curve.png)

The two curves cross just below the criterion, at about 0.07 days a year, and mine is clearly steeper. At 27,350 MW I get 2.5 days a year where ISO-NE has 0.74; at 31,908 MW I get 0.0016 where ISO-NE has 0.011. ISO-NE's shortages also last longer: its published system MRI at the Net ICR is −0.82 hours a year, which I read as about 0.8 shortage hours a year, where my model has 0.37. I have not tested why. Their model has sources of variation that mine lacks (each unit's own outage rate, behind-the-meter solar, load levels that change through the year), but more spread on its own would also raise the requirement, so something else in my model must be offsetting it. So I don't read the 0.9% as "the model is right". I read it as: a simple model with a plausible spread of load lands in the right place, and this chart shows where it stops agreeing.

**Big units are worth less than their availability.** The last part of the notebook applies the accreditation method of ISO-NE's proposed capacity market reform, the relative Marginal Reliability Impact (rMRI), to the same system. For a unit with no energy limit that is either working or out, rMRI comes down to the share of the shortage hours in which the unit is working (the notebook calls them short hours).

![rMRI against unit size](figures/rmri_by_unit_size.png)

The two largest units on the system (about 1,250 MW each) are available 96.7% of the time, but they are working in only about 82% of the shortage hours, because their own outages are among the main reasons there is a shortage. Small units score almost exactly their availability. ISO-NE describes the same effect in its own material.

Read the chart as a pattern, not as ISO-NE's numbers: it is today's single-season system with one outage rate per category. The orange points are the steam units I put in ISO-NE's Fossil category (oil, wood and waste). Batteries and pumped storage are in there as ordinary units with no energy limit, so their values mean little, and the blue points at 602, 681 and 1,004 MW are tie benefits, not generators.

## How it works

1. **Load.** ISO-NE's metered hourly load for 2002, the load shape ISO-NE itself uses for the ICR, scaled so that its peak is the 2027–28 forecast of 26,544 MW.
2. **Supply.** 407 generators from the 2026 CELT report (everything that is not solar, wind or run-of-river hydro), each given one of ISO-NE's nine resource categories, scaled to the category's 2027–28 total and given the category's outage rate (EFORd). The tie benefits over the four interconnections with neighboring systems join them as units. Everything else (intermittent resources, demand resources, imports, operator actions) is 6,044 MW that is the same in every hour.
3. **Simulation.** 5,000 years. On each day every unit is drawn working or out. An hour is short when load is above what is available, and LOLE is the average number of days a year with a short hour.
4. **Requirement.** The system has more capacity than it needs, so the load is raised in every hour until LOLE is 0.1 days a year. The increase at the peak is the ALCC, and Net ICR = capacity resources ÷ (1 + ALCC ÷ peak), which is ISO-NE's formula. The capacity resources are the 34,461 MW that can be bought in the auction: all supply less tie benefits and the operator actions.
5. **Check.** Before running it on New England I ran it on a three-unit system that I had solved by hand: 0.10223 of days short in the simulation, 0.10225 exactly.

## What I assumed, and what is missing

These choices are mine, not ISO-NE's:

- **The shape of load uncertainty.** For this auction's forecast ISO-NE gives two points, the 50/50 and the 90/10 peak. I put a normal distribution through them: nine levels, cut at two standard deviations. ISO-NE's wider forecast (2026 CELT, sheet 1.6) has ten points, up to 95/5, and on the hot side it is close to normal up to there. Nothing is published beyond 95/5, and that is where the shortage hours are: the hottest level, 4% of summers, carries 65% of them. This is the assumption that matters most.
- **Which category each generator belongs to.** ISO-NE does not publish that mapping. Mine reproduces the combined cycle, nuclear and hydro totals within about 1%. The others are off by 9% (fossil steam) to 44% (co-located batteries), and the tiny miscellaneous group by more than that, which is why every category is scaled to ISO-NE's total.
- **Outages last a whole day, and days are independent.** That gives the right LOLE, and it understates how much one year differs from the next.

The model leaves out:

- planned maintenance (4.6 weeks a year on average in ISO-NE's assumptions, scheduled outside the peak months);
- each unit's own outage rate, and its actual size in 2027–28;
- behind-the-meter solar as an hourly profile (I scale the 2002 load shape to the forecast peak);
- seasonal peaks: one factor, set by the summer peak, scales the whole year;
- imports and active demand resources as separate units;
- the zonal requirements, and energy limits on batteries and pumped storage.

Sampling error is small next to all of this: at 5,000 simulated years, one standard error of LOLE at the criterion is about 25 MW of Net ICR.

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
