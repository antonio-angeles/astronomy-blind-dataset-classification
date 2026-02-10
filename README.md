# Clasificación de Objetos de Interés Astronómico (Exoplanetas)

Este repositorio contiene el desarrollo del proyecto final para la materia **Temas Selectos de Física Computacional III: Introducción a la ciencia de datos** (Semestre 2026-1) de la Facultad de Ciencias, UNAM.

## Descripción del Proyecto
El objetivo principal es la clasificación binaria de un conjunto de datos astronómicos (73,656 registros, 16 variables) para la identificación de exoplanetas. El dataset `p3.csv` fue proporcionado por el profesor y se presentó originalmente como un conjunto de datos desconocido, requiriendo un análisis exploratorio profundo para determinar su naturaleza y procesar sus irregularidades.

## Estructura del repositorio
* `proyecto_final.ipynb`: Notebook principal.
* `scrpit_para_limpiar_datos.ipynb`: Script diseñado para la limpieza de datos de entrada y ejecución de inferencias. Este archivo utiliza los modelos guardados en formato `.pkl`.
* `scaler.pkl`: Escalador utilizado en el preprocesamiento.
* `Proyecto Presentación (1).pdf`: Presentación del proyecto.

*(Nota: Los archivos .pkl de los modelos finales no se encuentran en el repositorio debido a restricciones de tamaño en la plataforma).*

## Metodología
1. **Preprocesamiento:** Limpieza de valores duplicados, eliminación de variables constantes (var15) y tratamiento de valores atípicos (-9999, 1000000) mediante imputación por media para evitar el sesgo en los modelos.
2. **Análisis de Dimensionalidad:** Implementación de PCA (Análisis de Componentes Principales), donde se determinó que el 97.21% de la varianza se explica con los primeros 9 componentes.
3. **Modelado:** Entrenamiento comparativo de Random Forest, Gradient Boosting y Redes Neuronales (MLP y Keras Sequential).

## Resultados
El modelo con mejor desempeño fue el **Random Forest Classifier**, logrando una precisión y recall del 97% en el conjunto de prueba. Se determinó que la variable 8 es el factor con mayor importancia relativa para la clasificación.

## Integrantes
* Angeles Guerrero Jose Antonio
* Martinez Vanegas Guillermo Adrian
* Valdes Acevedo Diego Edmundo