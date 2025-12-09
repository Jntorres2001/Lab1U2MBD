#  Laboratorio de Análisis de Datos con PySpark

**Autor:** Jennifer Torres\
**Curso:** Big Data\
**Archivo:** README.md

------------------------------------------------------------------------

##  1. Introducción

Este proyecto utiliza **PySpark** para la lectura, manipulación y
análisis de datos en un entorno Jupyter Notebook.\
El objetivo es demostrar el uso de RDDs, DataFrames y operaciones
básicas de análisis.

------------------------------------------------------------------------

##  2. Configuración Inicial

Antes de comenzar, se crea la sesión Spark:

``` python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .master("local") \
    .appName("ProyectoPySpark") \
    .getOrCreate()

sc = spark.sparkContext
sc.setLogLevel("ERROR")
```

------------------------------------------------------------------------

##  3. Carga de Datos

Lectura de archivos almacenados en **/home/jovyan/data/**:

``` python
rdd_paises = sc.textFile("/home/jovyan/data/paises.csv")
df_paises = spark.read.csv("/home/jovyan/data/paises.csv", header=True, inferSchema=True)
```

------------------------------------------------------------------------

##  4. Transformaciones y Acciones

Ejemplos utilizados:

### ✔ Transformaciones

-   map()\
-   filter()\
-   flatMap()\
-   reduceByKey()

### ✔ Acciones

-   take()\
-   count()\
-   collect()

------------------------------------------------------------------------

##  5. Resultados

Se generaron conteos, limpiezas y visualizaciones simples de los datos
mediante el uso de RDDs y DataFrames.\
El procesamiento demuestra el manejo correcto del entorno Big Data.

------------------------------------------------------------------------

##  6. Conclusiones

-   PySpark permite manejar grandes volúmenes de datos de manera
    eficiente.\
-   Las transformaciones y acciones ofrecen un control detallado sobre
    el flujo de datos.\
-   El trabajo demuestra dominio en la ejecución del pipeline de datos.

------------------------------------------------------------------------

##  7. Recomendaciones

1.  Mantener el código organizado.\
2.  Documentar cada celda del notebook.\
3.  Usar nombres de variables claros.\
4.  Comentar transformaciones complejas.\
5.  Validar rutas de archivos antes de ejecutarlos.

------------------------------------------------------------------------

##  8. Referencias

-   Spark Apache Documentation: https://spark.apache.org/docs/latest/\
-   PySpark API Docs: https://spark.apache.org/docs/latest/api/python/\
-   Dataset fuente: proporcionado en clase.
