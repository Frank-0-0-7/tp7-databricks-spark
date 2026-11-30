# TP7 — Databricks, PySpark y Arquitectura Lakehouse (Medallion)

Pipeline modular sobre **Databricks + Unity Catalog + Delta Lake** (`01_bronze` → `02_silver` → `03_gold_y_viz`), parametrizado con widgets y orquestado mediante **Lakeflow Jobs** y **Databricks Asset Bundles (DABs)**.

---

## Cómo clonar e instanciar el Lakeflow Job en cualquier Databricks (DABs)

El workflow está definido de forma portable en [`databricks.yml`](databricks.yml) y [`resources/tp7_iris_medallion_pipeline.job.yml`](resources/tp7_iris_medallion_pipeline.job.yml) usando rutas relativas a `notebooks/`.

### Prerrequisitos
* [Databricks CLI](https://docs.databricks.com/dev-tools/cli/install.html) instalada (`>= v1.0.0`).
* Haber ejecutado una vez [`notebooks/setup_entorno.ipynb`](notebooks/setup_entorno.ipynb) en el workspace destino para crear el catálogo `tp7_databricks_spark`, los esquemas y el volumen con `iris.csv`.

### Paso a paso

1. **Clonar el repositorio:**
   ```bash
   git clone <URL_DEL_REPO>
   cd tp7-databricks-spark
   ```

2. **Autenticarse en tu workspace de Databricks:**
   ```bash
   databricks auth login --host https://<tu-workspace>.cloud.databricks.com --profile mi-perfil
   ```

3. **Validar la configuración YAML:**
   ```bash
   databricks bundle validate --strict -t dev --profile mi-perfil
   ```

4. **Desplegar el Lakeflow Job:**
   * En **desarrollo (`dev`)** *(opcionalmente pasá tu esquema personal con `--var`)*:
     ```bash
     databricks bundle deploy -t dev --var="schema=iris_species_<tu_nombre>" --profile mi-perfil
     ```
   * En **producción (`prod`)** *(usa automáticamente `env=prod` y `schema=iris_species`)*:
     ```bash
     databricks bundle deploy -t prod --profile mi-perfil
     ```

5. **Ejecutar el Job desde la terminal (o desde la UI en *Jobs & Pipelines*):**
   ```bash
   databricks bundle run tp7_iris_medallion_pipeline -t prod --profile mi-perfil
   ```
