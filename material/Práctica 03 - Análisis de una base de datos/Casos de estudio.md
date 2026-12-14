# Práctica 03 – Casos de estudio

Seis bases de datos para la [Práctica 03](README.md). Cada equipo trabaja **un** caso.

## Parte A. Reconocimiento (igual para todos los casos)

1. ¿Qué negocio atiende esta base de datos? Descríbanlo en cinco líneas, como se lo contarían a alguien que no la vio.
2. Hagan el inventario de tablas: para cada una, para qué sirve, cuántas filas tiene y cuál es su clave primaria.
3. Dibujen el diagrama entidad-relación con todas las tablas. Marquen con otro color las relaciones que deberían existir pero no están declaradas como clave foránea.
4. Listen las vistas, los disparadores (triggers) y los procedimientos almacenados. Expliquen con sus palabras qué hace cada uno.

---

## Caso 1. Farmacia San Roque

_Ventas e inventario por lotes_

**Base de datos:** [`bd/caso1_farmacia.sql`](bd/caso1_farmacia.sql)

La farmacia San Roque (barrio Hamacas) vende con un sistema hecho hace años por un programador que ya no trabaja ahí. La dueña quiere abrir una segunda sucursal y antes necesita saber si puede confiar en lo que el sistema dice de su inventario y de sus ventas. Les entrega una copia de la base de datos; no hay manual ni código fuente.

### Parte B. ¿Cómo funciona?

5. ¿Por qué el stock está en la tabla `lote` y no en `producto`? ¿Qué gana y qué complica esa decisión?
6. Registren una venta de prueba con dos productos (un `INSERT` en `venta` y dos en `detalle_venta`). ¿Qué cambió en otras tablas sin que ustedes lo pidieran? ¿Qué objeto de la base lo hizo?
7. El precio está en `producto.precio_venta` y también en `detalle_venta.precio_unitario`. ¿Es un error de diseño o tiene un motivo? Busquen en los datos una prueba de su respuesta.
8. Ejecuten `CALL sp_kardex_producto('F0001');` y expliquen qué devuelve y para qué le serviría a la dueña.
9. ¿Qué significa la columna `venta.anulada`? ¿Por qué creen que no se borra la venta?

### Parte C. ¿Se puede confiar en los datos?

10. ¿Cuántos lotes vencidos (al 14/12/2026) todavía tienen stock? ¿Cuánto dinero representan al costo?
11. ¿Se vendió algún producto de un lote que ya estaba vencido el día de la venta? ¿Cuántas veces?
12. Para cada lote, el stock debería ser la cantidad inicial menos lo vendido. ¿En cuántos lotes no se cumple? ¿Hay stock negativo?
13. ¿El total de cada venta coincide con la suma de sus detalles? ¿Qué ventas no cuadran?
14. ¿Hay productos repetidos (mismo código o mismo producto con códigos distintos)? ¿Y con precio cero?
15. ¿Todas las ventas apuntan a un cliente que existe? ¿Por qué la base permitió que pase?
16. Cuando una venta se anula, ¿el stock vuelve al lote? Compruébenlo con una venta anulada.
17. Revisen las vistas `v_stock_producto` y `v_ventas_diarias`: ¿lo que muestran es lo que la dueña cree que muestran?
18. Miren la tabla `usuario`. ¿Qué problema de seguridad encuentran?

### Parte D. Propuesta de mejora

19. Escriban las sentencias `ALTER TABLE` (claves foráneas, `UNIQUE`, `CHECK`) que habrían evitado al menos tres de los problemas encontrados.
20. ¿Qué deberían hacer antes de poder aplicar esas restricciones sobre los datos actuales?
21. Diseñen tres casos de prueba (dato de entrada, resultado esperado) para el módulo de ventas.

---

## Caso 2. Consultorio médico Vida Sana

_Agenda de citas y atenciones_

