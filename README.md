# Modelo Predictivo de Riesgo Coronario

## Descripción

Este proyecto desarrolla un modelo de Machine Learning orientado a la predicción de riesgo coronario utilizando técnicas de ensamble basadas en boosting. Se evaluaron múltiples algoritmos y se seleccionó como solución final un modelo AdaBoost optimizado, el cual demostró un desempeño sólido en términos de capacidad de discriminación y generalización.

---

## Objetivo

Construir y evaluar modelos predictivos capaces de identificar pacientes con riesgo de enfermedad coronaria, utilizando variables clínicas y demográficas.

---

## Dataset

El análisis se realizó a partir de datasets clínicos previamente procesados, integrando información de distintas fuentes geográficas.

---

## Stack Tecnológico

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-black?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Seaborn](https://img.shields.io/badge/Seaborn-blue?style=for-the-badge)

---

## Modelos Evaluados

- AdaBoost Classifier  
- Gradient Boosting Classifier  
- XGBoost Classifier  

---

## Modelo Seleccionado

El modelo final corresponde a:

- Algoritmo: AdaBoost Classifier (Optimizado)
- AUC-ROC: 0.913
- Hiperparámetros:
  - n_estimators: 32
  - learning_rate: 0.821

---

## Curva ROC

![Curva ROC](./imgs/rocauc.png)

El modelo presenta una alta capacidad de discriminación, manteniendo un buen equilibrio entre sensibilidad y tasa de falsos positivos.

---

## Importancia de Variables

![Feature Importance](./imgs/importance.png)

### Análisis

- thalach es el predictor más relevante, capturando la respuesta fisiológica del paciente.
- country_switzerland y cp_4.0 aportan información relevante en la segmentación del riesgo.
- Variables como fbs presentan menor contribución en el modelo final.

---

## Conclusiones

El modelo AdaBoost optimizado logra un desempeño robusto en la detección de riesgo coronario. La combinación de variables fisiológicas y categóricas permite capturar patrones relevantes sin necesidad de modelos excesivamente complejos.

---

## Estructura del Proyecto

```
proyecto/
│
├── data/
├── imgs/
│   ├── importance.png
│   └── rocauc.png
├── notebooks/
└── README.md
```

---

## Autor

Ignacio Robles  
G-115 Data Science
