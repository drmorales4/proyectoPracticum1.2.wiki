> > # _**Universidad Tecnica Particular de loja**_
> > > > > > > > ![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/logo1_UTPL.jpg)
> > > > > ## Ciencias de la Computacion
> > > > > >## Practicum 1.2
> > > > > ## Proyecto Segundo Bimestre

> > > > > > > > > ## Integrantes:

> > > > > > > > ### * Nohelia Ludeña
> > > > > > > > ### * Ricardo Freire
> > > > > > > > ### * Daniel Medina
> > > > > > > > ### * David Morales 

> ## Período académico abril 2020 – agosto 2020 
> > > > > > > > > ## Loja - Ecuador
> 

# MySQL

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/mysql_logo.jpg)

MySQL es un sistema de gestión de base de datos de código abierto, basado en lenguaje de consulta estructurado (SQL) para bases de datos relacionales, como también para administrar todos estos datos sin apenas complicaciones gracias a su interfaz visual y a todas las opciones y herramientas de las que dispone. Así, MySQL no es más que una aplicación que permite gestionar archivos llamados de bases de datos.

Desarrollado originalmente por MySQL AB, fue adquirida por Sun MicroSystems en 2008 y esta su vez comprada por Oracle Corporation en 2010, la cual ya era dueña de un motor propio InnoDB para MySQL.

MySQL es un sistema de gestión de bases de datos que cuenta con una doble licencia. Por una parte es de código abierto, pero por otra, cuenta con una versión comercial gestionada por la compañía Oracle.

## Características de MySQL
1. Arquitectura Cliente y Servidor: MySQL basa su funcionamiento en un modelo cliente y servidor. Es decir, clientes y servidores se comunican entre sí de manera diferenciada para un mejor rendimiento.

2. Compatibilidad con SQL: SQL es un lenguaje generalizado dentro de la industria. Al ser un estándar MySQL ofrece plena compatibilidad por lo que si has trabajado en otro motor de bases de datos no tendrás problemas en migrar a MySQL.

3. Vistas: Desde la versión 5.0 de MySQL se ofrece compatibilidad para poder configurar vistas personalizadas del mismo modo que podemos hacerlo en otras bases de datos SQL. En bases de datos de gran tamaño las vistas se hacen un recurso imprescindible.

4. Procedimientos almacenados: MySQL posee la característica de no procesar las tablas directamente sino que a través de procedimientos almacenados es posible incrementar la eficacia de nuestra implementación.

5. Desencadenantes: MySQL permite además poder automatizar ciertas tareas dentro de nuestra base de datos. En el momento que se produce un evento otro es lanzado para actualizar registros o optimizar su funcionalidad.

6. Transacciones: Una transacción representa la actuación de diversas operaciones en la base de datos como un dispositivo. El sistema de base de registros avala que todos los procedimientos se establezcan correctamente o ninguna de ellas.

## Ejemplo de creación de una base de datos Mysql 

Con Mysql Wordbench podemos crear una scrip para implementar las tablas requeridas.

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/mysqlword.PNG)

Creación de las tablas. 

Necesitamos una tabla temporal para distribuir los datos de mejor manera en la base de datos:

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/temporal.PNG)

Se necesitaron tablas cantón y provincia para complementar las base de datos su creación es de la siguiente manera.

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/cantonyprovincia.PNG)

También se necesito la creación del tabla personas con sus respectivas claves primarias y foráneas.

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/persona.PNG)

Por ultimo nos vimos con un problema que era separa algunas columnas como por ejemplo el de tabla personas ya que se veía `1- Zamora` para la base de datos modificamos la misma para que quedara `zamora` solamente, utilizamos un Cast para modificar la misma columna provincias, este método sql es algo largo:

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/usoCast.PNG)

Los insert son bastante simples, se puede hacer de la siguiente manera:

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/insett.PNG) 

El uso de xampp para inserta todos los datos del archivo CSV, este proceso duro un par de horas este puede ser diferente según el tamaño de la base de datos, esto se realizo por que mysql daba errores al insertar los datos de forma normal, por este motivo xampp fue nuestra mejor opción aquie un ejemplo de como se insertaron los datos de csv la tabla temporal:

![](https://github.com/drmorales4/proyectoPracticum1.2/blob/master/images/importar.PNG)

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

 

# Resilient Distributed Datasets (RDD)

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/rdd1.png)

Uno de los pilares base de Apache Spark, los Resilient Distributed Datasets (RDD), se tratan de datasets tolerantes a fallos, capaces de operar en paralelo (esta es la razón por la que son uno de los pilares base de Spark, ya que Spark, se basa principalmente en procesos paralelizados). 

### Características
* Los RDD son un tipo de estructura de Spark
* No son mutables, es decir, si deseamos realizar una operación sobre un RDD, tendremos obligatoriamente que generar uno nuevo (Para evitar problemas de ineficiencia no se crean copias de los datos, si no grafos tipo DAG, que almacenan todas las funciones de edición sobre un RDD).
* Los RDD están particionados en los distintos nodos del clúster, ya que Apache Spark se suele instalar en un clúster o conjunto de máquinas, por lo que esos RRDs se encuentran distribuidos sobre esas máquinas. Con ello se consigue la tolerancia a fallos, porque si falla una máquina tenemos el fichero en otras máquinas.