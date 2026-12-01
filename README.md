# Trabajo Práctico N° 7: Introducción a Databricks y Procesamiento de Datos con Apache Spark

**Materia:** Análisis de Datos en la Nube  
**Integrantes:** Castro Fernando, Chirino Franco, González Agustín  
**Fecha:** Noviembre 2026  

---

> Trabajo práctico académico desarrollado para la cátedra **Análisis de Datos en la Nube**. El proyecto implementa un flujo ETL completo sobre **Databricks**, **Apache Spark (PySpark / Spark SQL)**, **Unity Catalog** y **Delta Lake** utilizando el dataset clásico de **Iris**.

---

## 1. Consigna y Objetivos del Trabajo Práctico

De acuerdo con el enunciado oficial ([`docs/TRABAJO PRÁCTICO 7.pdf`](docs/TRABAJO%20PR%C3%81CTICO%207.pdf)), el trabajo práctico tiene como propósito introducir la plataforma Databricks y el procesamiento distribuido de datos con Apache Spark a través de los siguientes objetivos:

* Familiarizarse con el entorno de Databricks: gestión de cómputo, notebooks y manejo de datos.
* Diseñar e implementar un proceso **ETL** completo (extracción, transformación y carga).
* Combinar **Spark SQL** y **Python (PySpark)** para la exploración y manipulación de datos.
* Utilizar **Delta Lake** como formato de almacenamiento optimizado con validación de integridad.
* Construir visualizaciones básicas dentro del entorno para interpretar los resultados.

### Etapas solicitadas en el enunciado

1. **Configuración del entorno:** creación del espacio de trabajo, recursos de cómputo y notebooks en Databricks.
2. **Carga y exploración de datos:** lectura de un archivo CSV de muestra ([`data/iris.csv`](data/iris.csv)) mediante Spark y consultas exploratorias iniciales en Spark SQL.
3. **Transformaciones de datos:** depuración de registros duplicados y valores nulos, generación de columnas calculadas, agregaciones y *joins* simples.
4. **Almacenamiento con Delta Lake:** persistencia de los datos transformados en tablas Delta y verificación posterior de su integridad.
5. **Visualización y análisis:** generación de gráficos comparativos (barras y métricas de distribución) e interpretación de hallazgos.
6. **Entrega final:** presentación del notebook comentado, síntesis del proceso y los resultados obtenidos, y publicación en un repositorio GitHub.

---

## 2. Arquitectura y Decisiones de Diseño

Siguiendo las convenciones aplicadas en [`notebooks/tp7_databricks_spark.ipynb`](notebooks/tp7_databricks_spark.ipynb), la solución se estructura bajo una **Arquitectura Medallion** sobre **Unity Catalog** y **Delta Lake** para separar responsabilidades y garantizar reproducibilidad:

* **Capa Bronze (`iris_bronze`):** ingesta cruda e incremental del archivo fuente `iris.csv` desde un *Volume* de Unity Catalog mediante **`COPY INTO`**, asegurando idempotencia ante re-ejecuciones sin duplicar registros. En el pipeline modular, todas las columnas de origen se ingieren como `STRING` junto con columnas de auditoría (`ingest_timestamp`, `ingest_date`).
* **Capa Silver (`iris_silver`):** limpieza de registros nulos, vacíos o inválidos y eliminación de duplicados exactos; tipado numérico a `DOUBLE`, asignación de identificador único por fila y cálculo de atributos morfológicos derivados (`sepal_ratio`, `petal_ratio` y `petal_area`). En la versión modular se suman *Data Quality Gates* bloqueantes y propiedades Delta (`optimizeWrite`, `autoCompact`).
* **Capa Gold y Visualizaciones:** construcción de tablas analíticas mediante vistas temporales y escritura atómica e idempotente con **`INSERT OVERWRITE`**:
  * `iris_species_metrics_gold`: estadísticas descriptivas por especie (conteo, media, desvío estándar, mínimo y máximo).
  * `iris_thresholds_gold`: cálculo de percentiles robustos ($p_{25}$, mediana y $p_{75}$) para longitudes y anchos de pétalo y sépalo.
  * `iris_distribution_bins_gold`: discretización y distribución proporcional por categorías de tamaño de pétalo (`pequeno (<2.5cm)`, `mediano (2.5-4.8cm)`, `grande (>4.8cm)`).
  * Integración de métricas y umbrales mediante `INNER JOIN` por especie y tres visualizaciones en `matplotlib` (área media de pétalo con desviación estándar, rango intercuartílico con mediana y distribución proporcional por clase).
* **Auditoría Delta Lake:** verificación del formato transaccional, metadatos e historial de versiones ACID mediante `DESCRIBE DETAIL`, `DESCRIBE HISTORY` y `DESCRIBE EXTENDED`, junto con controles de consistencia entre capas.

---

## 3. Estructura del Repositorio y Modalidades de Entrega

El repositorio contempla tanto la entrega académica unificada como una evolución modular orientada a entornos productivos con **Lakeflow Jobs** y **Databricks Asset Bundles (DABs)**:

