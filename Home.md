Guía para el Proyecto de Ventas de Zapatos wiki!
Página Principal (Home.md)
# Gestión de Ventas de Zapatos

Bienvenido a la wiki del proyecto de gestión de ventas de zapatos. Este proyecto gestiona las ventas diarias de tres marcas de zapatos: Adidas, Nike y Puma. Permite almacenar las ventas diarias y calcular el total de ventas por día para cada marca, además de ofrecer una interfaz gráfica para consultar las ventas.

## Clases Principales

- **[VentaDia](VentaDia.md)**: Clase que representa las ventas de un día específico.
- **[ListZapatos](ListZapatos.md)**: Clase que gestiona una lista de ventas diarias.
- **[Form1](Form1.md)**: Formulario principal para ingresar datos de ventas.
- **[Form2](Form2.md)**: Formulario secundario para visualizar y filtrar ventas.

## Cómo Usar

1. **Ingresar Datos**: Utiliza `Form1` para ingresar las ventas diarias.
2. **Visualizar Datos**: Utiliza `Form2` para ver y filtrar las ventas por marca.
3. **Cálculos Automáticos**: El sistema calcula automáticamente el total de ventas por día.

Página de la Clase VentaDia (VentaDia.md)
# Clase VentaDia

La clase `VentaDia` representa las ventas de un día específico para las marcas Adidas, Nike y Puma.

## Propiedades

- `Dia`: Día de la semana.
- `Adidas`: Cantidad de zapatos Adidas vendidos.
- `Nike`: Cantidad de zapatos Nike vendidos.
- `Puma`: Cantidad de zapatos Puma vendidos.
- `PrecioAdidas`: Precio unitario de los zapatos Adidas.
- `PrecioNike`: Precio unitario de los zapatos Nike.
- `PrecioPuma`: Precio unitario de los zapatos Puma.

## Métodos

- `CalcularTotalVentas()`: Calcula el total de ventas del día.
- `ToString()`: Devuelve una representación en cadena de las ventas del día.

## Ejemplo de Uso

```csharp
VentaDia venta = new VentaDia("Lunes", 10, 5, 3, 120.50m, 150.00m, 100.00m);
Console.WriteLine(venta.ToString());
Console.WriteLine("Total Ventas: " + venta.CalcularTotalVentas().ToString("C"));


#### **Página de la Clase `ListZapatos` (`ListZapatos.md`)**
```markdown
# Clase ListZapatos

La clase `ListZapatos` gestiona una lista de ventas diarias.

## Propiedades

- `ventasSemana`: Lista de objetos `VentaDia`.

## Métodos

- `AgregarVenta(VentaDia venta)`: Agrega una venta a la lista.
- `ObtenerVentas()`: Devuelve todas las ventas.
- `FiltrarVentasPorMarca(string marca)`: Filtra las ventas por marca.

## Ejemplo de Uso

```csharp
ListZapatos lista = new ListZapatos();
lista.AgregarVenta(new VentaDia("Lunes", 10, 5, 3, 120.50m, 150.00m, 100.00m));
var ventasNike = lista.FiltrarVentasPorMarca("nike");


Página de Form1 (Form1.md)
#### 
```markdown
# Formulario Principal (Form1)

El formulario `Form1` permite al usuario ingresar las ventas diarias de zapatos.

## Funcionalidades

- Selección del día de la semana.
- Ingreso de cantidades vendidas y precios unitarios para Adidas, Nike y Puma.
- Botón para guardar los datos.
- Botón para avanzar al formulario `Form2`.

## Ejemplo de Uso

1. Selecciona un día de la semana.
2. Ingresa las cantidades y precios.
3. Haz clic en "Guardar" para almacenar los datos.
4. Haz clic en "Siguiente" para ver las ventas en `Form2`.

Página de Form2 (Form2.md)


# Formulario Secundario (Form2)

El formulario `Form2` permite visualizar y filtrar las ventas por marca.

## Funcionalidades

- Visualización de todas las ventas en un `DataGridView`.
- Filtrado de ventas por marca (Adidas, Nike, Puma).
- Botón para regresar al formulario principal (`Form1`).
- Botón para salir de la aplicación.

## Ejemplo de Uso

1. Utiliza los botones para filtrar las ventas por marca.
2. Haz clic en "Todos" para ver todas las ventas.
3. Haz clic en "Menú" para regresar a `Form1`.
4. Haz clic en "Salir" para cerrar la aplicación.

