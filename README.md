# Mutual Fund Performance Dashboard

Self-updating dashboard of Indian mutual fund returns (Direct and Regular plans, Growth option).

* **Data:** daily NAVs from AMFI (NAVAll.txt); NAV history from api.mfapi.in (the source mftool uses)
* **Updates:** automatically every weekday night via GitHub Actions (`.github/workflows/update.yml`)
* **Benchmarks and valuation:** NSE Total Return Indices and P/E, P/B, dividend yield of 153 NSE equity indices (niftyindices.com)
* **SIF:** Specialized Investment Funds from AMFI's SIF NAV data, as a second dashboard (switch at the top, or `index.html?u=sif`)
* **Views:** Today (daily movers, category month-to-date, key indices) · category rankings with quartiles · rolling returns (1Y/3Y/5Y, daily windows) · AMC view · compare up to 8 funds or indices · category league · NSE indices · market valuation · fund details

## Files
| File | What it does |
|---|---|
| `mf_update.py` | Downloads NAVs, cleans the data, calculates returns, writes the files the page reads |
| `index.html` | The dashboard (runs in the browser) |
| `.github/workflows/update.yml` | Runs `mf_update.py` every night and publishes the result |
| `requirements.txt` | Python libraries needed |

## Return conventions
Up to 1 year: absolute. Above 1 year: CAGR, (NAV₁/NAV₀)^(365/days) − 1. Holidays use the previous NAV.
Funds younger than a period show "–". Category average = equal-weighted index of current funds.

*Past performance is not a guide to future returns. Not investment advice.*
