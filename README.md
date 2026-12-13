# Big Data Analytics in Python: Facebook (Meta) stock history, 2012–2026

Exploratory data analysis and statistical hypothesis testing on 3,494 daily records of Facebook/Meta stock (18 May 2012 – 13 April 2026).

## Contents
| Path | What it is |
|---|---|
| `FB_stock_analysis.ipynb` | The full, executed notebook: data loading, quality checks, pre-processing, EDA, hypothesis tests and ML check |
| `data/FB_stock_history.csv` | The dataset (Date, Open, High, Low, Close, Adj Close, Volume) |
| `figures/` | All charts produced by the notebook |
| `requirements.txt` | Python packages used |

## Research questions and results (α = 0.05)
| RQ | Test | Result |
|---|---|---|
| RQ1 Is trading volume associated with intraday volatility (High − Low)/Close? | Spearman correlation | ρ = 0.603, p < 0.001 → reject H0 |
| RQ2 Do overnight returns (close → open) differ from intraday returns (open → close)? | Wilcoxon signed-rank | p = 0.069 → fail to reject H0 at 5% |
| RQ3 Is volatility higher after negative-return days (leverage effect)? | Mann–Whitney U | p = 0.004 → reject H0 |
| RQ4 Can past returns predict the next day? | Ljung–Box; logistic regression / random forest vs baseline | Tiny autocorrelation; models do not beat the baseline (p = 0.38) |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook FB_stock_analysis.ipynb
```
Or open the notebook in Google Colab and upload `data/FB_stock_history.csv`.

## Workflow
![workflow](figures/fig10_workflow.png)
