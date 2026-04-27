<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Guía de Reproducibilidad</h1>
<p>Instrucciones paso a paso para ejecutar el proyecto desde cero.</p>
<hr>
<h2>Opción A — Google Colab (recomendada, sin instalar nada)</h2>
<h3>Paso 1 — Abrir el notebook</h3>
<p>Haz clic en el botón:</p>
<p><a href="https://colab.research.google.com/github/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Prediccion_agotamiento_desarrollador_clasificacion_ML_S2.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a></p>
<h3>Paso 2 — Subir el dataset</h3>
<p>En Colab, en el panel izquierdo haz clic en el ícono de carpeta 📁, luego en subir archivo, y selecciona <code>developer_burnout_dataset.csv</code>.</p>
<h3>Paso 3 — Verificar la ruta del dataset</h3>
<p>En la celda de carga de datos, asegúrate que la ruta apunte a:</p>
<pre><code class="language-python">df = pd.read_csv('/content/developer_burnout_dataset.csv')
</code></pre>
<h3>Paso 4 — Ejecutar todo</h3>
<pre><code>Entorno de ejecución → Ejecutar todo  (Ctrl + F9)
</code></pre>
<h3>Paso 5 — Tiempo estimado de ejecución</h3>

Sección | Tiempo aproximado
-- | --
Preprocesamiento + EDA | 1-2 min
Entrenamiento 4 modelos | 2-3 min
Cross-Validation (k=8) | 3-5 min
RandomizedSearchCV | 2-4 min
Total | ~10-15 min


<hr>
<h2>Semilla de aleatoriedad</h2>
<p>Todos los modelos usan <code>random_state=42</code> para garantizar <strong>reproducibilidad total</strong> — los resultados serán idénticos en cada ejecución.</p></body></html><!--EndFragment-->
</body>
</html>