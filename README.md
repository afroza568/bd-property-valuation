# Real Estate Price Prediction System

**SE331 Software Engineering Design Capstone ·Daffodil International University**
Team: Afroza Yesmin (232-35-636) · Taspia Ahmed (232-35-710) · Sanzida Islam (232-35-701) · Teacher: MD. Rashedul Alam

A full-stack machine-learning web app that estimates the price of an apartment in Dhaka from its **area, size, bedrooms and bathrooms**. The team scraped the data, a Random Forest model (test R² **0.843**) makes the prediction, a Flask API serves it, and a 7-page website shows it.

**Live demo:**  (static build: the same Random Forest runs in the browser). The full Flask version runs with `python run.py` or on Render (see [Deploy](#6-deploy)). · **Final report:** [docs/FINAL_REPORT.md](docs/FINAL_REPORT.md)

---

## Run it anywhere

| Where | How | Needs |
|---|---|---|
| **Windows laptop/PC** | double-click **`run.bat`** | Python 3.10+ ([python.org](https://www.python.org/downloads/), tick *Add to PATH*) |
| **Mac** | double-click **`run.command`** (first time: right-click → Open) | Python 3.10+ |
| **Linux** | `./run.sh` | Python 3.10+ |
| **VS Code** (any OS) | open the folder → open `run.py` → **▶ Run Python File** (or F5 → *Run website*) | Python + VS Code |
| **GitHub Codespaces** (any device with a browser, even a phone/tablet) | on GitHub: **Code → Codespaces → Create codespace**. It installs everything and starts the site by itself; open it from the **Ports** tab | a GitHub account, nothing to install |
| **Phone on the same Wi-Fi** | on the laptop run `python run.py --lan`, then open the printed `http://192.168.x.x:5000` on the phone | the laptop running the site |
| **Anyone, anywhere** | open the live demo link above, or deploy the full Flask version to Render (below) | a browser |
| **GitHub Pages / Netlify (no server)** | `python -m scripts.build_static`, then upload the `static_site/` folder | a free GitHub or Netlify account |
| **Docker** | `docker build -t re-price . && docker run -p 8000:8000 re-price` | Docker |

The first run creates `.venv`, installs `requirements.txt` and opens **http://localhost:5000**. Later runs start in seconds.

* **Very new Python (3.14+)?** `run.py` uses [uv](https://docs.astral.sh/uv/) to set up Python 3.12 for the project automatically, because some libraries have no builds for brand-new Python versions yet.
* **Different scikit-learn version?** A saved model only loads with the version that made it. If yours differs, or the model file is missing, the project **retrains itself in about 10 seconds** with the saved best settings. You get exactly the same model (test R² 0.843).
* **GitHub Actions** (`.github/workflows/tests.yml`) runs the tests on Windows, macOS and Ubuntu with Python 3.11 and 3.12 on every push, so you can see the green tick on GitHub.

```bash
python run.py            # start the website
python run.py --lan      # also open it from phones / other laptops on the same Wi-Fi
python run.py --train    # full re-training with grid search (about 2 minutes)
python run.py --test     # all tests (API + browser), updates the Testing page
python run.py --sample   # sample-response mode (no model)
```

> **বাংলায়:** Windows-এ `run.bat`-এ ডাবল-ক্লিক, Mac-এ `run.command`, VS Code-এ `run.py`-তে ▶। কিছু install না করে ব্রাউজারে চালাতে চাইলে GitHub-এ **Code → Codespaces → Create codespace**। একই Wi-Fi-তে ফোন থেকে খুলতে `python run.py --lan`।

---

## Project structure

```
data/raw/raw_data.xlsx            team's Web Scraper export (2,211 listings, 2 Dec 2026)
data/raw/SOURCE.md                source, collection date, method, terms
data/processed/                   clean_data.csv, rejected_rows.csv, cleaning_report.json
scraper/webscraper_sitemap.json   Web Scraper (Chrome extension) sitemap
scraper/scrape_pbazaar.py         Python scraper (same fields, polite: robots.txt, delays, cache)
notebooks/01_data_cleaning.ipynb  cleaning step by step
notebooks/02_model_training.ipynb training + comparison step by step
ml/cleaning.py, ml/train.py       the same steps as scripts
model/price_model.joblib          best model + preprocessing (one sklearn Pipeline)
model/model_meta.json             metrics of all models, supported areas
backend/app.py                    Flask API: GET /locations, POST /predict (+ /health, /model-info …)
frontend/                         7 pages: index (house price prediction), areas, model, data, testing, api, about
tests/test_api.py                 22 pytest API tests
tests/test_scraper.py             scraper-parser tests (offline)
tests/run_all.py                  end-to-end run: real server + Playwright browser + evidence
docs/FINAL_REPORT.md              final report with test evidence
docs/evidence/                    screenshots from the browser tests
render.yaml, Procfile, Dockerfile deployment
run.py, run.bat, run.sh, run.command   one-click start on any OS
scripts/build_static.py           static copy of the site (model in the browser) -> static_site/
.devcontainer/                    GitHub Codespaces (runs in the browser)
.github/workflows/tests.yml       tests on Windows/macOS/Linux on every push
```

---

## 1. Data collection & cleaning

* **Source:** pbazaar.com, *Apartments for sale* (Dhaka). The team collected it with the **Web Scraper** Chrome extension on **2 Dec 2026, 18:14 UTC**: 2,211 listing cards in 70 areas. Details are in [data/raw/SOURCE.md](data/raw/SOURCE.md).
* **Scraper code:** `scraper/webscraper_sitemap.json` (extension) and `scraper/scrape_pbazaar.py` (Python alternative, `python -m scraper.scrape_pbazaar --pages 1 20`).
* **Cleaning:** `notebooks/01_data_cleaning.ipynb` or `python -m ml.cleaning`

| Step | Removed | Left |
|---|---:|---:|
| Raw rows | | 2,211 |
| Price "Negotiable" / missing | 179 | 2,032 |
| Not an apartment | 2 | 2,030 |
| Size outside 300–10,000 sqft | 20 | 2,010 |
| Bedrooms/bathrooms outside 1–8 (e.g. −3, 0, 10) | 3 | 2,007 |
| Price per sqft outside ৳2,000–60,000 | 19 | 1,988 |
| Duplicate postings | 78 | 1,910 |
| IQR outliers of price/sqft within each area | 52 | 1,858 |
| Areas with < 5 listings (unsupported) | 49 | **1,809** |

Price parsing: pbazaar labels every price "৳ /sft", but some sellers type the total price there. A value without "/sft", or any value ≥ ৳150,000, is treated as a total price.

## 2. Model results

Features: area (one-hot), sqft, bedrooms, bathrooms. Target: price in BDT, learned as log(price). Split: 80% train / 20% test (`random_state=42`). Hyper-parameters were tuned with 5-fold CV on the training split.

| Model | **Test R²** | **Test MAE** | Test MAPE | 5-fold CV R² | Settings |
|---|---:|---:|---:|---:|---|
| Linear Regression | 0.791 | ৳32,04,338 | 21.5% | 0.830 ± 0.033 | log(sqft), defaults |
| Decision Tree | 0.778 | ৳36,91,464 | 25.7% | 0.805 ± 0.044 | max_depth 8, min_samples_leaf 5 |
| **Random Forest** ✓ | **0.843** | **৳31,85,107** | 23.4% | **0.848 ± 0.022** | 200 trees, max_depth 12, max_features 0.5 |

The **Random Forest** has the best cross-validated R², so it is saved **together with its preprocessing** as one sklearn `Pipeline` in `model/price_model.joblib`:

```python
import joblib, pandas as pd
pipe = joblib.load("model/price_model.joblib")
pipe.predict(pd.DataFrame([{"area": "Mirpur", "sqft": 1200, "bedrooms": 3, "bathrooms": 2}]))  # -> BDT
```

## 3. Backend (Flask)

| Method | Path | What it does |
|---|---|---|
| GET | `/locations` | supported cities and areas, with listing counts and median prices |
| POST | `/predict` | `{"city","location","sqft","bedrooms","bathrooms"}` → `estimated_price_bdt` |
| GET | `/health`, `/model-info`, `/data-summary`, `/test-results` | status and data for the website pages |

Validation: every field is required. Numbers must be numeric and > 0. Size must be 300–10,000 sqft, and bedrooms/bathrooms whole numbers from 1 to 8. City and area must be supported. Errors come back as `422 {"ok": false, "error": "...", "fields": {...}}`.

**Sample-response mode** (`SAMPLE_MODE=1`, or no model file yet): `/predict` returns a clearly labelled sample answer. The web team built and connected the form with this before the ML team delivered the model, then switched to the real model and re-tested.

## 4. Frontend

Seven pages in an off-white and light-green theme. The **first page (index.html) is only the house price prediction form**; the other pages are **Areas · Model Results · Data Collection · Testing · API · About**. The prediction page has a city dropdown, a **searchable area dropdown** (type to filter, arrow keys + Enter), and size/bedroom/bathroom inputs. The **Estimate Price** button calls `POST /predict` and shows either the price (with price per sqft, area median and response time) or the error messages next to the fields.

## 5. Testing

```bash
pytest                    # 24 unit/API tests
python -m tests.run_all   # 21 end-to-end cases with a real server + browser, screenshots, timing
python -m tests.make_report   # rebuild docs/FINAL_REPORT.md from the latest results
```

Latest run: **21 / 21 passed**. API response over 100 random requests: median 22 ms, p95 27 ms, max 30 ms. In the browser, the slowest click-to-price was **108 ms**, well under the 2-second target in the proposal. Cases covered: valid input, empty input, negative/zero numbers, text instead of numbers, unsupported location, unsupported city, non-JSON body, and sample mode. The website's **Testing** page and [docs/FINAL_REPORT.md](docs/FINAL_REPORT.md) show every case with its screenshot.

## 6. Deploy

**Render (free):**
1. Push this folder to a GitHub repository.
2. Go to render.com → **New → Blueprint** → pick the repository → **Apply**. `render.yaml` installs `requirements.txt`, checks the model (and retrains it if needed), then starts `gunicorn backend.app:app`.
3. When it is live, open `https://<your-service>.onrender.com/health`, then paste the URL at the top of this README and in the report.

The same server serves the API and all 7 pages, so no other setup is needed. The free plan sleeps after 15 minutes without traffic, so the first request after a pause can take about 30 seconds. Other hosts: `Procfile` (Railway/Heroku) and `Dockerfile`.

### Static build (no server)
`python -m scripts.build_static` writes `static_site/`, a copy of the website that needs no server. It exports every tree of the Random Forest to `data/model.json` and evaluates it in JavaScript (`js/static-api.js`), with the same validation rules as the Flask API. On 500 random inputs it matched the Python model to within 0.000002%. The live demo link is this build. Upload `static_site/` to GitHub Pages or Netlify for another public link.

## Limitations

* Prices are sellers' **asking prices**, not completed sales.
* Only Dhaka areas with at least 5 clean listings are supported (46 areas).
* An estimate is statistical, not a certified valuation.
