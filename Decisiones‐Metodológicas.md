<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔬 Decisiones Metodológicas</h1>
<p>Documentación de cada decisión técnica tomada durante el pipeline, con su justificación.</p>
<hr>
<h2>1. Limpieza del target antes del LabelEncoder</h2>
<p><strong>Problema detectado:</strong> El <code>LabelEncoder</code> encontraba un valor <code>nan</code> en la columna <code>burnout_level</code> y lo trataba como una 4ª clase, generando métricas falsas.</p>
<p><strong>Solución aplicada:</strong></p>
<pre><code class="language-python">df = df.dropna(subset=['burnout_level'])
df = df[df['burnout_level'].astype(str).str.strip().str.lower() != 'nan']
</code></pre>
<p><strong>Justificación:</strong> Eliminar filas con target inválido antes de codificar garantiza que el modelo aprenda solo sobre las 3 clases reales (High, Low, Medium).</p>
<hr>
<h2>2. Imputación con mediana en lugar de media</h2>
<p><strong>Decisión:</strong> <code>SimpleImputer(strategy='median')</code></p>
<p><strong>Justificación:</strong> La mediana es más robusta ante valores atípicos (outliers) que la media. Variables como <code>caffeine_intake</code> o <code>bugs_per_day</code> tienen distribuciones asimétricas donde la media puede estar sesgada.</p>
<p><strong>Regla crítica:</strong> El <code>fit()</code> se aplica <strong>solo en train</strong> y el <code>transform()</code> en ambos sets, para evitar data leakage.</p>
<hr>
<h2>3. Tratamiento de outliers con Winsorización (IQR)</h2>
<p><strong>Decisión:</strong> Winsorización al percentil 1.5×IQR en lugar de eliminar filas.</p>
<p><strong>Justificación:</strong> Eliminar filas con outliers reduce el tamaño del dataset. La Winsorización conserva todos los registros pero limita los valores extremos al rango aceptable, preservando la información de tendencia.</p>
<hr>
<h2>4. StratifiedKFold en lugar de KFold</h2>
<p><strong>Decisión:</strong> <code>StratifiedKFold(n_splits=8, shuffle=True)</code></p>
<p><strong>Justificación:</strong> Con clases desbalanceadas (Medium ~50%, High ~25%, Low ~25%), un KFold simple podría crear folds donde alguna clase esté subrepresentada. StratifiedKFold garantiza que <strong>cada fold mantiene la misma proporción de clases</strong> que el dataset completo.</p>
<hr>
<h2>5. RandomizedSearchCV en lugar de GridSearchCV</h2>
<p><strong>Problema:</strong> GridSearchCV evalúa 72 combinaciones × 5 folds = <strong>360 fits</strong> (~8-15 min en Colab).</p>
<p><strong>Solución:</strong> <code>RandomizedSearchCV(n_iter=20)</code> evalúa solo <strong>100 fits</strong> (~2-4 min).</p>

Estrategia | Fits | Tiempo | Cobertura
-- | -- | -- | --
GridSearchCV | 360 | 8-15 min | Exhaustiva
RandomizedSearchCV | 100 | 2-4 min | Muestral


<p>Aunque el Árbol de Decisión tiene el F1 más alto, un resultado tan perfecto en un modelo tan simple sobre un dataset sintético genera <strong>desconfianza metodológica</strong>. Gradient Boosting ofrece el mejor balance entre discriminación probabilística y robustez.</p></body></html><!--EndFragment-->
</body>
</html>