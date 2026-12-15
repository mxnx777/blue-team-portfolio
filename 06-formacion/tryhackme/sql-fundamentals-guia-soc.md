# TryHackMe — SQL Fundamentals

**Fecha:** 15 de diciembre de 2026 · **Ruta:** Cyber Security 101 → Web Hacking → SQL Fundamentals
**Propósito:** entender bases de datos y SQL desde la ciberseguridad — para **interrogar logs en un SIEM**, reconocer **SQL injection** y navegar/proteger datos como analista. SQL es la herramienta con la que un SOC le pregunta a sus datos.

> Enfoque de aprendizaje y detección (Blue Team). **Sin flags ni respuestas literales de la sala** (los valores del lab se omiten; acá van las técnicas, el inglés y el ángulo defensivo).

## 1. Diccionario de siglas (ES / EN)

| Sigla | Inglés | Significado |
|---|---|---|
| SQL | Structured Query Language | Lenguaje para hablar con bases de datos relacionales |
| DBMS | Database Management System | Software que gestiona la DB (MySQL, MariaDB…) |
| DDL | Data Definition Language | Statements que definen estructura (CREATE, ALTER, DROP) |
| CRUD | Create, Read, Update, Delete | Las 4 operaciones de datos |
| SQLi | SQL Injection | Inyección de SQL malicioso por un input |
| NoSQL | Not only SQL | Base de datos no relacional |

## 2. Bases de datos: conceptos

- **Relacional (SQL):** datos **estructurados** en **tablas** con relaciones (e-commerce, bancos; precisión).
- **No-relacional (NoSQL):** formato **flexible**, no tabular (redes sociales, documentos variados).

Estructura de una tabla (como una planilla):
- **Table** = la planilla completa (ej. `books`).
- **Column / field** = un atributo (`id`, `name`, `published_date`) con un **data type** (`INT`, `VARCHAR(255)`, `DATE`).
- **Row / record** = un elemento completo (un libro).

**Keys (llaves):**
- **Primary key:** identificador **único** de cada fila (ej. `id`). **Una sola por tabla.**
- **Foreign key:** columna que apunta a la primary key de **otra tabla** → crea la relación. **Puede haber varias.**

## 3. DBMS y SQL

El **DBMS** es el *programa* (MySQL, MariaDB, MongoDB, Oracle); el **SQL** es el *idioma*. Conexión típica a MySQL:
```sql
mysql -u root -p
```
> Blue Team: saber **qué DBMS** corre un objetivo es clave — la sintaxis de SQLi cambia entre MySQL, MSSQL, Oracle. Y los **accesos a la DB como `root`** se monitorean (login raro = 🚩). MySQL/MariaDB es lo que corre bajo Linux/cPanel y bajo muchos SIEM.

## 4. Statements de estructura (DDL)

| Statement | Qué hace |
|---|---|
| `CREATE DATABASE` / `DROP DATABASE` | crear / borrar base |
| `SHOW DATABASES` / `SHOW TABLES` | listar bases / tablas |
| `USE <db>` | elegir la base activa |
| `CREATE TABLE (col data_type, ...)` | crear tabla con columnas y tipos |
| `DESCRIBE` (`DESC`) | ver columnas y tipos de una tabla |
| `ALTER TABLE ... ADD` | modificar tabla (agregar/cambiar/quitar columna) |
| `DROP TABLE` | borrar tabla |

Modificadores: `AUTO_INCREMENT` (id automático 1,2,3…), `PRIMARY KEY`, `NOT NULL` (no puede ir vacío).

## 5. CRUD Operations

El concepto **no** es el keyword: ojo con esto (`read` NO existe como comando).

| CRUD (concepto) | Keyword SQL |
|---|---|
| **C**reate | `INSERT INTO ... VALUES (...)` |
| **R**ead | **`SELECT`** |
| **U**pdate | `UPDATE ... SET ... WHERE ...` |
| **D**elete | `DELETE FROM ... WHERE ...` |

`SELECT * FROM tabla;` → el `*` = **todas las columnas**.

## 6. Clauses (cláusulas)

- `WHERE` → filtra filas por condición.
- `ORDER BY col ASC|DESC` → ordena (ascendente/descendente).
- `DISTINCT` → elimina duplicados (cuenta/lista solo **valores únicos**).
- `LIMIT n` → devuelve solo n filas.
- `GROUP BY` → agrupa filas por una columna (se usa con aggregate functions).

> Trampa que aprendí: `COUNT(*)` cuenta **todas las filas**; `COUNT(DISTINCT col)` cuenta **valores únicos**. No es lo mismo (8 filas pueden tener 6 categorías distintas).

