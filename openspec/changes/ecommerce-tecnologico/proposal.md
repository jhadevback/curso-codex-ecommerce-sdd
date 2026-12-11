# Proposal

## Why

Se necesita una tienda de productos tecnológicos que permita comprar con control de existencias y gestionar órdenes y facturas internas sin perder la separación entre interfaz, API y dominios. El proyecto parte de una raíz OpenSpec sin aplicación ni capacidades definidas, por lo que este cambio establece el primer alcance verificable.

## What Changes

- Crear un monorepo con frontend Next.js/TypeScript y backend REST independiente, ambos ejecutables por separado; PostgreSQL será accesible solo desde el backend. El frontend consumirá exclusivamente la API, sin Server Actions para negocio ni datos.
- Publicar catálogo con búsqueda, paginación, detalle y disponibilidad; permitir a ADMIN crear, editar y desactivar productos.
- Diferenciar la home del catálogo completo: mostrar primero los 3 productos destacados activos más recientes, luego los 9 productos activos más recientes y finalmente hasta 3 productos recientes de cada una de 2 categorías activas que ADMIN selecciona y ordena. La home no pagina; el catálogo completo conserva búsqueda, filtros y paginador.
- Ofrecer una imagen de portada por producto para tarjetas y una galería ordenada tipo carrusel en el detalle; preparar un seed de desarrollo con 20 productos tecnológicos y sus imágenes.
- Organizar productos con categorías administrables, etiquetas y slugs; ofrecer filtros colapsables en el catálogo público y en los listados del backoffice.
- Incorporar registro, inicio y cierre de sesión y autorización para ADMIN, BILLING y USER.
- Preparar cuentas de ejemplo ADMIN y USER solo para desarrollo, con credenciales configuradas fuera del repositorio.
- Ofrecer una tienda con layout reutilizable, navegación superior, logo SVG, hero tecnológico con buscador, contador del carrito, avisos de operaciones y confirmación antes de eliminar.
- Dar al storefront una identidad visual propia de e-commerce, distinta del backoffice, con tema claro y oscuro seleccionables y preferencia persistente independiente.
- Ofrecer un backoffice con navegación lateral izquierda colapsable, búsquedas sobre sus listados, filtros colapsables y paginación desde la API con una estructura uniforme.
- Dar al backoffice una identidad minimalista, elegante y empresarial, con paleta administrativa propia, dashboard de indicadores autorizados y temas claro/oscuro independientes de la tienda.
- Implementar carrito persistente por usuario con edición de cantidades y cálculo de totales por la API.
- Permitir a USER mantener una lista de deseos propia sin reservar stock.
- Confirmar compras sin cobro integrado: crear orden EN_PROCESO y descontar stock en una transacción. Permitir a cada usuario ver sus compras y a ADMIN/BILLING gestionar órdenes.
- Gestionar inventario sin stock negativo, con movimientos auditables y validación de concurrencia.
- Emitir una factura interna desde una orden o de forma manual, generar su PDF y pasar la orden a FACTURADO cuando corresponda. Una orden no podrá facturarse dos veces.
- Permitir a ADMIN editar los datos de la empresa que se copian a órdenes y facturas; facilitar la factura manual con autocompletado de productos y clientes registrados y entrada de destinatarios externos.
- Definir contrato REST, permisos, estados y escenarios de error para estas capacidades.

## Capabilities

### New Capabilities

- `product-catalog`: consulta pública y administración del ciclo de vida de productos.
- `user-access`: cuentas, sesiones, roles y permisos sobre recursos.
- `shopping-cart`: líneas del carrito, cantidades, disponibilidad y totales.
- `purchase-orders`: checkout, estados, historial y gestión de órdenes.
- `inventory-control`: existencias, ajustes, movimientos y protección ante concurrencia.
- `internal-invoicing`: facturas internas desde órdenes o manuales y representación PDF.
- `storefront-experience`: identidad de tienda online, temas, layout público, navegación, landing, avisos y confirmaciones.
- `backoffice-experience`: identidad administrativa, dashboard, temas, navegación, filtros y listados.
- `customer-wishlist`: lista de productos deseados de cada cliente.
- `store-profile`: datos de identidad y dirección física de la empresa usados en documentos comerciales.

### Modified Capabilities

Ninguna; no existen especificaciones previas.

## Impact

Se crearán las aplicaciones web y API, el contrato HTTP compartido, la persistencia PostgreSQL y componentes visuales reutilizables con sistemas de diseño separados. El dashboard requiere agregados de la API según rol; las preferencias de tema pertenecen a la presentación. Se amplían modelos, búsquedas y listados para categorías, etiquetas, deseos, imágenes de producto y perfil de empresa. El seed y sus imágenes serán recursos de demostración en desarrollo, no datos de producción. La primera versión se limita a una tienda para Perú con facturas internas: no integra pasarela de pago, emisión fiscal electrónica, envíos ni devoluciones. Las reglas tributarias y de comprobantes fiscales deberán tratarse en un cambio posterior si se incorporan.
