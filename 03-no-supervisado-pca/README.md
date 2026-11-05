# Módulo 3 · Reducción de dimensionalidad, métricas y aprendizaje no supervisado

**Profesora:** Rosario Sánchez Pérez · **Julio 2026**

## Proyecto final · Reconocimiento de dígitos dibujados con el mouse

[`proyecto-final/reconocimiento_digitos_pca_svm.ipynb`](proyecto-final/reconocimiento_digitos_pca_svm.ipynb)

Sistema completo: MNIST → normalización → **PCA (784 → 50 componentes)** → **SVM**, comparado contra el SVM con todas las variables en exactitud y tiempo de cómputo. Una interfaz en `tkinter` preprocesa el trazo (recorte, escalado y centrado por centro de masa, como en MNIST) y lo reconoce en tiempo real.

- Exactitud cercana al **97 %** en prueba con una fracción del tiempo de entrenamiento.

<p align="center">
<img src="../assets/m3_pca_componentes_digitos.png" width="560" alt="Componentes principales">
<img src="../assets/m3_matriz_confusion_digitos.png" width="300" alt="Matriz de confusión">
</p>

## Notebooks de clase y tareas

| # | Notebook | Tema |
|:-:|---|---|
| 01 | [PCA paso a paso](01_pca_fundamentos.ipynb) | Covarianza, valores y vectores propios a mano y comparación con scikit-learn |
| 02 | [PCA en Iris](02_pca_iris.ipynb) | 2 componentes conservan ~96 % de la varianza; fronteras sobre la PC1 |
| 03 | [PCA y clasificación de cáncer de mama](03_pca_clasificacion_cancer_mama.ipynb) | SVM, regresión logística y XGBoost calibrados por sensibilidad |
| 04 | [Accuracy vs. recall](04_accuracy_vs_recall.ipynb) | Cuándo usar cada métrica: fraude vs. personalidad |
| 05 | [SVM + PCA](05_svm_pca_cancer_mama.ipynb) | Kernels RBF y polinomial, validación anidada |
| 06 | [Regresión logística + PCA](06_regresion_logistica_pca_cancer_mama.ipynb) | Modelo interpretable calibrado por recall |
| 07 | [XGBoost + PCA](07_xgboost_pca_cancer_mama.ipynb) | ¿Le sirve PCA a un modelo de árboles? |
| 08 | [Clustering en Iris](08_clustering_iris.ipynb) | K-means (método del codo) y jerárquico; silueta |
| 09 | [K-means para fraude](09_kmeans_fraude.ipynb) | Muestreo balanceado y comparación con la clase real |
| 10 | [Clustering jerárquico para fraude](10_clustering_jerarquico_fraude.ipynb) | Dendrogramas con cuatro métodos de enlace |

<p align="center"><img src="../assets/m3_pca_cancer_mama.png" width="480" alt="PCA cáncer de mama"></p>

## Exposición · Estimación de parámetros

| Notebook | Descripción |
|---|---|
| [`exposicion/estimacion_parametros.ipynb`](exposicion/estimacion_parametros.ipynb) | Población y muestra, insesgadez, consistencia, eficiencia y ECM (sesgo-varianza), explicados con la analogía del universo observable |
| [`exposicion/estimacion_parametros_riesgo_financiero.ipynb`](exposicion/estimacion_parametros_riesgo_financiero.ipynb) | Proyecto integrador: estimación de rendimiento y volatilidad de un activo (TLC, corrección de Bessel, momentos y máxima verosimilitud) para medir el riesgo de pérdida diaria |

## Datos

En [`datos/`](datos/): `breast-cancer.csv`, `personality_dataset.csv`. MNIST e Iris se descargan desde el código.

`creditcard.csv` (~150 MB) se descarga de [Kaggle: Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) y se coloca en `datos/`.
