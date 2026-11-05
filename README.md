<div align="center">

# Diplomado Superior en Machine Learning

**Universidad Autónoma del Estado de México · Facultad de Ciencias**

*Portafolio de trabajos de Jalil Muñoz Robles: del KNN a las redes recurrentes, pasando por ensambles, PCA, clustering y Spark.*

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189AB4)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

**[🌐 Ver los reportes en línea](https://jalilsynth.github.io/diplomado-machine-learning-uaemex/)**

</div>

---

## Contenido

| Módulo | Tema | Trabajos | Herramientas |
|:---:|---|:---:|---|
| [**01**](01-fundamentos-knn/) | Fundamentos de ML: regresión y clasificación con KNN, validación cruzada anidada | 1 laboratorio | scikit-learn, seaborn |
| [**02**](02-aprendizaje-supervisado/) | Aprendizaje supervisado: árboles, Random Forest, AdaBoost, SVM, regresión lineal, datos desbalanceados | 12 notebooks | scikit-learn, imbalanced-learn |
| [**03**](03-no-supervisado-pca/) | PCA, métricas (accuracy vs. recall), clustering K-means y jerárquico, estimación de parámetros | 10 notebooks + proyecto final + exposición | scikit-learn, XGBoost, SciPy |
| [**04**](04-pyspark/) | Machine Learning distribuido con Spark: DataFrames, pipelines, GBT, Ridge/Lasso, PCA | 11 tareas | PySpark (`pyspark.ml`) |
| [**05**](05-deep-learning-pytorch/) | Deep Learning: redes densas, CNN, transfer learning (ResNet18), series de tiempo con RNN/LSTM | 8 tareas | PyTorch, torchvision |

---

## Proyectos destacados

<table>
<tr>
<td width="50%" valign="top">

### Reconocimiento de dígitos dibujados con el mouse
**PCA + SVM · Módulo 3 (proyecto final)**

Comprime cada imagen MNIST de 784 a 50 componentes y la clasifica con un SVM, con **~97 % de exactitud** en prueba y mucho menos tiempo de entrenamiento. Incluye una interfaz en `tkinter` para dibujar un dígito y reconocerlo en tiempo real.

[Ver notebook](03-no-supervisado-pca/proyecto-final/reconocimiento_digitos_pca_svm.ipynb)

</td>
<td width="50%"><img src="assets/m3_pca_componentes_digitos.png" alt="Componentes principales de MNIST"></td>
</tr>
<tr>
<td width="50%" valign="top">

### Red densa contra red convolucional
**PyTorch · Módulo 5**

En FashionMNIST la CNN llega a **92.0 %** contra 89.4 % de la red densa, con 40 % menos parámetros. En Food101, una CNN entrenada desde cero alcanza **67.8 % (89.1 % top-5)** con aumento de datos en GPU, suavizado de etiquetas y programa de un ciclo.

[Ver notebook](05-deep-learning-pytorch/T3_cnn_fashionmnist_food101.ipynb)

</td>
<td width="50%"><img src="assets/m5_densa_vs_cnn.png" alt="Exactitud por categoría: red densa vs CNN"></td>
</tr>
<tr>
<td width="50%" valign="top">

### Transfer learning en Flowers102
**ResNet18 · Módulo 5**

Con solo 10 imágenes por especie, pasar de entrenar la capa final (83.0 %) a aumento de datos + reajuste del último bloque sube la exactitud a **88.7 %**. El estudio muestra que importan más los datos variados y las características adaptadas que el número de épocas.

[Ver notebook](05-deep-learning-pytorch/T5_transfer_learning_flowers102.ipynb)

</td>
<td width="50%"><img src="assets/m5_flowers102_predicciones.png" alt="Predicciones en Flowers102"></td>
</tr>
<tr>
<td width="50%" valign="top">

### RNN y LSTM para pronosticar acciones
**Series de tiempo · Módulo 5**

Análisis crítico: ni RNN ni LSTM superan al pronóstico ingenuo con la serie en niveles. Se demuestra la causa matemática (la `tanh` acota la salida y la red no puede seguir precios fuera del rango de entrenamiento) y se compara con redes densas con ReLU.

[Ver notebook](05-deep-learning-pytorch/T8_rnn_lstm_pronostico.ipynb)

</td>
<td width="50%"><img src="assets/m5_rnn_lstm_pronostico.png" alt="Pronóstico RNN/LSTM"></td>
</tr>
</table>

---

## Estructura del repositorio

```
.
├── 01-fundamentos-knn/          # Laboratorio 1: KNN para regresión y clasificación
├── 02-aprendizaje-supervisado/  # 12 notebooks + compendio en PDF
├── 03-no-supervisado-pca/       # PCA, clustering, proyecto final y exposición
├── 04-pyspark/                  # Compendio de 11 tareas con Spark ML
├── 05-deep-learning-pytorch/    # 8 tareas de Deep Learning
├── docs/                        # Reportes en HTML (sitio de GitHub Pages)
├── assets/                      # Imágenes del README
└── requirements.txt
```

Cada módulo tiene su propio `README.md` con la descripción de cada trabajo y sus resultados principales.

## Cómo ejecutar

```bash
git clone https://github.com/JalilSynth/diplomado-machine-learning-uaemex.git
cd diplomado-machine-learning-uaemex
python -m venv .venv && source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Los notebooks leen sus datos desde la carpeta `datos/` de cada módulo. Algunos conjuntos son demasiado grandes para GitHub y se descargan aparte (ver la sección **Datos** de cada módulo); los de imágenes (FashionMNIST, CIFAR-10, Food101, Flowers102, MNIST) se descargan automáticamente con `torchvision` o `scikit-learn`. El Módulo 4 requiere Java 17 para ejecutar Spark.

## Buenas prácticas aplicadas

- **Validación cruzada anidada** para estimar el error de generalización sin sesgo de selección de hiperparámetros.
- **Métricas acordes al problema:** recall/F1 en fraude, impago y diagnóstico; MAE/RMSE/R² en regresión; comparación contra un modelo ingenuo en series de tiempo.
- **Datos desbalanceados** con SMOTE-Tomek dentro del pipeline para evitar fuga de información.
- **Pipelines reproducibles** (`sklearn.pipeline`, `pyspark.ml.Pipeline`) con imputación, codificación y escalamiento.
- **Experimentos con varias semillas** en Deep Learning para separar efectos reales del azar de la inicialización.

---

<div align="center">

**Jalil Muñoz Robles** · Físico (UAEMex) · Data Scientist

Diplomado impartido por la Facultad de Ciencias de la UAEMex · 2026

</div>
