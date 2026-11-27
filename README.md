# Proyecto Final: Notebook Integral de Ciencia de Datos

Análisis integral de rentabilidad comercial, detección temprana de operaciones a pérdida y segmentación RFM de clientes sobre transacciones B2B y B2C de tecnología y hogar (2018–2019).

**Autor:** Javier Ruiz  
**Programa:** Diplomatura en Data Science

---

## Estructura del Repositorio

```text
Proyecto_Final_Data_Science/
├── data/
│   └── Base de datos Data science.xlsx   # Dataset original (hoja: Base de datos cruda)
├── Proyecto_Final_Data_Science.ipynb     # Notebook completo ejecutado de principio a fin
├── requirements.txt                      # Dependencias de Python
├── .gitignore
└── README.md
```

## Contenido del Análisis

1. **Definición del Problema y Carga de Datos:** Planteamiento de los tres problemas de negocio (regresión de ganancia ex-ante, clasificación de riesgo de pérdida y clustering RFM de clientes) e ingesta reproducible desde ruta relativa.
2. **Limpieza y Análisis Exploratorio (EDA):**
   - Eliminación de 5 filas residuales/resumen al pie de la hoja Excel (incluyendo fila de totales acumulados por `$1,238M`) y normalización de encabezados/cadenas.
   - Detección de 13 registros con `LeadTime` negativo (`-334` a `-328` días por error de año en fecha) tratados como `NaN` para imputación por mediana sin *data leakage*.
   - Auditoría de 317 clones interanuales 2018–2019 y 5 visualizaciones clave de estacionalidad, frontera de rentabilidad, outliers logísticos, correlaciones y portafolio de productos.
3. **Preprocesamiento y Feature Engineering:** Construcción de `Pipeline` + `ColumnTransformer` (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`, `OrdinalEncoder`) evitando fuga de información de variables contables posteriores a la venta (`Venta Total`, `Costo Total`).
4. **Modelado y Evaluación:**
   - **Regresión (Ganancia Ex-Ante):** `LinearRegression (+ Feature Eng.)` alcanza `R² = 0.9940` (`RMSE = $53,488`) y `RandomForestRegressor` obtiene `R² = 0.9940` (`MAE = $36,453`).
   - **Clasificación (Riesgo de Pérdida `Ganancia <= 0`):** `RandomForestClassifier (Balanced)` logra `Accuracy = 98.71%`, `Recall = 94.74%`, `F1-Score = 0.9231` y `ROC-AUC = 0.9993`.
   - **Clustering (Segmentación RFM con K-Means):** `k = 3` (`Silhouette = 0.522`) identifica 66 clientes **VIP / Campeones** (54.7% de facturación), 148 **Regulares Activos** (42.7%) y 20 **Ocasionales / En Riesgo** (2.6%).
5. **Conclusiones y Recomendaciones:** Acciones concretas de control de precios mínimos, alertas en CRM/ERP, campañas por segmento RFM y limitaciones actuales.

## Cómo Ejecutar Localmente

```bash
pip install -r requirements.txt
jupyter notebook Proyecto_Final_Data_Science.ipynb
```

Para ejecutar todo el notebook de principio a fin sin errores desde consola:

```bash
python3 -m nbconvert --to notebook --execute --inplace Proyecto_Final_Data_Science.ipynb
```
