# Design

## Context

El repositorio solo contiene la configuración OpenSpec. Ver `proposal.md` para el motivo y las seis especificaciones de este cambio para el comportamiento esperado. El primer checkout confirma una orden sin procesar pagos; las facturas son documentos internos para Perú.

## Goals / Non-Goals

**Goals:**

- Mantener web y API como procesos independientes y hacer de REST el único límite de datos del frontend.
- Concentrar invariantes comerciales, autorización y transacciones en el backend.
- Permitir validar el contrato y los escenarios de concurrencia de forma automatizada.

**Non-Goals:**

- Pasarela de pagos, emisión fiscal electrónica, logística, devoluciones, múltiples almacenes o variantes de producto.
- Reservar stock al agregar al carrito, microservicios o acceso directo de Next.js a PostgreSQL.

## Decisions

### Monorepo y límites

Usar `apps/web` (Next.js/TypeScript), `apps/api` (NestJS/TypeScript) y `packages/api-contract` para OpenAPI y tipos/cliente generados. Un workspace de paquetes coordina dependencias; cada aplicación tendrá comando y configuración de ejecución propios. Next.js renderiza catálogo y paneles y consume la API por HTTP tanto en servidor como en navegador. Las solicitudes del navegador a `/api` se encaminan a la API en el despliegue; Next.js no tendrá Route Handlers ni Server Actions de negocio. Alternativa considerada: API dentro de Next.js; se descarta porque debilita la independencia requerida.

### Backend modular

Un servicio NestJS contiene módulos de catálogo, acceso, carrito, órdenes, inventario y facturación. Cada módulo separa transporte REST, aplicación, dominio y persistencia. Las dependencias entre módulos pasan por servicios de aplicación definidos, no por acceso a tablas ajenas. Un solo PostgreSQL y un solo propietario de migraciones permiten transacciones para checkout y emisión. Alternativa: microservicios con datos separados; añade coordinación distribuida innecesaria para este alcance.

### Modelo y dinero

`Product` tiene id, nombre, descripción, precio final en PEN, URL de imagen, fecha de creación y estado. Cada producto representa una unidad vendible; no hay variantes iniciales. `InventoryBalance` y `InventoryMovement` son dueños del stock; la respuesta de producto incorpora la cantidad vendible. `Cart` y `CartItem` pertenecen a `User`. `Order` y `OrderLine` almacenan una instantánea de nombre, precio y cantidad, así como comprador e importes. `Invoice` y `InvoiceLine` son independientes y `Invoice.orderId` es opcional y único cuando existe. Usar unidades monetarias menores enteras y cantidades enteras positivas; el precio mostrado es final y el total inicial es la suma de líneas, sin cálculo tributario separado. Alternativa: guardar stock editable en Product o importes flotantes; introduce dos fuentes de verdad y errores de redondeo.

### Checkout e inventario

El carrito no reserva. Al confirmar, la API verifica autenticación, clave de idempotencia, carrito no vacío, productos activos, precios aceptados y existencias. Una transacción bloquea o actualiza condicionalmente las filas de existencias en orden estable, crea orden y líneas, registra salidas, reduce stock y vacía el carrito. Ante cualquier fallo se revierte todo. La API informa al usuario de un cambio de precio antes de aceptar un total nuevo. Una restricción de stock no negativo y pruebas concurrentes respaldan la regla. No se crea una orden parcial. Alternativa: reservar al añadir al carrito; requiere expiraciones y dejaría unidades inmovilizadas por carritos abandonados.

### Órdenes y facturación

La orden nace EN_PROCESO y pasa a FACTURADO solo al emitir su factura. Para este primer alcance, la gestión de órdenes por ADMIN/BILLING cubre listado, detalle y facturación; cancelaciones y despacho quedan fuera porque requieren nuevas reglas de restitución y logística. La emisión desde orden, numeración interna y cambio de estado ocurren en una transacción. Una restricción única sobre `orderId` impide doble facturación incluso bajo concurrencia. La factura manual no referencia orden ni inventario. Un contador transaccional asigna un número interno único y no consume número si la transacción falla. Las facturas emitidas son inmutables; el PDF se genera desde la instantánea guardada, marcado como documento interno. Alternativa: numeración mediante secuencia simple; puede dejar saltos al revertir transacciones.

### Identidad y autorización

La API gestiona credenciales y sesiones en cookies Secure/HttpOnly/SameSite, con expiración y revocación al cerrar sesión. El despliegue bajo un mismo origen facilita llamadas del navegador; las mutaciones protegidas usan verificación de origen y token CSRF. Los permisos se comprueban en API por operación y por propiedad del recurso. Registro público siempre crea USER; ADMIN puede cambiar roles. El frontend solo refleja permisos para mostrar acciones. Alternativa: autorización solo en rutas de Next.js; no protege llamadas directas a la API.

### Contrato, imágenes y errores

Definir OpenAPI para recursos, paginación, errores de validación, conflicto de stock/precio, autenticación y permisos. El cliente tipado se genera desde el contrato; los modelos de base de datos no se comparten con web. En esta versión ADMIN proporciona una URL de imagen válida; almacenamiento y carga de archivos quedan fuera. La API responde con errores estables para que la web muestre la causa y conserve el carrito en un fallo de checkout.

## Risks / Trade-offs

- [Stock cambia entre carrito y checkout] → Revalidar dentro de la transacción y explicar el conflicto sin borrar el carrito.
- [Reintentos o solicitudes concurrentes duplican órdenes/facturas] → Clave de idempotencia, índices únicos y pruebas de concurrencia.
- [Documento interno confundido con comprobante fiscal] → Etiqueta visible en UI/PDF y ausencia de afirmaciones de validez tributaria.
- [Sesiones en cookie exponen mutaciones a CSRF] → Verificación de origen y token CSRF además de atributos seguros.
- [Una sola base concentra carga y acoplamiento] → Límites de módulo, índices y observabilidad antes de considerar separación física.

## Migration Plan

Es un proyecto nuevo: crear workspace, migraciones y datos iniciales de roles; desplegar PostgreSQL y API antes de la web. Las migraciones deben poder revertirse durante desarrollo. No hay datos existentes que transformar.
