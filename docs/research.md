# Research and feed setup

Run these commands in PowerShell from the repository root after creating a Python environment named `.venv`. Provider connections are optional. Keep credentials out of Git.

## Optional models

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-quant.txt
```

In Quant Lab, select both optional checkboxes to compare XGBoost, LightGBM, LSTM, GRU, Transformer and two scikit-learn classifiers with a constant baseline. Deep learning uses small CPU models and fixed six-epoch budgets, not production architectures. The last 25% is a fixed holdout with separate training/calibration segments and one-label embargo. Repeated inspection can invalidate the holdout; reserve independent final data for real-market evaluation. The model registry is a report registry, not model artifact deployment; review does not switch the paper policy. The split-conformal interval uses a zero-return baseline, not the neural model. EWMA volatility is not GARCH. `docs/ULTIMATE_SYNTHETIC_EXPERIMENT.json` records an executed synthetic benchmark, not market performance.

Optional FinBERT: install `requirements-nlp.txt` and use the FinBERT button after a connected scan. First invocation downloads model weights; review model licensing (research use), hardware, network and storage requirements. This optional path is not executed in the supplied test results. Sentiment is textual polarity, not a currency forecast.

## Connect live feeds

Obtain API keys separately; do not share or commit them. API plan coverage, quotas, market hours and delays matter. Set environment variables before starting the server, then select **Connected data** and Analyze.

```powershell
$env:TWELVE_DATA_API_KEY="<provider key>"
$env:ALPHA_VANTAGE_API_KEY="<provider key>"
$env:FX_CALENDAR_PROVIDER="forexfactory"
$env:FRED_API_KEY="<provider key>"
```

- Twelve Data: https://twelvedata.com/docs/ — hourly closed candles, indicative rates, daily cross-asset proxies (gold, silver, equity, oil and Treasury ETFs; entitlement dependent). Daily bars may have different trading sessions; correlations are context only.
- Alpha Vantage: https://www.alphavantage.co/documentation/ — news headlines and provider sentiment.
- Forex Factory weekly export: https://nfs.faireconomy.media/ff_calendar_thisweek.json — free, no key, forecast and previous only; availability and reuse terms apply. The adapter checks the current week, converts offset-aware timestamps to UTC and caches successful payloads for 15 minutes. Missing/invalid data, a boundary-crossing risk window or no relevant high-impact events blocks new connected paper entries. It is not a guaranteed complete calendar. Optional Trading Economics and reviewed CSV remain supported when `FX_CALENDAR_PROVIDER` is unset.
- FRED: https://fred.stlouisfed.org/docs/api/fred/series_observations.html — macroeconomic series, including CPI, unemployment, GDP, rates and yields. Latest released/revised observations only, not historical point-in-time data.
- Optional evidence assistant: local TF-IDF retrieval requires no key. To generate a source-linked summary using OpenAI, configure `OPENAI_API_KEY` and `FX_LLM_MODEL` (your account's supported model ID); click Generate explicitly. This sends the question and selected saved evidence externally, may cost money, and generated claims are not automatically fact-checked. No tool or trading permissions. https://developers.openai.com/api/reference/resources/responses/methods/create

Live authenticated requests, live WebSocket, external LLM and FinBERT weight download have not been verified here. Market data license controls retention and redistribution. Missing news/calendar blocks new connected paper entries, stale candles block advancement. Closed hourly bar strategy is separate from tick capture. Provider price is not an executable quote.

## Stream indicative ticks
In another PowerShell terminal with your Twelve Data key configured:

```powershell
.\.venv\Scripts\python.exe stream.py --seconds 3600
```

Tick observatory reads locally captured prices. Bid/ask only recorded when provided and valid. No fabricated spreads, depth, or execution. The capture stops on disconnect or deadline; restart manually. Raw tick storage grows; archive/delete your local DB when no process is running. Source: https://twelvedata.com/docs/websocket/websocket-getting-started

## Local paper research loop

```powershell
.\.venv\Scripts\python.exe run.py --mode connected --pair EUR/USD --paper --watch --seconds 900
```

`--all` evaluates four USD-quoted pairs. Omit `--paper` for analysis only. Run only one paper-advancing process per DB and keep computer on. Dashboard auto-analyze is read-only. Separate $10k virtual books with transactional $10k aggregate entry-notional reservation cap across each mode. This conservative reservation uses entry notional for open positions and full per-book cap for pending entries; it is not marked-to-market portfolio allocation. Existing positions are still processed under a veto; not a guarantee against loss. See [scope notes](scope.md) for baseline policy details. Paper fills are OHLC replay, not live fills; historical news timing, financing and actual variable spreads are not modeled.

## Research and validation
`research_csv.py` accepts licensed hourly CSV `time_utc,open,high,low,close`. `research_ultimate.py` adds the fixed holdout benchmark and optional models. Example:

```powershell
.\.venv\Scripts\python.exe research_ultimate.py your_data.csv --deep --boosters --output report.json
```

No dataset of genuine market prices is bundled. Forward validation dashboard tracks retained unique candles, verified passports, and simulated book results. Collect weeks/months across regimes, reserve unseen data, account for realistic costs, compare against no-trade, check feed outages and do not interpret a demo as evidence of profit. Counterfactual replay compares isolated long, short and no-trade hypothetical books using later retained contiguous candles; only possible after future scans. Passport hash is not a signed immutable log. Tail risk uses aligned historical returns and 5,000 IID 24-hour bootstrap scenarios; neither VaR nor CVaR bounds possible losses.
