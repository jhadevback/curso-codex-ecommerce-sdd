# Proposal

## Why

Se necesita una tienda de productos tecnológicos que permita comprar con control de existencias y gestionar órdenes y facturas internas sin perder la separación entre interfaz, API y dominios. El proyecto parte de una raíz OpenSpec sin aplicación ni capacidades definidas, por lo que este cambio establece el primer alcance verificable.

## What Changes

- Crear un monorepo con frontend Next.js/TypeScript y backend REST independiente, ambos ejecutables por separado; PostgreSQL será accesible solo desde el backend. El frontend consumirá exclusivamente la API, sin Server Actions para negocio ni datos.
- Publicar catálogo con búsqueda, paginación, detalle y disponibilidad; permitir a ADMIN crear, editar y desactivar productos.
- Incorporar registro, inicio y cierre de sesión y autorización para ADMIN, BILLING y USER.
- Implementar carrito persistente por usuario con edición de cantidades y cálculo de totales por la API.
- Confirmar compras sin cobro integrado: crear orden EN_PROCESO y descontar stock en una transacción. Permitir a cada usuario ver sus compras y a ADMIN/BILLING gestionar órdenes.
- Gestionar inventario sin stock negativo, con movimientos auditables y validación de concurrencia.
- Emitir una factura interna desde una orden o de forma manual, generar su PDF y pasar la orden a FACTURADO cuando corresponda. Una orden no podrá facturarse dos veces.
- Definir contrato REST, permisos, estados y escenarios de error para estas capacidades.

## Capabilities

### New Capabilities

- `product-catalog`: consulta pública y administración del ciclo de vida de productos.
- `user-access`: cuentas, sesiones, roles y permisos sobre recursos.
- `shopping-cart`: líneas del carrito, cantidades, disponibilidad y totales.
- `purchase-orders`: checkout, estados, historial y gestión de órdenes.
- `inventory-control`: existencias, ajustes, movimientos y protección ante concurrencia.
- `internal-invoicing`: facturas internas desde órdenes o manuales y representación PDF.

### Modified Capabilities

Ninguna; no existen especificaciones previas.

## Impact

Se crearán las aplicaciones web y API, el contrato HTTP compartido y la persistencia PostgreSQL. La primera versión se limita a una tienda para Perú con facturas internas: no integra pasarela de pago, emisión fiscal electrónica, envíos ni devoluciones. Las reglas tributarias y de comprobantes fiscales deberán tratarse en un cambio posterior si se incorporan.
