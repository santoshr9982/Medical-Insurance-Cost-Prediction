# Medical Insurance Cost Prediction

Predicting yearly medical insurance charges from age, sex, BMI, children, smoking status and region.

## Results
| Model | CV MAE | CV R² |
|---|---|---|
| Baseline (mean) | ~9,000 | 0.00 |
| Linear Regression | ~4,207 | ~0.72 |
| Random Forest | ~2,775 | ~0.82 |
| **XGBoost (final)** | **~2,599** | **~0.83** |

Final test set: **MAE $2,505, RMSE $4,256, R² 0.90**, which cuts error by about 72% compared with the baseline.

## Key insights
- Smoking is the dominant factor: smokers pay about 4x more on average.
- BMI matters mainly for smokers; smokers with BMI over 30 have the highest charges.
- Charges rise steadily with age; sex and region have little effect.
- The model's feature importance confirms the EDA findings.

## Limitations
The model underestimates some high-cost non-smokers, likely because of health factors not in the dataset.

## Tech
Python, pandas, seaborn, scikit-learn (Pipeline, ColumnTransformer), XGBoost