```text
tp7-databricks-spark/
├── data/
│   └── iris.csv                                   # Dataset fuente (150 registros morfológicos)
├── docs/
│   ├── TRABAJO PRÁCTICO 7.pdf                     # Consigna oficial de la cátedra
│   ├── plan-consigna-tp7.md                       # Plan de cumplimiento de la consigna base
│   └── plan-databricks.md                         # Diseño técnico de la arquitectura modular
├── notebooks/
│   ├── tp7_databricks_spark.ipynb                 # Notebook integral de entrega (con salidas)
│   ├── setup_entorno.ipynb                        # Inicialización de catálogo, esquemas y volumen
│   ├── 01_bronze.ipynb                            # Etapa 1: Ingesta cruda (Agustín González)
│   ├── 02_silver.ipynb                            # Etapa 2: Limpieza y enriquecimiento (Franco Chirino)
│   └── 03_gold_y_viz.ipynb                        # Etapa 3: Agregaciones Gold y gráficos (Fernando Castro)
├── resources/
│   └── tp7_iris_medallion_pipeline.job.yml        # Definición declarativa del Lakeflow Job
├── databricks.yml                                 # Configuración del bundle (targets dev y prod)
└── README.md
```

### División de módulos en el pipeline orquestado

| Módulo / Notebook | Etapa | Responsable | Descripción |
| :--- | :--- | :--- | :--- |
| [`setup_entorno.ipynb`](notebooks/setup_entorno.ipynb) | Preparación | Agustín González | Crea el catálogo `tp7_databricks_spark`, los esquemas (`landing`, esquemas `dev` por integrante y `iris_species` para `prod`) y carga `iris.csv` en el volumen de aterrizaje. |
| [`01_bronze.ipynb`](notebooks/01_bronze.ipynb) | Bronze | Agustín González | Parametriza entorno/rutas con widgets e ingesta `iris.csv` de forma idempotente con `COPY INTO` en `iris_bronze`. |
| [`02_silver.ipynb`](notebooks/02_silver.ipynb) | Silver | Franco Chirino | Tipado seguro (`TRY_CAST`), deduplicación, generación de `iris_id` y variables derivadas en `iris_silver`, con *Data Quality Gates*. |
| [`03_gold_y_viz.ipynb`](notebooks/03_gold_y_viz.ipynb) | Gold | Fernando Castro | Genera las tres tablas Gold mediante `INSERT OVERWRITE`, audita metadatos y renderiza los gráficos analíticos. |

---

## 4. Guía de Ejecución y Despliegue

### Opción A — Ejecución del notebook integral (entrega unificada)

1. Importar o abrir [`notebooks/tp7_databricks_spark.ipynb`](notebooks/tp7_databricks_spark.ipynb) dentro de un workspace de Databricks (respetando la estructura del repositorio para disponer de [`data/iris.csv`](data/iris.csv) como respaldo local si aún no existe en el volumen de Unity Catalog).
2. Asociar un cómputo activo (Serverless o clúster con soporte para Unity Catalog y Delta Lake).
3. Ejecutar **Run all** para reproducir las etapas de configuración, Bronze, Silver, Gold, verificación Delta Lake y visualizaciones.

### Opción B — Despliegue e instanciación del Lakeflow Job (DABs)

El workflow está definido de forma portable en [`databricks.yml`](databricks.yml) y [`resources/tp7_iris_medallion_pipeline.job.yml`](resources/tp7_iris_medallion_pipeline.job.yml) encadenando `01_bronze` → `02_silver` → `03_gold_y_viz` mediante parámetros de widgets (`env`, `catalog`, `schema`).

#### Prerrequisitos

* [Databricks CLI](https://docs.databricks.com/dev-tools/cli/install.html) instalada (`>= v1.0.0`).
* Haber ejecutado previamente [`notebooks/setup_entorno.ipynb`](notebooks/setup_entorno.ipynb) en el workspace destino para crear el catálogo `tp7_databricks_spark`, los esquemas y el volumen `/Volumes/tp7_databricks_spark/landing/raw_data/iris.csv`.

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

3. **Validar la configuración del bundle:**
   ```bash
   databricks bundle validate --strict -t dev --profile mi-perfil
   ```

4. **Desplegar el Lakeflow Job:**
   * En **desarrollo (`dev`)** *(opcionalmente indicando un esquema personal con `--var`)*:
     ```bash
     databricks bundle deploy -t dev --var="schema=iris_species_<tu_nombre>" --profile mi-perfil
     ```
   * En **producción (`prod`)** *(utiliza por defecto `env=prod` y `schema=iris_species`)*:
     ```bash
     databricks bundle deploy -t prod --profile mi-perfil
     ```

5. **Ejecutar el pipeline desde la terminal (o desde la interfaz en *Jobs & Pipelines*):**
   ```bash
   databricks bundle run tp7_iris_medallion_pipeline -t prod --profile mi-perfil
   ```

---

## 5. Conclusiones y Resultados Principales

* **Separabilidad morfológica entre especies:** las métricas de la capa Gold y las visualizaciones confirman que *Iris setosa* presenta una morfología compacta y mínima dispersión (100% de sus muestras en la categoría `pequeno (<2.5cm)`), siendo completamente separable del resto. En cambio, *Iris versicolor* e *Iris virginica* muestran una progresión creciente con un leve solapamiento en sus extremos, información clave para definir umbrales en modelos basados en árboles de decisión.
* **Confiabilidad e idempotencia del pipeline:** la combinación de `COPY INTO` en Bronze e `INSERT OVERWRITE` en Silver y Gold permite re-ejecutar tanto el notebook integral como el Lakeflow Job sin generar duplicados ni inconsistencias.
* **Gobernanza y portabilidad:** el uso de Unity Catalog, Delta Lake (`DESCRIBE DETAIL` / `DESCRIBE HISTORY`), widgets de parametrización y Databricks Asset Bundles facilita la trazabilidad ACID de los datos y el despliegue reproducible entre workspaces.
