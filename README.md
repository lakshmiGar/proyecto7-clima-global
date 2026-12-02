# Proyecto 7: Clima Global

Análisis de temperaturas diarias de ciudades de todo el mundo usando **Apache Spark (PySpark)**. El proyecto limpia el dataset, calcula promedios anuales, clasifica las temperaturas por categoría, genera un ranking de ciudades por año y responde una pregunta con Spark SQL.

## Integrantes

- Lakshmi García Cervantes
- Ariel López Miranda
- Axel Vladimir Arteaga Salvador

## Dataset

Se utiliza `city_temperature.csv`, que contiene la temperatura promedio diaria por ciudad. Las columnas principales son `Region`, `Country`, `State`, `City`, `Month`, `Day`, `Year` y `AvgTemperature`.

- Las temperaturas están en grados Fahrenheit.
- El valor `-99` indica dato faltante.
- El archivo original tiene 2,906,327 filas.

El notebook lo descarga automáticamente desde:
https://github.com/josepgarcia/datos/raw/main/city_temperature.csv.zip

## Contenido del repositorio

- `climaGlobal.ipynb`: notebook con todo el desarrollo del proyecto.
- `README.md`: este archivo.
- `DATOS/`: carpeta que se crea al ejecutar la primera celda con el dataset descargado.

## Requisitos

- Python 3.9 o superior
- Java 8, 11 o 17 (requerido por Spark)
- PySpark
- Jupyter Notebook o JupyterLab
- `wget` y `unzip` disponibles en la terminal

Instalación de dependencias de Python:

```bash
pip install pyspark jupyter
```

## Cómo ejecutarlo

1. Clona el repositorio:

```bash
git clone https://github.com/lakshmiGar/proyecto7-clima-global.git
cd proyecto7-clima-global
```

2. Abre el notebook:

```bash
jupyter notebook climaGlobal.ipynb
```

3. Ejecuta las celdas en orden. La primera descarga y descomprime el dataset, la segunda inicia la sesión de Spark en modo local (`local[*]`, 2 GB de memoria para el driver y 8 particiones de shuffle).

## Actividades desarrolladas

**1. Carga y limpieza.** Se eliminan los registros con `AvgTemperature = -99`, los años anteriores a 1995, los días con valor menor a 1 y los duplicados. El resultado se guarda en caché para acelerar las consultas siguientes.

**2. Agregación anual.** Temperatura media por país y año, redondeada a dos decimales.

**3. Categorías de temperatura.** Cada registro se clasifica según su valor en °F:

| Categoría | Criterio |
| --- | --- |
| Muy caluroso | mayor a 86 °F |
| Templado | de 68 °F a 86 °F |
| Frío | menor a 68 °F |

**4. Ranking anual de ciudades.** Se calcula la temperatura media por ciudad y año, conservando solo las ciudades con suficientes días registrados (al menos 300 días por año y 100 para 2020, que tiene datos incompletos). Con una función de ventana particionada por año (`Window.partitionBy("Year")`) se obtiene el top 5 de cada año, de modo que el ranking se reinicia correctamente en cada uno.

**5. Consulta con Spark SQL.** Mediante una vista temporal y una CTE se calcula la temperatura media mensual de cada país, y de ahí el mes más frío, el más caluroso y la variación entre ambos.

## Resultado destacado

El país con mayor variación de temperatura entre su mes más frío y su mes más caluroso es **Mongolia**.
## Conclusiones

- El país con mayor variación de temperatura entre su mes más frío y su mes más caluroso es **Mongolia**.
- La limpieza fue clave: se eliminaron los registros con -99 (dato faltante), los años anteriores a 1995 y los duplicados antes de calcular cualquier promedio.
- El ranking anual se reinicia correctamente en cada año gracias a `Window.partitionBy("Year")`.
- Las categorías (Muy caluroso, Templado, Frío) permitieron clasificar todos los registros y comparar ciudades de climas muy distintos.
- El análisis se hizo con PySpark sobre 2,906,327 registros diarios de temperatura por ciudad.

## Tecnologías

- Python
- Apache Spark / PySpark (DataFrames, funciones de ventana y Spark SQL)
- Jupyter Notebook
