# 
## 
### Vista de todas las etinas con la cantidad de personas por etnias
`select etnia, count(etnia) 
AS "Total de personas"`

`from practicum.persona`

`group by etnia;`



### Edad promedio de etnia (usando cast)
`select etnia, CAST(avg(edad) AS UNSIGNED) AS "Edad promedio"`

`from practicum.persona`

`group by etnia;`



### Conteo de union libre por tipo de etnia
`select etnia, estado_civil, count(estado_civil) AS "Personas casadas"`

`from practicum.persona`

`where estado_civil = "Union libre"`

`group by etnia`

`order by etnia desc;`



### Grafico de cantidad de hombres y mujeres
`SELECT genero, count(*) as "Total"`

`FROM practicum.persona`

`GROUP BY genero;`



### Cantidad de encuestados en la provincia de loja 
`SELECT p.nombreProvincia, count(*)`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA';`



### condicion actividad en la provincia de Loja
`Select condicion_actividad, count(*)`

`FROM practicum.persona e`

`JOIN practicum.provincia p ON (e.provincia = p.provincia)`

`WHERE p.nombreProvincia = 'LOJA'`

`group by condicion_actividad`

`order by condicion_actividad;`



### Rama de actividad con su ingreso laboral promedio
`select rama_actividad, avg((ingreso_laboral)) AS salario_Promedio`

`from practicum.persona`

`group by rama_actividad;`




### Grupo ocupacion con ingreso laboral promedio
`select grupo_ocupacion, avg((ingreso_laboral))AS salario_Promedio`

`from practicum.persona`

`group by grupo_ocupacion`

`order by grupo_ocupacion desc;`



### Nivel de educativo por etnia
`select etnia, nivel_de_instruccion, count(nivel_de_instruccion) AS "Nivel educativo"`

`from practicum.persona`

`where etnia = "Indigena"`

`group by nivel_de_instruccion`

`order by nivel_de_instruccion desc;`



### Promedio de edad de los encuestados segun el genero 
`SELECT genero, cast(round(avg(edad)) as UNSIGNED) as edad`

`from practicum.persona`

`group by genero;`