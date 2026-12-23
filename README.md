# Breast Cancer Survival Patterns

An interactive Streamlit app that shows how survival differs across 4,023 breast cancer patients, by stage, lymph nodes, hormone status and other factors.

**Fork of the [team project](https://github.com/Joshika1881/cancer-survival-patterns)** by Joshika Sathyamathan, Sai Charan Pamidi and Han Zi. Built for DSCI-D 501, Indiana University Indianapolis, Fall 2026.

[Open the team's live app](https://cancer-survival-patterns.streamlit.app)

## Main findings

- **Survival drops as stage rises.** Five-year survival falls from 93.9% in stage IIA to 68.9% in stage IIIC.
- **Lymph nodes have the largest hazard ratio in the default model.** N3 patients had about 3.2 times the hazard of death of N1 patients (95% CI 2.6 to 3.9), after adjusting for age, tumor stage, grade and race, and splitting by hormone status.
- **Hormone-negative patients died earlier.** Five-year survival was 61.1%, against 89.8% for hormone-positive patients. Among patients who died, 48% of hormone-negative deaths came in the first two years, against 17% of hormone-positive deaths.

These are associations. They do not show cause, and they do not predict what will happen to any one patient.

## What I worked on

I am Sai Charan Pamidi. My parts of the project:

| Part | File |
|---|---|
| Stage Survival page: Kaplan-Meier curves, 5-year survival table, log-rank test | `pages/2_Stage_Survival.py` |
| Factors Together page: Cox model, forest plot, model options | `pages/4_Factors_Together.py` |
| `CoxAnalysis` class with input checks and error handling | `cox_analysis.py` |
| Analysis notebooks | `notebooks/sai_stage_survival.ipynb`, `notebooks/sai_cox_model.ipynb` |

**A problem I found and fixed.** A Cox model assumes each factor's effect stays the same over time. Hormone status failed that check (p < 0.001), so its single hazard ratio of 2.91 was misleading. The app now splits the model by hormone status by default and shows hormone survival over time instead.

My teammates' parts:

- **Joshika Sathyamathan:** data cleaning, app structure, home page, Data Overview page, shared grouping code
- **Han Zi:** Hormone & Demographics page, automated tests and testing evidence

## Run it

```bash
git clone https://github.com/saicharanpamidi-commits/cancer-survival-patterns.git
cd cancer-survival-patterns
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Package versions are fixed in `requirements.txt`. They were tested with Python 3.13.

To run the tests:

```bash
python -m pip install pytest
python -m pytest
```

## Data

Teng, J. (2019). *SEER Breast Cancer Data*. IEEE DataPort. [doi:10.21227/a9qy-ph35](https://doi.org/10.21227/a9qy-ph35)

The patients were diagnosed in 2006 to 2010. We removed one duplicate row and one empty column, which left 4,023 patients and 616 deaths.

## Limits

- Deaths are from any cause, not only breast cancer.
- Patients are aged 30 to 69, with stages IIA to IIIC only. Every patient had lymph node involvement. The results do not cover early or stage IV cancer.
- Some groups are small. Stage IIIB has 67 patients and the hormone-negative group has 242.
- The data has no treatment or income details, and both can affect survival.

For learning only. This is not medical advice.
