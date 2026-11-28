# PE Public Intelligence

**Public Finance & Public Health Data Platform for Pernambuco, Brazil**

A data engineering platform designed to integrate, validate, process, and expose public financial and public health data from municipalities in the Brazilian state of Pernambuco.

The project uses Python ingestion pipelines, Parquet-based analytical storage, PostgreSQL, and a FastAPI REST API to make indicators queryable.

## Project Goals

Build a data platform that transforms public datasets into structured, traceable, and queryable information, supporting analysis of local government finance and public health in Pernambuco.

## Geographic and Data Scope

- State: Pernambuco, Brazil.
- Municipalities: 184.
- Fernando de Noronha: handled separately as a state district.
- Initial public health data period: 2022–2024.
- Initial fiscal reference year: 2024.
- Project storage limit: up to 1 million persisted physical records.

Statewide coverage is the platform's target. Fiscal ingestion runs by municipality and fiscal year, enabling gradual expansion.

## Data Sources

| Source | Domain | Data |
|---|---|---|
| CONDEPE/FIDEM | Public health | Infant mortality indicator |
| SICONFI / National Treasury | Public finance | Annual Accounts Statement (DCA), Annex I-E |

Additional sources such as IBGE, TCE-PE, SIOPS, and CNES/DATASUS are planned for future expansion.

## Architecture

```text
                 PUBLIC DATA SOURCES
                  /               \
          CONDEPE/FIDEM          SICONFI
                |                  |
                v                  v
           PYTHON INGESTION PIPELINES
                |                  |
                v                  v
             LANDING            LANDING
             PARQUET            PARQUET
                |                  |
                v                  v
          DATA VALIDATION & INTEGRITY
                |                  |
                v                  v
             CURATED            CURATED
             PARQUET            PARQUET
                |                  |
                v                  v
             RAW VAULT - POSTGRESQL
                |                  |
                v                  v
             BUSINESS VAULT / DATA MARTS
                          |
                          v
                       FASTAPI
                          |
                          v
                   ANALYTICAL QUERIES
```

## Implemented Pipelines

### 1. Public Health Data Ingestion

A Python connector collects the infant mortality indicator through the Pernambuco Observatory API.

Implemented capabilities:

- HTTP requests with timeout handling.
- Automatic retries for connection failures and selected HTTP responses.
- Validation of the returned source and year.
- Rejection of truncated responses or responses without observations.
- Data type conversion and validation.
- Source lineage and UTC collection timestamp recording.
- Parquet persistence with Zstandard compression.
- SHA-256 checksum calculation.

### 2. Fiscal Data Ingestion — SICONFI

A connector collects the Annual Accounts Statement (DCA), Annex I-E, published by Brazil's National Treasury.

Implemented capabilities:

- Pagination using `limit` and `offset`.
- Request interval control.
- Automatic retries.
- JSON response handling.
- Monetary conversion using Python `Decimal`.
- Accounting value validation.
- Parquet persistence.
- Metadata and file integrity recording.

### 3. Public Health Data Curation

The infant mortality curation pipeline performs:

- Standardization of IBGE municipality codes and locality names.
- Year and value validation.
- Duplicate record detection.
- Coverage checks for 184 municipalities and Fernando de Noronha.
- Geographic classification between municipalities and the state district.
- Annual frequency standardization.
- Deterministic business key generation.

### 4. Fiscal Data Curation

The fiscal pipeline performs:

- Selection of the latest versioned ingestion.
- Ingestion manifest validation.
- SHA-256 integrity verification.
- Functional classification extraction and validation.
- Identification of health-related expenditures.
- Budget execution stage validation.
- Reconciliation between total Health function expenditure and its subfunctions.

### 5. Data Vault and Audit

Independent loaders have been implemented for the public health and fiscal domains.

Capabilities include:

- Hash key generation.
- Deterministic hashdiff generation.
- Processing batch identification.
- Duplicate detection.
- PostgreSQL loading.
- Execution success and failure logging.
- Transactional load and audit control.

### 6. Analytical API

A FastAPI REST API exposes data stored in PostgreSQL.

| Endpoint | Description |
|---|---|
| `GET /` | Platform information |
| `GET /health` | Database connectivity check |
| `GET /saude/mortalidade-infantil` | Infant mortality query |
| `GET /fiscal/despesas` | Fiscal expenditure summary |
| `GET /fiscal/execucao-orcamentaria` | Budget execution query |
| `GET /fiscal/detalhamento` | Expenditure details |

