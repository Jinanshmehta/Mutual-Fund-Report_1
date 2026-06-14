Mutual Fund Report Card

A fund comparison and grading tool built in Python that evaluates mutual funds the way a **fund research analyst** actually does — not just by returns, but by risk, consistency, and downside protection.

What This Project Does

Most people compare mutual funds by looking at 1-year returns. That's incomplete. This tool grades funds across multiple professional metrics and auto-generates a **report card with letter grades (A–F) — similar to how research analysts at AMCs and wealth management firms evaluate schemes.

Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core logic |
| yfinance / AMFI API | Fetching NAV and price data |
| Pandas | Return calculations and data wrangling |
| Plotly | Interactive charts |
| FPDF / ReportLab | Auto-generating PDF report card |

Project Structure
```
mf-report-card/
│
├── data/
│   └── fund_list.csv           # List of funds being tracked
│   └── nav_data/               # Downloaded NAV history
│
├── notebooks/
│   └── fund_analysis.ipynb     # Main analysis notebook
│
├── src/
│   └── fetch_data.py           # Data ingestion from yfinance/AMFI
│   └── calculate_metrics.py    # Return and risk calculations
│   └── grading.py              # Letter grade logic
│   └── generate_report.py      # PDF report generator
│
└── README.md
```

Metrics Used for Grading

| Metric | What It Measures | Weight |
|--------|-----------------|--------|
| 1Y / 3Y / 5Y Returns | Performance over time | 40% |
| Sharpe Ratio | Return per unit of risk | 25% |
| Maximum Drawdown | Worst loss from peak | 20% |
| Consistency Score | How often it beats benchmark | 15% |

Each fund is graded A to F per metric, then combined into an **Overall Grade**.


Sample Output
```
MUTUAL FUND REPORT CARD — June 2025
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Fund Name             3Y Return   Sharpe   Drawdown   Grade
─────────────────────────────────────────────────────────
Mirae Asset Large Cap   18.2%      1.42     -12.3%      A
Axis Midcap Fund        22.5%      1.31     -18.7%      B+
SBI Index Fund          16.8%      1.28     -11.9%      A-
...
```

Current Progress

- [x] Data ingestion from yfinance working
- [ ] 1Y / 3Y / 5Y return calculations complete
- [ ] Sharpe ratio and max drawdown logic built
- [ ] Letter grading system — in progress
- [ ] PDF report auto-generation — upcoming
- [ ] Plotly dashboard for visual comparison — upcoming

What I Learned
- How mutual fund performance is measured professionally (not just raw returns)
- Key risk metrics: Sharpe ratio, max drawdown, rolling returns
- Working with financial time-series data in Pandas
- Automating PDF report generation in Python

Related Concepts
`Mutual Funds` · `Portfolio Analysis` · `Risk Metrics` · `Sharpe Ratio` · `Asset Management` · `Python` · `yfinance`