## 7. Operators

| Operador | Significa |
|---|---|
| `=` · `!=` / `<>` | igual · distinto |
| `>` `<` `>=` `<=` | mayor / menor / mayor-igual / menor-igual |
| `AND` / `OR` | ambas / cualquiera de las condiciones |
| `LIKE` | coincidencia parcial con comodín `%` (`LIKE '%USB%'`, `NOT LIKE '%0'`) |
| `BETWEEN a AND b` | dentro de un rango |
| `IN (a, b, c)` | pertenece a una lista |

## 8. Functions

**String functions** (sobre texto):
- `CONCAT()` → unir textos de columnas. `GROUP_CONCAT(col SEPARATOR ' & ')` → unir texto de varias filas.
- `SUBSTRING(col, inicio, largo)` → extraer un pedazo. `LENGTH(col)` → largo en caracteres.

**Aggregate functions** (resumen de varias filas en un valor):
- `COUNT()` contar · `SUM()` sumar · `MAX()` / `MIN()` mayor / menor.

## 9. Lectura SOC — por qué SQL es tu herramienta diaria

- **`information_schema`** = la base por defecto que **mapea toda la DB** (bases, tablas, columnas). 🔴 Es lo PRIMERO que consulta un atacante tras una **SQL injection** para saber qué robar → **accesos a `information_schema` desde una web = fuerte indicio de SQLi.**
- **`WHERE` + operators = filtrar logs** (el 80% de la pega SOC):
  ```sql
  SELECT src_ip, COUNT(*) FROM logs GROUP BY src_ip ORDER BY COUNT(*) DESC;  -- top atacantes
  SELECT * FROM logs WHERE failed_logins > 5;                                 -- posible fuerza bruta
  SELECT * FROM logs WHERE timestamp BETWEEN '...' AND '...';                 -- ventana de un incidente
  SELECT * FROM logs WHERE user_agent LIKE '%sqlmap%';                        -- scanners
  ```
- **Aggregate + GROUP BY** = reportes y detección (contar eventos por IP, último acceso con `MAX(timestamp)`, bytes exfiltrados con `SUM`).
- **`DROP` / `DELETE`** inesperados en logs de DB = 🚩 (destrucción de datos: atacante o ransomware). Se monitorean.
- **`SELECT * FROM users`** es lo que corre un atacante para **volcar una tabla** (credenciales). El `WHERE` es el blanco #1 de SQLi (`' OR 1=1`).

## 10. Preguntas de repaso (sin respuestas literales)

1. ¿Diferencia entre primary key y foreign key?
2. ¿Qué keyword de SQL corresponde al "Read" de CRUD, y por qué `READ` da error?
3. ¿Qué devuelve `COUNT(*)` vs `COUNT(DISTINCT col)`?
4. ¿Cómo filtrarías "el amount que NO termina en 0" con `LIKE`?
5. ¿Qué es `information_schema` y por qué importa a un defensor?
6. Escribe una query que dé las 10 IPs con más intentos de login.

## 11. Errores propios y lecciones

- `USE task_4_db:` con **dos puntos** → `ERROR 1049 Unknown database 'task_4_db:'`. El error decía exactamente el problema.
- `hacking _tools` con un **espacio** → `ERROR 1146 Table 'tools_db.hacking' doesn't exist`. Mismo patrón: leer el error y corregir.
- Conté **filas totales** cuando pedían categorías **DISTINCT** → faltó el concepto, no el dato.
- **Lección grande:** al principio respondí mirando la tabla (8 filas) en vez de escribir la query. **La respuesta no es la skill — la query sí.** En una DB real con millones de filas no se puede "mirar"; hay que saber consultar. Después las corrí todas de verdad.
- Patrón transversal: **la precisión al carácter es el trabajo** (un `:`, un espacio, `user` vs `users`). Músculo entrenable.

## 12. Glosario de inglés técnico

| Inglés | Pronunciación aprox. | Traducción |
|---|---|---|
| query | cuíri | consulta |
| statement | stéitment | sentencia/instrucción |
| row / record | rou / récord | fila / registro |
| column / field | cólam / fíld | columna / campo |
| schema | skíma | esquema (estructura de la DB) |
| to retrieve | ritríiv | obtener/recuperar |
| clause | clos | cláusula |
| distinct | distínct | distinto/único |
| to aggregate | ágrigueit | agregar/resumir |
| wildcard | wáildcard | comodín (`%`) |
| default | difólt | por defecto |
