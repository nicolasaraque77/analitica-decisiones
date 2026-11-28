# Analítica de Datos y Toma de Decisiones

Repositorio de materiales prácticos del curso **Analítica de Datos y Toma de Decisiones** (maestría). Incluye las guías de aprendizaje en Jupyter Notebook, los datos utilizados, las imágenes de apoyo y los archivos de Power BI de cada semana.

El curso utiliza como caso de estudio el **e-commerce brasileño Olist** para recorrer el ciclo completo de la analítica: desde la preparación de los datos hasta los modelos de *machine learning* y su comunicación a la gerencia mediante tableros ejecutivos.

**Docente:** Nicolás Araque

---

## Contenido del repositorio

```
analitica-decisiones/
├── notebooks/   Guías de aprendizaje (Jupyter Notebook)
├── datos/       Tablas originales de Olist en CSV
├── imagenes/    Figuras de apoyo de los notebooks
├── powerbi/     Tableros y archivos de Power BI
└── README.md
```

## Guías de aprendizaje

| Semana | Tema | Notebook | Abrir en Colab |
|---|---|---|---|
| 2 | Aprendizaje supervisado: modelos de regresión y clasificación, interpretabilidad con SHAP y predicción de abandono (churn) | `Guia_Aprendizaje_supervisado_modelos_de_regresion_y_clasificacion_SHAP.ipynb` | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nicolasaraque77/analitica-decisiones/blob/main/notebooks/Guia_Aprendizaje_supervisado_modelos_de_regresion_y_clasificacion_SHAP.ipynb) |
| 3 | Aprendizaje no supervisado: segmentación de clientes con K-Means, visualización con PCA y explicación de segmentos con SHAP | `Guia_Aprendizaje_No_Supervisado_Patrones_ocultos_SHAP.ipynb` | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nicolasaraque77/analitica-decisiones/blob/main/notebooks/Guia_Aprendizaje_No_Supervisado_Patrones_ocultos_SHAP.ipynb) |
| 4 | Aprendizaje automático en la práctica: reducción dimensional (PCA), comparación de modelos de clasificación y segmentación, y bonus de redes neuronales | `Guia_Aprendizaje_automatico_en_la_practica_Reduccion_dimensional_y_modelos_de_clasificacion.ipynb` | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nicolasaraque77/analitica-decisiones/blob/main/notebooks/Guia_Aprendizaje_automatico_en_la_practica_Reduccion_dimensional_y_modelos_de_clasificacion.ipynb) |

Cada notebook comienza con el **objetivo de análisis** de la semana, presenta un objetivo al inicio de cada bloque y termina con **conclusiones y recomendaciones de negocio**.

> **No es necesario programar.** El código ya está construido; el trabajo del estudiante es ejecutar, interpretar los resultados y tomar decisiones con ellos.

## Cómo ejecutar los notebooks

### Opción 1 · Google Colab (recomendada, sin instalar nada)

1. Haz clic en el botón **Abrir en Colab** del notebook que quieras usar.
2. En Colab, elige **Entorno de ejecución → Ejecutar todas** (*Runtime → Run all*).
3. Los datos y las imágenes se cargan directamente desde este repositorio; no necesitas subir archivos.
4. Si quieres guardar tus cambios, usa **Archivo → Guardar una copia en Drive**.
5. Los archivos que exporta el notebook (por ejemplo, los `PBI_*.csv`) quedan en el panel **Archivos** de Colab (ícono de carpeta, a la izquierda). Para descargarlos: clic derecho → **Descargar**. Ese espacio se borra al cerrar la sesión.

### Opción 2 · Anaconda o VS Code (en tu computadora)

1. Descarga el repositorio con el botón verde **Code → Download ZIP** y descomprímelo.
2. Abre el notebook en Jupyter (Anaconda Navigator) o en VS Code.
3. Instala las librerías que falten ejecutando en una celda del notebook:

   ```
   %pip install xgboost shap
   ```

4. Haz clic en **Restart** y luego en **Run All** para ejecutar el notebook de principio a fin.

### Librerías utilizadas

`pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn` · `xgboost` · `shap`

Algunas celdas tardan varios minutos porque entrenan varios modelos; es normal.

## Datos

La carpeta `datos/` contiene las 7 tablas de Olist que utilizan los notebooks:

| Archivo | Contenido |
|---|---|
| `olist_orders_dataset.csv` | Pedidos: estado y fechas de compra, aprobación, envío y entrega |
| `olist_order_items_dataset.csv` | Productos de cada pedido, precio y flete |
| `olist_customers_dataset.csv` | Clientes y su ubicación |
| `olist_order_reviews_dataset.csv` | Reseñas y calificación de 1 a 5 estrellas |
| `olist_order_payments_dataset.csv` | Medio de pago, cuotas y valor pagado |
| `olist_products_dataset.csv` | Categoría, dimensiones y peso de los productos |
| `olist_sellers_dataset.csv` | Vendedores y su ubicación |

En conjunto reúnen cerca de 99.000 pedidos realizados en Brasil entre 2016 y 2018.

## Power BI

La carpeta `powerbi/` contiene los tableros del curso y los archivos CSV que exportan los notebooks (prefijo `PBI_`) para alimentarlos. Para replicar un tablero:

1. Ejecuta el notebook de la semana correspondiente; al final genera los archivos `PBI_*.csv`.
2. Abre el archivo de Power BI y, si es necesario, actualiza la ruta de los datos en **Transformar datos → Configuración de origen de datos**.
3. Haz clic en **Actualizar**.

## Fuente de los datos y licencia

Los datos provienen del **Brazilian E-Commerce Public Dataset by Olist**, publicado en Kaggle por Olist con licencia **CC BY-NC-SA 4.0** (uso no comercial, con atribución y compartiendo bajo la misma licencia):
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Los materiales de este repositorio tienen fines exclusivamente académicos.
