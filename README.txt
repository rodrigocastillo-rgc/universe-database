# Base de Datos de Cuerpos Celestes (Universe)

Proyecto de base de datos relacional desarrollado como parte de la **Certificación de Bases de Datos Relacionales** de **freeCodeCamp**.

Este proyecto consiste en el diseño e implementación de una base de datos en PostgreSQL que modela distintos cuerpos celestes y sus relaciones, como galaxias, estrellas, planetas y lunas.

---

## 📌 Descripción del Proyecto

La base de datos representa una versión simplificada del universo, permitiendo almacenar información astronómica de manera estructurada y normalizada.

El proyecto pone en práctica conceptos fundamentales como:

- Diseño de bases de datos relacionales
- Claves primarias y foráneas
- Relaciones uno a muchos
- Restricciones (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`)
- Uso de SQL para definición e inserción de datos

---

## 🗂️ Estructura de la Base de Datos

La base de datos está compuesta por las siguientes tablas:

- **galaxy**: información sobre galaxias
- **star**: estrellas pertenecientes a una galaxia
- **planet**: planetas que orbitan una estrella
- **moon**: lunas asociadas a un planeta
- **asteroid**: extra

Las relaciones entre tablas reflejan jerarquías astronómicas reales.