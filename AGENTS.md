# Guía para agentes: e-commerce tecnológico

## Estado y fuentes de verdad

- Este repositorio usa OpenSpec y SDD. La aplicación **aún no está implementada**: no presupongas que existen `apps/web`, `apps/api`, PostgreSQL ni endpoints operativos.
- El cambio activo es `ecommerce-tecnologico`. Para trabajar en él, lee [proposal.md](openspec/changes/ecommerce-tecnologico/proposal.md), las [specs](openspec/changes/ecommerce-tecnologico/specs/), [design.md](openspec/changes/ecommerce-tecnologico/design.md) y [tasks.md](openspec/changes/ecommerce-tecnologico/tasks.md).
- [README.md](README.md) resume las exploraciones y el alcance. Las specs definen el comportamiento; el diseño, el enfoque técnico; las tareas, el orden de implementación. No marques una tarea como terminada sin implementar y verificar lo que pide.

## Producto y primer alcance

Tienda para Perú con precios finales en PEN. Incluye catálogo de productos tecnológicos, administración de productos, usuarios y roles, carrito, checkout, órdenes, inventario y facturas internas con PDF.

- El checkout confirma una compra **sin pasarela de pago**. La orden nace `EN_PROCESO` y el stock se descuenta al confirmarla.
- Una factura puede generarse desde una orden o manualmente. Facturar la orden la pasa a `FACTURADO`; una orden solo puede tener una factura. La factura manual no modifica inventario.
- Las facturas son **documentos internos**, no comprobantes fiscales electrónicos.
- Fuera del primer alcance: cobro real, emisión fiscal electrónica, envíos, despacho, devoluciones, cancelaciones de orden, variantes de producto, múltiples almacenes y carga de imágenes al servidor.

## Arquitectura planificada

```text
apps/web (Next.js + TypeScript)
    | HTTP REST
    v
apps/api (NestJS modular)
    | acceso exclusivo a datos
    v
PostgreSQL

packages/api-contract (OpenAPI y cliente/tipos generados)
```

- Monorepo con web y API ejecutables independientemente. La web consume **exclusivamente** la API REST, desde el servidor de Next.js o el navegador según el caso.
- No usar Server Actions ni Route Handlers de Next.js para lógica de negocio o acceso a datos. En despliegue, encaminar `/api` al backend bajo el mismo origen.
- Mantener un servicio API modular con límites para catálogo, acceso, carrito, órdenes, inventario y facturación. En cada módulo, separar transporte REST, aplicación, dominio y persistencia. Evitar acceso directo a tablas de otros módulos.
- PostgreSQL y sus migraciones pertenecen al backend. La web comparte el contrato HTTP y sus tipos generados, nunca modelos de persistencia.
- Inventario es la fuente del stock. El stock mostrado con un producto es una lectura de inventario, no un segundo valor editable en catálogo.
- Guardar dinero en unidades monetarias menores enteras. Cada producto representa una unidad vendible y su imagen es inicialmente una URL.

## Invariantes de negocio y seguridad

- La API calcula subtotales y totales. El carrito no reserva stock. Durante checkout revalidar productos activos, precio aceptado y existencias.
- Crear orden y líneas, descontar stock, registrar movimientos y vaciar el carrito en una transacción. Ante un fallo, no crear una orden parcial ni perder el carrito.
- Impedir stock negativo bajo concurrencia y hacer checkout idempotente para evitar órdenes y descuentos duplicados.
- La orden guarda una instantánea de nombres, precios y cantidades. La factura guarda sus propios datos; cambios posteriores del catálogo no reescriben el historial.
- Emitir factura desde orden, asignar número interno y cambiarla a `FACTURADO` atómicamente. Impedir doble facturación concurrente. Descargar el PDF no vuelve a emitir la factura.
- El registro público crea `USER`. `ADMIN` administra productos, inventario, usuarios y roles; `BILLING` consulta órdenes y gestiona facturas; `USER` compra y consulta solo su carrito y órdenes. Verificar rol y propiedad del recurso **en cada operación de la API**.
- Usar sesiones con cookies seguras y revocables y proteger mutaciones frente a CSRF. Ocultar controles en la UI no sustituye la autorización de la API.

## API REST y endpoints

**Todavía no existe contrato OpenAPI ni endpoints implementados.** Esta tabla es un mapa preliminar de rutas candidatas. Antes de construir API o cliente, fijar métodos, rutas, esquemas, paginación y errores en `packages/api-contract`. Mantener `/api` como prefijo encaminado al backend.

| Capacidad | Rutas candidatas | Acceso |
| --- | --- | --- |
| Sesión | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me` | Público o autenticado según operación |
| Catálogo | `GET /api/products`, `GET /api/products/{id}` | Público |
| Productos administrativos | `POST /api/products`, `PATCH /api/products/{id}` | `ADMIN` |
| Carrito | Operaciones de consulta, líneas y vaciado bajo `/api/cart` | `USER`, solo el propio |
| Órdenes | Checkout, Mis Compras y consulta administrativa bajo `/api/orders` | `USER` para propias; `ADMIN` y `BILLING` para gestión |
| Inventario | Consulta y ajustes bajo `/api/inventory` | `ADMIN` para ajustes |
| Facturas | Emisión, consulta y PDF bajo `/api/invoices`; candidato `POST /api/orders/{id}/invoice` | `ADMIN` y `BILLING` |

El contrato debe definir errores de validación, autenticación, autorización, cambio de precio, stock insuficiente e intento duplicado. No tratar las rutas candidatas de esta tabla como definitivas hasta aprobarlas en OpenAPI.

## Skills locales y disparadores

Las skills están en `.agents/skills/<nombre>/SKILL.md`. Lee la pertinente antes de usar su flujo.

| Skill | Cuándo usarla |
| --- | --- |
| `openspec` | Consulta general sobre OpenSpec, estado del proyecto o varios pasos del flujo. |
| `openspec-explore` | Explorar requisitos y decisiones sin implementar. |
| `openspec-propose` | Crear propuesta, specs, diseño y tareas; solo planificación. |
| `openspec-update-change` | Revisar artefactos de planificación de un cambio sin editar código. |
| `openspec-apply-change` | Implementar o continuar tareas de un cambio. |
| `openspec-sync-specs` | Sincronizar specs delta con specs principales sin archivar. |
| `openspec-archive-change` | Archivar un cambio completado. |
| `react-rules` | Crear una aplicación o componente React, o modificar componentes, hooks, estado, formularios o lógica UI en React/TypeScript. |

Para implementar `ecommerce-tecnologico`, seguir `openspec-apply-change` y sus tareas; aplicar también `react-rules` al trabajo de la web React. Una exploración o propuesta no autoriza por sí sola la implementación.

## Verificación

- Validar cambios de planificación con `openspec validate ecommerce-tecnologico --strict`.
- Durante implementación, comprobar cada tarea como indica `tasks.md`, especialmente permisos, checkout atómico, idempotencia, concurrencia de stock y facturación única.
- Mantener README, OpenAPI y specs coherentes cuando cambie el comportamiento observable.
