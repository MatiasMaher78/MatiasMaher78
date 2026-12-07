# Matias Maher — Data Engineer

[English](README.md) · [Español](README.es.md) · [Portfolio](https://matiasmaher78.github.io/)

I build ETL and data-integration workflows, data-quality controls and business-process automation. I combine automotive operations knowledge with Python, SQL and Computer Vision Dataset Engineering, taking responsibility for requirements, implementation, testing, traceability and recovery.

## Professional experience

**Automotive parts recycler, Spain — Data Engineer (Automation & AI Systems)**  
November 2024 – October 2026

I designed and maintained batch pipelines, normalized and validated operational data, added logging and recovery controls, and documented technical decisions and handovers. I connected business requirements with reliable data outputs; the commercial team retained pricing decisions and ERP publication.

**COC Europe — Automotive Homologation Technician**  
April 2022 – October 2024

I collected and checked vehicle specifications across technical sources and prepared multilingual homologation documentation. I later used that domain knowledge in my independent product work.

## Selected projects

### 1. Automotive OEM Pricing ETL — professional work

I brought outsourced weekly pricing research in-house with a Python/Pandas ETL using curl_cffi, BeautifulSoup and P5/P95 filtering. I owned development, tests and handover. The original pipeline processed **250–300 products weekly in about five hours per batch**, delivering market ranges and listing counts for commercial review.

**Status:** delivered in October 2026; handover documentation records continued weekly use. **Applied:** Python, Pandas, curl_cffi, pytest. **Documented architecture:** SQL, PostgreSQL, Apache Airflow, dbt/dbt-postgres and Azure Data Lake Gen2. The public repository demonstrates the sanitized HTTP core, not the complete business system.

[Portfolio case](https://matiasmaher78.github.io/automation/scripts/2026/01/23/precios-oem.html) · [Public repository](https://github.com/MatiasMaher78/oem-pricing-portfolio)

### 2. Automotive OEM Validation Automation — professional work

I designed and operated manufacturer-segmented reference screening with Python, Pandas, Playwright and OpenPyXL, including Excel/browser automation, JSONL logging, a CLI and resumable batches. Documented runs processed **4,907 and 2,132 rows**; the latter took **about 4 h 51 min**, with zero recorded errors/timeouts. Search evidence guided human review rather than proving technical compatibility.

**Status:** implemented and used in historical campaigns. **Documented architecture:** SQL, PySpark/Apache Spark, Azure Databricks, Delta Lake, Azure Data Factory, Azure Batch and ADLS Gen2; these components are not installed by the public demo.

[Portfolio case](https://matiasmaher78.github.io/automation/python/scraping/2026/01/21/validacion-oem.html) · [Public repository](https://github.com/MatiasMaher78/oem-validation-portfolio)

### 3. Historical Sales & Data Quality Dashboard — professional work

I built and presented a **Power BI MVP to management** using ERP Excel exports, Power Query and DAX. I checked source keys and cardinality, then used disconnected dimensions and TREATAS to retain useful filters and drill-down. I related catalogue defects to commercially relevant part families.

**Status:** completed MVP and documented analytical architecture. **Applied:** Power BI, DAX and Power Query. **Documented architecture:** Python/SQL, PySpark, Databricks, Delta Lake, Azure Data Lake Gen2, Apache Airflow and dbt. Public dates, amounts and volumes are transformed demo values.

[Portfolio case](https://matiasmaher78.github.io/powerbi/data-analysis/bi/2026/01/06/dashboard-ventas-historicas-2017-2032.html)

### 4. Vehicle Data Print — independent product

I independently built a review-and-export workflow with React/TypeScript, FastAPI/Python, Supabase/PostgreSQL and docxtpl/Jinja2. I consolidated **97 technical fields** and DOCX generation in **10 languages**, retaining technician review and export snapshots. Validation involved **three technicians and about 125 vehicles in one month**; timing checked across five vehicles went from **40–50 to about 15 minutes per vehicle**.

**Status:** real-user validation completed; commercial use did not continue and the product is not currently operational. I offered it to COC Europe independently of my employment. The public source is sanitized and excludes private templates.

[Portfolio case](https://matiasmaher78.github.io/mvp/product/2025/06/05/mvp-homologaciones.html) · [Public repository](https://github.com/MatiasMaher78/vehicle-data-print-portfolio)

### 5. Autoparts Integrator & Dataset Factory — independent product

I conceived and built assisted photograph-to-inventory matching and **Dataset Factory as its data and Computer Vision subsystem**. I combined Python, FastAPI, SQL/SQLite, React/TypeScript, Streamlit, YOLO, ONNX Runtime, OpenCV and human review with provenance, annotation and evaluation controls.

The documented corpus contains **12,539 observations across 161 classes**. A local trial processed **218 image files and generated 12 Excel workbooks, with zero UrlFotos links**. Those results do not establish complete delivery.

**Status:** development and evaluation closed on **December 3, 2026**. I decided not to put this version into production; no commercial validation is claimed.

[Interactive case and ES/EN documents](https://matiasmaher78.github.io/cv/automation/2026/07/28/autoparts-integrator.html)

## Technology and scope

I distinguish tools applied in implemented components or documented local evaluations from tools assigned to documented architectures. This does not imply that every component ran together or was adopted in production.

| Category | Applied in implementations / local evaluations | Documented architecture / workflow |
|---|---|---|
| Languages & Data Processing | Python · SQL · Pandas | PySpark · Apache Spark |
| Data Engineering & Orchestration | ETL | ELT · Apache Airflow · dbt · Azure Data Factory |
| Cloud & Data Platforms | — | Azure Databricks · Azure Data Lake Gen2 · Azure Batch · Delta Lake |
| Databases | PostgreSQL · SQLite · Supabase | — |
| Analytics & Business Intelligence | Power BI · DAX · Power Query | — |
| Automation & Backend | FastAPI · Playwright · curl_cffi · BeautifulSoup · OpenPyXL | — |
| Computer Vision & Dataset Engineering | YOLO · ONNX Runtime · OpenCV · OCR* · Human-in-the-Loop | CVAT** |
| Frontend & Applications | React · TypeScript · Streamlit | — |
| Software Engineering & Data Quality | Git · GitHub · pytest · Logging · Testing · Data Validation · Documentation | — |

**Scope notes:** OCR was explored in a separate local reference-reading trial. CVAT is part of the documented annotation workflow; I do not present it as a verified production runtime component.

## Focus and contact

I am seeking remote **Data Engineering** roles involving ETL, data integration, data quality and automation, including Computer Vision data workflows.

[Portfolio](https://matiasmaher78.github.io/) · [GitHub](https://github.com/MatiasMaher78) · [Contact](mailto:mahermatias@gmail.com)
