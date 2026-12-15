# TL Shield: personal inflation and idle-cash protection for Turkish lira savers

TL Shield is a working prototype of a financial assistant that measures **your own** inflation rate from your spending, groups you with similar spenders, forecasts your short-term cash needs, and simulates moving idle cash into inflation-indexed bonds. It was built as the live demo for a TEKNOFEST finalist presentation.

> Türkçe sürüm: [README.tr.md](README.tr.md)

## The idea

Official CPI is one number for everyone, but every household buys a different basket. TL Shield re-weights official category inflation by a person's own spending shares:

$$\pi_{\text{personal}} = \sum_i w_i \, \pi_i$$

where $w_i$ is the person's share of spending in category $i$ and $\pi_i$ is TÜİK's annual inflation for that category. In the demo profile, the official headline is 30.9% while the personal rate is 42.6%, driven mostly by housing and food.

## Four modules

| Module | Method | Output |
|---|---|---|
| Personal inflation | Spending-weighted category inflation (formula above) | Personal rate vs official CPI, with each category's contribution |
| Segment | K-Means (k = 4, `n_init=10`) on spending-share profiles | The spender group a user belongs to |
| Liquidity forecast | Recurring-payment detection + day-of-week moving average | Cash needed over 30 / 60 / 90 days plus a safety buffer |
| Auto-invest simulation | Daily compounding of idle cash above the buffer in an inflation-indexed bond; withdrawals when the balance falls below the buffer | Gain vs leaving cash idle |

## Data

- **Inflation data is real:** TÜİK December 2025 CPI bulletin, including category weights (food 24.96%, housing 15.21%, transport 15.34%, …), category annual inflation, and the 30.89% headline.
- **Personal transactions are synthetic.** Clean public bank-transaction data does not exist in Türkiye, so transactions are generated from real TÜİK spending weights. A real deployment would use open-banking APIs.

## Design decision: a simple, explainable forecaster

The original proposal named ARIMA and LSTM. A per-user history is short and the demo runs on a laptop, so the primary forecaster is deliberately light and explainable (recurring payments + day-of-week averages). LSTM is documented as a growth path once more data exists.

## Limitations

- A personal rate that differs from CPI does not mean CPI is wrong: it measures a different basket.
- Segments are built on synthetic profiles, so they illustrate the method rather than real customer groups.
- The forecaster has not yet been backtested against naive or seasonal baselines; prediction intervals are planned.

## Run it

```bash
uv venv && source .venv/bin/activate
uv pip install -r requirements.txt
streamlit run app.py
```

Opens at `http://localhost:8501`. No internet connection is needed: all data is local.

## Project structure

```
tlshield/
  data.py     TÜİK constants and the synthetic transaction generator
  engine.py   personal inflation, segmentation, liquidity forecast, investment simulation
app.py        Streamlit interface
```

## Licence

MIT
