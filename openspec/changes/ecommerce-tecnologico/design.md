# Design

## Context

El repositorio contiene la planificación OpenSpec, sin aplicaciones implementadas. Ver `proposal.md` para el motivo y las especificaciones de este cambio para el comportamiento esperado. El primer checkout confirma una orden sin procesar pagos; las facturas son documentos internos para Perú.

## Goals / Non-Goals

**Goals:**

- Mantener web y API como procesos independientes y hacer de REST el único límite de datos del frontend.
- Concentrar invariantes comerciales, autorización y transacciones en el backend.
- Permitir validar el contrato y los escenarios de concurrencia de forma automatizada.
- Reutilizar estructura visual y comportamiento de búsqueda, filtros, paginación y avisos sin duplicar lógica de dominio en la web.
- Dar a la tienda y al backoffice identidades visuales separadas, cada una con temas claro y oscuro propios.

**Non-Goals:**

- Pasarela de pagos, emisión fiscal electrónica, logística, devoluciones, múltiples almacenes o variantes de producto.
- Reservar stock al agregar al carrito, microservicios o acceso directo de Next.js a PostgreSQL.

## Decisions

### Monorepo y límites

Usar `apps/web` (Next.js/TypeScript), `apps/api` (NestJS/TypeScript) y `packages/api-contract` para OpenAPI y tipos/cliente generados. Un workspace de paquetes coordina dependencias; cada aplicación tendrá comando y configuración de ejecución propios. Next.js renderiza catálogo y paneles y consume la API por HTTP tanto en servidor como en navegador. Las solicitudes del navegador a `/api` se encaminan a la API en el despliegue; Next.js no tendrá Route Handlers ni Server Actions de negocio. Alternativa considerada: API dentro de Next.js; se descarta porque debilita la independencia requerida.

### Backend modular

Un servicio NestJS contiene módulos de catálogo, acceso, carrito, órdenes, inventario y facturación. Cada módulo separa transporte REST, aplicación, dominio y persistencia. Las dependencias entre módulos pasan por servicios de aplicación definidos, no por acceso a tablas ajenas. Un solo PostgreSQL y un solo propietario de migraciones permiten transacciones para checkout y emisión. Alternativa: microservicios con datos separados; añade coordinación distribuida innecesaria para este alcance.

### Modelo y dinero

`Product` tiene id, nombre, descripción, precio final en PEN, fecha de creación, estado, slug, marca de destacado para la home y una categoría principal. `ProductImage` aporta URL, texto alternativo, posición y marca de portada; cada producto tiene una portada y una galería ordenada que la incluye. `Category` tiene nombre, slug, estado y una posición opcional 1 o 2 para la home; ADMIN selecciona y ordena estas categorías, con posiciones únicas y solo categorías activas visibles. `Tag` permite varias etiquetas por producto. Slugs únicos por tipo y estables tras publicar evitan que cambios de nombre rompan enlaces. Cada producto representa una unidad vendible; no hay variantes iniciales. `InventoryBalance` y `InventoryMovement` son dueños del stock; la respuesta de producto incorpora la cantidad vendible. `Cart` y `CartItem` pertenecen a `User`; `WishlistItem` guarda una referencia única por usuario y producto, sin reservar stock. `StoreProfile` contiene nombre visible, razón social, identificador fiscal y dirección física; su identidad comercial se copia a la orden y a la factura. `Order` y `OrderLine` almacenan instantáneas de comprador, empresa, productos e importes. `Invoice` y `InvoiceLine` son independientes y `Invoice.orderId` es opcional y único cuando existe. Usar unidades monetarias menores enteras y cantidades enteras positivas; el precio mostrado es final y el total inicial es la suma de líneas, sin cálculo tributario separado. Alternativa: guardar stock editable en Product o importes flotantes; introduce dos fuentes de verdad y errores de redondeo.

### Checkout e inventario

El carrito y la lista de deseos no reservan. Al confirmar, la API verifica autenticación, perfil de empresa completo, clave de idempotencia, carrito no vacío, productos activos, precios aceptados y existencias. Una transacción bloquea o actualiza condicionalmente las filas de existencias en orden estable, crea orden y líneas con datos históricos de empresa, registra salidas, reduce stock y vacía el carrito. Ante cualquier fallo se revierte todo. La API informa al usuario de un cambio de precio antes de aceptar un total nuevo. Una restricción de stock no negativo y pruebas concurrentes respaldan la regla. No se crea una orden parcial. Alternativa: reservar al añadir al carrito; requiere expiraciones y dejaría unidades inmovilizadas por carritos abandonados.

### Órdenes y facturación

