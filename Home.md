<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 Wiki — Predicción de Burnout en Desarrolladores | ML Grupo 4</h1>
<p>Bienvenido a la documentación extendida del proyecto. Este Wiki complementa el README
con información detallada sobre decisiones metodológicas, el dataset, guías de
reproducibilidad y análisis de resultados de clasificación y regresión.</p>
<hr>
<h2>📋 Páginas del Wiki</h2>

Página | Descripción
-- | --
🏠 Home | Esta página — índice general
📊 Dataset | Variables, Feature Engineering, distribución de clases y limitaciones
🔬 Decisiones Metodológicas | Justificación técnica de cada decisión del pipeline
🚀 Guía de Reproducibilidad | Cómo ejecutar el proyecto desde cero en Colab o local
🔵 Análisis Clasificación | Resultados y análisis de los 4 modelos de clasificación
🔢 Análisis Regresión | Resultados y análisis de los 4 modelos de regresión
📊 Análisis General | Resultados consolidados, comparativa y conclusiones finales

</body></html><!--EndFragment-->
</body>
</html># 📚 Wiki — Predicción de Burnout en Desarrolladores | ML Grupo 4

Bienvenido a la documentación extendida del proyecto. Este Wiki complementa el README
con información detallada sobre decisiones metodológicas, el dataset, guías de
reproducibilidad y análisis de resultados de clasificación y regresión.

---

## 📋 Páginas del Wiki

| Página | Descripción |
|--------|-------------|
| [[🏠 Home](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Home)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Home) | Esta página — índice general |
| [[📊 Dataset](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Dataset)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Dataset) | Variables, Feature Engineering, distribución de clases y limitaciones |
| [[🔬 Decisiones Metodológicas](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Decisiones%E2%80%90Metodol%C3%B3gicas)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Decisiones%E2%80%90Metodol%C3%B3gicas) | Justificación técnica de cada decisión del pipeline |
| [[🚀 Guía de Reproducibilidad](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Gu%C3%ADa%E2%80%90de%E2%80%90Reproducibilidad)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Gu%C3%ADa%E2%80%90de%E2%80%90Reproducibilidad) | Cómo ejecutar el proyecto desde cero en Colab o local |
| [[🔵 Análisis Clasificación](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-Clasificaci%C3%B3n)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-Clasificaci%C3%B3n) | Resultados y análisis de los 4 modelos de clasificación |
| [[🔢 Análisis Regresión](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-Regresi%C3%B3n)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-Regresi%C3%B3n) | Resultados y análisis de los 4 modelos de regresión |
| [[📊 Análisis General](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-General)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-General) | Resultados consolidados, comparativa y conclusiones finales |

---

## 🧠 Resumen del proyecto

| Elemento | Detalle |
|----------|---------|
| **Problema** | Burnout en desarrolladores — clasificación + regresión |
| **Dataset** | 7,000 registros sintéticos × 12 variables |
| **Clasificación** | `burnout_level`: Low / Medium / High |
| **Regresión** | `stress_level`: escala continua 0–100 |
| **Modelos clasificación** | Reg. Logística, Árbol Decisión, Random Forest, Gradient Boosting |
| **Modelos regresión** | Ridge, Random Forest, Gradient Boosting, SVR |
| **Validación** | StratifiedKFold k=8 + RandomizedSearchCV (100 fits) |
| **Mejor clasificador** | Gradient Boosting (AUC-ROC = 1.0000) |
| **Mejor regresor** | Ridge Regression (R² ≈ 0.796) |

---

## 🗺️ Flujo del pipeline

```
Datos crudos (7,000 registros)
        │
        ▼
Preprocesamiento + EDA + Feature Engineering
        │
        ▼
Análisis de correlación con el target
        │
        ┌───────────────────────────────┐
        │                               │
        ▼                               ▼
CLASIFICACIÓN                      REGRESIÓN
burnout_level                      stress_level
4 modelos → CV → Tuning            4 modelos → Métricas → Curvas
🏆 Gradient Boosting               🏆 Ridge Regression
AUC-ROC = 1.0000                   R² ≈ 0.796
        │                               │
        └──────────────┬────────────────┘
                       ▼
            Resultados Consolidados
            + Pipeline Completo
            + Conclusiones Finales
```

---

## 📊 Resultados clave

### Clasificación

| Modelo | F1-Score | AUC-ROC | F1 CV (media) |
|--------|:--------:|:-------:|:-------------:|
| Regresión Logística | 0.9607 | 0.9906 | ~0.960 |
| Árbol de Decisión | 0.9942 | 0.9974 | ~0.990 |
| Random Forest | 0.9920 | 0.9982 | ~0.991 |
| **Gradient Boosting** | 0.9934 | **1.0000** | **~0.993** |

### Regresión

| Modelo | RMSE | R² |
|--------|:----:|:--:|
| **Ridge Regression** | 10.3887 | **0.7961** |
| Gradient Boosting Reg. | 10.7675 | 0.7810 |
| SVR | 11.0567 | 0.7691 |
| Random Forest Reg. | 11.3543 | 0.7565 |

> ⚠️ Métricas altas por naturaleza sintética del dataset.
> En datos reales: clasificación F1 **0.70–0.85**, regresión R² **0.50–0.70**.

---

## 🔗 Enlaces rápidos

- 📓 [[Ver Notebook con gráficos](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Prediccion_agotamiento_desarrollador_clasificacion_ML_S2.ipynb)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Prediccion_agotamiento_desarrollador_clasificacion_ML_S2.ipynb)
- ▶️ [[Ejecutar en Google Colab](https://colab.research.google.com/github/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Prediccion_agotamiento_desarrollador_clasificacion_ML_S2.ipynb)](https://colab.research.google.com/github/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Prediccion_agotamiento_desarrollador_clasificacion_ML_S2.ipynb)
- 📄 [[README del proyecto](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout)

---

## 👥 Autores

**Grupo 4 — Machine Learning | UEES**

| # | Nombre |
|---|--------|
| 1 | Eduardo Alejandro Ceballos Jijón |
| 2 | Guillermo Leónidas Granizo Veintimilla |
| 3 | José Farid Ulloa Manzur |
| 4 | Christian Xavier Valle Maridueña |