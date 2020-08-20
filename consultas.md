# 
## 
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