<<<<<<< HEAD
# Water and Green Cover Advisory
Kumaraswamy Layout, Bengaluru (2023–2025).

## Run locally (macOS)
```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app:app --reload
```
Open http://127.0.0.1:8000. API docs: /docs. Health: /health.

## GitHub
Create an empty repository, then run:
```sh
git init
git add .
git commit -m "Initial dashboard"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```
## Render
Create a Python Web Service connected to the repository. Build: `pip install -r requirements.txt`. Start: `uvicorn app:app --host 0.0.0.0 --port $PORT`. Health check: `/health`. Select free plan if available. Use Python 3.12.10.

## Architecture and limitations
The original HTML computes interactive scenarios using its embedded cleaned time series. The independent FastAPI endpoints compute scenarios from the CSV (with their own interpolation); results may differ. Images are served from the supplied PNGs via FastAPI. No live satellite retrieval, database, or LLM is configured. Forecasts and conservation assumptions are indicative.
=======
# kumaraswamy-advisory
>>>>>>> c499ddeb008c37e3168fb41a2bdd21ef416d0046
