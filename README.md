# California Housing Price Prediction

**An end-to-end regression project on 20,640 California districts.**

It covers data quality checks, exploratory analysis, feature engineering, model comparison,
tuning and SHAP explanations.

## Result

| Model | MAE | RMSE | R² | Best cross-validation R² |
|---|---|---|---|---|
| Tuned XGBoost | $25,850 | $38,778 | 0.837 | 0.827 |

Scores are from a held-out test split. Tuning used 5-fold cross-validation over 32 parameter combinations.

![Correlation heatmap](plots/03_correlation_heatmap.png)

## Getting started

```bash
git clone https://github.com/TessaAyv79/california-housing-analysis.git
cd california-housing-analysis
pip install -r requirements.txt
jupyter notebook california_housing_analysis.ipynb
```

## Limitations

The data comes from the 1990 census, so the prices do not reflect today's market.

## Author

**Tessa Nejla Ayvazoglu** · Waterloo, ON
[LinkedIn](https://linkedin.com/in/tessa-nejla-ayvazoglu) · [GitHub](https://github.com/TessaAyv79)
