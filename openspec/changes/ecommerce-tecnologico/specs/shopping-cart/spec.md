# Spec Delta

## Purpose

Conserva la intención de compra de cada usuario y presenta cantidades e importes estimados antes de crear una orden.

## ADDED Requirements

### Requirement: Gestión de líneas
El sistema SHALL permitir a USER agregar productos activos, cambiar cantidades enteras positivas, eliminar líneas y vaciar su propio carrito.

#### Scenario: Agregar producto
- **WHEN** USER agrega un producto activo con cantidad válida
- **THEN** el carrito contiene una sola línea para ese producto con la cantidad acumulada

#### Scenario: Eliminar línea
- **WHEN** USER elimina una línea de su carrito
- **THEN** la línea deja de aparecer y los totales se recalculan

#### Scenario: Vaciar carrito
- **WHEN** USER vacía su carrito
- **THEN** no quedan líneas y el subtotal y total son cero

### Requirement: Disponibilidad al editar
El sistema SHALL rechazar una cantidad mayor que el stock disponible o correspondiente a un producto inactivo, sin reservar unidades por incluirlas en el carrito.

#### Scenario: Cantidad excesiva
- **WHEN** USER intenta establecer una cantidad superior al stock disponible
- **THEN** la modificación se rechaza y se informa la disponibilidad actual

#### Scenario: Stock cambia después
- **WHEN** el stock cae después de agregar el producto al carrito
- **THEN** el carrito puede mostrar la línea, pero señala que la cantidad debe corregirse antes de comprar

### Requirement: Totales estimados
La API SHALL calcular el subtotal y total estimados desde precios vigentes y cantidades del carrito, en PEN; los importes de la orden se recalculan durante checkout.

#### Scenario: Consulta de carrito
- **WHEN** USER consulta su carrito con líneas válidas
- **THEN** recibe subtotales por línea, subtotal y total estimados calculados por la API
