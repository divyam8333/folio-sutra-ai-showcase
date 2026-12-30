# Folio Sutra AI

**Financial Research & Portfolio Analytics** · *Research smarter, invest wiser.*

[**Open the live app**](https://foliosutraai.duckdns.org/) · [Compare companies](https://foliosutraai.duckdns.org/overview) · [Explore the sample portfolio](https://foliosutraai.duckdns.org/portfolio/sample) · [Run a stress test](https://foliosutraai.duckdns.org/portfolio/sample#what-if)

Built by [Aman Chaturvedi](https://github.com/divyam8333) · Deployed on AWS Lightsail · Guest access available

Folio Sutra AI helps investors examine a company's financial results and test how a price change could affect their own holdings. The two workspaces cover different questions. How reliable was a revenue forecast in past quarters? How much of a portfolio is exposed to a single sector?

[![Folio Sutra AI home page with Financial Research and Portfolio Analytics](screenshots/home.png)](https://foliosutraai.duckdns.org/)

## Try the demo

| Time | What to try | What to look for |
| --- | --- | --- |
| 30 seconds | Open [What if](https://foliosutraai.duckdns.org/portfolio/sample#what-if) and change the banking shock from −20% to −10%. | The estimated loss falls from ₹11,000 to ₹5,500. Cash and other sectors stay unchanged. |
| 1 minute | Open [Financial Research](https://foliosutraai.duckdns.org/overview), enter **Compare Microsoft and Alphabet over the last five years**, then select **Research**. | Compare fiscal year-end dates and margins. Open **Forecast** to see the next four quarters and historical forecast errors. |

Both examples work without an account or a personal portfolio. The sample uses fictional holdings.

## Financial research

| Annual comparison | Four-quarter revenue forecast |
| --- | --- |
| [![Microsoft and Alphabet annual revenue and margins with fiscal year-end dates](screenshots/research.png)](screenshots/research.png) | [![Reported and forecast quarterly revenue for Microsoft and Alphabet, with historical test errors](screenshots/forecast.png)](screenshots/forecast.png) |

- **Compare companies.** Inspect up to five years of revenue, growth, operating margins and net margins. The comparison keeps actual fiscal year-end dates visible.
- **Trace the evidence.** Search supported filings, check cited passages, and export research as HTML or financial figures as CSV.
- **Explore assumptions.** Review AI explanations alongside the financial data and test alternative revenue assumptions. Python computes the figures. The language model interprets questions and explains results.

### How forecasting works

| Stage | Method |
| --- | --- |
| Check the data | Require enough consecutive quarterly observations before issuing a forecast. |
| Select a model | Compare weighted seasonal growth and ridge regression using rolling validation. Measure their performance alongside simple baselines. |
| Test on unseen quarters | Reserve the last four reported quarters for evaluation. Report mean absolute error (MAE), root mean squared error (RMSE) and mean absolute percentage error (MAPE). |
| Forecast | Refit the selected model on the available history and project four quarters ahead. Experimental 80% prediction intervals reflect earlier forecast errors. |

The forecast screenshot shows one historical evaluation. Four quarters are a small test sample, and future errors may be larger.

## Portfolio analytics

| Allocation and performance | Sector stress test |
| --- | --- |
| [![Fictional ₹1,00,000 portfolio with returns, an allocation chart and monthly values](screenshots/portfolio.png)](screenshots/portfolio.png) | [![A simulated 20% decline in banking shares reduces the sample portfolio to ₹89,000](screenshots/stress-test.png)](screenshots/stress-test.png) |

**Why does a 20% banking decline reduce the portfolio by only 11%?** The sample has ₹55,000 in banking shares out of ₹1,00,000. A 20% loss on those shares costs ₹11,000, leaving ₹89,000 if everything else stays flat. The [interactive scenario](https://foliosutraai.duckdns.org/portfolio/sample#what-if) breaks the result down by holding.

- **Holdings and returns.** Import up to 500 rows from CSV or Excel, review column matches, and calculate unrealised profit, loss and simple returns for stocks, ETFs, mutual funds and cash.
- **Planning.** Track systematic investment plans (SIPs), calculate XIRR from dated cash flows and estimate monthly contributions toward a goal.
- **Risk and scenarios.** Explore concentration, drawdowns and stock risk in the sample. Compare up to three scenarios without changing the original holdings.
- **Reports and alerts.** Export PDF and CSV reports. The sample illustrates risk and weight alerts. Historical scores and related alerts require sufficient market history.

### Market data in the public demo

The TradingView ticker displays end-of-day prices for 50 selected BSE shares. It runs independently of portfolio valuation. To [value your own holdings](https://foliosutraai.duckdns.org/portfolio), supply dated closing prices or fund NAVs in your statement, import them separately, or enter them manually. Automatic price and NAV lookups are disabled on the public server.

## System architecture

```mermaid
flowchart TD
    UI["Browser · Folio Sutra AI"]
    UI -->|"Company questions"| API["HTTPS · NGINX and FastAPI"]
    API --> Research["Financial statements and filing search"]
    Research --> Forecast["Forecasts and historical evaluation"]
    Research --> Explain["AI explanations and source citations"]
    UI -->|"CSV or Excel"| Worker["Browser worker · review and validation"]
    Worker --> Analytics["Valuation, charts and stress tests"]
    Analytics --> Export["PDF and CSV exports"]
    UI -->|"Optional account save"| API
    API --> Store[("SQLite · saved portfolios")]
    classDef web fill:#e3f6f1,stroke:#08796c,color:#103646
    classDef portfolio fill:#f1edff,stroke:#6453bc,color:#302064
    class UI,API,Research,Forecast,Explain web
    class Worker,Analytics,Export,Store portfolio
```

The browser parses the uploaded file locally. Guests can explore a portfolio in the current tab. Signed-in users can save confirmed holdings for later visits.

| Area | Technologies |
| --- | --- |
| Interface and charts | JavaScript, HTML, CSS, SVG, Web Workers, SheetJS, pdf-lib |
| Backend and AI | Python 3.12, FastAPI, Pydantic, LangGraph, Gemini |
| Forecasting and evaluation | pandas, NumPy, scikit-learn, MLflow |
| Storage and deployment | SQLite, SQLAlchemy, Docker Compose, NGINX, Let's Encrypt, AWS Lightsail |

## About this showcase

This repository contains a product walkthrough, screenshots and a high-level architecture diagram. The application source code and deployment configuration are maintained privately.

Folio Sutra AI is an educational research tool. Simulations and forecasts are estimates. They do not constitute personalised investment advice.

© 2026 Aman Chaturvedi. All rights reserved for original work. Third-party trademarks and content belong to their respective owners.