**Base de datos:** [`bd/caso2_consultorio.sql`](bd/caso2_consultorio.sql)

El centro médico Vida Sana tiene diez médicos y seis consultorios. Los pacientes se quejan de que llegan a su cita y hay otra persona citada a la misma hora, y la administradora dice que el reporte de atenciones por médico «nunca cuadra» con lo que ellos anotan a mano. Les entregan una copia de la base de datos para que averigüen qué pasa.

### Parte B. ¿Cómo funciona?

5. ¿Cómo sabe el sistema qué días y a qué hora atiende cada médico? ¿Algo impide dar una cita fuera de ese horario?
6. Describan el recorrido de un paciente por las tablas: desde que pide la cita hasta que sale con su receta. ¿Qué estados puede tener una cita?
7. Cambien el estado de una cita con `UPDATE` y revisen `bitacora_cita`. ¿Qué pasó y quién lo hizo? ¿Por qué la bitácora estaba vacía si hay cientos de citas?
8. Ejecuten `CALL sp_historial_paciente('...')` con el CI de algún paciente. ¿Qué devuelve? Lean el código del procedimiento: ¿qué pasa si el mismo CI está dos veces?
9. ¿De dónde saca la vista `v_agenda` su fecha de referencia? ¿Qué mostraría si se consulta dentro de un mes?

### Parte C. ¿Se puede confiar en los datos?

10. ¿Hay citas del mismo médico, el mismo día y a la misma hora con pacientes distintos? ¿Cuántos casos? (esta es la queja de los pacientes).
11. Listen todos los valores distintos de `cita.estado` y cuántas citas tiene cada uno. ¿Qué encontraron? ¿Cómo afecta eso a `v_atenciones_por_medico`? (esta es la queja de la administradora).
12. ¿Hay pacientes registrados dos veces? ¿Cómo los detectaron? ¿Qué consecuencia tiene para su historial?
13. Revisen `paciente.fecha_nacimiento`, `sexo` y `telefono`: ¿qué valores imposibles o desordenados hay?
14. ¿Hay citas atendidas sin consulta, consultas de citas canceladas o citas con más de una consulta?
15. ¿Hay citas en días en que el médico no atiende, o con un médico que ya no está activo?
16. ¿Quedaron citas de fechas pasadas todavía en estado RESERVADA?
17. Busquen valores imposibles en los signos vitales de `consulta` (peso, talla, temperatura). ¿Qué error de digitación explica cada uno?
18. En `receta`, el medicamento es texto libre. ¿Qué problema genera para saber cuál es el más recetado?

### Parte D. Propuesta de mejora

19. Escriban la restricción que impediría la doble cita y la que limitaría los valores de `estado`.
20. ¿Qué validaciones pondrían en el formulario de consulta (interfaz) y cuáles en la base de datos? ¿Por qué en ambos lados?
21. Diseñen tres casos de prueba para el registro de citas (incluyan al menos uno que deba ser rechazado).

---

## Caso 3. Biblioteca universitaria

_Préstamos, devoluciones y multas_

**Base de datos:** [`bd/caso3_biblioteca.sql`](bd/caso3_biblioteca.sql)

La biblioteca de una universidad presta libros a estudiantes y docentes. La encargada cuenta que el sistema muestra como «disponibles» libros que no están en el estante, que hay estudiantes con demasiados libros en su poder y que desde hace unas semanas nadie paga multas. Les entrega la base de datos para que averigüen cómo funciona y qué está fallando.

### Parte B. ¿Cómo funciona?

