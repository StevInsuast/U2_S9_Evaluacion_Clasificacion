# U2_S9 – Evaluación y optimización de modelos de clasificación

## Descripción del proyecto

Este proyecto tiene como objetivo aplicar y comparar herramientas de evaluación y optimización de modelos de clasificación mediante Python y Scikit-learn.

Se utiliza el conjunto de datos `breast_cancer` para entrenar un modelo de Regresión Logística y analizar su rendimiento mediante diferentes métricas.

## Contenido

El notebook incluye las siguientes actividades:

1. Importación de las bibliotecas necesarias.
2. Carga y exploración del conjunto de datos `breast_cancer`.
3. Entrenamiento de un modelo de Regresión Logística.
4. Evaluación mediante matriz de confusión.
5. Cálculo de Precision, Recall, F1-Score y AUC-ROC.
6. Validación cruzada con K-Fold de 5 y 10 particiones.
7. Optimización de hiperparámetros con GridSearchCV y RandomizedSearchCV.
8. Ajuste del umbral de decisión y comparación de resultados.
9. Análisis de los resultados obtenidos.

## Tecnologías utilizadas

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Cómo ejecutar el proyecto

1. Descargar el archivo `.ipynb` del repositorio.
2. Abrir [Google Colab](https://colab.research.google.com/).
3. Seleccionar **Archivo → Subir notebook**.
4. Cargar el archivo descargado.
5. Ejecutar las celdas en orden.

## Dataset

Se utiliza el conjunto de datos `breast_cancer`, incluido en `sklearn.datasets`.

Para esta práctica se considera la clase maligna como positiva, con el objetivo de analizar la capacidad del modelo para identificar casos malignos.

## Autoría

Proyecto académico correspondiente a la actividad U2_S9 de la asignatura Aprendizaje Automático.


### Declaración de uso de inteligencia artificial

Se utilizó ChatGPT como herramienta de apoyo para comprender algunos conceptos relacionados con la actividad y mejorar la redacción de ciertos textos. Su uso en el desarrollo del código fue mínimo y se limitó a consultas puntuales. El desarrollo y la revisión del trabajo fueron realizados por el estudiante.
