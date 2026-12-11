# E-commerce de productos tecnológicos

Proyecto de tienda en línea planificado mediante **Specification-Driven Development (SDD)** con OpenSpec. Este repositorio contiene por ahora la propuesta y sus artefactos de planificación; **la aplicación aún no está implementada**.

## Estado y fuente de verdad

El cambio activo es [`ecommerce-tecnologico`](openspec/changes/ecommerce-tecnologico/). Sus cuatro artefactos de planificación están completos y fueron validados con `openspec validate ecommerce-tecnologico --strict`:

| Artefacto | Contenido |
| --- | --- |
| [Propuesta](openspec/changes/ecommerce-tecnologico/proposal.md) | Motivación, alcance y capacidades nuevas. |
| [Especificaciones](openspec/changes/ecommerce-tecnologico/specs/) | Requisitos observables y escenarios de aceptación por capacidad. |
| [Diseño](openspec/changes/ecommerce-tecnologico/design.md) | Arquitectura, modelo, decisiones y riesgos. |
| [Tareas](openspec/changes/ecommerce-tecnologico/tasks.md) | 23 pasos de implementación y verificación ordenados por dependencias. |

Este README resume las exploraciones previas y esos artefactos. Ante una diferencia de detalle, las especificaciones del cambio y su diseño describen el alcance planificado con mayor precisión.

## Objetivo y primer alcance

La aplicación permitirá descubrir productos tecnológicos, administrar su catálogo y existencias, mantener un carrito, confirmar compras y consultar órdenes. Personal autorizado podrá gestionar órdenes y emitir facturas internas, asociadas a una orden o creadas manualmente.

El primer alcance se orienta a **Perú**, usa **PEN** y contempla **documentos internos de facturación**, sin afirmar validez como comprobantes fiscales electrónicos. El checkout **confirma una orden sin cobrar mediante una pasarela de pagos**. Los precios se tratarán como importes finales; no se ha definido un cálculo tributario separado.

## Arquitectura acordada

```text
Navegador
   |
   v
Next.js / TypeScript (apps/web)
   | HTTP REST
   v
API independiente (apps/api)
   | modulos de negocio y persistencia
   v
PostgreSQL
```

- **Monorepo:** aplicaciones web y API en el mismo repositorio, con comandos y configuraciones para ejecutarse independientemente.
- **Frontend:** Next.js con TypeScript para catálogo, formularios, carrito, checkout, Mis Compras y paneles administrativos. Consume exclusivamente la API REST, tanto desde el servidor de Next.js como desde el navegador.
- **Backend:** API REST independiente, planificada como un servicio modular en NestJS. Concentra validación, reglas de negocio, autenticación, autorización y transacciones. Sus módulos separan transporte HTTP, aplicación, dominio y persistencia.
- **Datos:** PostgreSQL accesible solo desde el backend. Inventario es el dueño de las existencias; catálogo y frontend las consultan mediante la API.
- **Contrato:** OpenAPI en `packages/api-contract`, con tipos o cliente generados. Se comparten contratos HTTP, no modelos internos de la base de datos.
- **Despliegue:** las solicitudes del navegador a `/api` se encaminan al backend bajo un mismo origen. La web y la API pueden desplegarse y ejecutarse por separado.
- **Límite de Next.js:** no se usarán Server Actions ni Route Handlers para lógica de negocio o acceso a datos.

Estructura prevista, todavía no creada:

```text
apps/
  web/                 Next.js y TypeScript
  api/                 API REST y modulos de negocio
packages/
  api-contract/        OpenAPI y cliente/tipos generados
openspec/
  changes/             Cambios SDD en planificación o aplicación
  specs/               Capacidades duraderas tras archivar cambios
```

Se eligió un **backend modular en un solo servicio** para mantener límites claros sin introducir desde el principio coordinación distribuida entre microservicios. Las transacciones de checkout y facturación se resolverán en una base PostgreSQL. El diseño completo y las alternativas consideradas están en [design.md](openspec/changes/ecommerce-tecnologico/design.md).

## Capacidades y requisitos funcionales

### Catálogo y productos

La [spec de catálogo](openspec/changes/ecommerce-tecnologico/specs/product-catalog/spec.md) cubre:

