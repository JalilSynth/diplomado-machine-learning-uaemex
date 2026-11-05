# Módulo 2 · Aprendizaje supervisado

Doce actividades prácticas con modelos clásicos de regresión y clasificación. Todas usan *pipelines* de scikit-learn (imputación, codificación, escalamiento), calibración con `GridSearchCV` y **validación cruzada anidada**.

El compendio completo con resultados está en [`reportes/Modulo2_Compendio.pdf`](reportes/Modulo2_Compendio.pdf).

> Los notebooks 05 y 11 (fraude con ~284 mil transacciones) se publican sin salidas porque su ejecución es larga; sus resultados están en el compendio PDF.

| # | Notebook | Modelo | Problema |
|:-:|---|---|---|
| 01 | [Árbol de clasificación](01_arbol_clasificacion_personalidad.ipynb) | Decision Tree | Introvertido vs. extrovertido; sobreajuste y regularización |
| 02 | [Árbol de regresión](02_arbol_regresion_rendimiento_vehiculo.ipynb) | Decision Tree | Rendimiento de vehículos (mpg) |
| 03 | [Random Forest (regresión)](03_random_forest_regresion_vehiculo.ipynb) | Random Forest | Rendimiento de vehículos con ingeniería de variables |
| 04 | [Random Forest (clasificación)](04_random_forest_impago_financiero.ipynb) | Random Forest | Impago financiero desbalanceado, optimizando F1; error OOB |
| 05 | [AdaBoost + SMOTE-Tomek](05_adaboost_fraude.ipynb) | AdaBoost | Fraude con tarjeta de crédito (0.17 % de fraudes) |
| 06 | [Regresión lineal](06_regresion_lineal_gastos_medicos.ipynb) | OLS | Gastos médicos y selección de variables |
| 07 | [Regresión lineal y multicolinealidad](07_regresion_lineal_vehiculo_multicolinealidad.ipynb) | OLS | Efecto de una variable redundante en los coeficientes |
| 08 | [KNN ponderado (clasificación)](08_knn_ponderado_personalidad.ipynb) | KNN | Personalidad, con datos faltantes en predicción |
| 09 | [KNN ponderado (regresión)](09_knn_ponderado_regresion_vehiculo.ipynb) | KNN | Comparación de escaladores y kernel de ponderación propio |
| 10 | [AdaBoost con SMOTE-Tomek](10_adaboost_smote_tomek_impago.ipynb) | AdaBoost | Impago: SMOTE-Tomek vs. *oversampling* simple |
| 11 | [AdaBoost: EDA y comparación](11_adaboost_eda_fraude.ipynb) | AdaBoost | Fraude: estimadores base y persistencia con `joblib` |
| 12 | [SVM kernel polinomial](12_svm_polinomial_personalidad.ipynb) | SVM | Personalidad, grados 1 a 5 |

## Hallazgos

- **Fraude e impago:** con clases desbalanceadas la exactitud engaña; se optimiza recall/F1 y el remuestreo se aplica *dentro* del pipeline para no filtrar información a la validación.
- **Multicolinealidad:** quitar una variable redundante devuelve a los coeficientes su signo esperado sin cambiar el MAE.
- **Gastos médicos:** ser fumador es, por mucho, el predictor más fuerte.

## Datos

En [`datos/`](datos/): `auto-mpg.csv`, `default_fin.csv`, `insurance.csv`, `personality_dataset.csv`.

`creditcard.csv` (~100 MB) excede el límite de GitHub. Descárgalo de [Kaggle: Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) y colócalo en `datos/`.
