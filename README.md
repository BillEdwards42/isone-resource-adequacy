# Rebuilding ISO New England's Net ICR from public data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillEdwards42/isone-resource-adequacy/blob/main/net_icr_2027_28.ipynb)

**Video walkthrough (10 min):** [Rebuilding ISO New England's Net ICR from Public Data (YouTube)](https://youtu.be/804OmeIWIvY) — a narrated slide-by-slide walkthrough of the data, assumptions, Monte Carlo simulation, and rMRI accreditation results.

ISO New England's Net Installed Capacity Requirement (Net ICR) is the capacity New England needs to hold loss-of-load expectation (LOLE) to **0.1 days a year**. For the 2027–28 third annual reconfiguration auction (ARA 3), ISO-NE's published Net ICR is **29,670 MW**, calculated in GE MARS using unit-level data that is not public.

This repository (`net_icr_2027_28.ipynb`) is one Python Monte Carlo notebook with two goals:

1. **Rebuild the 2027–28 Net ICR from public ISO-NE files only**, in a model small enough to follow line by line, and compare it against ISO-NE's published requirement (**29,928 MW** with load uncertainty, **+0.9%** vs. 29,670 MW).
2. **Apply the accreditation method of ISO-NE's proposed capacity market reform (rMRI)** to that same fleet (**23,959 MW** accredited across **27,754 MW** of generators, or **86.3%** against **92.0%** availability).

## Data and setup

### 1. Load

![Daily peak of the 2002 load shape scaled to the 2027-28 forecast peak](figures/load_shape.png)

- **Hourly shape (ISO-NE):** Metered hourly system load from 2002 (8,760 hours, 127.5 TWh, peaking at 25,348 MW on 14 August 2002 hour ending 15), which ISO-NE uses as its hourly load profile for the ICR (ICR Reference Guide, section 5.4.1; ICR assumptions presentation, p. 12).
- **Forecast peak (ISO-NE):** 26,544 MW, the 50/50 summer peak forecast for 2027–28 (ICR assumptions, p. 11).
- **Scaling (my choice):** Every hour of 2002 is multiplied by one factor (26,544 ÷ 25,348 = **1.047**, 133.5 TWh) so the annual peak equals 26,544 MW. ISO-NE scales to seasonal peaks and models behind-the-meter solar as a separate hourly profile; here one factor scales the whole year.

### 2. Generators

- **Generator list (ISO-NE):** Sheet `2.1 Generator List` of the 2026 CELT report (3,142 rows). Excluding 2,720 solar, wind, and run-of-river hydro entries (counted in ISO-NE's intermittent supply line) and 15 units with 0 MW summer capability leaves **407 generating units** totaling 26,828 MW. Summer capability is used all year, matching ISO-NE's practice for non-intermittent capacity resources (ICR Reference Guide, section 5.5.1).
- **Category mapping and scaling (my choice):** ISO-NE publishes summer MW totals and average forced outage rates (EFORd) for nine generator categories (27,754 MW total, ICR assumptions p. 24), without publishing unit-to-category assignments or unit-specific outage rates. I assigned each unit to a category by generator type and fuel, scaled each category to ISO-NE's 2027–28 total, and gave every unit its category's EFORd:

| Category | Units | 2026 CELT, MW | ISO-NE 2027–28, MW | Scale factor | EFORd |
|---|---:|---:|---:|---:|---:|
| Combined Cycle | 53 | 12,752 | 12,646 | 0.992 | 4.2% |
| Fossil | 35 | 3,727 | 4,092 | 1.098 | 23.9% |
| Nuclear | 3 | 3,357 | 3,358 | 1.000 | 3.3% |
| Combustion Turbine | 78 | 2,820 | 3,249 | 1.152 | 10.8% |
| Hydro, with pumped storage | 53 | 3,025 | 3,058 | 1.011 | 6.3% |
| Stand-alone battery | 38 | 687 | 810 | 1.179 | 5.0% |
| Co-located battery | 89 | 215 | 382 | 1.779 | 0.0% |
| Diesel | 29 | 103 | 93 | 0.899 | 15.3% |
| Miscellaneous | 29 | 143 | 66 | 0.462 | 13.6% |
| **All generators** | **407** | **26,828** | **27,754** | | **8.0%** |

### 3. Other supply

The remaining supply items come directly from ISO-NE's assumptions presentation (pp. 23–28), bringing total modeled supply to **36,440 MW**. Of that total, **34,461 MW** are capacity resources that count toward the Net ICR (all supply except tie benefits, OP-4 voltage reduction, and minimum system reserve):

| Supply | MW | ISO-NE outage rate | In this model |
|---|---:|---:|---|
| Generators (407 units in nine categories) | 27,754 | 8.0% average | Drawn working or out each day |
| Tie benefits (four interconnections) | 2,425 | 0.2% to 3.5% | 4 units, drawn working or out each day |
| Intermittent resources | 1,805 | 0% | Fixed in every hour |
| Passive demand resources | 2,361 | 0% | Fixed |
| Active demand resources | 676 | 20.8% | Fixed at average availability (535 MW) |
| Import capacity resources | 1,865 | 4.1% | Fixed at average availability (1,789 MW) |
| Voltage reduction (OP-4) | 254 | 0% | Fixed |
| Minimum system reserve | −700 | — | Fixed |
| **Total** | **36,440** | | **30,179 MW can fail; 6,044 MW fixed in every hour** |

### 4. Simulation and simplifications

Each run simulates **5,000 years**. On each day of a simulated year, each of the 411 variable units (407 generators plus 4 tie lines) is drawn working or out independently using its outage rate; an hour is short when load exceeds available supply (`working MW + 6,044 MW`). LOLE is the average number of days per year with at least one short hour.

Because the existing system has surplus capacity (`LOLE = 0` at forecast load), every hour's load is multiplied by one trial factor until `LOLE = 0.1` days a year. That peak increase is the additional load carrying capability (`ALCC = (multiplier − 1) × 26,544 MW`), and ISO-NE's formula gives `Net ICR = 34,461 ÷ multiplier` (gross `ICR = Net ICR + 1,004 MW` of HQICCs). Checked first on a three-unit system solved by hand (100, 100, and 200 MW against 250 MW), the simulation gives 0.10223 of days short against 0.10225 exact.

Compared with ISO-NE's GE MARS model, this model leaves out planned maintenance (4.6 weeks a year on average in ISO-NE's study, scheduled outside the peak months), unit-specific EFORd, hour-by-hour outage transitions (a failed unit is out for the full day and days are independent), seasonal peak scaling and winter intermittent ratings, separate behind-the-meter solar profiles, unit-level imports and active demand resources, energy limits on stand-alone batteries, and zonal transmission limits.

## Net ICR results

### Run 1: peak exactly as forecast

With the summer peak fixed at 26,544 MW, load has to rise by **22.3%** (`×1.2229`) before LOLE reaches 0.1 days a year. That gives an ALCC of **5,917 MW** (+38% vs. ISO-NE's 4,286 MW) and a Net ICR of **28,180 MW** (**−5.0%** vs. ISO-NE's 29,670 MW). Without weather uncertainty, the system appears more reliable than ISO-NE finds because the summer peak is treated as known in advance.

### Load uncertainty (my assumption)

![Nine load levels and probabilities](figures/load_levels.png)

ISO-NE models weather-driven load forecast uncertainty in GE MARS using up to ten load levels with probabilities (ICR Reference Guide, section 5.4.2), which are not published. In the assumptions presentation for this auction, ISO-NE gives two peak figures: the 50/50 forecast (26,544 MW) and the 90/10 peak (28,487 MW, 7.3% higher, exceeded one summer in ten).

- **Shape (my choice):** A normal distribution centered on the 50/50 peak (in the 2026 CELT, sheet 1.6, ISO-NE's ten exceedance levels up to 95/5 are also within 0.5% of normal on the hot side).
- **Amount (from ISO-NE's two peaks):** Putting 28,487 MW at the 90th percentile (`+1.2816` standard deviations) fixes the standard deviation at **5.71%**.
- **Levels (my choice):** Nine discrete load levels from −2 to +2 standard deviations; LOLE is the probability-weighted average across the nine levels.

### Run 2 beside ISO-NE's published values

| | ALCC, MW | vs. ISO-NE | Net ICR, MW | vs. ISO-NE |
|---|---:|---:|---:|---:|
| Run 1: peak as forecast | 5,917 | +38% | 28,180 | −5.0% |
| **Run 2: with load uncertainty** | **4,020** | **−6%** | **29,928** | **+0.9%** |
| ISO-NE, published | 4,286 | | 29,670 | |

Adding 1,004 MW of HQICCs gives gross ICR: **30,674 MW** published vs. **30,932 MW** in Run 2. Allowing the peak to vary adds 1,748 MW (`≈ 1,750 MW`) to Net ICR because shortage risk is one-sided: mild summers add zero shortage hours, while the hottest level (4% of summers, peak 29,576 MW) accounts for **65%** of all shortage hours.

## Whole LOLE curve

![LOLE at each level of capacity: this model beside ISO-NE's](figures/lole_curve.png)

ISO-NE publishes its full system LOLE curve (719 capacity levels, 10 MW apart from 26,690 to 33,850 MW, including ISO-NE's own load uncertainty) on sheet `System` of `ARA3_CCP2027-28_Demand_Curves_ISONE_Public.xlsx`.

Run 2 crosses 0.1 days a year close to ISO-NE's curve (crossing it at about 0.07 days a year near 30,100 MW) and runs steeper away from the criterion: at 27,350 MW Run 2 gives 2.5 days a year vs. ISO-NE's 0.74, and at 31,908 MW it gives 0.0016 vs. 0.011. At the criterion Run 2 averages 0.37 shortage hours a year, compared with ISO-NE's published system MRI of −0.82 hours a year at 29,670 MW. Why the slope is steeper away from 0.1 has not yet been tested.

## Accreditation: rMRI by category and by unit

Under ISO-NE's proposed Capacity Auction Reforms (CAR-SA, seasonal and accreditation), each resource is accredited at `capability × rMRI`, where relative Marginal Reliability Impact measures how much one extra MW of the resource reduces expected unserved energy relative to one MW of perfect capacity (CAR-SA proposal overview, Sept. 2026, pp. 38–39). For a unit with no energy limit that is either working in full or out, `rMRI` reduces to the share of shortage hours in which the unit is working. On the three-unit hand test, each 100 MW unit (95% available) scores 92.9% rMRI, while the 200 MW unit (90% available) scores 2.2% because almost every shortage occurs during its own outage.

Evaluated on the 407 generating units in Run 2 at the 0.1 LOLE criterion (0.371 shortage hours a year):

| Category | Units | MW | Availability | rMRI | Difference, points | Accredited MW |
|---|---:|---:|---:|---:|---:|---:|
| Combined Cycle | 53 | 12,646 | 95.8% | 93.1% | −2.7 | 11,769 |
| **Fossil** | **35** | **4,092** | **76.1%** | **60.6%** | **−15.5** | **2,478** |
| **Nuclear** | **3** | **3,358** | **96.7%** | **83.3%** | **−13.4** | **2,798** |
| Combustion Turbine | 78 | 3,249 | 89.2% | 87.5% | −1.7 | 2,842 |
| Hydro, with pumped storage | 53 | 3,058 | 93.7% | 91.6% | −2.1 | 2,802 |
| Stand-alone battery | 38 | 810 | 95.0% | 92.8% | −2.2 | 752 |
| Co-located battery | 89 | 382 | 100.0% | 100.0% | 0.0 | 382 |
| Diesel | 29 | 93 | 84.7% | 84.8% | +0.1 | 79 |
| Miscellaneous | 29 | 66 | 86.4% | 86.2% | −0.2 | 57 |
| **All generating units** | **407** | **27,754** | **92.0%** | **86.3%** | **−5.7** | **23,959** |

![rMRI against unit size](figures/rmri_by_unit_size.png)

Two patterns stand out, matching the two drivers ISO-NE names (outage rate and unit size; CAR-SA overview, p. 43):

- **Unit size:** Small units score close to their availability (`1 − EFORd`), and rMRI falls as unit size grows because a large unit's own outage helps cause shortages. Nuclear (3 units, 3,358 MW) drops 13.4 points from 96.7% availability to 83.3% rMRI; the two largest units, Seabrook (1,249 MW) and Millstone Point 3 (1,245 MW), are available 96.7% of the time and work in 82.7% and 80.5% (`≈ 82%`) of shortage hours.
- **Outage rate:** Fossil steam (35 oil, wood, and waste steam units in this mapping, 23.9% EFORd) drops 15.5 points from 76.1% availability to 60.6% rMRI.

Batteries and pumped storage have no energy limits in this single-season model, so their figures reflect forced-outage availability rather than storage duration accreditation under CAR-SA.

## Run it

Open [`net_icr_2027_28.ipynb`](net_icr_2027_28.ipynb) in Google Colab with the badge at the top and choose *Runtime → Run all*. It downloads three files directly from iso-ne.com and needs no local setup. A full run takes about 25 minutes (most of it in the load-uncertainty search and the LOLE curve). Every simulation is seeded, so every run reproduces the exact numbers above; saved outputs are also committed in the notebook. To run locally, install Python with `numpy`, `pandas`, `matplotlib`, and `openpyxl`.

## Sources

All public files from iso-ne.com (with the pages that list them):

- [Hourly system load, 2002 (`2002_eei_loads.txt`)](https://www.iso-ne.com/static-assets/documents/markets/hstdata/hourly/syslds_eei/2002_eei_loads.txt), listed on [System Loads in EEI Format](https://www.iso-ne.com/isoexpress/web/reports/load-and-demand/-/tree/sys-load-eei-fmt)
- [2026 CELT report (`2026_celt.xlsx`, sheet `2.1 Generator List`)](https://www.iso-ne.com/static-assets/documents/100035/2026_celt.xlsx), listed on [CELT Reports](https://www.iso-ne.com/system-planning/system-plans-studies/celt)
- [Proposed ICR-Related Values for 2027–28 ARA 3 (`a07_hqiccs_icr_related_values.zip`)](https://www.iso-ne.com/static-assets/documents/100040/a07_hqiccs_icr_related_values.zip): Oct. 20, 2026 results deck (p. 7) and `ARA3_CCP2027-28_Demand_Curves_ISONE_Public.xlsx` (`System` sheet), listed on [Reliability Committee Materials](https://www.iso-ne.com/committees/reliability/reliability-committee)
- [ICR-Related Values Development: assumptions (`a02_icr_related_values_development_presentation.pdf`)](https://www.iso-ne.com/static-assets/documents/100038/a02_icr_related_values_development_presentation.pdf): Aug. 27, 2026 PSPC presentation (forecast peaks, p. 11; categories and EFORd, p. 24; other supply, pp. 23–28), listed on [Installed Capacity Requirement](https://www.iso-ne.com/system-planning/resource-planning/installed-capacity-requirements)
- [ICR Reference Guide (rev. 2.0)](https://www.iso-ne.com/static-assets/documents/2021/06/icr-reference-guide.pdf): GE MARS overview (§4), 2002 load shape (§5.4.1), load forecast uncertainty (§5.4.2), summer Qualified Capacity (§5.5.1)
- [CAR-SA overview and summary of design updates (Sept. 8–10, 2026)](https://www.iso-ne.com/static-assets/documents/100039/a04a_mc-rc-tc_2026_09_08-10_overview_summary_design_updates.pdf): rMRI calculation (pp. 38–39) and drivers (p. 43)
- [Non-energy-limited thermal modeling and accreditation memo (Oct. 2025)](https://www.iso-ne.com/static-assets/documents/100028/a03.1c_mc_rc_10.15-16_car-sa_non-energy-limited-thermal-memo.pdf): unit size effect (§5.3)
