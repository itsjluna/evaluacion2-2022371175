# Análisis de Machine Learning: Supervisado y No Supervisado

## 📋 Descripción del Proyecto

Este proyecto contiene un análisis completo de machine learning con 4 conjuntos de datos diferentes, cubriendo tanto técnicas de aprendizaje supervisado (regresión y clasificación) como no supervisado (clustering y reducción de dimensionalidad).

## 🗂️ Estructura del Proyecto

```
.
├── 1_regresion_beisbol.ipynb                    # Análisis de Regresión
├── 2_clasificacion_breast_cancer.ipynb          # Análisis de Clasificación
├── 3_clustering_samsung.ipynb                   # Análisis de Clustering
├── 4_reduccion_dimensionalidad_comprar_alquilar.ipynb  # Análisis PCA
├── beisbol.csv                                  # Dataset de béisbol
├── breast-cancer.csv                            # Dataset de cáncer de mama
├── samsung.csv                                  # Dataset de acciones Samsung
├── comprar_alquilar.csv                         # Dataset de decisión vivienda
├── requirements.txt                             # Dependencias del proyecto
└── README.md                                    # Este archivo
```

## 📊 Datasets y Análisis

### 1. Regresión - Dataset de Béisbol 🥎

**Archivo:** `1_regresion_beisbol.ipynb`

**Objetivo:** Predecir el número de runs basándose en bateos

**Algoritmo:** Random Forest Regressor

**Justificación:**
- Robustez ante outliers
- Captura relaciones no lineales
- No requiere normalización
- Proporciona métricas de importancia

**Contenido del Notebook:**
1. Carga y exploración de datos
2. Análisis exploratorio de datos (EDA)
3. Preparación de datos
4. Entrenamiento del modelo base
5. Evaluación con métricas (MSE, RMSE, MAE, R²)
6. Búsqueda de hiperparámetros con GridSearchCV
7. Modelo optimizado
8. Gráficas personalizadas:
   - Dispersión de comportamiento de datos
   - Comparativa valores reales vs predichos
   - Análisis de residuos
   - Importancia de features
   - Curva de aprendizaje

**Métricas Esperadas:**
- R² > 0.85
- RMSE < 50 runs
- MAE < 35 runs

---

### 2. Clasificación - Dataset de Cáncer de Mama 🎗️

**Archivo:** `2_clasificacion_breast_cancer.ipynb`

**Objetivo:** Clasificar tumores como benignos (B) o malignos (M)

**Algoritmo:** XGBoost Classifier

**Justificación:**
- Alto rendimiento en clasificación binaria
- Manejo de desbalanceo de clases
- Robustez con regularización
- Importancia de características
- Crítico en contexto médico (minimizar falsos negativos)

**Contenido del Notebook:**
1. Carga y exploración de 30 características
2. EDA con matriz de correlación
3. Distribuciones por diagnóstico
4. Preparación y normalización de datos
5. Modelo base y optimizado
6. Evaluación exhaustiva:
   - Accuracy, Precision, Recall, F1-Score
   - ROC-AUC Score
   - Matriz de confusión
   - Curvas ROC
7. Gráficas especializadas:
   - Curvas ROC comparativas
   - Importancia de características
   - Matrices de confusión
   - Distribución de probabilidades
   - Precision-Recall curve

**Métricas Esperadas:**
- Accuracy > 95%
- Recall > 95% (crítico: minimizar falsos negativos)
- ROC-AUC > 0.98

---

### 3. Clustering - Dataset de Samsung 📈

**Archivo:** `3_clustering_samsung.ipynb`

**Objetivo:** Identificar patrones en precios de cierre y volumen de acciones

**Algoritmo:** K-Means Clustering

**Justificación:**
- Eficiencia computacional
- Interpretabilidad de centroides
- Ideal para datos numéricos
- Convergencia garantizada
- Útil para análisis financiero

