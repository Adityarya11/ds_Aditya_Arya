# Trader Behavior vs Market Sentiment Analysis

This repository analyzes how trader behavior and performance vary across Bitcoin market sentiment regimes using historical trading data and the Fear–Greed Index.

---

## Project Structure

```
ds_Aditya_arya
├── notebook_1.ipynb        # Data cleaning & EDA
├── notebook_2.ipynb        # Modeling & behavioral analysis
├── csv_files/
│   ├── cleaned_trades.csv
│   ├── daily_metrics.csv
│   ├── aggregated_trader_metrics.csv
│   └── trader_clusters.csv
├── outputs/                # Saved plots
├── ds_report.pdf           # Final report
└── README.md
```

---

## Notebooks

### Notebook 1 [Link](https://colab.research.google.com/drive/1HXhq5CJVJaEszjev4PsG239IrWmBkOn-?usp=sharing)

- Data cleaning and validation
- Timestamp alignment
- Sentiment merge
- Exploratory analysis
- Statistical testing

### Notebook 2 [link](https://colab.research.google.com/drive/13kRyrzGOqskzWD0u8CPvIzxhbrGW2Ins?usp=sharing)

- Trader-level aggregation
- Top vs bottom trader analysis
- Predictive modeling
- Trader clustering
- Actionable insights

<!-- ---

## How to Run

1. Open notebooks in Google Colab
2. Mount Google Drive
3. Place raw CSVs inside:
   `MyDrive/ds_assignment/data/`
4. Run notebooks top-to-bottom

--- -->

## Libraries

- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- scipy

---

## Notes

- Sentiment data is merged by trade date
- Missing sentiment values occur if trade dates exceed sentiment coverage
- Analysis focuses on statistical patterns, not financial advice

---

ADITYA ARYA
