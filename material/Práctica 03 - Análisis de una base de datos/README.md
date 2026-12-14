# Práctica 03 – Análisis de una base de datos heredada

**Clase del lunes 14 de diciembre de 2026** · Laboratorio LAB05 · Equipos de 3 personas con una portátil.

**Criterio 3 (calidad de sistemas):** tipos y niveles de prueba, casos de prueba y calidad de los datos.

## La situación

Una organización les entrega la base de datos de su sistema. Funciona desde hace años, quien la programó ya no
está y no existe documentación. Ustedes son el equipo de calidad y tienen que:

1. averiguar **cómo funciona** (tablas, relaciones, vistas, disparadores y procedimientos);
2. decidir **si se puede confiar en sus datos**, buscando los problemas con consultas SQL;
3. **proponer mejoras** (restricciones, validaciones y casos de prueba);
4. **exponer** su caso al resto de la clase.

Regla de la práctica: todo lo que afirmen debe estar respaldado por una consulta que cualquiera pueda volver a
ejecutar. Un hallazgo sin consulta no cuenta.

## Material

| Material | Para qué sirve |
|---|---|
| [Casos de estudio (para imprimir)](Casos%20de%20estudio%20%28para%20imprimir%29.pdf) | Hoja del equipo, hoja común con la Parte A y las consultas de exploración, una página por caso y la hoja de exposición y valoración. |
| [Documentos por grupo](Documentos%20por%20grupo/) | El documento de cada grupo (6 páginas): hoja del equipo con el enlace y el código QR a su base de datos, su caso con espacios para escribir las respuestas, tabla de hallazgos y hoja de exposición. Grupo N = caso N. |
| [Casos de estudio](Casos%20de%20estudio.md) | Los mismos seis casos y sus preguntas, para leer en pantalla. |
| Carpeta [`bd/`](bd/) | Un archivo `.sql` por caso: crea la base de datos completa con sus datos. |

## Los seis casos

Cada equipo trabaja **un** caso (se sortean al inicio de la clase).

| Caso | Organización | Tema | Base de datos |
|---|---|---|---|
| 1 | Farmacia San Roque | Ventas e inventario por lotes | [`caso1_farmacia.sql`](bd/caso1_farmacia.sql) |
| 2 | Consultorio médico Vida Sana | Agenda de citas y atenciones | [`caso2_consultorio.sql`](bd/caso2_consultorio.sql) |
| 3 | Biblioteca universitaria | Préstamos, devoluciones y multas | [`caso3_biblioteca.sql`](bd/caso3_biblioteca.sql) |
| 4 | Cooperativa El Progreso | Créditos, plan de pagos y cobranza | [`caso4_cooperativa.sql`](bd/caso4_cooperativa.sql) |
| 5 | Hotel Mirador del Piraí | Reservas, consumos y facturación | [`caso5_hotel.sql`](bd/caso5_hotel.sql) |
| 6 | Flota Trans Oriente | Viajes, venta de pasajes y encomiendas | [`caso6_flota.sql`](bd/caso6_flota.sql) |

Todas las organizaciones, personas y datos son ficticios.

## Qué necesita el equipo

- Una portátil con **MySQL 8** o **MariaDB 10.4 o superior** (el que traen Laragon y XAMPP sirve).
- Un cliente para ejecutar consultas: HeidiSQL, phpMyAdmin, MySQL Workbench o la consola `mysql`.
- Papel para el diagrama (o una herramienta como draw.io o dbdiagram.io).

## Cómo cargar la base de datos

1. Descarguen el archivo `.sql` de su caso (botón *Download raw file* en GitHub).
2. Inicien el servidor de base de datos (en Laragon: *Start All*; en XAMPP: *Start* en MySQL).
3. Ejecuten el archivo completo. Desde la consola:

   ```
   mysql -u root -p < caso1_farmacia.sql
   ```

   En Laragon el usuario `root` no tiene contraseña: basta con `mysql -u root < caso1_farmacia.sql`.
   También pueden abrir el archivo en HeidiSQL (*Archivo > Ejecutar archivo SQL*) o importarlo en phpMyAdmin.
4. Comprueben que cargó:

   ```sql
   USE caso1_farmacia;
   SHOW TABLES;
   ```

El archivo borra y vuelve a crear la base de datos de ese caso. Si durante la práctica dañan los datos con una
prueba, ejecútenlo otra vez y quedan como al inicio. No toca ninguna otra base de datos de su equipo.

## Cómo se trabaja

| Hora | Actividad |
|---|---|
| 19:00 – 19:20 | Presentación, formación de equipos, sorteo de casos y carga de la base de datos. |
| 19:20 – 19:50 | **Parte A.** Reconocimiento: tablas, relaciones y diagrama. |
| 19:50 – 20:20 | **Parte B.** ¿Cómo funciona? Probar disparadores, vistas y procedimientos. |
| 20:20 – 21:00 | **Parte C.** ¿Se puede confiar en los datos? Buscar los problemas. |
| 21:00 – 21:15 | **Parte D.** Propuesta de mejora y armado de la exposición. |
| 21:15 – 22:00 | Exposiciones: 6 minutos por equipo y 1 minuto de preguntas. |

Roles (se rotan al terminar cada parte, para que los tres escriban consultas):

- **Explorador(a):** maneja la portátil y escribe las consultas.
- **Analista:** lee la hoja del caso, propone qué consultar y dibuja el diagrama.
- **Relator(a):** anota cada hallazgo con su consulta y arma el documento o la presentación.

Para las fechas usen como «hoy» el **14 de diciembre de 2026** (`'2026-12-14'`), así todos los equipos obtienen
los mismos números.

## Qué se entrega

Un documento **o** una presentación (el equipo elige), con las respuestas numeradas igual que en la hoja del caso:

1. Descripción del negocio y diagrama entidad-relación.
2. Cómo funciona la base de datos, con lo que probaron.
3. Tabla de hallazgos (mínimo seis):

   | # | Hallazgo | Evidencia (consulta y resultado) | Gravedad | Característica ISO 25010 afectada | Cómo se evita |
   |---|---|---|---|---|---|
   | 1 | 3 lotes con stock negativo | `SELECT ... WHERE stock < 0` → 3 filas | Alta | Adecuación funcional (corrección) | `CHECK (stock >= 0)` |

4. Propuesta de mejora y tres casos de prueba.
5. Respuesta al encargo en una frase: ¿puede el cliente confiar en esta base de datos tal como está?

## Exposición (6 minutos)

| Minuto | Contenido |
|---|---|
| 0 – 1 | El negocio y el encargo: ¿qué les pidieron averiguar? |
| 1 – 2 | El diagrama entidad-relación y cómo fluye una operación completa por las tablas. |
| 2 – 3 | Lo que la base hace sola: un disparador, una vista o un procedimiento, demostrado en vivo. |
| 3 – 5 | Los tres hallazgos más graves, cada uno con su consulta ejecutada en vivo. |
| 5 – 6 | Propuesta: qué cambiarían primero y por qué. |

Exponen los tres integrantes. Mientras un equipo expone, los demás lo valoran con la lista de la última página
de la hoja imprimible.

## Para qué les sirve en el proyecto formativo

- La tabla de hallazgos tiene la misma forma que el **registro de defectos** de la
  [Actividad 03](../../05-actividades.md#3-actividad-03).
- Las consultas que encuentran datos inválidos son **casos de prueba** de la base de datos: pueden ejecutarlas
  sobre la base de su propio proyecto.
- Revisen su proyecto con las mismas preguntas: ¿qué reglas del negocio cuida la base de datos y cuáles quedaron
  solo en la interfaz?
