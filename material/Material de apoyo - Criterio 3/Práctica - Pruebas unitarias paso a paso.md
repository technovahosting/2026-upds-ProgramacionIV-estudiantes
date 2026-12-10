# Práctica: pruebas unitarias paso a paso

**Programación IV · Unidad 4 – Calidad de sistemas · Clase 12 · Criterio 3**
Docente: David Serrudo Terrazas

| Dato | Valor |
|---|---|
| Tiempo estimado | 90 minutos |
| Modalidad | Individual en el laboratorio; el Paso 10 se hace con el equipo del proyecto |
| Herramientas | SDK de .NET (8 o superior), una terminal y un editor (Visual Studio Code o Visual Studio) |
| Sirve para | [Actividad 03](../../05-actividades.md#3-actividad-03) y [Entregable final](../../05-actividades.md#7-entregable-final) |

Este documento acompaña a la
[Guía 6 – Pruebas unitarias automatizadas con xUnit](../guias/Gu%C3%ADa%206%20-%20Pruebas%20unitarias%20automatizadas%20con%20xUnit.pdf).
La guía muestra los pasos; aquí se explica **por qué** se hace cada uno, qué debes ver en pantalla y qué
hacer cuando algo no sale. No necesitas tener terminada la Guía 5: el Paso 1 crea el código desde cero.

## Contenido

- [Parte A. Lo que debes entender antes de escribir código](#parte-a-lo-que-debes-entender-antes-de-escribir-código)
- [Parte B. La práctica paso a paso](#parte-b-la-práctica-paso-a-paso)
- [Parte C. Si algo sale mal](#parte-c-si-algo-sale-mal)
- [Parte D. Qué debes entregar](#parte-d-qué-debes-entregar)

---

## Parte A. Lo que debes entender antes de escribir código

### ¿Qué es una prueba unitaria?

Es un **pequeño programa que comprueba otro programa**. Llama a una pieza de tu código (un método), le da
datos conocidos y compara el resultado con el que tú sabes que es correcto. Si coinciden, la prueba **pasa**
(verde); si no, **falla** (rojo) y te dice qué esperaba y qué obtuvo.

"Unitaria" significa que prueba **una sola pieza, aislada**: un método de una clase, sin base de datos, sin
pantalla y sin red. Por eso se ejecuta en milisegundos.

### ¿Por qué no basta con probar a mano?

| Probar a mano | Prueba automatizada |
|---|---|
| Ejecutas el programa, escribes datos y miras el resultado. | Escribes la comprobación una vez y la computadora la repite. |
| Cada vez que cambias el código hay que repetir todo. | Un comando (`dotnet test`) repite todas las pruebas en segundos. |
| Te cansas y dejas de probar lo que "ya funcionaba". | Te avisa si un cambio nuevo rompió algo que antes funcionaba. |
| No queda evidencia. | La salida del comando es la evidencia para tu informe. |

### Las tres partes de toda prueba

Toda prueba unitaria tiene la misma forma. Apréndela una vez y la usarás en cualquier lenguaje:

| Parte | Qué haces | En el ejemplo |
|---|---|---|
| **1. Preparar** | Creas los objetos y los datos. | `var venta = new Venta(new DescuentoMayorista());` |
| **2. Actuar** | Llamas al método que quieres probar. | `var total = venta.Total(200m);` |
| **3. Comprobar** | Comparas el resultado con el esperado. | `Assert.Equal(180m, total);` |

En inglés lo encontrarás como *Arrange, Act, Assert* (AAA).

### Vocabulario mínimo de xUnit

xUnit es la herramienta de pruebas que usaremos en C#.

| Elemento | Qué significa |
|---|---|
| `[Fact]` | "Esto es una prueba" con un solo caso. |
| `[Theory]` + `[InlineData(...)]` | La misma prueba repetida con varios datos; cada `InlineData` cuenta como una prueba. |
| `Assert.Equal(esperado, obtenido)` | Comprueba que dos valores son iguales. **Primero va el esperado.** |
| `Assert.True(condición)` | Comprueba que una condición se cumple. |
| `Assert.Throws<TipoDeError>(...)` | Comprueba que el código rechaza un dato inválido lanzando ese error. |
| `dotnet test` | Compila y ejecuta todas las pruebas de la solución. |

### Qué vamos a probar

Un módulo de ventas con una regla de negocio sencilla: el total depende del tipo de cliente.

| Cliente | Descuento | Compra de 200 Bs paga |
|---|---|---|
| Normal | 0 % | 200 Bs |
| Mayorista | 10 % | 180 Bs |
| Estudiante | 5 % | 190 Bs |

Esta tabla es importante: **antes de escribir una prueba debes saber cuál es el resultado correcto**. Si no
puedes calcularlo a mano, todavía no puedes probarlo.

---

## Parte B. La práctica paso a paso

Escribe todos los comandos en una terminal (PowerShell o la terminal de Visual Studio Code). Marca cada
paso cuando veas el resultado indicado en **Debes ver**.

### Paso 0. Verifica tu equipo

```powershell
dotnet --version
```

**Debes ver** un número de versión, por ejemplo `10.0.403`. Sirve cualquier versión 8 o superior.

Si aparece "dotnet no se reconoce como un comando", instala el SDK de .NET desde
<https://dotnet.microsoft.com/download> y abre una terminal nueva.

- [ ] Tengo el SDK de .NET instalado.

### Paso 1. Crea la solución con el código que vamos a probar

> Si ya tienes la solución `Ventas` de la Guía 5 funcionando, entra a esa carpeta y pasa al Paso 2.

Elige una carpeta de trabajo (por ejemplo `C:\proyectos`) y ejecuta:

```powershell
mkdir Ventas
cd Ventas
dotnet new sln -n Ventas
dotnet new console -n Ventas.App
dotnet sln add Ventas.App
```

Qué hace cada comando:

| Comando | Para qué |
|---|---|
| `dotnet new sln` | Crea la **solución**: el contenedor que agrupa varios proyectos. |
| `dotnet new console` | Crea el proyecto `Ventas.App`, donde vive el código del sistema. |
| `dotnet sln add` | Registra el proyecto dentro de la solución. |

> Con .NET 10 el archivo de la solución se llama `Ventas.slnx`; con versiones anteriores, `Ventas.sln`.
> Los dos funcionan igual.

Ahora crea dos archivos dentro de la carpeta `Ventas.App`.

**`Ventas.App/Descuentos.cs`**

```csharp
namespace Ventas.App;

// La estrategia: todas las formas de descuento cumplen este contrato.
public interface IDescuento
{
    decimal Aplicar(decimal importe);
}

public class SinDescuento : IDescuento
{
    public decimal Aplicar(decimal importe) => importe;
}

public class DescuentoMayorista : IDescuento
{
    public decimal Aplicar(decimal importe) => importe * 0.90m;
}

public class DescuentoEstudiante : IDescuento
{
    public decimal Aplicar(decimal importe) => importe * 0.95m;
}
```

**`Ventas.App/Venta.cs`**

```csharp
namespace Ventas.App;

// El contexto: no sabe qué descuento usa, solo le pide que se aplique.
public class Venta
{
    private readonly IDescuento descuento;

    public Venta(IDescuento descuento)
    {
        this.descuento = descuento;
    }

    public decimal Total(decimal importe)
    {
        return descuento.Aplicar(importe);
    }
}
```

Reemplaza el contenido de **`Ventas.App/Program.cs`**:

```csharp
using Ventas.App;

decimal importe = 200m;

var ventas = new Dictionary<string, Venta>
{
    ["Cliente normal"] = new Venta(new SinDescuento()),
    ["Mayorista"] = new Venta(new DescuentoMayorista()),
    ["Estudiante"] = new Venta(new DescuentoEstudiante()),
};

Console.WriteLine($"Importe de la compra: {importe} Bs");
foreach (var (cliente, venta) in ventas)
{
    Console.WriteLine($"{cliente,-15} paga {venta.Total(importe)} Bs");
}
```

Ejecuta el programa:

```powershell
dotnet run --project Ventas.App
```

**Debes ver:**

```text
Importe de la compra: 200 Bs
Cliente normal  paga 200 Bs
Mayorista       paga 180,00 Bs
Estudiante      paga 190,00 Bs
```

Esto que acabas de hacer es **probar a mano**: ejecutaste, miraste y comparaste con la tabla. En los pasos
siguientes la computadora hará esa comparación por ti.

- [ ] El programa muestra los tres totales correctos.

### Paso 2. Agrega el proyecto de pruebas

Desde la carpeta `Ventas` (la que contiene el archivo de la solución):

```powershell
dotnet new xunit -n Ventas.Pruebas
dotnet sln add Ventas.Pruebas
dotnet add Ventas.Pruebas reference Ventas.App
```

| Comando | Para qué |
|---|---|
| `dotnet new xunit` | Crea un proyecto **separado** solo para pruebas, con xUnit ya instalado. |
| `dotnet sln add` | Lo registra en la solución. |
| `dotnet add ... reference` | Le da permiso al proyecto de pruebas para **usar las clases** de `Ventas.App`. |

Las pruebas van en un proyecto aparte porque no forman parte del sistema que recibe el cliente: son la
herramienta con la que tú verificas el sistema.

**Debes ver** tres mensajes: la plantilla "Proyecto de prueba de xUnit" se creó correctamente, se agregó el
proyecto a la solución y se agregó la referencia. La primera vez puede tardar porque descarga xUnit de
internet.

Tu carpeta queda así:

```text
Ventas/
├── Ventas.slnx            (o Ventas.sln)
├── Ventas.App/            ← el sistema
│   ├── Descuentos.cs
│   ├── Program.cs
│   └── Venta.cs
└── Ventas.Pruebas/        ← las pruebas
    ├── UnitTest1.cs
    └── Ventas.Pruebas.csproj
```

- [ ] Tengo las dos carpetas de proyecto dentro de `Ventas`.

### Paso 3. Escribe tu primera prueba

Borra el archivo `Ventas.Pruebas/UnitTest1.cs` (es un ejemplo vacío) y crea
**`Ventas.Pruebas/VentaPruebas.cs`** con una sola prueba:

```csharp
using Ventas.App;

namespace Ventas.Pruebas;

public class VentaPruebas
{
    [Fact]
    public void Cliente_normal_paga_el_importe_completo()
    {
        // Preparar
        var venta = new Venta(new SinDescuento());

        // Actuar
        var total = venta.Total(200m);

        // Comprobar
        Assert.Equal(200m, total);
    }
}
```

Léela línea por línea:

- `using Ventas.App;` permite usar las clases `Venta` y `SinDescuento`.
- `[Fact]` le dice a xUnit que este método es una prueba. Sin esa marca, no se ejecuta.
- El **nombre** describe el comportamiento esperado en palabras: cuando la prueba falle, el nombre te dirá
  qué regla se rompió.
- `200m`: la `m` indica que el número es `decimal`, el tipo adecuado para dinero.
- `Assert.Equal(200m, total)`: primero el valor esperado, después el obtenido.

Ejecuta:

```powershell
dotnet test
```

**Debes ver** al final una línea parecida a esta:

```text
Correctas! - Con error:     0, Superado:     1, Omitido:     0, Total:     1, Duración: 156 ms - Ventas.Pruebas.dll (net10.0)
```

Lo que importa de esa línea: `Con error: 0` y `Superado: 1`. Si la salida de tu equipo tiene otro formato o
está en inglés (`Passed!`, `Failed: 0, Passed: 1`), los datos son los mismos.

- [ ] Mi primera prueba pasa.

### Paso 4. Completa las pruebas de los tres tipos de cliente

Agrega estas pruebas **dentro de la clase** `VentaPruebas`, debajo de la primera:

```csharp
    [Fact]
    public void Mayorista_recibe_10_por_ciento()
    {
        var venta = new Venta(new DescuentoMayorista());

        var total = venta.Total(200m);

        Assert.Equal(180m, total);
    }

    [Fact]
    public void Estudiante_recibe_5_por_ciento()
    {
        var venta = new Venta(new DescuentoEstudiante());

        var total = venta.Total(200m);

        Assert.Equal(190m, total);
    }
```

Observa que las tres partes siguen ahí aunque ya no estén los comentarios: una línea en blanco separa
preparar, actuar y comprobar.

Ejecuta `dotnet test`. **Debes ver** `Con error: 0, Superado: 3, Total: 3`.

- [ ] Tengo tres pruebas en verde.

### Paso 5. Prueba varios datos con una sola prueba

Una regla no se comprueba con un solo número. ¿El 10 % funciona también con 100, con 50 y con 0? En lugar de
copiar la prueba tres veces, usa `[Theory]`:

```csharp
    [Theory]
    [InlineData(100, 90)]
    [InlineData(50, 45)]
    [InlineData(0, 0)]
    public void Mayorista_con_varios_importes(decimal importe, decimal esperado)
    {
        var venta = new Venta(new DescuentoMayorista());

        Assert.Equal(esperado, venta.Total(importe));
    }
```

Cada `[InlineData(importe, esperado)]` entrega un juego de datos a los parámetros del método. El caso
`(0, 0)` es un **valor límite**: los defectos suelen esconderse en los extremos (cero, vacío, máximo).

Ejecuta `dotnet test`. **Debes ver** `Con error: 0, Superado: 6, Total: 6`: tres `[Fact]` más los tres
casos de la `[Theory]`.

- [ ] Tengo seis pruebas en verde.

### Paso 6. Provoca un defecto y mira cómo lo detecta la prueba

Simula un error de programación. En `Ventas.App/Descuentos.cs` cambia el factor del mayorista de `0.90m` a
`0.80m`:

```csharp
    public decimal Aplicar(decimal importe) => importe * 0.80m;
```

Ejecuta `dotnet test`. **Debes ver** pruebas en rojo. Busca este bloque en la salida:

```text
  Con error Ventas.Pruebas.VentaPruebas.Mayorista_recibe_10_por_ciento [< 1 ms]
  Mensaje de error:
   Assert.Equal() Failure: Values differ
Expected: 180
Actual:   160,00
  Seguimiento de la pila:
     at Ventas.Pruebas.VentaPruebas.Mayorista_recibe_10_por_ciento() in C:\proyectos\Ventas\Ventas.Pruebas\VentaPruebas.cs:line 27

Con error! - Con error:     3, Superado:     3, Omitido:     0, Total:     6, Duración: 343 ms - Ventas.Pruebas.dll (net10.0)
```

Cómo leer un fallo:

| Dato del mensaje | Qué te dice |
|---|---|
| Nombre de la prueba | Qué regla se rompió: el mayorista ya no recibe 10 %. |
| `Expected: 180` | Lo que debía dar según la regla del negocio. |
| `Actual: 160,00` | Lo que el código calculó realmente. |
| `line 27` | La línea de la **prueba** que falló (no la del defecto). |

Responde en tu cuaderno antes de seguir:

1. ¿Cuántas pruebas fallaron y cuáles? ¿Por qué `Mayorista_con_varios_importes(importe: 0, esperado: 0)` no
   falló aunque el código está mal?
2. Con el dato "esperaba 180 y obtuvo 160", ¿en qué clase buscarías el defecto?

Toma una captura de la salida en rojo: la necesitarás como evidencia.

- [ ] Vi fallar las pruebas y entendí el mensaje.

### Paso 7. Corrige y vuelve a probar

Devuelve el factor a `0.90m`, guarda y ejecuta `dotnet test`. **Debes ver** otra vez seis pruebas correctas.

Ahora registra lo ocurrido, igual que en un equipo de desarrollo:

| Código | Caso que lo encontró | Descripción | Gravedad | Causa | Corrección | Resultado de volver a probar |
|---|---|---|---|---|---|---|
| D-01 | `Mayorista_recibe_10_por_ciento` | El mayorista recibe 20 % de descuento en lugar de 10 %. | Alta | Factor mal escrito (0.80) en `DescuentoMayorista`. | Factor corregido a 0.90. | 6 de 6 pruebas superadas. |

> Una prueba que nunca viste fallar no demuestra nada. Provocar el defecto confirma que la prueba vigila de
> verdad esa regla.

- [ ] Las seis pruebas vuelven a pasar y registré el defecto D-01.

### Paso 8. Agrega una regla nueva con sus pruebas

El negocio pide un descuento de **15 % para jubilados**. Primero calcula a mano el resultado esperado: una
compra de 200 Bs debe pagar 170 Bs.

Agrega la clase al final de `Ventas.App/Descuentos.cs`:

```csharp
public class DescuentoJubilado : IDescuento
{
    public decimal Aplicar(decimal importe) => importe * 0.85m;
}
```

Y sus pruebas en `VentaPruebas.cs`:

```csharp
    [Fact]
    public void Jubilado_recibe_15_por_ciento()
    {
        var venta = new Venta(new DescuentoJubilado());

        var total = venta.Total(200m);

        Assert.Equal(170m, total);
    }

    [Theory]
    [InlineData(100, 85)]
    [InlineData(0, 0)]
    public void Jubilado_con_varios_importes(decimal importe, decimal esperado)
    {
        var venta = new Venta(new DescuentoJubilado());

        Assert.Equal(esperado, venta.Total(importe));
    }
```

Ejecuta `dotnet test`. **Debes ver** `Con error: 0, Superado: 9, Total: 9`.

Fíjate en lo que ganaste: las seis pruebas anteriores también se ejecutaron y confirman que agregar al
jubilado **no rompió** nada de lo que ya funcionaba. Eso se llama prueba de regresión.

- [ ] Tengo nueve pruebas en verde.

### Paso 9. Prueba un dato inválido

¿Qué debe pasar si alguien registra una venta con importe **negativo**? Hoy el sistema lo acepta y devuelve
un total negativo. Es una decisión de negocio; en esta práctica decidimos que **debe rechazarse con un
error**.

Esta vez escribe **primero la prueba**, en `VentaPruebas.cs`:

```csharp
    [Fact]
    public void Importe_negativo_se_rechaza()
    {
        var venta = new Venta(new SinDescuento());

        Assert.Throws<ArgumentOutOfRangeException>(() => venta.Total(-50m));
    }
```

`Assert.Throws` comprueba que el código de adentro **lanza** el error indicado. Si no lo lanza, la prueba
falla.

Ejecuta `dotnet test`. **Debes ver** la prueba en rojo, porque la validación todavía no existe:

```text
  Con error Ventas.Pruebas.VentaPruebas.Importe_negativo_se_rechaza [14 ms]
  Mensaje de error:
   Assert.Throws() Failure: No exception was thrown
Expected: typeof(System.ArgumentOutOfRangeException)

Con error! - Con error:     1, Superado:     9, Omitido:     0, Total:    10, Duración: 161 ms - Ventas.Pruebas.dll (net10.0)
```

Ahora programa la validación en `Ventas.App/Venta.cs`:

```csharp
    public decimal Total(decimal importe)
    {
        if (importe < 0)
        {
            throw new ArgumentOutOfRangeException(nameof(importe), "El importe no puede ser negativo.");
        }

        return descuento.Aplicar(importe);
    }
```

Ejecuta `dotnet test`. **Debes ver** `Con error: 0, Superado: 10, Total: 10`.

Acabas de trabajar en el orden **rojo → verde**: primero la prueba que falla, después el código que la hace
pasar. Así sabes que la prueba sirve y que el código hace exactamente lo que se pidió.

Registra este segundo defecto (D-02: "El sistema acepta ventas con importe negativo") en tu tabla.

Comandos útiles a partir de ahora:

| Comando | Para qué |
|---|---|
| `dotnet test` | Ejecuta todas las pruebas. |
| `dotnet test --filter Jubilado` | Ejecuta solo las pruebas cuyo nombre contiene "Jubilado" (aquí, 3). |
| `dotnet test --logger "console;verbosity=normal"` | Muestra el nombre y el resultado de cada prueba; buena captura para el informe. |

- [ ] Tengo diez pruebas en verde y dos defectos registrados.

### Paso 10. Llévalo al proyecto de tu equipo

Lo anterior fue el ejercicio. La [Actividad 03](../../05-actividades.md#3-actividad-03) pide lo mismo sobre
**su** sistema: diez casos de prueba diseñados y al menos cinco automatizados.

**1. Elige qué probar.** Busca en tu proyecto métodos con **reglas o cálculos**, que reciban datos y
devuelvan un resultado:

| Buen candidato para prueba unitaria | Mal candidato (requiere otro tipo de prueba) |
|---|---|
| Calcular un total, un descuento, un impuesto, una multa. | Que un botón se vea bien en el celular. |
| Validar un dato: fecha pasada, cantidad en cero, correo sin @. | Que la consulta a la base de datos sea rápida. |
| Decidir un estado: "sin stock", "reserva vencida", "aprobado". | Que el sistema completo funcione publicado. |

Si la regla está escrita dentro de un controlador o mezclada con la base de datos, sácala primero a un método
o clase aparte (como `Venta`): así se puede probar aislada.

**2. Diseña los casos en una tabla** antes de programar, con la
[plantilla del plan de calidad](Plantillas%20del%20plan%20de%20calidad.md). Para cada regla escribe tres
tipos de caso:

| Tipo de caso | Ejemplo en una reserva |
|---|---|
| Dato válido | Fecha de mañana, 2 personas → se guarda. |
| Dato inválido | Fecha de ayer → se rechaza con mensaje. |
| Valor límite | 0 personas; el máximo de personas permitido; el máximo más uno. |

**3. Automatiza al menos cinco.** Cada fila de la tabla se convierte en una prueba:

| Columna del caso de prueba | Parte de la prueba |
|---|---|
| Condición previa y datos de entrada | Preparar |
| Pasos | Actuar |
| Resultado esperado | Comprobar (`Assert`) |

**4. Ejecuta, captura y registra** los defectos que aparezcan, con su corrección y el resultado de volver a
probar.

**¿Tu proyecto está en Laravel?** La idea es idéntica; cambia la herramienta (PHPUnit):

| En C# con xUnit | En Laravel con PHPUnit |
|---|---|
| `dotnet new xunit -n Ventas.Pruebas` | `php artisan make:test VentaTest --unit` |
| `[Fact]` | Método cuyo nombre empieza con `test_` |
| `Assert.Equal(180m, total)` | `$this->assertEquals(180, $total)` |
| `Assert.Throws<...>(...)` | `$this->expectException(...)` antes de actuar |
| `dotnet test` | `php artisan test` |

- [ ] Mi equipo tiene diez casos diseñados y cinco pruebas automatizadas en verde.

---

## Parte C. Si algo sale mal

| Lo que ves | Causa probable | Solución |
|---|---|---|
| `dotnet` no se reconoce como un comando. | El SDK no está instalado o la terminal es anterior a la instalación. | Instala el SDK y abre una terminal nueva. |
| `El nombre del tipo o del espacio de nombres 'Ventas' no se encontró` (CS0246). | Falta la referencia entre proyectos o el `using`. | Ejecuta `dotnet add Ventas.Pruebas reference Ventas.App` y revisa que el archivo empiece con `using Ventas.App;`. |
| `'Venta' no es accesible debido a su nivel de protección` (CS0122). | La clase no es `public`. | Declara la clase como `public class`. |
| `dotnet test` dice que no encontró pruebas o el total es 0. | Falta `[Fact]`, la clase de pruebas no es `public`, o estás en otra carpeta. | Revisa las marcas y ejecuta el comando desde la carpeta de la solución. |
| El total de pruebas es menor al esperado. | Una prueba quedó fuera de las llaves de la clase o sin `[Fact]`. | Revisa llaves y marcas. |
| La prueba falla por decimales raros (esperaba `180` y obtuvo `179,99999`). | Usaste `double` en lugar de `decimal`. | Usa `decimal` y la letra `m` en los números de dinero. |
| Aparece la advertencia `NU1900` en amarillo. | No pudo consultar internet para revisar los paquetes. | Es solo un aviso: las pruebas se ejecutan igual. |
| El primer `dotnet test` o `dotnet new xunit` tarda mucho. | Está descargando paquetes de internet. | Espera; las siguientes ejecuciones son rápidas. Sin internet no se puede crear el proyecto de pruebas. |
| Cambié el código y la prueba sigue igual. | No guardaste el archivo. | Guarda (Ctrl + S) y vuelve a ejecutar. |

---

## Parte D. Qué debes entregar

**De la práctica (individual):**

- [ ] Código de la solución `Ventas` con el proyecto `Ventas.Pruebas` en tu repositorio.
- [ ] Captura de `dotnet test` en rojo (Paso 6) y captura con las diez pruebas en verde (Paso 9).
- [ ] Tabla de defectos con D-01 y D-02.
- [ ] Respuestas a las dos preguntas del Paso 6.

**Para la Actividad 03 (equipo):** lo del Paso 10, dentro del informe del plan de calidad. Revisa la
[lista de comprobación de la Actividad 03](README.md#lista-de-comprobación-de-la-actividad-03).

### Comprueba que aprendiste

Deberías poder responder sin mirar el documento:

1. ¿Qué comprueba una prueba unitaria y por qué debe estar aislada?
2. ¿Cuáles son las tres partes de una prueba?
3. ¿Qué diferencia hay entre `[Fact]` y `[Theory]`?
4. ¿Por qué conviene ver fallar una prueba al menos una vez?
5. ¿Qué es un valor límite? Da un ejemplo de tu proyecto.
