# Actividad 02 – Casos de implementación

Material de apoyo del criterio 2. Estos son los **tres casos** que pide la consigna de la
[Actividad 02](../../05-actividades.md#2-actividad-02).

## Qué hay que hacer con cada caso

1. Identificar el problema de diseño que presenta el código.
2. Elegir el patrón que lo resuelve y justificar la elección. **Cada caso se resuelve con un patrón distinto.**
3. Implementar la solución y demostrar que funciona (captura de la ejecución).
4. Dibujar el diagrama de clases de la solución.

El código de partida está en C#, igual que la Guía 5. Cada caso funciona tal como está: el problema no es
que falle, sino lo que cuesta cambiarlo. La sección "Cambio que debe soportar" es la prueba de que el patrón
quedó bien aplicado.

Para crear el proyecto de cada caso:

```
dotnet new console -n Caso1
dotnet run --project Caso1
```

Material para consultar:

- [Presentación de la Unidad 3 – Patrones de diseño](../Presentaciones/Unidad%203%20-%20Patrones%20de%20dise%C3%B1o.pdf):
  la tabla "Identificación del problema" relaciona síntomas del código con patrones.
- [Guía 5 – Patrón Strategy paso a paso en C#](../guias/Gu%C3%ADa%205%20-%20Patr%C3%B3n%20Strategy%20paso%20a%20paso%20en%20C%23.pdf):
  ejemplo completo de cómo pasar del código "antes" al código con patrón.
- Catálogo de patrones en español: <https://refactoring.guru/es/design-patterns>

---

## Caso 1. La configuración de la farmacia

Una farmacia tiene un sistema de ventas. El nombre de la sucursal y el porcentaje de impuesto se leen de la
configuración. Cada módulo crea su propio objeto de configuración.

```csharp
public class Configuracion
{
    public string Sucursal { get; set; } = "Central";
    public decimal Impuesto { get; set; } = 0.13m;

    public Configuracion()
    {
        Console.WriteLine("Leyendo configuración del disco...");
    }
}

public class ModuloVentas
{
    private readonly Configuracion config = new Configuracion();

    public decimal TotalConImpuesto(decimal importe) => importe * (1 + config.Impuesto);
}

public class ModuloReportes
{
    private readonly Configuracion config = new Configuracion();

    public string Encabezado() => $"Sucursal {config.Sucursal} - impuesto {config.Impuesto:P0}";
}

public class ModuloAdministracion
{
    private readonly Configuracion config = new Configuracion();

    public void CambiarImpuesto(decimal nuevo) => config.Impuesto = nuevo;
}
```

```csharp
// Program.cs
var ventas = new ModuloVentas();
var reportes = new ModuloReportes();
var administracion = new ModuloAdministracion();

administracion.CambiarImpuesto(0.15m);

Console.WriteLine(reportes.Encabezado());
Console.WriteLine(ventas.TotalConImpuesto(100m));
```

**Qué se observa.** El mensaje "Leyendo configuración del disco..." aparece tres veces. El administrador
cambia el impuesto a 15 %, pero el reporte y la venta siguen usando 13 %.

**Cambio que debe soportar.** Después de su solución, la configuración se lee una sola vez y el cambio hecho
desde administración se ve en ventas y en reportes, sin que un módulo tenga que avisarle al otro.

---

## Caso 2. Los avisos del consultorio

Un consultorio médico avisa a sus pacientes la fecha de su cita. Empezó con correo electrónico, luego se
agregó SMS y después WhatsApp.

```csharp
public class ServicioCitas
{
    public void ConfirmarCita(string paciente, string contacto, string canal)
    {
        string mensaje = $"Estimado/a {paciente}, su cita fue confirmada.";

        if (canal == "correo")
        {
            Console.WriteLine($"Conectando al servidor de correo...");
            Console.WriteLine($"Correo a {contacto}: {mensaje}");
        }
        else if (canal == "sms")
        {
            string corto = mensaje.Length > 40 ? mensaje.Substring(0, 40) : mensaje;
            Console.WriteLine($"SMS a {contacto}: {corto}");
        }
        else if (canal == "whatsapp")
        {
            Console.WriteLine($"WhatsApp a +591{contacto}: {mensaje}");
        }
    }

    public void CancelarCita(string paciente, string contacto, string canal)
    {
        string mensaje = $"Estimado/a {paciente}, su cita fue cancelada.";

        if (canal == "correo")
        {
            Console.WriteLine($"Conectando al servidor de correo...");
            Console.WriteLine($"Correo a {contacto}: {mensaje}");
        }
        else if (canal == "sms")
        {
            string corto = mensaje.Length > 40 ? mensaje.Substring(0, 40) : mensaje;
            Console.WriteLine($"SMS a {contacto}: {corto}");
        }
        else if (canal == "whatsapp")
        {
            Console.WriteLine($"WhatsApp a +591{contacto}: {mensaje}");
        }
    }
}
```

```csharp
// Program.cs
var servicio = new ServicioCitas();
servicio.ConfirmarCita("Ana Rojas", "ana@correo.com", "correo");
servicio.ConfirmarCita("Luis Vaca", "70012345", "sms");
servicio.CancelarCita("Marta Suárez", "76054321", "whatsapp");
servicio.ConfirmarCita("Pedro Justiniano", "pedro_j", "telegram");
```

**Qué se observa.** La decisión de qué canal usar y la forma de enviar por cada canal están mezcladas
dentro del servicio de citas, y repetidas en cada método. Con el canal "telegram" no se envía nada y nadie
se entera.

**Cambio que debe soportar.** Agregar el canal Telegram sin modificar `ConfirmarCita` ni `CancelarCita`.
Un canal que no existe debe producir un error claro. `ServicioCitas` no debe contener `new` de ningún canal
concreto ni saber cómo se envía por cada uno.

---

## Caso 3. El stock de la ferretería

Una ferretería registra las ventas en su inventario. Cuando el stock de un producto baja del mínimo, hay que
avisar al área de compras. Después pidieron que también se actualice el panel del gerente, y luego que se
escriba en la bitácora.

```csharp
public class AreaCompras
{
    public void PedirReposicion(string producto, int stock)
        => Console.WriteLine($"[Compras] Pedir reposición de {producto} (quedan {stock})");
}

public class PanelGerente
{
    public void MostrarAlerta(string producto, int stock)
        => Console.WriteLine($"[Panel] Alerta: {producto} con stock {stock}");
}

public class Bitacora
{
    public void Escribir(string texto)
        => Console.WriteLine($"[Bitácora] {DateTime.Now:HH:mm} {texto}");
}

public class Producto
{
    private readonly AreaCompras compras = new AreaCompras();
    private readonly PanelGerente panel = new PanelGerente();
    private readonly Bitacora bitacora = new Bitacora();

    public string Nombre { get; }
    public int Stock { get; private set; }
    public int StockMinimo { get; }

    public Producto(string nombre, int stock, int stockMinimo)
    {
        Nombre = nombre;
        Stock = stock;
        StockMinimo = stockMinimo;
    }

    public void Vender(int cantidad)
    {
        Stock -= cantidad;

        if (Stock < StockMinimo)
        {
            compras.PedirReposicion(Nombre, Stock);
            panel.MostrarAlerta(Nombre, Stock);
            bitacora.Escribir($"Stock bajo de {Nombre}: {Stock}");
        }
    }
}
```

```csharp
// Program.cs
var cemento = new Producto("Cemento 50 kg", stock: 12, stockMinimo: 10);
cemento.Vender(1);
cemento.Vender(3);
```

**Qué se observa.** La clase `Producto` conoce a todas las áreas que quieren enterarse del stock bajo. Cada
área nueva obliga a abrir y modificar `Producto`, y no hay forma de que un área deje de recibir el aviso.

**Cambio que debe soportar.** Agregar un aviso al proveedor por correo sin modificar la clase `Producto`.
Además, el panel del gerente debe poder dejar de recibir avisos mientras el programa está en ejecución.

---

## Qué debe contener el informe

Por cada caso:

| Parte | Contenido | Rúbrica |
|---|---|---|
| Problema | Qué problema de diseño tiene el código y qué síntoma lo delata. | 3 puntos (junto con la justificación) |
| Patrón | Cuál eligió y por qué ese y no otro. | |
| Solución | Código relevante y captura de la ejecución, incluido el "cambio que debe soportar". | 4 puntos |
| Diagrama | Diagrama de clases de la solución. | 2 puntos |

El informe va en PDF con formato APA 7 (1 punto), nombrado `nombre.apellido.pdf`, con el enlace al
repositorio donde está el código de los tres casos.

Preguntas frecuentes:

- **¿Puedo usar otro lenguaje?** Consulte al docente. El código de partida está en C#.
- **¿Puedo usar el mismo patrón en dos casos?** No: la consigna pide un patrón distinto en cada uno.
- **¿Hay una sola respuesta correcta por caso?** No necesariamente. Se evalúa que el patrón sea acorde al
  problema y que la elección esté justificada.