- Home con listado de productos activos, búsqueda por nombre o descripción, paginación, orden estable y total de resultados.
- Detalle con `id`, nombre, descripción, precio, imagen, fecha de creación, estado y stock disponible.
- Alta, edición y desactivación por `ADMIN`, con validación de datos y precio no negativo.
- Retiro mediante desactivación cuando existen órdenes o movimientos históricos. Los productos inactivos no se ofrecen para nuevas compras.

Cada producto representa una unidad vendible. Las variantes de un mismo producto no forman parte del primer alcance. La imagen será inicialmente una URL proporcionada por `ADMIN`; no se planifica carga ni almacenamiento de archivos.

### Usuarios, sesiones y autorización

La [spec de acceso](openspec/changes/ecommerce-tecnologico/specs/user-access/spec.md) incluye registro, login, logout y sesiones revocables. El registro público siempre crea una cuenta `USER`; solo `ADMIN` puede gestionar cuentas y cambiar roles. La API comprueba permisos en cada operación y, cuando corresponde, que el recurso pertenezca al usuario.

| Rol | Alcance previsto |
| --- | --- |
| `USER` | Consultar catálogo, utilizar su propio carrito, comprar y consultar sus propias órdenes en **Mis Compras**. |
| `BILLING` | Consultar y gestionar órdenes en el alcance inicial y emitir o consultar facturas internas. No administra productos ni inventario. |
| `ADMIN` | Administrar productos, existencias, usuarios y roles; consultar órdenes y gestionar facturas. |

En este primer alcance, «gestionar órdenes» significa consultar listado y detalle y facturarlas. **Cancelaciones y despacho no están planificados.** Las sesiones se diseñaron con cookies seguras, HttpOnly y SameSite, revocación al salir y protección CSRF para operaciones que cambian datos. Mostrar u ocultar controles en la web no sustituye la autorización de la API.

### Carrito

La [spec de carrito](openspec/changes/ecommerce-tecnologico/specs/shopping-cart/spec.md) permite agregar productos activos, modificar cantidades, eliminar líneas y vaciar el carrito. La API calcula subtotales y total estimado en PEN. Se rechazan cantidades no enteras, no positivas o superiores al stock disponible.

**Agregar al carrito no reserva stock.** Si la disponibilidad cambia después, el carrito informa del problema y checkout vuelve a validar. Ningún total enviado por el navegador se toma como definitivo.

### Órdenes y checkout

La [spec de órdenes](openspec/changes/ecommerce-tecnologico/specs/purchase-orders/spec.md) define el flujo:

```text
Carrito --> Checkout --> Orden EN_PROCESO --> Facturacion --> Orden FACTURADO
                            |
                            +--> descuento de stock
```

Durante checkout, la API vuelve a comprobar autenticación, carrito no vacío, productos activos, precio aceptado y stock suficiente. Una compra válida crea la orden `EN_PROCESO`, registra sus líneas e importes históricos, descuenta existencias y vacía el carrito en una operación consistente. Si alguna línea falla, no se crea una orden parcial, no se descuenta stock y se conserva el carrito. Si el precio cambió, se pide aceptar el total actualizado antes de confirmar.

La confirmación usa una clave de idempotencia para que un doble clic o reintento de red no cree varias órdenes. `USER` ve únicamente sus compras; `ADMIN` y `BILLING` pueden consultarlas. Las órdenes conservan una instantánea de nombres, precios y cantidades para que cambios posteriores del catálogo no alteren la compra histórica.

### Inventario

La [spec de inventario](openspec/changes/ecommerce-tecnologico/specs/inventory-control/spec.md) establece una única fuente para el stock disponible. Se registrarán existencias y movimientos de entrada, ajuste y salida, con cantidad, motivo, fecha y actor o referencia de orden. `ADMIN` puede realizar ajustes; catálogo, carrito y facturación no modifican stock directamente.

El stock se **descuenta al confirmar la orden**, no al agregar al carrito ni al facturar. La operación debe impedir valores negativos y ventas superiores a las existencias incluso cuando dos usuarios compran simultáneamente la última unidad. El diseño prevé transacción, bloqueo o actualización condicional y restricciones de integridad en PostgreSQL.

