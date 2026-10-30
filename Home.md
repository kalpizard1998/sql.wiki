
# SQL Tutorial (based on W3Schools)

Documentación en Markdown preparada para GitHub Wiki. Cubre la introducción a SQL, la sintaxis básica, las consultas de selección y filtrado, la modificación de datos, las funciones de agregación, los operadores, los `JOIN`, las operaciones de conjuntos, las subconsultas, las expresiones `CASE`, el manejo de `NULL`, los procedimientos almacenados, los comentarios y los operadores.

---

## Document Conventions

**Etiquetas usadas en el documento:**

- **Nota (W3Schools)** / **Tip (W3Schools)**: texto que proviene del contenido original.
- **Nota (añadida)** / **Importante (añadida)** / **Advertencia (añadida)** / **Ejemplo (añadido)**: aclaración añadida en esta documentación. No pertenece al original.
- **Limitación de Markdown**: funcionalidad de la página web que no puede reproducirse completamente en Markdown.

**Convenciones sobre el contenido:**

- Las explicaciones (conceptos) están en español.
- Los títulos, las palabras clave, los nombres de sentencias, cláusulas, funciones, tablas y columnas, los datos y las tablas se mantienen en inglés, tal como en el original.
- En el original, los marcadores de posición de las sintaxis (por ejemplo, *column_name*, *table_name*) aparecen en cursiva. En los bloques de código se muestran como texto plano.
- Los bloques de código SQL conservan el código del original sin modificaciones.
- **Tablas de demostración:** en el original, la misma tabla de ejemplo se repite en cada capítulo. Aquí las tablas idénticas se reúnen una sola vez en el [Appendix A](#appendix-a-demo-tables) y cada capítulo enlaza a ellas. Las tablas que difieren entre capítulos (otras filas, otras columnas, resultados) se mantienen en el capítulo correspondiente.
- **Secciones repetidas:** cuando una sección es idéntica en dos capítulos, se desarrolla una vez y el segundo capítulo remite al primero.

> **Limitación de Markdown:** en la página original, cada ejemplo tiene el botón **"Get your own SQL Server"** (enlace a <https://www.w3schools.com/sql/sql_server.asp>) y un editor interactivo ("Try it Yourself") que ejecuta la consulta y muestra el resultado en tiempo real. Los botones **Share** y el editor no pueden reproducirse en Markdown. Los resultados de ejecución no estaban incluidos en el contenido proporcionado, así que **no se reproducen ni se inventan**. Solo aparecen los resultados que el original muestra como tablas.

---

## Table of Contents

1. [Introduction to SQL](#1-introduction-to-sql)
2. [SQL Syntax](#2-sql-syntax)
3. [SQL SELECT Statement](#3-sql-select-statement)
4. [SQL SELECT DISTINCT Statement](#4-sql-select-distinct-statement)
5. [Operators in The WHERE Clause (fragment)](#5-operators-in-the-where-clause-fragment)
6. [SQL ORDER BY Keyword](#6-sql-order-by-keyword)
7. [SQL AND Operator](#7-sql-and-operator)
8. [SQL OR Operator](#8-sql-or-operator)
9. [SQL NOT Operator](#9-sql-not-operator)
10. [SQL INSERT INTO Statement](#10-sql-insert-into-statement)
11. [SQL NULL Values](#11-sql-null-values)
12. [SQL UPDATE Statement](#12-sql-update-statement)
13. [SQL DELETE Statement](#13-sql-delete-statement)
14. [SQL SELECT TOP, LIMIT and FETCH FIRST](#14-sql-select-top-limit-and-fetch-first)
15. [SQL Aggregate Functions](#15-sql-aggregate-functions)
16. [SQL MIN() Function](#16-sql-min-function)
17. [SQL MAX() Function](#17-sql-max-function)
18. [SQL COUNT() Function](#18-sql-count-function)
19. [SQL SUM() Function](#19-sql-sum-function)
20. [SQL AVG() Function](#20-sql-avg-function)
21. [SQL LIKE Operator](#21-sql-like-operator)
22. [SQL Wildcards](#22-sql-wildcards)
23. [SQL IN Operator](#23-sql-in-operator)
24. [SQL BETWEEN Operator](#24-sql-between-operator)
25. [SQL Aliases](#25-sql-aliases)
26. [SQL Joins](#26-sql-joins)
27. [SQL INNER JOIN](#27-sql-inner-join)
28. [SQL LEFT JOIN](#28-sql-left-join)
29. [SQL RIGHT JOIN](#29-sql-right-join)
30. [SQL FULL JOIN](#30-sql-full-join)
31. [SQL Self Join](#31-sql-self-join)
32. [SQL UNION Operator](#32-sql-union-operator)
33. [SQL UNION ALL Operator](#33-sql-union-all-operator)
34. [SQL GROUP BY Statement](#34-sql-group-by-statement)
35. [SQL HAVING Clause](#35-sql-having-clause)
36. [SQL EXISTS Operator](#36-sql-exists-operator)
37. [SQL ANY Operator](#37-sql-any-operator)
38. [SQL ALL Operator](#38-sql-all-operator)
39. [SQL SELECT INTO Statement](#39-sql-select-into-statement)
40. [SQL INSERT INTO SELECT Statement](#40-sql-insert-into-select-statement)
41. [SQL CASE Expression](#41-sql-case-expression)
42. [SQL NULL Functions](#42-sql-null-functions)
43. [SQL Stored Procedures](#43-sql-stored-procedures)
44. [SQL Comments](#44-sql-comments)
45. [SQL Operators](#45-sql-operators)
46. [Appendix A: Demo Tables](#appendix-a-demo-tables)
47. [Appendix B: Notes on the Original Content](#appendix-b-notes-on-the-original-content)

---

## 1. Introduction to SQL

### What is SQL?

SQL es un lenguaje estándar para acceder a bases de datos y manipularlas.

- SQL significa **Structured Query Language**.
- SQL permite acceder a bases de datos y manipularlas.
- SQL se convirtió en un estándar del **American National Standards Institute (ANSI)** en 1986, y de la **International Organization for Standardization (ISO)** en 1987.

### What Can SQL do?

- SQL puede ejecutar consultas (queries) contra una base de datos.
- SQL puede recuperar datos de una base de datos.
- SQL puede insertar registros en una base de datos.
- SQL puede actualizar registros en una base de datos.
- SQL puede eliminar registros de una base de datos.
- SQL puede crear nuevas bases de datos.
- SQL puede crear nuevas tablas en una base de datos.
- SQL puede crear *stored procedures* (procedimientos almacenados) en una base de datos.
- SQL puede crear *views* (vistas) en una base de datos.
- SQL puede establecer permisos sobre tablas, procedimientos y vistas.

### SQL is a Standard - BUT....

Aunque SQL es un estándar ANSI/ISO, existen diferentes versiones del lenguaje SQL.

Sin embargo, para ser compatibles con el estándar ANSI, todas soportan al menos los comandos principales (como `SELECT`, `UPDATE`, `DELETE`, `INSERT`, `WHERE`) de manera similar.

> **Nota (W3Schools):** La mayoría de los programas de bases de datos SQL también tienen sus propias extensiones propietarias, además del estándar SQL.

### Using SQL in Your Web Site

Para construir un sitio web que muestre datos de una base de datos, se necesita:

- Un programa de base de datos **RDBMS** (por ejemplo, MS Access, SQL Server, MySQL).
- Usar un lenguaje de scripting del lado del servidor, como PHP o ASP.
- Usar SQL para obtener los datos deseados.
- Usar HTML / CSS para dar estilo a la página.

> **Limitación de Markdown:** en el contenido proporcionado, tras esta sección hay un bloque vacío. Es posible que en la página original sea un elemento visual (imagen, diagrama o anuncio) que no pudo inspeccionarse. No se reproduce nada para no inventar contenido.

### RDBMS

**RDBMS** significa **Relational Database Management System** (Sistema de Gestión de Bases de Datos Relacionales).

RDBMS es la base de SQL y de todos los sistemas de bases de datos modernos, como MS SQL Server, IBM DB2, Oracle, MySQL y Microsoft Access.

Los datos en un RDBMS se almacenan en objetos de base de datos llamados **tables** (tablas). Una tabla es una colección de entradas de datos relacionadas y consta de **columns** (columnas) y **rows** (filas).

Observa la tabla "Customers" (ver [Customers](#customers)).

**Ejemplo:**

```sql
SELECT * FROM Customers;
```

Las columnas de la tabla "Customers" son: `CustomerID`, `CustomerName`, `ContactName`, `Address`, `City`, `PostalCode` y `Country`. Una **columna** es una entidad **vertical** en una tabla.

Un **record** (registro), también llamado **row** (fila), es cada entrada individual que existe en una tabla. Por ejemplo, hay **91 registros** en la tabla Customers anterior. Un registro es una entidad **horizontal** en una tabla.

> **Limitación de Markdown:** en la página original, este ejemplo es un editor interactivo que muestra la tabla completa con sus 91 registros. Aquí solo se reproducen las primeras 5 filas (ver [Appendix A](#customers)).

---

## 2. SQL Syntax

### SQL Statements

La mayoría de las acciones que se realizan sobre una base de datos se hacen con **SQL statements** (sentencias SQL).

Las sentencias SQL están formadas por palabras clave fáciles de entender.

La siguiente sentencia SQL selecciona todos los registros de la tabla "Customers":

**Ejemplo:** seleccionar todos los registros de la tabla Customers:

```sql
SELECT * FROM Customers;
```

### Database Tables

Una base de datos suele contener una o más tablas. Cada tabla se identifica por un nombre (por ejemplo, "Customers" u "Orders") y contiene registros (filas) con datos.

En este tutorial se usa la conocida base de datos de ejemplo **Northwind** (incluida en MS Access y MS SQL Server).

Selección de la tabla [**Customers**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos: ver [Appendix A](#customers).

La tabla contiene cinco registros (uno por cada cliente) y siete columnas (`CustomerID`, `CustomerName`, `ContactName`, `Address`, `City`, `PostalCode` y `Country`).

### Keep in Mind That...

- Las palabras clave de SQL **NO distinguen mayúsculas de minúsculas**: `select` es lo mismo que `SELECT`.

En este tutorial todas las palabras clave de SQL se escriben en mayúsculas.

### Semicolon after SQL Statements?

Algunos sistemas de bases de datos requieren un punto y coma al final de cada sentencia SQL.

El punto y coma es la forma estándar de separar cada sentencia SQL en los sistemas de bases de datos que permiten ejecutar más de una sentencia SQL en la misma llamada al servidor.

En este tutorial se usa punto y coma al final de cada sentencia SQL.

### Some of The Most Important SQL Commands

| Command | Description |
| :--- | :--- |
| `SELECT` | extracts data from a database |
| `UPDATE` | updates data in a database |
| `DELETE` | deletes data from a database |
| `INSERT INTO` | inserts new data into a database |
| `CREATE DATABASE` | creates a new database |
| `ALTER DATABASE` | modifies a database |
| `CREATE TABLE` | creates a new table |
| `ALTER TABLE` | modifies a table |
| `DROP TABLE` | deletes a table |
| `CREATE INDEX` | creates an index (search key) |
| `DROP INDEX` | deletes an index |

---

## 3. SQL SELECT Statement

### The SQL SELECT Statement

La sentencia `SELECT` se usa para seleccionar datos de una base de datos.

**Ejemplo:** devolver datos de la tabla Customers:

```sql
SELECT CustomerName, City FROM Customers;
```

### SELECT Syntax

```sql
SELECT column1, column2, ...
FROM table_name;
```

- *column1, column2, ...* son los **nombres de las columnas** de la tabla de la que se quieren seleccionar datos.
- *table_name* representa el **nombre de la tabla** de la que se quieren seleccionar datos.

### Demo Database

Tabla de demostración: [Customers](#customers).

### Select ALL Columns

Para seleccionar **TODAS** las columnas sin especificar cada nombre, se usa la sintaxis `SELECT *`:

**Ejemplo:** seleccionar todas las columnas de la tabla "Customers":

```sql
SELECT * FROM Customers;
```

---

## 4. SQL SELECT DISTINCT Statement

### The SQL SELECT DISTINCT Statement

La sentencia `SELECT DISTINCT` se usa para devolver solo valores **distintos** (únicos).

En una tabla, una columna puede contener varios valores duplicados, y a veces se quieren listar solo los valores únicos.

**Ejemplo:** seleccionar todos los países distintos (únicos) de la tabla "Customers":

```sql
SELECT DISTINCT Country FROM Customers;
```

### SELECT DISTINCT Syntax

```sql
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### SELECT Example Without DISTINCT

Si se omite la palabra clave `DISTINCT`, la sentencia SQL devuelve el valor de "Country" de **todos** los registros de la tabla "Customers":

```sql
SELECT Country FROM Customers;
```

### Count Distinct Values

Al usar la función `COUNT()` con la palabra clave `DISTINCT`, se puede contar el número de países únicos.

```sql
SELECT COUNT(DISTINCT Country) FROM Customers;
```

> **Nota (W3Schools):** `COUNT(DISTINCT column_name)` **no es compatible** con bases de datos Microsoft Access.

Solución alternativa (*workaround*) para MS Access:

```sql
SELECT Count(*) AS DistinctCountries
FROM (SELECT DISTINCT Country FROM Customers);
```

Más adelante en el tutorial se aprende más sobre la función `COUNT()` (ver [capítulo 18](#18-sql-count-function)).

---

## 5. Operators in The WHERE Clause (fragment)

> **Advertencia (añadida):** el contenido proporcionado **no incluye el capítulo "SQL WHERE Clause"**. Solo contiene el fragmento siguiente, que en el original aparece pegado al final del capítulo de `SELECT DISTINCT`. Se conserva como sección independiente. Ver el [Appendix B](#appendix-b-notes-on-the-original-content).

### Operators in The WHERE Clause

Se pueden usar otros operadores además del operador `=` para filtrar la búsqueda.

**Ejemplo:** seleccionar todos los clientes con un CustomerID mayor que 80:

```sql
SELECT * FROM Customers
WHERE CustomerID > 80;
```

---

## 6. SQL ORDER BY Keyword

### The SQL ORDER BY

La palabra clave `ORDER BY` se usa para ordenar el *result-set* (conjunto de resultados) de forma ascendente o descendente.

`ORDER BY` ordena el result-set de forma **ascendente (`ASC`) por defecto**.

**Ejemplo:** ordenar los productos del precio más bajo al más alto:

```sql
SELECT * FROM Products
ORDER BY Price;
```

### ORDER BY Syntax

```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1, column2, ... ASC|DESC;
```

### Demo Database

Tabla de demostración: [Products](#products).

### ORDER BY DESC

Para ordenar los registros de forma descendente se usa la palabra clave `DESC`.

**Ejemplo:** ordenar los productos del precio más alto al más bajo:

```sql
SELECT * FROM Products
ORDER BY Price DESC;
```

### Order Alphabetically

Para valores de tipo cadena (*string*), `ORDER BY` ordena los valores de la columna alfabéticamente.

**Ejemplo:** ordenar la columna ProductName alfabéticamente:

```sql
SELECT * FROM Products
ORDER BY ProductName;
```

### Alphabetically DESC

Para ordenar los valores de texto de una columna de forma descendente se usa la palabra clave `DESC`.

**Ejemplo:** ordenar la columna ProductName alfabéticamente en orden descendente:

```sql
SELECT * FROM Products
ORDER BY ProductName DESC;
```

### ORDER BY Several Columns

La siguiente sentencia SQL selecciona todos los clientes de la tabla "Customers" y los ordena por las columnas "Country" y "CustomerName".

Esto significa que primero ordena por Country y, si algunos registros tienen el mismo Country, los ordena por CustomerName:

```sql
SELECT * FROM Customers
ORDER BY Country, CustomerName;
```

### Combine ASC and DESC

La siguiente sentencia SQL selecciona todos los clientes de la tabla "Customers" y los ordena de forma **ASCENDENTE** por "Country" y **DESCENDENTE** por "CustomerName":

```sql
SELECT * FROM Customers
ORDER BY Country ASC, CustomerName DESC;
```

---

## 7. SQL AND Operator

### The SQL AND Operator

La cláusula `WHERE` puede contener uno o varios operadores `AND`.

El operador `AND` se usa para filtrar registros según más de una condición.

> **Nota (W3Schools):** el operador `AND` muestra un registro si **todas** las condiciones son TRUE.

La siguiente sentencia SQL selecciona todos los clientes de España cuyo nombre empieza con la letra 'G':

**Ejemplo:** seleccionar todos los clientes donde Country es "Spain" Y CustomerName empieza con la letra 'G':

```sql
SELECT *
FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%';
```

### AND Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND condition3 ...;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### All Conditions Must Be True

La siguiente sentencia SQL selecciona todos los clientes donde Country es "Brazil" Y City es "Rio de Janeiro" Y CustomerID es mayor que 50:

```sql
SELECT * FROM Customers
WHERE Country = 'Brazil'
AND City = 'Rio de Janeiro'
AND CustomerID > 50;
```

### AND vs. OR

- El operador `AND` muestra un registro si **todas** las condiciones son TRUE.
- El operador `OR` muestra un registro si **alguna** de las condiciones es TRUE.

### Combining AND and OR

También se pueden combinar los operadores `AND` y `OR`.

La siguiente sentencia SQL selecciona todos los clientes de España cuyo nombre empieza con "G" o con "R" (asegúrate de usar paréntesis para obtener el resultado correcto):

**Ejemplo:** seleccionar todos los clientes españoles cuyo nombre empieza con "G" o con "R":

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

Sin paréntesis, la sentencia SQL anterior devolvería todos los clientes de España cuyo nombre empieza con "G", *más* todos los clientes cuyo nombre empieza con "R", sin importar el valor de Country:

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';
```

---

## 8. SQL OR Operator

### The SQL OR Operator

La cláusula `WHERE` puede contener uno o más operadores `OR`.

El operador `OR` se usa para filtrar registros según más de una condición.

> **Nota (W3Schools):** el operador `OR` muestra un registro si **alguna** de las condiciones es TRUE.

La siguiente sentencia SQL selecciona todos los clientes de Alemania O España:

**Ejemplo:** seleccionar todos los clientes donde Country es "Germany" O "Spain":

```sql
SELECT *
FROM Customers
WHERE Country = 'Germany' OR Country = 'Spain';
```

### OR Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3 ...;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### At Least One Condition Must Be True

La siguiente sentencia SQL selecciona todos los clientes donde City es "Berlin", O CustomerName empieza con la letra "G", O Country es "Norway":

```sql
SELECT * FROM Customers
WHERE City = 'Berlin' OR CustomerName LIKE 'G%' OR Country = 'Norway';
```

### AND vs. OR / Combining AND and OR

El original repite en este capítulo, de forma idéntica, las secciones **"AND vs. OR"** y **"Combining AND and OR"** (con los mismos ejemplos con y sin paréntesis). Ver el [capítulo 7](#7-sql-and-operator).

---

## 9. SQL NOT Operator

### The NOT Operator

El operador `NOT` se usa en la cláusula `WHERE` para devolver todos los registros que **NO** cumplen los criterios especificados. Invierte el resultado de una condición: de verdadero a falso y viceversa.

La siguiente sentencia SQL selecciona todos los clientes que NO son de España:

**Ejemplo:** seleccionar solo los clientes que NO son de España:

```sql
SELECT * FROM Customers
WHERE NOT Country = 'Spain';
```

En el ejemplo anterior, el operador `NOT` se usa en combinación con el operador `=`.

El operador `NOT` también se usa en combinación con otros operadores para excluir datos, como:

- `NOT LIKE`
- `NOT BETWEEN`
- `NOT IN`
- `IS NOT NULL`
- `NOT EXISTS`

### NOT Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE NOT condition;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### The NOT LIKE Operator

El operador `NOT LIKE` se usa en la cláusula `WHERE` para excluir filas que coinciden con un patrón de caracteres especificado.

Hay dos comodines (*wildcards*) que se usan a menudo junto con `NOT LIKE`:

- Signo de porcentaje `%`: representa cero, uno o varios caracteres.
- Signo de guion bajo `_`: representa un solo carácter.

La siguiente sentencia SQL selecciona todos los clientes cuyo nombre NO empieza con la letra "A":

**Ejemplo:** seleccionar los clientes cuyo nombre no empieza con la letra 'A':

```sql
SELECT * FROM Customers
WHERE CustomerName NOT LIKE 'A%';
```

### The NOT BETWEEN Operator

El operador `NOT BETWEEN` se usa en la cláusula `WHERE` para seleccionar filas cuyo valor queda **fuera** de un rango inclusivo especificado.

`NOT BETWEEN` puede usarse con valores numéricos, de texto o de fecha.

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que NO está entre 10 y 60:

```sql
SELECT * FROM Customers
WHERE CustomerID NOT BETWEEN 10 AND 60;
```

### The NOT IN Operator

El operador `NOT IN` se usa en la cláusula `WHERE` para excluir filas que coinciden con cualquier valor de una lista especificada o del resultado de una subconsulta.

La siguiente sentencia SQL selecciona todos los clientes cuya City NO está en "Paris" ni "London":

```sql
SELECT * FROM Customers
WHERE City NOT IN ('Paris', 'London');
```

### NOT Greater Than

La condición "NOT Greater Than" se expresa con el operador `NOT` junto con el operador estándar mayor o igual que (`>=`).

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que no es mayor que 50:

```sql
SELECT * FROM Customers
WHERE NOT CustomerID > 50;
```

> **Nota (añadida):** el texto del original menciona `>=`, pero el ejemplo usa `>`. Ver el [Appendix B](#appendix-b-notes-on-the-original-content).

### NOT Less Than

La condición "NOT Less Than" se expresa con el operador `NOT` junto con el operador estándar menor o igual que (`<=`).

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que no es menor que 50:

```sql
SELECT * FROM Customers
WHERE NOT CustomerId < 50;
```

> **Nota (añadida):** el texto del original menciona `<=`, pero el ejemplo usa `<`. Ver el [Appendix B](#appendix-b-notes-on-the-original-content).

---

## 10. SQL INSERT INTO Statement

### The SQL INSERT INTO Statement

La sentencia `INSERT INTO` se usa para insertar nuevos registros en una tabla.

Hay dos maneras de escribir la sentencia `INSERT INTO`:

### Syntax 1

Especificar tanto los nombres de las columnas como los valores a insertar:

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

### Syntax 2

Si se insertan valores para **TODAS** las columnas de la tabla, se pueden omitir los nombres de las columnas.

Sin embargo, el orden de los valores debe ser el mismo que el orden de las columnas en la tabla:

```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

### Demo Database

Selección de la tabla [**Customers**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos de este capítulo (en este capítulo el original muestra los últimos registros):

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 89 | White Clover Markets | Karl Jablonski | 305 - 14th Ave. S. Suite 3B | Seattle | 98128 | USA |
| 90 | Wilman Kala | Matti Karttunen | Keskuskatu 45 | Helsinki | 21240 | Finland |
| 91 | Wolski | Zbyszek | ul. Filtrowa 68 | Walla | 01-012 | Poland |

### INSERT INTO Example

Aquí se insertan valores para **TODAS** las columnas de la tabla, por lo que se omiten los nombres de las columnas.

La siguiente sentencia SQL inserta un nuevo registro en la tabla "Customers":

```sql
INSERT INTO Customers
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```

El último registro de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 92 | Cardinal | Tom B. Erichsen | Skagen 21 | Stavanger | 4006 | Norway |

**¡Observa que no se insertó ningún número en el campo CustomerID!**

La columna CustomerID es un campo de [auto-increment](https://www.w3schools.com/sql/sql_autoincrement.asp) (autoincremento) y se genera automáticamente cuando se inserta un nuevo registro.

### Insert Data Only in Specific Columns

Aquí se insertan valores solo en algunas columnas específicas de la tabla.

La siguiente sentencia SQL inserta un nuevo registro, pero solo inserta datos en las columnas "CustomerName", "City" y "Country" (CustomerID se actualizará automáticamente):

```sql
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');
```

El último registro de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 92 | Cardinal | null | null | Stavanger | null | Norway |

### Insert Multiple Rows

Para insertar varias filas de datos se usa la misma sentencia `INSERT INTO`, pero con múltiples valores.

La siguiente sentencia SQL inserta tres nuevos registros en la tabla "Customers":

```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES
('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway'),
('Greasy Burger', 'Per Olsen', 'Gateveien 15', 'Sandnes', '4306', 'Norway'),
('Tasty Tee', 'Finn Egan', 'Streetroad 19B', 'Liverpool', 'L1 0AA', 'UK');
```

---

## 11. SQL NULL Values

### What is a NULL Value?

Si un campo de una tabla es opcional, es posible insertar o actualizar un registro sin añadir ningún valor a ese campo. De esta forma, el campo se guarda con un valor `NULL`.

Un valor `NULL` representa un dato desconocido, faltante o no aplicable en un campo de una base de datos. No es un valor en sí mismo, sino un marcador de posición que indica la ausencia de datos.

> **Nota (W3Schools):** un valor `NULL` es diferente de cero (0) o de una cadena vacía (''). Un campo con valor `NULL` es uno que se dejó en blanco al crear el registro.

### How to Test for NULL Values?

**No es posible** comprobar valores NULL con operadores de comparación como `=`, `<` o `<>`.

En su lugar hay que usar los operadores `IS NULL` e `IS NOT NULL`.

### IS NULL Syntax

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NULL;
```

### IS NOT NULL Syntax

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NOT NULL;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### The IS NULL Operator

El operador `IS NULL` se usa para comprobar valores vacíos (valores NULL).

La siguiente sentencia SQL lista todos los clientes con un valor NULL en el campo "Address":

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NULL;
```

> **Tip (W3Schools):** usa siempre `IS NULL` para buscar valores NULL.

### The IS NOT NULL Operator

El operador `IS NOT NULL` se usa para comprobar valores no vacíos (valores NOT NULL).

La siguiente sentencia SQL lista todos los clientes con un valor en el campo "Address":

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NOT NULL;
```

---

## 12. SQL UPDATE Statement

### The SQL UPDATE Statement

La sentencia `UPDATE` se usa para actualizar o modificar uno o más registros de una tabla.

### UPDATE Syntax

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

> **Nota (W3Schools):** ¡ten cuidado al actualizar registros de una tabla! Observa la cláusula `WHERE` en la sentencia `UPDATE`. La cláusula `WHERE` especifica qué registro(s) deben actualizarse. **Si se omite la cláusula `WHERE`, se actualizarán todos los registros de la tabla.**

### Demo Database

Tabla de demostración: [Customers](#customers).

### UPDATE Table

La siguiente sentencia SQL actualiza el registro con CustomerID = 1, con una nueva persona de contacto Y una nueva ciudad.

```sql
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City= 'Frankfurt'
WHERE CustomerID = 1;
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 1 | Alfreds Futterkiste | Alfred Schmidt | Obere Str. 57 | Frankfurt | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### UPDATE Multiple Records

La cláusula `WHERE` determina qué registros se actualizarán.

La siguiente sentencia SQL actualiza ContactName a "Juan" en **TODOS** los registros donde Country es "Mexico":

```sql
UPDATE Customers
SET ContactName='Juan'
WHERE Country='Mexico';
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 1 | Alfreds Futterkiste | Alfred Schmidt | Obere Str. 57 | Frankfurt | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Juan | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Juan | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Update Warning!

Ten cuidado al actualizar registros. Si se omite la cláusula `WHERE`, **¡TODOS los registros se actualizarán!**

La siguiente sentencia SQL actualiza ContactName a "Juan" en **TODOS** los registros:

```sql
UPDATE Customers
SET ContactName='Juan';
```

---

## 13. SQL DELETE Statement

### The SQL DELETE Statement

La sentencia `DELETE` se usa para eliminar registros existentes de una tabla.

### DELETE Syntax

```sql
DELETE FROM table_name WHERE condition;
```

> **Nota (W3Schools):** ¡ten cuidado al eliminar registros de una tabla! Observa la cláusula `WHERE` en la sentencia `DELETE`. La cláusula `WHERE` especifica qué registro(s) deben eliminarse. **Si se omite la cláusula `WHERE`, se eliminarán todos los registros de la tabla.**

### Demo Database

Tabla de demostración: [Customers](#customers).

### SQL DELETE Example

La siguiente sentencia SQL elimina al cliente "Alfreds Futterkiste" de la tabla "Customers":

```sql
DELETE FROM Customers WHERE CustomerName='Alfreds Futterkiste';
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Delete All Records

Es posible eliminar todos los registros de una tabla sin eliminar la tabla. Esto significa que la estructura de la tabla, sus atributos y sus índices permanecen intactos.

**Syntax:**

```sql
DELETE FROM table_name;
```

La siguiente sentencia SQL elimina **TODOS** los registros de la tabla "Customers", sin eliminar la tabla:

```sql
DELETE FROM Customers;
```

### Delete a Table

Para eliminar la tabla por completo se usa la sentencia `DROP TABLE`:

**Syntax:**

```sql
DROP TABLE table_name;
```

La siguiente sentencia SQL elimina la tabla "Customers" completa:

```sql
DROP TABLE Customers;
```

---

## 14. SQL SELECT TOP, LIMIT and FETCH FIRST

### The SQL SELECT TOP Clause

La cláusula `SELECT TOP` se usa para limitar el número de registros que se devuelven.

`SELECT TOP` es útil en tablas grandes con miles de registros. Devolver un gran número de registros puede afectar el rendimiento.

La siguiente sentencia SQL selecciona solo los primeros 3 registros de la tabla "Customers":

**Ejemplo:** seleccionar solo los primeros 3 registros de la tabla Customers:

```sql
SELECT TOP 3 * FROM Customers;
```

> **Nota (W3Schools):** no todos los sistemas de bases de datos soportan la cláusula `SELECT TOP`. MySQL soporta la cláusula `LIMIT` para seleccionar un número limitado de registros, mientras que Oracle usa `FETCH FIRST n ROWS ONLY`.

### Syntax for SQL Server / MS Access

```sql
SELECT TOP number|percent column_name(s)
FROM table_name
WHERE condition;
```

### Syntax for MySQL

```sql
SELECT column_name(s)
FROM table_name
WHERE condition
LIMIT number;
```

### Syntax for Oracle 12+

```sql
SELECT column_name(s)
FROM table_name
ORDER BY column_name(s)
FETCH FIRST number ROWS ONLY;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### MySQL - The LIMIT Clause

Equivalente del ejemplo anterior para MySQL:

```sql
SELECT * FROM Customers
LIMIT 3;
```

### Oracle - The FETCH FIRST Clause

Equivalente del ejemplo anterior para Oracle:

```sql
SELECT * FROM Customers
FETCH FIRST 3 ROWS ONLY;
```

### SQL TOP PERCENT Example

Aquí se usa la cláusula `SELECT TOP` con la sintaxis de porcentaje.

La siguiente sentencia SQL selecciona el primer 50% de los registros de la tabla "Customers" (para SQL Server/MS Access):

```sql
SELECT TOP 50 PERCENT * FROM Customers;
```

Equivalente para Oracle:

```sql
SELECT * FROM Customers
FETCH FIRST 50 PERCENT ROWS ONLY;
```

### SELECT TOP with WHERE

La siguiente sentencia SQL selecciona los primeros tres registros de la tabla "Customers" donde Country es "Germany" (para SQL Server/MS Access):

```sql
SELECT TOP 3 * FROM Customers
WHERE Country = 'Germany';
```

Equivalente para MySQL:

```sql
SELECT * FROM Customers
WHERE Country = 'Germany'
LIMIT 3;
```

Equivalente para Oracle:

```sql
SELECT * FROM Customers
WHERE Country = 'Germany'
FETCH FIRST 3 ROWS ONLY;
```

### SELECT TOP and ORDER BY

Se añade la palabra clave `ORDER BY` cuando se quiere ordenar el resultado y devolver los primeros 3 registros del resultado ordenado.

Para SQL Server y MS Access, ordenar el resultado en orden alfabético inverso por CustomerName y devolver los primeros 3 registros:

```sql
SELECT TOP 3 * FROM Customers
ORDER BY CustomerName DESC;
```

Equivalente para MySQL:

```sql
SELECT * FROM Customers
ORDER BY CustomerName DESC
LIMIT 3;
```

Equivalente para Oracle:

```sql
SELECT * FROM Customers
ORDER BY CustomerName DESC
FETCH FIRST 3 ROWS ONLY;
```

---

## 15. SQL Aggregate Functions

Una **aggregate function** (función de agregación) es una función que realiza un cálculo sobre un conjunto de valores y devuelve un único valor.

Las funciones de agregación se usan a menudo con la cláusula `GROUP BY` de la sentencia `SELECT`. La cláusula `GROUP BY` divide el result-set en grupos de valores, y la función de agregación puede usarse para devolver un único valor por cada grupo.

Las funciones de agregación más usadas son:

| Function | Description |
| :--- | :--- |
| `MIN()` | returns the smallest value of a column |
| `MAX()` | returns the largest value of a column |
| `COUNT()` | returns the number of rows in a set |
| `SUM()` | returns the sum of a numerical column |
| `AVG()` | returns the average value of a numerical column |

Las funciones de agregación **ignoran los valores NULL** (excepto `COUNT(*)`).

Cada una de estas funciones se explica en los capítulos siguientes.

---

## 16. SQL MIN() Function

### The SQL MIN() Function

La función `MIN()` devuelve el valor más pequeño de la columna seleccionada.

`MIN()` funciona con tipos de datos numéricos, de cadena y de fecha.

**MIN() Example:** devolver el precio más bajo de la columna Price, en la tabla "Products":

```sql
SELECT MIN(Price)
FROM Products;
```

### MIN() Syntax

```sql
SELECT MIN(column_name)
FROM table_name
WHERE condition;
```

### Demo Database

Tabla de demostración: [Products](#products).

### Set Column Name (Alias)

Al usar `MIN()`, la columna devuelta no tendrá nombre.

Se usa la palabra clave `AS` para darle a la columna un nombre descriptivo:

```sql
SELECT MIN(Price) AS SmallestPrice
FROM Products;
```

### Use MIN() with Date Column

La siguiente sentencia SQL devuelve el BirthDate más antiguo de la columna BirthDate, en la tabla [**Employees**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_employees):

```sql
SELECT MIN(BirthDate) AS EarliestBirthdate
FROM Employees;
```

### Use MIN() with GROUP BY

Aquí se usan la función `MIN()` y la cláusula `GROUP BY` para devolver el precio más pequeño de cada categoría en la tabla Products:

```sql
SELECT MIN(Price) AS SmallestPrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp) (ver [capítulo 34](#34-sql-group-by-statement)).

---

## 17. SQL MAX() Function

### The SQL MAX() Function

La función `MAX()` devuelve el valor más grande de la columna seleccionada.

`MAX()` funciona con tipos de datos numéricos, de cadena y de fecha.

**MAX Example:** devolver el precio más alto de la columna Price, en la tabla "Products":

```sql
SELECT MAX(Price)
FROM Products;
```

### MAX() Syntax

```sql
SELECT MAX(column_name)
FROM table_name
WHERE condition;
```

### Demo Database

Tabla de demostración: [Products](#products).

### Set Column Name (Alias)

Al usar `MAX()`, la columna devuelta no tendrá nombre.

Se usa la palabra clave `AS` para darle a la columna un nombre descriptivo:

```sql
SELECT MAX(Price) AS HighestPrice
FROM Products;
```

### Use MAX() with Date Column

La siguiente sentencia SQL devuelve el BirthDate más reciente de la columna BirthDate, en la tabla [**Employees**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_employees):

```sql
SELECT MAX(BirthDate) AS LatestBirthdate
FROM Employees;
```

### Use MAX() with GROUP BY

Aquí se usan la función `MAX()` y la cláusula `GROUP BY` para devolver el precio más alto de cada categoría en la tabla Products:

```sql
SELECT MAX(Price) AS HighestPrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp) (ver [capítulo 34](#34-sql-group-by-statement)).

---

## 18. SQL COUNT() Function

### The SQL COUNT() Function

La función `COUNT()` devuelve el número de filas que cumplen un criterio especificado.

### COUNT() Syntax

```sql
SELECT COUNT([DISTINCT] column_name | *)
FROM table_name
WHERE condition;
```

El comportamiento de `COUNT()` depende del argumento usado dentro de los paréntesis:

| Form | Behavior |
| :--- | :--- |
| `COUNT(*)` | Counts the total number of rows in a table (including NULL values). |
| `COUNT(columnname)` | Counts all non-null values in the column. |
| `COUNT(DISTINCT columnname)` | Counts only the unique, non-null values in the column. |

### Using COUNT(*)

La siguiente sentencia SQL usa `COUNT(*)` y cuenta el número total de filas de la tabla "Products" (incluirá valores NULL):

```sql
SELECT COUNT(*)
FROM Products;
```

### Demo Database

Tabla de demostración: [Products](#products).

### Using COUNT(column_name)

`COUNT(column_name)` cuenta todos los valores no nulos de la columna especificada.

La siguiente sentencia SQL cuenta todos los valores no nulos de la columna "ProductName":

```sql
SELECT COUNT(ProductName)
FROM Products;
```

### Using COUNT(DISTINCT column_name)

Se pueden ignorar los duplicados usando la palabra clave `DISTINCT`.

`COUNT(DISTINCT column_name)` cuenta solo los valores únicos y no nulos de la columna.

Si se especifica `DISTINCT`, las filas con el mismo valor en la columna especificada se cuentan como una sola.

La siguiente sentencia SQL cuenta los valores únicos y no nulos de la columna "Price":

**Ejemplo:** ¿cuántos precios *diferentes* hay en la tabla "Products"?

```sql
SELECT COUNT(DISTINCT Price)
FROM Products;
```

### Add a WHERE Clause

Se puede añadir una cláusula `WHERE` para especificar condiciones.

**Ejemplo:** contar el número de productos cuyo Price es mayor que 20:

```sql
SELECT COUNT(ProductID)
FROM Products
WHERE Price > 20;
```

### Use an Alias

Al usar `COUNT()`, la columna devuelta no tendrá nombre. Se usa la palabra clave `AS` para darle un nombre descriptivo.

**Ejemplo:** llamar a la columna del conteo "Number of records":

```sql
SELECT COUNT(*) AS [Number of records]
FROM Products;
```

### Use COUNT() with GROUP BY

Aquí se usan la función `COUNT()` y la cláusula `GROUP BY` para devolver el número de registros de CADA categoría en la tabla "Products":

```sql
SELECT COUNT(*) AS [Number of records], CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp) (ver [capítulo 34](#34-sql-group-by-statement)).

---

## 19. SQL SUM() Function

### The SQL SUM() Function

La función `SUM()` se usa para calcular la suma total de los valores de una columna numérica.

`SUM()` ignora los valores NULL de la columna.

La siguiente sentencia SQL devuelve la suma del campo Quantity de la tabla "OrderDetails":

```sql
SELECT SUM(Quantity)
FROM OrderDetails;
```

### SUM() Syntax

```sql
SELECT SUM(column_name)
FROM table_name
WHERE condition;
```

### Demo Database

Tabla de demostración: [OrderDetails](#orderdetails).

### Add a WHERE Clause

Se puede añadir una cláusula `WHERE` para especificar condiciones.

La siguiente sentencia SQL devuelve la suma del campo Quantity del producto con ProductID = 11, en la tabla "OrderDetails":

```sql
SELECT SUM(Quantity)
FROM OrderDetails
WHERE ProductId = 11;
```

### Use an Alias

Se le da un nombre a la columna sumada usando la palabra clave `AS`.

**Ejemplo:** llamar a la columna "total":

```sql
SELECT SUM(Quantity) AS total
FROM OrderDetails;
```

### Use SUM() with GROUP BY

Aquí se usan la función `SUM()` y la cláusula `GROUP BY` para devolver el Quantity de CADA OrderID en la tabla "OrderDetails":

```sql
SELECT OrderID, SUM(Quantity) AS [Total Quantity]
FROM OrderDetails
GROUP BY OrderID;
```

Más adelante se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp) (ver [capítulo 34](#34-sql-group-by-statement)).

### SUM() With an Expression

El parámetro dentro de la función `SUM()` también puede ser una expresión.

Si se supone que cada producto de la tabla "OrderDetails" cuesta 10 dólares, se pueden obtener las ganancias totales en dólares multiplicando cada cantidad por 10:

**Ejemplo:** usar una expresión dentro de la función `SUM()`:

```sql
SELECT SUM(Quantity * 10)
FROM OrderDetails;
```

También se puede unir (*join*) la tabla "OrderDetails" con la tabla "Products" para obtener el precio real, en lugar de suponer que son 10 dólares:

**Ejemplo:** unir `OrderDetails` con `Products` y usar `SUM()` para obtener el monto total:

```sql
SELECT SUM(Price * Quantity)
FROM OrderDetails
LEFT JOIN Products ON OrderDetails.ProductID = Products.ProductID;
```

Más adelante se aprende más sobre los [Joins](https://www.w3schools.com/sql/sql_join.asp) (ver [capítulo 26](#26-sql-joins)).

---

## 20. SQL AVG() Function

### The SQL AVG() Function

La función `AVG()` devuelve el valor promedio de una columna numérica.

`AVG()` ignora los valores NULL de la columna.

**Ejemplo:** encontrar el precio promedio de todos los productos:

```sql
SELECT AVG(Price)
FROM Products;
```

> **Nota (W3Schools):** los valores NULL se ignoran.

### AVG() Syntax

```sql
SELECT AVG(column_name)
FROM table_name
WHERE condition;
```

### Demo Database

Tabla de demostración: [Products](#products).

### Add a WHERE Clause

Se puede añadir una cláusula `WHERE` para especificar condiciones.

**Ejemplo:** devolver el precio promedio de los productos de la categoría 1:

```sql
SELECT AVG(Price)
FROM Products
WHERE CategoryID = 1;
```

### Use an Alias

Se le da un nombre a la columna AVG usando la palabra clave `AS`.

**Ejemplo:** llamar a la columna "average price":

```sql
SELECT AVG(Price) AS [average price]
FROM Products;
```

### Higher Than Average

Para listar todos los registros con un precio mayor que el promedio, se puede usar la función `AVG()` en una subconsulta (*sub query*):

**Ejemplo:** devolver todos los productos con un precio mayor que el precio promedio:

```sql
SELECT * FROM Products
WHERE Price > (SELECT AVG(Price) FROM Products);
```

### Use AVG() with GROUP BY

Aquí se usan la función `AVG()` y la cláusula `GROUP BY` para devolver el precio promedio de CADA categoría en la tabla "Products":

```sql
SELECT AVG(Price) AS AveragePrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp) (ver [capítulo 34](#34-sql-group-by-statement)).

---

## 21. SQL LIKE Operator

### The SQL LIKE Operator

El operador `LIKE` se usa en una cláusula `WHERE` para buscar un patrón específico dentro de los datos de texto de una columna.

Hay dos comodines (*wildcards*) que se usan a menudo junto con el operador `LIKE`:

- Signo de porcentaje `%`: representa cero, uno o varios caracteres.
- Signo de guion bajo `_`: representa un solo carácter.

La siguiente sentencia SQL selecciona todos los clientes cuyo nombre empieza con la letra "a":

**Ejemplo:** seleccionar todos los clientes cuyo nombre empieza con la letra "a":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';
```

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE columnN LIKE pattern;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### The % Wildcard

El comodín `%` representa cualquier número de caracteres, incluso cero caracteres.

**Ejemplo:** devolver todos los clientes cuya City *contiene* la secuencia de caracteres 'on':

```sql
SELECT * FROM Customers
WHERE city LIKE '%on%';
```

### The _ Wildcard

El comodín `_` representa un único carácter.

Puede ser cualquier carácter o número, pero cada `_` representa uno, y solo uno, carácter.

**Ejemplo:** devolver todos los clientes cuya City empieza con 'l', seguida de un carácter comodín, luego 'nd' y luego dos caracteres comodín:

```sql
SELECT * FROM Customers
WHERE city LIKE 'l_nd__';
```

### Starts With

Para devolver los registros que empiezan con una letra o frase específica, se añade `%` al final de la letra o frase.

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con 'La':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'La%';
```

> **Tip (W3Schools):** también se puede combinar cualquier número de condiciones usando los operadores `AND` u `OR`.

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con 'a' o con 'b':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%' OR CustomerName LIKE 'b%';
```

### Ends With

Para devolver los registros que terminan con una letra o frase específica, se añade `%` al inicio de la letra o frase.

**Ejemplo:** devolver todos los clientes cuyo nombre termina con 'a':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%a';
```

> **Tip (W3Schools):** también se pueden combinar "starts with" y "ends with".

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con "b" y termina con "s":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'b%s';
```

### Contains

Para devolver los registros que contienen una letra o frase específica, se añade `%` antes y después de la letra o frase.

**Ejemplo:** devolver todos los clientes cuyo nombre contiene la frase 'or':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%or%';
```

### Combine Wildcards

Cualquier comodín, como `%` y `_`, puede usarse en combinación con otros comodines.

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con "a" y tiene al menos 3 caracteres de longitud:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';
```

**Ejemplo:** devolver todos los clientes que tienen "r" en la segunda posición:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';
```

### Without Wildcards

Si no se especifica ningún comodín, la frase debe coincidir exactamente para devolver un resultado.

**Ejemplo:** devolver todos los clientes de España:

```sql
SELECT * FROM Customers
WHERE Country LIKE 'Spain';
```

---

## 22. SQL Wildcards

### SQL Wildcard Characters

Un carácter comodín (*wildcard*) se usa para sustituir uno o más caracteres de una cadena.

Los comodines se usan con el operador [`LIKE`](https://www.w3schools.com/sql/sql_like.asp). El operador `LIKE` se usa en una cláusula `WHERE` para buscar un patrón específico en una columna.

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con la letra 'a':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';
```

### Wildcard Characters

| Symbol | Description |
| :----- | :---------- |
| `%` | Represents zero or more characters |
| `_` | Represents a single character |
| `[]` | Represents any single character within the brackets \* |
| `^` | Represents any character not in the brackets \* |
| `-` | Represents any single character within the specified range \* |
| `{}` | Represents any escaped character \*\* |

\* Not supported in PostgreSQL and MySQL databases.

\*\* Supported only in Oracle databases.

### Demo Database

Tabla de demostración: [Customers](#customers).

### Using the % Wildcard

El comodín `%` representa cualquier número de caracteres, incluso cero caracteres.

**Ejemplo:** devolver todos los clientes cuyo nombre termina con el patrón 'es':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%es';
```

**Ejemplo:** devolver todos los clientes cuyo nombre *contiene* el patrón 'mer':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%mer%';
```

### Using the _ Wildcard

El comodín `_` representa un solo carácter.

Puede ser cualquier carácter o número, pero cada `_` representa uno, y solo uno, carácter.

**Ejemplo:** devolver todos los clientes con una `City` que empieza con cualquier carácter, seguido de "ondon":

```sql
SELECT * FROM Customers
WHERE City LIKE '_ondon';
```

**Ejemplo:** devolver todos los clientes con una `City` que empieza con "L", seguida de cualquier 3 caracteres, y termina con "on":

```sql
SELECT * FROM Customers
WHERE City LIKE 'L___on';
```

### Using the [] Wildcard

El comodín `[]` devuelve un resultado si *cualquiera* de los caracteres que contiene coincide.

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con "b", "s" o "p":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '[bsp]%';
```

### Using the - Wildcard

El comodín `-` permite especificar un rango de caracteres dentro del comodín `[]`.

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con "a", "b", "c", "d", "e" o "f":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '[a-f]%';
```

### Combine Wildcards

Cualquier comodín, como `%` y `_`, puede usarse en combinación con otros comodines.

**Ejemplo:** devolver todos los clientes cuyo nombre empieza con "a" y tiene al menos 3 caracteres de longitud:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';
```

**Ejemplo:** devolver todos los clientes que tienen "r" en la segunda posición:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';
```

### Without Wildcard

Si no se especifica ningún comodín, la frase debe coincidir exactamente para devolver un resultado.

**Ejemplo:** devolver todos los clientes de España:

```sql
SELECT * FROM Customers
WHERE Country LIKE 'Spain';
```

> **Nota (añadida):** los comodines `[]`, `^` y `-` no están soportados en PostgreSQL ni en MySQL (según la tabla del original). Los ejemplos `[bsp]%` y `[a-f]%` dependen del soporte del sistema de base de datos utilizado.

---

## 23. SQL IN Operator

### The SQL IN Operator

El operador `IN` se usa en la cláusula `WHERE` para comprobar si el valor de una columna especificada coincide con algún valor de una lista proporcionada.

`IN` funciona como una abreviatura de múltiples condiciones `OR`, lo que hace las consultas más cortas y legibles.

La siguiente sentencia SQL usa el operador `IN` para seleccionar todos los clientes de Germany, France o UK:

```sql
SELECT * FROM Customers
WHERE Country IN ('Germany', 'France', 'UK');
```

La siguiente sentencia SQL usa múltiples condiciones `OR` para seleccionar todos los clientes de Germany, France o UK (mismo resultado, pero código más largo):

```sql
SELECT * FROM Customers
WHERE Country = 'Germany' OR Country = 'France' OR Country = 'UK';
```

### Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name IN (value1, value2, ...);
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### The NOT IN Operator

Al usar el operador `NOT IN`, se devuelven todos los registros que NO coinciden con ninguno de los valores de la lista.

**Ejemplo:** devolver todos los clientes que NO son de 'Germany', 'France' ni 'UK':

```sql
SELECT * FROM Customers
WHERE Country NOT IN ('Germany', 'France', 'UK');
```

### IN (SELECT)

También se puede usar `IN` con una subconsulta en la cláusula `WHERE`.

Con una subconsulta se pueden devolver todos los registros de la consulta principal que están presentes en el resultado de la subconsulta.

La siguiente sentencia SQL devuelve todos los clientes que también tienen un pedido en la tabla "Orders":

```sql
SELECT * FROM Customers
WHERE CustomerID IN (SELECT CustomerID FROM Orders);
```

### NOT IN (SELECT)

El resultado del ejemplo anterior devolvió 74 registros, lo que significa que hay 17 clientes que no han hecho ningún pedido.

Se comprueba si eso es correcto usando el operador `NOT IN`.

La siguiente sentencia SQL devuelve todos los clientes que NO tienen ningún pedido en la tabla "Orders":

```sql
SELECT * FROM Customers
WHERE CustomerID NOT IN (SELECT CustomerID FROM Orders);
```

> **Limitación de Markdown:** las cifras "74 registros" y "17 clientes" provienen de la ejecución interactiva del ejemplo en la página original, que no se reproduce aquí.

---

## 24. SQL BETWEEN Operator

### The SQL BETWEEN Operator

El operador `BETWEEN` se usa en la cláusula `WHERE` para seleccionar valores dentro de un rango especificado.

El rango es **inclusivo**: los valores inicial y final del rango se incluyen en los resultados.

Los valores pueden ser números, texto o fechas.

**Ejemplo:** seleccionar todos los productos con un precio entre 10 y 20:

```sql
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20;
```

### Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name BETWEEN value1 AND value2;
```

### Demo Database

Tabla de demostración: [Products](#products).

### NOT BETWEEN

El operador `NOT BETWEEN` se usa en la cláusula `WHERE` para seleccionar valores fuera de un rango especificado.

La siguiente sentencia SQL devuelve todos los productos con un precio que NO está entre 10 y 20:

```sql
SELECT * FROM Products
WHERE Price NOT BETWEEN 10 AND 20;
```

### BETWEEN with IN

La siguiente sentencia SQL devuelve todos los productos con un precio entre 10 y 20. Además, el CategoryID debe ser 1, 2 o 3:

```sql
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20
AND CategoryID IN (1,2,3);
```

### BETWEEN Text Values

La siguiente sentencia SQL selecciona todos los productos cuyo ProductName está alfabéticamente entre 'Geitost' y 'Louisiana Hot Spiced Okra':

```sql
SELECT * FROM Products
WHERE ProductName BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;
```

### NOT BETWEEN Text Values

La siguiente sentencia SQL selecciona todos los productos cuyo ProductName NO está entre 'Geitost' y 'Louisiana Hot Spiced Okra':

```sql
SELECT * FROM Products
WHERE ProductName NOT BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;
```

### BETWEEN Dates

El operador `BETWEEN` es útil para filtrar registros dentro de una fecha o período de tiempo específico. Hay que asegurarse de que el formato de fecha coincida con el de la base de datos (por ejemplo, 'YYYY-MM-DD').

La siguiente sentencia SQL selecciona todos los pedidos realizados en julio de 1996:

```sql
SELECT * FROM Orders
WHERE OrderDate BETWEEN '1996-07-01' AND '1996-07-31';
```

---

## 25. SQL Aliases

### SQL Aliases

Un alias se crea con la palabra clave `AS` y se usa a menudo para hacer más legible el nombre de una columna.

Un alias solo existe durante la duración de esa consulta.

### Alias for Columns

La siguiente sentencia SQL crea dos alias, uno para la columna CustomerID y otro para la columna CustomerName:

```sql
SELECT CustomerID AS ID, CustomerName AS Customer
FROM Customers;
```

### Syntax

Alias para una columna:

```sql
SELECT column_name AS alias_name
FROM table_name;
```

Alias para una tabla:

```sql
SELECT column_name(s)
FROM table_name AS alias_name;
```

### Demo Database

Tabla de demostración: [Customers](#customers).

### Aliases with Spaces

Si se quiere que el alias contenga uno o más espacios, como "My Great Products", se rodea el nombre del alias con corchetes o con comillas dobles.

**Ejemplo:** usar [corchetes] para alias con espacios:

```sql
SELECT ProductName AS [My Great Products]
FROM Products;
```

O bien, usar "comillas dobles" para alias con espacios:

```sql
SELECT ProductName AS "My Great Products"
FROM Products;
```

> **Nota (W3Schools):** algunos sistemas de bases de datos permiten tanto `[]` como `""`, y otros solo permiten uno de los dos.

### Concatenate Columns

La siguiente sentencia SQL crea un alias llamado "Address" que combina cuatro columnas (Address, PostalCode, City y Country):

```sql
SELECT CustomerName, Address + ', ' + PostalCode + ' ' + City + ', ' + Country AS Address
FROM Customers;
```

> **Nota (W3Schools):** para que la sentencia anterior funcione en MySQL se usa lo siguiente.

**MySQL Example:**

```sql
SELECT CustomerName, CONCAT(Address,', ',PostalCode,', ',City,', ',Country) AS Address
FROM Customers;
```

> **Nota (W3Schools):** para que la sentencia anterior funcione en Oracle se usa lo siguiente.

**Oracle Example:**

```sql
SELECT CustomerName, (Address || ', ' || PostalCode || ' ' || City || ', ' || Country) AS Address
FROM Customers;
```

> **Nota (añadida):** los separadores entre `PostalCode` y `City` difieren entre los ejemplos (SQL Server y Oracle usan `' '`; MySQL usa `', '`). Ver el [Appendix B](#appendix-b-notes-on-the-original-content).

### Alias for Tables

Las mismas reglas se aplican cuando se quiere usar un alias para una tabla.

**Ejemplo:** referirse a la tabla Customers como Persons:

```sql
SELECT * FROM Customers AS Persons;
```

Puede parecer inútil usar alias en tablas, pero tiene sentido al unir tablas (*joins*).

En el siguiente ejemplo, `c` es el alias de customers y `o` es el de orders, lo que hace la consulta más corta y fácil de leer:

```sql
SELECT c.CustomerName, o.OrderID
FROM customers AS c
JOIN orders AS o ON c.customerID = o.customerID;
```

Más adelante se aprende más sobre los [SQL Joins](https://www.w3schools.com/sql/sql_join.asp) (ver [capítulo 26](#26-sql-joins)).

### When Aliases Are Useful

Los alias son útiles cuando:

- Hay más de una tabla involucrada en una consulta.
- Se usan funciones en la consulta.
- Los nombres de las columnas son largos o poco legibles.
- Se combinan dos o más columnas.

---

## 26. SQL Joins

### The SQL JOIN Clause

La cláusula `JOIN` se usa para combinar filas de dos o más tablas, basándose en una columna relacionada entre ellas.

Estos son los diferentes tipos de `JOIN` en SQL:

| Type | Description |
| :--- | :---------- |
| `(INNER) JOIN` | Returns only rows that have **matching values** in both tables |
| `LEFT (OUTER) JOIN` | Returns **all rows from the left table**, and only the matched rows from the right table |
| `RIGHT (OUTER) JOIN` | Returns **all rows from the right table**, and only the matched rows from the left table |
| `FULL (OUTER) JOIN` | Returns **all rows** when there is a match in either the left or right table |

Un pedido de la tabla "Orders":

| OrderID | CustomerID | OrderDate |
| :------ | :--------- | :-------- |
| 10308 | 2 | 1996-09-18 |

Un cliente de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Country |
| :--------- | :----------- | :---------- | :------ |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Mexico |

La columna "CustomerID" de la tabla "Orders" hace referencia al "CustomerID" de la tabla "Customers". La relación entre las dos tablas anteriores es la columna "CustomerID".

Entonces se puede crear la siguiente sentencia SQL (que contiene un `INNER JOIN`), que selecciona los registros que tienen valores coincidentes en ambas tablas:

```sql
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```

y producirá algo como esto:

| OrderID | CustomerName | OrderDate |
| :------ | :----------- | :-------- |
| 10308 | Ana Trujillo Emparedados y helados | 1996-09-18 |
| 10365 | Antonio Moreno Taquería | 1996-11-27 |
| 10383 | Around the Horn | 1996-11-15 |
| 10355 | Around the Horn | 1996-12-16 |
| 10278 | Berglunds snabbköp | 1996-12-16 |

---

## 27. SQL INNER JOIN

### SQL INNER JOIN

`INNER JOIN` devuelve solo las filas que tienen **valores coincidentes** en ambas tablas.

> **Tip (W3Schools):** se puede usar solo `JOIN` en lugar de `INNER JOIN`, ya que `INNER` es el tipo de join por defecto.

![SQL INNER JOIN](https://www.w3schools.com/sql/img_inner_join.png)

> **Limitación de Markdown:** en el original, el diagrama de `INNER JOIN` es una imagen (diagrama de Venn) alojada en W3Schools. Aquí se enlaza a la URL original. Si no se muestra, es porque el sitio no permite incrustarla.

### INNER JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
INNER JOIN table2
ON table1.column_name = table2.column_name;
```

> **Nota (W3Schools):** la sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### INNER JOIN Example

Un producto de la tabla [**Products**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products):

| ProductID | ProductName | CategoryID | Price |
| :-------- | :---------- | :--------- | :---- |
| 3 | Aniseed Syrup | 2 | 10.00 |

Una fila de la tabla [**Categories**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_categories):

| CategoryID | CategoryName | Description |
| :--------- | :----------- | :---------- |
| 2 | Condiments | Sweet and savory sauces, relishes, spreads, and seasonings |

La **columna relacionada** entre las dos tablas anteriores es "CategoryID".

Ahora se crea un `INNER JOIN` entre la tabla "Products" y la tabla "Categories", mediante el campo CategoryID:

**Ejemplo:** unir "Products" y "Categories" con la palabra clave INNER JOIN:

```sql
SELECT ProductID, ProductName, CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

> **Nota (W3Schools):** `INNER JOIN` devuelve solo las filas con coincidencia en ambas tablas. Esto significa que si hay un producto sin CategoryID, o con un CategoryID que no está en la tabla Categories, esa fila no se devolverá en el resultado.

### Naming the Columns

Es una buena práctica incluir también el nombre de la tabla al especificar columnas en los joins SQL.

**Ejemplo:** añadir el nombre de la tabla delante de los nombres de las columnas:

```sql
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

El ejemplo anterior funciona sin especificar los nombres de las tablas porque ninguno de los nombres de columna especificados está presente en ambas tablas. Sin embargo, si se añade la columna CategoryID en la sentencia `SELECT`, se produce un error si no se especifica el nombre de la tabla, porque la columna CategoryID está presente en ambas tablas.

### JOIN or INNER JOIN

`JOIN` e `INNER JOIN` devuelven el mismo resultado.

`INNER` es el tipo de join por defecto de `JOIN`, así que cuando se escribe `JOIN` el analizador (*parser*) en realidad escribe `INNER JOIN`.

**Ejemplo:** JOIN es lo mismo que INNER JOIN:

```sql
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

### JOIN Multiple Tables

Se pueden unir más de dos tablas añadiendo múltiples cláusulas `INNER JOIN` en la consulta.

La siguiente sentencia SQL selecciona todos los pedidos con información del cliente y del transportista (*shipper*):

```sql
SELECT Orders.OrderID, Customers.CustomerName, Shippers.ShipperName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
INNER JOIN Shippers ON Orders.ShipperID = Shippers.ShipperID;
```

Tabla [**Shippers**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_shippers):

| ShipperID | ShipperName | Phone |
| :-------- | :---------- | :---- |
| 1 | Speedy Express | (503) 555-9831 |
| 2 | United Package | (503) 555-3199 |
| 3 | Federal Shipping | (503) 555-9931 |

---

## 28. SQL LEFT JOIN

### SQL LEFT JOIN

`LEFT JOIN` devuelve **todas las filas de la tabla izquierda** (table1) y solo las filas coincidentes de la tabla derecha (table2).

Si no hay coincidencia en la tabla derecha, el resultado para las columnas de la tabla derecha será NULL.

`LEFT JOIN` y `LEFT OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

![SQL LEFT JOIN](https://www.w3schools.com/sql/img_left_join.png)

> **Limitación de Markdown:** el diagrama original es una imagen alojada en W3Schools (ver nota del [capítulo 27](#27-sql-inner-join)).

### LEFT JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
```

> **Nota (W3Schools):** la sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### Demo Database

Selección de la tabla "Customers" (primeras 3 filas, ver [Customers](#customers)).

Selección de la tabla "Orders":

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :------ | :--------- | :--------- | :-------- | :-------- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

La **columna relacionada** entre las dos tablas es "CustomerID".

### SQL LEFT JOIN Examples

La siguiente sentencia SQL devuelve todos los clientes y sus pedidos, incluyendo los clientes que no han hecho ningún pedido:

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```

> **Tip (W3Schools):** para encontrar solo los clientes que no han hecho ningún pedido, se añade una cláusula `WHERE` que filtre los valores NULL de la tabla derecha:

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
WHERE Orders.CustomerID IS NULL;
```

---

## 29. SQL RIGHT JOIN

### SQL RIGHT JOIN

`RIGHT JOIN` devuelve **todas las filas de la tabla derecha** (table2) y solo las filas coincidentes de la tabla izquierda (table1).

Si no hay coincidencia en la tabla izquierda, el resultado para las columnas de la tabla izquierda será NULL.

`RIGHT JOIN` y `RIGHT OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

![SQL RIGHT JOIN](https://www.w3schools.com/sql/img_right_join.png)

> **Limitación de Markdown:** el diagrama original es una imagen alojada en W3Schools (ver nota del [capítulo 27](#27-sql-inner-join)).

### RIGHT JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
RIGHT JOIN table2
ON table1.column_name = table2.column_name;
```

> **Nota (W3Schools):** la sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### Demo Database

Selección de la tabla "Orders" (ver [Orders](#orders)).

Selección de la tabla "Employees" (ver [Employees](#employees)).

La columna relacionada entre las dos tablas es "EmployeeID".

### SQL RIGHT JOIN Example

La siguiente sentencia SQL devuelve todos los empleados y los pedidos que hayan podido realizar:

```sql
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;
```

> **Nota (W3Schools):** la palabra clave `RIGHT JOIN` devuelve todos los registros de la tabla derecha (Employees), incluso si no hay coincidencias en la tabla izquierda (Orders).

---

## 30. SQL FULL JOIN

### SQL FULL JOIN

`FULL JOIN` devuelve **todas las filas** cuando hay una coincidencia en la tabla izquierda o en la derecha.

- Si una fila de la tabla izquierda no tiene coincidencia en la tabla derecha, el result-set incluye los datos de la fila izquierda y valores NULL en todas las columnas de la tabla derecha.
- Si una fila de la tabla derecha no tiene coincidencia en la tabla izquierda, el result-set incluye los datos de la fila derecha y valores NULL en todas las columnas de la tabla izquierda.

`FULL JOIN` y `FULL OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

![SQL FULL OUTER JOIN](https://www.w3schools.com/sql/img_full_outer_join.png)

> **Limitación de Markdown:** el diagrama original es una imagen alojada en W3Schools (ver nota del [capítulo 27](#27-sql-inner-join)).

> **Nota (W3Schools):** `FULL JOIN` puede devolver result-sets muy grandes.

### FULL JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
FULL JOIN table2
ON table1.column_name = table2.column_name
WHERE condition;
```

### Demo Database

Selección de la tabla "Customers" (primeras 3 filas, ver [Customers](#customers)).

Selección de la tabla "Orders" (ver [Orders](#orders)).

### SQL FULL JOIN Example

La siguiente sentencia SQL selecciona todos los clientes y todos los pedidos:

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```

Una selección del result-set puede verse así:

| CustomerName | OrderID |
| :----------- | :------ |
| *Null* | 10309 |
| *Null* | 10310 |
| Alfreds Futterkiste | *Null* |
| Ana Trujillo Emparedados y helados | 10308 |
| Antonio Moreno Taquería | *Null* |

> **Nota (W3Schools):** `FULL JOIN` devuelve todos los registros coincidentes de ambas tablas, haya o no coincidencia en la otra tabla. Así, si hay filas en "Customers" sin coincidencias en "Orders", o filas en "Orders" sin coincidencias en "Customers", esas filas también aparecerán en la lista.

---

## 31. SQL Self Join

> **Advertencia (añadida):** del capítulo "SQL Self Join" solo se proporcionó el ejemplo siguiente. La introducción del capítulo (qué es un self join y su sintaxis) no está en el contenido recibido. Ver el [Appendix B](#appendix-b-notes-on-the-original-content).

### SQL Self Join Example

La siguiente sentencia SQL empareja clientes que son de la misma ciudad:

```sql
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers A, Customers B
WHERE A.CustomerID <> B.CustomerID
AND A.City = B.City
ORDER BY A.City;
```

---

## 32. SQL UNION Operator

### The SQL UNION Operator

El operador `UNION` se usa para combinar el result-set de dos o más sentencias `SELECT`.

`UNION` **elimina automáticamente las filas duplicadas** del result-set.

Requisitos para `UNION`:

- Cada sentencia `SELECT` dentro de `UNION` debe tener el mismo número de columnas.
- Las columnas también deben tener tipos de datos similares.
- Las columnas de cada sentencia `SELECT` también deben estar en el mismo orden.

### UNION Syntax

```sql
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;
```

> **Nota (W3Schools):** los nombres de las columnas del result-set suelen ser iguales a los nombres de las columnas de la primera sentencia `SELECT`.

### Demo Database

Selección de la tabla "Customers" (primeras 3 filas, ver [Customers](#customers)).

Selección de la tabla "Suppliers" (ver [Suppliers](#suppliers)).

### SQL UNION Example

La siguiente sentencia SQL devuelve los países únicos (distintos) de las tablas "Customers" y "Suppliers":

```sql
SELECT Country FROM Customers
UNION
SELECT Country FROM Suppliers
ORDER BY Country;
```

> **Nota (W3Schools):** si algunos clientes o proveedores tienen el mismo país, cada país se listará solo una vez, porque `UNION` selecciona solo valores distintos. ¡Se usa [`UNION ALL`](https://www.w3schools.com/sql/sql_union_all.asp) para seleccionar también los valores duplicados!

### SQL UNION With WHERE

Aquí se añade una cláusula `WHERE` para devolver solo las ciudades alemanas únicas de las tablas "Customers" y "Suppliers":

```sql
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;
```

### Another UNION Example

La siguiente sentencia SQL lista todos los clientes y proveedores:

```sql
SELECT 'Customer' AS Type, ContactName, City, Country
FROM Customers
UNION
SELECT 'Supplier', ContactName, City, Country
FROM Suppliers;
```

Observa el "AS Type" anterior: es un alias. Los [alias](https://www.w3schools.com/sql/sql_alias.asp) se usan para darle a una columna un nombre temporal. Aquí se ha creado una columna temporal llamada "Type", que indica si la persona de contacto es un "Customer" o un "Supplier".

---

## 33. SQL UNION ALL Operator

### The SQL UNION ALL Operator

El operador `UNION ALL` se usa para combinar el result-set de dos o más sentencias `SELECT`.

`UNION ALL` incluye todas las filas de cada sentencia, **incluyendo los duplicados**.

Requisitos para `UNION ALL`:

- Cada sentencia `SELECT` dentro de `UNION ALL` debe tener el mismo número de columnas.
- Las columnas también deben tener tipos de datos similares.
- Las columnas de cada sentencia `SELECT` también deben estar en el mismo orden.

### UNION ALL Syntax

```sql
SELECT column_name(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;
```

> **Nota (W3Schools):** los nombres de las columnas del result-set suelen ser iguales a los nombres de las columnas de la primera sentencia `SELECT`.

### Demo Database

Selección de la tabla "Customers" (primeras 3 filas, ver [Customers](#customers)).

Selección de la tabla "Suppliers" (ver [Suppliers](#suppliers)).

### SQL UNION ALL Example

La siguiente sentencia SQL devuelve todos los países (también los valores duplicados) de las tablas "Customers" y "Suppliers":

```sql
SELECT Country FROM Customers
UNION ALL
SELECT Country FROM Suppliers
ORDER BY Country;
```

### SQL UNION ALL With WHERE

Aquí se añade una cláusula `WHERE` para devolver todas las ciudades alemanas de las tablas "Customers" y "Suppliers":

```sql
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION ALL
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;
```

---

## 34. SQL GROUP BY Statement

### The SQL GROUP BY Statement

La sentencia `GROUP BY` agrupa filas que tienen los mismos valores en filas resumen, como "Find the number of customers in each country" (encontrar el número de clientes de cada país).

`GROUP BY` se usa casi siempre junto con funciones de agregación, como `COUNT()`, `MAX()`, `MIN()`, `SUM()` y `AVG()`, para realizar cálculos sobre cada grupo.

### GROUP BY Syntax

```sql
SELECT column1, aggregate_function(column2), column3, ...
FROM table_name
WHERE condition
GROUP BY column1, column3
ORDER BY column_name;
```

### Demo Database

Selección de la tabla "Customers" de la base de datos de ejemplo Northwind: ver [Customers](#customers).

### SQL GROUP BY Examples

La siguiente sentencia SQL devuelve el número de clientes de cada país:

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country;
```

La siguiente sentencia SQL devuelve el número de clientes de cada país, ordenado de mayor a menor:

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
ORDER BY COUNT(CustomerID) DESC;
```

### Demo Database (Orders and Shippers)

Selección de la tabla "Orders" de la base de datos Northwind:

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :------ | :--------- | :--------- | :-------- | :-------- |
| 10248 | 90 | 5 | 1996-07-04 | 3 |
| 10249 | 81 | 6 | 1996-07-05 | 1 |
| 10250 | 34 | 4 | 1996-07-08 | 2 |

Selección de la tabla "Shippers":

| ShipperID | ShipperName |
| :-------- | :---------- |
| 1 | Speedy Express |
| 2 | United Package |
| 3 | Federal Shipping |

### GROUP BY With JOIN Example

La siguiente sentencia SQL devuelve el número de pedidos enviados por cada transportista:

```sql
SELECT Shippers.ShipperName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
LEFT JOIN Shippers
ON Orders.ShipperID = Shippers.ShipperID
GROUP BY ShipperName;
```

---

## 35. SQL HAVING Clause

### The SQL HAVING Clause

La cláusula `HAVING` se usa para filtrar los resultados de una consulta `GROUP BY` basándose en funciones de agregación.

A diferencia de la cláusula `WHERE`, que filtra filas individuales **antes** de agrupar, `HAVING` filtra grupos **después** de que se ha realizado la agregación.

### HAVING Syntax

```sql
SELECT column1, aggregate_function(column2), column3, ...
FROM table_name
WHERE condition
GROUP BY column1, column3
HAVING condition -- The condition on grouped data
ORDER BY column_name;
```

### Demo Database

Selección de la tabla "Customers" de la base de datos Northwind: ver [Customers](#customers).

### SQL HAVING Examples

La siguiente sentencia SQL devuelve el número de clientes de cada país, pero solo incluye los países con más de 5 clientes:

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5;
```

La siguiente sentencia SQL devuelve el número de clientes de cada país, ordenado de mayor a menor (y solo incluye los países con más de 5 clientes):

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5
ORDER BY COUNT(CustomerID) DESC;
```

### Demo Database (Orders and Employees)

Selección de la tabla "Orders" de la base de datos Northwind (ver la tabla del [capítulo 34](#demo-database-orders-and-shippers)).

Selección de la tabla "Employees" (en este capítulo el original incluye además la columna `Notes`):

| EmployeeID | LastName | FirstName | BirthDate | Photo | Notes |
| :--------- | :------- | :-------- | :-------- | :---- | :---- |
| 1 | Davolio | Nancy | 1968-12-08 | EmpID1.pic | Education includes a BA.... |
| 2 | Fuller | Andrew | 1952-02-19 | EmpID2.pic | Andrew received his BTS.... |
| 3 | Leverling | Janet | 1963-08-30 | EmpID3.pic | Janet has a BS degree.... |

### More HAVING Examples

La siguiente sentencia SQL devuelve los empleados que han registrado más de 10 pedidos:

```sql
SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 10;
```

La siguiente sentencia SQL devuelve si los empleados "Davolio" o "Fuller" han registrado más de 25 pedidos:

```sql
SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
WHERE LastName = 'Davolio' OR LastName = 'Fuller'
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 25;
```

---

## 36. SQL EXISTS Operator

### The SQL EXISTS Operator

El operador `EXISTS` se usa en una cláusula `WHERE` para comprobar si una subconsulta devuelve alguna fila.

`EXISTS` se evalúa como TRUE si la subconsulta devuelve al menos una fila, y como FALSE en caso contrario.

### EXISTS Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE EXISTS (subquery);
```

### Demo Database

Selección de la tabla "Products" de la base de datos Northwind: ver [Products](#products).

Selección de la tabla "Suppliers" (en este capítulo el original incluye 4 filas):

| SupplierID | SupplierName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | London | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |
| 4 | Tokyo Traders | Yoshi Nagase | 9-8 Sekimai Musashino-shi | Tokyo | 100 | Japan |

### SQL EXISTS Examples

La siguiente sentencia SQL comprueba si algún proveedor tiene un producto con un precio inferior a 10. Si la subconsulta se evalúa como TRUE, lista los proveedores con un precio de producto menor que 10:

```sql
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price < 10
);
```

La siguiente sentencia SQL comprueba si algún proveedor tiene un producto con un precio igual a 22. Si la subconsulta se evalúa como TRUE, lista los proveedores con un precio de producto igual a 22:

```sql
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price = 22
);
```

---

## 37. SQL ANY Operator

### The SQL ANY Operator

El operador `ANY` se usa para comparar un valor con cada valor devuelto por una subconsulta.

`ANY` se evalúa como TRUE si **al menos un valor** del result-set de la subconsulta cumple la condición.

### ANY Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name operator ANY (subquery);
```

> **Nota (W3Schools):** el *operator* debe ser un operador de comparación estándar (`=`, `<>`, `!=`, `>`, `>=`, `<` o `<=`).

### Demo Database

Selección de la tabla **"Products"** de la base de datos Northwind (en este capítulo el original muestra solo 3 columnas y 4 filas):

| ProductID | ProductName | Price |
| :-------- | :---------- | :---- |
| 1 | Chais | 18.00 |
| 2 | Chang | 19.00 |
| 3 | Aniseed Syrup | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 22.00 |

Selección de la tabla **"OrderDetails"** (4 filas, sin la columna `OrderID`):

| OrderDetailID | ProductID | Quantity |
| :------------ | :-------- | :------- |
| 1 | 11 | 12 |
| 2 | 42 | 10 |
| 3 | 72 | 5 |
| 4 | 14 | 9 |

### SQL ANY Examples

La siguiente sentencia SQL devuelve el ProductName si encuentra ALGÚN registro en la tabla "OrderDetails" con Quantity igual a 10 (esto devolverá TRUE porque la columna Quantity tiene algunos valores de 10):

```sql
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity = 10
);
```

La siguiente sentencia SQL devuelve el ProductName si encuentra ALGÚN registro en la tabla "OrderDetails" con Quantity mayor que 99 (esto devolverá TRUE porque la columna Quantity tiene algunos valores mayores que 99):

```sql
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity > 99
);
```

La siguiente sentencia SQL devuelve el ProductName si encuentra ALGÚN registro en la tabla "OrderDetails" con Quantity mayor que 1000 (esto devolverá FALSE porque la columna Quantity no tiene valores mayores que 1000):

```sql
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity > 1000
);
```

---

## 38. SQL ALL Operator

### The SQL ALL Operator

El operador `ALL` se usa para comparar un valor con cada valor devuelto por una subconsulta.

`ALL` se evalúa como TRUE si **todos los valores** del result-set de la subconsulta cumplen la condición.

`ALL` se usa normalmente con las sentencias `WHERE` y `HAVING`.

### ALL Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name operator ALL (subquery);
```

> **Nota (W3Schools):** el *operator* debe ser un operador de comparación estándar (`=`, `<>`, `!=`, `>`, `>=`, `<` o `<=`).

### Demo Database

Las tablas de demostración son las mismas que en el [capítulo 37](#37-sql-any-operator): "Products" (ProductID, ProductName, Price; 4 filas) y "OrderDetails" (OrderDetailID, ProductID, Quantity; 4 filas).

### SQL ALL Example

La siguiente sentencia SQL devuelve el ProductName si TODOS los registros de la tabla "OrderDetails" tienen Quantity igual a 10. Esto, por supuesto, devolverá FALSE porque la columna Quantity tiene muchos valores diferentes (no solo el valor 10):

```sql
SELECT ProductName
FROM Products
WHERE ProductID = ALL (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity = 10
);
```

---

## 39. SQL SELECT INTO Statement

### The SQL SELECT INTO Statement

La sentencia `SELECT INTO` se usa para crear una nueva tabla y llenarla con datos de una tabla existente.

`SELECT INTO` es útil para crear copias de seguridad (*backups*) o para crear una tabla temporal para análisis.

> **Nota (W3Schools):** la nueva tabla se creará con los mismos nombres de columna y tipos de datos definidos en la tabla de origen. Sin embargo, las claves primarias, los índices o las restricciones NOT NULL no se transfieren automáticamente.

### SELECT INTO Syntax

Copiar la tabla completa en una nueva tabla:

```sql
SELECT * INTO newtable [IN external_db]
FROM sourcetable
WHERE condition;
```

Copiar solo algunas columnas en una nueva tabla:

```sql
SELECT column1, column2, column3, ...
INTO newtable [IN external_db]
FROM sourcetable
WHERE condition;
```

### SQL SELECT INTO Examples

La siguiente sentencia SQL crea una copia de seguridad de la tabla "Customers":

```sql
SELECT * INTO CustomersBackup2026
FROM Customers;
```

La siguiente sentencia SQL crea una copia de seguridad de la tabla "Customers" en otra base de datos ('Backup.mdb'):

```sql
SELECT * INTO CustomersBackup2026 IN 'Backup.mdb'
FROM Customers;
```

La siguiente sentencia SQL copia solo algunas columnas de la tabla "Customers" en una nueva tabla:

```sql
SELECT CustomerName, ContactName INTO Customers2
FROM Customers;
```

La siguiente sentencia SQL copia solo los clientes de USA de la tabla "Customers" en una nueva tabla:

```sql
SELECT * INTO US_Customers
FROM Customers
WHERE Country = 'USA';
```

La siguiente sentencia SQL copia datos de más de una tabla en una nueva tabla:

```sql
SELECT Customers.CustomerName, Orders.OrderID INTO CustomersOrder
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
```

> **Tip (W3Schools):** `SELECT INTO` también puede usarse para crear una nueva tabla **vacía** con el esquema de otra. Basta con añadir una cláusula `WHERE` que haga que la consulta no devuelva datos:

```sql
SELECT * INTO newtable
FROM sourcetable
WHERE 1 = 0;
```

---

## 40. SQL INSERT INTO SELECT Statement

### The SQL INSERT INTO SELECT Statement

La sentencia `INSERT INTO SELECT` se usa para copiar datos de una tabla existente e insertarlos en otra tabla existente.

`INSERT INTO SELECT` requiere que los tipos de datos de las tablas de origen y destino coincidan.

> **Nota (W3Schools):** los registros existentes en la tabla de destino no se ven afectados.

### INSERT INTO SELECT Syntax

Copiar todas las columnas de una tabla a otra tabla:

```sql
INSERT INTO target_table
SELECT * FROM source_table
WHERE condition;
```

> **Nota (W3Schools):** si se omiten los nombres de las columnas, el número y el orden de las columnas de las tablas de origen y destino deben ser exactamente los mismos.

Copiar solo algunas columnas de una tabla a otra tabla:

```sql
INSERT INTO target_table (column1, column2, column3, ...)
SELECT column1, column2, column3, ...
FROM source_table
WHERE condition;
```

### Demo Database

Selección de la tabla "Customers" (primeras 3 filas, ver [Customers](#customers)).

Selección de la tabla "Suppliers" (en este capítulo el original escribe el encabezado `Postal Code` con espacio y la ciudad del proveedor 1 como `Londona`; se reproduce tal cual):

| SupplierID | SupplierName | ContactName | Address | City | Postal Code | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :---------- | :------ |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | Londona | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |

### SQL INSERT INTO SELECT Examples

**Ejemplo:** copiar "Suppliers" en "Customers" (las columnas que no se llenan con datos contendrán NULL):

```sql
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers;
```

**Ejemplo:** copiar "Suppliers" en "Customers" (copiar todas las columnas):

```sql
INSERT INTO Customers
SELECT * FROM Suppliers;
```

**Ejemplo:** copiar solo los proveedores alemanes en "Customers":

```sql
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers
WHERE Country='Germany';
```

---

## 41. SQL CASE Expression

### The SQL CASE Expression

La expresión `CASE` se usa para definir diferentes resultados según condiciones especificadas en una sentencia SQL.

`CASE` recorre las condiciones y se detiene en la primera que coincide (como una sentencia if-then-else). Es decir, en cuanto una condición es verdadera, deja de procesar y devuelve el resultado. Si ninguna condición es verdadera, devuelve el valor de la cláusula `ELSE`. Si no hay cláusula `ELSE` y ninguna condición es verdadera, devuelve NULL.

### CASE Syntax

```sql
CASE
  WHEN condition1 THEN result1
  WHEN condition2 THEN result2
  WHEN conditionN THEN resultN
  ELSE default_result
END;
```

### SQL CASE Example

Aquí se usa la expresión `CASE` para categorizar datos (Price) y se crea una nueva columna (PriceCategory) que muestra en qué categoría de precio está cada producto:

```sql
SELECT ProductName, Price,
CASE
  WHEN Price < 20 THEN 'Low Cost'
  WHEN Price BETWEEN 20 AND 50 THEN 'Medium Cost'
  ELSE 'High Cost'
END AS PriceCategory
FROM Products;
```

---

## 42. SQL NULL Functions

### SQL COALESCE(), IFNULL(), ISNULL(), and NVL() Functions

Las operaciones con valores NULL a veces pueden producir resultados inesperados.

SQL tiene algunas funciones integradas para manejar valores NULL. Las más comunes son:

| Function | Description |
| :------- | :---------- |
| `COALESCE()` | The preferred standard. (Works in MySQL, SQL Server and Oracle) |
| `IFNULL()` | (MySQL) |
| `ISNULL()` | (SQL Server) |
| `NVL()` | (Oracle) |
| `IsNull()` | (MS Access) |

> **Nota (W3Schools):** un valor `NULL` representa un dato desconocido o faltante en un campo de una base de datos. No es un valor en sí mismo, sino un marcador de posición que indica la ausencia de datos.

### Demo Database

Se supone la siguiente tabla "Products":

| PId | ProductName | Price | InStock | InOrder |
| :-- | :---------- | :---- | :------ | :------ |
| 1 | Jarlsberg | 10.45 | 16 | 15 |
| 2 | Mascarpone | 32.56 | 23 | *null* |
| 3 | Gorgonzola | 15.67 | 9 | 20 |

La columna "InOrder" es opcional y puede contener valores NULL.

Observa la siguiente sentencia SQL:

```sql
SELECT ProductName, Price * (InStock + InOrder)
FROM Products;
```

> **Nota (W3Schools):** en la sentencia SQL anterior, si alguno de los valores de "InOrder" es NULL, **¡el resultado será NULL!**

### The COALESCE() Function

`COALESCE()` es el estándar preferido para manejar posibles valores NULL.

`COALESCE()` devuelve el primer valor no NULL de una lista de valores.

`COALESCE()` funciona en [MySQL](https://www.w3schools.com/sql/func_mysql_coalesce.asp), [SQL Server](https://www.w3schools.com/sql/func_sqlserver_coalesce.asp) y Oracle (no en MS Access).

**Syntax:**

```sql
COALESCE(val1, val2, ...., val_n)
```

Aquí se usa `COALESCE()` para reemplazar los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + COALESCE(InOrder, 0))
FROM Products;
```

### The IFNULL() Function (MySQL)

La función [`IFNULL()`](https://www.w3schools.com/sql/func_mysql_ifnull.asp) de MySQL reemplaza NULL por un valor especificado.

**Syntax:**

```sql
IFNULL(expr, alt)
```

Aquí se reemplazan los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + IFNULL(InOrder, 0))
FROM Products;
```

### The ISNULL() Function (SQL Server)

La función [`ISNULL()`](https://www.w3schools.com/sql/func_sqlserver_isnull.asp) de SQL Server reemplaza NULL por un valor especificado.

**Syntax:**

```sql
ISNULL(expr, alt)
```

Aquí se reemplazan los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + ISNULL(InOrder, 0))
FROM Products;
```

### The NVL() Function (Oracle)

La función `NVL()` de Oracle reemplaza NULL por un valor especificado.

**Syntax:**

```sql
NVL(expr, alt)
```

Aquí se reemplazan los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + NVL(InOrder, 0))
FROM Products;
```

### The IsNull() Function (MS Access)

La función [`IsNull()`](https://www.w3schools.com/sql/func_msaccess_isnull.asp) de MS Access devuelve TRUE si la expresión es NULL, y FALSE en caso contrario.

**Syntax:**

```sql
IsNull(expr)
```

La función `IIf()` de MS Access devuelve una de dos partes, según la evaluación de la expresión.

**Syntax:**

```sql
IIf(expr, truepart, falsepart)
```

- *expr*: obligatorio. La expresión a evaluar.
- *truepart*: valor a devolver si *expr* es True.
- *falsepart*: valor a devolver si *expr* es False.

Aquí se reemplazan los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + IIf(IsNull(InOrder), 0, InOrder))
FROM Products;
```

---

## 43. SQL Stored Procedures

### What is a Stored Procedure?

Un *stored procedure* (procedimiento almacenado) es código SQL precompilado que se puede guardar y reutilizar.

Si hay una consulta SQL que se escribe una y otra vez, se puede guardar como stored procedure y luego simplemente llamarla para ejecutarla.

Un stored procedure también puede tener parámetros, de modo que puede actuar según el valor o los valores que se le pasen.

### Key Benefits of Stored Procedures

Los stored procedures se usan ampliamente en la administración de bases de datos y tienen los siguientes beneficios:

- **Code Reusability:** el mismo procedimiento puede ser llamado desde varias aplicaciones.
- **Improved Performance:** los stored procedures están precompilados y se ejecutan más rápido.
- **Database Security:** se pueden establecer permisos de usuario para ejecutar un procedimiento específico (limita el acceso directo a las tablas).
- **Easy Maintenance:** al actualizar un procedimiento, se actualizan automáticamente todos sus usos.

### Stored Procedure Syntax (SQL Server)

Para crear un stored procedure se usa la sentencia `CREATE PROCEDURE`:

```sql
CREATE PROCEDURE procedure_name
  @param1 datatype,
  @param2 datatype
AS
BEGIN
  -- SQL_statements to be executed
  SELECT column1, column2
  FROM table_name
  WHERE columnN = @paramN;
END;
```

> **Tip (W3Schools):** para ver la sintaxis de la base de datos MySQL, consulta [MySQL Stored Procedures](https://www.w3schools.com/mysql/mysql_stored_procedures.asp).

### Execute a Stored Procedure

Para ejecutar un stored procedure se usa la sentencia `EXEC`:

```sql
EXEC procedure_name @param1 = 'value1', @param2 = 'value2';
```

### Drop a Stored Procedure

Para eliminar un stored procedure se usa la sentencia `DROP PROCEDURE`:

```sql
DROP PROCEDURE procedure_name;
```

> **Tip (W3Schools):** para asegurarse de que `DROP PROCEDURE` no devuelva un error si el procedimiento no existe, se añade la cláusula `IF EXISTS`:

```sql
DROP PROCEDURE IF EXISTS procedure_name;
```

### Demo Database

Selección de la tabla "Customers" de la base de datos Northwind (primeras 4 filas, ver [Customers](#customers)).

### Stored Procedure Example

La siguiente sentencia SQL crea un stored procedure llamado "GetCustomersByCity" que sirve para seleccionar clientes de una ciudad concreta de la tabla "Customers":

```sql
CREATE PROCEDURE GetCustomersByCity
  @City nvarchar(50)
AS
BEGIN
  SELECT * FROM Customers
  WHERE City = @City;
END;
```

Aquí se ejecuta el stored procedure pasando una ciudad ('London') como parámetro, y el procedimiento devuelve los detalles relevantes de la tabla "Customers":

```sql
EXEC GetCustomersByCity @City = 'London';
```

### Stored Procedure With Multiple Parameters

Añadir múltiples parámetros es fácil. Solo hay que listar cada parámetro y su tipo de dato separados por coma, como se muestra a continuación.

La siguiente sentencia SQL crea un stored procedure que selecciona clientes de una ciudad concreta con un código postal concreto de la tabla "Customers":

```sql
CREATE PROCEDURE GetCustomersByCity
  @City nvarchar(50),
  @PostalCode nvarchar(10)
AS
BEGIN
  SELECT * FROM Customers
  WHERE City = @City AND PostalCode = @PostalCode;
END;
```

El stored procedure anterior se ejecuta así:

```sql
EXEC GetCustomersByCity @City = 'London', @PostalCode = 'WA1 1DP';
```

> **Nota (añadida):** el ejemplo de varios parámetros usa el mismo nombre de procedimiento (`GetCustomersByCity`) que el ejemplo anterior. Ver el [Appendix B](#appendix-b-notes-on-the-original-content).

---

## 44. SQL Comments

### SQL Comments

Los comentarios se usan para explicar código SQL, o para evitar temporalmente la ejecución de código SQL (por ejemplo, al depurar).

Los comentarios son ignorados por el motor de la base de datos.

SQL soporta comentarios de una línea con `--` y comentarios de varias líneas con `/* */`.

> **Nota (W3Schools):** los comentarios **no están soportados** en bases de datos Microsoft Access.

### SQL Single-line Comments

Los comentarios de una línea empiezan con `--` y continúan hasta el final de la línea.

Cualquier texto después de `--` y hasta el final de la línea será ignorado.

El siguiente ejemplo usa un comentario de una línea como explicación:

```sql
-- Selects all German customers
SELECT * FROM Customers
WHERE Country = 'Germany';
```

El siguiente ejemplo usa un comentario de una línea para anular el final de una línea:

```sql
SELECT * FROM Customers -- WHERE City='Berlin';
```

El siguiente ejemplo usa un comentario de una línea para evitar temporalmente la ejecución de una sentencia SQL:

```sql
-- SELECT * FROM Customers;
SELECT * FROM Products;
```

### SQL Multi-line Comments

Los comentarios de varias líneas empiezan con `/*` y terminan con `*/`.

Cualquier texto entre `/*` y `*/` será ignorado.

El siguiente ejemplo usa un comentario de varias líneas como explicación:

```sql
/* Selects all German customers
from Berlin */
SELECT * FROM Customers
WHERE Country = 'Germany' AND City = 'Berlin';
```

El siguiente ejemplo usa un comentario de varias líneas para ignorar muchas sentencias SQL:

```sql
/* SELECT * FROM Customers;
SELECT * FROM Products;
SELECT * FROM Orders;
SELECT * FROM Categories; */
SELECT * FROM Suppliers;
```

Para ignorar solo una parte de un código SQL también se puede usar un comentario de varias líneas:

```sql
SELECT CustomerName, /*City,*/ Country FROM Customers;
```

El siguiente ejemplo usa un comentario de varias líneas para ignorar parte de una sentencia SQL:

```sql
SELECT * FROM Customers WHERE (CustomerName LIKE 'L%'
OR CustomerName LIKE 'R%' /*OR CustomerName LIKE 'S%'
OR CustomerName LIKE 'T%'*/ OR CustomerName LIKE 'W%')
AND Country='USA'
ORDER BY CustomerName;
```

---

## 45. SQL Operators

### SQL Operators

Los operadores SQL son palabras clave y símbolos que se usan para realizar operaciones con valores de datos.

Los operadores SQL se usan en sentencias SQL como `SELECT`, `WHERE`, `LIKE`, etc.

Los operadores SQL se clasifican en los siguientes tipos:

- Arithmetic operators (operadores aritméticos)
- Comparison operators (operadores de comparación)
- Compound operators (operadores compuestos)
- Bitwise operators (operadores bit a bit)
- Logical operators (operadores lógicos)

> **Nota (añadida):** en las tablas de operadores aritméticos, de comparación y lógicos, la columna `Example` está vacía en el contenido recibido. En la página original esa columna probablemente contiene ejemplos o enlaces que no pudieron inspeccionarse. No se inventan.

### SQL Arithmetic Operators

| Operator | Description | Example |
| :------- | :---------- | :------ |
| `+` | Addition | |
| `-` | Subtraction | |
| `*` | Multiplication | |
| `/` | Division | |
| `%` | Modulus | |

### SQL Comparison Operators

| Operator | Description | Example |
| :------- | :---------- | :------ |
| `=` | Equal to | |
| `>` | Greater than | |
| `<` | Less than | |
| `>=` | Greater than or equal to | |
| `<=` | Less than or equal to | |
| `<>` | Not equal to | |

### SQL Compound Operators

| Operator | Description |
| :------- | :---------- |
| `+=` | Add equals |
| `-=` | Subtract equals |
| `*=` | Multiply equals |
| `/=` | Divide equals |
| `%=` | Modulo equals |
| `&=` | Bitwise AND equals |
| `^=` | Bitwise exclusive equals |
| `\|*=` | Bitwise OR equals |

> **Nota (añadida):** el símbolo `|*=` y la descripción "Bitwise exclusive equals" se reproducen tal como aparecen en el original. Ver el [Appendix B](#appendix-b-notes-on-the-original-content).

### SQL Bitwise Operators

| Operator | Description |
| :------- | :---------- |
| `&` | Bitwise AND |
| `\|` | Bitwise OR |
| `^` | Bitwise exclusive OR |
| `~` | Bitwise NOT |

### SQL Logical Operators

| Operator | Description | Example |
| :------- | :---------- | :------ |
| `ALL` | TRUE if all of the subquery values meet the condition | |
| `AND` | TRUE if all the conditions separated by AND is TRUE | |
| `ANY` | TRUE if any of the subquery values meet the condition | |
| `BETWEEN` | TRUE if the operand is within the range of comparisons | |
| `EXISTS` | TRUE if the subquery returns one or more records | |
| `IN` | TRUE if the operand is equal to one of a list of expressions | |
| `LIKE` | TRUE if the operand matches a pattern | |
| `NOT` | Displays a record if the condition(s) is NOT TRUE | |
| `OR` | TRUE if any of the conditions separated by OR is TRUE | |
| `SOME` | TRUE if any of the subquery values meet the condition | |

> **Nota (añadida):** el operador `SOME` aparece en esta tabla, pero el contenido recibido no incluye un capítulo sobre `SOME`.

---

## Appendix A: Demo Tables

Tablas de la base de datos de ejemplo **Northwind** que el original repite en varios capítulos. Aquí se muestran una sola vez.

### Customers

Enlace original: [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers). La tabla completa tiene 91 registros; aquí se reproducen las 5 primeras filas, como en el original. Algunos capítulos usan solo las 3 primeras filas.

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Products

Enlace original: [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products).

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :-------- | :---------- | :--------- | :--------- | :--- | :---- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18.00 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19.00 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.00 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

> **Nota (añadida):** en el capítulo `ORDER BY` el original muestra los precios sin decimales (18, 19, 10, 22, 21.35). Se unifican aquí con el formato de los demás capítulos (18.00, 19.00, ...). Los valores son los mismos.

### Orders

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :------ | :--------- | :--------- | :-------- | :-------- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

### Employees

Enlace original: [Employees](https://www.w3schools.com/sql/trysql.asp?filename=trysql_employees).

| EmployeeID | LastName | FirstName | BirthDate | Photo |
| :--------- | :------- | :-------- | :-------- | :---- |
| 1 | Davolio | Nancy | 1968-12-08 | EmpID1.pic |
| 2 | Fuller | Andrew | 1952-02-19 | EmpID2.pic |
| 3 | Leverling | Janet | 1963-08-30 | EmpID3.pic |

### Suppliers

| SupplierID | SupplierName | ContactName | Address | City | PostalCode | Country |
| :--------- | :----------- | :---------- | :------ | :--- | :--------- | :------ |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | London | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |

### OrderDetails

Enlace original: [OrderDetails](https://www.w3schools.com/sql/trysql.asp?filename=trysql_orderdetails).

| OrderDetailID | OrderID | ProductID | Quantity |
| :------------ | :------ | :-------- | :------- |
| 1 | 10248 | 11 | 12 |
| 2 | 10248 | 42 | 10 |
| 3 | 10248 | 72 | 5 |
| 4 | 10249 | 14 | 9 |
| 5 | 10249 | 51 | 40 |

---

## Appendix B: Notes on the Original Content

Este apéndice señala por separado posibles imprecisiones, incoherencias y faltantes detectados en el contenido proporcionado. **No se corrigieron en el cuerpo del documento.** Se conservó el texto y el código del original.

### B.1 Possible Inaccuracies or Inconsistencies

1. **NOT Greater Than / NOT Less Than ([capítulo 9](#9-sql-not-operator)):** el texto dice que la condición se expresa con `NOT` junto con el operador "mayor o igual que" (`>=`) / "menor o igual que" (`<=`), pero los ejemplos usan `>` y `<`.
2. **Compound operators ([capítulo 45](#45-sql-operators)):**
   - El símbolo del "Bitwise OR equals" aparece como `|*=`. Lo habitual sería `|=`.
   - `^=` se describe como "Bitwise exclusive equals". Parece faltar "OR" ("Bitwise exclusive OR equals").
3. **INSERT INTO, Syntax 2 ([capítulo 10](#10-sql-insert-into-statement)):** el texto indica que, si se insertan valores para **todas** las columnas, se pueden omitir los nombres, y que el orden de los valores debe coincidir con el de las columnas. Sin embargo, el ejemplo omite el valor de `CustomerID` (campo de autoincremento), por lo que no se insertan valores para todas las columnas de la tabla. El propio original aclara después que `CustomerID` se genera automáticamente.
4. **Aliases, concatenación ([capítulo 25](#25-sql-aliases)):** los tres ejemplos no producen el mismo formato. SQL Server y Oracle separan `PostalCode` y `City` con `' '`, mientras que el ejemplo de MySQL los separa con `', '`.
5. **Stored procedures ([capítulo 43](#43-sql-stored-procedures)):** el segundo ejemplo (varios parámetros) usa el mismo nombre de procedimiento que el primero (`GetCustomersByCity`). Si el primero ya fue creado, un segundo `CREATE PROCEDURE` con el mismo nombre daría error en SQL Server.
6. **Tabla Suppliers en INSERT INTO SELECT ([capítulo 40](#40-sql-insert-into-select-statement)):** el encabezado dice `Postal Code` (con espacio, en las demás tablas es `PostalCode`) y la ciudad del proveedor 1 aparece como `Londona` (en las demás tablas es `London`). Parecen erratas del original.
7. **Formato de `Price` en Products:** en el capítulo `ORDER BY` los precios se muestran sin decimales y en los demás con dos decimales (ver nota del [Appendix A](#products)).
8. **Texto de `FULL JOIN` ([capítulo 30](#30-sql-full-join)):** la sintaxis incluye una cláusula `WHERE condition`, pero el ejemplo del capítulo no la usa.
9. **Operador `SOME` ([capítulo 45](#45-sql-operators)):** aparece en la tabla de operadores lógicos, pero no hay capítulo sobre él en el contenido recibido.

### B.2 Incomplete or Missing Content

1. **Capítulo "SQL WHERE Clause":** no está incluido. Solo hay un fragmento ("Operators in The WHERE Clause") pegado al final del capítulo de `SELECT DISTINCT` ([capítulo 5](#5-operators-in-the-where-clause-fragment)).
2. **Capítulo "SQL Self Join" ([capítulo 31](#31-sql-self-join)):** solo se proporcionó el ejemplo, sin la introducción ni la sintaxis. Es posible que el contenido original lo tenga bajo el capítulo `FULL JOIN`.
3. **Sección vacía** tras "Using SQL in Your Web Site" ([capítulo 1](#1-introduction-to-sql)): puede corresponder a un elemento visual no capturado.
4. **Resultados de ejecución:** la mayoría de los ejemplos interactivos no incluyen su resultado en el contenido recibido. Solo se reproducen los resultados que el original muestra explícitamente como tablas.
5. **Columnas `Example` vacías** en las tablas de arithmetic, comparison y logical operators ([capítulo 45](#45-sql-operators)).
6. **Diagramas de joins:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` y `FULL OUTER JOIN` tienen imágenes en el original; solo se dispone de su URL.
7. **Elementos interactivos** (botón "Get your own SQL Server", editores "Try it Yourself", botón "Share"): no reproducibles en Markdown. Si se necesita el contenido que muestran, hay que proporcionarlo.