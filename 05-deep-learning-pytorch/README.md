# Módulo 5 · Deep Learning con PyTorch

**Profesor:** Miguel Ángel López Díaz · **Septiembre 2026**

Ocho tareas que van de redes densas a CNN, *transfer learning* y redes recurrentes. Las comparaciones se repiten con varias semillas y se reportan media y dispersión, para no confundir azar con mejoras reales.

| Tarea | Tema | Resultado principal |
|:-:|---|---|
| [T1](T1_escalamiento_red_regresion.ipynb) | Escalamiento de atributos en una red de regresión (gastos médicos) | `StandardScaler` supera a `MinMaxScaler` en MAE, RMSE y R² en 5 de 5 semillas; buena parte de la ventaja es velocidad de convergencia |
| [T2](T2_red_neuronal_personalidad.ipynb) | Red neuronal para clasificar personalidad | Paro anticipado + dropout + *weight decay*: **93.1 %** de exactitud, F1 0.921, AUC 0.955. El techo lo fija el 7.5 % de etiquetas contradictorias |
| [T3](T3_cnn_fashionmnist_food101.ipynb) | Red densa vs. CNN (FashionMNIST, Food101) | CNN **92.0 %** vs. densa 89.4 % con 40 % menos parámetros; Food101 desde cero **67.8 %** (89.1 % top-5) |
| [T4](T4_transfer_learning_resnet18_cifar10.ipynb) | *Transfer learning* con ResNet18 en CIFAR-10 | 100 épocas no mejoran a 15 (86.7 % vs. 86.9 %); la mejor época por validación da **87.2 %** |
| [T5](T5_transfer_learning_flowers102.ipynb) | *Transfer learning* en Flowers102 | 83.0 % → 85.2 % con aumento de datos → **88.7 %** reajustando el último bloque |
| [T6](T6_pronostico_acciones_red_densa.ipynb) | Pronóstico a un paso (KO, AAPL, JPM) | Una red más profunda reduce el RMSE 33–45 %, pero ninguna supera al pronóstico ingenuo |
| [T7](T7_pronostico_5_pasos_acciones_mx.ipynb) | Pronóstico a cinco pasos (CEMEX, Walmex) | La validación elige 10 rezagos; riesgo de cambio de régimen en Walmex |
| [T8](T8_rnn_lstm_pronostico.ipynb) | RNN y LSTM (Alphabet, NVIDIA) | Demostración de por qué `tanh` acota la salida y la red no puede seguir precios fuera del rango de entrenamiento |

<p align="center">
<img src="../assets/m5_densa_vs_cnn.png" width="700" alt="Densa vs CNN"><br>
<img src="../assets/m5_flowers102_predicciones.png" width="700" alt="Flowers102">
</p>

## Lecciones en series de tiempo

Las tareas 6 a 8 adoptan una postura crítica: siempre se compara contra el modelo ingenuo ("mañana cierra igual que hoy"). Que una red tenga un error pequeño en dólares no significa que aporte información, y las tres tareas muestran por qué.

## Datos

- [`datos/series/`](datos/series/): precios históricos (descargados con `yfinance`) de AAPL, GOOGL, JPM, KO, NVDA, CEMEXCPO.MX y WALMEX.MX.
- `datos/insurance.csv` y `datos/personality_dataset.csv`.
- FashionMNIST, CIFAR-10, Food101 y Flowers102 se descargan automáticamente con `torchvision` a `datos/` (no se versionan).

Se recomienda GPU para T3–T5.
