# Trabajo Práctico N° 7: Introducción a Databricks y Procesamiento de Datos con Apache Spark

**Materia:** Análisis de Datos en la Nube  
**Integrantes:** Castro Fernando, Chirino Franco, González Agustín  
**Fecha:** Noviembre 2026  

---

## Contexto Académico

Este repositorio contiene la resolución del **Trabajo Práctico N° 7** correspondiente a la cátedra **Análisis de Datos en la Nube**. El proyecto tiene como finalidad aplicar los fundamentos de ingeniería y análisis de datos en la nube utilizando **Databricks**, **Apache Spark (PySpark y Spark SQL)**, **Unity Catalog** y **Delta Lake**.

A partir de la entrega base en un notebook unificado, el equipo incorporó además una versión modularizada del pipeline parametrizada con widgets y orquestada mediante **Lakeflow Jobs** y **Databricks Asset Bundles (DABs)**.

---

## Consigna y Objetivos del Trabajo Práctico

De acuerdo con el enunciado oficial ([`docs/TRABAJO PRÁCTICO 7.pdf`](docs/TRABAJO%20PR%C3%81CTICO%207.pdf)), el trabajo práctico propone abordar las siguientes metas y etapas:

### Objetivos
* Familiarizarse con el entorno de **Databricks** (clústeres, notebooks y gestión de datos).
* Implementar un proceso **ETL básico** (extracción, transformación y carga).
* Manipular y consultar conjuntos de datos mediante **Spark SQL** y **Python (PySpark)**.
* Explorar el uso de **Delta Lake** para almacenamiento optimizado y control de integridad.
* Construir **visualizaciones básicas** orientadas al análisis exploratorio y obtención de conclusiones.

### Etapas planteadas
1. **Configuración del entorno:** creación de espacio de trabajo, clúster/cómputo y notebook en Databricks.
2. **Carga y exploración de datos:** ingesta de un archivo CSV público (en este proyecto, el dataset *Iris* ubicado en [`data/iris.csv`](data/iris.csv)) y consultas iniciales con Spark SQL.
3. **Transformaciones de datos:** limpieza de valores nulos y duplicados, creación de columnas calculadas, agregaciones y `JOIN` simples.
4. **Almacenamiento con Delta Lake:** persistencia en formato Delta y verificación de integridad y trazabilidad.
5. **Visualización y análisis:** generación de gráficos comparativos e interpretación técnica de los resultados.
6. **Entrega final:** documentación del código, síntesis del proceso seguido y publicación en repositorio GitHub.

---

## Decisiones de Diseño y Arquitectura

Para resolver la consigna siguiendo buenas prácticas de ingeniería de datos, se adoptó una **Arquitectura Medallion** sobre **Unity Catalog** y **Delta Lake**:

* **Capa Bronze (`iris_bronze`):** ingesta cruda e idempotente del archivo `iris.csv` mediante `COPY INTO` desde un volumen de Unity Catalog. En la variante modular, las columnas de origen se conservan como `STRING` junto con metadatos de auditoría (`ingest_timestamp`, `ingest_date`).
* **Capa Silver (`iris_silver`):** depuración de registros nulos, valores inválidos y duplicados exactos, tipado numérico (`DOUBLE`), asignación de identificador único y cálculo de métricas morfológicas derivadas (`sepal_ratio`, `petal_ratio`, `petal_area`). Se incluye auditoría transaccional sobre Delta Lake (`DESCRIBE DETAIL`, `DESCRIBE HISTORY`) y validaciones de calidad (*Data Quality Gates*).
* **Capa Gold y Visualización:** construcción idempotente (`INSERT OVERWRITE`) de tablas analíticas orientadas al consumo:
  * `iris_species_metrics_gold`: estadísticas descriptivas (media, desvío estándar, mínimo y máximo) agrupadas por especie.
  * `iris_thresholds_gold`: percentiles aproximados (`p25`, mediana, `p75`) para longitud y ancho de pétalo.
  * `iris_distribution_bins_gold`: discretización del largo de pétalo en categorías (`pequeno (<2.5cm)`, `mediano (2.5-4.8cm)`, `grande (>4.8cm)`).
  * Integración mediante `INNER JOIN` por especie y gráficos comparativos con `matplotlib`.

