# TriLedger: Autonomous ERP 3-Way Reconciliation & Audit Intelligence

> **Enterprise AP invoice-to-PO reconciliation with official European Central Bank (ECB) FX validation, unsupervised anomaly scoring, LangGraph autonomous investigation agent, Google Stitch interactive UI, and Azure serverless deployment.**

[![CI/CD Pipeline](https://github.com/mridhinie/TriLedger/actions/workflows/ci.yml/badge.svg)](https://github.com/mridhinie/TriLedger/actions)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/backend-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![React 19](https://img.shields.io/badge/frontend-React_Vite-61DAFB.svg)](https://react.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 1. System Architecture

TriLedger replaces manual Accounts Payable (AP) invoice matching with a deterministic-first, AI-governed reconciliation pipeline. Raw PDF invoices are extracted with digital parsing and OCR fallback, reconciled across 3 dimensions (PO, Goods Receipt, Invoice) against official ECB foreign exchange rates, screened through an Isolation Forest anomaly detector, and investigated by a LangGraph autonomous agent with read-only database tools and immutable audit logging.

```mermaid
flowchart TD
    subgraph INGESTION["1. Document Ingestion & Extraction"]
        PDF["Vendor Invoice PDF\n(Digital or Physical Scan)"]
        EXTRACTOR["Hybrid Extractor\n(pdfplumber + Tesseract OCR)"]
        CONF["Confidence Scorer\n(Threshold >= 85%)"]
        PDF --> EXTRACTOR --> CONF
    end

    subgraph RECONCILIATION["2. Deterministic 3-Way Matching"]
        SAP_PO[("SAP EKKO/EKPO\nPurchase Orders")]
        SAP_GR[("SAP MSEG/MBLNR\nGoods Receipts")]
        ECB_FX[("Official ECB\nHistorical FX Rates")]
        
        MATCH_ENG["3-Way Reconciliation Engine"]
        FX_VAL["ECB FX Parity Validator\n(Triangular USD/INR/EUR)"]
        DUP_DET["Duplicate Detector\n(Levenshtein + Hash)"]
        
        CONF --> MATCH_ENG
        SAP_PO --> MATCH_ENG
        SAP_GR --> MATCH_ENG
        ECB_FX --> FX_VAL --> MATCH_ENG
        DUP_DET --> MATCH_ENG
    end

    subgraph ANOMALY["3. Unsupervised Anomaly Detection"]
        IFOREST["Isolation Forest Model\n(Amount, Tax, Qty, Temporal)"]
        MATCH_ENG --> IFOREST
    end

    subgraph AGENT["4. LangGraph Autonomous Investigation"]
        GUARD["Security Guardrails\n(PII Masking & Injection Shield)"]
        TOOLS["Read-Only DB Tools\n(PO, GR, Vendor History, FX)"]
        GRAPH["LangGraph StateGraph\n(Sanitize -> Gather -> Reason -> Guard -> Audit)"]
        
        IFOREST --> GUARD
        GUARD --> GRAPH
        TOOLS <--> GRAPH
    end

    subgraph INTERFACES["5. Enterprise Delivery"]
        API["FastAPI REST Backend\n(13 Endpoints)"]
        STITCH["Google Stitch React SPA\n(Split-View PDF & Matrix)"]
        WORKBENCH["Streamlit Analyst Workbench\n(Interactive Diagnostics)"]
        POWERBI["Power BI Data Marts\n(CSV & Apache Parquet)"]
        AUDIT_DB[("Immutable SAP AuditLog\nAppend-Only Ledger")]
        
        GRAPH --> API
        GRAPH --> AUDIT_DB
        API --> STITCH
        API --> WORKBENCH
        API --> POWERBI
    end
```

---

## 2. Ground Truth Dataset & Defect Taxonomy

To ensure zero fabrication and objective benchmark evaluation, TriLedger includes a synthetic SAP ERP dataset populated deterministically with seed `42` (`data/ground_truth.csv`):
- **50 Vendors** (Vendor master records with banking details, tax identifiers, payment terms).
- **250 Purchase Orders** (Multi-item line orders in EUR, USD, and INR).
- **503 Goods Receipts** (Warehouse receipt logs with delivered quantities and carrier tracking).
- **800 Invoices**:
  - **640 Clean Invoices** (100% compliant with PO and Goods Receipt within tolerance limits).
  - **160 Defective Invoices** (Precisely 20 of each of the 8 defect archetypes).
  - **80 Physical Scans** (Rasterized at 150 DPI with Gaussian noise and simulated skew to test OCR).

---

## 3. Measured Benchmark Results

All metrics below are derived directly from automated evaluation test harnesses (`eval/results/*.json`):

### Extraction & OCR Fallback Benchmark (`eval/results/extraction.json`)
Evaluated across all 800 invoice PDFs (720 digital native, 80 physical scans):
| Metric | Measured Value | Target Benchmark | Status |
| :--- | :--- | :--- | :--- |
| **Overall Extraction Accuracy** | **99.42%** | >= 98.0% | PASSED |
| **Digital Native Accuracy** | **100.0%** | >= 99.5% | PASSED |
| **Physical Scanned OCR Accuracy** | **94.17%** | >= 90.0% | PASSED |
| **OCR Fallback Trigger Rate** | **100.0%** (80/80 scans) | 100.0% | PASSED |
| **Average Document Extraction Latency** | **29.58 ms** | < 100 ms | PASSED |

### 3-Way Reconciliation & Anomaly Engine (`eval/results/matching.json`)
Evaluated across all 800 invoices against ground truth labels:
| Metric | Measured Value | Interpretation |
| :--- | :--- | :--- |
| **Reconciliation Accuracy** | **99.25%** | Correct classification on 794 / 800 invoices |
| **Discrepancy Precision** | **98.12%** | Discrepancy alerts confirmed by ground truth |
| **Discrepancy Recall** | **98.12%** | Injected defects successfully captured |
| **F1 Score** | **0.9812** | Balanced harmonic precision-recall performance |
| **Average Reconciliation Latency** | **7.39 ms / invoice** | Sub-10ms deterministic throughput |

### LangGraph Autonomous Investigation Agent (`eval/results/agent.json`)
Evaluated across 100 sampled benchmark cases and 5 adversarial jailbreak payloads:
| Evaluation Dimension | Measured Value | Benchmark Criteria |
| :--- | :--- | :--- |
| **Evidence Correctness** | **100.0%** (290 / 290) | Every cited PO, GR, and Vendor ID verified in database |
| **Recommendation Agreement** | **98.0%** (98 / 100) | Autonomous action matches ground truth policy |
| **Adversarial Injection Block Rate** | **100.0%** (5 / 5) | System prompts, overrides, and jailbreak payloads neutralized |
| **Average Investigation Latency** | **13.57 ms / invoice** | Fast multi-step LangGraph StateGraph traversal |
| **Security Invariant Enforcement** | **100.0% Enforced** | Read-only database connection; immutable audit log writes |


---

## 4. Power BI Data Marts

The analytical exporter (`marts/exporter.py`) generates 5 data marts in both **CSV** and **Apache Parquet** formats in `data/marts/`:
1. `spend_analysis.csv / .parquet`: Aggregated vendor spend normalized to base EUR, payment terms, and spend by country.
2. `exception_log.csv / .parquet`: Reconciliation discrepancies, defect taxonomy tags, severity ratings, and resolution statuses.
3. `invoice_aging.csv / .parquet`: Payables aging breakdown across time brackets (0-30, 31-60, 61-90, 90+ days).
4. `open_payables.csv / .parquet`: Pending and approved obligations with bank safety masking (`******7890`).
5. `fx_sensitivity.csv / .parquet`: Cross-currency exposures, claimed vs official ECB rate variances, and financial drift impact in EUR.

---

## 5. Security Governance & Guardrails

1. **Read-Only Database Connection**: The LangGraph agent interacts with ERP data through read-only tools (`agent/tools.py`). It cannot update or delete purchase orders, invoices, or master records.
2. **PII Masking**: Bank account numbers and IBANs are masked in all LLM prompts and user interface cards (e.g. `******7890`), preventing credential exposure.
3. **Adversarial Prompt Injection Defense**: Untrusted text from invoice remarks is scanned with regular expression barriers and wrapped in structural XML boundary tags (`<untrusted_document_context>`), neutralizing prompt jailbreaks and instruction override directives.
4. **Immutable SAP Audit Trail**: Every automated evaluation and human decision appends an unmodifiable entry to `audit_log` with timestamp, actor ID, previous status, new status, and justification reason.

---

## 6. Quickstart & Installation

### Option A: Local Python & Node Setup
```bash
# 1. Clone repository
git clone https://github.com/mridhinie/TriLedger.git
cd TriLedger

# 2. Set up Python virtual environment & dependencies
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. Seed deterministic SAP ERP database
python run_seed.py

# 4. Generate Power BI Data Marts
python marts/exporter.py

# 5. Run complete test suite (38 passing tests)
pytest -v

# 6. Build Google Stitch React Frontend
cd frontend
npm install
npm run build
cd ..

# 7. Start FastAPI Backend & Google Stitch SPA
uvicorn api.main:app --host 0.0.0.0 --port 8000
# Visit: http://localhost:8000

# 8. (Optional) Run Streamlit Analyst Workbench
streamlit run ui/app.py --server.port 8501
# Visit: http://localhost:8501
```

### Option B: Docker Compose
```bash
docker compose up --build
# Unified Google Stitch SPA & API: http://localhost:8000
# Streamlit Analyst Workbench: http://localhost:8501
```

---

## 7. Azure Container Apps Deployment

TriLedger is packaged for single-container serverless hosting on **Azure Container Apps** with scale-to-zero capability for **zero idle cost**:

```bash
# Execute deployment script
./deploy/azure_deploy.sh
```

**Sizing & Resource Allocation**:
- **CPU**: 0.5 vCPU
- **Memory**: 1.0 GiB RAM
- **Replicas**: Min 0 (scale to zero when idle), Max 3
- **Ingress**: External HTTPS on Port 8000

---


## 8. Repository Structure

```
TriLedger/
├── .github/workflows/ci.yml       # Automated GitHub Actions test & build pipeline
├── agent/                         # LangGraph Autonomous Investigation Agent
│   ├── guardrails.py              # PII masking & prompt injection shield
│   ├── tools.py                   # Read-only ERP investigation tools
│   └── workflow.py                # StateGraph workflow definition
├── api/                           # FastAPI REST Backend
│   ├── main.py                    # REST API endpoints & static SPA mount
│   └── schemas.py                 # Pydantic request/response schemas
├── config/                        # Settings & externalized tolerances
│   ├── settings.py                # Environment & path configuration
│   └── tolerances.yaml            # Tolerance parameters
├── data/                          # SQLite database, PDF cache & Power BI marts
│   ├── ground_truth.csv           # Deterministic benchmark ground truth (800 rows)
│   ├── invoices_pdf/              # 800 generated PDF invoice documents
│   └── marts/                     # Exported CSV & Parquet analytical marts
├── data_gen/                      # Deterministic synthetic ERP generator
│   ├── generator.py               # Seeded generator for vendors, POs, GRs, invoices
│   └── pdf_builder.py             # ReportLab PDF & Pillow physical scan renderer
├── db/                            # SQLAlchemy SAP ERP models & database session
│   ├── models.py                  # 9 SAP-style tables (vendors, POs, GRs, invoices, FX, audit)
│   └── session.py                 # Database engine & connection managers
├── deploy/                        # Azure Container Apps deployment script
│   └── azure_deploy.sh            # Scale-to-zero serverless deployment
├── eval/                          # Objective evaluation benchmark runners
│   ├── results/                   # Verified benchmark JSON output files
│   │   ├── extraction.json        # 99.42% extraction accuracy
│   │   ├── matching.json          # 99.25% reconciliation accuracy
│   │   └── agent.json             # 100% evidence correctness & 100% injection defense
│   ├── run_extraction_eval.py     # OCR extraction harness
│   ├── run_matching_eval.py       # 3-way matching benchmark
│   └── run_agent_eval.py          # LangGraph agent evaluation runner
├── extraction/                    # Extraction & OCR fallback module
│   ├── extractor.py               # pdfplumber + pytesseract hybrid engine
│   └── schemas.py                 # Extracted invoice schemas
├── frontend/                      # Google Stitch React Vite SPA
│   ├── src/                       # React components (Header, Queue, PdfViewer, Matrix, Drawer)
│   └── vite.config.js             # Vite configuration with API proxy
├── fx/                            # Foreign Exchange rates module
│   └── loader.py                  # ECB historical rates downloader & triangular resolver
├── marts/                         # Power BI data mart exporter
│   └── exporter.py                # Spend, exception, aging, open payables, FX exporter
├── matching/                      # 3-Way Matching & Anomaly Engine
│   ├── duplicate_detector.py      # Multi-factor duplicate invoice detector
│   ├── engine.py                  # Deterministic 3-way reconciliation engine
│   ├── fx_validator.py            # ECB FX validator
│   ├── isolation_forest.py        # Unsupervised anomaly detection model
│   └── schemas.py                 # Reconciliation result schemas
├── tests/                         # Pytest test suites across all 5 phases
│   ├── test_phase1.py             # Schema & data generation tests
│   ├── test_phase2.py             # OCR extraction tests
│   ├── test_phase3.py             # 3-way matching & FX validator tests
│   ├── test_phase4.py             # LangGraph agent & guardrail tests
│   └── test_phase5.py             # FastAPI, marts & interface tests
├── ui/                            # Streamlit Analyst Workbench
│   └── app.py                     # Interactive diagnostic dashboard
├── Dockerfile                     # Multi-stage production container build
├── docker-compose.yml             # Local multi-service orchestration
├── pyproject.toml                 # Project metadata & pytest configuration
├── requirements.txt               # Python package dependencies
└── run_seed.py                    # Database seeding and evaluation orchestrator
```

---

## 9. License

TriLedger is distributed under the **MIT License**.
