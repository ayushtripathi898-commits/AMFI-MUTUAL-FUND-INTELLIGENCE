# Mutual Fund Flow Intelligence (AMFI)

Analysis of India’s open-ended mutual fund flows, April 2024 – November 2026, using 32 monthly reports from the Association of Mutual Funds in India (AMFI).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/10QsgLrzLxcrStx1TcigyGz9bjA3hjNXG)
[![Google Docs](https://img.shields.io/badge/Live_Capstone-Google_Docs-00a887?style=flat&logo=googledocs)](https://docs.google.com/document/d/1MMPWcpfEwmQHjb9AS7Pjd48NJlIuZi-5ni1-06f9oA4/edit?usp=sharing)

## Objectives
- Analyse inflows, redemptions and net flows by fund category
- Reconcile calculated totals with AMFI’s printed totals
- Separate investor flows from other changes in AUM
- Present findings through charts and recommendations

## Dashboard
![Finance dashboard](dashboard.png)
![Finance dashboard](portfolio_dashboard_seaborn.png)

## Key findings
| Measure | Result |
|---|---|
| Industry AUM | ₹56.99 → ₹88.72 lakh crore (+55.67%) |
| Share of AUM increase from net flows | 58.1% |
| Group with largest net flow | Equity (47.3%) |
| Highest category | Liquid Fund (+₹2,65,220 crore) |
| Lowest category | Banking and PSU Debt Fund (−₹25,401 crore) |

Debt funds recorded net outflows at every quarter end in the period.

## Data
- 1,276 rows, 46 categories, 6 groups; values in ₹ crore
- Columns: `month`, `group`, `category`, `inflow_cr`, `redemption_cr`, `net_flow_cr`, `aum_cr`
- Calculated totals match AMFI’s printed totals for all 32 months
- The August 2025 Credit Risk Fund row needs a special parsing rule

## Tools
Python (pandas, NumPy, Matplotlib, Seaborn), Google Colab, Google NotebookLM

## How to run
1. Open the notebook in Google Colab.
2. Select **Runtime → Run all**. The notebook clones the data repository named in its first cell.

## Limitations
- Monthly data for open-ended schemes only
- “Other change” in AUM is not a pure market return
- FY 2026-27 covers only eight months

## AI assistance
Generative AI tools helped with code and summaries. AI-generated figures should be verified against the data.

## Author
**Ayush Tripathi**, MBA Finance, Chitkara University
