# Matias Maher — Data Engineer

[English](README.md) · [Español](README.es.md) · [Portfolio](https://matiasmaher78.github.io/)

Construyo flujos ETL e integración de datos, controles de calidad y automatización de procesos empresariales. Combino conocimiento operativo de automoción con Python, SQL e ingeniería de datasets de Computer Vision, responsabilizándome de requisitos, implementación, pruebas, trazabilidad y recuperación.

## Experiencia profesional

**Empresa de reciclaje de repuestos, España — Data Engineer (Automation & AI Systems)**  
Noviembre de 2024 – octubre de 2026

Diseñé y mantuve pipelines por lotes, normalicé y validé datos operativos, incorporé logging y recuperación y documenté decisiones técnicas y entregas. Conecté requisitos del negocio con salidas fiables; el equipo comercial conservó las decisiones de precios y la publicación en ERP.

**COC Europe — Técnico de homologación automotriz**  
Abril de 2022 – octubre de 2024

Recopilé y contrasté especificaciones de vehículos entre fuentes técnicas y preparé documentación de homologación multilingüe. Después apliqué ese conocimiento en mis productos independientes.

## Proyectos destacados

### 1. Automotive OEM Pricing ETL — experiencia profesional

Internalicé una investigación semanal de precios externalizada mediante un ETL Python/Pandas con curl_cffi, BeautifulSoup y filtrado P5/P95. Me hice cargo del desarrollo, las pruebas y la entrega. El pipeline original procesaba **250–300 productos semanales en unas cinco horas por lote**, entregando rangos de mercado y conteos de anuncios para revisión comercial.

**Estado:** entregado en octubre de 2026; la documentación de entrega registra continuidad semanal. **Aplicado:** Python, Pandas, curl_cffi y pytest. **Arquitectura documentada:** SQL, PostgreSQL, Apache Airflow, dbt/dbt-postgres y Azure Data Lake Gen2. El repositorio público demuestra el núcleo HTTP sanitizado, no el sistema empresarial completo.

[Caso del portfolio](https://matiasmaher78.github.io/automation/scripts/2026/01/23/precios-oem.html) · [Repositorio público](https://github.com/MatiasMaher78/oem-pricing-portfolio)

### 2. Automotive OEM Validation Automation — experiencia profesional

Diseñé y operé el cribado de referencias por fabricante con Python, Pandas, Playwright y OpenPyXL, incluyendo automatización Excel/navegador, registro JSONL, CLI y lotes recuperables. Las ejecuciones documentadas procesaron **4.907 y 2.132 filas**; la segunda duró **unas 4 h 51 min**, sin errores ni timeouts registrados. La evidencia de búsqueda orientaba revisión humana, sin probar compatibilidad técnica.

**Estado:** implementado y usado en campañas históricas. **Arquitectura documentada:** SQL, PySpark/Apache Spark, Azure Databricks, Delta Lake, Azure Data Factory, Azure Batch y ADLS Gen2; la demo pública no instala esos componentes.

[Caso del portfolio](https://matiasmaher78.github.io/automation/python/scraping/2026/01/21/validacion-oem.html) · [Repositorio público](https://github.com/MatiasMaher78/oem-validation-portfolio)

### 3. Historical Sales & Data Quality Dashboard — experiencia profesional

Construí y presenté a dirección un **MVP Power BI** con exports Excel del ERP, Power Query y DAX. Revisé claves y cardinalidad y utilicé dimensiones desconectadas y TREATAS para mantener filtros y drill-down útiles. Relacioné defectos del catálogo con las familias de piezas de relevancia comercial.

**Estado:** MVP completado y arquitectura analítica documentada. **Aplicado:** Power BI, DAX y Power Query. **Arquitectura documentada:** Python/SQL, PySpark, Databricks, Delta Lake, Azure Data Lake Gen2, Apache Airflow y dbt. Las fechas, importes y volúmenes públicos son valores demo transformados.

[Caso del portfolio](https://matiasmaher78.github.io/powerbi/data-analysis/bi/2026/01/06/dashboard-ventas-historicas-2017-2032.html)

### 4. Vehicle Data Print — producto independiente

Construí de forma independiente el flujo de revisión y exportación con React/TypeScript, FastAPI/Python, Supabase/PostgreSQL y docxtpl/Jinja2. Consolidé **97 campos técnicos** y generación DOCX en **10 idiomas**, con revisión del técnico y snapshots de exportación. La validación incluyó **tres técnicos y unos 125 vehículos durante un mes**; los tiempos contrastados en cinco vehículos pasaron de **40–50 a unos 15 minutos por vehículo**.

**Estado:** validación con usuarios reales completada; no continuó comercialmente y no está en uso operativo actual. Lo ofrecí a COC Europe de forma independiente a mi empleo. El código público está sanitizado y no incluye las plantillas privadas.

[Caso del portfolio](https://matiasmaher78.github.io/mvp/product/2025/06/05/mvp-homologaciones.html) · [Repositorio público](https://github.com/MatiasMaher78/vehicle-data-print-portfolio)

### 5. Autoparts Integrator & Dataset Factory — producto independiente

Concebí y construí la asociación asistida de fotografías con inventario y **Dataset Factory como su subsistema de datos y Computer Vision**. Combiné Python, FastAPI, SQL/SQLite, React/TypeScript, Streamlit, YOLO, ONNX Runtime, OpenCV y revisión humana con controles de procedencia, anotación y evaluación.

El corpus documentado contiene **12.539 observaciones en 161 clases**. Un ensayo local procesó **218 archivos fotográficos y generó 12 Excel, con cero enlaces UrlFotos**. Esos resultados no acreditan una entrega completa.

**Estado:** desarrollo y evaluación cerrados el **3 de diciembre de 2026**. Decidí no llevar esta versión a producción; no atribuyo validación comercial.

[Caso interactivo y documentos ES/EN](https://matiasmaher78.github.io/cv/automation/2026/07/28/autoparts-integrator.html)

## Tecnologías y alcance

Distingo las herramientas aplicadas en componentes implementados o evaluaciones locales documentadas de las asignadas a arquitecturas documentadas. Esto no implica que todos los componentes se ejecutaran juntos ni que tuvieran adopción productiva.

| Categoría | Aplicado en implementaciones / evaluaciones locales | Arquitectura / flujo documentado |
|---|---|---|
| Lenguajes y procesamiento de datos | Python · SQL · Pandas | PySpark · Apache Spark |
| Ingeniería de datos y orquestación | ETL | ELT · Apache Airflow · dbt · Azure Data Factory |
| Cloud y plataformas de datos | — | Azure Databricks · Azure Data Lake Gen2 · Azure Batch · Delta Lake |
| Bases de datos | PostgreSQL · SQLite · Supabase | — |
| Analítica e inteligencia de negocio | Power BI · DAX · Power Query | — |
| Automatización y backend | FastAPI · Playwright · curl_cffi · BeautifulSoup · OpenPyXL | — |
| Visión por computador e ingeniería de datasets | YOLO · ONNX Runtime · OpenCV · OCR* · Human-in-the-Loop | CVAT** |
| Frontend y aplicaciones | React · TypeScript · Streamlit | — |
| Ingeniería de software y calidad de datos | Git · GitHub · pytest · Logging · Testing · Data Validation · Documentation | — |

**Notas de alcance:** OCR se exploró en un ensayo local separado de lectura de referencias. CVAT forma parte del flujo de anotación documentado; no lo presento como un componente runtime productivo verificado.

## Foco y contacto

Busco roles remotos de **Data Engineering** con ETL, integración, calidad de datos y automatización, incluidos flujos de datos para Computer Vision.

[Portfolio](https://matiasmaher78.github.io/) · [GitHub](https://github.com/MatiasMaher78) · [Contacto](mailto:mahermatias@gmail.com)
