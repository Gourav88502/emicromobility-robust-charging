# References & Data Sources

The assumptions in [`src/config.py`](src/config.py) use the sources below; some values are our own
assumptions. The list was compiled from the Data Inventory (`data/data_inventory.xlsx`); some entries were
corrected here in December 2026.

## Primary data

1. **UoW Bikes shared e‑bike demand** — the competition's encouraged dataset, `UoW Bikes Data(Sheet1).csv` (University of Warwick). Ingested automatically when placed in `data/raw/`; otherwise the demand is built from the **real DfT monitoring data** (ref. 5), adapted to the scheme (see `scripts/prepare_data.py`).
2. **PVGIS — Photovoltaic Geographical Information System (EU JRC).** Real hourly solar radiation & PV performance, University of Warwick, Coventry (lat 52.3838, lon −1.5616). https://re.jrc.ec.europa.eu/pvg_tools/en/
3. **renewables.ninja** — PV generation cross‑check at the same location (per the competition Supplementary Data sheet). https://www.renewables.ninja/
4. **UK Carbon Intensity API (National Grid ESO).** Real regional endpoint `/regional/regionid/8` (West Midlands). https://api.carbonintensity.org.uk/
5. **Department for Transport (DfT)** — *Rental e‑scooter trials monitoring data, January 2022 to May 2024* (Open Government Licence v3.0). **Basis for the demand series**: real monthly seasonality across all UK trial areas, and the average trip distance times 1.5 for e‑bikes. The usage levels in the scenarios are our own assumptions. https://www.gov.uk/government/publications/rental-e-scooter-trials-monitoring-data-january-2022-to-may-2024

## Solar PV & inverter performance

6. IEA PVPS Task 1 (2023). *Trends in Photovoltaic Applications.* IEA Photovoltaic Power Systems Programme. https://iea-pvps.org/trends_reports/
7. Fraunhofer ISE (2015). *Current and Future Cost of Photovoltaics. Long‑term Scenarios for Market Development, System Prices and LCOE of Utility‑Scale PV Systems.* Study on behalf of Agora Energiewende.
8. SMA Solar Technology AG (2024). *Sunny Tripower CORE1 Inverter Datasheet.*
9. Pfenninger, S. & Staffell, I. (2016). *Long‑term patterns of European PV output…* Energy, 114, 1251–1265. DOI: 10.1016/j.energy.2016.08.060.

## Battery storage

10. IRENA (2017). *Electricity Storage and Renewables: Costs and Markets to 2030.* Abu Dhabi: IRENA.
11. BloombergNEF (2024). *Lithium‑Ion Battery Pack Prices See Largest Drop Since 2017, Falling to $115 per Kilowatt‑Hour.* Press release, 10 December 2024.
12. Mongird, K. et al. (2020). *2020 Grid Energy Storage Technology Cost and Performance Assessment.* Pacific Northwest National Laboratory / U.S. Department of Energy, DOE/PA‑0204.
13. Kabir, M.M. & Demirocak, D.E. (2017). *Degradation mechanisms in Li‑ion batteries: a state‑of‑the‑art review.* International Journal of Energy Research, 41(14), 1963–1986. DOI: 10.1002/er.3762.

## EV / e‑scooter charge points

14. HM Government (2022). *Taking charge: the electric vehicle infrastructure strategy.* Department for Transport / OZEV.
15. Rolec EV (2024). *WallPod EV Charger Datasheet* (7 kW / 22 kW AC Type 2).
16. Pod Point (2024). *Solo 3 and Commercial Charging Product Guide.*
17. Kempower (2024). *Satellite Charger Datasheet.*
18. Zap‑Map (2024). *UK EV Charging Market Intelligence: Annual Report 2024.* **(†)**

## Costs & tariffs

