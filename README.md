# Análisis de Ventas Globales y Comportamiento del Consumidor 📊

Este proyecto consiste en un Análisis Exploratorio de Datos (EDA) realizado sobre un conjunto de datos de ventas de una empresa con presencia internacional. El objetivo principal es identificar patrones de consumo por género, evaluar la rentabilidad por categoría y entender la relación entre la demografía del cliente y su satisfacción.

## 📋 Contenido del Proyecto

* SP_10_FTI_ventas.ipynb: Notebook de Jupyter con el proceso de limpieza, transformación y visualización.
* ventasEmpresa.csv: Dataset original con 2,000 registros de transacciones.

## 🛠️ Tecnologías Utilizadas

* Python 3.11
* Pandas: Manipulación y limpieza de datos.
* Matplotlib & Seaborn: Visualizaciones estadísticas y gráficos interactivos.
* NumPy: Operaciones matemáticas avanzadas.

## 📊 Análisis Realizados
1. Análisis Financiero

Se evaluó la salud económica del negocio mediante:

* Margen de Beneficio: Calculado para cada transacción para identificar productos estrella.

$$
\text{Recall} = \frac{\text{Ganancia Total}}{\text{Ingreso Total}} X 100
$$


$$
\text{Ticket Promedio} = \frac{\sum \text{Ingresos Totales}}{\text{N° de Pedidos}}
$$

2. Segmentación Geográfica y de Género

Cruzamos las categorías de productos con los países y el género para detectar nichos de mercado:

* Japón: Alta inclinación de los hombres hacia la categoría de Tecnología.

* Francia: Los hombres lideran compras en Muebles, mientras que las mujeres prefieren Ropa.

* España: Las mujeres son las principales consumidoras de Tecnología.

* USA: Fuerte presencia femenina en las categorías de Ropa y Cosméticos.

3. Correlación y Satisfacción

Se analizó si factores como la Edad del Cliente influyen en la Valoración del Producto mediante coeficientes de correlación de Pearson y matrices de calor (heatmaps).

## 💡 Hallazgos Principales (Insights)

* En Japón: Los hombres principalmente compran Tecnología , mientras que en las demás categorias no hay una diferencia relevante, la mepresa puede usar esta infomacion para mejorar la distribucion de los productos o si piensa expandir y abrir nuevas tiendas puede iniciar campañas con esta categoría.

* En Francia: Las hombres son los principales compradores de muebles y las mujeres son las principales compradoras de la categoría Ropa por lo que es recomendable en ese pais abrir nuevas tiendas en ese rubro.

* En España: La mujeres son la principales compradoras de la categoría tecnología.

* En USA : Las Damas son la principales compradoras de la categoría ropa y cosméticos.

---

## 🚀 Cómo ejecutar el proyecto

1. Clona este repositorio.
2. Asegúrate de tener instalado Python y las librerías necesarias:

``` Bash
pip install pandas matplotlib seaborn
```

3. Abre el archivo `SP_10_FTI_ventas.ipynb` en tu entorno preferido (Jupyter, VS Code o Google Colab).

4. Ejecuta las celdas en orden para reproducir los análisis y gráficas.