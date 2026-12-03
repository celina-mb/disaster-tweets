# Tweets para respuesta de desastres
Repositorio que aloja el proyecto de Disaster Tweets que usa MLP para predecir si un tweet habla sobre un desastre o no.
<br>

**Equipo:**
- Alejandro Flores Martínez
- Arantza Reyes Arredondo
- Celina Medina Bucio

## Para correrlo
Baja los datos de la competencia de Kaggle (*Natural Language Processing with Disaster Tweets*):
- train.csv
- sample_submission.csv

## Cómo correrlo en Google Colab
1. Sube el archivo de código .ipynb a Google Colab.
2. Cambia el entorno de ejecución a GPU T4, si no la parte de GPT-2 tarda mucho.
3. Una vez conectado el runtime sube los csvs con el mismo nombre.
4. Ahora sí se puede ejecutar toooodo.

## Qué hace el notebook
- Limpieza: Se quitaron links, menciones, hashtags y se revisó la longitud de tweets.
- Split: 70% train / 30% test estratificado para que no se desbalanceen las clases.
- Modelos que probamos:
  1. Naive Bayes Multinomial: como baseline, sin parámetros actualizables.
  2. MLP en Keras: Red neuronal simple con Embedding 64, GlobalAveragePooling, ReLU y Dropout de 0.3.
  3. GPT-2 + MLP (PyTorch): Usando gpt2 preentrenado, se obtuvieron embebimientos para pasarlos a un MLP con Adam y Early stopping.

## Resultados
Los resultados del F1 test se muestran en el código
