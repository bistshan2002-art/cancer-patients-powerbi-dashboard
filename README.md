# Global Cancer Patients Dashboard

An interactive Power BI dashboard exploring a global cancer patient dataset of 50,000 records across 10 countries, 8 cancer types, and 5 stages (0–IV). The dashboard covers patient distribution, treatment cost trends, and correlations between lifestyle/risk factors and severity outcomes.

## Dataset overview

- **Records:** 50,000 patients
- **Countries:** Australia, Brazil, Canada, China, Germany, India, Pakistan, Russia, UK, USA
- **Cancer types:** Colon, Prostate, Leukemia, Liver, Skin, Cervical, Breast, Lung
- **Cancer stages:** Stage 0, I, II, III, IV
- **Years covered:** 2015–2024
- **Fields:** Age, Gender, Country/Region, Year, Genetic Risk, Air Pollution, Alcohol Use, Smoking, Obesity Level, Cancer Type, Cancer Stage, Treatment Cost (USD), Survival Years, Target Severity Score

**Note on the data:** distributions across gender, country, cancer type, stage, and year are nearly perfectly balanced, and severity/survival barely vary between categorical groups. This suggests the dataset is synthetic/simulated rather than real-world clinical data — useful for practicing analytics and dashboarding, but not representative of real epidemiological patterns.

## Key findings

- **Smoking (r ≈ 0.48) and genetic risk (r ≈ 0.48)** are the strongest drivers of the severity score, followed by air pollution (r ≈ 0.37) and alcohol use (r ≈ 0.36).
- **Treatment cost is negatively correlated with severity (r ≈ -0.47)** — higher spend associates with lower severity in this dataset.
- **Age and survival years show no meaningful correlation** with severity (r ≈ 0.00).
- **Cancer type, stage, country, and year show minimal variation** in average severity (all within ~4.93–4.97), reinforcing that the severity score is driven mainly by the five risk factors rather than by clinical category.

## Dashboard pages

**Page 1 — Overview**
KPI cards for total patients and stage breakdown, patient growth trend (2015–2024), distribution by cancer type, cancer type growth over 5 years, and a country × type patient count matrix.

![Dashboard overview](Dashboard_Cancer_Patients.png)

**Page 2 — Risk factors & cost**
KPI cards for average treatment cost, obesity, genetic risk, and age; treatment cost trend; severity vs. survival by cancer type; genetic risk trend by stage; air pollution by cancer type; smoking vs. severity; and survival years by type and stage.

![Risk factors and cost](Cancer_Dashboard_Page_2.png)

## Tools used

- Power BI Desktop for data modeling, DAX measures, and visualization

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
