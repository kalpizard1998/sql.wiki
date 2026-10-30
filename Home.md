# Tutorial de SQL (basado en W3Schools)

Documentación en Markdown preparada para GitHub Wiki. Cubre la introducción a SQL, la sintaxis básica, las consultas de selección y filtrado, la modificación de datos, las funciones de agregación, los operadores, los `JOIN`, las operaciones de conjuntos, las subconsultas, las expresiones `CASE`, el manejo de `NULL`, los procedimientos almacenados, los comentarios y los operadores.

---

## Convenciones de este documento

| Etiqueta | Significado |
| :--- | :--- |
| **Nota (W3Schools)** / **Tip (W3Schools)** | Texto que proviene del contenido original. |
| **Nota (añadida)** / **Importante (añadida)** / **Advertencia (añadida)** / **Ejemplo (añadido)** | Aclaración añadida en esta documentación. No pertenece al original. |
| **Limitación de Markdown** | Funcionalidad de la página web que no puede reproducirse completamente en Markdown. |

**Convenciones sobre el contenido:**

- Los nombres de sentencias, cláusulas, funciones, tablas y columnas se mantienen en inglés, tal como en el original.
- En el original, los marcadores de posición de las sintaxis (por ejemplo, *column_name*, *table_name*) aparecen en cursiva. En los bloques de código se muestran como texto plano.
- Los bloques de código SQL conservan el código del original sin modificaciones.
- **Tablas de demostración:** en el original, la misma tabla de ejemplo se repite en cada capítulo. Aquí las tablas idénticas se reúnen una sola vez en el [Apéndice A](#apéndice-a-tablas-de-demostración) y cada capítulo enlaza a ellas. Las tablas que difieren entre capítulos (otras filas, otras columnas, resultados) se mantienen en el capítulo correspondiente.
- **Secciones repetidas:** cuando una sección es idéntica en dos capítulos, se desarrolla una vez y el segundo capítulo remite al primero.

> **Limitación de Markdown:** en la página original, cada ejemplo tiene el botón **"Get your own SQL Server"** (enlace a <https://www.w3schools.com/sql/sql_server.asp>) y un editor interactivo ("Try it Yourself") que ejecuta la consulta y muestra el resultado en tiempo real. Los botones **Share** y el editor no pueden reproducirse en Markdown. Los resultados de ejecución no estaban incluidos en el contenido proporcionado, así que **no se reproducen ni se inventan**. Solo aparecen los resultados que el original muestra como tablas.

---

## Índice

1. [Introduction to SQL](#1-introduction-to-sql)
2. [SQL Syntax](#2-sql-syntax)
3. [SQL SELECT Statement](#3-sql-select-statement)
4. [SQL SELECT DISTINCT Statement](#4-sql-select-distinct-statement)
5. [Operators in The WHERE Clause (fragmento)](#5-operators-in-the-where-clause-fragmento)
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
46. [Apéndice A: Tablas de demostración](#apéndice-a-tablas-de-demostración)
47. [Apéndice B: Observaciones sobre el contenido original](#apéndice-b-observaciones-sobre-el-contenido-original)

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
- SQL puede crear vistas (*views*) en una base de datos.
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

Los datos en un RDBMS se almacenan en objetos de base de datos llamados **tablas**. Una tabla es una colección de entradas de datos relacionadas y consta de **columnas** y **filas**.

Observa la tabla "Customers" (ver [Customers](#customers)).

**Ejemplo:**

```sql
SELECT * FROM Customers;
```

Las columnas de la tabla "Customers" son: `CustomerID`, `CustomerName`, `ContactName`, `Address`, `City`, `PostalCode` y `Country`. Una **columna** es una entidad **vertical** en una tabla.

Un **registro** (*record*), también llamado **fila** (*row*), es cada entrada individual que existe en una tabla. Por ejemplo, hay **91 registros** en la tabla Customers anterior. Un registro es una entidad **horizontal** en una tabla.

> **Limitación de Markdown:** en la página original, este ejemplo es un editor interactivo que muestra la tabla completa con sus 91 registros. Aquí solo se reproducen las primeras 5 filas (ver [Apéndice A](#customers)).

---

## 2. SQL Syntax

### SQL Statements

La mayoría de las acciones que se realizan sobre una base de datos se hacen con **sentencias SQL** (*SQL statements*).

Las sentencias SQL están formadas por palabras clave fáciles de entender.

La siguiente sentencia SQL selecciona todos los registros de la tabla "Customers":

**Ejemplo:** seleccionar todos los registros de la tabla Customers:

```sql
SELECT * FROM Customers;
```

### Database Tables

Una base de datos suele contener una o más tablas. Cada tabla se identifica por un nombre (por ejemplo, "Customers" u "Orders") y contiene registros (filas) con datos.

En este tutorial se usa la conocida base de datos de ejemplo **Northwind** (incluida en MS Access y MS SQL Server).

Selección de la tabla [**Customers**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos: ver [Apéndice A](#customers).

La tabla contiene cinco registros (uno por cada cliente) y siete columnas (`CustomerID`, `CustomerName`, `ContactName`, `Address`, `City`, `PostalCode` y `Country`).

### Keep in Mind That...

- Las palabras clave de SQL **NO distinguen mayúsculas de minúsculas**: `select` es lo mismo que `SELECT`.

En este tutorial todas las palabras clave de SQL se escriben en mayúsculas.

### Semicolon after SQL Statements?

Algunos sistemas de bases de datos requieren un punto y coma al final de cada sentencia SQL.

El punto y coma es la forma estándar de separar cada sentencia SQL en los sistemas de bases de datos que permiten ejecutar más de una sentencia SQL en la misma llamada al servidor.

En este tutorial se usa punto y coma al final de cada sentencia SQL.

### Some of The Most Important SQL Commands

| Comando | Descripción |
| :--- | :--- |
| `SELECT` | Extrae datos de una base de datos |
| `UPDATE` | Actualiza datos en una base de datos |
| `DELETE` | Elimina datos de una base de datos |
| `INSERT INTO` | Inserta nuevos datos en una base de datos |
| `CREATE DATABASE` | Crea una nueva base de datos |
| `ALTER DATABASE` | Modifica una base de datos |
| `CREATE TABLE` | Crea una nueva tabla |
| `ALTER TABLE` | Modifica una tabla |
| `DROP TABLE` | Elimina una tabla |
| `CREATE INDEX` | Crea un índice (clave de búsqueda) |
| `DROP INDEX` | Elimina un índice |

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

## 5. Operators in The WHERE Clause (fragmento)

> **Advertencia (añadida):** el contenido proporcionado **no incluye el capítulo "SQL WHERE Clause"**. Solo contiene el fragmento siguiente, que en el original aparece pegado al final del capítulo de `SELECT DISTINCT`. Se conserva como sección independiente. Ver el [Apéndice B](#apéndice-b-observaciones-sobre-el-contenido-original).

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

La palabra clave `ORDER BY` se usa para ordenar el conjunto de resultados (*result-set*) de forma ascendente o descendente.

`ORDER BY` ordena el conjunto de resultados de forma **ascendente (`ASC`) por defecto**.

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

> **Nota (añadida):** el texto del original menciona `>=`, pero el ejemplo usa `>`. Ver el [Apéndice B](#apéndice-b-observaciones-sobre-el-contenido-original).

### NOT Less Than

La condición "NOT Less Than" se expresa con el operador `NOT` junto con el operador estándar menor o igual que (`<=`).

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que no es menor que 50:

```sql
SELECT * FROM Customers
WHERE NOT CustomerId < 50;
```

> **Nota (añadida):** el texto del original menciona `<=`, pero el ejemplo usa `<`. Ver el [Apéndice B](#apéndice-b-observaciones-sobre-el-contenido-original).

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

Una **función de agregación** (*aggregate function*) es una función que realiza un cálculo sobre un conjunto de valores y devuelve un único valor.

Las funciones de agregación se usan a menudo con la cláusula `GROUP BY` de la sentencia `SELECT`. La cláusula `GROUP BY` divide el conjunto de resultados en grupos de valores, y la función de agregación puede usarse para devolver un único valor por cada grupo.

Las funciones de agregación más usadas son:

| Función | Descripción |
| :--- | :--- |
| `MIN()` | Devuelve el valor más pequeño de una columna |
| `MAX()` | Devuelve el valor más grande de una columna |
| `COUNT()` | Devuelve el número de filas de un conjunto |
| `SUM()` | Devuelve la suma de una columna numérica |
| `AVG()` | Devuelve el valor promedio de una columna numérica |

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

| Forma | Comportamiento |
| :--- | :--- |
| `COUNT(*)` | Cuenta el número total de filas de una tabla (incluyendo valores NULL). |
| `COUNT(columnname)` | Cuenta todos los valores no nulos de la columna. |
| `COUNT(DISTINCT columnname)` | Cuenta solo los valores únicos y no nulos de la columna. |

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

| Símbolo | Descripción |
| :------ | :---------- |
| `%` | Representa cero o más caracteres |
| `_` | Representa un solo carácter |
| `[]` | Representa cualquier carácter individual dentro de los corchetes \* |
| `^` | Representa cualquier carácter que no esté entre los corchetes \* |
| `-` | Representa cualquier carácter individual dentro del rango especificado \* |
| `{}` | Representa cualquier carácter escapado \*\* |

\* No soportado en bases de datos PostgreSQL y MySQL.

\*\* Soportado solo en bases de datos Oracle.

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

> **Nota (añadida):** los separadores entre `PostalCode` y `City` difieren entre los ejemplos (SQL Server y Oracle usan `' '`; MySQL usa `', '`). Ver el [Apéndice B](#apéndice-b-observaciones-sobre-el-contenido-original).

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

### Cuándo son útiles los alias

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

| Tipo | Descripción |
| :--- | :---------- |
| `(INNER) JOIN` | Devuelve solo las filas que tienen **valores coincidentes** en ambas tablas |
| `LEFT (OUTER) JOIN` | Devuelve **todas las filas de la tabla izquierda** y solo las filas coincidentes de la tabla derecha |
| `RIGHT (OUTER) JOIN` | Devuelve **todas las filas de la tabla derecha** y solo las filas coincidentes de la tabla izquierda |
| `FULL (OUTER) JOIN` | Devuelve **todas las filas** cuando hay una coincidencia en la tabla izquierda o en la derecha |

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

> **Limitación de Markdown:** en el original, el diagrama de `INNER JOIN` es una imagen (diagrama de Venn) alojada en W3Schools. Aquí se enlaza a la URL