5. ¿Cuál es la diferencia entre `libro` y `ejemplar`? ¿Por qué el préstamo apunta al ejemplar y no al libro?
6. ¿Para qué sirve la tabla `parametro`? ¿Qué ventaja tiene guardar esos valores en una tabla y no en el código del programa? ¿Qué riesgo tiene que `valor` sea texto?
7. Registren un préstamo de prueba sin indicar `fecha_limite`. ¿Qué valor quedó y quién lo calculó? ¿Qué más cambió en otra tabla? Prueben con un estudiante y con un docente.
8. Devuelvan ese préstamo (`UPDATE ... SET fecha_devolucion`). ¿Qué cambió automáticamente?
9. Lean `sp_generar_multas`. ¿Cómo calcula la multa? ¿Qué pasa si se ejecuta dos veces seguidas? ¿Quién debe acordarse de ejecutarlo?

### Parte C. ¿Se puede confiar en los datos?

10. ¿Hay ejemplares con dos préstamos abiertos (sin devolución) al mismo tiempo? ¿Cuántos?
11. Comparen `ejemplar.estado` con los préstamos abiertos: ¿cuántos ejemplares figuran DISPONIBLE estando prestados, y cuántos figuran PRESTADO sin que nadie los tenga? (la queja de la encargada).
12. ¿Se prestaron ejemplares que están dados de BAJA?
13. ¿Qué lectores tienen más préstamos abiertos que el máximo permitido? ¿Dónde se controla ese máximo?
14. ¿Hay lectores bloqueados que sacaron libros después de la fecha de bloqueo?
15. ¿Cuántas devoluciones con retraso no tienen multa? ¿Desde qué fecha pasa? ¿Cuánto dinero se dejó de cobrar?
16. ¿Hay multas cuyo monto no corresponde a los días de retraso, o con valores negativos?
17. Busquen fechas imposibles en `prestamo` (devuelto antes de prestarse, sin fecha límite).
18. Revisen el catálogo: ISBN repetidos, años imposibles y libros sin autor.

### Parte D. Propuesta de mejora

19. `ejemplar.estado` repite información que ya está en `prestamo`. ¿Lo eliminarían o lo mantendrían? Argumenten con ventajas y costos.
20. ¿Qué regla de negocio pondrían en un disparador, cuál en una restricción y cuál en el programa?
21. Diseñen tres casos de prueba para el préstamo de un libro (incluyan los que el sistema debe rechazar).

---

## Caso 4. Cooperativa El Progreso

_Créditos, plan de pagos y cobranza_

**Base de datos:** [`bd/caso4_cooperativa.sql`](bd/caso4_cooperativa.sql)

La cooperativa de ahorro y crédito El Progreso otorga créditos a sus socios y cobra las cuotas en ventanilla. En el último arqueo, la plata de caja no coincide con lo que el sistema dice que se cobró, y el consejo de vigilancia sospecha que alguien manipuló los registros. Les entregan una copia de la base de datos para una revisión independiente.

### Parte B. ¿Cómo funciona?

5. ¿Cómo se relacionan `credito`, `cuota` y `pago`? Tomen un crédito cualquiera y reconstruyan su plan de pagos: ¿cómo se calcularon el capital y el interés de cada cuota?
6. La tasa está en `tipo_credito.tasa_anual` y otra vez en `credito.tasa_anual`. ¿Por qué se copia? ¿Qué pasaría con los créditos antiguos si solo estuviera en el tipo y la cooperativa cambia la tasa?
7. Registren un pago de prueba para una cuota pendiente. ¿Qué dos cosas ocurrieron sin que ustedes las pidieran? ¿Qué pasa si pagan solo la mitad de la cuota?
8. Ejecuten `CALL sp_estado_cuenta(1);` y consulten `v_mora` y `v_saldo_credito`. ¿Qué pregunta del negocio responde cada uno?
9. ¿Qué operaciones registra la tabla `auditoria` y cuáles no? ¿De dónde saca el nombre del usuario?

### Parte C. ¿Se puede confiar en los datos?

