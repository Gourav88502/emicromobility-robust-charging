# 🚲 Robust Charging Infrastructure Design under Demand Uncertainty

## ▶️ Live demo: **https://gourav88502.github.io/emicromobility-robust-charging/**

**The result in one sentence:** for a shared e-bike charging hub at the University of Warwick, the robust design is
**15 kWp solar · 0 kWh battery · 8 smart-managed bays** — smart charging is the cheapest robustness lever, and battery
storage only becomes useful once the grid connection weakens to roughly **8–10 kW**.

*Offline: open [`demo.html`](demo.html) from a clone — one self-contained file, nothing to install. Press **P** (or click
"Start 3-minute demo") for the guided Presenter tour.*

---

**Solar-powered charging hub for a shared e‑bike scheme — University of Warwick, Coventry (CV4 7AL)**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/tests-11%2F11%20passing-brightgreen.svg)](tests/test_pipeline.py)
[![Data](https://img.shields.io/badge/data-real%20PVGIS%20%2B%20NG--ESO%2C%20estimated%20demand-success.svg)](scripts/fetch_real_data.py)
[![CI](https://img.shields.io/badge/CI-build%20%26%20test-success.svg)](.github/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Reproducible](https://img.shields.io/badge/reproducible-one%20command-success.svg)](run_analysis.py)

> National Competition for Sustainable e‑Micromobility 2025‑26 · University of Warwick / British Council Going Global Partnerships
> **Theme 3 (primary)** — design of a solar‑PV charging station for a shared e‑bike/e‑scooter fleet
> **Theme 2 (secondary)** — route-based energy model + personal-vs-shared e‑bike charge/discharge profiles
> **Example site:** University of Warwick, Coventry (CV4 7AL) — the location named in the competition's Supplementary Data sheet

## ▶️ What the live demo can do

The demo page re-implements the dispatch engine and cost model in JavaScript, **validates
itself against this Python pipeline at load time (max Δ <0.005%)**, and lets you:
drag PV/battery/bay/grid sliders and watch the 8,760-hour × 15-scenario evaluation
re-run instantly · push demand **beyond the modelled futures with the ×0.8–×1.5
demand-stress slider** · re-solve the full **150-design robust optimisation live (~1 s)** ·
find the **≈8–10 kW storage boundary** yourself · switch between **dark and light
themes** (☀️/🌙 in the nav) · and run the timed 3-minute **Presenter mode** (press `P`)
used for the in-person demo. The **📊 Open dashboard** button opens the full interactive
results report (`docs/report/`, Plotly charts — needs internet for the chart library;
the demo page itself is fully offline). It is a **decision-support prototype**: it tells
an operator what to build and when storage pays, not a construction-ready electrical design.

---

## 1. The problem in one sentence

> *A charging hub sized for **average** demand strands the fleet when demand peaks; one sized for the **worst case** wastes capital — and once you allow **smart charging**, do you even need a battery? We answer it.*

A shared e‑bike **charging hub** (e‑bikes and e‑cargo bikes) for the **UoW Bikes** scheme at the University of Warwick faces charging demand that swings with term‑time, weather, events and multi‑year growth, behind a **constrained grid connection**. Crucially, hub charging is **flexible** — a bike back in the evening only needs to be ready by morning — so a **smart controller schedules charging into sunny / cheap off‑peak hours** (Theme 2). This project uses **robust optimisation** to size solar PV + storage + charge bays that perform across *every* plausible demand future, and quantifies what robustness — and storage — are actually worth. Solar and grid‑carbon data are **real** (live PVGIS for Coventry and National Grid ESO for the West Midlands); demand is **estimated** for the UoW Bikes scheme from open DfT e‑scooter trial data (no official UoW Bikes data was used). The program reads the official `UoW Bikes Data(Sheet1).csv` automatically when present.

## 2. Headline result

| | Naive (average‑demand) design | **Robust design (recommended)** |
|---|---|---|
| Specification | 5 kWp PV · 4 bays | **15 kWp PV · 8 smart‑managed bays** |
| Worst‑case annual cost | £47,179 / yr | **£19,232 / yr** |
| Guaranteed fleet service (worst demand) | 95.3 % | **99.6 %** |
| Capital cost | — | **≈ £29,400** |

### 🏆 Value of robustness: **−59 % worst‑case cost** (£27,947/yr) and fleet service lifted **95.3 % → 99.6 %**

### 🔑 Key finding: **smart charging is the cheapest robustness lever.** It keeps the load below the grid limit in almost every hour, so **at a connected hub a battery does not pay** — the robust design is solar + smart‑managed bays. Storage only enters the robust design once the grid connection falls to **≈9 kW or below** (toward off‑grid) — a boundary the robustness sweep locates and emits to `results.json`.

In **all 35 penalty × grid‑limit combinations** tested, the robust design has a lower worst‑case cost than the average‑demand design, and **9/9 model outputs and demand inputs** are inside published benchmark ranges.

![Cost vs robustness Pareto frontier](outputs/02_pareto.png)

*The five decision rules trace the cost‑vs‑robustness trade‑off. The naive average‑demand design is by far the most expensive one in the worst case (£47,179 a year). The other four rules all choose 8 bays instead of 4, and this brings almost all of the gain: with 5 kWp and 8 bays the worst case costs only £19,581. CVaR (10 kWp) and **maximin** (15 kWp) also add solar.*

---

## 3. What the model does (pipeline)

![Methodology flow](outputs/methodology_flow.png)

1. **Demand scenarios (Low/Medium/High × growth)** for the **UoW Bikes** scheme. The seasons come from open DfT trial data. The trip distance is the DfT e‑scooter average (about 2.05 km) times 1.5 for e‑bikes. This factor, the low, medium and high use and the fleet size are our own assumptions. The three use levels are combined with five growth rates (0 to 15 % per year) into 15 probability‑weighted scenarios.
2. **Smart charging**: the flexible daily charging energy is scheduled across the hub dwell window following PV + off‑peak tariff (the realistic managed‑charging load shape, Theme 2).
3. **Hourly energy‑balance dispatch** over 8,760 hours: PV → demand → battery (PV time‑shift) → grid (capped, with export also capped) → unmet. Numba‑JIT (~100× faster).
4. **Robust optimisation** of every PV (5–25 kWp) × battery (0–50 kWh) × charge‑bay (4–20) combination against 15 demand scenarios using **five decision rules**: naive, two‑stage **stochastic program**, **CVaR** (risk‑averse), **minimax‑regret** and **maximin**.
5. **Economics**: time‑of‑use tariff, peak **demand/capacity charge**, PV residual value, DoD/calendar battery degradation; **marginal** grid carbon for displaced emissions.
6. **Monte‑Carlo** fan (500 correlated samples), **tornado** + variance‑based **global Sobol** sensitivity.
7. **Robustness‑of‑robustness**: re‑solve across penalty × grid limit, and separately across planning horizons, to test the conclusion and the storage boundary.
8. **Theme 2 — route energy & profiles** (`src/route_energy.py`): a physics‑based per‑km energy model (Burani 2022; Ouf 2023) and 24‑h personal‑vs‑shared charge/discharge profiles.
9. **Battery sustainability** (`src/battery_sustainability.py`): LFP degradation, second‑life and circularity for the weak‑grid storage case.
10. **Validation** vs published benchmarks; operational **CO₂ savings** (Theme 3).

| Demand scenarios | Hourly smart‑charging dispatch (Theme 2) |
|---|---|
| ![scenarios](outputs/01_scenario_demand.png) | ![dispatch](outputs/07_energy_balance.png) |

| Robustness of the conclusion (penalty × grid) | Validation vs published benchmarks |
|---|---|
| ![robust](outputs/10_robustness.png) | ![validation](outputs/11_validation.png) |

---

## 3½. MATLAB / Simulink operational layer (`matlab/`)

Python decides **what to build** (robust sizing); a **MATLAB + Simulink** study
shows **how to operate it** and validates it — a full *model → optimise →
validate* arc on the same data. Run it with one click (`RUN_MATLAB.bat`) or
`matlab -batch "cd('matlab'); run_matlab_study"`.

1. **Fleet‑load simulation** — charging load, peak (kW) & energy for 50/100/500 bikes.
2. **Smart‑charging optimisation (LP, Optimization Toolbox)** — `linprog` time‑of‑use schedule that cuts peak & electricity cost vs unmanaged charging.
3. **Solar + battery energy management** — PV/battery/grid dispatch and battery state‑of‑charge.
4. **Simulink digital twin** — an auto‑generated Simulink model of an example hub (25 kWp solar, 30 kWh battery), validated against the MATLAB EMS.

---

## 4. Quick start (3 commands)

```bash
# 1. clone and enter
git clone https://github.com/Gourav88502/emicromobility-robust-charging.git && cd emicromobility-robust-charging

# 2. install dependencies (Python 3.10+)
pip install -r requirements.txt

# 3. run the whole analysis end‑to‑end
python run_analysis.py
```

That single command **prepares the datasets, runs every model, and writes all figures and a combined report** to `outputs/`. It is deterministic (fixed seed) and self‑healing (it regenerates any missing data), so it works on a fresh clone in a few minutes.

That command also rebuilds the **methodology flow diagram**, the **2‑page
Executive Summary** (`.docx` + `.pdf`), and the **final‑round presentation deck +
dual timed script** (3‑min oral + 3‑min demo).

**Then open the interactive report and deliverables:**

```
demo.html / docs/index.html      ← live demo (offline, self-validating; press P for Presenter mode)
outputs/index.html               ← interactive results report
outputs/Executive_Summary.docx   ← 2-page summary (Aptos 11; open in Word → Save as PDF)
outputs/Executive_Summary.pdf    ← ready-to-send PDF backup
outputs/Presentation.pptx        ← final-round deck: 6-slide story + live-demo handoff
outputs/presentation_script.md   ← timed scripts: Part A (3-min oral) + Part B (3-min demo)
SAFETY_AND_SCALING.md            ← safety standards mapping + scale-up analysis
```

Rebuild the demo site after changing the model: `python scripts/build_demo_site.py`

> **Submission note:** the official template specifies **font Aptos 11**. The `.docx` is set in Aptos — open it in Word and **Save as PDF** to lock the font for the final submission. The bundled `.pdf` is a faithful backup if you cannot open Word.

### Using the official UoW Bikes data

The competition encourages `UoW Bikes Data(Sheet1).csv`. Drop that file into
`data/raw/` and re‑run `python run_analysis.py` — the loader detects and uses it
automatically (`scripts/prepare_data.py`). Until then, an **estimated** series for the
scheme is used (see section 7), so that the pipeline always runs.

### Interactive dashboard (stakeholder demo)

```bash
streamlit run dashboard/app.py
```

### Run the tests

```bash
python -m pytest -q
```

### (Optional) refresh the live API data

```bash
python scripts/fetch_real_data.py    # pulls real PVGIS (Coventry) + UK Carbon Intensity (West Midlands)
```

---

## 5. Repository structure

```
emicromobility-robust-charging/
├── run_analysis.py            ← ONE command runs everything → outputs/
├── requirements.txt
├── README.md  ·  LICENSE  ·  REFERENCES.md  ·  .gitignore
│
├── src/                       ← the model (each file runs standalone for a demo)
│   ├── config.py              ← single source of truth for EVERY parameter
│   ├── demand_model.py        ← estimated demand data → hourly demand scenarios
│   ├── pv_model.py            ← PV generation from solar series
│   ├── energy_balance.py      ← 8,760‑hour dispatch engine (Numba‑accelerated)
│   ├── economics.py           ← CAPEX/OPEX/LCOE, PV residual, DoD‑aware battery life
│   ├── optimization.py        ← naive / stochastic / CVaR / minimax‑regret / maximin
│   ├── monte_carlo.py         ← 500‑sample correlated uncertainty fan
│   ├── sensitivity.py         ← tornado (OAT) + global Sobol sensitivity
│   ├── robustness.py          ← robustness‑of‑robustness (penalty × grid; horizon)
│   ├── validation.py          ← model outputs vs published benchmarks
│   ├── emissions.py           ← carbon savings vs grid‑only
│   ├── route_energy.py        ← Theme 2: route energy + personal/shared profiles
│   ├── battery_sustainability.py ← LFP degradation, second‑life, circularity
│   └── visualize.py           ← all Plotly figures (one clean theme)
│
├── scripts/
│   ├── prepare_data.py            ← builds analysis‑ready datasets (estimated demand + solar + carbon)
│   ├── fetch_real_data.py         ← live PVGIS (Coventry) / Carbon (West Midlands) pull
│   ├── make_flow_diagram.py       ← methodology flow diagram (the "Approach" figure)
│   ├── build_executive_summary.py ← template‑exact 2‑page Executive Summary (.docx + .pdf)
│   └── build_presentation.py      ← 3‑minute slide deck + timed script
│
├── matlab/                    ← MATLAB + Simulink operational layer
├── dashboard/app.py           ← interactive Streamlit dashboard
├── tests/test_pipeline.py     ← 11 regression tests (physics + economics + robustness)
├── RUN_ME.bat · RUN_MATLAB.bat ← one-click launchers (Python / MATLAB)
├── .github/workflows/ci.yml   ← CI: install, test, run full pipeline on every push
│
├── data/
│   ├── raw/                   ← drop the official UoW Bikes Data(Sheet1).csv here
│   └── *.csv                  ← generated analysis‑ready datasets
└── outputs/                   ← all figures (.html + .png), report, results.json
```

---

## 6. Key parameters (all in [`src/config.py`](src/config.py))

| Lever | Range / value | Source |
|---|---|---|
| PV array | 5 – 25 kWp (sweep) | EoI design space |
| Battery storage | 0 – 50 kWh (sweep) | EoI design space |
| Charge bays | 4 – 20 units (sweep) | EoI design space |
| Charge‑bay power | **3 kW** (e‑bike/e‑cargo AC bay) | realistic shared‑bike bay (not 7–22 kW EV) |
| Charging strategy | **smart / deferrable** (Theme 2) | scheduled into PV + off‑peak hours |
| Grid connection cap | **15 kW** (3‑phase) | constrained‑connection; robustness‑tested 6–24 kW |
| Tariff | **time‑of‑use** + **demand charge** (£80/kW·yr) | our assumption: typical time‑of‑use shape |
| Carbon factor | **marginal** 360 gCO₂/kWh | consequential (gas‑margin) accounting |
| Service target | **95 %** in every scenario | operator service level |
| Demand intensity | 0.8 / 2.0 / 4.0 trips/bike/day | our assumption, compared with DfT data and published studies |
| Demand growth | 0 – 15 % per year (5‑point grid) | scheme scale‑up range |
| PV CAPEX | £900 – £1,400 /kWp | BEIS, IRENA |
| Battery CAPEX | £250 – £450 /kWh | BloombergNEF, IRENA |
| Trip energy (mixed fleet) | 14 – 35 Wh/km | Burani (2022), Ouf (2023) + e‑cargo |
| Electricity tariff | £0.22 – £0.30 /kWh | Ofgem |

Nine uncertain variables are propagated through Monte‑Carlo and ranked by tornado + Sobol analysis. **Every figure in this README is regenerated by `run_analysis.py`** — nothing is hand‑drawn.

---

## 7. Data sources

| Dataset | Use | Provenance |
|---|---|---|
| **DfT shared‑micromobility monitoring data** (Jan 2022–May 2024, all UK trial areas) | Low/Med/High demand scenarios (real seasonality; trip distance = DfT average × 1.5; the usage levels are assumptions) | **Real** open‑government data, adapted to a University of Warwick e‑bike scheme; **auto‑ingests the official `UoW Bikes Data(Sheet1).csv`** when placed in `data/raw/` |
| **PVGIS (EU JRC) API** | Hourly solar generation, Coventry | **Real** live API pull (lat 52.3838, lon −1.5616), ≈1036 kWh/kWp/yr |
| **UK Carbon Intensity API (National Grid ESO)** | Operational CO₂ savings | **Real** live API pull, West Midlands regional (≈222 gCO₂/kWh) |
| Cost & performance benchmarks | CAPEX/OPEX/efficiency | BEIS, IRENA, BloombergNEF, IEA PVPS, Fraunhofer ISE — see [`REFERENCES.md`](REFERENCES.md) |

`python scripts/fetch_real_data.py` refreshes the solar + carbon pulls; the CSVs are committed so the repo runs offline.

---

## 8. Originality & academic integrity

This project was made for this competition.

- **AI help:** an AI coding assistant (Claude, by Anthropic) helped us to write and check the code, the figures and the texts.
- **Data provenance is explicit**: live **PVGIS** solar (Coventry) and live **National Grid ESO** carbon intensity (West Midlands) are real API pulls; demand is **estimated for the UoW Bikes scheme** from the open **DfT shared‑micromobility monitoring data** (Open Government Licence, Jan 2022–May 2024) and our own assumptions, and compared with published ranges; the pipeline **auto‑ingests the official `UoW Bikes Data(Sheet1).csv` when provided**.
- Nine model outputs and inputs are **inside published benchmark ranges**, and the headline conclusion is **tested against its own assumptions** (penalty × grid limit, and separately the planning horizon).
- **Corrections (December 2026):** the Executive Summary, the slides and the presentation script in `outputs/` are kept as they were handed in. Some statements in them are wrong or incomplete:
  - Executive Summary: the model has 15 scenarios, not nine.
  - Executive Summary: only the seasons and the trip distance come from DfT data. The use levels, the growth and the fleet size are our own assumptions.
  - Executive Summary: the robust design does not halve the downside in the Monte‑Carlo test. Its 95th‑percentile cost is a little higher (£10,903 against £10,126); its advantage is in the worst scenarios.
  - Executive Summary: the planning horizon was tested separately, not together with the penalty and the grid limit.
  - All three: smart charging keeps the load below the grid limit in almost every hour, not in every hour.
  - All three: 3.7 t CO₂ a year is the saving with the highest demand. The weighted average of the 15 scenarios is about 1.5 t.
  - If you run `run_analysis.py`, these files are built again on your computer.
- The numeric assumptions are explained in `config.py`, with a source or as our own assumption; the literature is listed in `REFERENCES.md`.
- The repository is self‑contained and fully reproducible.

---

## 9. Team

| Member | Role |
|---|---|
| — | Solar PV & Charging Infrastructure |
| — | Robust Optimisation & Simulation |
| — | Demand Uncertainty & Sustainability |

*The team members are not named on this page.*

## 10. License

Released under the [MIT License](LICENSE).
