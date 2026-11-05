# Módulo 1 · Fundamentos de Machine Learning con KNN

**Profesor:** Miguel Ángel López-Díaz · **Entrega:** abril 2026

Laboratorio completo de *k* vecinos más cercanos aplicado a un problema de regresión y otro de clasificación, con énfasis en el preprocesamiento, el compromiso sesgo-varianza y la validación cruzada anidada.

| Archivo | Descripción |
|---|---|
| [`lab1_knn.ipynb`](lab1_knn.ipynb) | Notebook con código, gráficas e interpretación |
| [`reportes/lab1_knn.pdf`](reportes/lab1_knn.pdf) | Versión en PDF del laboratorio |
| [`reportes/enunciado_laboratorio_1.pdf`](reportes/enunciado_laboratorio_1.pdf) | Enunciado original |
| [`figuras/`](figuras/) | Figuras exportadas |

## Ejercicio 1 · Regresión: gasto médico anual (`insurance.csv`)

EDA de la variable objetivo (asimétrica y multimodal), *one-hot encoding*, estandarización, búsqueda de *k* con validación cruzada de 10 folds y evaluación final.

- **Modelo final:** KNN con *k* = 5 → **R² = 0.80**, MAE = $3,494, RMSE = $5,519 en prueba.
- Ser fumador es el predictor dominante; los errores grandes se concentran en fumadores con IMC alto.
- La CV anidada (RMSE $5,581) confirma la estimación de la CV simple ($5,530): el *k* óptimo es robusto.

<p align="center"><img src="figuras/fig3_error_vs_k.png" width="650" alt="Error en función de k"></p>

## Ejercicio 2 · Clasificación: diagnóstico de diabetes (`diabetes.csv`)

Clasificación en tres clases (Normal, Chemical, Overt) a partir de `glucose`, `insulin` y `sspg`.

- **Exactitud en prueba: 89.7 %** (línea base trivial: 52.6 %). La clase *Overt* se clasifica perfectamente; los errores son confusiones Normal ↔ Chemical.
- Discusión de por qué la CV anidada puede dar estimaciones mayores que la simple en conjuntos pequeños, y predicciones sobre pacientes nuevos.

<p align="center"><img src="figuras/fig11_confusion_matrix_final.png" width="450" alt="Matriz de confusión"></p>

## Datos

`insurance.csv` y `diabetes.csv` están en [`datos/`](datos/).
