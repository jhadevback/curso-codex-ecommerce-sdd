# Spec Delta

## Purpose

Mantiene existencias vendibles por producto y registra sus variaciones para impedir compras que produzcan stock negativo.

## ADDED Requirements

### Requirement: Existencia y movimientos
El inventario SHALL ser la fuente del stock disponible y SHALL registrar cada entrada, ajuste y salida con cantidad, motivo, fecha y actor o referencia de orden.

#### Scenario: Ajuste autorizado
- **WHEN** ADMIN registra un ajuste válido
- **THEN** cambia el stock disponible y queda un movimiento trazable

#### Scenario: Ajuste no autorizado
- **WHEN** USER o BILLING intenta ajustar existencias
- **THEN** la API deniega la operación y el stock permanece igual

### Requirement: Descuento al confirmar
El sistema SHALL descontar existencias al confirmar la orden, junto con su creación; agregar un producto al carrito o emitir una factura no SHALL modificar stock.

#### Scenario: Compra confirmada
- **WHEN** se confirma una orden válida de varias líneas
- **THEN** se registra una salida por cada producto y el stock queda actualizado para todas las líneas

#### Scenario: Factura manual
- **WHEN** se emite una factura manual sin orden
- **THEN** no se crea un movimiento de inventario

### Requirement: Protección ante concurrencia
El sistema SHALL impedir stock negativo y SHALL aceptar como máximo las compras que puedan cubrirse con las unidades disponibles, incluso si ocurren simultáneamente.

#### Scenario: Última unidad
- **WHEN** dos usuarios confirman simultáneamente la compra de la última unidad
- **THEN** solo una orden se confirma y la otra recibe un error de disponibilidad sin descuento parcial

### Requirement: Disponibilidad pública
La API SHALL presentar la cantidad vendible actual a catálogo y carrito sin permitir que esos módulos la modifiquen directamente.

#### Scenario: Lectura de disponibilidad
- **WHEN** se consulta un producto activo
- **THEN** la disponibilidad mostrada corresponde al stock vendible vigente

### Requirement: Listado administrativo de movimientos
La API SHALL permitir a ADMIN buscar, filtrar y paginar movimientos de inventario con la estructura de paginación común.

#### Scenario: Movimientos de un producto
- **WHEN** ADMIN filtra movimientos por producto y solicita una página
- **THEN** recibe solo los movimientos coincidentes, su total filtrado y los metadatos de paginación