---

## Estructura del Repositorio

```text
.
├── README.md
├── databricks.yml                                  # Configuración de Databricks Asset Bundle (dev / prod)
├── data/
│   └── iris.csv                                    # Dataset fuente (150 registros, 5 columnas)
├── docs/
│   ├── TRABAJO PRÁCTICO 7.pdf                      # Enunciado oficial de la cátedra
│   ├── plan-consigna-tp7.md                        # Plan de cumplimiento de la consigna base
│   └── plan-databricks.md                          # Plan de modularización y arquitectura
├── notebooks/
│   ├── tp7_databricks_spark.ipynb                  # Notebook integral con la resolución unificada y salidas
│   ├── setup_entorno.ipynb                         # Inicialización de catálogo, esquemas y volumen landing
│   ├── 01_bronze.ipynb                             # Etapa Bronze (Agustín González)
│   ├── 02_silver.ipynb                             # Etapa Silver (Franco Chirino)
│   └── 03_gold_y_viz.ipynb                         # Etapa Gold y visualizaciones (Fernando Castro)
└── resources/
    └── tp7_iris_medallion_pipeline.job.yml         # Definición del Lakeflow Job (01_bronze → 02_silver → 03_gold_y_viz)
```

---

## Cómo Ejecutar el Proyecto

El repositorio contempla dos modalidades de ejecución:

### Opción 1: Notebook integral (entrega unificada)
Para revisar o ejecutar todas las etapas de forma autocontenida en un único archivo, abrir [`notebooks/tp7_databricks_spark.ipynb`](notebooks/tp7_databricks_spark.ipynb) dentro de un workspace de Databricks. El notebook crea el catálogo `tp7_databricks_spark`, el esquema `iris_species` y el volumen `raw_data` si no existen, utilizando [`data/iris.csv`](data/iris.csv) como respaldo local en caso de no hallarse el archivo en el volumen.

### Opción 2: Pipeline modular con Lakeflow Jobs y DABs
El workflow orquestado se encuentra definido de forma portable en [`databricks.yml`](databricks.yml) y [`resources/tp7_iris_medallion_pipeline.job.yml`](resources/tp7_iris_medallion_pipeline.job.yml) mediante rutas relativas a `notebooks/`.

#### Prerrequisitos
* [Databricks CLI](https://docs.databricks.com/dev-tools/cli/install.html) instalada (`>= v1.0.0`).
* Haber ejecutado una vez [`notebooks/setup_entorno.ipynb`](notebooks/setup_entorno.ipynb) en el workspace destino para crear el catálogo `tp7_databricks_spark`, los esquemas de equipo/producción y el volumen `landing.raw_data` con `iris.csv`.

#### Paso a paso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Frank-0-0-7/tp7-databricks-spark.git
   cd tp7-databricks-spark
   ```

2. **Autenticarse en el workspace de Databricks:**
   ```bash
   databricks auth login --host https://<tu-workspace>.cloud.databricks.com --profile mi-perfil
   ```

3. **Validar la configuración YAML:**
   ```bash
   databricks bundle validate --strict -t dev --profile mi-perfil
   ```

4. **Desplegar el Lakeflow Job:**
   * En **desarrollo (`dev`)** *(opcionalmente especificando un esquema propio con `--var`)*:
     ```bash
     databricks bundle deploy -t dev --var="schema=iris_species_<tu_nombre>" --profile mi-perfil
     ```
   * En **producción (`prod`)** *(utiliza automáticamente `env=prod` y `schema=iris_species`)*:
     ```bash
     databricks bundle deploy -t prod --profile mi-perfil
     ```

5. **Ejecutar el Job desde la terminal (o desde *Jobs & Pipelines* en la interfaz web):**
   ```bash
   databricks bundle run tp7_iris_medallion_pipeline -t prod --profile mi-perfil
   ```
