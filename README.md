# TradeStream: Trade-Based Money Laundering (TBML) Screening Engine

TradeStream screens trade-finance invoices for signs of **trade-based money laundering**, which means moving value across borders by deliberately mis-pricing goods on invoices (over- or under-invoicing). An analyst uploads an invoice PDF. A multimodal LLM reads it into structured data, an unsupervised anomaly-detection model scores it against market norms, and the analyst gets a risk score, a plain-language reason for any flag, and buttons to clear or reject the transaction.

The system is a full-stack prototype: a **FastAPI** backend with an **Isolation Forest** model, **Google Gemini** document extraction, a **PostgreSQL** data model, **Docker** packaging, and a **React** analyst dashboard.

---

## The problem

Compliance teams at banks check trade documents by hand to find invoices whose price or quantity doesn't make economic sense. This takes a long time, and labelled examples of real laundering are extremely rare, so a standard supervised classifier can't easily be trained for it. TradeStream explores two ideas:

1. **Automate the reading.** Turn an unstructured invoice into validated, structured fields without hand-written templates.
2. **Detect the unusual instead of learning the known.** Use an unsupervised model that learns what *normal* trades look like and flags what deviates. A transparent hard rule runs alongside it, so an analyst can always see why something was flagged.

---

## How it works

```mermaid
flowchart LR
    A["Analyst uploads invoice PDF"] --> B["Gemini 2.5 Flash<br/>extracts invoice no., amount,<br/>goods, quantity as JSON"]
    B --> C["Pydantic schema validation"]
    C --> D{"Duplicate invoice?"}
    D -- yes --> E["Rejected: HTTP 409"]
    D -- no --> F["Feature engineering<br/>unit price vs market price,<br/>% price variance, quantity,<br/>client risk"]
    F --> G["Isolation Forest<br/>risk score 0-100"]
    F --> H["Hard rule:<br/>price variance > 15%"]
    G --> I{"Anomalous?"}
    H --> I
    I -- no --> J["AUTO_APPROVED_STP"]
    I -- yes --> K["FLAGGED_FOR_REVIEW<br/>+ key risk drivers"]
    K --> L["Analyst clears or rejects<br/>(human-in-the-loop)"]
    J --> M["Audit ledger + dashboard<br/>+ CSV export"]
    L --> M
```

1. **Document extraction.** The PDF is sent to Gemini 2.5 Flash with a strict JSON response format and temperature 0. The output is validated against a Pydantic schema (`invoice_number`, `amount`, `goods_description`, `quantity`). The uploaded file is then deleted both locally and from Gemini's file storage.
2. **Duplicate protection.** Each transaction ID is derived from the invoice number, so a document that was already processed is refused (HTTP 409). It can't be counted twice.
3. **Feature engineering.** The model uses **unit price** (total ÷ quantity) rather than the raw total, so that large but correctly priced orders aren't flagged just for being large. It then computes the percentage deviation from the market reference price.
4. **Hybrid detection.** An Isolation Forest scores the transaction. A deterministic rule also flags any invoice priced more than 15% away from market. Either one can flag a transaction.
5. **Explanation and review.** Flagged transactions show the risk score and plain-language "key risk drivers". The analyst's clear/reject decision is written back to the audit ledger.
6. **Monitoring.** The dashboard shows total monitored volume, processed count, ML intervention rate, a risk-score trend, a volume chart, and the ledger, which can be exported as CSV.

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend API | Python 3.11, FastAPI, Uvicorn, Pydantic v2 |
| Document AI | Google Gemini 2.5 Flash via the `google-genai` SDK (multimodal PDF input, JSON mode) |
| Machine learning | scikit-learn (Isolation Forest, StandardScaler), pandas, NumPy, joblib |
| Database | PostgreSQL 15 with SQLAlchemy 2.0 (async, `asyncpg`): `clients`, `commodities`, `trade_transactions` tables with indexes |
| Frontend | React 19, Vite, Tailwind CSS, Recharts, Lucide icons, react-dropzone, Axios |
| Infrastructure | Docker and Docker Compose (API + Postgres with health checks; non-root container user) |

---

## Machine learning details

**Model:** `IsolationForest` (200 trees, contamination 0.05, `random_state=42`) on standardised features.

**Features:** invoice unit price, market price, % price variance, quantity, client historical risk score.

**Training data:** `backend/scripts/generate_mock_data.py` generates 10,000 synthetic trades with 5% injected anomalies. Normal trades are priced within ±2% of market, with ordinary quantities and low client risk. Anomalous trades are priced roughly 30–50% below or 30–80% above market, with very large quantities and high client risk. The labels are kept only for validation; the model never sees them during training.

