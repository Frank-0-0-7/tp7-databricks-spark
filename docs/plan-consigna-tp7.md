# Plan de Tareas — TP7 al 100% de la Consigna

Objetivo: completar únicamente las tareas necesarias sobre el notebook del TP7 para cumplir el 100% de las 6 etapas de `docs/TRABAJO PRÁCTICO 7.pdf`, sin agregar arquitectura fuera de alcance.

> **Regla de versionado (Git):** trabajar exclusivamente en la rama `entrega-base-tp7` y realizar **micro commits en cada tarea completada**, siguiendo el estándar **Conventional Commits** (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`) con el detalle en **español**.

---

## Fase 1 — Portabilidad del Entorno y Datos (Etapas 1 y 2)
- [x] **Alinear la carga del CSV con Unity Catalog Volume:** el archivo `iris.csv` ya existe en el workspace en `/Volumes/tp7_databricks_spark/iris_species/raw_data/iris.csv`. Mantener la lectura directa desde ese volumen de Unity Catalog como fuente principal; usar `../data/iris.csv` solo como *fallback* si el archivo aún no existe en el volumen (con `os.path.exists("../data/iris.csv")` y mensaje claro en caso de ausencia).
- [x] **Incluir copia local de `data/iris.csv` en el repositorio:** actualmente `data/` solo tiene `.gitkeep`; agregar `data/iris.csv` (mismo archivo que el volumen) para que el proyecto y el `.rar` sean reproducibles en el workspace del docente.
- [x] **Hacer portable la configuración de Unity Catalog:** anteponer `CREATE CATALOG IF NOT EXISTS tp7_databricks_spark` y `CREATE SCHEMA IF NOT EXISTS iris_species` (con comentario aclaratorio por si el workspace del docente restringe creación de catálogos).
- [x] **Ampliar la exploración inicial con Spark SQL en Bronze:** agregar una consulta sobre `iris_bronze` que muestre conteo total, conteo por `species`, cantidad de nulos por columna y detección de duplicados exactos antes de pasar a Silver.

## Fase 2 — Transformaciones, JOIN y Validación Delta Lake (Etapas 3 y 4)
- [x] **Completar limpieza de nulos en Silver:** agregar `AND species IS NOT NULL` en el `WHERE` de `iris_silver`.
- [x] **Agregar un `JOIN` simple en Gold:** crear una tabla o consulta de resumen en Gold que una `iris_species_metrics_gold` con `iris_thresholds_gold` mediante `INNER JOIN ... ON m.species = t.species`.
- [x] **Explicitar sección de Delta Lake (Etapa 4):** agregar encabezado Markdown para la verificación Delta y separar `DESCRIBE DETAIL iris_silver;` y `DESCRIBE HISTORY iris_silver;` en **dos celdas `%sql` independientes** para que ambas salidas queden visibles.
- [x] **Validar integridad leyendo desde Delta Lake:** agregar una consulta que compare `COUNT(*)` de `iris_bronze` vs. `iris_silver` vs. `SUM(sample_count)` de `iris_species_metrics_gold`, y confirme `0` nulos y `0` duplicados en `iris_silver`.

## Fase 3 — Visualización, Comentarios y Conclusiones (Etapas 5 y 6)
- [x] **Asegurar orden consistente en los 3 gráficos:** aplicar `.orderBy("species")` antes de `.toPandas()` en los 3 gráficos, y ordenar las columnas del pivote del gráfico 3 en orden lógico (`pequeno (<2.5cm)`, `mediano (2.5-4.8cm)`, `grande (>4.8cm)`).
- [ ] **Completar y corregir comentarios del código:** agregar comentarios breves en las celdas de gráficos, corregir `-- Verificación de esquema` → `-- Verificación de datos` en los `SELECT *`, y corregir `# Load data incrementaly...` → español consistente.
- [ ] **Agregar sección de Conclusiones generales:** incluir un cierre breve sintetizando el proceso ETL seguido y los resultados principales antes de *"Posibles mejoras y consultas para feedback"*.
- [ ] **Limpieza final del notebook:** eliminar la celda vacía al final y renombrar el archivo/metadata `Resolucion - Agus` a un nombre grupal (ej. `tp7_databricks_spark.ipynb`).

## Fase 4 — Ejecución en Databricks, Tests y Empaquetado Final (Etapa 6)

> **Regla de rama y ejecución (IDE + Databricks Web):** Todas las modificaciones del proyecto, pruebas y el `Run all` deben ejecutarse **exclusivamente en la rama `entrega-base-tp7`** (tanto en el repositorio local del IDE como en el Git Folder vinculado en Databricks Web), utilizando el **plugin activo de Databricks** conectado a este mismo repositorio.

- [ ] **Verificar rama y subir cambios a `entrega-base-tp7`:** confirmar que el IDE está en `entrega-base-tp7` (sin tocar `main` ni otras ramas), commitear las modificaciones del proyecto y hacer push a `origin/entrega-base-tp7`.
- [ ] **Sincronizar el Git Folder en Databricks Web en `entrega-base-tp7`:** mediante el plugin activo de Databricks (CLI / MCP), verificar que el repo existente en `/Repos/chirinofranco59@gmail.com/tp7-databricks-spark` siga en la rama `entrega-base-tp7` y hacer pull de los últimos cambios.
- [ ] **Ejecutar `Run all` y tests en Databricks conectado:** correr el notebook completo (`Run all`) y las validaciones de integridad directamente en el workspace de Databricks sobre la rama `entrega-base-tp7` usando el plugin de Databricks, verificando que todas las celdas, tablas, `DESCRIBE DETAIL`, `DESCRIBE HISTORY` y los 3 gráficos se ejecuten sin errores.
- [ ] **Exportar el `.ipynb` con todas las salidas guardadas:** descargar/exportar el notebook ejecutado desde Databricks verificando que `outputs` contenga las tablas y los 3 gráficos renderizados.
- [ ] **Armar la entrega final:** empaquetar manteniendo la estructura `notebooks/<notebook>.ipynb` y `data/iris.csv` (y dejar la rama `entrega-base-tp7` actualizada).
