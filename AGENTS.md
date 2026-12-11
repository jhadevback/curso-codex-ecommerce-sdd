# Guía para agentes: e-commerce tecnológico

## Estado y fuentes de verdad

- Este repositorio usa OpenSpec y SDD. La aplicación **aún no está implementada**: no presupongas que existen `apps/web`, `apps/api`, PostgreSQL ni endpoints operativos.
- El cambio activo es `ecommerce-tecnologico`. Para trabajar en él, lee [proposal.md](openspec/changes/ecommerce-tecnologico/proposal.md), las [specs](openspec/changes/ecommerce-tecnologico/specs/), [design.md](openspec/changes/ecommerce-tecnologico/design.md) y [tasks.md](openspec/changes/ecommerce-tecnologico/tasks.md).
- [README.md](README.md) resume las exploraciones y el alcance. Las specs definen el comportamiento; el diseño, el enfoque técnico; las tareas, el orden de implementación. No marques una tarea como terminada sin implementar y verificar lo que pide.

## Producto y primer alcance

Tienda para Perú con precios finales en PEN. Incluye catálogo con categorías, etiquetas y slugs, administración de productos, usuarios y roles, carrito, lista de deseos, checkout, órdenes, inventario, perfil de empresa y facturas internas con PDF. El storefront y el backoffice tienen identidades visuales separadas y temas claro/oscuro independientes.

- Debajo del hero, la home muestra **3 productos destacados activos recientes, 9 productos activos recientes y hasta 3 productos activos recientes de cada una de 2 categorías activas elegidas y ordenadas por `ADMIN`**, en ese orden y sin paginador. Omite secciones vacías; un producto puede repetirse entre secciones. El buscador del hero conduce al catálogo completo, que ofrece búsqueda, filtros y paginación.
- El detalle muestra una galería tipo carrusel accesible; cada producto tiene una portada para tarjetas y una colección ordenada de imágenes que incluye esa portada.
- El checkout confirma una compra **sin pasarela de pago**. La orden nace `EN_PROCESO` y el stock se descuenta al confirmarla.
- Una factura puede generarse desde una orden o manualmente. Facturar la orden la pasa a `FACTURADO`; una orden solo puede tener una factura. La factura manual no modifica inventario.
- Las facturas son **documentos internos**, no comprobantes fiscales electrónicos.
- `ADMIN` configura nombre visible, razón social, identificador fiscal y dirección física de la tienda. La orden y la factura conservan una copia histórica de los datos de empresa aplicables.
- Fuera del primer alcance: cobro real, emisión fiscal electrónica, envíos, despacho, devoluciones, cancelaciones de orden, variantes de producto, múltiples almacenes y carga de imágenes por usuarios al servidor. Los recursos locales del seed no constituyen una función de subida.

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
- Guardar dinero en unidades monetarias menores enteras. Cada producto representa una unidad vendible y tiene una marca de destacado administrable. Cada categoría tiene una posición opcional 1 o 2 para la home, única entre categorías; mostrar solo categorías activas. Modelar `ProductImage` con URL, texto alternativo, posición y marca de portada; usar la portada en grids/listas y la galería ordenada en el detalle.
- Mantener dos layouts y sistemas de tokens visuales separados: storefront comercial y backoffice minimalista, elegante y empresarial. Cada uno tiene un switch claro/oscuro con preferencia propia guardada en el navegador; el tema de un área no cambia el de la otra.
- El backoffice abre en un dashboard: `ADMIN` ve productos activos, productos sin stock, órdenes `EN_PROCESO` y facturas; `BILLING` ve solo órdenes `EN_PROCESO` y facturas. Calcular indicadores en la API respetando el rol.
- Tienda: navbar superior, logo SVG, contador del carrito, hero con buscador, secciones de 3 destacados, 9 recientes y 2 categorías ordenadas con hasta 3 productos cada una, catálogo completo con filtros izquierdos colapsables y galería en detalle. Backoffice: menú izquierdo colapsable, filtros derechos colapsables y búsqueda sobre las tablas. Usar avisos de éxito/error y confirmar eliminaciones o desactivaciones con un modal accesible.

## Datos de demostración

- Preparar un seed **explícito, repetible y exclusivo de desarrollo** con 20 productos tecnológicos, categorías, etiquetas, stock y al menos dos imágenes por producto. Marcar al menos 3 productos activos como destacados y posicionar 2 categorías activas con al menos 3 productos activos cada una. Servir los recursos visuales de ejemplo localmente desde la API; no depender de imágenes externas en tiempo de ejecución de la demo.
- Preparar una cuenta `ADMIN` y una `USER` de ejemplo. Leer sus contraseñas de variables de entorno de desarrollo, nunca guardarlas en el repositorio; almacenar credenciales de forma segura y rechazar el seed en producción.
- Repetir el seed no debe duplicar productos, cuentas ni movimientos iniciales de inventario. Ejecutarlo después de migrar, no como paso automático de producción.