**Validation:** We retrained with the same settings and scored all 10,000 trades against the labels the model was never shown. It separates the injected anomalies perfectly (precision 1.00, recall 1.00, ROC-AUC 1.00). We read this as a check that the pipeline works end to end, **not** as evidence of real-world accuracy: the synthetic anomalies are deliberately far from normal trades. Making the test harder is the first item under *Next steps*.

**Risk score:** the Isolation Forest decision function is mapped to a 0–100 scale for the dashboard.

---

## API

Interactive documentation is available at `http://localhost:8000/docs` once the backend is running.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Service health check |
| `POST` | `/upload-lc` | Upload an invoice PDF → extraction, scoring, status, risk drivers (used by the dashboard) |
| `GET` | `/analytics` | KPIs, chart series and recent transactions for the dashboard |
| `PUT` | `/transactions/{id}/status` | Record the analyst's decision (`CLEARED` / `REJECTED`) |
| `POST` | `/api/v1/transactions/process-lc` | Database-backed version: records client and commodity in PostgreSQL and is designed to pull a live commodity price from an external market-data API |

---

## Running it locally

**Prerequisites:** Docker Desktop, Node.js 18+, and a Google Gemini API key ([Google AI Studio](https://aistudio.google.com/)).

```bash
git clone https://github.com/AryanSatam10/Veriftrix_Tradestream.git
cd Veriftrix_Tradestream

# 1. Configure secrets (backend/.env is git-ignored)
cp backend/.env.example backend/.env
#    then open backend/.env and set GEMINI_API_KEY

# 2. Start the API and PostgreSQL
docker compose up --build
#    API: http://localhost:8000   Docs: http://localhost:8000/docs

# 3. Start the dashboard (new terminal)
cd frontend
npm install
npm run dev
#    UI: http://localhost:5173
```

The trained model artifacts are included in `backend/artifacts/`. To regenerate the data and retrain:

```bash
cd backend
python scripts/generate_mock_data.py     # writes data/historical_trades.csv
cd ml_engine && python train.py          # writes artifacts/*.joblib
```

---

## Project structure

```
Veriftrix_Tradestream/
├── backend/
│   ├── main.py                  # FastAPI app: upload, analytics, analyst decisions
│   ├── api/transactions.py      # Database-backed v1 processing endpoint
│   ├── core/                    # Settings (pydantic-settings), async DB engine, ORM models
│   ├── schemas/                 # API response schemas
│   ├── services/
│   │   ├── ocr_service.py       # Gemini document extraction + validation
│   │   └── market_data.py       # External commodity price ingestion
│   ├── ml_engine/               # Feature engineering, training, inference
│   ├── scripts/generate_mock_data.py
│   ├── data/historical_trades.csv
│   ├── artifacts/               # Trained Isolation Forest + scaler
│   ├── Dockerfile
│   └── .env.example
├── frontend/                    # React + Vite + Tailwind analyst dashboard
│   └── src/ (App.jsx, services/api.js)
└── docker-compose.yml
```

---

## Design decisions

- **Unsupervised over supervised:** real laundering labels are scarce and confidential. Isolation Forest needs only examples of normal behaviour.
- **Model plus rule:** the 15% variance rule gives analysts and auditors a fixed, explainable threshold, while the model can catch combinations of signals that no single rule describes.
- **LLM extraction instead of templates:** invoices vary widely in layout. Schema-constrained LLM output, validated by Pydantic, avoids writing a parser per template and fails loudly when a field is malformed.
- **Data minimisation:** uploaded documents are removed from local disk and from the LLM provider's file store as soon as they've been processed.
- **Idempotency:** deriving transaction IDs from invoice numbers prevents double-processing.

---

## Limitations and next steps

This is a research prototype, and we want to be clear about where it stops:

- **Synthetic data.** The model is trained and validated on generated trades. Next: add subtle mispricing cases (5–15%), realistic seasonality and noise, and test against public trade statistics such as commodity unit values.
- **Market price.** The dashboard endpoint (`/upload-lc`) currently compares against a fixed reference price. The v1 endpoint is built to fetch live prices, but it needs a real market-data provider connected.
- **Explanations.** Risk drivers are currently generated from rules. Next: per-feature attributions (for example SHAP values) for each flagged transaction.
- **Two storage paths.** The dashboard path keeps its ledger in a local JSON file, while the v1 path uses PostgreSQL. Next: move everything onto PostgreSQL.
- **Security hardening.** Authentication (JWT, reserved via `SECRET_KEY`) and a restricted CORS policy are needed before any real deployment.

TradeStream is decision support. A human analyst makes the final call on every flagged transaction.

---

## Team

- **Prasiddhi Agarwal**: [GitHub](https://github.com/PrasiddhiA)
- **Aryan Satam**: [GitHub](https://github.com/AryanSatam10)
