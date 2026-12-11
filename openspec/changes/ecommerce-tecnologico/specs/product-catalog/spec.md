# Spec Delta

## Purpose

Permite descubrir productos tecnológicos disponibles y mantener su información comercial sin alterar el historial de compras.

## ADDED Requirements

### Requirement: Listado público
El sistema SHALL mostrar únicamente productos activos, con búsqueda por nombre o descripción, orden estable y paginación con total de resultados.

#### Scenario: Búsqueda paginada
- **WHEN** un visitante busca un término y solicita una página válida
- **THEN** recibe los productos activos coincidentes, el total de coincidencias y la información de paginación

#### Scenario: Parámetros inválidos
- **WHEN** se solicita una página o tamaño fuera de los límites admitidos
- **THEN** la API rechaza la solicitud con un error de validación

### Requirement: Detalle y disponibilidad
El sistema SHALL exponer id, nombre, descripción, precio en PEN, imagen, fecha de creación, estado y stock disponible de cada producto activo.

#### Scenario: Producto activo
- **WHEN** un visitante abre el detalle de un producto activo
- **THEN** ve sus datos y la disponibilidad actual

#### Scenario: Producto inactivo
- **WHEN** un visitante solicita un producto inactivo
- **THEN** el detalle público no revela el producto como disponible para compra

### Requirement: Administración de productos
El sistema SHALL permitir a ADMIN crear y editar productos con nombre, descripción, precio no negativo, imagen y estado activo o inactivo.

#### Scenario: Alta válida
- **WHEN** ADMIN envía datos válidos para un producto nuevo
- **THEN** el producto se guarda y queda consultable según su estado

#### Scenario: Datos inválidos
- **WHEN** ADMIN envía un precio negativo o faltan campos obligatorios
- **THEN** la operación se rechaza sin modificar el producto

### Requirement: Retiro de productos
El sistema SHALL desactivar productos en lugar de borrarlos cuando tengan referencias en órdenes o movimientos de inventario.

#### Scenario: Producto con historial
- **WHEN** ADMIN retira un producto que figura en una orden
- **THEN** deja de ofrecerse para nuevas compras y la orden conserva sus datos históricos

#### Scenario: Usuario sin permiso
- **WHEN** USER intenta crear, editar o desactivar un producto
- **THEN** la API deniega la operación