La orden nace EN_PROCESO y pasa a FACTURADO solo al emitir su factura. Para este primer alcance, la gestión de órdenes por ADMIN/BILLING cubre listado, detalle y facturación; cancelaciones y despacho quedan fuera porque requieren nuevas reglas de restitución y logística. La emisión desde orden, numeración interna y cambio de estado ocurren en una transacción. Una restricción única sobre `orderId` impide doble facturación incluso bajo concurrencia. La factura de orden toma los datos de empresa de la orden, aunque el perfil haya cambiado. La factura manual no referencia orden ni inventario y toma los datos vigentes del perfil. El formulario permite seleccionar un cliente registrado mediante autocompletado o ingresar un destinatario externo, y seleccionar productos mediante autocompletado para completar líneas sin descontar stock. Un contador transaccional asigna un número interno único y no consume número si la transacción falla. Las facturas emitidas son inmutables; el PDF se genera desde la instantánea guardada, marcado como documento interno. Alternativa: numeración mediante secuencia simple; puede dejar saltos al revertir transacciones.

### Identidad y autorización

La API gestiona credenciales y sesiones en cookies Secure/HttpOnly/SameSite, con expiración y revocación al cerrar sesión. El despliegue bajo un mismo origen facilita llamadas del navegador; las mutaciones protegidas usan verificación de origen y token CSRF. Los permisos se comprueban en API por operación y por propiedad del recurso. Registro público siempre crea USER; ADMIN puede cambiar roles. El frontend solo refleja permisos para mostrar acciones. Alternativa: autorización solo en rutas de Next.js; no protege llamadas directas a la API.

### Contrato, imágenes y errores

Definir OpenAPI para recursos, paginación, filtros, búsqueda, imágenes ordenadas, sugerencias de autocompletado y errores de validación, conflicto de stock/precio, autenticación y permisos. Todos los endpoints de listado devuelven `items`, `page`, `pageSize`, `total` y `totalPages` calculados por backend; búsqueda y filtros se aplican antes de paginar. La home solicita a la API tres selecciones limitadas sin paginación: 3 productos activos destacados recientes, 9 productos activos recientes y hasta 3 productos activos recientes por cada una de las 2 categorías activas posicionadas por ADMIN. La API ordena productos por fecha de creación descendente e id para desempatar, y categorías por su posición; cada sección conserva su propio límite, por lo que un producto puede repetirse. Si una selección está vacía, la web omite esa sección. La ruta de catálogo completo usa el contrato paginado existente. Las sugerencias de productos y clientes se consultan a la API con límite de resultados y permisos adecuados; no se descarga el listado completo al navegador. El cliente tipado se genera desde el contrato; los modelos de base de datos no se comparten con web. ADMIN proporciona URLs válidas y ordenadas para portada y galería; la carga de imágenes por usuarios queda fuera. La API responde con errores estables para que la web muestre la causa y conserve el carrito en un fallo de checkout.

### Experiencia pública y backoffice

La web tendrá dos layouts reutilizables. El público mantiene header con navbar superior, nombre de tienda y logo SVG, contador del carrito, enlaces de sesión, área de contenido y footer. La home suma un hero con imagen tecnológica y superposición semitransparente que preserve legibilidad, además de buscador y, debajo, las secciones sin paginador en este orden: 3 destacados recientes, 9 recientes del catálogo y hasta 3 recientes de cada una de 2 categorías seleccionadas. Cada sección ofrece enlace al catálogo completo o filtrado por categoría. El catálogo coloca buscador, filtros colapsables a la izquierda y paginador. Las tarjetas usan la portada; el detalle utiliza un carrusel accesible con controles de teclado, indicador de selección y texto alternativo para la galería entregada por la API. El backoffice sitúa navegación colapsable a la izquierda y filtros colapsables a la derecha para no competir con ella; cada tabla administrativa tiene búsqueda encima y utiliza paginación de backend. En pantallas estrechas, los paneles se presentan como controles plegables accesibles. Alternativa: filtros y navegación administrativa en el mismo lateral; se descarta por confundir dos funciones distintas.

### Datos de demostración

Preparar un seed explícito para desarrollo con 20 productos tecnológicos, categorías, etiquetas, precios, existencias iniciales y al menos dos imágenes por producto, una marcada como portada. Marcar al menos 3 productos activos como destacados y posicionar 2 categorías activas con al menos 3 productos activos cada una para demostrar las secciones de la home. Incluir recursos visuales locales de demostración servidos por la API para que la tienda no dependa de URLs externas al probarse; usar imágenes propias o con permiso de uso. Fijar slugs y referencias estables para que repetir el seed no duplique productos, cuentas ni movimientos iniciales de inventario. Preparar una cuenta ADMIN y una USER con contraseñas obtenidas de variables de entorno de desarrollo y almacenadas de forma segura; rechazar el seed en producción. Alternativa: imágenes remotas y credenciales fijas en el repositorio; se descarta por fragilidad y exposición de secretos. El seed no sustituye las migraciones ni requiere habilitar carga de archivos.

