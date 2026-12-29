# ITM Enrollments 2026-1 — Exploratory Data Analysis & Dashboard

Exploratory Data Analysis (EDA) and interactive Power BI dashboard of **29,854 enrollment records** from Institución Universitaria ITM (2026-1), covering data cleaning, variable exploration, and distribution analysis by gender, socioeconomic stratum, faculty, modality, and program.

## Dashboard Preview

![ITM Enrollments 2026-1 Dashboard](dashboard/dashboard_preview.png)

## Key Findings
- **Socioeconomic Stratum:** *Estrato 2* accounts for **51.0%** of enrollments, followed by *Estrato 3* and *Estrato 1*.
- **Gender Distribution:** Overall enrollment is **56.1% male** and **43.9% female**. *Facultad de Ingenierías* shows the largest gender gap, while *Facultad de Artes y Humanidades* is the most balanced.
- **Modality:** **15.23%** of total enrollments are in virtual modality. *Facultad de Ciencias Económicas y Administrativas* has the highest share of virtual students, while *Facultad de Ciencias Exactas y Aplicadas* is the only faculty with *Semipresencial* enrollments.
- **Top Programs:** *Tecnología en Desarrollo de Software* leads enrollment volume (**4,810** students), followed by *Tecnología en Gestión Administrativa — Modalidad Virtual* (**2,409**) and *Tecnología en Gestión Administrativa* (**2,288**).

## Data Cleaning & Pipeline Notes
- Handled duplicate columns, missing values, and non-numeric placeholder strings (`"Sin dato"`) during preprocessing to ensure clean numeric typing for downstream visualization in Power BI.
- Exported cleaned dataset to `data/MA_2026_1_limpio.csv` and built a dedicated `_Medidas` DAX table for dynamic KPIs and cross-filtering.

## Tech Stack
- **Python:** `pandas`, `numpy`, `matplotlib`, `openpyxl`
- **BI & Visualization:** Power BI Desktop (DAX, Power Query)

## Repository Structure
```text
itm-enrollments-2026-eda/
├── data/
│   └── MA_2026_1_limpio.csv
├── notebooks/
│   └── eda_matriculas_2026.ipynb
├── dashboard/
│   ├── itm_enrollments_2026.pbix
│   └── dashboard_preview.png
├── requirements.txt
└── README.md

## Status
- [X] Data cleaning & EDA notebook
- [X] Interactive dashboard (Power BI / Streamlit)