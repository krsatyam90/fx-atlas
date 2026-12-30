# FX Atlas

FX Atlas is a local research dashboard for comparing currency forecasts, checking data quality and replaying simulated trades. It has no broker connection.

Start with the **Daily FX benchmark**. It compares a rolling regression with the last published USD/INR rate. A forecast has to beat that simple baseline before I’d consider using it in an invoice preview.

## Run locally

Use Python 3.11 in an activated virtual environment. From the repository root, run

```sh
python -m pip install -r requirements.txt
python -m uvicorn server:app --host 127.0.0.1 --port 8000
```

- [Dashboard](http://127.0.0.1:8000) opens the default demo without credentials.
- [Public data view](http://127.0.0.1:8000/public-view) retrieves daily reference rates and Federal Reserve releases over the internet.
- [Health check](http://127.0.0.1:8000/health) reports the execution mode.

Synthetic examples, public daily data and authenticated hourly feeds have different uses. Check timestamps and coverage before comparing results. Historical simulations omit financing costs and actual variable spreads.

## Tests

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

The tests exercise local behavior. Live feeds depend on provider access and availability. Keep credentials in environment variables and out of Git.

[Research and feed setup](docs/research.md) · [Model assumptions](docs/MODEL_AND_RISK.md) · [Scope and limitations](docs/scope.md)
