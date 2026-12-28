# MATLAB / Simulink layer — operational modelling

This folder adds a **MATLAB + Simulink** study on top of the Python robust-sizing
model. Python decides *what to build* (robust PV + bays under uncertainty);
MATLAB/Simulink shows *how such a hub can be operated*, with an example hub (25 kWp
solar, 30 kWh battery) on a summer day, and checks this example with a digital twin.
Both layers read the same files in `../data/` (real solar data, estimated demand data).
The charging energy per vehicle (0.5 kWh a day) is an assumption of the MATLAB part.

## What it does (one master script, four parts)

| Part | File | Output |
|---|---|---|
| **1. Fleet-load simulation** | `opt1_fleet_load.m` | Charging load, peak (kW) and energy (kWh) for **50 / 100 / 500** vehicles |
| **2. Smart-charging optimisation (LP)** | `opt2_smart_charging_lp.m` | `linprog` schedule that cuts **peak ≈ 35 %** and **cost ≈ 41 %** vs unmanaged |
| **3. Solar + battery energy management** | `opt3_solar_battery_ems.m` | PV + battery dispatch, solar self-consumption, battery state-of-charge |
| **4. Simulink digital twin** | `opt4_simulink_twin.m` | Auto-built Simulink model, validated against Part 3 (**0.00 % error**) |

Figures and a summary are written to `../outputs/matlab/`.

## How to run

**One click (Windows):** double-click **`RUN_MATLAB.bat`** in the project root.

**From the MATLAB app:**
```matlab
cd matlab
run_matlab_study
```

**Headless (no GUI):**
```bash
matlab -batch "cd('matlab'); run_matlab_study"
```

Requires: MATLAB + **Optimization Toolbox** (for `linprog`) + **Simulink**
(R2026a used here). Run the Python pipeline first (or just clone the repo — the
data CSVs are committed: real solar and carbon data, estimated demand data) so
`../data/` exists.

## Outputs
- `matlab_opt1_fleet_load.png` — load profiles by fleet size
- `matlab_opt2_smart_charging.png` — unmanaged vs LP-optimal charging + ToU tariff
- `matlab_opt3_solar_battery.png` — PV/battery/grid power flows + SoC
- `matlab_opt4_digital_twin.png` — Simulink twin vs MATLAB EMS (validation)
- `chargingHubTwin.slx` — the generated Simulink model
- `matlab_summary.txt` — all headline numbers
