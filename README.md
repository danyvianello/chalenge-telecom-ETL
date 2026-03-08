# Telecom X – Análisis de Evasión de Clientes (Customer Churn)

Challenge universitario de Data Science: análisis de churn para clientes de Telecom X.

## Requisitos

- Python 3.8+
- Dependencias en `requirements.txt`

## Instalación

```bash
pip install -r requirements.txt
```

## Uso

1. Abre el notebook **`telecom_churn_analysis.ipynb`** en Jupyter:

   ```bash
   jupyter notebook telecom_churn_analysis.ipynb
   ```

2. Ejecuta las celdas en orden (Kernel → Run All o celda a celda).

## Estructura del notebook

| Sección | Contenido |
|--------|-----------|
| 1. Importación | `pandas`, `requests`, `matplotlib`, `seaborn` |
| 2. Extracción | Carga desde URL JSON y validación |
| 3. Transformación | DataFrame, limpieza, tipos de datos |
| 4. EDA | Churn por contrato, pago, género, antigüedad, correlaciones |
| 5. Visualizaciones | Barras, histogramas, heatmap, churn por categoría |
| 6. Insights | Variables clave, patrones, hipótesis |
| 7. Informe final | Resumen y recomendaciones para Telecom X |

## Datos

- **Origen**: [TelecomX_Data.json](https://github.com/ingridcristh/challenge2-data-science-LATAM/blob/main/TelecomX_Data.json) (GitHub, formato JSON).
- El notebook usa la URL **raw** para descargar el JSON directamente.

## Licencia

Uso educativo / challenge universitario.
