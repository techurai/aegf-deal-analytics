# AEGF Deal Analytics handoff

## December 17, 2026 · FastAPI service and webhook testing

Repository `techurai/aegf-deal-analytics` · Branch `docs/handoff-2026-12-17` · Prior commit `4cfbaad`

This documentation branch starts from `main` at `4cfbaad`. The FastAPI service in `main.py` resolves a GoHighLevel opportunity, loads field values and computes deal metrics. `Procfile` starts the ASGI application.

**Local setup**

Create a virtual environment, install `requirements.txt` and run `python -m uvicorn main:app --host 127.0.0.1 --port 8000`. Use local test configuration, set `DRY_RUN=true` and mock external HTTP calls. Keep credentials and real opportunity data outside Git.

**Next steps**

Use `GET /health` for a local smoke check. Review `POST /webhook/ghl` in the source for the current contract. Exercise direct and contact-based lookup with synthetic fixtures. Review the deployment integration before merging this documentation into `main`.

**Verification**

The Python parser accepted `main.py`. No webhook, external data access or deployment was exercised.
