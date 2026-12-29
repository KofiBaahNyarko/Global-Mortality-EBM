# Global Age-Specific Mortality Modeling

Can a glass-box model predict mortality rates better than linear regression while staying interpretable? This project compares Ridge Regression with Explainable Boosting Machines (EBMs) on Global Burden of Disease data.

## Results

Models were trained on 1970, 1980, 1990 and 2000, then tested on 2010. Errors are in deaths per 100,000.

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Ridge Regression | 6,651.90 | 14,186.82 | 0.291 |
| EBM without interactions | 5,861.17 | 14,025.37 | 0.307 |
| **EBM with interactions** | **2,688.64** | **6,554.19** | **0.849** |

- Pairwise interactions account for most of the improvement.
- Age group is the strongest predictor.
- Errors are uneven: newborns (0–6 days) are hardest to predict, and error is higher for males than females.

## Data

[IHME GBD 2010 age-specific mortality, 1970–2010](https://public.tableau.com/app/sample-data/IHME_GBD_2010_MORTALITY_AGE_SPECIFIC_BY_COUNTRY_1970_2010.csv), distributed as Tableau sample data. After cleaning: 37,400 rows covering five years at ten-year intervals. The notebook downloads the file directly, so it is not stored in this repository. IHME data is subject to its non-commercial user agreement, with attribution.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Data_202_Project.ipynb
```

## Limitations

Results come from a single held-out year. Models can produce negative mortality rates, and the learned associations are not causal.
