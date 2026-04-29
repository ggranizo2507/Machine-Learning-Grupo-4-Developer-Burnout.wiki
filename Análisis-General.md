# 📊 Análisis de Resultados Generales

## Visión consolidada del proyecto

Este proyecto abordó el burnout en desarrolladores desde **dos perspectivas
complementarias**: clasificación cualitativa del nivel de burnout y regresión
cuantitativa de la intensidad del estrés.

---

## Comparación entre ambos enfoques

| Aspecto | Clasificación | Regresión |
|---------|:-------------:|:---------:|
| **Variable objetivo** | `burnout_level` (Low/Medium/High) | `stress_level` (0–100) |
| **Tipo de salida** | Categoría discreta | Valor numérico continuo |
| **Modelos evaluados** | LR, DT, RF, GB | Ridge, RF, GB, SVR |
| **Mejor modelo** | Gradient Boosting | Ridge Regression |
| **Métrica principal** | AUC-ROC = 1.0000 | R² = 0.7961 |
| **Métrica secundaria** | F1-Score = 0.9934 | RMSE = 10.3887 |
| **Utilidad principal** | Clasificar el riesgo de burnout | Cuantificar la intensidad del estrés |
| **Aplicación práctica** | Alertas y categorización | Monitoreo continuo y tendencias |

---

## Resultados consolidados

### Clasificación — Todos los modelos

| Modelo | Accuracy | F1-Score | AUC-ROC |
|--------|:--------:|:--------:|:-------:|
| Regresión Logística | 0.9606 | 0.9607 | 0.9906 |
| Árbol de Decisión | 0.9942 | 0.9942 | 0.9974 |
| Random Forest | 0.9920 | 0.9920 | 0.9982 |
| **Gradient Boosting** ★ | 0.9934 | 0.9934 | **1.0000** |

### Regresión — Todos los modelos

| Modelo | RMSE | R² |
|--------|:----:|:--:|
| **Ridge Regression** ★ | ~10.39 | **~0.796** |
| Gradient Boosting Reg. | ~10.77 | ~0.781 |
| SVR | ~11.06 | ~0.769 |
| Random Forest Regressor | ~11.35 | ~0.756 |

---

## ¿Qué nos dice cada enfoque?

### Lo que dice la clasificación
> *"Este desarrollador tiene burnout de nivel **Alto**"*

Útil para tomar decisiones inmediatas: asignar apoyo psicológico, reducir carga
laboral o activar protocolos de bienestar. La categoría `High` con AUC=1.0000
significa que el modelo identifica perfectamente los casos críticos.

### Lo que dice la regresión
> *"Este desarrollador tiene un nivel de estrés de **72.4 sobre 100**"*

Útil para monitoreo gradual: si el estrés sube de 60 a 72 en dos semanas,
hay una señal de alerta aunque aún esté en categoría `Medium`. La regresión
captura esta tendencia que la clasificación no detectaría.

### Juntos son más poderosos
Un sistema ideal combinaría ambos modelos:
1. La **clasificación** para alertas inmediatas y categorización de riesgo.
2. La **regresión** para monitoreo continuo y detección de cambios graduales.

---

## Validación cruzada — Estabilidad comparada

| Modelo | F1 CV (Media) | Std | Diagnóstico |
|--------|:------------:|:---:|:-----------:|
| Reg. Logística | ~0.960 | Baja | ✅ Estable |
| Árbol Decisión | ~0.990 | Media | ⚠️ Variable |
| Random Forest | ~0.991 | Baja | ✅ Muy estable |
| **Gradient Boosting** | **~0.993** | **Baja** | ✅ **Óptimo** |

La StratifiedKFold con k=8 confirmó que **Gradient Boosting** no solo tiene
las mejores métricas sino también la mayor consistencia entre particiones.

---

## Importancia de variables

