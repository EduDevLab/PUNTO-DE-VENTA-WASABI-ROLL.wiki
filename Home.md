# Proyecto de Software: Sistema POS "Wasabi Roll" — Stack Tecnológico

---

## 1. Información de la Actividad

* **Actividad:** Proyecto de software (Versionamiento de Documentación Inicial en Wiki)
* **Institución:** Universidad Autónoma de Occidente (UAdeO) — Unidad Regional Guasave
* **Departamento:** Ingeniería y Tecnología
* **Carrera:** Ingeniería en Software
* **Asignatura:** Ingeniería en Software 1
* **Profesor:** Honorio Haro Heredia
* **Lugar y Fecha:** Guasave, Sinaloa a 27 de octubre de 2026

---

## 2. Datos de los Integrantes del Equipo (Equipo 5)

| Nombre del Integrante | Matrícula |
| :--- | :--- |
| **Antonio Edu Ibarra Acosta** | 25030903 |
| **Wiliam David Arvizu Lugo** | 25030777 |
| **Alexander Escarrega Barraza** | 25030256 |
| **Jesus Abel Ahumada Dugarel** | 25030655 |

---

## 3. Documentación Inicial: Stack Tecnológico

### Lenguajes de programación
El sistema usa tres lenguajes: **C#** para la lógica del servidor, **TypeScript** para la interfaz y **SQL** para la base de datos.

| Lenguaje | Dónde se usa | Ejemplo en Wasabi Roll |
| :--- | :--- | :--- |
| **C#** | Servidor (API) | Confirmar una venta y descontar insumos del inventario |
| **TypeScript** | Interfaz de usuario | Pantalla de ventas con el carrito y el total en pantalla |
| **SQL (MariaDB)** | Base de datos | Consulta de los 5 productos más vendidos del día |

> **Por qué TypeScript y no JavaScript:** Si el servidor devuelve un precio como número y la pantalla lo trata como texto, el compilador avisa antes de que el cajero cometa un error de cobro.

---

### Frameworks de backend
El backend se construye con **ASP.NET Core (API REST)** y **Entity Framework Core**, que se conecta a MariaDB con el paquete `Pomelo.EntityFrameworkCore.MySql`.

* **ASP.NET Core:** Expone los endpoints que usa la interfaz (registrar venta, consultar inventario, hacer corte de caja).
* **Entity Framework Core:** Convierte las tablas en clases de C#, crea la base de datos con migraciones y maneja las transacciones.
* **Swagger (OpenAPI):** Documenta la API y permite generar automáticamente los tipos de TypeScript para el frontend.

**Ejemplo:** Al confirmar una venta, se guarda la venta y se descuenta el inventario en una sola transacción. Si falta stock, no se guarda nada.

```csharp
await using var tx = await _db.Database.BeginTransactionAsync();
var venta = new Venta { Fecha = DateTime.Now, Total = dto.Total };
_db.Ventas.Add(venta);

foreach (var item in dto.Detalle)
{
    var insumo = await _db.Inventario
        .FirstAsync(i => i.ProductoId == item.ProductoId);
    if (insumo.Stock < item.Cantidad)
        throw new InvalidOperationException("Stock insuficiente");
    
    insumo.Stock -= item.Cantidad;
    venta.Detalle.Add(new DetalleVenta {
        ProductoId = item.ProductoId,
        Cantidad = item.Cantidad });
}

await _db.SaveChangesAsync();
await tx.CommitAsync();
```

---

### Frameworks de frontend
La interfaz se hace con **React** y **TypeScript**, se compila con **Vite** y se empaqueta como programa de escritorio con **Tauri**.

| Herramienta | Para qué sirve | Ejemplo en Wasabi Roll |
| :--- | :--- | :--- |
| **React** | Construir la interfaz con componentes reutilizables | Un componente `TarjetaProducto` que se usa en el catálogo y en el carrito |
| **Vite** | Iniciar y compilar el proyecto rápido | Al guardar un cambio, la pantalla se actualiza al instante |
| **Tauri** | Convertir la aplicación web en un programa de escritorio con instalador (`.msi` o `.exe`) | El cajero abre un icono en el escritorio, sin navegador ni direcciones web |
| **Sidecar de Tauri** | Iniciar el backend de C# junto con la ventana | Al abrir el programa arranca la API y al cerrarlo se detiene |

> **Nota de instalación:** Rust y las herramientas de compilación de C++ se instalan solo en la computadora de desarrollo, y la del negocio únicamente recibe el instalador. Si falta WebView2 (el componente de Windows que muestra la interfaz), el instalador de Tauri lo instala.

---

### Almacenamiento de datos
La base de datos es **MariaDB**: es relacional, gratuita y de código abierto, y su sintaxis es muy parecida a la de SQL Server.

**Por qué MariaDB:**
* Soporta transacciones (`InnoDB`), llaves foráneas y `JOIN`, necesarios para `VENTA`, `DETALLE_VENTA` e `INVENTARIO`.
* Tiene el tipo `DECIMAL`, que guarda dinero sin errores de redondeo (`85.50` se guarda como `85.50`).
* Si el negocio crece a varias cajas, solo se cambia `localhost` por la dirección de la computadora principal.

**Configuración básica:**

| Tema | Decisión | Motivo |
| :--- | :--- | :--- |
| **Codificación** | `utf8mb4` | Que "Camarón empanizado" y la "Ñ" se vean bien |
| **Usuario de la aplicación** | Usuario propio con permisos solo sobre `wasabi_roll`, no `root` | Si hay un error, no afecta a otras bases de datos |
| **Acceso** | `bind-address = 127.0.0.1` | Solo la computadora del negocio puede conectarse |
| **Respaldos** | `mariadb-dump` cada noche con el Programador de tareas de Windows | El dueño conserva su historial de ventas |
| **Nombres de tablas** | Un solo estilo (por ejemplo `PascalCase`) | En Linux se distinguen mayúsculas y en Windows no |

**Ejemplo de respaldo diario:**
```bash
mariadb-dump -u wasabi_app -p wasabi_roll > respaldos\wasabi-2026-10-27.sql
```

---

### Servidores
El sistema no necesita servidores externos (Apache, Nginx, AWS o Azure), porque todo corre en la computadora del negocio.

* **Backend:** ASP.NET Core trae su propio servidor interno (**Kestrel**) y se ejecuta en `localhost`.
* **Base de datos:** MariaDB se instala como servicio de Windows en la misma computadora.

> **Ejemplo:** El cajero abre el programa, la interfaz llama a `http://localhost:5000/api/ventas` y el servidor responde sin salir a internet. Si se corta el internet, el sistema sigue vendiendo.

---

### Sistema de control de versiones
Se usa **Git** para guardar el historial de cambios del código y trabajar en equipo sin pisarse el trabajo.

**Ejemplo: una rama por historia de usuario:**
```bash
git checkout -b feature/HU-02-registrar-venta
git add .
git commit -m "HU-02: descontar insumos al confirmar venta"
git push origin feature/HU-02-registrar-venta
```
Si un cambio rompe el cálculo del corte de caja, se puede volver a la versión anterior que sí funcionaba.

---

### Plataformas de alojamiento y colaboración
**GitHub** aloja el repositorio y sirve para organizar el trabajo del equipo.

* **Repositorio:** Guarda el código y el historial de Git en la nube, como respaldo del proyecto.
* **Pull requests:** Un compañero revisa los cambios antes de unirlos a la rama principal.