La identidad pública sigue patrones visuales de una tienda online: hero comercial, tarjetas de producto con imagen y precio destacados y acciones claras de exploración y compra. La identidad administrativa usa composición de dashboard, tablas y formularios sobrios, una paleta empresarial y menor énfasis decorativo. Compartir componentes accesibles y patrones de interacción cuando convenga, pero usar tokens de color, tipografía y superficie separados y acotados a cada layout. Alternativa: una paleta global para ambas áreas; se descarta porque diluiría la diferenciación solicitada.

Cada layout expone su propio switch claro/oscuro. Guardar las preferencias en dos cookies no sensibles del navegador, una para storefront y otra para backoffice, y aplicar el tema al renderizar el layout para evitar un destello del tema equivocado. Sin preferencia previa, iniciar en claro. Los tokens de Tailwind/CSS se aplican bajo la raíz del layout, no globalmente; el cambio de un tema no altera el otro. Verificar contraste, foco visible y estados de tablas, modales, tarjetas e imágenes en ambos temas. Alternativa: persistir el tema en la cuenta; exigiría llamadas y estado de servidor sin aportar valor a esta primera versión.

La entrada del backoffice es un dashboard con tarjetas de indicadores procedentes de un resumen REST autorizado, sin descargar listados completos para contar elementos. ADMIN consulta productos activos, productos sin stock, órdenes EN_PROCESO y facturas; BILLING recibe solo órdenes EN_PROCESO y facturas. Los agregados se calculan en la API respetando el rol. Alternativa: agregar los listados en el navegador; aumenta tráfico y puede revelar datos fuera de permiso.

Un sistema compartido de avisos muestra éxito o error de las mutaciones, incluidos login/logout, productos y carrito, incluso tras navegación. Para eliminación o desactivación, usar un diálogo accesible estilizado con Tailwind y acciones de confirmar/cancelar; evita añadir SweetAlert2 para una necesidad que el sistema visual puede resolver. La eliminación solo se envía a la API tras confirmar. El logo SVG es un recurso visual de la web; el nombre visible proviene del perfil de empresa.

## Risks / Trade-offs

- [Stock cambia entre carrito y checkout] → Revalidar dentro de la transacción y explicar el conflicto sin borrar el carrito.
- [Reintentos o solicitudes concurrentes duplican órdenes/facturas] → Clave de idempotencia, índices únicos y pruebas de concurrencia.
- [Documento interno confundido con comprobante fiscal] → Etiqueta visible en UI/PDF y ausencia de afirmaciones de validez tributaria.
- [Sesiones en cookie exponen mutaciones a CSRF] → Verificación de origen y token CSRF además de atributos seguros.
- [Una sola base concentra carga y acoplamiento] → Límites de módulo, índices y observabilidad antes de considerar separación física.
- [Filtros y búsquedas inconsistentes entre módulos] → Contrato de paginación común y pruebas de búsqueda combinada con filtros.
- [Cambios del perfil alteran documentos históricos] → Copiar los datos de empresa al confirmar órdenes y emitir facturas manuales.
- [Autocompletado expone datos de clientes] → Exigir rol administrativo y limitar campos y resultados de las sugerencias.
- [Paletas compartidas mezclan las dos identidades] → Acotar tokens y estilos a cada layout y revisar pantallas representativas de ambas áreas.
- [El tema cambia bruscamente durante la carga] → Leer la preferencia propia de cada layout antes del primer render y probar navegación y recarga.
- [Dashboard muestra indicadores no autorizados] → Componer el resumen en la API según rol y probar permisos de cada agregado.
- [Imágenes externas dejan el catálogo de demostración incompleto] → Incluir recursos locales de ejemplo y comprobar portada y galería de cada producto.
- [Seed repetido duplica cuentas o existencias] → Usar identificadores estables, operación repetible y pruebas de segunda ejecución.

## Migration Plan

Es un proyecto nuevo: crear workspace y migraciones; desplegar PostgreSQL y API antes de la web. Configurar un perfil completo antes de permitir checkout. Ejecutar el seed de productos y cuentas únicamente de forma explícita en desarrollo después de migrar, nunca como paso automático de producción. Las migraciones deben poder revertirse durante desarrollo. No hay datos existentes que transformar.