### En clasificación (Gradient Boosting)
Las variables más influyentes para predecir `burnout_level` fueron
las relacionadas con carga de trabajo acumulada y recuperación:
- `stress_load` (stress × horas trabajo)
- `daily_work_hours`
- `sleep_hours`
- `work_to_sleep_ratio`

### En regresión (Ridge Regression)
Las variables más correlacionadas con `stress_level` fueron:
- `daily_work_hours` — más horas → más estrés
- `meetings_per_day` — reuniones interrumpen el flujo de trabajo
- `sleep_hours` — menos sueño → más estrés
- `exercise_hours` — ejercicio actúa como amortiguador del estrés

---

## Pipeline completo del proyecto

```
Datos crudos (7,000 registros × 12 variables)
        │
        ▼
Preprocesamiento
(limpieza NaN, imputación, encoding, winsorización, escalado)
        │
        ▼
EDA + Feature Engineering (8 variables nuevas)
        │
        ▼
Análisis de correlación con el target
        │
        ┌─────────────────────────────────────┐
        │                                     │
        ▼                                     ▼
CLASIFICACIÓN                           REGRESIÓN
burnout_level                           stress_level
(Low/Medium/High)                       (escala 0-100)
        │                                     │
4 modelos: LR, DT, RF, GB           4 modelos: Ridge, RF, GB, SVR
        │                                     │
CV StratifiedKFold k=8              MAE, MSE, RMSE, R²
RandomizedSearchCV                  Real vs Predicho
        │                           Residuos
        ▼                           Curvas de aprendizaje
🏆 Gradient Boosting                        │
AUC-ROC = 1.0000                    🏆 Ridge Regression
                                    R² ≈ 0.796
        │                                     │
        └──────────────┬──────────────────────┘
                       │
                       ▼
            Resultados Consolidados
            + Conclusiones Finales
```

---

## ⚠️ Limitaciones generales

1. **Dataset 100% sintético** — relaciones artificialmente limpias producen
   métricas muy superiores a datos reales:
   - Clasificación real esperada: F1 entre **0.70–0.85**
   - Regresión real esperada: R² entre **0.50–0.70**

2. **Sin validación externa** — el modelo no fue probado en datos de
   desarrolladores reales de ninguna empresa o región específica.

3. **Variables contextuales ausentes** — tipo de empresa, país, cultura
   organizacional, stack tecnológico y metodología de trabajo no están
   incluidas y son factores clave del burnout real.

4. **Sesgo de autoinforme** — `stress_level` y `burnout_level` dependen
   de la percepción subjetiva del desarrollador.

5. **`stress_level` con escala inconsistente** — el dataset tiene 84
   valores < 1 que representan ruido o errores de ingreso.

---

## 💡 Recomendaciones para trabajo futuro

| Área | Recomendación |
|------|---------------|
| **Datos** | Validar con datos reales recolectados en campo |
| **Variables** | Incorporar tipo de empresa, país, metodología ágil/waterfall |
| **Modelos** | Explorar XGBoost, LightGBM para clasificación |
| **Temporal** | Series de tiempo para predecir evolución del estrés |
| **Explicabilidad** | SHAP y LIME para interpretabilidad individual |
| **Desbalance** | SMOTE si se trabaja con datos reales desbalanceados |
| **Despliegue** | API REST con FastAPI para predicciones en tiempo real |

---

## 📎 Referencias a otras páginas del Wiki

- [📊 Dataset](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Dataset) — Variables, Feature Engineering y limitaciones del dataset
- [🔵 Análisis Clasificación](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-Clasificaci%C3%B3n) — Detalle de los 4 modelos de clasificación
- [🔢 Análisis Regresión](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/An%C3%A1lisis-Regresi%C3%B3n) — Detalle de los 4 modelos de regresión
- [🔬 Decisiones Metodológicas](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/wiki/Decisiones%E2%80%90Metodol%C3%B3gicas) — Justificación técnica de cada decisión
