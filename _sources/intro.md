# **Clasificación de Enfermedades Cardíacas con Modelos Bayesianos**

Este proyecto aplica **modelos de clasificación basados en probabilidad bayesiana** 
para predecir la **presencia o ausencia de enfermedad cardíaca** en pacientes, 
utilizando el dataset de UCI *Heart Disease*.

## **Objetivo general**
1. Construir un pipeline de preprocesamiento y clasificación usando `GaussianNB`.
2. Evaluar el desempeño del modelo con métricas estándar y visualizaciones.
3. Analizar el impacto de las variables desde la perspectiva probabilística.

## **Contexto aplicado**
Los sistemas de salud requieren **modelos interpretables** que apoyen 
el diagnóstico temprano de enfermedades. Los clasificadores bayesianos 
son una herramienta adecuada por su **rapidez, simplicidad e interpretabilidad**.

## **Dataset sugerido**
- Fuente: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)  
- Registros: 303 pacientes  
- Variables principales:
  - Demográficas: edad, sexo  
  - Clínicas: presión arterial, colesterol, frecuencia cardíaca máxima  
  - Síntomas: dolor torácico, angina inducida por ejercicio, azúcar en sangre  
  - Diagnóstico: `target` (1 = enfermedad presente, 0 = ausente)

## **Diseño del notebook**
1. Carga y análisis exploratorio del dataset  
2. Preprocesamiento y codificación  
3. Definición del pipeline con `GaussianNB`  
4. Evaluación de resultados y visualizaciones  
5. Reflexión crítica y conclusiones
