<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 Wiki — Predicción de Burnout en Desarrolladores | ML Grupo 4</h1>
<p>Bienvenido a la documentación extendida del proyecto. Este Wiki complementa el README
con información detallada sobre decisiones metodológicas, el dataset y guías de reproducibilidad.</p>
<hr>
<h2>📋 Páginas del Wiki</h2>

Página | Descripción
-- | --
🏠 Home | Esta página — índice general
📊 Dataset | Variables, Feature Engineering, distribución de clases y limitaciones
🔬 Decisiones Metodológicas | Justificación técnica de cada decisión del pipeline
🚀 Guía de Reproducibilidad | Cómo ejecutar el proyecto desde cero en Colab o local
📈 Análisis de Resultados | Interpretación de métricas, CV y selección del modelo final

</body></html><!--EndFragment-->
</body>
</html># 📚 Wiki — Predicción de Burnout en Desarrolladores | ML Grupo 4

Bienvenido a la documentación extendida del proyecto. Este Wiki complementa el README
con información detallada sobre decisiones metodológicas, el dataset y guías de reproducibilidad.

---

## 📋 Páginas del Wiki

| Página | Descripción |
|--------|-------------|
| [[🏠 Home](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Home)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Home) | Esta página — índice general |
| [[📊 Dataset](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Dataset)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Dataset) | Variables, Feature Engineering, distribución de clases y limitaciones |
| [[🔬 Decisiones Metodológicas](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Decisiones%E2%80%90Metodol%C3%B3gicas)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Decisiones%E2%80%90Metodol%C3%B3gicas) | Justificación técnica de cada decisión del pipeline |
| [[🚀 Guía de Reproducibilidad](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Gu%C3%ADa%E2%80%90de%E2%80%90Reproducibilidad)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Gu%C3%ADa%E2%80%90de%E2%80%90Reproducibilidad) | Cómo ejecutar el proyecto desde cero en Colab o local |
| [[📈 Análisis de Resultados](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis%E2%80%90de%E2%80%90Resultados)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis%E2%80%90de%E2%80%90Resultados) | Interpretación de métricas, CV y selección del modelo final |

---

## 🧠 Resumen del proyecto

| Elemento | Detalle |
|----------|---------|
| **Problema** | Clasificación multiclase de burnout (`Low` / `Medium` / `High`) |
| **Dataset** | 7,000 registros sintéticos × 12 variables |
| **Modelos evaluados** | Regresión Logística, Árbol de Decisión, Random Forest, Gradient Boosting |
| **Validación** | StratifiedKFold k=8 + RandomizedSearchCV (100 fits) |
| **Modelo seleccionado** | Gradient Boosting (AUC-ROC = 1.0000) |
| **Mejor F1-Score CV** | ~0.993 (Gradient Boosting, Std más baja) |

---

## 🗺️ Flujo del pipeline

```
Datos crudos (7,000 registros)
        │
        ▼
Limpieza del target (fix clase nan) + Imputación mediana
        │
        ▼
EDA — Distribuciones, correlaciones, outliers
        │
        ▼
Feature Engineering (8 variables nuevas)
        │
        ▼
Análisis de correlación con el target (umbral |corr| > 0.85)
        │
        ▼
Entrenamiento: LR → DT → RF → GB
        │
        ▼
Comparación: ROC comparativa, heatmap, barplot acumulado
        │
        ▼
Cross-Validation StratifiedKFold k=8
(tabla F1, gráfico por fold, boxplot estabilidad)
        │
        ▼
RandomizedSearchCV (20 iter × 5 folds = 100 fits)
        │
        ▼
Evaluación final en test set (una sola vez — sin leakage)
+ Análisis impacto max_depth en F1
        │
        ▼
Conclusiones — Gradient Boosting seleccionado
```

---

## 📊 Resultados clave

### Métricas en test set

| Modelo | F1-Score | AUC-ROC |
|--------|:--------:|:-------:|
| Regresión Logística | 0.9607 | 0.9906 |
| Árbol de Decisión | **0.9942** | 0.9974 |
| Random Forest | 0.9920 | 0.9982 |
| **Gradient Boosting** | 0.9934 | **1.0000** |

### Cross-Validation (k=8, F1 weighted)

| Modelo | Media F1 | Std F1 | Estabilidad |
|--------|:--------:|:------:|:-----------:|
| Regresión Logística | ~0.960 | Baja | ✅ Estable |
| Árbol de Decisión | ~0.990 | Media | ⚠️ Varianza moderada |
| Random Forest | ~0.991 | Baja | ✅ Muy estable |
| **Gradient Boosting** | **~0.993** | **Baja** | ✅ **Mejor balance** |

> ⚠️ Métricas altas por naturaleza sintética del dataset. En datos reales se esperarían entre **0.70 y 0.85**.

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