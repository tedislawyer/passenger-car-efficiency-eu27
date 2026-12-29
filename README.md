# Passenger-car efficiency and CO₂: two cars and the EU-27 trend

This project examines passenger-car efficiency and CO₂ at two distinct, complementary levels:

1. A hypothetical distance-weighted fuel-consumption comparison of two exact estate-car configurations, using ADAC Ecotest mode measurements.
2. A descriptive trend in average type-approval CO₂ emissions from newly registered passenger cars in the EU-27, using Eurostat dataset `sdg_13_31`.

These analyses are intentionally kept separate. The EU-wide aggregate is not matched to either ADAC vehicle and is not used to predict either car's consumption or emissions.
## Key findings

- In the urban-oriented hypothetical scenario, estimated consumption is 4.12 L/100 km for the Corolla and 5.90 L/100 km for the Octavia — a modelled difference of 1.78 L/100 km.
- In the motorway-oriented hypothetical scenario, estimates are 6.04 and 6.38 L/100 km, respectively — a modelled difference of 0.34 L/100 km.
- Eurostat's EU-27 type-approval series decreases from 157.5 g CO₂/km in 2007 to 98.3 g CO₂/km in 2025 (provisional), a descriptive change of 37.6%. The NEDC/WLTP transition and provisional status should be considered when interpreting this trend.

These findings describe different populations and measurements; the EU-wide trend is not evidence about the emissions of either tested car.

## Main deliverable

Open the [project notebook](corolla-octavia-bulgaria.ipynb) in Jupyter and run **Restart Kernel and Run All**. This relative link works when the README and notebook are saved in the same folder (for example, in the GitHub repository). A README is a description file; it does not itself launch Jupyter or connect to GitHub. The notebook contains the analysis, mathematical model, Python code, validation checks, charts, interpretation, limitations, source references and provisional self-assessment.

## Scenario model and analytical bounds

The scenario model combines ADAC's mode-specific fuel-consumption figures using the shares of distance driven in urban, rural, and motorway conditions. Let `u`, `r`, and `m` denote these shares, with `u + r + m = 1`.

For the reported ADAC figures, the modelled Octavia–Corolla difference is:

`Delta C = 2.4u + 0.5r` L/100 km.

If `alpha` is the share of non-motorway distance driven in urban conditions, then `u = alpha * (1 - m)` and `r = (1 - alpha) * (1 - m)`, where `0 <= alpha <= 1`. Substituting gives:

`Delta C = (1 - m) * (0.5 + 1.9 * alpha)`.

The modelled difference ranges from 0 L/100 km for an all-motorway profile to 2.4 L/100 km for an all-urban profile; an all-rural profile gives 0.5 L/100 km. These are bounds of the scenario model, not measured real-world outcomes.

## Reproduce the notebook

### Google Colab (recommended)

[Open the project notebook in Google Colab](https://colab.research.google.com/github/tedislawyer/passenger-car-efficiency-eu27/blob/main/corolla-octavia-bulgaria.ipynb). Connect to a runtime, then select **Runtime → Run all**. The notebook uses a dated Eurostat data snapshot, so it does not need to connect to the Eurostat API to run.

### Local Jupyter

Use Python 3.10 or later. Install the dependencies with `python -m pip install pandas matplotlib ipykernel jupyter`, then open the notebook, select a Python 3 kernel and run all cells from a fresh kernel.

If you refresh the Eurostat snapshot, update the values, status flags, retrieval date and API update timestamp together.


## Data and sources

- **ADAC Ecotest:** [Toyota Corolla Touring Sports 1.8 Hybrid Team Deutschland, test AT6301](https://assets.adac.de/image/upload/Autodatenbank/Autotest/at6301-toyota-corolla-touring-sports-18-hybrid-team-deutschland/toyota-corolla-touring-sports-18-hybrid-team-deutschland.pdf)
- **ADAC Ecotest:** [Škoda Octavia Combi 1.5 TSI ACT mHEV Selection DSG, test AT6469](https://assets.adac.de/image/upload/Autodatenbank/Autotest/at6469-skoda-octavia-combi-15-tsi-act-mhev-selection-dsg/skoda-octavia-combi-15-tsi-act-mhev-selection-dsg.pdf)
- **Eurostat:** [Dataset `sdg_13_31`, Average CO₂ emissions per km from new passenger cars](https://ec.europa.eu/eurostat/databrowser/view/sdg_13_31/default/table?lang=en)
- **Eurostat API query used for the snapshot:** [annual EU-27 values in g/km](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/sdg_13_31?lang=en&freq=A&geo=EU27_2020&unit=G_KM)

The notebook records the API check date, update timestamp, selected filters and status flags, and explains the NEDC/WLTP comparability issue. The latest observation in this snapshot is provisional. The Eurostat indicator is based on type approval and may differ from real-world emissions.

- **Eurostat CO₂ series:** [Average CO₂ emissions per km from new passenger cars (dataset `sdg_13_31`)](https://ec.europa.eu/eurostat/databrowser/view/sdg_13_31/default/table?lang=en). The 2025 observation is provisional.
- This EU-27 type-approval trend is analysed separately from the ADAC-based fuel-consumption scenario model.

## Scope and limitations

The driving-distance shares are illustrative scenarios, not measured or representative EU driving patterns. ADAC values refer to the exact tested configurations and test conditions. The EU-27 series describes newly registered passenger cars as an aggregate; it cannot establish the emissions, registrations or market share of the two tested trims. The project makes no causal claim linking the car comparison to the EU-wide trend.
The two ADAC results come from separate tests, not a simultaneous head-to-head comparison; interpret their difference as a comparison of reported test figures, not as a guarantee of real-world consumption for every driver.


## Before submission

- The author reports that all notebook cells ran successfully and both charts displayed. Save the executed notebook with outputs, then review the rendered English text, equations, units, source links and interpretation.
- Confirm applicable legal and source-reuse requirements and complete the self-assessment after testing.
- Host the project in a GitHub repository and ensure its history contains at least 10 meaningful commits, as required by the course guidelines. The commit history must document genuine project work; do not fabricate commits.
- Submit the repository link within the assigned term.
