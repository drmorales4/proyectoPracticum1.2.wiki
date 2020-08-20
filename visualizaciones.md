# 
## 

# Apache Spark

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/spark_logo.png)

Es un sistema computacional de clústeres abiertos, motor de análisis unificado, ultrarrápido para Big Data y Machine Learning. Es un motor ultrarrápido para el almacenamiento, procesamiento y análisis de grandes volúmenes de datos. Es de código abierto y se encuentra gestionado por la Apache Software Foundation.
Apache Spark es un framework de programación para procesamiento de datos distribuidos diseñado para ser rápido y de propósito general. Como su propio nombre indica, ha sido desarrollada en el marco del proyecto Apache, lo que garantiza su licencia Open Source. Es un motor de procesamiento distribuido responsable de orquestar, distribuir y monitorizar aplicaciones que constan de múltiples tareas de procesamiento de datos sobre varias máquinas de trabajo, que forman un cluster.

## Componentes
1. Spark SQL: Permite acceder a los datos de manera estructurada. También facilita la integración de Spark con Hive, ODBC, JDBC y herramientas de business intelligence.
2. Spark Streaming: Brinda soporte para el procesamiento de datos en tiempo real. Esto mediante un sistema de empaquetamiento de pequeños lotes.
3. MLlib – Machine Learning Library: Ofrece una biblioteca de algoritmos muy potentes de machine learning.
4. GraphX: Proporciona una API de procesamiento gráfico para computación paralela de grafos.

## Funciones
Permiten a usuarios con diferentes backgrounds poder utilizarlo. Incluye APIs de Python, Java, Scala, SQL y R, con funciones integradas y en general una performance razonablemente buena en todas ellas.

Permite trabajar con datos más o menos estructurados (RDDs, dataframes, datasets) dependiendo de las necesidades y preferencias del usuario.
Además, como hemos ido viendo a lo largo del post, se integra de manera muy cómoda con otras herramientas Big Data, en especial aquellas procedentes del proyecto Apache.

En particular, como era de esperar, cabe destacar la integración con Hadoop: Spark puede ejecutarse en clusters Hadoop y acceder a los datos almacenados en HDFS y otras fuentes de datos de Hadoop (Cassandra, Hbase, Kafka…).

# ¿Que es Dataset?
Es un conjunto de datos que a menudo se encuentran tabulados, su representación es similar a la de una matriz (únicamente en datos estructurados), es decir, es representado por filas y columnas, también es similar a una tabla de una base de datos (tipo relacional).

Cada fila representa un registro del dataset (pueden contener o no un identificador) y las columnas actúan como variables de un dataset que describen a ese registro, por ejemplo, en un entorno bancario tendríamos a la fila o cliente 1, y las columnas o variables que describieran información personal del cliente (Nombre, Apellidos, número de hijos, saldo actual…)

Su principal diferencia con una matriz es que una matriz es estrictamente numérica y un dataset puede contener otro tipo de información como números enteros, decimales o caracteres.


# ¿Que es Dataframe?
Es la estructura de datos más común en cuando realizamos cualquier análisis estadístico, ya que nos permite tomar muy fácilmente tomar una muestra de los datos y convertir archivos como .csv, .xml o. json entre otros como dataframe.

### Principales lenguajes de programación de Dataframes
Los principales lenguajes de programación en manipulación de dataframes son Python y R, siendo los dataframes un tipo de clase especial de este último lenguaje. Por lo general, se almacenarán en memoria para ser accesibles y poder realizar operaciones sobre ellos.

Como podemos comprobar, ya podemos ver las principales diferencias entre los dataset los dataframe, los dataset pueden estar almacenados en repositorios, archivos o en disco, y los dataframe por lo general se guardan en memoria RAM, son obtenidos a través de los dataset.

En la siguiente imagen se pude observar un ejemplo de la estructura de un dataframe:

![](https://d2xtbylwu97mzb.cloudfront.net/blog/tecnologia/wp-content/uploads/2019/06/estructura-de-un-dataframe-300x263.jpg?x44482)

 # Análisis exploratorio de datos
El análisis exploratorio de datos (EDA: Exploratory Data Analysis) o estadística descriptiva es un paso previo e imprescindible a la hora de comprender los datos con los que se va a trabajar y altamente recomendable para una correcta metodología de investigación. Es el tratamiento estadístico al que se someten las muestras recogidas durante un proceso de investigación en cualquier campo científico.

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/eda1.jpg)

## Para que Sirve
El objetivo de este análisis es explorar, describir, resumir y visualizar la naturaleza de los datos recogidos en las variables aleatorias del proyecto o investigación de interés, mediante la aplicación de técnicas simples de resumen de datos y métodos gráficos sin asumir asunciones para su interpretación.

Dicho análisis se basa en gráficos y estadísticos que permiten explorar la distribución identificando características tales como: valores atípicos o outliers, saltos o discontinuidades, concentraciones de valores, forma de la distribución, etc. Por otra parte, este análisis se puede realizar sobre todos los casos conjuntamente o de forma separada por grupos. En este último caso los gráficos y estadísticos permiten identificar si los datos proceden de una o varias poblaciones, considerando la variable que determina los grupos como factor diferenciador de las poblaciones. También permite comprobar, mediante técnicas gráficas y contrastes no paramétricos, si los datos han sido extraídos de una población con distribución aproximadamente normal.



