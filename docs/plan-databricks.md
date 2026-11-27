# Plan de Mejora Técnica — TP7: Arquitectura Lakehouse (AWS S3 + Unity Catalog)

## 1. Objetivo
Migrar el pipeline actual del TP7 (basado en volúmenes internos y tablas *Managed*) hacia una arquitectura desacoplada sobre **Amazon S3**, gobernada con **Unity Catalog**, parametrizada con **Widgets** y automatizada mediante un **Lakeflow Job**.

* **Persistencia e interoperabilidad:** Los archivos físicos (`.parquet` y `_delta_log`) se almacenan en un bucket propio de AWS S3.
* **Resiliencia:** Al usar **External Tables** (`LOCATION`), un `DROP TABLE` elimina solo la definición en el catálogo y conserva los datos físicos en S3.
* **Buenas prácticas de ingesta:** Capa Bronze con tipado crudo (`STRING`) + columnas de auditoría, casteando a tipos reales recién en Silver.

---

## 2. Convención de Rutas y Widgets

* **Bucket S3:** `s3://tp7-iris-lakehouse-uncu/` *(ajustar sufijo si el nombre ya existe en AWS)*
* **Estructura de carpetas en S3:**
  * `s3://tp7-iris-lakehouse-uncu/{env}/landing/iris/` *(CSV crudo)*
  * `s3://tp7-iris-lakehouse-uncu/{env}/bronze/iris_bronze/`
  * `s3://tp7-iris-lakehouse-uncu/{env}/silver/iris_silver/`
  * `s3://tp7-iris-lakehouse-uncu/{env}/gold/{nombre_tabla_gold}/`
* **Widgets estándar al inicio de cada notebook:**
  * `env`: `dev` | `prod`
  * `catalog`: `tp7_databricks_spark`
  * `schema`: `iris_species_{usuario}` *(en dev)* o `iris_species` *(en prod)*

---

## 3. División del Trabajo y Backlog

Para evitar conflictos de merge en GitHub editando el mismo `.ipynb`, el flujo se divide en **3 notebooks modulares** conectados en un Job.

### Fase 1: Setup Cloud en Conjunto (20 min en llamada)
| ID | Tarea | Responsable | Entregable |
| :--- | :--- | :--- | :--- |
| **T-01** | **Bucket y Landing en S3** | Agustín | Crear el bucket en AWS S3 con carpetas `dev/` y `prod/` (`landing`, `bronze`, `silver`, `gold`) y subir `iris.csv` a `landing/iris/`. |
| **T-02** | **External Location** | Agustín | Vincular S3 con Databricks usando **Kickstarter** (CloudFormation) y validar con *Test Connection*. |
| **T-03** | **Esquemas de equipo** | Agustín | Crear los esquemas aislados de desarrollo (`iris_species_agustin`, `iris_species_franco`, `iris_species_fernando`) y dar permisos sobre el External Location. |

### Fase 2: Desarrollo en Paralelo (1 notebook por integrante)
| ID | Tarea | Responsable | Entregable |
| :--- | :--- | :--- | :--- |
| **T-04** | **`01_bronze.ipynb`** | Agustín | Configurar widgets base. Leer `iris.csv` directo desde S3 (`landing/iris/`) con `COPY INTO` hacia la tabla externa `iris_bronze` (todas las columnas origen como `STRING` + `ingest_timestamp` e `ingest_date`). |
| **T-05** | **`02_silver.ipynb`** | Franco | Crear la tabla externa `iris_silver` (`LOCATION` en S3), castear medidas a `DOUBLE`, filtrar nulos/duplicados y mantener las columnas calculadas. |
| **T-06** | **`03_gold_y_viz.ipynb`** | Fernando | Convertir las 3 tablas Gold a **External Tables** con `LOCATION` en S3 y adaptar las celdas de visualización para consumir desde ahí. |

### Fase 3: Orquestación, Auditoría y Cierre
| ID | Tarea | Responsable | Entregable |
| :--- | :--- | :--- | :--- |
| **T-07** | **Lakeflow Job (Workflow)** | Franco | Crear un Job en Databricks que encadene `01_bronze` → `02_silver` → `03_gold_y_viz` pasando los parámetros de los widgets y configurando reintentos. |
| **T-08** | **Auditoría y documentación** | Fernando | Verificar con `DESCRIBE EXTENDED` que todas las tablas reporten `Type: EXTERNAL`, comprobar los `.parquet` en S3 y actualizar las conclusiones del TP. |

---

## 4. Criterios de Aceptación
1. **Sin rutas fijas:** Todo el pipeline corre cambiando únicamente los valores de los widgets (`env`, `catalog`, `schema`).
2. **Tablas Externas verificables:** `DESCRIBE EXTENDED` muestra `Type: EXTERNAL` en Bronze, Silver y Gold, y los archivos son visibles en la consola de AWS S3.
3. **Ejecución automatizada e idempotente:** Correr el Job completo dos veces seguidas en `prod` no duplica registros ni genera errores.