# Tasks

## 1. Base del monorepo y contrato

- [ ] 1.1 Crear workspaces `apps/web`, `apps/api` y `packages/api-contract` con comandos independientes; verificar que web y API arrancan por separado.
- [ ] 1.2 Configurar PostgreSQL de desarrollo, migraciones y variables de entorno separadas; verificar que la API conecta y migra desde una base vacía sin que web tenga credenciales de BD.
- [ ] 1.3 Definir el contrato OpenAPI inicial, errores estables y generación del cliente tipado; verificar que el contrato valida y el cliente se genera.

## 2. Identidad y autorización

- [ ] 2.1 Implementar registro USER, login, logout y sesiones revocables; verificar pruebas de credenciales inválidas, rol público forzado y sesión cerrada.
- [ ] 2.2 Implementar permisos ADMIN/BILLING/USER, propiedad de recursos y protección CSRF; verificar pruebas de acceso ajeno y operaciones denegadas.
- [ ] 2.3 Crear pantallas de registro/login y sesión en web mediante REST; verificar registro, ingreso y salida desde el navegador.
- [ ] 2.4 Implementar consulta y cambio de rol por ADMIN; verificar que BILLING y USER no pueden elevar permisos y que el cambio rige en la siguiente petición.

## 3. Catálogo e inventario

- [ ] 3.1 Crear modelos, migraciones y API para producto, existencias y movimientos; verificar precio y stock no negativos e integridad de referencias.
- [ ] 3.2 Implementar alta, edición y desactivación de productos por ADMIN y ajustes auditables de inventario; verificar permisos, validación y conservación de historial.
- [ ] 3.3 Implementar API pública de listado, búsqueda, paginación, detalle y stock disponible; verificar filtros, orden estable y parámetros inválidos.
- [ ] 3.4 Crear home, búsqueda, paginación, detalle y panel de productos/inventario en web; verificar que la UI usa solo REST y refleja productos inactivos y sin stock correctamente.

## 4. Carrito

- [ ] 4.1 Implementar carrito persistente, líneas, edición, eliminación y vaciado con totales calculados por la API; verificar cantidades límite, producto inactivo y falta de stock.
- [ ] 4.2 Crear interfaz de carrito y controles de cantidad; verificar cambios de total y aviso cuando el stock cambia después de agregar una línea.

## 5. Checkout y órdenes

- [ ] 5.1 Implementar transacción de checkout con recálculo, aceptación de precio, descuento de stock, movimientos y vaciado de carrito; verificar éxito y reversión completa ante un fallo.
- [ ] 5.2 Añadir clave de idempotencia y protección de la última unidad bajo concurrencia; verificar que reintentos no duplican órdenes y solo una compra simultánea prospera.
- [ ] 5.3 Implementar API de Mis Compras y consulta administrativa de órdenes; verificar instantáneas históricas, paginación y acceso solo al propietario o personal autorizado.
- [ ] 5.4 Crear pantallas de checkout, confirmación, Mis Compras y gestión administrativa; verificar precio actualizado, conflicto de stock y estados EN_PROCESO/FACTURADO.

## 6. Facturación interna

- [ ] 6.1 Crear modelos y numeración transaccional de facturas con vínculo opcional y único a orden; verificar unicidad y ausencia de número consumido en una transacción fallida.
- [ ] 6.2 Implementar emisión desde orden y emisión manual, con cambio atómico a FACTURADO solo en el primer caso; verificar doble solicitud concurrente, permisos y ausencia de efecto sobre inventario.
- [ ] 6.3 Implementar consulta y PDF inmutable marcado como documento interno; verificar contenido, descarga repetida y acceso denegado a USER.
- [ ] 6.4 Crear interfaz administrativa de listado, emisión desde orden, emisión manual y descarga PDF; verificar ambos flujos desde el navegador.

## 7. Integración de despliegue

- [ ] 7.1 Configurar encaminamiento `/api` hacia el backend y variables de entorno por aplicación; verificar web y API desplegables independientemente y sesiones funcionales bajo el mismo origen.
- [ ] 7.2 Ejecutar recorrido integrado registro → catálogo → carrito → checkout → Mis Compras → factura → PDF y verificar que datos, permisos y stock coinciden de extremo a extremo.
