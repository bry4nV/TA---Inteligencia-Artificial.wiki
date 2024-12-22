# Detección de enfermedades cardíacas con Machine Learning

## Métricas utilizadas

* Accuracy: Proporción de predicciones correctas sobre el total de predicciones.
  * 𝐴𝑐𝑐𝑢𝑟𝑎𝑐𝑦 = (𝑇𝑃+𝑇𝑁)/(𝑇𝑃+𝑇𝑁+𝐹𝑃+𝐹𝑁)
* Precision: Proporción de predicciones positivas correctas sobre todas las predicciones positivas. 
  * 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛=𝑇𝑃/(𝑇𝑃+𝐹𝑃)
* Recall: Proporción de casos positivos correctamente identificados sobre el total de casos positivos reales. 
  * 𝑅𝑒𝑐𝑎𝑙𝑙=𝑇𝑃/(𝑇𝑃+𝐹𝑁)
* F1-Score: La media armónica de precisión y recall, útil cuando existe un desbalance entre clases. 
  * 𝐹1 = 2 × (𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛×𝑅𝑒𝑐𝑎𝑙𝑙)/(𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛+𝑅𝑒𝑐𝑎𝑙𝑙)

Donde:
* TP: Verdaderos positivos (casos correctamente identificados como positivos)
* TN: Verdaderos negativos (casos correctamente identificados como negativos)
* FP: Falsos positivos (casos incorrectamente identificados como positivos)
* FN: Falsos negativos (casos incorrectamente identificados como negativos)

## Descripción de los atributos

- Patient Identification Number (patientid): Número único de identificación de cada paciente.
- Age (age): Edad del paciente en años
- Gender (gender): Identificado binario (0 = femenino, 1 = masculino))
- Chest pain type (chestpain): Tipo de dolor torácico (0: angina típica, 1: angina atípica, 2: dolor no anginoso, 3: asintomático).
- Resting blood pressure (restingBP): Presión arterial en reposo medida en mm HG.
- Serum cholesterol (serumcholestrol): Nivel de colesterol sérico en mg/dl.
- Fasting blood sugar (fastingbloodsuga): Glucosa en ayunas (>120 mg/dl, 0 = falso, 1 = verdadero).
- Resting electrocardiogram results (restingrelectro): Resultado del electrocardiograma en reposo (0: normal, 1: anomalía ST-T, 2: hipertrofia ventricular)
- Maximum heart rate achieved (maxheartrate): Frecuencia cardíaca máxima alcanzada durante el ejercicio.
- Exercise induced angina (exerciseangina): Indicador binario de angina inducida por el ejercicio (0 = no, 1 = sí).
- Oldpeak = ST (oldpeak): Depresión del segmento ST
- Slope of the peak exercise ST segment (slope): Pendiente del segmento ST durante el ejercicio (1: inclinada hacia arriba, 2: plana, 3: inclinada hacia abajo).
- Number of major vessels (noofmajorvessels): Número de vasos principales coloreados por fluoroscopia que muestran anomalías (0-3).
- Classification (target): Variable de salida binaria (0 = ausencia de enfermedad cardíaca, 1 = presencia de enfermedad cardíaca).

## Algoritmos implementados

Algoritmos comunes:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree (Classifier)

Algoritmos ensamblados:
- Random Forest
- XG Boost
- AdaBoost
