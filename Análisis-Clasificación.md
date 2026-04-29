# 🔵 Análisis de Resultados — Clasificación de `burnout_level`

## Objetivo

Predecir la categoría de burnout de un desarrollador (`Low`, `Medium`, `High`) a partir
de variables de estilo de vida y trabajo. Se evaluaron **4 modelos de clasificación**
con métricas estándar y validación cruzada.

---

## Modelos evaluados

| Modelo | Justificación de selección |
|--------|---------------------------|
| **Regresión Logística** | Baseline lineal — rápido e interpretable |
| **Árbol de Decisión** | Modelo no lineal interpretable con diagnóstico de overfitting |
| **Random Forest** | Ensemble bagging — reduce varianza del árbol individual |
| **Gradient Boosting** | Ensemble boosting — corrección secuencial de errores |

---

## Resultados en test set

| Modelo | Accuracy | Precisión | Recall | F1-Score | AUC-ROC |
|--------|:--------:|:---------:|:------:|:--------:|:-------:|
| Regresión Logística | 0.9606 | 0.9608 | 0.9606 | 0.9607 | 0.9906 |
| Árbol de Decisión | **0.9942** | **0.9942** | **0.9942** | **0.9942** | 0.9974 |
| Random Forest | 0.9920 | 0.9921 | 0.9920 | 0.9920 | 0.9982 |
| **Gradient Boosting** | 0.9934 | 0.9935 | 0.9934 | 0.9934 | **1.0000** |

---

## AUC-ROC por clase

| Modelo | High | Low | Medium |
|--------|:----:|:---:|:------:|
| Regresión Logística | 0.9959 | 0.9947 | 0.9860 |
| Árbol de Decisión | 0.9957 | 0.9984 | 0.9977 |
| Random Forest | 0.9988 | 0.9992 | 0.9974 |
| **Gradient Boosting** | **1.0000** | **1.0000** | **0.9999** |

La clase `Medium` es consistentemente la más difícil para todos los modelos — es la
más numerosa (~50%) y tiene mayor solapamiento con las otras clases.

---

## Validación Cruzada — StratifiedKFold (k=8)

| Modelo | Media F1 | Std F1 | Estabilidad |
|--------|:--------:|:------:|:-----------:|
| Regresión Logística | ~0.960 | Baja | ✅ Estable |
| Árbol de Decisión | ~0.990 | Media | ⚠️ Varianza moderada |
| Random Forest | ~0.991 | Baja | ✅ Muy estable |
| **Gradient Boosting** | **~0.993** | **Baja** | ✅ **Mejor balance** |

**StratifiedKFold** garantiza que cada fold mantiene la misma proporción de clases
que el dataset completo — esencial con distribución asimétrica (Medium ~50%).

---

## Ajuste de hiperparámetros — RandomizedSearchCV

Se optimizó Gradient Boosting con **20 iteraciones × 5 folds = 100 fits**,
un 72% más eficiente que GridSearchCV (360 fits).

| Hiperparámetro | Valor base | Valor óptimo |
|----------------|:----------:|:------------:|
| `n_estimators` | 100 | 200 |
| `learning_rate` | 0.1 | 0.05 |
| `max_depth` | 3 | 3 |
| `subsample` | 0.8 | 0.8 |

La reducción del `learning_rate` con más estimadores es el ajuste clásico de boosting:
**aprender más lento pero con mayor precisión acumulada**.

---

## Análisis por modelo

### 🔵 Regresión Logística
- El más bajo del grupo pero con F1=0.9607 sigue siendo excelente.
- Como modelo lineal tiene un techo natural cuando las fronteras de decisión
  entre clases no son perfectamente lineales.
- Los errores más frecuentes ocurren entre `Medium` y `Low`.
- **Ventaja:** el más rápido (~1s) y más interpretable.

### 🌳 Árbol de Decisión
- F1=0.9942 es el más alto pero debe interpretarse con cautela.
- En un dataset sintético con relaciones limpias, el árbol encontró cortes
  casi perfectos que podrían no replicarse en datos reales.
- La curva de complejidad mostró overfitting que se redujo con la poda
  automática (`best_depth` encontrado por búsqueda de 1 a 20).
- **Alta varianza entre folds** — señal de inestabilidad.

### 🌲 Random Forest
- F1=0.9920, segundo mejor AUC-ROC (0.9982).
- El ensemble de 200 árboles reduce la varianza del árbol individual.
- Feature Importance más estable al promediar sobre múltiples árboles.
- Muy competitivo, a solo 0.0014 de F1 del árbol de decisión.

### 🚀 Gradient Boosting ← Modelo seleccionado
- AUC-ROC perfecto (1.0000) en High y Low, 0.9999 en Medium.
- Discriminación probabilística perfecta entre las tres clases.
- Curva de convergencia confirmó que el error de test deja de bajar
  antes de las 100 iteraciones — parámetros bien calibrados.
- **Menor Std en CV** — el rendimiento no depende de la partición.

---

## 🏆 Modelo seleccionado: Gradient Boosting

**Razones de selección:**

1. **AUC-ROC = 1.0000** — separa perfectamente las distribuciones de
   probabilidad entre las tres clases de burnout.
2. **Estabilidad en CV** — F1 media más alta (~0.993) con Std más baja,
   demostrando consistencia independiente de la partición de datos.
3. **Robustez** — 100 estimadores secuenciales con corrección progresiva
   de errores, más confiable que un árbol único.
4. **Hiperparámetros optimizados** — RandomizedSearchCV confirmó la
   configuración óptima con 72% menos tiempo que GridSearchCV.

---

## ⚠️ Nota sobre las métricas

Todos los modelos superan F1=0.96 porque el dataset es **sintético** —
las relaciones entre variables y target fueron generadas artificialmente.

En datos reales de burnout se esperarían métricas entre **0.70 y 0.85**.
