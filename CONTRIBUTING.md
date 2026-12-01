# Contributing

Issues and pull requests are welcome.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cd frontend && npm ci
```

## Before opening a pull request

```bash
pytest -q                                              # backend: offline tests on synthetic fixtures
cd frontend && npm run typecheck && npm test && npm run build
```

CI runs the same commands on every push and pull request.

## Ground rules

- **No placeholder numbers.** Charts, metrics and README results must come from ingested data or registered model artifacts (`scripts/make_report.py`). Never hand-edit results.
- **Keep features leakage-safe.** For horizon H, every lag must shift by at least H. `tests/test_features.py` must keep passing.
- **Keep secrets server-side.** Tokens go in `.env` and are read by the backend only. Never commit them.
- Keep each PR to one focused change, and add tests for new behaviour.
