# Tasks

## 1. Base del monorepo y contrato

- [ ] 1.1 Crear workspaces `apps/web`, `apps/api` y `packages/api-contract` con comandos independientes; verificar que web y API arrancan por separado.
- [ ] 1.2 Configurar PostgreSQL de desarrollo, migraciones y variables de entorno separadas; verificar que la API conecta y migra desde una base vacía sin que web tenga credenciales de BD.
- [ ] 1.3 Definir el contrato OpenAPI inicial, portada y galería ordenada de producto, errores estables y generación del cliente tipado; verificar que el contrato valida y el cliente se genera.
- [ ] 1.4 Definir en OpenAPI la estructura común `items`, `page`, `pageSize`, `total` y `totalPages`, además de búsqueda, filtros y sugerencias; verificar el contrato de todos los listados y permisos de autocompletado.
- [ ] 1.5 Crear layouts reutilizables y visualmente distintos para tienda y backoffice, logo SVG, footer, avisos y diálogo de confirmación accesible con Tailwind; verificar navegación y operación con teclado.
- [ ] 1.6 Definir tokens y componentes de tienda online para temas claro y oscuro, con switch y preferencia propia persistente; verificar tarjetas, precios, acciones y contraste en ambos temas tras recargar.
- [ ] 1.7 Definir tokens administrativos minimalistas y empresariales para temas claro y oscuro, con switch independiente; verificar tablas, formularios, menús y diálogos en ambos temas sin cambiar el storefront.

## 2. Identidad y autorización

- [ ] 2.1 Implementar registro USER, login, logout y sesiones revocables; verificar pruebas de credenciales inválidas, rol público forzado y sesión cerrada.
- [ ] 2.2 Implementar permisos ADMIN/BILLING/USER, propiedad de recursos y protección CSRF; verificar pruebas de acceso ajeno y operaciones denegadas.
- [ ] 2.3 Crear pantallas de registro/login y sesión en web mediante REST; verificar registro, ingreso y salida desde el navegador.
- [ ] 2.4 Implementar consulta y cambio de rol por ADMIN; verificar que BILLING y USER no pueden elevar permisos y que el cambio rige en la siguiente petición.
- [ ] 2.5 Añadir búsqueda y paginación de usuarios/clientes en API y tabla administrativa; verificar filtros, total de resultados y acceso exclusivo de ADMIN.
- [ ] 2.6 Preparar seed explícito de desarrollo para una cuenta ADMIN y una USER con credenciales de entorno; verificar login y permisos, segunda ejecución sin duplicados y rechazo en producción.

## 3. Catálogo e inventario

- [ ] 3.1 Crear modelos, migraciones y API para producto con portada y galería ordenada, marca de destacado, categoría con posición opcional 1 o 2 en home, etiquetas, existencias y movimientos; verificar precio y stock no negativos, portada única, posiciones y slugs únicos e integridad de referencias.
- [ ] 3.2 Implementar alta, edición, marca de destacado y desactivación de productos por ADMIN y ajustes auditables de inventario; verificar permisos, validación, visibilidad pública de destacados activos y conservación de historial.
- [ ] 3.3 Implementar administración de categorías, selección y orden de hasta 2 categorías activas para la home, asociación de etiquetas y slugs estables; verificar creación, edición, desactivación, posiciones únicas, colisiones y conservación de referencias.
- [ ] 3.4 Implementar API pública y administrativa de productos y categorías con búsqueda, filtros combinados y paginación uniforme para listados; exponer selecciones de home limitadas a 3 destacados recientes, 9 recientes y 3 recientes por cada una de las 2 categorías posicionadas, sin paginación; verificar orden estable, exclusión de inactivos, límites, totales filtrados y parámetros inválidos.
- [ ] 3.5 Implementar API paginada de movimientos de inventario; verificar búsqueda por producto, total filtrado y permisos de ADMIN.
- [ ] 3.6 Preparar seed repetible de desarrollo con 20 productos, categorías, etiquetas, stock e imágenes locales servidas por la API; incluir al menos 3 destacados activos y 2 categorías activas posicionadas con 3 productos activos cada una; verificar al menos portada y otra imagen por producto, secciones pobladas, disponibilidad de recursos y ausencia de duplicados en la segunda ejecución.
- [ ] 3.7 Crear home comercial con hero, buscador y secciones ordenadas de 3 destacados, 9 recientes y hasta 3 productos por cada una de 2 categorías seleccionadas, sin paginador; crear catálogo completo con búsqueda/filtros/paginador y controles administrativos de destacados y categorías de home; verificar enlaces al catálogo completo o filtrado, portada en tarjetas, secciones vacías, posibles repeticiones, uso exclusivo de REST y estados activos/inactivos.
- [ ] 3.8 Crear galería tipo carrusel en el detalle de producto; verificar orden de imágenes, portada inicial, controles de avance/retroceso, selección y navegación con teclado.
- [ ] 3.9 Crear modelo, API y formulario administrativo de perfil de empresa con nombre visible, razón social, identificador fiscal y dirección física; verificar validación, permisos y actualización del nombre en el header.

