# Grocery Demand Forecasting: Corporación Favorita (Ecuador)

**Authors:** Olena Ushenko, Kateryna Manoilova. LTAT.02.002 Introduction to Data Science, University of Tartu, Autumn 2026 (group C5).

## Motivation and goal
Supermarkets must order products before they know how much they will sell. Too little means empty shelves; too much means wasted food. Using daily sales of 54 Favorita stores and 33 product families (January 2013 to August 2017), we:

1. **RQ1:** find which historical and calendar factors contribute most to predicting daily sales;
2. **RQ2:** describe weekly patterns, yearly trends, seasonality, holiday effects and differences between stores and product families;
3. **RQ3:** predict one week ahead whether a store-family's sales will be above the 75th percentile of its own last 52 weeks of sales (an "unusually high demand" alert).

The project follows the CRISP-DM process.

## Main results (2017 test data)
- **RQ1:** LightGBM predicts daily sales with 29% lower RMSLE than "same day last week" (0.52 vs 0.73; Ridge regression baseline 0.55). Recent sales are the most important information, followed by promotions, store/family attributes, calendar features, lagged store transactions, and holidays/events.
- **RQ2:** sales peak on weekends and in December and grew 135% from 2013 to 2017 (109% same-store across the 46 stores open since 2013). Weekday holidays raise sales, while weekend holidays lower them. A few families (GROCERY I, BEVERAGES, PRODUCE) make up most sales.
- **RQ3:** using a rolling 52-week threshold on open-store history (including Christmas weeks, family perishability, lagged store traffic, and pre-holiday/event counts), the weekly alert model reaches average precision 0.63 (Logistic regression 0.50, persistence rule 0.43, no skill 0.33) — a 47% relative AP lift over persistence. At the validation-tuned cutoff (0.35), it catches 69% of high-demand weeks with 54% precision (F1 0.61 vs 0.52 for persistence); at cutoff 0.50, precision rises to 64% at 47% recall.

## Files
```
data/                           the 7 raw data files 
grocery_demand_crispdm.ipynb    the whole project: business understanding, data understanding,
                                data preparation, modeling, evaluation, deployment
README.md                       this file
```

## Data
Download these files into the folder `data/`:

| File | Source |
|---|---|
| `train.csv.zip`, `test.csv`, `stores.csv`, `oil.csv`, `holidays_events.csv`, `transactions.csv.zip` | Kaggle: [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data) |
| `items.csv` | Kaggle: [Corporación Favorita Grocery Sales Forecasting](https://www.kaggle.com/competitions/favorita-grocery-sales-forecasting/data) |

## How to repeat the analysis
1. Install Python 3 and the packages: `pip install pandas numpy matplotlib scikit-learn lightgbm jupyter`
2. Put the data files in `data/`.
3. Open `grocery_demand_crispdm.ipynb` and choose *Kernel > Restart & Run All*. It takes a few minutes. All random seeds are fixed (42), so the results are the same every time.

## Limitations
- Sales are not true demand: sales are lower when products are out of stock.
- The data ends in 2017.
- Even with a rolling 52-week threshold, year-over-year growth and partial-year test coverage (Jan–Aug 2017) keep the share of "high" weeks slightly above 25% (27%–35%).
- Results show prediction, not cause and effect.