10. Los `id` de `pago` son consecutivos. ¿Falta alguno? Crucen `pago` con `auditoria`: ¿qué descubren? ¿En qué estado quedaron esas cuotas y qué cajero las registró? (esto es lo que busca el consejo).
11. ¿Hay cuotas con más de un pago? ¿Hay pagos por un monto mayor al de la cuota? ¿Cuánto dinero es?
12. ¿Hay cuotas en estado PAGADA sin ningún pago que las respalde?
13. ¿La suma del capital de las cuotas de cada crédito es igual al monto del crédito?
14. ¿Hay créditos que superan el monto máximo o el plazo máximo de su tipo? ¿Con una tasa distinta a la del tipo?
15. Revisen los garantes: ¿alguien es garante de su propio crédito? ¿Hay socios que se garantizan entre sí?
16. Comparen `credito.estado` con sus cuotas: ¿hay créditos VIGENTE con cuotas vencidas, o CANCELADO con cuotas pendientes?
17. ¿Hay pagos con fecha anterior al desembolso del crédito? ¿Socios con ingreso mensual cero y crédito?
18. Miren `cajero.clave_md5`. ¿Hay claves repetidas? Busquen en internet uno de esos valores: ¿qué significa para la seguridad? (relacionen con la Guía 7).

### Parte D. Propuesta de mejora

19. ¿Qué le falta a la auditoría para que sirva de verdad? Escriban el disparador que agregarían.
20. `credito.estado` y `cuota.estado` son datos calculados. Propongan cómo evitar que se desactualicen.
21. Diseñen tres casos de prueba para el cobro de una cuota (pago exacto, parcial, duplicado...).

---

## Caso 5. Hotel Mirador del Piraí

_Reservas, consumos y facturación_

**Base de datos:** [`bd/caso5_hotel.sql`](bd/caso5_hotel.sql)

El hotel Mirador del Piraí tiene 30 habitaciones y recibe reservas por mostrador, teléfono, agencia y página web. En las últimas semanas llegaron huéspedes con reserva confirmada y su habitación ya estaba ocupada. Además, el contador dice que la numeración de las facturas tiene problemas y que los ingresos del reporte mensual no coinciden con lo facturado. Les entregan la base de datos para que la revisen antes de la temporada de fin de año.

### Parte B. ¿Cómo funciona?

5. ¿Cómo se calcula el total de una reserva? Inserten una reserva de prueba sin indicar `total` y expliquen qué pasó. ¿Qué ocurre si después cambian la fecha de salida con un `UPDATE`?
6. Cambien el estado de su reserva a CHECKIN y luego a CHECKOUT. ¿Qué cambió en `habitacion`? ¿Qué objeto lo hizo?
7. Ejecuten `CALL sp_habitaciones_disponibles('2026-12-24', '2026-12-27');`. Expliquen con sus palabras la condición que usa para decidir si dos rangos de fechas se cruzan.
8. El precio por noche está en `tipo_habitacion` y también en `reserva`. ¿Por qué? Busquen en los datos una prueba de que el precio cambió.
9. ¿Qué objeto de la base usa la tabla `temporada`? ¿Qué conclusión sacan?

### Parte C. ¿Se puede confiar en los datos?

10. ¿Hay reservas no canceladas de la misma habitación cuyas fechas se cruzan? ¿Cuántos pares? Si el procedimiento de disponibilidad es correcto, ¿por qué ocurre? (la queja de los huéspedes).
11. ¿Hay reservas con fecha de salida anterior o igual a la de entrada? ¿Qué total tienen?
12. ¿Hay reservas con más personas que la capacidad de la habitación?
13. ¿El total de cada reserva es noches x precio por noche? ¿Cuáles no?
14. Revisen `factura.numero`: ¿hay números repetidos?, ¿faltan números en la secuencia? ¿Por qué eso es grave en una factura?
15. ¿Hay estadías terminadas (CHECKOUT) sin factura? ¿Facturas de reservas canceladas? ¿Facturas cuyo total no es hospedaje más consumos?
16. Comparen `v_ingresos_mensuales` con lo facturado en un mes. ¿Qué está sumando de más la vista?
17. Comparen `habitacion.estado` con las reservas en CHECKIN. ¿Coinciden?
18. Revisen `huesped` (correos inválidos, personas repetidas) y `consumo` (fechas fuera de la estadía, cantidades negativas). Revisen también si las temporadas se cruzan entre sí.

