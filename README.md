# Laboratorios de SQL

Ejercicios de SQL sobre MySQL, desde crear una base de datos hasta joins, subconsultas, vistas y CTEs.

## Contenido

- [Resumen de laboratorios](#resumen-de-laboratorios)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Cómo ejecutarlo](#cómo-ejecutarlo)
- [Origen y alcance](#origen-y-alcance)
- [Otros repositorios](#otros-repositorios)

## Resumen de laboratorios

| Nº | Laboratorio | Tema | Archivos | Conceptos SQL |
|---|---|---|---|---|
| 01 | [Creación de una base de datos MySQL](01-creacion-base-de-datos-mysql/) | Crear una base de datos en MySQL: modelo, tablas, carga de datos, actualización y borrado | `ENUNCIADO.md`, `MODELO.png`, `create.sql`, `delete.sql`, `seeding.sql`, `update.sql` | CREATE TABLE, INSERT, UPDATE, DELETE |
| 02 | [Consultas básicas](02-consultas-basicas/) | Consultas básicas: SELECT, filtros y ordenación | `ENUNCIADO.md`, `desafio.sql` | ORDER BY, JOIN, LIKE, DISTINCT, LIMIT |
| 03 | [Agregación y transformación](03-agregacion-y-transformacion/) | Funciones de agregación, GROUP BY y transformación de datos | `ENUNCIADO.md`, `challenge-1.sql`, `challenge-2.sql` | GROUP BY, HAVING, ORDER BY, CASE, LIMIT |
| 04 | [Joins](04-joins/) | Combinar tablas con JOIN | `ENUNCIADO.md`, `EXERCISE.sql` | GROUP BY, ORDER BY, LEFT JOIN, CASE, LIMIT |
| 05 | [Subconsultas](05-subconsultas/) | Subconsultas | `ENUNCIADO.md`, `Exercise.sql` | GROUP BY, ORDER BY, JOIN, CTE, DISTINCT, LIMIT |
| 06 | [Tablas temporales, vistas y CTEs](06-tablas-temporales-vistas-ctes/) | Tablas temporales, vistas y CTEs | `ENUNCIADO.md`, `Exercise.sql` | GROUP BY, ORDER BY, JOIN, CTE, VIEW, TEMPORARY TABLE |
| 07 | [Conexión SQL–Python](07-conexion-sql-python/) | Conectar Python a MySQL y consultar desde un cuaderno | `Conexion.ipynb`, `ENUNCIADO.md` | — |

## Estructura del repositorio

```text
laboratorios-de-sql/
├── 01-creacion-base-de-datos-mysql/
│   ├── ENUNCIADO.md
│   ├── MODELO.png
│   ├── create.sql
│   ├── delete.sql
│   ├── seeding.sql
│   ├── update.sql
├── 02-consultas-basicas/
│   ├── ENUNCIADO.md
│   ├── desafio.sql
├── 03-agregacion-y-transformacion/
│   ├── ENUNCIADO.md
│   ├── challenge-1.sql
│   ├── challenge-2.sql
├── 04-joins/
│   ├── ENUNCIADO.md
│   ├── EXERCISE.sql
├── 05-subconsultas/
│   ├── ENUNCIADO.md
│   ├── Exercise.sql
├── 06-tablas-temporales-vistas-ctes/
│   ├── ENUNCIADO.md
│   ├── Exercise.sql
├── 07-conexion-sql-python/
│   ├── Conexion.ipynb
│   ├── ENUNCIADO.md
└── README.md
```

Cada carpeta corresponde a un laboratorio y está numerada por temas.

## Cómo ejecutarlo

- Los archivos `.sql` se ejecutan en MySQL, por ejemplo desde MySQL Workbench o desde la línea de comandos.
- El cuaderno `07-conexion-sql-python/Conexion.ipynb` necesita Python, Jupyter y las librerías indicadas debajo; los datos de conexión (usuario, contraseña) tienen que ser los tuyos.

## Origen y alcance

Son ejercicios del bootcamp de Data Analytics de Ironhack. Este repositorio reúne solo mi solución de cada laboratorio, agrupada por tema; cada carpeta incluye también el enunciado original (`ENUNCIADO.md`, y `ENUNCIADO-extra.md` cuando hay versión ampliada), que es material de Ironhack.

## Otros repositorios

- [Laboratorios de SQL](https://github.com/cdeniaca/laboratorios-de-sql) (este repositorio)
- [Laboratorios de Python](https://github.com/cdeniaca/laboratorios-de-python)
- [Laboratorios de Ciencia de Datos](https://github.com/cdeniaca/laboratorios-de-ciencia-de-datos)
- Proyectos propios: [DataPulse Spain](https://github.com/cdeniaca/datapulse-spain) y [FoodLoop](https://github.com/cdeniaca/foodloop)