## Invariantes de negocio y seguridad

- La API calcula subtotales y totales. El carrito no reserva stock. Durante checkout revalidar productos activos, precio aceptado y existencias.
- La lista de deseos pertenece al usuario, no reserva stock y no permite comprar directamente productos inactivos. Categorías y productos publicados usan slugs únicos y estables; `ADMIN` puede administrar categorías.
- Buscar, filtrar y paginar los listados completos en la API. Usar la misma estructura `items`, `page`, `pageSize`, `total` y `totalPages`; no descargar listados completos para paginar, hacer autocompletado o calcular el dashboard en la web. Las selecciones limitadas para la home no se paginan: la API entrega 3 destacados, 9 recientes y hasta 3 por categoría, ordenados por fecha de creación descendente e id como desempate.
- Crear orden y líneas, descontar stock, registrar movimientos y vaciar el carrito en una transacción. Ante un fallo, no crear una orden parcial ni perder el carrito.
- Impedir stock negativo bajo concurrencia y hacer checkout idempotente para evitar órdenes y descuentos duplicados.
- La orden guarda una instantánea de nombres, precios, cantidades y datos de empresa. La factura guarda sus propios datos; cambios posteriores del catálogo o perfil no reescriben el historial.
- Emitir factura desde orden, asignar número interno y cambiarla a `FACTURADO` atómicamente. Impedir doble facturación concurrente. Descargar el PDF no vuelve a emitir la factura.
- El registro público crea `USER`. `ADMIN` administra productos, inventario, usuarios y roles; `BILLING` consulta órdenes y gestiona facturas; `USER` compra y consulta solo su carrito y órdenes. Verificar rol y propiedad del recurso **en cada operación de la API**.
- Usar sesiones con cookies seguras y revocables y proteger mutaciones frente a CSRF. Ocultar controles en la UI no sustituye la autorización de la API.

## API REST y endpoints

**Todavía no existe contrato OpenAPI ni endpoints implementados.** Esta tabla es un mapa preliminar de rutas candidatas. Antes de construir API o cliente, fijar métodos, rutas, esquemas, paginación y errores en `packages/api-contract`. Mantener `/api` como prefijo encaminado al backend.

| Capacidad | Rutas candidatas | Acceso |
| --- | --- | --- |
| Sesión | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me` | Público o autenticado según operación |
| Catálogo | `GET /api/products`, `GET /api/products/{id}` y consulta de home para 3 destacados, 9 recientes y hasta 3 por cada una de 2 categorías elegidas; ruta concreta por definir en OpenAPI | Público |
| Productos administrativos | `POST /api/products`, `PATCH /api/products/{id}`, incluida la marca de destacado | `ADMIN` |
| Categorías y etiquetas | Listado, filtros y administración bajo `/api/categories`, incluidas las posiciones 1 y 2 de la home; recursos de etiquetas por definir | Público para consulta; `ADMIN` para cambios |
| Carrito | Operaciones de consulta, líneas y vaciado bajo `/api/cart` | `USER`, solo el propio |
| Lista de deseos | Consulta y cambios bajo `/api/wishlist` | `USER`, solo la propia |
| Órdenes | Checkout, Mis Compras y consulta administrativa bajo `/api/orders` | `USER` para propias; `ADMIN` y `BILLING` para gestión |
| Inventario | Consulta y ajustes bajo `/api/inventory` | `ADMIN` para ajustes |
| Facturas | Emisión, consulta y PDF bajo `/api/invoices`; candidato `POST /api/orders/{id}/invoice` | `ADMIN` y `BILLING` |
| Empresa | Consulta y edición del perfil bajo `/api/store-profile` | `ADMIN` para edición |
| Dashboard | Resumen de indicadores bajo `/api/admin/dashboard` | `ADMIN` y `BILLING`, con datos según rol |

El contrato debe definir errores de validación, autenticación, autorización, cambio de precio, stock insuficiente e intento duplicado, además de filtros y paginación uniforme. No tratar las rutas candidatas de esta tabla como definitivas hasta aprobarlas en OpenAPI.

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
| `frontend-design` | Diseñar o transformar la apariencia de la tienda o del backoffice con una dirección visual intencional y diferenciada. |

Para implementar `ecommerce-tecnologico`, seguir `openspec-apply-change` y sus tareas; aplicar también `react-rules` al trabajo de la web React y `frontend-design` cuando se construyan o rediseñen sus interfaces. Una exploración o propuesta no autoriza por sí sola la implementación.

## Verificación

- Validar cambios de planificación con `openspec validate ecommerce-tecnologico --strict`.
- Durante implementación, comprobar cada tarea como indica `tasks.md`, especialmente permisos, checkout atómico, idempotencia, concurrencia de stock y facturación única.
- Mantener README, OpenAPI y specs coherentes cuando cambie el comportamiento observable.
