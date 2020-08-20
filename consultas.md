# 
## 
### Vista de todas las etinas con la cantidad de personas por etnias
`select etnia, count(etnia) AS "Total de personas"`

`from practicum.persona`

`group by etnia;`