### Parte D. Propuesta de mejora

19. En MySQL no se puede prohibir el cruce de fechas con una restricción simple. Propongan dónde y cómo controlarlo (disparador, procedimiento, programa) y qué pasa si dos recepcionistas reservan a la vez.
20. Escriban las restricciones `CHECK` y `UNIQUE` que habrían evitado al menos tres de los problemas.
21. Diseñen tres casos de prueba para el registro de reservas (incluyan valores límite en las fechas).

---

## Caso 6. Flota Trans Oriente

_Viajes, venta de pasajes y encomiendas_

**Base de datos:** [`bd/caso6_flota.sql`](bd/caso6_flota.sql)

Trans Oriente es una empresa de transporte interdepartamental con 12 buses que salen de la terminal Bimodal. Vende pasajes en dos cajas, por una agencia y, desde hace poco, por su página web. Desde que abrió la venta web hay peleas en el andén: dos pasajeros con el mismo asiento. La gerencia también quiere saber si puede confiar en el reporte de ocupación para decidir qué rutas reforzar en fin de año. Les entregan la base de datos.

### Parte B. ¿Cómo funciona?

5. ¿Qué diferencia hay entre `ruta` y `viaje`? ¿De qué depende el precio de un viaje? Encuentren la regla comparando `ruta.precio_base`, el tipo de bus y `viaje.precio`.
6. Inserten un pasaje de prueba sin indicar `precio_pagado`. ¿Qué valor quedó y por qué? ¿Qué pasa si indican el precio ustedes mismos?
7. Ejecuten `CALL sp_manifiesto(10);`. ¿Qué es un manifiesto de pasajeros y quién lo necesita?
8. Lean el código de `v_ocupacion_viaje` y `v_recaudacion_ruta`. ¿Las dos tratan igual a los pasajes anulados? ¿Cuál de las dos está mal?
9. ¿Cómo se sabe cuántos asientos tiene un viaje? ¿Algo en la base impide vender el asiento 60 de un bus de 42?

### Parte C. ¿Se puede confiar en los datos?

10. ¿Hay asientos vendidos más de una vez en el mismo viaje (sin contar anulados)? ¿Cuántos casos? ¿Qué vendedor aparece en la segunda venta? (la pelea del andén).
11. ¿Hay pasajes con un número de asiento mayor a la capacidad del bus? ¿Viajes con más pasajes válidos que asientos?
12. ¿Hay viajes cuyo chofer tenía la licencia vencida el día de la salida? ¿Y choferes con una categoría que no corresponde?
13. ¿Hay choferes con dos viajes el mismo día? ¿Buses con dos viajes a la misma hora?
14. ¿Qué pasó con los pasajes de los viajes CANCELADO? ¿Se anularon? ¿Cuánto dinero habría que devolver?
15. ¿Hay pasajes vendidos después de la hora de salida? ¿Con precio cero o sin precio?
16. Revisen `ruta`: ¿hay rutas repetidas o sin sentido? ¿Qué efecto tienen en `v_recaudacion_ruta`?
17. Revisen `bus`: placas repetidas o con formatos distintos, años dudosos.
18. Revisen `encomienda`: pesos imposibles y encomiendas «entregadas» en viajes que no salieron.

### Parte D. Propuesta de mejora

19. Escriban la restricción que impediría vender dos veces el mismo asiento. Los pasajes anulados complican esa restricción: ¿cómo lo resolverían?
20. ¿Qué validaciones corresponden a la página web, cuáles a la base de datos y por qué no basta con una sola?
21. Diseñen tres casos de prueba para la venta de pasajes (incluyan dos ventas simultáneas del mismo asiento).
