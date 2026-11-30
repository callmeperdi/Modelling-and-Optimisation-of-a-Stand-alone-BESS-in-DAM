# Day-Ahead Market Arbitrage Optimisation for a Stand-alone BESS

A Python notebook that solves a Mixed-Integer Linear Program (MILP) for the profit-maximising charge/discharge schedule of a stand-alone Battery Energy Storage System (BESS) in the Greek Day-Ahead Market (DAM), using real HEnEx market clearing prices.

The BESS is modelled as a **price-taker** with **perfect foresight** of the day-ahead prices, so the reported profit is an upper bound on what is achievable in practice.

## Contents

- [Features](#features)
- [Repository structure](#repository-structure)
- [Installation](#installation)
- [Input data](#input-data)
- [Usage](#usage)
- [Mathematical model](#mathematical-model)
- [Default parameters](#default-parameters)
- [Results](#results)
- [Assumptions and limitations](#assumptions-and-limitations)
- [Possible extensions](#possible-extensions)

## Features

- Reads daily HEnEx DAM result files (`.xlsx`) and extracts the 96 quarter-hourly market clearing prices (MCP).
- Builds and solves the MILP with `scipy.optimize.milp` (HiGHS backend); no commercial solver is needed.
- Enforces energy balance with charge/discharge efficiencies, SOC limits, power limits, a cyclic end-of-day condition, and a binary variable that forbids simultaneous charging and discharging.
- Produces two figures per day: DA Price / DA Offer / BESS Power, and State of Charge (SOC).

## Repository structure

```
.
├── bess_da_model.ipynb     # model, solver and plotting
├── data/                   # HEnEx result files (NOT tracked by git, see "Input data")
│   └── .gitkeep
├── output/                 # generated figures (PNG)
├── .gitignore
└── README.md
```

## Installation

Python 3.9+ and SciPy 1.9+ are required (`scipy.optimize.milp` was introduced in SciPy 1.9).

```bash
python -m pip install numpy pandas scipy matplotlib openpyxl ipykernel
```

On Windows, use `py -m pip install ...` if `pip` is not on your PATH. To open the notebook in a browser, also install `notebook` (`python -m pip install notebook`); in VS Code, install the Jupyter extension and select the Python interpreter that has these packages.

## Input data

The data files are **not included in this repository**. Download them yourself from the HEnEx website, [Day-Ahead Market publications](https://www.enexgroup.gr/el/markets-publications-el-day-ahead-market) (recent days) or the [DAM & IDM archive](https://www.enexgroup.gr/el/dam-idm-archive), and place them in the `data/` folder. Use of the data is subject to the HEnEx website terms of use.

The model reads the daily **Results** files:

```
YYYYMMDD_EL-DAM_Results_EN_v##.xlsx
```

Only two columns are used:

| Column | Description |
|---|---|
| `SORT` | Period index within the day (1-96 for quarter-hours) |
| `MCP` | Market clearing price in EUR/MWh (identical on all rows of a period) |

The code takes the first `MCP` value per `SORT` value, giving an array of 96 prices. Other columns, including the `Storage` rows of the national fleet, are not read. The charge, discharge and energy profiles are results of the optimisation.

## Usage

1. Download the Results files and place them in `data/`.
2. In the notebook, edit the `FILES` dictionary to list the days you want:

```python
FILES = {
    "21/12/2025": "data/20251221_EL-DAM_Results_EN_v01.xlsx",
    "21/06/2026": "data/20260621_EL-DAM_Results_EN_v01.xlsx",
}
```

3. Open `bess_da_model.ipynb` and run all cells (`jupyter notebook bess_da_model.ipynb`, or **Run All** in VS Code).

For each day the notebook prints the daily profit and saves two figures in `output/`:

- `power_offer_price_<DD-MM-YYYY>.png`
- `soc_<DD-MM-YYYY>.png`

Days whose file is missing are skipped with a message. If a file does not contain 96 periods (for example hourly data, or daylight-saving days with 92 or 100 periods), take `T` and `DT` from the data instead of the hard-coded values.

## Mathematical model

Let $T = 96$, $\Delta t = 0.25$ h and $\pi_t$ be the MCP of period $t$.

**Decision variables**

- $C_t \ge 0$: charging power (MW)
- $D_t \ge 0$: discharging power (MW)
- $E_t$: stored energy (MWh)
- $y_t \in \{0,1\}$: 1 = discharge, 0 = charge

**Objective**

$$
\max \; \Delta t \sum_{t=1}^{T} \pi_t \,(D_t - C_t)
$$

**Equality constraints**

$$
E_t = E_{t-1} + \Delta t\, \eta^c C_t - \Delta t\, \frac{D_t}{\eta^d}, \quad \forall t
$$

$$
E_0 = E_{\text{init}}, \qquad E_T = E_0
$$

**Inequality constraints**

$$
E^{\min} \le E_t \le E^{\max}
$$

$$
0 \le C_t \le (1 - y_t)\, P^{c,\max}, \qquad 0 \le D_t \le y_t\, P^{d,\max}, \qquad y_t \in \{0,1\}
$$

The binary variable is needed when prices can be zero or negative, where it can otherwise be profitable to charge and discharge at the same time ("burning" energy). With strictly positive prices and $\eta^c\eta^d < 1$, the problem reduces to an LP.

**Break-even condition.** Charging at price $\pi_c$ and discharging at $\pi_d$ is profitable when

$$
\eta^c \eta^d\, \pi_d > \pi_c \iff \frac{\pi_d}{\pi_c} > \frac{1}{\eta^c\eta^d}\approx 1.18 \quad (\eta = 0.92)
$$

**Solver form.** The decision vector is $x = [C^\top\; D^\top\; E^\top\; y^\top]^\top$ with $n = 4T+1 = 385$ variables (96 binary), and $3T+2 = 290$ linear constraints. Since `milp` minimises, the objective vector is $c_{C_t} = \Delta t\,\pi_t$, $c_{D_t} = -\Delta t\,\pi_t$, and the profit is $-c^\top x^\star$.

## Default parameters

These are illustrative values, not data of a real plant. Change them at the top of the notebook.

| Parameter | Variable | Value |
|---|---|---|
| Max charge / discharge power | `P_C_MAX`, `P_D_MAX` | 50 MW |
| Energy limits | `E_MIN`, `E_MAX` | 10 MWh, 200 MWh |
| Efficiency (charge = discharge) | `ETA_C`, `ETA_D` | 0.92 (round trip about 0.846) |
| Initial and final energy | `E0` | 100 MWh |
| Time step | `DT` | 0.25 h |
| Solver time limit | `time_limit` | 25 s |
| Relative MIP gap | `mip_rel_gap` | 1e-6 |

## Results

Results for the default parameters:

| Day | Mean MCP (EUR/MWh) | Min MCP | Max MCP | Profit (EUR) | Discharged energy (MWh) |
|---|---|---|---|---|---|
| 21/12/2025 (winter solstice) | 104.9 | 86.0 | 128.0 | 2,510 | 173.1 |
| 21/06/2026 (summer solstice) | 68.4 | -1.0 | 145.9 | 22,822 | 287.3 |

Profit depends mainly on the **spread** between low and high prices, not on the price level. On the winter day the mean price is higher but the range is narrow, so the roughly 15% round-trip loss consumes much of the margin. On the summer day, the midday price collapse (down to -1 EUR/MWh) followed by an evening peak gives a much larger arbitrage opportunity.

### 21/12/2025

![DA price, DA offer and BESS power, 21/12/2025](output/power_offer_price_21-12-2025.png)

![State of charge, 21/12/2025](output/soc_21-12-2025.png)

### 21/06/2026

![DA price, DA offer and BESS power, 21/06/2026](output/power_offer_price_21-06-2026.png)

![State of charge, 21/06/2026](output/soc_21-06-2026.png)

The solver reported successful termination for both days. The solutions were not cross-checked with a second solver.

## Assumptions and limitations

- Price-taker: BESS bids do not change the clearing price.
- Perfect foresight of prices, so profits are upper bounds.
- Day-Ahead Market only (no intraday, balancing or reserve markets).
- No degradation cost, regulated or network charges, or taxes.
- Constant efficiencies (independent of power, SOC and temperature) and no self-discharge.
- No network constraints other than the power limits.
- The BESS offer equals its actual power (no imbalances), so "BESS Power" and "DA Offer" coincide in the plots.

## Possible extensions

- Degradation cost in the objective: subtract $c_{\deg}\,\Delta t\,(C_t + D_t)$ per period.
- Daily cycle limit: $\Delta t \sum_t D_t \le N_{\text{cyc}}(E^{\max} - E^{\min})$.
- Stochastic price scenarios with a CVaR risk measure (offers common to all scenarios).
- Reserve participation with additional capacity variables and shared power/energy constraints.
- Comparison with the real schedule of the national storage fleet (`Storage` rows) after normalisation to the modelled BESS size.

## License

Add a license of your choice (for example MIT) before publishing. Market data files remain subject to the HEnEx terms of use.