19. BEIS (2020). *Electricity Generation Costs 2020.* UK Department for Business, Energy & Industrial Strategy.
20. IRENA (2024). *Renewable Power Generation Costs in 2023.* Abu Dhabi: IRENA.
21. Solar Trade Association (2024). *Solar and Storage: State of the Market Report 2024.* **(†)**
22. SSEN Distribution (2023). *EV and Renewable Energy Integration: Network Investment Planning Report.* **(†)**
23. Ofgem — *Electricity tariff & market data.* https://www.ofgem.gov.uk/
24. UK Power Networks (2024). *Smart Tariff and Time‑of‑Use Pricing Data.* **(†)**
25. Agora Energiewende (2023). *Future Cost of Electricity* (European price projections 2025–2035). **(†)**

## Shared e‑bike & e‑scooter energy use (Theme 2)

26. Burani, E., Cabri, G. & Leoncini, M. (2022). *An Algorithm to Predict E‑Bike Power Consumption Based on Planned Routes.* Electronics, 11(7), 1105. DOI: 10.3390/electronics11071105.
27. Ouf, K., Soubra, H. & Mazhr, A. (2023). *E‑Bike Energy Needs Estimation based on Route Characteristics and Rider Behavior.* IEEE ICICIS 2023, 345–352. DOI: 10.1109/ICICIS58388.2023.10391196.
28. Gössling, S. (2020). *Integrating e‑scooters in urban transportation…* Transportation Research Part D, 79, 102230. DOI: 10.1016/j.trd.2020.102230.
29. Hollingsworth, J., Copeland, B. & Johnson, J.X. (2019). *Are e‑scooters polluters? The environmental impacts of shared dockless electric scooters.* Environmental Research Letters, 14(8), 084031. DOI: 10.1088/1748-9326/ab2da8.

## Micromobility charging infrastructure & sector (Theme 3 / overarching)

30. Corti, F. et al. (2024). *A comprehensive review of charging infrastructure for Electric Micromobility Vehicles: Technologies and challenges.* Energy Reports, 12, 545–567. DOI: 10.1016/j.egyr.2024.06.026.
31. Marie, J.‑J. (2023). *The Micromobility Revolution Gathers Momentum.* Faraday Insights, Issue 16. https://www.faraday.ac.uk/insights/insight-16-the-micromobility-revolution-gathers-momentum/
32. Aba, A. & Esztergár‑Kiss, D. (2024). *Electric micromobility from a policy‑making perspective through European use cases.* Environment, Development and Sustainability, 26, 7469–7490. DOI: 10.1007/s10668-023-03016-3.
33. WMG, University of Warwick (2025). *Personal light electric vehicle (PLEV) battery safety research: full report.* Office for Product Safety and Standards, UK Government.

## Methodology — robust optimisation, stochastic programming, sensitivity

34. Ben‑Tal, A., El Ghaoui, L. & Nemirovski, A. (2009). *Robust Optimization.* Princeton University Press. ISBN 978‑0‑691‑14368‑2. *(minimax‑regret / maximin foundation)*
35. Birge, J.R. & Louveaux, F. (2011). *Introduction to Stochastic Programming* (2nd ed.). Springer. DOI: 10.1007/978‑1‑4614‑0237‑4. *(stochastic program)*
36. Saltelli, A. et al. (2008). *Global Sensitivity Analysis: The Primer.* Wiley. ISBN 978‑0‑470‑05997‑5. *(tornado / OAT sensitivity)*
37. Rockafellar, R.T. & Uryasev, S. (2000). *Optimization of Conditional Value‑at‑Risk.* Journal of Risk, 2(3), 21–41. *(CVaR risk‑averse rule)*

**(†)** These five entries were copied from our Data Inventory. In December 2026 we could not find a public document with this title, so the values that name them are our own assumptions.

---
*PVGIS and National Grid ESO data are used under their open terms; DfT data is Crown copyright reused under the Open Government Licence v3.0. All other sources are cited for the assumptions they inform; no third‑party text or code is reproduced in this repository.*
