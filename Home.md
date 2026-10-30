# SQL Tutorial

> **Limitación de Markdown:** en la página original, cada ejemplo incluye el botón "Get your own SQL Server" y un editor interactivo ("Try it Yourself") que ejecuta la consulta y muestra el resultado en tiempo real. Estos elementos no pueden reproducirse en Markdown. Aquí solo se incluyen los resultados que el original muestra como tablas.

---

## Introduction to SQL

### What is SQL?

SQL es un lenguaje estándar para acceder a bases de datos y manipularlas.

- SQL significa Structured Query Language
- SQL permite acceder a bases de datos y manipularlas
- SQL se convirtió en un estándar del American National Standards Institute (ANSI) en 1986, y de la International Organization for Standardization (ISO) en 1987

### What Can SQL do?

- SQL puede ejecutar consultas (queries) contra una base de datos
- SQL puede recuperar datos de una base de datos
- SQL puede insertar registros en una base de datos
- SQL puede actualizar registros en una base de datos
- SQL puede eliminar registros de una base de datos
- SQL puede crear nuevas bases de datos
- SQL puede crear nuevas tablas en una base de datos
- SQL puede crear stored procedures en una base de datos
- SQL puede crear views en una base de datos
- SQL puede establecer permisos sobre tablas, procedimientos y vistas

### SQL is a Standard - BUT....

Aunque SQL es un estándar ANSI/ISO, existen diferentes versiones del lenguaje SQL.

Sin embargo, para ser compatibles con el estándar ANSI, todas soportan al menos los comandos principales (como `SELECT`, `UPDATE`, `DELETE`, `INSERT`, `WHERE`) de manera similar.

**Note:** La mayoría de los programas de bases de datos SQL también tienen sus propias extensiones propietarias, además del estándar SQL.

### Using SQL in Your Web Site

Para construir un sitio web que muestre datos de una base de datos, se necesita:

- Un programa de base de datos RDBMS (por ejemplo, MS Access, SQL Server, MySQL)
- Usar un lenguaje de scripting del lado del servidor, como PHP o ASP
- Usar SQL para obtener los datos deseados
- Usar HTML / CSS para dar estilo a la página

### RDBMS

RDBMS significa Relational Database Management System.

RDBMS es la base de SQL y de todos los sistemas de bases de datos modernos, como MS SQL Server, IBM DB2, Oracle, MySQL y Microsoft Access.

Los datos en un RDBMS se almacenan en objetos de base de datos llamados tables. Una tabla es una colección de entradas de datos relacionadas y consta de columns y rows.

Observa la tabla "Customers":

**Example**

```sql
SELECT * FROM Customers;
```

Las columnas de la tabla "Customers" son CustomerID, CustomerName, ContactName, Address, City, PostalCode y Country. Una columna es una entidad vertical en una tabla.

Un record, también llamado row, es cada entrada individual que existe en una tabla. Por ejemplo, hay 91 records en la tabla Customers anterior. Un record es una entidad horizontal en una tabla.

---

## SQL Syntax

### SQL Statements

La mayoría de las acciones que se realizan sobre una base de datos se hacen con SQL statements.

Las sentencias SQL están formadas por palabras clave fáciles de entender.

La siguiente sentencia SQL selecciona todos los records de la tabla "Customers":

**Example**

Select all records from the Customers table:

```sql
SELECT * FROM Customers;
```

En este tutorial se aprenden todas las diferentes sentencias SQL.

### Database Tables

Una base de datos suele contener una o más tablas. Cada tabla se identifica por un nombre (por ejemplo, "Customers" u "Orders") y contiene records (rows) con datos.

En este tutorial se usa la conocida base de datos de ejemplo Northwind (incluida en MS Access y MS SQL Server).

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

La tabla anterior contiene cinco records (uno por cada cliente) y siete columnas (CustomerID, CustomerName, ContactName, Address, City, PostalCode y Country).

### Keep in Mind That...

- Las palabras clave de SQL NO distinguen mayúsculas de minúsculas: `select` es lo mismo que `SELECT`

En este tutorial todas las palabras clave de SQL se escriben en mayúsculas.

### Semicolon after SQL Statements?

Algunos sistemas de bases de datos requieren un punto y coma al final de cada sentencia SQL.

El punto y coma es la forma estándar de separar cada sentencia SQL en los sistemas de bases de datos que permiten ejecutar más de una sentencia SQL en la misma llamada al servidor.

En este tutorial se usa punto y coma al final de cada sentencia SQL.

### Some of The Most Important SQL Commands

- `SELECT` - extrae datos de una base de datos
- `UPDATE` - actualiza datos en una base de datos
- `DELETE` - elimina datos de una base de datos
- `INSERT INTO` - inserta nuevos datos en una base de datos
- `CREATE DATABASE` - crea una nueva base de datos
- `ALTER DATABASE` - modifica una base de datos
- `CREATE TABLE` - crea una nueva tabla
- `ALTER TABLE` - modifica una tabla
- `DROP TABLE` - elimina una tabla
- `CREATE INDEX` - crea un índice (clave de búsqueda)
- `DROP INDEX` - elimina un índice

---

## SQL SELECT Statement

### The SQL SELECT Statement

La sentencia `SELECT` se usa para seleccionar datos de una base de datos.

**Example**

Return data from the Customers table:

```sql
SELECT CustomerName, City FROM Customers;
```

### SELECT Syntax

```sql
SELECT column1, column2, ...
FROM table_name;
```

Aquí, *column1, column2, ...* son los **column names** de la tabla de la que se quieren seleccionar datos.

*table_name* representa el **name of the table** de la que se quieren seleccionar datos.

### Demo Database

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Select ALL Columns

Para seleccionar TODAS las columnas, sin especificar cada nombre de columna, se usa la sintaxis `SELECT *`:

**Example**

Select ALL columns from the "Customers" table:

```sql
SELECT * FROM Customers;
```

---

## SQL SELECT DISTINCT Statement

### The SQL SELECT DISTINCT Statement

La sentencia `SELECT DISTINCT` se usa para devolver solo valores distintos (únicos).

En una tabla, una columna puede contener varios valores duplicados, y a veces se quieren listar solo los valores únicos.

**Example**

Select all the distinct (unique) countries from the "Customers" table:

```sql
SELECT DISTINCT Country FROM Customers;
```

### SELECT DISTINCT Syntax

```sql
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

### Demo Database

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### SELECT Example Without DISTINCT

Si se omite la palabra clave `DISTINCT`, la sentencia SQL devuelve el valor de "Country" de todos los records de la tabla "Customers":

**Example**

```sql
SELECT Country FROM Customers;
```

### Count Distinct Values

Al usar la función `COUNT()` con la palabra clave `DISTINCT`, se puede contar el número de países únicos.

**Example**

```sql
SELECT COUNT(DISTINCT Country) FROM Customers;
```

**Note:** `COUNT(DISTINCT column_name)` no es compatible con bases de datos Microsoft Access.

Esta es una solución alternativa para MS Access:

**Example**

```sql
SELECT Count(*) AS DistinctCountries
FROM (SELECT DISTINCT Country FROM Customers);
```

Más adelante en este tutorial se aprende más sobre la función `COUNT()`.

### Operators in The WHERE Clause

Se pueden usar otros operadores además del operador `=` para filtrar la búsqueda.

**Example**

Select all customers with a CustomerID greater than 80:

```sql
SELECT * FROM Customers
WHERE CustomerID > 80;
```

---

## SQL ORDER BY Keyword

### The SQL ORDER BY

La palabra clave `ORDER BY` se usa para ordenar el result-set de forma ascendente o descendente.

La palabra clave `ORDER BY` ordena el result-set de forma ascendente (ASC) por defecto.

**Example**

Sort the products from lowest to highest price:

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

A continuación, una selección de la tabla [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products) usada en los ejemplos:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

### ORDER BY DESC

Para ordenar los records de forma descendente, se usa la palabra clave `DESC`.

**Example**

Sort the products from highest to lowest price:

```sql
SELECT * FROM Products
ORDER BY Price DESC;
```

### Order Alphabetically

Para valores de tipo string, la palabra clave `ORDER BY` ordena los valores de la columna alfabéticamente:

**Example**

Sort the ProductName column in alphabetically order:

```sql
SELECT * FROM Products
ORDER BY ProductName;
```

### Alphabetically DESC

Para ordenar los valores de texto de una columna de forma descendente, se usa la palabra clave `DESC`:

**Example**

Sort the ProductName column in descending alphabetically order:

```sql
SELECT * FROM Products
ORDER BY ProductName DESC;
```

### ORDER BY Several Columns

La siguiente sentencia SQL selecciona todos los clientes de la tabla "Customers" y los ordena por las columnas "Country" y "CustomerName".

Esto significa que primero ordena por Country y, si algunos records tienen el mismo Country, los ordena por CustomerName:

**Example**

```sql
SELECT * FROM Customers
ORDER BY Country, CustomerName;
```

### Combine ASC and DESC

La siguiente sentencia SQL selecciona todos los clientes de la tabla "Customers" y los ordena de forma ASCENDENTE por "Country" y DESCENDENTE por la columna "CustomerName":

**Example**

```sql
SELECT * FROM Customers
ORDER BY Country ASC, CustomerName DESC;
```

---

## SQL AND Operator

### The SQL AND Operator

La cláusula `WHERE` puede contener uno o varios operadores `AND`.

El operador `AND` se usa para filtrar records según más de una condición.

**Note:** El operador `AND` muestra un record si **todas** las condiciones son TRUE.

La siguiente sentencia SQL selecciona todos los clientes de España cuyo nombre empieza con la letra 'G':

**Example**

Select all customers where Country is "Spain" AND CustomerName starts with the letter 'G':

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

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### All Conditions Must Be True

La siguiente sentencia SQL selecciona todos los clientes donde Country es "Brazil" Y City es "Rio de Janeiro" Y CustomerID es mayor que 50:

**Example**

```sql
SELECT * FROM Customers
WHERE Country = 'Brazil'
AND City = 'Rio de Janeiro'
AND CustomerID > 50;
```

### AND vs. OR

El operador `AND` muestra un record si **todas** las condiciones son TRUE.

El operador `OR` muestra un record si **alguna** de las condiciones es TRUE.

### Combining AND and OR

También se pueden combinar los operadores `AND` y `OR`.

La siguiente sentencia SQL selecciona todos los clientes de España cuyo nombre empieza con "G" o con "R" (asegúrate de usar paréntesis para obtener el resultado correcto):

**Example**

Select all Spanish customers that starts with either "G" or "R":

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

Sin paréntesis, la sentencia SQL anterior devolvería todos los clientes de España cuyo nombre empieza con "G", *más* todos los clientes cuyo nombre empieza con "R", sin importar el valor de Country:

**Example**

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';
```

