# 🔢 Análisis de Resultados — Regresión de `stress_level`

## Objetivo

Predecir el nivel de estrés numérico continuo (escala 0–100) de un desarrollador
a partir de variables de estilo de vida y trabajo. La regresión complementa la
clasificación al proporcionar una estimación **cuantitativa y granular** del estrés.

---

## ¿Por qué `stress_level` como variable objetivo?

| Razón | Descripción |
|-------|-------------|
| **Granularidad** | Captura la intensidad exacta del estrés, no solo una categoría |
| **Alerta temprana** | Detecta cambios sutiles (6.2 → 7.8) antes de llegar a burnout crítico |
| **Monitoreo continuo** | Permite seguir la evolución del estrés a lo largo del tiempo |
| **Complementariedad** | Añade perspectiva cuantitativa a la clasificación cualitativa |

**Escala real en el dataset:**
- Rango: 0 a 100
- Media: 53.61 | Std: 23.48
- Distribución aproximadamente normal centrada en 50

---

## Modelos evaluados

| Modelo | Justificación |
|--------|---------------|
| **Ridge Regression** | Baseline lineal con regularización L2 — detecta relaciones lineales entre variables de trabajo y estrés |
| **Random Forest Regressor** | Captura relaciones NO lineales — pocas horas de sueño + muchas reuniones puede tener efecto exponencial |
| **Gradient Boosting Regressor** | Boosting secuencial — dado que fue el mejor clasificador, se espera que también capture bien los patrones continuos |
| **SVR** | Robusto ante outliers — `stress_level` tiene 84 valores < 1 que representan ruido en el dataset |

---

## Resultados en test set

| Modelo | MAE | MSE | RMSE | R² |
|--------|:---:|:---:|:----:|:--:|
| **Ridge Regression** | 8.2363 | 107.89 | 10.3887 | **0.7961** |
| Gradient Boosting Reg. | 8.6054 | 115.91 | 10.7675 | 0.7810 |
| SVR | 8.8256 | 122.25 | 11.0567 | 0.7691 |
| Random Forest Regressor | 9.1132 | 133.51 | 11.3543 | 0.7565 |

> Los valores exactos dependen de la ejecución — consultar el Paso 4 del notebook
> para los números precisos de tu ejecución.

---

## Interpretación de métricas (escala 0-100)

| Métrica | Qué mide | Interpretación para stress_level |
|---------|---------|----------------------------------|
| **MAE** | Error absoluto promedio | "El modelo se equivoca en promedio X puntos sobre 100" |
| **MSE** | Error cuadrático medio | Penaliza errores grandes — útil cuando errores extremos son costosos |
| **RMSE** | Raíz del MSE | Misma unidad que el target — más intuitivo que MSE |
| **R²** | Varianza explicada | R²=0.796 → el modelo explica el 79.6% de la varianza del estrés |

**Interpretación del mejor modelo (Ridge, R²≈0.796):**
- Un RMSE de ~10.39 sobre escala 0-100 representa un **error del ~10%** — sólido para regresión.
- El R²=0.796 indica que las variables de estilo de vida y trabajo **capturan bien**
  los factores que determinan el estrés del desarrollador.
- Un MAE de ~8.24 significa que en promedio la predicción está a 8 puntos del valor real.

---

## Análisis de residuos

Los residuos son la diferencia entre el valor real y el predicho (`real - predicho`).

| Característica | Significado |
|----------------|------------|
| **Centrados en 0** | El modelo no tiene sesgo sistemático |
| **Distribución normal** | Supuestos del modelo cumplidos |
| **Sin patrón sistemático** | El modelo captura la estructura del problema |
| **Patrón en forma de abanico** | Heterocedasticidad — el error crece con el valor predicho |

---

## Curvas de aprendizaje — Diagnóstico

Las curvas de aprendizaje muestran cómo evoluciona el R² al incrementar el
tamaño del conjunto de entrenamiento.

| Diagnóstico | Señal visual | Solución |
|-------------|-------------|---------|
| **Underfitting** | Train y CV bajos y cercanos | Modelo más complejo o más features |
| **Overfitting** | Train alto, CV bajo, separados | Regularización o menos features |
| **Buen ajuste** | Ambas curvas altas y convergentes | ✅ Modelo adecuado |
| **Más datos ayudarían** | CV sigue subiendo al aumentar datos | Recolectar más observaciones |

---

## 🏆 Modelo seleccionado: Ridge Regression

**Razones de selección:**

1. **Mayor R² (~0.796)** — explica el mayor porcentaje de varianza de `stress_level`.
2. **Menor RMSE (~10.39)** — el error promedio más bajo sobre la escala 0-100.
3. **Regularización L2** — evita overfitting ante posible multicolinealidad entre
   las features de trabajo (horas, reuniones, pantalla están correlacionadas).
4. **Eficiencia** — tiempo de entrenamiento mínimo manteniendo el mejor rendimiento.

> **Nota:** Aunque Ridge es un modelo lineal, su rendimiento superior sugiere que
> `stress_level` tiene relaciones **aproximadamente lineales** con las features del
> dataset sintético.

---

## ⚠️ Limitaciones de la regresión

1. **Escala real 0-100** — el dataset describe `stress_level` como una escala
   continua, no la escala Likert 1-10 típica en estudios psicológicos reales.
2. **84 valores < 1** — ruido o errores de ingreso en el dataset sintético.
3. **Dataset sintético** — en datos reales se esperaría R² entre **0.50 y 0.70**.
4. **Autoinforme** — `stress_level` depende de la percepción subjetiva del
   desarrollador, introduciendo variabilidad difícil de capturar.
