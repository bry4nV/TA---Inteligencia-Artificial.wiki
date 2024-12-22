# Detección de enfermedades cardíacas con Machine Learning

## Métricas utilizadas

* Accuracy: Proporción de predicciones correctas sobre el total de predicciones.\n
  𝐴𝑐𝑐𝑢𝑟𝑎𝑐𝑦= (𝑇𝑃+𝑇𝑁)/(𝑇𝑃+𝑇𝑁+𝐹𝑃+𝐹𝑁)
  * TP: Verdaderos positivos (casos correctamente identificados como positivos)
  * TN: Verdaderos negativos (casos correctamente identificados como negativos)
  * FP: Falsos positivos (casos incorrectamente identificados como positivos)
  * FN: Falsos negativos (casos incorrectamente identificados como negativos)
* Precision: Proporción de predicciones positivas correctas sobre todas las predicciones positivas. 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛=𝑇𝑃𝑇𝑃+𝐹𝑃
* Recall: Proporción de casos positivos correctamente identificados sobre el total de casos positivos reales.
𝑅𝑒𝑐𝑎𝑙𝑙=𝑇𝑃𝑇𝑃+𝐹𝑁
* F1-Score: La media armónica de precisión y recall, útil cuando existe un desbalance entre clases.
𝐹1=2 × 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛×𝑅𝑒𝑐𝑎𝑙𝑙𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛+𝑅𝑒𝑐𝑎𝑙𝑙