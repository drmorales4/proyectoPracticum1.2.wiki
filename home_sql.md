
# _**Universidad Tecnica Particular de loja**_
![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/logo1_UTPL.jpg)
## Ciencias de la Computacion
## Practicum 1.2
## Proyecto Segundo Bimestre

## Integrantes:

### Nohelia Ludeña
### Ricardo Freire
### Daniel Medina
### David Morales 

## Período académico abril 2020 – agosto 2020 
## Loja - Ecuador






# Objetivos 

## Objetivos generales: ​

* Creación de una base de datos usando las herramientas propuestas .​

* Analizar los datos de la misma. ​

## Objetivos específicos​

* Modelados de la base de datos.​

* Utilizar las herramientas MySQL server, wordbench, apache spark, zeppelin.





# Introducción
Para este proyecto de Practicum 1.2 se nos solicitó la creación de una base de datos usando Mysql y su respectivo análisis, para ello se nos dio un base de datos en formato csv “Datos_ENEMDU_PEA_v2” perteneciente a una encuesta del año 2015 hasta el 2019, conteniendo atributos como id_Persona, anio, mes, provincial, cantón, area, genero, edad, estado_civil, nivel_de_instruccion, etnia, ingreso_laboral, condicion_actividad, sectorización, grupo_ocupacion,  rama_actividad, factor_expansion, todo los datos recogidos por la encuesta antes mencionada, todos estos datos tuvieron que ser ingresados en la base anteriormente mencionada.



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

