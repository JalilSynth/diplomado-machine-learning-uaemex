# Módulo 4 · Machine Learning con PySpark

**Profesor:** Miguel Ángel López Díaz · **Agosto 2026**

Compendio de 11 tareas en un solo notebook: [`compendio_pyspark.ipynb`](compendio_pyspark.ipynb).

| # | Tarea | Contenido |
|:-:|---|---|
| 1 | Manipulación de DataFrames | Ventas de e-commerce: renombrado, variables derivadas, agregaciones por departamento y mes |
| 2 | Funciones de cadena y de ventana | Películas: `ntile()`, rankings, visualización |
| 3 | Transformers, Estimators y Pipelines | Flujo completo con `pyspark.ml.Pipeline` |
| 4 | Árbol de clasificación | Dataset *Affairs*, calibración con 10 folds (exactitud y F1), importancia de variables |
| 5 | Gradient Boosting Trees | Dataset *Affairs* |
| 6 | Regresión lineal | Precios de vivienda y regresión sobre *Affairs* |
| 7 | Regularización Ridge | Precios de vivienda |
| 8 | Regularización Lasso | Precios de vivienda y selección de variables |
| 9 | Gastos médicos anuales | Comparación de flujos de preprocesamiento por MAE |
| 10 | Precio de vehículos | Regresión |
| 11 | PCA + árbol de clasificación | Cáncer de mama |

Los modelos ajustados se guardan con `model.write().overwrite().save(...)` para reutilizarlos sin reentrenar.

<p align="center"><img src="../assets/m4_spark_top_idiomas.png" width="560" alt="Top 10 idiomas"></p>

## Requisitos

PySpark 4.x y **Java 17**.

## Datos

En [`datos/`](datos/): `Affairs.csv`, `automobile_price.csv`, `breast-cancer.csv`, `ecommerce_dataset.csv`, `insurance.csv`.

`movie_data.csv` (~29 MB) y `viviendas_lim.csv` (~56 MB) son materiales del curso que no se incluyen por tamaño. Para ejecutar las tareas 2, 6, 7 y 8, colócalos en `datos/`.