**Contenido del Notebook:**
1. Carga y análisis temporal (2008-2019)
2. EDA de series temporales
3. Preparación y normalización
4. Determinación del número óptimo de clusters:
   - Método del codo (Elbow)
   - Coeficiente de Silueta
   - Davies-Bouldin Index
   - Calinski-Harabasz Score
5. Modelo final con k óptimo
6. Gráficas detalladas:
   - Clusters en 2D (escalado y original)
   - Evolución temporal por cluster
   - Boxplots por cluster
   - Heatmap de características

**Métricas Esperadas:**
- Silhouette Score > 0.4
- Davies-Bouldin < 1.5
- 3-5 clusters identificados

---

### 4. Reducción de Dimensionalidad - Comprar/Alquilar 🏠

**Archivo:** `4_reduccion_dimensionalidad_comprar_alquilar.ipynb`

**Objetivo:** Reducir dimensionalidad de datos de decisión de vivienda

**Algoritmo:** PCA (Principal Component Analysis)

**Justificación:**
- Método estándar para reducción lineal
- Elimina redundancia entre variables
- Interpretabilidad matemática clara
- Facilita visualización
- No requiere supervisión

**Contenido del Notebook:**
1. Carga y exploración de 9 variables financieras
2. EDA con correlaciones
3. **Análisis SIN escalamiento:**
   - PCA en datos originales
   - Visualización de primeros 2 componentes
4. **Análisis CON escalamiento:**
   - StandardScaler
   - PCA en datos escalados
   - Visualización mejorada
5. **Comparación lado a lado:**
   - Gráficas comparativas
   - Tabla de varianza explicada
6. Selección de número óptimo de componentes
7. Interpretación de loadings
8. Modelo final

**Métricas Esperadas:**
- Reducción de 9 a 4-5 componentes
- Retención de >80% de varianza
- Mejora en interpretabilidad

---

## 🛠️ Instalación y Configuración

### Requisitos Previos

- Python 3.8 o superior
- Jupyter Notebook o JupyterLab
- pip (gestor de paquetes de Python)

### Instalación de Dependencias

```bash
# Clonar o descargar el repositorio
git clone <url-del-repositorio>
cd <nombre-del-directorio>

# Crear entorno virtual (recomendado)
python -m venv venv

# Activar entorno virtual
# En Windows:
venv\Scripts\activate
# En macOS/Linux:
source venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

## 🚀 Uso

### Ejecución de Notebooks

```bash
# Iniciar Jupyter Notebook
jupyter notebook