Query endpoints support filters by year and IBGE municipality code. The current endpoint paths are preserved to remain compatible with the implemented API.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Ingestion, processing, and automation |
| Pandas | Data manipulation and transformation |
| Requests | API integration |
| Pandera | Data contract validation |
| PyArrow / Parquet | Columnar storage |
| PostgreSQL | Analytical persistence |
| Psycopg | Python–PostgreSQL connectivity |
| FastAPI | REST API |
| Docker Compose | Database environment |
| Pytest | Automated testing |
| Git / GitHub | Version control and collaboration |

## Repository Structure

```text
pe-public-intelligence/
│
├── api/
│   ├── database.py
│   └── main.py
│
├── banco_dados/
│   └── sql/
│
├── dags/
│   └── pe_inteligencia_pipeline.py
│
├── fontes/
│   ├── condepe/
│   │   └── conector.py
│   └── siconfi/
│       └── conector.py
│
├── lakehouse/
│   ├── landing/
│   ├── curado/
│   └── quarentena/
│
├── motor_dados/
│   ├── data_vault/
│   ├── processamento/
│   └── validacao/
│
├── scripts/
├── testes/
├── .env.example
├── .gitignore
├── compose.yaml
├── requirements.txt
└── README.md
```

> Internal Python package and folder names are intentionally preserved in this migration to avoid breaking imports, pipeline commands, and existing tests. Their documentation is in English.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/flaviodev51-00/pe-public-intelligence.git
cd pe-public-intelligence
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Set the PostgreSQL connection variables in `.env` using the provided example.

Never commit the `.env` file or credentials to GitHub.

### 5. Start PostgreSQL

```bash
docker compose up -d postgres
docker compose ps
```

### 6. Run the pipelines

**Public health ingestion:**

```bash
python -m fontes.condepe.conector --anos 2022 2023 2024
```

**Public health curation:**

```bash
python -m motor_dados.processamento.curar_mortalidade --anos 2022 2023 2024
```

**Fiscal ingestion — example for Recife, fiscal year 2024:**

```bash
python -m fontes.siconfi.conector --ano 2024 --municipio 2611606
```

**Fiscal curation:**

```bash
python -m motor_dados.processamento.curar_despesas_fiscais --ano 2024 --municipio 2611606
```

**Public health Raw Vault load:**

```bash
python -m motor_dados.data_vault.carregar_raw_vault
```

**Fiscal Raw Vault load:**

```bash
python -m motor_dados.data_vault.carregar_raw_vault_fiscal
```

The load operations require curated files and the corresponding PostgreSQL SQL structures to exist.

### 7. Run the tests

```bash
python -m pytest -q
```

## Test and Validation Results

Last execution recorded in the development environment:

| Metric | Result |
|---|---:|
| Passed tests | 65 |
| Failures | 0 |
| Errors | 0 |
| Warnings | 1 |
| Execution time | 6.16 seconds |

The warning concerns a deprecation in the integration between `httpx` and `starlette.testclient`. It did not prevent the test suite from passing.

These figures are historical results from the source repository and have not yet been independently rerun as part of this migration.

## Engineering Principles

- Use of public data sources.
- End-to-end data lineage.
- Recording of reference periods and collection timestamps.
- File integrity checks using SHA-256.
- Validation before persistence.
- Duplicate control.
- Monetary precision using `Decimal`.
- Pipeline execution auditing.
- Separation of ingestion, curation, and analytical storage.
- Explicit control of persisted data volume.
- No causal claims without adequate evidence.

## Roadmap

- [x] Public health data connector.
- [x] SICONFI fiscal data connector.
- [x] Parquet persistence.
- [x] Public health data curation.
- [x] Fiscal data curation.
- [x] Data validation.
- [x] Public health and fiscal Raw Vault structures.
- [x] Load auditing.
- [x] Business Vault and Data Mart SQL structures.
- [x] FastAPI analytical API.
- [x] Automated test suite.
- [ ] Expand fiscal ingestion to the remaining municipalities.
- [ ] Integrate additional data sources.
- [ ] Improve pipeline orchestration.
- [ ] Expand integrated Data Marts and analytical capabilities.

---

**A data engineering project demonstrating practical architecture and data quality practices applied to public finance and public health intelligence.**