## 4. Carrito

- [ ] 4.1 Implementar carrito persistente, líneas, edición, eliminación y vaciado con totales calculados por la API; verificar cantidades límite, producto inactivo y falta de stock.
- [ ] 4.2 Crear interfaz de carrito y controles de cantidad; verificar cambios de total y aviso cuando el stock cambia después de agregar una línea.
- [ ] 4.3 Implementar lista de deseos privada y paginada sin reserva de stock; verificar unicidad por usuario/producto, permisos y producto desactivado.
- [ ] 4.4 Crear interfaz de deseos y contador del carrito en navbar; verificar agregar/quitar deseos, confirmación antes de quitar y actualización del contador tras cambios del carrito.

## 5. Checkout y órdenes

- [ ] 5.1 Implementar transacción de checkout con recálculo, aceptación de precio, copia de datos de empresa, descuento de stock, movimientos y vaciado de carrito; verificar éxito, perfil requerido y reversión completa ante un fallo.
- [ ] 5.2 Añadir clave de idempotencia y protección de la última unidad bajo concurrencia; verificar que reintentos no duplican órdenes y solo una compra simultánea prospera.
- [ ] 5.3 Implementar API paginada de Mis Compras y búsqueda/filtros administrativos de órdenes; verificar instantáneas de empresa y productos, totales filtrados y acceso solo al propietario o personal autorizado.
- [ ] 5.4 Crear pantallas de checkout, confirmación, Mis Compras y gestión administrativa; verificar precio actualizado, conflicto de stock y estados EN_PROCESO/FACTURADO.

## 6. Facturación interna

- [ ] 6.1 Crear modelos y numeración transaccional de facturas con vínculo opcional y único a orden; verificar unicidad y ausencia de número consumido en una transacción fallida.
- [ ] 6.2 Implementar emisión desde orden y emisión manual con destinatario registrado o externo y copia histórica de empresa; verificar cambio atómico a FACTURADO solo en el primer caso, doble solicitud concurrente y ausencia de efecto sobre inventario.
- [ ] 6.3 Implementar consulta y PDF inmutable marcado como documento interno; verificar contenido, descarga repetida y acceso denegado a USER.
- [ ] 6.4 Implementar búsqueda, filtros y paginación de facturas, más sugerencias limitadas de productos y clientes para personal autorizado; verificar totales, permisos y que seleccionar productos no modifica stock.
- [ ] 6.5 Crear interfaz administrativa de listado, emisión desde orden, emisión manual con autocompletado y destinatario externo, y descarga PDF; verificar ambos flujos desde el navegador.

## 7. Integración de despliegue

- [ ] 7.1 Configurar encaminamiento `/api` hacia el backend y variables de entorno por aplicación; verificar web y API desplegables independientemente y sesiones funcionales bajo el mismo origen.
- [ ] 7.2 Implementar resumen REST autorizado y dashboard inicial del backoffice; verificar indicadores de productos activos, productos sin stock, órdenes EN_PROCESO y facturas para ADMIN, y solo órdenes/facturas para BILLING.
- [ ] 7.3 Verificar avisos de éxito/error en login, logout, productos, carrito y demás mutaciones, y diálogo previo a eliminación/desactivación; comprobar que cancelar no envía cambios a la API.
- [ ] 7.4 Ejecutar recorrido integrado home con 3 destacados, 9 recientes y 2 categorías ordenadas con 3 productos cada una → catálogo paginado de 20 ejemplos → galería → deseos/carrito → checkout → Mis Compras → factura → PDF y verificar datos de empresa, permisos, stock y temas independientes de extremo a extremo.
