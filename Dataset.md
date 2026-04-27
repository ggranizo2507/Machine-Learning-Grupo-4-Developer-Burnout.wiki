<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 Dataset — Developer Burnout</h1>
<h2>Información general</h2>

Característica | Detalle
-- | --
Nombre | Developer Burnout Prediction Dataset
Fuente | Kaggle
Registros totales | 7,000
Registros válidos | 6,972 (tras limpiar NaN en target)
Variables | 12 (11 features + 1 target)
Tipo | Dataset sintético generado artificialmente


<hr>
<h2>Limitaciones del dataset</h2>
<blockquote>
<p>⚠️ Este dataset es <strong>sintético</strong> — fue generado artificialmente con relaciones estadísticas controladas.</p>
</blockquote>
<ol>
<li><strong>Relaciones artificialmente limpias</strong>: las correlaciones entre variables son más perfectas que en datos reales, lo que explica las métricas excepcionalmente altas (&gt;0.96).</li>
<li><strong>Sin variables contextuales</strong>: no incluye tipo de empresa, país, cultura organizacional ni stack tecnológico.</li>
<li><strong>Autoinforme subjetivo</strong>: <code>stress_level</code> es una escala subjetiva que en datos reales tendría mayor varianza.</li>
<li><strong>Sesgo de selección</strong>: los patrones del dataset pueden no representar a desarrolladores de todas las regiones del mundo.</li>
</ol>
<p>En un escenario real se esperarían métricas entre <strong>0.70 y 0.85</strong> para este tipo de problema.</p></body></html><!--EndFragment-->
</body>
</html># 📊 Dataset — Developer Burnout

## Información general

| Característica | Detalle |
|----------------|---------|
| **Nombre** | Developer Burnout Prediction Dataset |
| **Fuente** | [[Kaggle](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples)](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| **Registros totales** | 7,000 |
| **Registros válidos** | 6,972 (tras limpiar NaN en target) |
| **Variables** | 12 (11 features + 1 target) |
| **Tipo** | Dataset sintético generado artificialmente |

---

## Variables del dataset

### Features de entrada (X)

| Variable | Tipo | Rango | Descripción |
|----------|------|-------|-------------|
| `age` | Numérica | 22–60 | Edad del desarrollador en años |
| `experience_years` | Numérica | 0–35 | Años de experiencia profesional |
| `daily_work_hours` | Numérica | 4–16 | Horas de trabajo diarias |
| `sleep_hours` | Numérica | 3–10 | Horas de sueño por noche |
| `caffeine_intake` | Numérica | 0–600 | Consumo de cafeína en mg/día |
| `bugs_per_day` | Numérica | 0–20 | Bugs reportados o resueltos por día |
| `commits_per_day` | Numérica | 0–15 | Commits realizados por día |
| `meetings_per_day` | Numérica | 0–10 | Reuniones por día |
| `screen_time` | Numérica | 4–18 | Horas frente a pantalla por día |
| `exercise_hours` | Numérica | 0–10 | Horas de ejercicio por semana |
| `stress_level` | Numérica | 1–10 | Nivel de estrés subjetivo (escala Likert) |

### Variable objetivo (y)

| Clase | Codificación | Descripción |
|-------|:------------:|-------------|
| `High` | 0 | Nivel de burnout alto — riesgo crítico |
| `Low` | 1 | Nivel de burnout bajo — situación saludable |
| `Medium` | 2 | Nivel de burnout medio — zona de atención |

---

## Distribución de clases

| Clase | Registros | Proporción |
|-------|:---------:|:----------:|
| Medium | ~3,480 | ~49.9% |
| High | ~1,780 | ~25.5% |
| Low | ~1,712 | ~24.6% |

> El dataset está **moderadamente balanceado** — Medium domina pero no hay desbalance severo que requiera técnicas de oversampling como SMOTE.

---

## Feature Engineering — Variables creadas

Se crearon **8 variables nuevas** a partir de las originales:

| Variable nueva | Fórmula | Interpretación |
|----------------|---------|----------------|
| `work_to_sleep_ratio` | `daily_work_hours / sleep_hours` | Desequilibrio trabajo-descanso |
| `productivity_score` | `commits_per_day / (bugs_per_day + 1)` | Eficiencia de producción |
| `digital_overload` | `screen_time + daily_work_hours` | Exposición digital total |
| `recovery_index` | `sleep_hours + exercise_hours` | Capacidad de recuperación |
| `meeting_burden` | `meetings_per_day / daily_work_hours` | Proporción de tiempo en reuniones |
| `stimulant_dependency` | `caffeine_intake / (sleep_hours + 1)` | Dependencia de estimulantes |
| `stress_load` | `stress_level × daily_work_hours` | Carga de estrés total |
| `experience_stress_ratio` | `stress_level / (experience_years + 1)` | Estrés relativo a la experiencia |

---

## Limitaciones del dataset

> ⚠️ Este dataset es **sintético** — fue generado artificialmente con relaciones estadísticas controladas.

1. **Relaciones artificialmente limpias**: las correlaciones entre variables son más perfectas que en datos reales, lo que explica las métricas excepcionalmente altas (>0.96).
2. **Sin variables contextuales**: no incluye tipo de empresa, país, cultura organizacional ni stack tecnológico.
3. **Autoinforme subjetivo**: `stress_level` es una escala subjetiva que en datos reales tendría mayor varianza.
4. **Sesgo de selección**: los patrones del dataset pueden no representar a desarrolladores de todas las regiones del mundo.

En un escenario real se esperarían métricas entre **0.70 y 0.85** para este tipo de problema.