# Dissertation-food-aid-distribution-optimization
MILP model to optimize food aid distribution across UK regions using Python and PuLP

# 🍱 Food Aid Distribution Optimization
### Mixed Integer Linear Programming (MILP) Model for UK Food Banks

## 📌 Project Overview

This project develops an optimization model for food aid distribution across UK regions, addressing critical challenges in **geographic equity, efficiency, and effectiveness**. 

Using real-world data from **The Trussell Trust (TTT)** — the UK's largest food bank network — the model optimally allocates food parcels across distribution centres (DCs) while balancing the needs of vulnerable populations.

This research contributes directly to the **United Nations Sustainable Development Goals**:
- 🎯 **SDG 2: Zero Hunger**
- 🎯 **SDG 10: Reduced Inequalities**

---

## 🔍 Problem Statement

Food insecurity in the UK is growing rapidly. According to the Department for Work and Pensions, food-insecure households surged from **4.7 million in 2021/22 to 7.2 million in 2022/23**. The Trussell Trust recorded a **37% rise** in demand for emergency food assistance in the same period.

Despite this, food aid distribution remains inequitable — some high-need regions receive disproportionately less support. This model addresses that gap.

---

## ⚙️ Methodology

The model is formulated as a **Mixed Integer Linear Programming (MILP)** problem and implemented using **Python's PuLP library**.

### Objective
Maximise priority-weighted demand coverage across all UK regions:

```
Max Σ π_k * Z_kj    for all regions k and distribution centres j
```

### Key Components

| Component | Description |
|---|---|
| **Demand Estimation** | Calculated using IDAOPI and IDACI deprivation indices, targeting older adults and children |
| **Priority Weights** | Derived from deprivation scores (50%), children in food poverty (30%), adults in food poverty (20%) |
| **Equity Constraint (ε)** | Controls allowable deviation in service levels between regions |
| **Budget Constraint (β)** | Total operational budget including transport, DC operating costs, and distribution costs |
| **Decision Variables** | Whether a DC is open (binary), fraction of demand served, parcels transported |

### Constraints
- Food bank capacity constraints
- Distribution centre capacity constraints  
- Budget constraints
- Maximum number of active DCs
- Equity constraints across regions
- Total parcel availability constraint

---

## 📊 Key Results

- Model successfully solves to **optimal** status using CBC solver
- Sensitivity analysis conducted across **ε values from 0 to 1** (equity vs effectiveness trade-off)
- Sensitivity analysis conducted across **budgets from £0.5mn to £10mn**
- Key finding: **ε = 0.5** identified as the optimal balance point — beyond this, at least one region receives zero service

### Service Level Insights
| Region | Demand (parcels) | Priority Weight |
|---|---|---|
| London | 414,223 | 1.000 (highest) |
| East of England | 221,610 | 0.964 |
| Wales | 153,359 | 0.987 |
| Northern Ireland | 198,907 | 0.907 |
| Yorkshire & Humber | 257,798 | 0.219 (lowest) |

---

## 🛠️ Tech Stack

- **Python 3.11**
- **PuLP** — Linear programming and MILP modelling
- **Pandas** — Data wrangling and aggregation
- **NumPy** — Numerical computations
- **Scikit-learn** — Data normalization (MinMaxScaler)
- **Matplotlib / Seaborn** — Visualization
- **Tableau** — Advanced result visualization (sensitivity analysis charts)

---

## 📁 Repository Structure

```
food-aid-distribution-optimization/
│
├── food_aid_optimization.ipynb   # Main notebook with full model and results
├── README.md                     # Project documentation
└── data/                         # Download datasets here (see below)
```

---

## 📂 Datasets

Raw datasets are **not included** in this repository due to licensing restrictions. Please download them from the links below and place them in a `data/` folder.

| Dataset | Source |
|---|---|
| English IMD 2015 | [CDRC](https://data.cdrc.ac.uk/dataset/index-multiple-deprivation-imd/resource/english-imd-2015) |
| Scottish IMD 2020 | [CDRC](https://data.cdrc.ac.uk/dataset/index-multiple-deprivation-imd/resource/scottish-imd-2020) |
| Welsh IMD 2017 | [CDRC](https://data.cdrc.ac.uk/dataset/index-multiple-deprivation-imd/resource/welsh-imd-2017) |
| Northern Irish MDM 2017 | [CDRC](https://data.cdrc.ac.uk/dataset/index-multiple-deprivation-imd/resource/northern-irish-mdm-2017) |
| CDRC Harmonised IMD 2019 | [CDRC](https://data.cdrc.ac.uk/dataset/index-multiple-deprivation-imd/resource/cdrc-harmonised-imd-2019) |
| Hunger in the UK 2022 | [UK Data Service](http://doi.org/10.5255/UKDA-SN-9110-1) |
| Trussell Trust Food Bank Data | [Trussell Trust](https://www.trusselltrust.org/get-help/find-a-foodbank/) |

---

## 📈 Managerial Insights

- **High-priority regions** (London, Wales, East of England) should receive more resources, especially under budget constraints
- **ε = 0.5** is the recommended equity parameter — balancing fairness with effectiveness
- Increasing budget from £0.5mn to £2.5mn yields significant service level improvements; returns diminish beyond this
- Regions with **high demand but limited FB capacity** (e.g. London) face service level ceilings regardless of priority weight

---

## 📝 Limitations & Future Work

- Model assumes fixed FB locations and static costs
- Seasonal demand variations not captured
- Rural-urban divide not differentiated
- Future work: incorporate inter-DC transhipment, dynamic costs, and broader equity dimensions (gender, culture)

---

## 🎓 Academic Context

This project was completed as part of an **MSc dissertation** at the **Alliance Manchester Business School, University of Manchester (2024)**, under the module *Optimisation and Machine Learning for the United Nations Sustainable Development Goals*.

---

## 📬 Contact

Feel free to connect on [LinkedIn](https://www.linkedin.com/in/bansikamani/) or raise an issue in this repository for any questions.
