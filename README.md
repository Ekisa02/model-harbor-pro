# Model Harbor

A production-minded machine learning operations (mlops) toolkit built with TypeScript and Next.js/Node.js.

## Architecture

- `src/model_harbor/` — small, testable domain modules
- `tests/` — deterministic unit and health checks
- `docs/` — design notes and operational guidance
- Configuration is environment-driven and safe to run locally.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -q
python -m model_harbor
```

## Design goals

The project favors explicit boundaries, typed interfaces, observable behavior, and a minimal secure default. Replace the reference service with domain-specific adapters as the product evolves.

## License

MIT
