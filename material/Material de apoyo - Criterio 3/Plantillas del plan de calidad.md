# Plantillas del plan de calidad (Actividad 03)

Copie estas tablas a su informe y reemplace los ejemplos con los datos de su sistema. Los ejemplos son de un
sistema de reservas y solo muestran el nivel de detalle esperado.

## 1. Atributos de calidad y cómo se miden

Elija los atributos de la norma ISO/IEC 25010 que importan en su sistema. Un atributo sin medida no se puede
verificar.

| Atributo (ISO/IEC 25010) | Qué significa en nuestro sistema | Cómo se mide | Meta |
|---|---|---|---|
| Adecuación funcional | El sistema hace lo que pidió el cliente. | Casos de prueba aprobados / casos ejecutados. | 100 % de los casos de prioridad alta. |
| Usabilidad | Un usuario nuevo registra una reserva sin ayuda. | Tiempo que tarda un usuario nuevo en completar la tarea. | Menos de 2 minutos. |
| Seguridad | Nadie entra sin usuario ni ve datos ajenos. | Pruebas de acceso sin sesión y de inyección SQL. | 0 accesos indebidos. |
| Mantenibilidad | Un cambio no rompe lo que ya funcionaba. | Pruebas automatizadas que pasan después de cada cambio. | 100 % en verde antes de cada entrega. |

## 2. Casos de prueba (mínimo diez)

| Código | Función | Condición previa | Pasos | Datos de entrada | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-01 | Registrar reserva | Sesión iniciada. | 1. Abrir "Nueva reserva". 2. Llenar el formulario. 3. Guardar. | Cliente: Ana Rojas; fecha: mañana; personas: 2. | La reserva aparece en el listado con estado "Pendiente". | Igual al esperado. | Aprobado |
| CP-02 | Registrar reserva con fecha pasada | Sesión iniciada. | Igual que CP-01. | Fecha: ayer. | Mensaje "La fecha no puede ser anterior a hoy"; no se guarda. | Se guardó la reserva. | Fallido (D-01) |

Incluya casos con datos válidos, con datos inválidos y en los límites (vacío, cero, máximo permitido).

## 3. Pruebas automatizadas (mínimo cinco)

| Prueba | Qué verifica | Caso de prueba relacionado | Resultado |
|---|---|---|---|
| `Reserva_ConFechaPasada_NoSeGuarda` | La validación de la fecha. | CP-02 | Pasa |

Adjunte la captura de la ejecución (por ejemplo, la salida de `dotnet test` o `php artisan test`) y el enlace
a la carpeta de pruebas en el repositorio.

## 4. Registro de defectos

| Código | Caso que lo encontró | Descripción | Gravedad | Causa | Corrección | Resultado de volver a probar |
|---|---|---|---|---|---|---|
| D-01 | CP-02 | El sistema acepta reservas con fecha pasada. | Alta | Faltaba validar la fecha en el servidor. | Se agregó la regla de validación en el modelo. | CP-02 aprobado el 12/12/2026. |

## 5. Controles de calidad por etapa del ciclo de desarrollo

| Etapa | Control de calidad | Evidencia |
|---|---|---|
| Requisitos | Revisión de los requisitos con el cliente. | Acta o mensaje de conformidad. |
| Diseño | Revisión del prototipo y del diagrama de clases. | Prototipo aprobado. |
| Codificación | Revisión de código entre integrantes y pruebas unitarias. | Solicitudes de cambio (pull requests) revisadas. |
| Pruebas | Ejecución de los casos de prueba y registro de defectos. | Tablas 2 y 4. |
| Despliegue | Prueba de humo en el entorno publicado. | Captura del sistema funcionando. |
| Mantenimiento | Pruebas de regresión antes de cada cambio. | Ejecución de las pruebas automatizadas. |