### Facturación interna

La [spec de facturación](openspec/changes/ecommerce-tecnologico/specs/internal-invoicing/spec.md) trata `Order` e `Invoice` como dominios distintos:

- `ADMIN` o `BILLING` puede emitir una factura interna desde una orden `EN_PROCESO`. Se copian los datos e importes históricos, se asigna un número interno único y la orden pasa a `FACTURADO` en la misma transacción.
- Una orden no puede producir dos facturas, incluso con solicitudes simultáneas.
- También puede emitirse una factura manual sin orden. Tiene sus propios datos de destinatario y líneas y **no altera inventario**.
- Una factura emitida se conserva como instantánea inmutable. Su PDF se puede descargar repetidamente sin emitir otra factura y debe identificarse como documento interno.
- `USER` no tiene acceso a la gestión administrativa de facturas.

## Modelo general del dominio

| Dominio | Entidades previstas | Relación principal |
| --- | --- | --- |
| Catálogo | `Product` | Un producto identifica una unidad vendible y expone el stock disponible por consulta al inventario. |
| Acceso | `User`, `Session`, `Role` | El usuario posee carrito y órdenes; su rol determina permisos. |
| Carrito | `Cart`, `CartItem` | Cada línea referencia un producto y una cantidad deseada. |
| Órdenes | `Order`, `OrderLine` | La orden pertenece a un usuario y guarda instantáneas de sus líneas e importes. |
| Inventario | `InventoryBalance`, `InventoryMovement` | Cada producto tiene existencias; los movimientos explican sus cambios. |
| Facturación | `Invoice`, `InvoiceLine` | La factura puede vincularse a una orden; ese vínculo es opcional y único. |

Los importes se guardarán en unidades monetarias menores enteras para evitar errores de punto flotante. El precio del producto es final en PEN y, en este alcance, el total es la suma de las líneas sin desglose tributario separado.

## Casos críticos de aceptación

- Dos usuarios intentan comprar la última unidad: se confirma como máximo una orden y el stock nunca queda negativo.
- Cambia el precio o stock mientras el carrito está abierto: checkout informa del cambio y no confirma silenciosamente una compra distinta.
- Falla cualquier parte del checkout: no se crea una orden parcial ni se pierde el carrito.
- Se repite checkout con la misma clave de intento: se recupera la orden original sin un segundo descuento.
- Se desactiva un producto del carrito: no puede comprarse.
- Dos solicitudes facturan simultáneamente la misma orden: solo una factura queda vinculada y la orden pasa a `FACTURADO` una vez.
- Falla la emisión de factura: no queda una orden `FACTURADO` sin factura válida ni se consume numeración interna.
- Un usuario intenta acceder al carrito u orden de otro o a funciones administrativas: la API deniega la operación.

## Qué queda fuera del primer alcance

- Cobro real, pasarela de pago, reembolsos y reservas de stock mientras se espera un pago.
- Comprobantes fiscales electrónicos, integración tributaria y desglose o cálculo de impuestos.
- Envíos, despacho, devoluciones y cancelación de órdenes con restitución de stock.
- Variantes de producto, múltiples almacenes y carga de imágenes al servidor.
- Microservicios y acceso directo del frontend a la base de datos.

Estas capacidades exigirán nuevas decisiones y cambios SDD si se incorporan. En particular, una futura integración de pagos puede requerir reservas con vencimiento y nuevos estados de orden; la emisión fiscal depende de las reglas aplicables en Perú.

## Plan para la implementación futura

La [lista de tareas](openspec/changes/ecommerce-tecnologico/tasks.md) organiza 23 pasos verificables en siete grupos:

1. Monorepo, PostgreSQL y contrato OpenAPI.
2. Identidad, sesiones, roles y autorización.
3. Catálogo, administración de productos e inventario.
4. Carrito y su interfaz.
5. Checkout, consistencia de stock, órdenes y Mis Compras.
6. Facturación interna, numeración, interfaz y PDF.
7. Encaminamiento de la API y recorrido integrado de extremo a extremo.

La implementación comenzará en una etapa posterior mediante el flujo de aplicación del cambio OpenSpec. Hasta entonces, este repositorio documenta **lo planificado**, no funciones ya disponibles.