# Análisis y visualización

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/analisis1.jpg)

La visualización de datos es la representación gráfica de información y datos, o es el proceso de búsqueda, interpretación, contraste y comparación de datos que permite un conocimiento en profundidad y detalle de los mismos de tal forma que se transformen en información comprensible para el usuario. Al utilizar elementos visuales como barras, cuadros, gráficos y mapas, etc. Las herramientas de visualización de datos proporcionan una manera accesible de ver y comprender tendencias, valores atípicos y patrones en los datos.

En el mundo del big data, las herramientas y tecnologías de visualización de datos son esenciales para analizar grandes cantidades de información y tomar decisiones basadas en los datos. Las visualizaciones de datos hechas correctamente ofrecen información clave sobre conjuntos de datos complicados de maneras que son significativas e intuitivas.

## Importancia
Por la forma en que las personas procesan la información, el uso de diagramas o gráficas para visualizar grandes cantidades de datos complejos es más fácil que verlos, por ejemplo, en hojas de cálculo o reportes.

Mediante el uso de representaciones gráficas de información de negocios, las empresas pueden ver grandes cantidades de datos de formas claras y cohesivas, y sacar conclusiones a partir de esa información. Y puesto que es considerablemente más rápido analizar información en formato gráfico que información en hojas de cálculo, las empresas pueden abordar problemas o responder a preguntas de una manera más oportuna.

## Ventajas y beneficios de visualización de datos
La visualización de datos es una alternativa de arte visual que atrae nuestra atención y la dirige hacia el mensaje. Cuando vemos un gráfico, rápidamente identificamos las tendencias y los valores atípicos. Si podemos observar la información, nos resulta más fácil asimilarla. 

La facilidad para interaccionar con la información, gráficos dinámicos, combinando colores, tamaños, mapas, en múltiples formas de visualización. 

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/visualizaciones1.PNG)

## Visualizaciones
### Vista de todas las etinas con la cantidad de personas por etnias
`select etnia, count(etnia) AS "Total de personas"`

`from practicum.persona`

`group by etnia;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/1.jpeg)

### Edad promedio de etnia (usando cast)
`select etnia, CAST(avg(edad) AS UNSIGNED) AS "Edad promedio"`

`from practicum.persona`

`group by etnia;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/2.jpeg)

### Conteo de union libre por tipo de etnia
`select etnia, estado_civil, count(estado_civil) AS "Personas casadas"`

`from practicum.persona`

`where estado_civil = "Union libre"`

`group by etnia`

`order by etnia desc;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/3.jpeg)

### Grafico de cantidad de hombres y mujeres
`SELECT genero, count(*) as "Total"`

`FROM practicum.persona`

`GROUP BY genero;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/4.jpeg)

### Cantidad de encuestados en la provincia de loja 
`SELECT p.nombreProvincia, count(*)`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA';`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/5.jpeg)

### condicion actividad en la provincia de Loja
`Select condicion_actividad, count(*)`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA'`

`group by condicion_actividad`

`order by condicion_actividad;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/6.jpeg)

### Rama de actividad con su ingreso laboral promedio
`select rama_actividad, avg((ingreso_laboral)) AS salario_Promedio`

`from practicum.persona`

`group by rama_actividad;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/7.jpeg)

### Grupo ocupacion con ingreso laboral promedio
`select grupo_ocupacion, avg((ingreso_laboral))AS salario_Promedio`

`from practicum.persona`

`group by grupo_ocupacion`

`order by grupo_ocupacion desc;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/8.jpeg)

### Nivel de educativo por etnia
`select etnia, nivel_de_instruccion, count(nivel_de_instruccion) AS "Nivel educativo"`

`from practicum.persona`

`where etnia = "Indigena"`

`group by nivel_de_instruccion`

`order by nivel_de_instruccion desc;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/9.jpeg)

### Promedio de edad de los encuestados segun el genero 
`SELECT genero, cast(round(avg(edad)) as UNSIGNED) as edad`

`from practicum.persona`

`group by genero;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/10.jpeg)

### Promedio de edad en la provincia de Loja segun el genero
`SELECT genero, round(avg(edad)) as "Promedio de edad en la pronvicia de Loja"`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA'`

`group by genero;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/11.jpeg)

### (sin titulo)
`SELECT genero, avg(CAST(ingreso_laboral AS UNSIGNED)) as promedio`

`from practicum.persona`

`group by genero;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/12.jpeg)

### (sin titulo)
`SELECT genero, avg(CAST(ingreso_laboral AS UNSIGNED)) as promedio`

`from practicum.persona`

`group by genero;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/13.jpeg)

### Promedio de ingreso laboral segun el genero en Loja
`SELECT genero, avg(CAST(ingreso_laboral AS UNSIGNED)) as "Promedio"`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA'`

`group by genero;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/14.jpeg)

### maximo de ingreso laboral segun el genero en Loja
`SELECT genero, max(CAST(ingreso_laboral AS UNSIGNED)) as "Maximo"`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA'`

`group by genero;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/15.jpeg)

### (sin titulo)
`Select condicion_actividad, min(CAST((ingreso_laboral) AS UNSIGNED)) as "Min", max(CAST((ingreso_laboral) AS UNSIGNED)) as "Max"`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA'`

`group by condicion_actividad`

`order by condicion_actividad;`

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/consultas/16.jpeg)

# 