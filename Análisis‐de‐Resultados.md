<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📈 Análisis de Resultados</h1>
<p>Interpretación detallada de las métricas obtenidas por cada modelo.</p>
<hr>
<h2>Resumen de métricas</h2>

Modelo | Accuracy | Precisión | Recall | F1-Score | AUC-ROC
-- | -- | -- | -- | -- | --
Regresión Logística | 0.9606 | 0.9608 | 0.9606 | 0.9607 | 0.9906
Árbol de Decisión | 0.9942 | 0.9942 | 0.9942 | 0.9942 | 0.9974
Random Forest | 0.9920 | 0.9921 | 0.9920 | 0.9920 | 0.9982
Gradient Boosting | 0.9934 | 0.9935 | 0.9934 | 0.9934 | 1.0000


<p>La clase <code>Medium</code> es consistentemente la más difícil para todos los modelos — es la más numerosa (~50%) y tiene mayor solapamiento con las otras clases.</p>
<hr>
<h2>¿Por qué las métricas son tan altas?</h2>
<p>Todos los modelos superan el 0.96 de F1 por tres razones combinadas:</p>
<ol>
<li><strong>Dataset sintético:</strong> las relaciones entre variables y target fueron generadas artificialmente con patrones muy limpios y separables.</li>
<li><strong>Feature Engineering efectivo:</strong> variables como <code>work_to_sleep_ratio</code> y <code>recovery_index</code> capturan directamente los factores de burnout, facilitando la clasificación.</li>
<li><strong>Preprocesamiento robusto:</strong> la Winsorización, imputación y escalado eliminaron el ruido que normalmente dificulta la clasificación.</li>
</ol>
<blockquote>
<p>En datos reales de burnout recolectados en campo se esperarían métricas entre <strong>0.70 y 0.85</strong>, con mayor dificultad en la clase <code>Medium</code>.</p>
</blockquote>
<hr>
<h2>Modelo final — Gradient Boosting optimizado (RandomizedSearchCV)</h2>
<p>Tras el ajuste de hiperparámetros:</p>
<pre><code class="language-python">GradientBoostingClassifier(
    n_estimators  = 200,
    learning_rate = 0.05,
    max_depth     = 3,
    subsample     = 0.8,
    min_samples_leaf = 10,
    max_features  = 'sqrt',
    random_state  = 42
)
</code></pre>
<p>El tuning con RandomizedSearchCV (20 iteraciones × 5 folds = 100 fits) confirmó que los parámetros base ya eran cercanos al óptimo, con una mejora marginal en AUC-ROC que consolidó el resultado perfecto de 1.0000.</p></body></html><!--EndFragment-->
</body>
</html>