# O Jupyter Lab
jupyter lab
```

Luego abrir el notebook deseado en el navegador.

### Orden Recomendado de Ejecución

1. **Regresión:** `1_regresion_beisbol.ipynb`
2. **Clasificación:** `2_clasificacion_breast_cancer.ipynb`
3. **Clustering:** `3_clustering_samsung.ipynb`
4. **PCA:** `4_reduccion_dimensionalidad_comprar_alquilar.ipynb`

### Ejecución Completa

Cada notebook está diseñado para ejecutarse de principio a fin. Simplemente:
1. Abre el notebook
2. Selecciona "Cell" → "Run All"
3. Espera a que se complete el análisis

## 📦 Modelos Guardados

Cada notebook genera archivos de salida:

### Regresión (Béisbol)
- `modelo_random_forest_beisbol.pkl` - Modelo entrenado
- `metricas_modelo_beisbol.json` - Métricas del modelo

### Clasificación (Cáncer de Mama)
- `modelo_xgboost_breast_cancer.pkl` - Modelo entrenado
- `scaler_breast_cancer.pkl` - Scaler para normalización
- `metricas_modelo_breast_cancer.json` - Métricas detalladas

### Clustering (Samsung)
- `modelo_kmeans_samsung.pkl` - Modelo K-Means
- `scaler_samsung.pkl` - Scaler para normalización
- `samsung_con_clusters.csv` - Datos con etiquetas de cluster
- `metricas_clustering_samsung.json` - Métricas de clustering

### PCA (Comprar/Alquilar)
- `modelo_pca_comprar_alquilar.pkl` - Modelo PCA
- `scaler_pca_comprar_alquilar.pkl` - Scaler para normalización
- `datos_reducidos_pca.csv` - Datos transformados
- `resultados_pca_comprar_alquilar.json` - Resultados completos
- `loadings_pca.csv` - Matriz de loadings

## 🎯 Características Principales

### Análisis Supervisado

✅ **Regresión:**
- Predicción de variables continuas
- Evaluación con múltiples métricas
- Optimización de hiperparámetros
- Análisis de residuos
- Interpretación de importancia

✅ **Clasificación:**
- Clasificación binaria de alta precisión
- Métricas médicas especializadas
- Curvas ROC y Precision-Recall
- Análisis de probabilidades
- Enfoque en minimizar falsos negativos

### Análisis No Supervisado

✅ **Clustering:**
- Identificación de patrones naturales
- Múltiples métricas de evaluación
- Método del codo y silueta
- Análisis temporal de clusters
- Caracterización de grupos

✅ **Reducción de Dimensionalidad:**
- Comparación con/sin escalamiento
- Interpretación de componentes
- Visualización de loadings
- Justificación de reducción
- Balance varianza-complejidad

## 📈 Visualizaciones Incluidas

Cada notebook incluye gráficas personalizadas y profesionales:

### Regresión
- Dispersión con línea de tendencia
- Valores reales vs predichos
- Análisis de residuos (4 gráficas)
- Importancia de features
- Curva de aprendizaje

### Clasificación
- Curvas ROC comparativas
- Importancia de características (top 15)
- Matrices de confusión comparativas
- Distribución de probabilidades
- Precision-Recall curve

### Clustering
- Clusters en 2D (escalado y original)
- Evolución temporal
- Método del codo
- Coeficiente de silueta
- Boxplots por cluster
- Heatmap de características

### PCA
- Varianza explicada
- Varianza acumulada
- Comparación sin/con escalamiento
- Loadings por componente
- Heatmap de loadings

## 📚 Librerías Utilizadas

- **numpy:** Operaciones numéricas
- **pandas:** Manipulación de datos
- **matplotlib:** Visualizaciones básicas
- **seaborn:** Visualizaciones estadísticas
- **scikit-learn:** Algoritmos de ML
- **xgboost:** Gradient Boosting avanzado
- **scipy:** Operaciones científicas

## 🤝 Contribuciones

Este proyecto fue desarrollado como parte de una evaluación académica de Análisis Supervisado y No Supervisado.

## 📝 Notas Importantes

### Mejores Prácticas Implementadas

1. **Separación train-test:** 80-20 en todos los modelos supervisados
2. **Validación cruzada:** 5-fold CV para robustez
3. **Normalización:** StandardScaler cuando es necesario
4. **GridSearchCV:** Búsqueda exhaustiva de hiperparámetros
5. **Múltiples métricas:** Evaluación completa del rendimiento
6. **Visualizaciones:** Gráficas profesionales e interpretables

### Consideraciones Técnicas

- Los modelos están optimizados para balance entre precisión y generalización
- Se evita overfitting mediante validación cruzada
- Las gráficas usan paletas de colores accesibles
- Código comentado y estructurado
- Resultados reproducibles (random_state fijo)

## 🎓 Conceptos Cubiertos

### Supervisado
- Regresión lineal y no lineal
- Clasificación binaria
- Métricas de evaluación
- Optimización de hiperparámetros
- Interpretación de modelos
- Análisis de errores

### No Supervisado
- Clustering
- Determinación de k óptimo
- Métricas de cohesión y separación
- PCA y reducción de dimensionalidad
- Interpretación de componentes
- Importancia del escalamiento

## 📞 Contacto y Soporte

Para preguntas sobre la implementación o los resultados, consultar los comentarios detallados dentro de cada notebook.

## 📄 Licencia

Este proyecto es de uso académico y educativo.

---

**Desarrollado con 💙 para el análisis de datos y machine learning**
