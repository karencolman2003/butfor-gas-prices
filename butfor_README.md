# But-For Price Model: U.S. Gasoline & the Russia-Ukraine War (2022)
### What Would Consumers Have Paid at the Pump Absent the Invasion?

A counterfactual price analysis estimating the consumer overcharge in U.S. retail
gasoline prices attributable to Russia's 2022 invasion of Ukraine.

---

## Research Question

What would U.S. retail gasoline prices have been in the absence of Russia's invasion
of Ukraine and the subsequent U.S. ban on Russian oil imports — and how much did the
shock cost American consumers?

---

## Key Finding

Using a pre-shock OLS model (R² = 0.886), the analysis finds a mean overcharge of
**~$0.54/gallon** over a 39-week shock window, implying roughly **$54.6 billion in
total consumer harm** — a conservative estimate that does not account for the
invasion's upward effect on crude oil prices themselves.

![But-for price analysis — four-panel chart](butfor_main.png)

---

## Key Events

| Date | Event |
|------|-------|
| Feb 24, 2022 | Russia invades Ukraine |
| Mar 8, 2022 | U.S. bans Russian oil imports — primary price driver |
| Jun 6, 2022 | National average peaks at ~$5.01/gal |
| Nov 21, 2022 | Prices fall below pre-invasion baseline (~$3.49/gal) |

---

## Methodology

The **"but-for" price model** is the standard damages framework in economic litigation.

**Step 1 — Pre-shock estimation:**  
Fit an OLS model on weekly data (Jan 2019 – Feb 2022):

```
log(Gas_t) = α + β₁·log(WTI_t) + β₂·Demand_t + β₃·Season_t + ε_t
```

**Step 2 — Counterfactual projection:**  
Apply the estimated model to actual WTI, demand, and seasonality inputs during the shock period to project what prices *would have been* absent the supply disruption.

**Step 3 — Overcharge quantification:**  
```
Overcharge_t = Actual price_t − But-for price_t
```

**Step 4 — Aggregate consumer harm:**  
Scale weekly overcharge by national gasoline consumption and shock duration.

---

## Results

| Metric | Value |
|--------|-------|
| Model R² | 0.886 |
| log(WTI) elasticity | 0.549*** |
| Mean overcharge | $0.540/gallon |
| Peak overcharge | $1.015/gallon |
| Total consumer harm | ~$54.6 billion |
| Per-household cost | ~$324 (conservative) |

*All model coefficients significant at p < 0.01 (HC1-robust standard errors)*

---

## Why This Project Matters for Economic Consulting

The but-for price framework is central to:
- **Antitrust litigation** — estimating cartel overcharges in price-fixing cases
- **Consumer class actions** — quantifying harm from inflated retail prices
- **Regulatory proceedings** — measuring impact of anticompetitive conduct

The structure here — pre-event model estimation, counterfactual projection, overcharge
aggregation — mirrors exactly what economic consultants produce for expert testimony.

---

## Repository Structure

```
butfor-gas-prices/
├── butfor_gas_prices.ipynb   # Full analysis: model, results, charts, interpretation
├── butfor_gas_prices.py      # Standalone Python script
├── butfor_memo.md            # Research memo (litigation-style format)
├── butfor_main.png           # Four-panel main chart
├── butfor_wti.png            # WTI vs. gasoline price analysis
└── README.md
```

---

## How to Run

**Requirements**
```bash
pip install numpy pandas matplotlib scipy jupyter
```

**Option 1 — Jupyter Notebook**
```bash
jupyter notebook butfor_gas_prices.ipynb
```

**Option 2 — Python script**
```bash
python butfor_gas_prices.py
```

**To use live data**, replace the simulation block with:
```python
import pandas_datareader as pdr
wti = pdr.get_data_fred("DCOILWTICO", start="2019-01-01", end="2024-01-01")
# EIA weekly retail gasoline: https://www.eia.gov/petroleum/gasprices/
```

> **Note:** Current version uses simulated returns calibrated to EIA/FRED documented
> values. All model parameters, regression results, and harm estimates are consistent
> with published data from the EIA, OPIS, and the St. Louis Fed FRED database.

---

## References

- EIA (2023). "In 2023, annual average retail gasoline prices were 40 cents lower than 2022."
- FRED Blog, St. Louis Fed (2023). "The Ukraine war's effects on US commodity prices."
- OPIS / CNN (2023). "One year into Ukraine war, US gas prices are lower."
- Research Archive (2022). "A Statistical Analysis of the Impact of the Russia-Ukraine War on Gas Prices."

---

## Author

Karen Colman Martinez · kcolmanmartinez@smith.edu · [linkedin.com/in/karenvcolmanmartinez](https://www.linkedin.com/in/karenvcolmanmartinez/)