---

## SQL OR Operator

### The SQL OR Operator

La cláusula `WHERE` puede contener uno o más operadores `OR`.

El operador `OR` se usa para filtrar records según más de una condición.

**Note:** El operador `OR` muestra un record si **alguna** de las condiciones es TRUE.

La siguiente sentencia SQL selecciona todos los clientes de Germany OR Spain:

**Example**

Select all customers where Country is "Germany" OR "Spain":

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

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### At Least One Condition Must Be True

La siguiente sentencia SQL selecciona todos los clientes donde City es "Berlin", OR CustomerName empieza con la letra "G", OR Country es "Norway":

**Example**

```sql
SELECT * FROM Customers
WHERE City = 'Berlin' OR CustomerName LIKE 'G%' OR Country = 'Norway';
```

### AND vs. OR

El operador `AND` muestra un record si **todas** las condiciones son TRUE.

El operador `OR` muestra un record si **alguna** de las condiciones es TRUE.

### Combining AND and OR

También se pueden combinar los operadores `AND` y `OR`.

La siguiente sentencia SQL selecciona todos los clientes de España cuyo nombre empieza con "G" o con "R" (asegúrate de usar paréntesis para obtener el resultado correcto):

**Example**

Select all Spanish customers that starts with either "G" or "R":

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

Sin paréntesis, la sentencia SQL anterior devolvería todos los clientes de España cuyo nombre empieza con "G", *más* todos los clientes cuyo nombre empieza con "R", sin importar el valor de Country:

**Example**

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';
```

---

## SQL NOT Operator

### The NOT Operator

El operador `NOT` se usa en la cláusula `WHERE` para devolver todos los records que NO cumplen los criterios especificados. Invierte el resultado de una condición de verdadero a falso y viceversa.

La siguiente sentencia SQL selecciona todos los clientes que NO son de España:

**Example**

Select only the customers that are NOT from Spain:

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

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### The NOT LIKE Operator

El operador `NOT LIKE` se usa en la cláusula `WHERE` para excluir filas que coinciden con un patrón de caracteres especificado.

Hay dos wildcards que se usan a menudo junto con el operador `NOT LIKE`:

- Un signo de porcentaje `%` - representa cero, uno o varios caracteres
- Un signo de guion bajo `_` - representa un solo carácter

La siguiente sentencia SQL selecciona todos los clientes cuyo nombre NO empieza con la letra "A":

**Example**

Select customers that does not start with the letter 'A':

```sql
SELECT * FROM Customers
WHERE CustomerName NOT LIKE 'A%';
```

### The NOT BETWEEN Operator

El operador `NOT BETWEEN` se usa en la cláusula `WHERE` para seleccionar filas donde un valor queda fuera de un rango inclusivo especificado.

El operador `NOT BETWEEN` puede usarse con valores numéricos, de texto o de fecha.

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que NO está entre 10 y 60:

**Example**

Select customers with a customerID not between 10 and 60:

```sql
SELECT * FROM Customers
WHERE CustomerID NOT BETWEEN 10 AND 60;
```

### The NOT IN Operator

El operador `NOT IN` se usa en la cláusula `WHERE` para excluir filas que coinciden con cualquier valor de una lista especificada o del resultado de una subquery.

La siguiente sentencia SQL selecciona todos los clientes con City NOT IN "Paris" o "London":

**Example**

Select customers that are not from Paris or London:

```sql
SELECT * FROM Customers
WHERE City NOT IN ('Paris', 'London');
```

### NOT Greater Than

La condición "NOT Greater Than" se expresa con el operador `NOT` junto con el operador estándar mayor o igual que (>=).

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID no mayor que 50:

**Example**

Select customers with a CustomerId not greater than 50:

```sql
SELECT * FROM Customers
WHERE NOT CustomerID > 50;
```

### NOT Less Than

La condición "NOT Less Than" se expresa con el operador `NOT` junto con el operador estándar menor o igual que (<=).

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID no menor que 50:

**Example**

Select customers with a CustomerID not less than 50:

```sql
SELECT * FROM Customers
WHERE NOT CustomerId < 50;
```

---

## SQL INSERT INTO Statement

### The SQL INSERT INTO Statement

La sentencia `INSERT INTO` se usa para insertar nuevos records en una tabla.

Es posible escribir la sentencia `INSERT INTO` de dos maneras:

### Syntax 1

Especificar tanto los nombres de las columnas como los valores a insertar:

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

### Syntax 2

Si se insertan valores para TODAS las columnas de la tabla, se pueden omitir los nombres de las columnas.

Sin embargo, el orden de los valores debe ser el mismo que el orden de las columnas en la tabla:

```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

### Demo Database

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 89 | White Clover Markets | Karl Jablonski | 305 - 14th Ave. S. Suite 3B | Seattle | 98128 | USA |
| 90 | Wilman Kala | Matti Karttunen | Keskuskatu 45 | Helsinki | 21240 | Finland |
| 91 | Wolski | Zbyszek | ul. Filtrowa 68 | Walla | 01-012 | Poland |

### INSERT INTO Example

Aquí se insertan valores para TODAS las columnas de la tabla, por lo que se omiten los nombres de las columnas.

La siguiente sentencia SQL inserta un nuevo record en la tabla "Customers":

**Example**

```sql
INSERT INTO Customers
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```

El último record de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 92 | Cardinal | Tom B. Erichsen | Skagen 21 | Stavanger | 4006 | Norway |

**¡Observa que no se insertó ningún número en el campo CustomerID!**

