# Material de apoyo – Criterio 2

**Criterio de patrones de diseño (40 % de la nota):** emplea patrones de diseño en la solución de casos especiales de implementación de
código.

Sirve para la [Actividad 02](../../05-actividades.md#2-actividad-02) y la
[Valoración 02](../../05-actividades.md#6-valoración-02).

## Qué revisar

| Material | Para qué sirve |
|---|---|
| [**Actividad 02 – Casos de implementación**](Actividad%2002%20-%20Casos%20de%20implementaci%C3%B3n.md) | **Los tres casos que hay que resolver en la Actividad 02.** |
| [Hoja de trabajo – Casos de implementación (PDF)](Hoja%20de%20trabajo%20-%20Casos%20de%20implementaci%C3%B3n.pdf) | Los tres casos listos para imprimir (6 páginas, una hoja por caso a doble cara) y resolver en papel. |
| [Presentación Unidad 3 – Patrones de diseño](../Presentaciones/Unidad%203%20-%20Patrones%20de%20dise%C3%B1o.pdf) | Teoría completa; la tabla "Identificación del problema" relaciona síntomas con patrones. |
| [Clase 7 – Patrones creacionales](../Clases/Clase%207.pptx) | Singleton, Factory Method, Builder. |
| [Clase 8 – Patrones estructurales](../Clases/Clase%208.pptx) | Adapter, Facade, Decorator y Proxy. |
| [Clase 9 – Patrones de comportamiento](../Clases/Clase%209.pptx) | Strategy, State, Observer y Command. |
| [Clase 10 – Aplicación de patrones en los frameworks](../Clases/Clase%2010.pptx) | MVC, Repository e inyección de dependencias; refactorización hacia patrones. |
| [Guía 5 – Patrón Strategy paso a paso en C#](../guias/Gu%C3%ADa%205%20-%20Patr%C3%B3n%20Strategy%20paso%20a%20paso%20en%20C%23.pdf) | Ejemplo completo de pasar del código "antes" al código con patrón. |
| Catálogo en español: <https://refactoring.guru/es/design-patterns> | Consulta de cada patrón con diagrama y ejemplo. |

## Cómo prepararse para la Valoración 02

Es práctica, individual y en el laboratorio. El docente entrega un programa que funciona pero tiene
problemas de diseño, así que el programa no se publica aquí. Para llegar preparado:

1. Resuelva los tres casos de la Actividad 02: la valoración tiene la misma forma (identificar, reorganizar,
   demostrar y defender).
2. Repase la tabla de síntomas de la Unidad 3: condicionales por tipo que crecen, `new` de clases concretas
   repartido, clases que conocen a demasiadas otras, objetos duplicados que deberían ser uno.
3. Practique el orden de trabajo: primero ejecute el programa y guarde la salida; después cambie el diseño;
   al final vuelva a ejecutar y compare. Así demuestra que sigue funcionando.
4. Guarde el código "antes" sin tocar: el informe pide el antes y el después.
5. Ensaye la defensa oral: qué problema había, por qué ese patrón y no otro, y qué cambio futuro queda más
   barato.
