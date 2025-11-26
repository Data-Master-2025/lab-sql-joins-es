![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# LAB | SQL Joins

<details>
  <summary>
   <h2>Objetivos de Aprendizaje</h2>
  </summary>

Este laboratorio te permite practicar y aplicar los conceptos y técnicas enseñados en clase.

Al completar este laboratorio, podrás:

* Usar SQL joins para combinar datos de múltiples tablas, como inner, outer, left, right o self-joins.

  <br>
  <hr> 

</details>

<details>
  <summary>
   <h2>Requisitos Previos</h2>
  </summary>

Antes de comenzar este laboratorio, deberías haber aprendido sobre:

* Cláusulas SELECT, FROM, ORDER BY, LIMIT, WHERE, GROUP BY y HAVING. Palabras clave DISTINCT y AS.
* Funciones integradas de SQL como COUNT, MAX, MIN, AVG, ROUND, DATEDIFF o DATE_FORMAT.
* Uso de JOIN para combinar datos de múltiples tablas.

  <br>
  <hr> 

</details>

## Introducción

¡Bienvenido al laboratorio de SQL Joins!

En este laboratorio, trabajarás con la base de datos [Sakila](https://dev.mysql.com/doc/sakila/en/) sobre alquileres de películas. Específicamente, practicarás cómo realizar joins en múltiples tablas en SQL. Unir múltiples tablas es un concepto fundamental en SQL que te permite combinar datos de distintas tablas para responder consultas complejas. Además, también practicarás cómo usar funciones agregadas para calcular estadísticas resumidas sobre tus datos combinados.

## Desafío - Uniendo múltiples tablas

Escribe consultas SQL para realizar las siguientes tareas usando la base de datos Sakila:

1. Listar el número de películas por categoría.
2. Recuperar el ID de la tienda, la ciudad y el país para cada tienda.
3. Calcular los ingresos totales generados por cada tienda en dólares.
4. Determinar el tiempo promedio de duración de las películas para cada categoría.

**Bonus**:

5. Identificar las categorías de películas con el mayor tiempo promedio de duración.
6. Mostrar las 10 películas más alquiladas en orden descendente.
7. Determinar si "Academy Dinosaur" puede ser alquilada en la Tienda 1.
8. Proporcionar una lista de todos los títulos distintos de películas, junto con su estado de disponibilidad en el inventario. Incluye una columna indicando si cada título está 'Available' o 'NOT available'. Ten en cuenta que hay 42 títulos que no están en el inventario, y esta información puede obtenerse usando una sentencia `CASE` combinada con `IFNULL`.

Aquí tienes algunos consejos para ayudarte a completar el laboratorio con éxito:

***Tip 1***: Este laboratorio implica joins con múltiples tablas, lo cual puede ser desafiante. Tómate tu tiempo y sigue los pasos que discutimos en clase:

* Asegúrate de entender las relaciones entre las tablas en la base de datos. Esto te ayudará a determinar qué tablas unir y qué columnas usar en tus joins.
* Identifica una columna común para ambas tablas para usar en la sección `ON` del join. Si no existe una columna común, puede que necesites añadir otra tabla con una columna compartida.
* Decide qué tabla quieres usar como tabla izquierda (inmediatamente después de `FROM`) y cuál será la tabla derecha (inmediatamente después de `JOIN`).
* Determina de qué tabla deseas incluir todos los registros. Esto te ayudará a decidir qué tipo de `JOIN` usar. Si quieres todos los registros de la primera tabla, usa un `LEFT JOIN`. Si quieres todos los de la segunda tabla, usa un `RIGHT JOIN`. Si quieres registros solo donde ambas tablas coinciden, usa un `INNER JOIN`.
* Usa alias de tablas para que tus consultas sean más fáciles de leer y entender. Esto es especialmente importante cuando trabajas con múltiples tablas.
* Escribe la consulta.

***Tip 2***: Divide el problema en partes más pequeñas y manejables. Por ejemplo, podrías comenzar escribiendo una consulta que recupere datos de solo dos tablas antes de añadir tablas adicionales al join. Prueba tus consultas a medida que avanzas y revisa el resultado cuidadosamente para asegurarte de que coincide con lo que esperabas. Este proceso lleva tiempo, así que sé paciente y construye tu consulta paso a paso de manera incremental.

## Requisitos

* Haz un fork de este repositorio
* Clónalo en tu máquina

## Comenzando

Completa los desafíos de este readme en un archivo `.sql`.

## Entrega

* Al terminar, ejecuta los siguientes comandos:

```bash
git add .
git commit -m "Solved lab"
git push origin master
```

* Pega el enlace de tu laboratorio en el Student Portal.