La columna CustomerID es un campo [auto-increment](https://www.w3schools.com/sql/sql_autoincrement.asp) y se genera automáticamente cuando se inserta un nuevo record.

### Insert Data Only in Specific Columns

Aquí se insertan valores solo en algunas columnas específicas de la tabla.

La siguiente sentencia SQL inserta un nuevo record, pero solo inserta datos en las columnas "CustomerName", "City" y "Country" (CustomerID se actualizará automáticamente):

**Example**

```sql
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');
```

El último record de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 92 | Cardinal | null | null | Stavanger | null | Norway |

### Insert Multiple Rows

Para insertar varias filas de datos, se usa la misma sentencia `INSERT INTO`, pero con múltiples valores:

La siguiente sentencia SQL inserta tres nuevos records en la tabla "Customers":

**Example**

```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES
('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway'),
('Greasy Burger', 'Per Olsen', 'Gateveien 15', 'Sandnes', '4306', 'Norway'),
('Tasty Tee', 'Finn Egan', 'Streetroad 19B', 'Liverpool', 'L1 0AA', 'UK');
```

---

## SQL NULL Values

### What is a NULL Value?

Si un campo de una tabla es opcional, es posible insertar o actualizar un record sin añadir ningún valor a ese campo. De esta forma, el campo se guarda con un valor `NULL`.

Un valor `NULL` representa un dato desconocido, faltante o no aplicable en un campo de una base de datos. No es un valor en sí mismo, sino un marcador de posición que indica la ausencia de datos.

**Note:** Un valor `NULL` es diferente de cero (0) o de una cadena vacía (''). Un campo con valor `NULL` es uno que se ha dejado en blanco durante la creación del record.

### How to Test for NULL Values?

No es posible comprobar valores NULL con operadores de comparación, como =, < o <>.

En su lugar, hay que usar los operadores `IS NULL` e `IS NOT NULL`.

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

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### The IS NULL Operator

El operador `IS NULL` se usa para comprobar valores vacíos (valores NULL).

La siguiente sentencia SQL lista todos los clientes con un valor NULL en el campo "Address":

**Example**

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NULL;
```

**Tip:** Usa siempre `IS NULL` para buscar valores NULL.

### The IS NOT NULL Operator

El operador `IS NOT NULL` se usa para comprobar valores no vacíos (valores NOT NULL).

La siguiente sentencia SQL lista todos los clientes con un valor en el campo "Address":

**Example**

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NOT NULL;
```

---

## SQL UPDATE Statement

### The SQL UPDATE Statement

La sentencia `UPDATE` se usa para actualizar o modificar uno o más records de una tabla.

### UPDATE Syntax

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

**Note:** ¡Ten cuidado al actualizar records de una tabla! Observa la cláusula `WHERE` en la sentencia `UPDATE`. La cláusula `WHERE` especifica qué record(s) deben actualizarse. ¡Si se omite la cláusula `WHERE`, se actualizarán todos los records de la tabla!

### Demo Database

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### UPDATE Table

La siguiente sentencia SQL actualiza el record con CustomerID = 1, con una nueva persona de contacto Y una nueva ciudad.

**Example**

```sql
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City= 'Frankfurt'
WHERE CustomerID = 1;
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Alfred Schmidt | Obere Str. 57 | Frankfurt | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### UPDATE Multiple Records

La cláusula `WHERE` determina qué records se actualizarán.

La siguiente sentencia SQL actualizará el ContactName a "Juan" para TODOS los records donde country es "Mexico":

**Example**

```sql
UPDATE Customers
SET ContactName='Juan'
WHERE Country='Mexico';
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Alfred Schmidt | Obere Str. 57 | Frankfurt | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Juan | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Juan | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Update Warning!

Ten cuidado al actualizar records. ¡Si se omite la cláusula `WHERE`, TODOS los records se actualizarán!

La siguiente sentencia SQL actualizará el ContactName a "Juan" para TODOS los records:

**Example**

```sql
UPDATE Customers
SET ContactName='Juan';
```

---

## SQL DELETE Statement

### The SQL DELETE Statement

La sentencia `DELETE` se usa para eliminar records existentes de una tabla.

### DELETE Syntax

```sql
DELETE FROM table_name WHERE condition;
```

**Note:** ¡Ten cuidado al eliminar records de una tabla! Observa la cláusula `WHERE` en la sentencia `DELETE`. La cláusula `WHERE` especifica qué record(s) deben eliminarse. ¡Si se omite la cláusula `WHERE`, se eliminarán todos los records de la tabla!

### Demo Database

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### SQL DELETE Example

La siguiente sentencia SQL elimina al cliente "Alfreds Futterkiste" de la tabla "Customers":

**Example**

```sql
DELETE FROM Customers WHERE CustomerName='Alfreds Futterkiste';
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Delete All Records

Es posible eliminar todos los records de una tabla, sin eliminar la tabla. Esto significa que la estructura de la tabla, sus atributos y sus índices permanecerán intactos.

**Syntax**

```sql
DELETE FROM table_name;
```

La siguiente sentencia SQL elimina TODOS los records de la tabla "Customers", sin eliminar la tabla:

**Example**

```sql
DELETE FROM Customers;
```

### Delete a Table

Para eliminar la tabla por completo, se usa la sentencia `DROP TABLE`:

**Syntax**

```sql
DROP TABLE table_name;
```

La siguiente sentencia SQL elimina la tabla "Customers" completa:

**Example**

Delete entire "Customers" table:

```sql
DROP TABLE Customers;
```

---

## SQL SELECT TOP, LIMIT and FETCH FIRST

### The SQL SELECT TOP Clause

La cláusula `SELECT TOP` se usa para limitar el número de records a devolver.

La cláusula `SELECT TOP` es útil en tablas grandes con miles de records. Devolver un gran número de records puede afectar el rendimiento.

La siguiente sentencia SQL selecciona solo los primeros 3 records de la tabla "Customers":

**Example**

Select only the first 3 records of the Customers table:

```sql
SELECT TOP 3 * FROM Customers;
```

**Note:** No todos los sistemas de bases de datos soportan la cláusula `SELECT TOP`. MySQL soporta la cláusula `LIMIT` para seleccionar un número limitado de records, mientras que Oracle usa `FETCH FIRST n ROWS ONLY`.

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

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### MySQL - The LIMIT Clause

La siguiente sentencia SQL muestra el ejemplo equivalente para MySQL:

**Example**

Select the first 3 records of the Customers table:

```sql
SELECT * FROM Customers
LIMIT 3;
```

### Oracle - The FETCH FIRST Clause

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

**Example**

Select the first 3 records of the Customers table:

```sql
SELECT * FROM Customers
FETCH FIRST 3 ROWS ONLY;
```

### SQL TOP PERCENT Example

Aquí se usa la cláusula `SELECT TOP` con la sintaxis de percent.

La siguiente sentencia SQL selecciona el primer 50% de los records de la tabla "Customers" (para SQL Server/MS Access):

**Example**

```sql
SELECT TOP 50 PERCENT * FROM Customers;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

**Example**

```sql
SELECT * FROM Customers
FETCH FIRST 50 PERCENT ROWS ONLY;
```

### SELECT TOP with WHERE

La siguiente sentencia SQL selecciona los primeros tres records de la tabla "Customers", donde Country es "Germany" (para SQL Server/MS Access):

**Example**

```sql
SELECT TOP 3 * FROM Customers
WHERE Country = 'Germany';
```

La siguiente sentencia SQL muestra el ejemplo equivalente para MySQL:

**Example**

```sql
SELECT * FROM Customers
WHERE Country = 'Germany'
LIMIT 3;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

**Example**

```sql
SELECT * FROM Customers
WHERE Country = 'Germany'
FETCH FIRST 3 ROWS ONLY;
```

### SELECT TOP and ORDER BY

Se añade la palabra clave `ORDER BY` cuando se quiere ordenar el resultado y devolver los primeros 3 records del resultado ordenado.

Para SQL Server y MS Access:

**Example**

Sort the result reverse alphabetically by CustomerName, and return the first 3 records:

```sql
SELECT TOP 3 * FROM Customers
ORDER BY CustomerName DESC;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para MySQL:

**Example**

```sql
SELECT * FROM Customers
ORDER BY CustomerName DESC
LIMIT 3;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

**Example**

```sql
SELECT * FROM Customers
ORDER BY CustomerName DESC
FETCH FIRST 3 ROWS ONLY;
```

---

## SQL Aggregate Functions

### SQL Aggregate Functions

Una aggregate function es una función que realiza un cálculo sobre un conjunto de valores y devuelve un único valor.

Las aggregate functions se usan a menudo con la cláusula `GROUP BY` de la sentencia `SELECT`. La cláusula `GROUP BY` divide el result-set en grupos de valores, y la aggregate function puede usarse para devolver un único valor por cada grupo.

Las aggregate functions de SQL más usadas son:

- `MIN()` - devuelve el valor más pequeño de una columna
- `MAX()` - devuelve el valor más grande de una columna
- `COUNT()` - devuelve el número de filas de un conjunto
- `SUM()` - devuelve la suma de una columna numérica
- `AVG()` - devuelve el valor promedio de una columna numérica

Las aggregate functions ignoran los valores null (excepto `COUNT(*)`).

Las aggregate functions anteriores se explican en los siguientes capítulos.

---

## SQL MIN() Function

### The SQL MIN() Function

La función `MIN()` devuelve el valor más pequeño de la columna seleccionada.

La función `MIN()` funciona con tipos de datos numéricos, string y de fecha.

**MIN() Example**

Return the lowest price in the Price column, in the "Products" table:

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

A continuación, una selección de la tabla [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products) usada en los ejemplos:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18.00 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19.00 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.00 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

### Set Column Name (Alias)

Al usar `MIN()`, la columna devuelta no tendrá nombre.

Se usa la palabra clave `AS` para darle a la columna un nombre descriptivo:

**Example**

```sql
SELECT MIN(Price) AS SmallestPrice
FROM Products;
```

### Use MIN() with Date Column

La siguiente sentencia SQL devuelve el BirthDate más temprano de la columna BirthDate, en la tabla [Employees](https://www.w3schools.com/sql/trysql.asp?filename=trysql_employees):

**Example**

```sql
SELECT MIN(BirthDate) AS EarliestBirthdate
FROM Employees;
```

### Use MIN() with GROUP BY

Aquí se usan la función `MIN()` y la cláusula `GROUP BY` para devolver el precio más pequeño de cada categoría en la tabla Products:

**Example**

```sql
SELECT MIN(Price) AS SmallestPrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## SQL MAX() Function

### The SQL MAX() Function

La función `MAX()` devuelve el valor más grande de la columna seleccionada.

La función `MAX()` funciona con tipos de datos numéricos, string y de fecha.

**MAX Example**

Return the highest price in the Price column, in the "Products" table:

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

A continuación, una selección de la tabla [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products) usada en los ejemplos:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18.00 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19.00 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.00 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

### Set Column Name (Alias)

Al usar `MAX()`, la columna devuelta no tendrá nombre.

Se usa la palabra clave `AS` para darle a la columna un nombre descriptivo:

**Example**

```sql
SELECT MAX(Price) AS HighestPrice
FROM Products;
```

### Use MAX() with Date Column

La siguiente sentencia SQL devuelve el BirthDate más reciente de la columna BirthDate, en la tabla [Employees](https://www.w3schools.com/sql/trysql.asp?filename=trysql_employees):

**Example**

```sql
SELECT MAX(BirthDate) AS LatestBirthdate
FROM Employees;
```

### Use MAX() with GROUP BY

Aquí se usan la función `MAX()` y la cláusula `GROUP BY` para devolver el precio más alto de cada categoría en la tabla Products:

**Example**

```sql
SELECT MAX(Price) AS HighestPrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## SQL COUNT() Function

### The SQL COUNT() Function

La función `COUNT()` devuelve el número de filas que cumplen un criterio especificado.

### COUNT() Syntax

```sql
SELECT COUNT([DISTINCT] column_name | *)
FROM table_name
WHERE condition;
```

El comportamiento de `COUNT()` depende del argumento usado dentro de los paréntesis:

- `COUNT(*)` - Cuenta el número total de filas de una tabla (incluyendo valores NULL).
- `COUNT(columnname)` - Cuenta todos los valores no nulos de la columna.
- `COUNT(DISTINCT columnname)` - Cuenta solo los valores únicos y no nulos de la columna.

### Using COUNT(*)

La siguiente sentencia SQL usa `COUNT(*)` y cuenta el número total de filas de la tabla "Products" (incluirá valores NULL):

**Example**

```sql
SELECT COUNT(*)
FROM Products;
```

### Demo Database

A continuación, una selección de la tabla [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products) usada en los ejemplos:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18.00 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19.00 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.00 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

### Using COUNT(column_name)

`COUNT(column_name)` cuenta todos los valores no nulos de la columna especificada.

La siguiente sentencia SQL cuenta todos los valores no nulos de la columna "ProductName":

**Example**

```sql
SELECT COUNT(ProductName)
FROM Products;
```

### Using COUNT(DISTINCT column_name)

Se pueden ignorar los duplicados usando la palabra clave `DISTINCT`.

`COUNT(DISTINCT column_name)` cuenta solo los valores únicos y no nulos de la columna.

Si se especifica `DISTINCT`, las filas con el mismo valor en la columna especificada se contarán como una sola.

La siguiente sentencia SQL cuenta los valores únicos y no nulos de la columna "Price":

**Example**

How many *different* prices are there in the "Products" table:

```sql
SELECT COUNT(DISTINCT Price)
FROM Products;
```

### Add a WHERE Clause

Se puede añadir una cláusula `WHERE` para especificar condiciones:

**Example**

Count the number of products where Price is higher than 20:

```sql
SELECT COUNT(ProductID)
FROM Products
WHERE Price > 20;
```

### Use an Alias

Al usar `COUNT()`, la columna devuelta no tendrá nombre. Se usa la palabra clave `AS` para darle un nombre descriptivo.

**Example**

Name the "count" column "Number of records":

```sql
SELECT COUNT(*) AS [Number of records]
FROM Products;
```

### Use COUNT() with GROUP BY

Aquí se usan la función `COUNT()` y la cláusula `GROUP BY` para devolver el número de records de CADA categoría en la tabla "Products":

**Example**

```sql
SELECT COUNT(*) AS [Number of records], CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## SQL SUM() Function

### The SQL SUM() Function

La función `SUM()` se usa para calcular la suma total de los valores de una columna numérica.

La función `SUM()` ignora los valores NULL de la columna.

La siguiente sentencia SQL devuelve la suma del campo Quantity de la tabla "OrderDetails":

**Example**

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

A continuación, una selección de la tabla [OrderDetails](https://www.w3schools.com/sql/trysql.asp?filename=trysql_orderdetails) usada en los ejemplos:

| OrderDetailID | OrderID | ProductID | Quantity |
| :--- | :--- | :--- | :--- |
| 1 | 10248 | 11 | 12 |
| 2 | 10248 | 42 | 10 |
| 3 | 10248 | 72 | 5 |
| 4 | 10249 | 14 | 9 |
| 5 | 10249 | 51 | 40 |

### Add a WHERE Clause

Se puede añadir una cláusula `WHERE` para especificar condiciones.

La siguiente sentencia SQL devuelve la suma del campo Quantity del producto con ProductID = 11, en la tabla "OrderDetails":

**Example**

```sql
SELECT SUM(Quantity)
FROM OrderDetails
WHERE ProductId = 11;
```

### Use an Alias

Se le da un nombre a la columna sumada usando la palabra clave `AS`.

**Example**

Name the column "total":

```sql
SELECT SUM(Quantity) AS total
FROM OrderDetails;
```

### Use SUM() with GROUP BY

Aquí se usan la función `SUM()` y la cláusula `GROUP BY` para devolver el Quantity de CADA OrderID en la tabla "OrderDetails":

**Example**

```sql
SELECT OrderID, SUM(Quantity) AS [Total Quantity]
FROM OrderDetails
GROUP BY OrderID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

### SUM() With an Expression

El parámetro dentro de la función `SUM()` también puede ser una expression.

Si se supone que cada producto de la tabla "OrderDetails" cuesta 10 dólares, se pueden encontrar las ganancias totales en dólares multiplicando cada quantity por 10:

**Example**

Use an expression inside the `SUM()` function:

```sql
SELECT SUM(Quantity * 10)
FROM OrderDetails;
```

También se puede unir (join) la tabla "OrderDetails" con la tabla "Products" para encontrar el precio real, en lugar de suponer que son 10 dólares:

**Example**

Join `OrderDetails` with `Products`, and use `SUM()` to find the total amount:

```sql
SELECT SUM(Price * Quantity)
FROM OrderDetails
LEFT JOIN Products ON OrderDetails.ProductID = Products.ProductID;
```

Más adelante en este tutorial se aprende más sobre los [Joins](https://www.w3schools.com/sql/sql_join.asp).

---

## SQL AVG() Function

### The SQL AVG() Function

La función `AVG()` devuelve el valor promedio de una columna numérica.

La función `AVG()` ignora los valores NULL de la columna.

**Example**

Find the average price of all products:

```sql
SELECT AVG(Price)
FROM Products;
```

**Note:** Los valores NULL se ignoran.

### AVG() Syntax

```sql
SELECT AVG(column_name)
FROM table_name
WHERE condition;
```

### Demo Database

A continuación, una selección de la tabla [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products) usada en los ejemplos:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18.00 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19.00 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.00 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

### Add a WHERE Clause

Se puede añadir una cláusula `WHERE` para especificar condiciones:

**Example**

Return the average price of products in category 1:

```sql
SELECT AVG(Price)
FROM Products
WHERE CategoryID = 1;
```

### Use an Alias

Se le da un nombre a la columna AVG usando la palabra clave `AS`.

**Example**

Name the column "average price":

```sql
SELECT AVG(Price) AS [average price]
FROM Products;
```

### Higher Than Average

Para listar todos los records con un precio mayor que el promedio, se puede usar la función `AVG()` en una sub query:

**Example**

Return all products with a higher price than the average price:

```sql
SELECT * FROM Products
WHERE Price > (SELECT AVG(Price) FROM Products);
```

### Use AVG() with GROUP BY

Aquí se usan la función `AVG()` y la cláusula `GROUP BY` para devolver el precio promedio de CADA categoría en la tabla "Products":

**Example**

```sql
SELECT AVG(Price) AS AveragePrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## SQL LIKE Operator

### The SQL LIKE Operator

El operador `LIKE` se usa en una cláusula `WHERE` para buscar un patrón especificado dentro de los datos de texto de una columna.

Hay dos wildcards que se usan a menudo junto con el operador `LIKE`:

- Un signo de porcentaje `%` - representa cero, uno o varios caracteres
- Un signo de guion bajo `_` - representa un solo carácter

La siguiente sentencia SQL selecciona todos los clientes cuyo nombre empieza con la letra "a":

**Example**

Select all customers that starts with the letter "a":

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

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### The % Wildcard

El wildcard `%` representa cualquier número de caracteres, incluso cero caracteres.

**Example**

Return all customers from a City that *contains* the character sequence 'on':

```sql
SELECT * FROM Customers
WHERE city LIKE '%on%';
```

### The _ Wildcard

El wildcard `_` representa un solo carácter.

Puede ser cualquier carácter o número, pero cada `_` representa uno, y solo uno, carácter.

**Example**

Return all customers from a City that starts with 'l' followed by one wildcard character, then 'nd' and then two wildcard characters:

```sql
SELECT * FROM Customers
WHERE city LIKE 'l_nd__';
```

### Starts With

Para devolver los records que empiezan con una letra o frase específica, se añade el `%` al final de la letra o frase.

**Example**

Return all customers that starts with 'La':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'La%';
```

**Tip:** También se puede combinar cualquier número de condiciones usando los operadores `AND` u `OR`.

**Example**

Return all customers that starts with 'a' or starts with 'b':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%' OR CustomerName LIKE 'b%';
```

### Ends With

Para devolver los records que terminan con una letra o frase específica, se añade el `%` al principio de la letra o frase.

**Example**

Return all customers that ends with 'a':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%a';
```

**Tip:** También se pueden combinar "starts with" y "ends with":

**Example**

Return all customers that starts with "b" and ends with "s":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'b%s';
```

### Contains

Para devolver los records que contienen una letra o frase específica, se añade el `%` tanto antes como después de la letra o frase.

**Example**

Return all customers that contains the phrase 'or'

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%or%';
```

### Combine Wildcards

Cualquier wildcard, como `%` y `_`, puede usarse en combinación con otros wildcards.

**Example**

Return all customers that starts with "a" and are at least 3 characters in length:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';
```

**Example**

Return all customers that have "r" in the second position:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';
```

### Without Wildcards

Si no se especifica ningún wildcard, la frase debe tener una coincidencia exacta para devolver un resultado.

**Example**

Return all customers from Spain:

```sql
SELECT * FROM Customers
WHERE Country LIKE 'Spain';
```

---

## SQL Wildcards

### SQL Wildcard Characters

Un wildcard character se usa para sustituir uno o más caracteres de un string.

Los wildcard characters se usan con el operador [`LIKE`](https://www.w3schools.com/sql/sql_like.asp). El operador `LIKE` se usa en una cláusula `WHERE` para buscar un patrón especificado en una columna.

**Example**

Return all customers that starts with the letter 'a':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';
```

### Wildcard Characters

| Symbol | Description |
| :--- | :--- |
| % | Represents zero or more characters |
| _ | Represents a single character |
| [] | Represents any single character within the brackets * |
| ^ | Represents any character not in the brackets * |
| - | Represents any single character within the specified range * |
| {} | Represents any escaped character ** |

\* Not supported in PostgreSQL and MySQL databases.

\*\* Supported only in Oracle databases.

### Demo Database

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Using the % Wildcard

El wildcard `%` representa cualquier número de caracteres, incluso cero caracteres.

**Example**

Return all customers that ends with the pattern 'es':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%es';
```

**Example**

Return all customers that *contains* the pattern 'mer':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%mer%';
```

### Using the _ Wildcard

El wildcard `_` representa un solo carácter.

Puede ser cualquier carácter o número, pero cada `_` representa uno, y solo uno, carácter.

**Example**

Return all customers with a `City` starting with any character, followed by "ondon":

```sql
SELECT * FROM Customers
WHERE City LIKE '_ondon';
```

**Example**

Return all customers with a `City` starting with "L", followed by any 3 characters, ending with "on":

```sql
SELECT * FROM Customers
WHERE City LIKE 'L___on';
```

### Using the [] Wildcard

El wildcard `[]` devuelve un resultado si *cualquiera* de los caracteres que contiene coincide.

**Example**

Return all customers starting with either "b", "s", or "p":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '[bsp]%';
```

### Using the - Wildcard

El wildcard `-` permite especificar un rango de caracteres dentro del wildcard `[]`.

**Example**

Return all customers starting with "a", "b", "c", "d", "e" or "f":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '[a-f]%';
```

### Combine Wildcards

Cualquier wildcard, como `%` y `_`, puede usarse en combinación con otros wildcards.

**Example**

Return all customers that starts with "a" and are at least 3 characters in length:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';
```

**Example**

Return all customers that have "r" in the second position:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';
```

### Without Wildcard

Si no se especifica ningún wildcard, la frase debe tener una coincidencia exacta para devolver un resultado.

**Example**

Return all customers from Spain:

```sql
SELECT * FROM Customers
WHERE Country LIKE 'Spain';
```

---

## SQL IN Operator

### The SQL IN Operator

El operador `IN` se usa en la cláusula `WHERE` para comprobar si el valor de una columna especificada coincide con algún valor de una lista proporcionada.

El operador `IN` funciona como una abreviatura de múltiples condiciones `OR`, lo que hace las consultas más cortas y legibles.

La siguiente sentencia SQL usa el operador `IN` para seleccionar todos los clientes de Germany, France o UK:

**Example**

```sql
SELECT * FROM Customers
WHERE Country IN ('Germany', 'France', 'UK');
```

La siguiente sentencia SQL usa múltiples condiciones `OR` para seleccionar todos los clientes de Germany, France o UK (mismo resultado, pero código más largo):

**Example**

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

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### The NOT IN Operator

Al usar el operador `NOT IN`, se devuelven todos los records que NO coinciden con ninguno de los valores de la lista.

**Example**

Return all customers that are NOT from 'Germany', 'France', or 'UK':

```sql
SELECT * FROM Customers
WHERE Country NOT IN ('Germany', 'France', 'UK');
```

### IN (SELECT)

También se puede usar `IN` con una subquery en la cláusula `WHERE`.

Con una subquery se pueden devolver todos los records de la consulta principal que están presentes en el resultado de la subquery.

La siguiente sentencia SQL devuelve todos los clientes que también tienen un pedido en la tabla "Orders":

**Example**

```sql
SELECT * FROM Customers
WHERE CustomerID IN (SELECT CustomerID FROM Orders);
```

### NOT IN (SELECT)

El resultado del ejemplo anterior devolvió 74 records, lo que significa que hay 17 clientes que no han hecho ningún pedido.

Se comprueba si eso es correcto, usando el operador `NOT IN`.

La siguiente sentencia SQL devuelve todos los clientes que NO tienen ningún pedido en la tabla "Orders":

**Example**

```sql
SELECT * FROM Customers
WHERE CustomerID NOT IN (SELECT CustomerID FROM Orders);
```

---

## SQL BETWEEN Operator

### The SQL BETWEEN Operator

El operador `BETWEEN` se usa en la cláusula `WHERE` para seleccionar valores dentro de un rango especificado.

El rango es **inclusivo**: los valores de inicio y fin del rango se incluyen en los resultados.

Los valores pueden ser números, texto o fechas.

**Example**

Select all products with a price between 10 and 20:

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

A continuación, una selección de la tabla [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products) usada en los ejemplos:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18.00 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19.00 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.00 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

### NOT BETWEEN

El operador `NOT BETWEEN` se usa en la cláusula `WHERE` para seleccionar valores fuera de un rango especificado.

La siguiente sentencia SQL devuelve todos los productos con un precio NOT between 10 y 20:

**Example**

```sql
SELECT * FROM Products
WHERE Price NOT BETWEEN 10 AND 20;
```

### BETWEEN with IN

La siguiente sentencia SQL devuelve todos los productos con un precio entre 10 y 20. Además, el CategoryID debe ser 1, 2 o 3:

**Example**

```sql
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20
AND CategoryID IN (1,2,3);
```

### BETWEEN Text Values

La siguiente sentencia SQL selecciona todos los productos con un ProductName alfabéticamente entre 'Geitost' y 'Louisiana Hot Spiced Okra':

**Example**

```sql
SELECT * FROM Products
WHERE ProductName BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;
```

### NOT BETWEEN Text Values

La siguiente sentencia SQL selecciona todos los productos con un ProductName NOT between 'Geitost' y 'Louisiana Hot Spiced Okra':

**Example**

```sql
SELECT * FROM Products
WHERE ProductName NOT BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;
```

### BETWEEN Dates

El operador `BETWEEN` es útil para filtrar records dentro de una fecha o período de tiempo específico. Hay que asegurarse de que el formato de fecha coincida con el de la base de datos (por ejemplo, 'YYYY-MM-DD').

La siguiente sentencia SQL selecciona todos los pedidos realizados en julio de 1996:

**Example**

```sql
SELECT * FROM Orders
WHERE OrderDate BETWEEN '1996-07-01' AND '1996-07-31';
```

---

## SQL Aliases

### SQL Aliases

Un alias se crea con la palabra clave `AS` y se usa a menudo para hacer más legible el nombre de una columna.

Un alias solo existe durante la duración de esa consulta.

### Alias for Columns

La siguiente sentencia SQL crea dos alias, uno para la columna CustomerID y otro para la columna CustomerName:

**Example**

```sql
SELECT CustomerID AS ID, CustomerName AS Customer
FROM Customers;
```

### Syntax

Alias for column:

```sql
SELECT column_name AS alias_name
FROM table_name;
```

Alias for table:

```sql
SELECT column_name(s)
FROM table_name AS alias_name;
```

### Demo Database

A continuación, una selección de la tabla [Customers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Aliases with Spaces

Si se quiere que el alias contenga uno o más espacios, como "My Great Products", se rodea el nombre del alias con corchetes o comillas dobles.

**Example**

Using [square brackets] for aliases with space characters:

```sql
SELECT ProductName AS [My Great Products]
FROM Products;
```

O:

**Example**

Using "double quotes" for aliases with space characters:

```sql
SELECT ProductName AS "My Great Products"
FROM Products;
```

**Note:** Algunos sistemas de bases de datos permiten tanto [] como "", y otros solo permiten uno de ellos.

### Concatenate Columns

La siguiente sentencia SQL crea un alias llamado "Address" que combina cuatro columnas (Address, PostalCode, City y Country):

**Example**

```sql
SELECT CustomerName, Address + ', ' + PostalCode + ' ' + City + ', ' + Country AS Address
FROM Customers;
```

**Note:** Para que la sentencia SQL anterior funcione en MySQL, se usa lo siguiente:

**MySQL Example**

```sql
SELECT CustomerName, CONCAT(Address,', ',PostalCode,', ',City,', ',Country) AS Address
FROM Customers;
```

**Note:** Para que la sentencia SQL anterior funcione en Oracle, se usa lo siguiente:

**Oracle Example**

```sql
SELECT CustomerName, (Address || ', ' || PostalCode || ' ' || City || ', ' || Country) AS Address
FROM Customers;
```

### Alias for Tables

Las mismas reglas se aplican cuando se quiere usar un alias para una tabla.

**Example**

Refer to the Customers table as Persons instead:

```sql
SELECT * FROM Customers AS Persons;
```

Puede parecer inútil usar alias en tablas, pero cuando se unen tablas, tiene sentido.

En el siguiente ejemplo, c es el alias de customers y o es el de orders, lo que hace la consulta más corta y fácil de leer:

**Example**

```sql
SELECT c.CustomerName, o.OrderID
FROM customers AS c
JOIN orders AS o ON c.customerID = o.customerID;
```

Más adelante se aprende más sobre los [SQL Joins](https://www.w3schools.com/sql/sql_join.asp) en los siguientes capítulos.

Los alias son útiles cuando:

- Hay más de una tabla involucrada en una consulta
- Se usan funciones en la consulta
- Los nombres de las columnas son largos o poco legibles
- Se combinan dos o más columnas

---

## SQL Joins

### The SQL JOIN Clause

La cláusula `JOIN` se usa para combinar filas de dos o más tablas, basándose en una columna relacionada entre ellas.

Estos son los diferentes tipos de JOINs en SQL:

- `(INNER) JOIN`: Devuelve solo las filas que tienen **valores coincidentes** en ambas tablas
- `LEFT (OUTER) JOIN`: Devuelve **todas las filas de la tabla izquierda**, y solo las filas coincidentes de la tabla derecha
- `RIGHT (OUTER) JOIN`: Devuelve **todas las filas de la tabla derecha**, y solo las filas coincidentes de la tabla izquierda
- `FULL (OUTER) JOIN`: Devuelve **todas las filas** cuando hay una coincidencia en la tabla izquierda o en la derecha

Observa un pedido en la tabla "Orders":

| OrderID | CustomerID | OrderDate |
| :--- | :--- | :--- |
| 10308 | 2 | 1996-09-18 |

Luego, observa un cliente en la tabla "Customers":

| CustomerID | CustomerName | ContactName | Country |
| :--- | :--- | :--- | :--- |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Mexico |

Aquí se ve que la columna "CustomerID" de la tabla "Orders" hace referencia al "CustomerID" de la tabla "Customers". La relación entre las dos tablas anteriores es la columna "CustomerID".

Entonces, se puede crear la siguiente sentencia SQL (que contiene un `INNER JOIN`), que selecciona los records que tienen valores coincidentes en ambas tablas:

**Example**

```sql
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```

y producirá algo como esto:

| OrderID | CustomerName | OrderDate |
| :--- | :--- | :--- |
| 10308 | Ana Trujillo Emparedados y helados | 1996-09-18 |
| 10365 | Antonio Moreno Taquería | 1996-11-27 |
| 10383 | Around the Horn | 1996-11-15 |
| 10355 | Around the Horn | 1996-12-16 |
| 10278 | Berglunds snabbköp | 1996-12-16 |

---

## SQL INNER JOIN

### SQL INNER JOIN

El `INNER JOIN` devuelve solo las filas que tienen **valores coincidentes** en ambas tablas.

**Tip:** Se puede usar solo `JOIN` en lugar de `INNER JOIN`, ya que `INNER` es el tipo de join por defecto.

[SQL INNER JOIN](https://www.w3schools.com/sql/img_inner_join.png)

### INNER JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
INNER JOIN table2
ON table1.column_name = table2.column_name;
```

**Note:** La sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### INNER JOIN Example

Observa un producto en la tabla [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products):

| ProductID | ProductName | CategoryID | Price |
| :--- | :--- | :--- | :--- |
| 3 | Aniseed Syrup | 2 | 10.00 |

Y observa una fila en la tabla [Categories](https://www.w3schools.com/sql/trysql.asp?filename=trysql_categories):

| CategoryID | CategoryName | Description |
| :--- | :--- | :--- |
| 2 | Condiments | Sweet and savory sauces, relishes, spreads, and seasonings |

Aquí se ve que la **columna relacionada** entre las dos tablas anteriores es la columna "CategoryID".

Ahora se crea un `INNER JOIN` entre la tabla "Products" y la tabla "Categories", mediante el campo CategoryID:

**Example**

Join "Products" and "Categories" with the INNER JOIN keyword:

```sql
SELECT ProductID, ProductName, CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

**Note:** `INNER JOIN` devuelve solo las filas con una coincidencia en ambas tablas. Esto significa que si hay un producto sin CategoryID, o con un CategoryID que no está presente en la tabla Categories, esa fila no se devolverá en el resultado.

### Naming the Columns

Es una buena práctica incluir también el nombre de la tabla al especificar columnas en los joins SQL:

**Example**

Add table name in front of column names:

```sql
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

El ejemplo anterior funciona sin especificar los nombres de las tablas, porque ninguno de los nombres de columna especificados está presente en ambas tablas. Sin embargo, si se añade la columna CategoryID en la sentencia `SELECT`, se produce un error si no se especifica el nombre de la tabla, porque la columna CategoryID está presente en ambas tablas.

### JOIN or INNER JOIN

`JOIN` e `INNER JOIN` devuelven el mismo resultado.

`INNER` es el tipo de join por defecto de `JOIN`, así que cuando se escribe `JOIN`, el parser en realidad escribe `INNER JOIN`.

**Example**

JOIN is the same as INNER JOIN:

```sql
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

### JOIN Multiple Tables

Se pueden unir más de dos tablas añadiendo múltiples cláusulas `INNER JOIN` en la consulta.

La siguiente sentencia SQL selecciona todos los pedidos con información del cliente y del shipper:

**Example**

```sql
SELECT Orders.OrderID, Customers.CustomerName, Shippers.ShipperName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
INNER JOIN Shippers ON Orders.ShipperID = Shippers.ShipperID;
```

Esta es la tabla [Shippers](https://www.w3schools.com/sql/trysql.asp?filename=trysql_shippers):

| ShipperID | ShipperName | Phone |
| :--- | :--- | :--- |
| 1 | Speedy Express | (503) 555-9831 |
| 2 | United Package | (503) 555-3199 |
| 3 | Federal Shipping | (503) 555-9931 |

---

## SQL LEFT JOIN

### SQL LEFT JOIN

El `LEFT JOIN` devuelve **todas las filas de la tabla izquierda** (table1), y solo las filas coincidentes de la tabla derecha (table2).

Si no hay coincidencia en la tabla derecha, el resultado para las columnas de la tabla derecha será NULL.

Las palabras clave `LEFT JOIN` y `LEFT OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

[SQL LEFT JOIN](https://www.w3schools.com/sql/img_left_join.png)

### LEFT JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
```

**Note:** La sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### Demo Database

A continuación, una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Orders":

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

Aquí se ve que la **columna relacionada** entre las dos tablas anteriores es la columna "CustomerID".

### SQL LEFT JOIN Examples

La siguiente sentencia SQL devuelve todos los clientes y sus pedidos, incluyendo los clientes que no han hecho ningún pedido:

**Example**

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```

**Tip:** Para encontrar solo los clientes que no han hecho ningún pedido, se añade una cláusula `WHERE` para filtrar los valores NULL de la tabla derecha:

**Example**

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
WHERE Orders.CustomerID IS NULL;
```

---

## SQL RIGHT JOIN

### SQL RIGHT JOIN

El `RIGHT JOIN` devuelve **todas las filas de la tabla derecha** (table2), y solo las filas coincidentes de la tabla izquierda (table1).

Si no hay coincidencia en la tabla izquierda, el resultado para las columnas de la tabla izquierda será NULL.

Las palabras clave `RIGHT JOIN` y `RIGHT OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

[SQL RIGHT JOIN](https://www.w3schools.com/sql/img_right_join.png)

### RIGHT JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
RIGHT JOIN table2
ON table1.column_name = table2.column_name;
```

**Note:** La sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### Demo Database

A continuación, una selección de la tabla "Orders":

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

Y una selección de la tabla "Employees":

| EmployeeID | LastName | FirstName | BirthDate | Photo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Davolio | Nancy | 1968-12-08 | EmpID1.pic |
| 2 | Fuller | Andrew | 1952-02-19 | EmpID2.pic |
| 3 | Leverling | Janet | 1963-08-30 | EmpID3.pic |

Aquí se ve que la columna relacionada entre las dos tablas anteriores es la columna "EmployeeID".

### SQL RIGHT JOIN Example

La siguiente sentencia SQL devuelve todos los empleados, y cualquier pedido que hayan podido realizar:

**Example**

```sql
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;
```

**Note:** La palabra clave `RIGHT JOIN` devuelve todos los records de la tabla derecha (Employees), incluso si no hay coincidencias en la tabla izquierda (Orders).

---

## SQL FULL JOIN

### SQL FULL JOIN

El `FULL JOIN` devuelve **todas las filas** cuando hay una coincidencia en la tabla izquierda o en la derecha.

Si una fila de la tabla izquierda no tiene coincidencia en la tabla derecha, el result set incluye los datos de la fila izquierda y valores NULL para todas las columnas de la tabla derecha.

Si una fila de la tabla derecha no tiene coincidencia en la tabla izquierda, el result set incluye los datos de la fila derecha y valores NULL para todas las columnas de la tabla izquierda.

Las palabras clave `FULL JOIN` y `FULL OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

[SQL FULL OUTER JOIN](https://www.w3schools.com/sql/img_full_outer_join.png)

**Note:** ¡`FULL JOIN` puede devolver potencialmente result-sets muy grandes!

### FULL JOIN Syntax

```sql
SELECT column_name(s)
FROM table1
FULL JOIN table2
ON table1.column_name = table2.column_name
WHERE condition;
```

### Demo Database

A continuación, una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Orders":

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

### SQL FULL JOIN Example

La siguiente sentencia SQL selecciona todos los clientes y todos los pedidos:

**Example**

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```

Una selección del result-set puede verse así:

| CustomerName | OrderID |
| :--- | :--- |
| *Null* | 10309 |
| *Null* | 10310 |
| Alfreds Futterkiste | *Null* |
| Ana Trujillo Emparedados y helados | 10308 |
| Antonio Moreno Taquería | *Null* |

**Note:** El `FULL JOIN` devuelve todos los records coincidentes de ambas tablas, haya o no coincidencia en la otra tabla. Así, si hay filas en "Customers" que no tienen coincidencias en "Orders", o si hay filas en "Orders" que no tienen coincidencias en "Customers", esas filas también se listarán.

### SQL Self Join Example

La siguiente sentencia SQL empareja clientes que son de la misma ciudad:

**Example**

```sql
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers A, Customers B
WHERE A.CustomerID <> B.CustomerID
AND A.City = B.City
ORDER BY A.City;
```

---

## SQL UNION Operator

### The SQL UNION Operator

El operador `UNION` se usa para combinar el result-set de dos o más sentencias `SELECT`.

El operador `UNION` **elimina automáticamente las filas duplicadas** del result set.

Requisitos para `UNION`:

- Cada sentencia `SELECT` dentro de `UNION` debe tener el mismo número de columnas
- Las columnas también deben tener tipos de datos similares
- Las columnas de cada sentencia `SELECT` también deben estar en el mismo orden

### UNION Syntax

```sql
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;
```

**Note:** Los nombres de las columnas del result-set suelen ser iguales a los nombres de las columnas de la primera sentencia `SELECT`.

### Demo Database

A continuación, una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Suppliers":

| SupplierID | SupplierName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | London | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |

### SQL UNION Example

La siguiente sentencia SQL devuelve los países únicos (distintos) de las tablas "Customers" y "Suppliers":

**Example**

```sql
SELECT Country FROM Customers
UNION
SELECT Country FROM Suppliers
ORDER BY Country;
```

**Note:** Si algunos clientes o proveedores tienen el mismo país, cada país se listará solo una vez, porque `UNION` selecciona solo valores distintos. ¡Usa [`UNION ALL`](https://www.w3schools.com/sql/sql_union_all.asp) para seleccionar también los valores duplicados!

### SQL UNION With WHERE

Aquí se añade una cláusula `WHERE` para devolver solo las ciudades alemanas únicas de las tablas "Customers" y "Suppliers":

**Example**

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

**Example**

```sql
SELECT 'Customer' AS Type, ContactName, City, Country
FROM Customers
UNION
SELECT 'Supplier', ContactName, City, Country
FROM Suppliers;
```

Observa el "AS Type" anterior: es un alias. Los [Aliases](https://www.w3schools.com/sql/sql_alias.asp) se usan para darle a una columna un nombre temporal. Así, aquí se ha creado una columna temporal llamada "Type", que lista si la persona de contacto es un "Customer" o un "Supplier".

---

## SQL UNION ALL Operator

### The SQL UNION ALL Operator

El operador `UNION ALL` se usa para combinar el result-set de dos o más sentencias `SELECT`.

El operador `UNION ALL` incluye todas las filas de cada sentencia, **incluyendo los duplicados**.

Requisitos para `UNION ALL`:

- Cada sentencia `SELECT` dentro de `UNION ALL` debe tener el mismo número de columnas
- Las columnas también deben tener tipos de datos similares
- Las columnas de cada sentencia `SELECT` también deben estar en el mismo orden

### UNION ALL Syntax

```sql
SELECT column_name(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;
```

**Note:** Los nombres de las columnas del result-set suelen ser iguales a los nombres de las columnas de la primera sentencia `SELECT`.

### Demo Database

A continuación, una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Suppliers":

| SupplierID | SupplierName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | London | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |

### SQL UNION ALL Example

La siguiente sentencia SQL devuelve todos los países (también los valores duplicados) de las tablas "Customers" y "Suppliers":

**Example**

```sql
SELECT Country FROM Customers
UNION ALL
SELECT Country FROM Suppliers
ORDER BY Country;
```

### SQL UNION ALL With WHERE

Aquí se añade una cláusula `WHERE` para devolver todas las ciudades alemanas (también los duplicados) de las tablas "Customers" y "Suppliers":

**Example**

```sql
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION ALL
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;
```

---

## SQL GROUP BY Statement

### The SQL GROUP BY Statement

La sentencia `GROUP BY` agrupa filas que tienen los mismos valores en filas resumen, como "Find the number of customers in each country".

La sentencia `GROUP BY` se usa casi siempre junto con aggregate functions, como `COUNT()`, `MAX()`, `MIN()`, `SUM()`, `AVG()`, para realizar cálculos sobre cada grupo.

### GROUP BY Syntax

```sql
SELECT column1, aggregate_function(column2), column3, ...
FROM table_name
WHERE condition
GROUP BY column1, column3
ORDER BY column_name;
```

### Demo Database

A continuación, una selección de la tabla "Customers" de la base de datos de ejemplo Northwind:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### SQL GROUP BY Examples

La siguiente sentencia SQL devuelve el número de clientes de cada país:

**Example**

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country;
```

La siguiente sentencia SQL devuelve el número de clientes de cada país, ordenado de mayor a menor:

**Example**

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
ORDER BY COUNT(CustomerID) DESC;
```

### Demo Database

A continuación, una selección de la tabla "Orders" de la base de datos de ejemplo Northwind:

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10248 | 90 | 5 | 1996-07-04 | 3 |
| 10249 | 81 | 6 | 1996-07-05 | 1 |
| 10250 | 34 | 4 | 1996-07-08 | 2 |

Y una selección de la tabla "Shippers":

| ShipperID | ShipperName |
| :--- | :--- |
| 1 | Speedy Express |
| 2 | United Package |
| 3 | Federal Shipping |

### GROUP BY With JOIN Example

La siguiente sentencia SQL devuelve el número de pedidos enviados por cada shipper:

**Example**

```sql
SELECT Shippers.ShipperName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
LEFT JOIN Shippers
ON Orders.ShipperID = Shippers.ShipperID
GROUP BY ShipperName;
```

---

## SQL HAVING Clause

### The SQL HAVING Clause

La cláusula `HAVING` se usa para filtrar los resultados de una consulta `GROUP BY` basándose en aggregate functions.

A diferencia de la cláusula `WHERE`, que filtra filas individuales antes de agrupar, la cláusula `HAVING` filtra grupos **después** de que se ha realizado la agregación.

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

A continuación, una selección de la tabla "Customers" de la base de datos de ejemplo Northwind:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### SQL HAVING Examples

La siguiente sentencia SQL devuelve el número de clientes de cada país, pero solo incluye los países con más de 5 clientes:

**Example**

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5;
```

La siguiente sentencia SQL devuelve el número de clientes de cada país, ordenado de mayor a menor (y solo incluye los países con más de 5 clientes):

**Example**

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5
ORDER BY COUNT(CustomerID) DESC;
```

### Demo Database

A continuación, una selección de la tabla "Orders" de la base de datos de ejemplo Northwind:

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10248 | 90 | 5 | 1996-07-04 | 3 |
| 10249 | 81 | 6 | 1996-07-05 | 1 |
| 10250 | 34 | 4 | 1996-07-08 | 2 |

Y una selección de la tabla "Employees":

| EmployeeID | LastName | FirstName | BirthDate | Photo | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Davolio | Nancy | 1968-12-08 | EmpID1.pic | Education includes a BA.... |
| 2 | Fuller | Andrew | 1952-02-19 | EmpID2.pic | Andrew received his BTS.... |
| 3 | Leverling | Janet | 1963-08-30 | EmpID3.pic | Janet has a BS degree.... |

### More HAVING Examples

La siguiente sentencia SQL devuelve los empleados que han registrado más de 10 pedidos:

**Example**

```sql
SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 10;
```

La siguiente sentencia SQL devuelve si los empleados "Davolio" o "Fuller" han registrado más de 25 pedidos:

**Example**

```sql
SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
WHERE LastName = 'Davolio' OR LastName = 'Fuller'
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 25;
```

---

## SQL EXISTS Operator

### The SQL EXISTS Operator

El operador `EXISTS` se usa en una cláusula `WHERE` para comprobar si una subquery devuelve alguna fila.

El operador `EXISTS` se evalúa como TRUE si la subquery devuelve al menos una fila, y como FALSE en caso contrario.

### EXISTS Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE EXISTS (subquery);
```

### Demo Database

A continuación, una selección de la tabla "Products" de la base de datos de ejemplo Northwind:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chais | 1 | 1 | 10 boxes x 20 bags | 18.00 |
| 2 | Chang | 1 | 1 | 24 - 12 oz bottles | 19.00 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.00 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.35 |

Y una selección de la tabla "Suppliers":

| SupplierID | SupplierName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | London | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |
| 4 | Tokyo Traders | Yoshi Nagase | 9-8 Sekimai Musashino-shi | Tokyo | 100 | Japan |

### SQL EXISTS Examples

La siguiente sentencia SQL comprueba si algún proveedor tiene un producto con un precio inferior a 10. Si la subquery se evalúa como TRUE, lista los proveedores con un precio de producto menor que 10:

**Example**

```sql
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price < 10
);
```

La siguiente sentencia SQL comprueba si algún proveedor tiene un producto con un precio igual a 22. Si la subquery se evalúa como TRUE, lista los proveedores con un precio de producto igual a 22:

**Example**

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

## SQL ANY Operator

### The SQL ANY Operator

El operador `ANY` se usa para comparar un valor con cada valor devuelto por una subquery.

El operador `ANY` se evalúa como TRUE si **al menos un valor** del result-set de la subquery cumple la condición.

### ANY Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name operator ANY (subquery);
```

**Note:** El *operator* debe ser un operador de comparación estándar (=, <>, !=, >, >=, < o <=).

### Demo Database

A continuación, una selección de la tabla "Products" de la base de datos de ejemplo Northwind:

| ProductID | ProductName | Price |
| :--- | :--- | :--- |
| 1 | Chais | 18.00 |
| 2 | Chang | 19.00 |
| 3 | Aniseed Syrup | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 22.00 |

Y una selección de la tabla "OrderDetails":

| OrderDetailID | ProductID | Quantity |
| :--- | :--- | :--- |
| 1 | 11 | 12 |
| 2 | 42 | 10 |
| 3 | 72 | 5 |
| 4 | 14 | 9 |

### SQL ANY Examples

La siguiente sentencia SQL devuelve el ProductName si encuentra ALGÚN record en la tabla "OrderDetails" con Quantity igual a 10 (esto devolverá TRUE porque la columna Quantity tiene algunos valores de 10):

**Example**

```sql
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity = 10
);
```

La siguiente sentencia SQL devuelve el ProductName si encuentra ALGÚN record en la tabla "OrderDetails" con Quantity mayor que 99 (esto devolverá TRUE porque la columna Quantity tiene algunos valores mayores que 99):

**Example**

```sql
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity > 99
);
```

La siguiente sentencia SQL devuelve el ProductName si encuentra ALGÚN record en la tabla "OrderDetails" con Quantity mayor que 1000 (esto devolverá FALSE porque la columna Quantity no tiene valores mayores que 1000):

**Example**

```sql
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity > 1000
);
```

---

## SQL ALL Operator

### The SQL ALL Operator

El operador `ALL` se usa para comparar un valor con cada valor devuelto por una subquery.

El operador `ALL` se evalúa como TRUE si **todos los valores** del result-set de la subquery cumplen la condición.

El operador `ALL` se usa normalmente con las sentencias `WHERE` y `HAVING`.

### ALL Syntax

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name operator ALL (subquery);
```

**Note:** El *operator* debe ser un operador de comparación estándar (=, <>, !=, >, >=, < o <=).

### Demo Database

A continuación, una selección de la tabla "Products" de la base de datos de ejemplo Northwind:

| ProductID | ProductName | Price |
| :--- | :--- | :--- |
| 1 | Chais | 18.00 |
| 2 | Chang | 19.00 |
| 3 | Aniseed Syrup | 10.00 |
| 4 | Chef Anton's Cajun Seasoning | 22.00 |

Y una selección de la tabla "OrderDetails":

| OrderDetailID | ProductID | Quantity |
| :--- | :--- | :--- |
| 1 | 11 | 12 |
| 2 | 42 | 10 |
| 3 | 72 | 5 |
| 4 | 14 | 9 |

### SQL ALL Example

La siguiente sentencia SQL devuelve el ProductName si TODOS los records de la tabla "OrderDetails" tienen Quantity igual a 10. Esto, por supuesto, devolverá FALSE porque la columna Quantity tiene muchos valores diferentes (no solo el valor 10):

**Example**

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

## SQL SELECT INTO Statement

### The SQL SELECT INTO Statement

La sentencia `SELECT INTO` se usa para crear una nueva tabla y llenarla con datos de una tabla existente.

La sentencia `SELECT INTO` es útil para crear copias de seguridad (backups) o para crear una tabla temporal para análisis.

**Note:** La nueva tabla se creará con los mismos nombres de columna y tipos de datos definidos en la tabla de origen. Sin embargo, las claves primarias, los índices o las restricciones NOT NULL no se transfieren automáticamente.

### SELECT INTO Syntax

Copy entire table into a new table:

```sql
SELECT * INTO newtable [IN external_db]
FROM sourcetable
WHERE condition;
```

Copy only some columns into a new table:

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

**Tip:** `SELECT INTO` también puede usarse para crear una nueva tabla vacía usando el esquema de otra. Basta con añadir una cláusula `WHERE` que haga que la consulta no devuelva datos:

```sql
SELECT * INTO newtable
FROM sourcetable
WHERE 1 = 0;
```

---

## SQL INSERT INTO SELECT Statement

### The SQL INSERT INTO SELECT Statement

La sentencia `INSERT INTO SELECT` se usa para copiar datos de una tabla existente e insertarlos en otra tabla existente.

La sentencia `INSERT INTO SELECT` requiere que los tipos de datos de las tablas de origen y destino coincidan.

**Note:** Los records existentes en la tabla de destino no se ven afectados.

### INSERT INTO SELECT Syntax

Copy all columns from one table to another table:

```sql
INSERT INTO target_table
SELECT * FROM source_table
WHERE condition;
```

**Note:** Si se omiten los nombres de las columnas, ¡el número y el orden de las columnas de las tablas de origen y destino deben ser exactamente los mismos!

Copy only some columns from one table to another table:

```sql
INSERT INTO target_table (column1, column2, column3, ...)
SELECT column1, column2, column3, ...
FROM source_table
WHERE condition;
```

### Demo Database

A continuación, una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Suppliers":

| SupplierID | SupplierName | ContactName | Address | City | Postal Code | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | Londona | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |

### SQL INSERT INTO SELECT Examples

**Example**

Copy "Suppliers" into "Customers" (the columns that are not filled with data, will contain NULL):

```sql
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers;
```

**Example**

Copy "Suppliers" into "Customers" (copy all columns):

```sql
INSERT INTO Customers
SELECT * FROM Suppliers;
```

**Example**

Copy only the German suppliers into "Customers":

```sql
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers
WHERE Country='Germany';
```

---

## SQL CASE Expression

### The SQL CASE Expression

La expresión `CASE` se usa para definir diferentes resultados según condiciones especificadas en una sentencia SQL.

La expresión `CASE` recorre las condiciones y se detiene en la primera que se cumple (como una sentencia if-then-else). Así, una vez que una condición es verdadera, deja de procesar y devuelve el resultado. Si ninguna condición es verdadera, devuelve el valor de la cláusula `ELSE`. Si no hay cláusula `ELSE` y ninguna condición es verdadera, devuelve NULL.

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

**Example**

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

## SQL NULL Functions

### SQL COALESCE(), IFNULL(), ISNULL(), and NVL() Functions

Las operaciones que involucran valores NULL a veces pueden producir resultados inesperados.

SQL tiene algunas funciones integradas para manejar valores NULL, y las más comunes son:

- `COALESCE()` - El estándar preferido. (Funciona en MySQL, SQL Server y Oracle)
- `IFNULL()` - (MySQL)
- `ISNULL()` - (SQL Server)
- `NVL()` - (Oracle)
- `IsNull()` - (MS Access)

**Note:** Un valor `NULL` representa un dato desconocido o faltante en un campo de una base de datos. No es un valor en sí mismo, sino un marcador de posición que indica la ausencia de datos.

### Demo Database

Se supone que se tiene la siguiente tabla "Products":

| PId | ProductName | Price | InStock | InOrder |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Jarlsberg | 10.45 | 16 | 15 |
| 2 | Mascarpone | 32.56 | 23 | *null* |
| 3 | Gorgonzola | 15.67 | 9 | 20 |

La columna "InOrder" es opcional y puede contener valores NULL.

Ahora observa la siguiente sentencia SQL:

```sql
SELECT ProductName, Price * (InStock + InOrder)
FROM Products;
```

**Note:** ¡En la sentencia SQL anterior, si alguno de los valores de "InOrder" es NULL, el resultado será NULL!

### The COALESCE() Function

La función `COALESCE()` es el estándar preferido para manejar posibles valores NULL.

La función `COALESCE()` devuelve el primer valor no NULL de una lista de valores.

La función `COALESCE()` funciona en [MySQL](https://www.w3schools.com/sql/func_mysql_coalesce.asp), [SQL Server](https://www.w3schools.com/sql/func_sqlserver_coalesce.asp) y Oracle (no en MS Access).

**Syntax**

```sql
COALESCE(val1, val2, ...., val_n)
```

Aquí se usa la función `COALESCE()` para reemplazar los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + COALESCE(InOrder, 0))
FROM Products;
```

### The IFNULL() Function (MySQL)

La función [`IFNULL()`](https://www.w3schools.com/sql/func_mysql_ifnull.asp) de MySQL reemplaza NULL por un valor especificado.

**Syntax**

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

**Syntax**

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

**Syntax**

```sql
NVL(expr, alt)
```

Aquí se reemplazan los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + NVL(InOrder, 0))
FROM Products;
```

### The IsNull() Function (MS Access)

La función [`IsNull()`](https://www.w3schools.com/sql/func_msaccess_isnull.asp) de MS Access devuelve TRUE si la expresión es NULL, de lo contrario FALSE.

**Syntax**

```sql
IsNull(expr)
```

La función `IIf()` de MS Access devuelve una de dos partes, dependiendo de la evaluación de la expresión.

**Syntax**

```sql
IIf(expr, truepart, falsepart)
```

- *expr* - Obligatorio. La expresión a evaluar
- *truepart* - Valor a devolver si *expr* es True
- *falsepart* - Valor a devolver si *expr* es False

Aquí se reemplazan los valores NULL por 0:

```sql
SELECT ProductName, Price * (InStock + IIf(IsNull(InOrder), 0, InOrder))
FROM Products;
```

---

## SQL Stored Procedures

### What is a Stored Procedure?

Un stored procedure es código SQL precompilado que se puede guardar y reutilizar.

Si se tiene una consulta SQL que se escribe una y otra vez, se guarda como stored procedure, y luego simplemente se llama para ejecutarla.

Un stored procedure también puede tener parámetros, de modo que pueda actuar según el valor o los valores que se le pasen.

### Key Benefits of Stored Procedures

Los stored procedures se usan ampliamente en la administración de bases de datos, y tienen los siguientes beneficios:

- Code Reusability - El mismo procedimiento puede ser llamado desde varias aplicaciones
- Improved Performance - Los stored procedures están precompilados y se ejecutan más rápido
- Database Security - Se pueden establecer permisos de usuario para ejecutar un procedimiento específico (limita el acceso directo a las tablas)
- Easy Maintenance - Al actualizar un procedimiento, se actualizan automáticamente todos sus usos

### Stored Procedure Syntax (SQL Server)

Para crear un stored procedure, se usa la sentencia `CREATE PROCEDURE`:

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

**Tip:** Para ver la sintaxis de la base de datos MySQL, consulta [MySQL Stored Procedures](https://www.w3schools.com/mysql/mysql_stored_procedures.asp).

### Execute a Stored Procedure

Para ejecutar un stored procedure, se usa la sentencia `EXEC`:

```sql
EXEC procedure_name @param1 = 'value1', @param2 = 'value2';
```

### Drop a Stored Procedure

Para eliminar un stored procedure, se usa la sentencia `DROP PROCEDURE`:

```sql
DROP PROCEDURE procedure_name;
```

**Tip:** Para asegurarse de que `DROP PROCEDURE` no devuelva un error si el procedimiento no existe, se añade la cláusula `IF EXISTS`:

```sql
DROP PROCEDURE IF EXISTS procedure_name;
```

### Demo Database

A continuación, una selección de la tabla "Customers" de la base de datos de ejemplo Northwind:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |

### Stored Procedure Example

La siguiente sentencia SQL crea un stored procedure llamado "GetCustomersByCity" que se puede usar para seleccionar clientes de una ciudad concreta de la tabla "Customers":

**Example**

```sql
CREATE PROCEDURE GetCustomersByCity
  @City nvarchar(50)
AS
BEGIN
  SELECT * FROM Customers
  WHERE City = @City;
END;
```

Aquí se ejecuta el stored procedure pasando una ciudad ('London') como parámetro, y el stored procedure devuelve los detalles relevantes de la tabla "Customers":

**Example**

```sql
EXEC GetCustomersByCity @City = 'London';
```

### Stored Procedure With Multiple Parameters

Añadir múltiples parámetros es fácil. Solo se lista cada parámetro y el tipo de dato separados por una coma, como se muestra a continuación.

La siguiente sentencia SQL crea un stored procedure que selecciona clientes de una ciudad concreta con un código postal concreto de la tabla "Customers":

**Example**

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

Se ejecuta el stored procedure anterior de la siguiente manera:

**Example**

```sql
EXEC GetCustomersByCity @City = 'London', @PostalCode = 'WA1 1DP';
```

---

## SQL Comments

### SQL Comments

Los comentarios se usan para explicar código SQL, o para evitar temporalmente la ejecución de código SQL (para depuración).

Los comentarios son ignorados por el motor de la base de datos.

SQL soporta comentarios de una línea `--` y comentarios de varias líneas `/* */`.

**Note:** Los comentarios no están soportados en bases de datos Microsoft Access.

### SQL Single-line Comments

Los comentarios de una línea empiezan con `--` y continúan hasta el final de la línea.

Cualquier texto después de `--` y hasta el final de la línea será ignorado.

El siguiente ejemplo usa un comentario de una línea como explicación:

**Example**

```sql
-- Selects all German customers
SELECT * FROM Customers
WHERE Country = 'Germany';
```

El siguiente ejemplo usa un comentario de una línea para anular el final de una línea:

**Example**

```sql
SELECT * FROM Customers -- WHERE City='Berlin';
```

El siguiente ejemplo usa un comentario de una línea para evitar temporalmente la ejecución de una sentencia SQL:

**Example**

```sql
-- SELECT * FROM Customers;
SELECT * FROM Products;
```

### SQL Multi-line Comments

Los comentarios de varias líneas empiezan con `/*` y terminan con `*/`.

Cualquier texto entre `/*` y `*/` será ignorado.

El siguiente ejemplo usa un comentario de varias líneas como explicación:

**Example**

```sql
/* Selects all German customers
from Berlin */
SELECT * FROM Customers
WHERE Country = 'Germany' AND City = 'Berlin';
```

El siguiente ejemplo usa un comentario de varias líneas para ignorar muchas sentencias SQL:

**Example**

```sql
/* SELECT * FROM Customers;
SELECT * FROM Products;
SELECT * FROM Orders;
SELECT * FROM Categories; */
SELECT * FROM Suppliers;
```

Para ignorar solo una parte de un código SQL, también se puede usar un comentario de varias líneas:

**Example**

```sql
SELECT CustomerName, /*City,*/ Country FROM Customers;
```

El siguiente ejemplo usa un comentario de varias líneas para ignorar parte de una sentencia SQL:

**Example**

```sql
SELECT * FROM Customers WHERE (CustomerName LIKE 'L%'
OR CustomerName LIKE 'R%' /*OR CustomerName LIKE 'S%'
OR CustomerName LIKE 'T%'*/ OR CustomerName LIKE 'W%')
AND Country='USA'
ORDER BY CustomerName;
```

---

## SQL Operators

### SQL Operators

Los SQL operators son palabras clave y símbolos que se usan para realizar operaciones con valores de datos.

Los SQL operators se usan en sentencias SQL como `SELECT`, `WHERE`, `LIKE`, etc.

Los SQL operators se categorizan en los siguientes tipos:

- Arithmetic operators
- Comparison operators
- Compound operators
- Bitwise operators
- Logical operators

### SQL Arithmetic Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| + | Addition | |
| - | Subtraction | |
| * | Multiplication | |
| / | Division | |
| % | Modulus | |

### SQL Comparison Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| = | Equal to | |
| > | Greater than | |
| < | Less than | |
| >= | Greater than or equal to | |
| <= | Less than or equal to | |
| <> | Not equal to | |

### SQL Compound Operators

| Operator | Description |
| :--- | :--- |
| += | Add equals |
| -= | Subtract equals |
| *= | Multiply equals |
| /= | Divide equals |
| %= | Modulo equals |
| &= | Bitwise AND equals |
| ^= | Bitwise exclusive equals |
| \|*= | Bitwise OR equals |

### SQL Bitwise Operators

| Operator | Description |
| :--- | :--- |
| & | Bitwise AND |
| \| | Bitwise OR |
| ^ | Bitwise exclusive OR |
| ~ | Bitwise NOT |

### SQL Logical Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| ALL | TRUE if all of the subquery values meet the condition | |
| AND | TRUE if all the conditions separated by AND is TRUE | |
| ANY | TRUE if any of the subquery values meet the condition | |
| BETWEEN | TRUE if the operand is within the range of comparisons | |
| EXISTS | TRUE if the subquery returns one or more records | |
| IN | TRUE if the operand is equal to one of a list of expressions | |
| LIKE | TRUE if the operand matches a pattern | |
| NOT | Displays a record if the condition(s) is NOT TRUE | |
| OR | TRUE if any of the conditions separated by OR is TRUE | |
| SOME | TRUE if any of the subquery values meet the condition | |