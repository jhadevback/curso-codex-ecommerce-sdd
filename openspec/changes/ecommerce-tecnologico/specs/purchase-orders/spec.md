# Spec Delta

## Purpose

Convierte un carrito válido en una compra persistente y permite consultar y gestionar su historia sin depender de cambios posteriores del catálogo.

## ADDED Requirements

### Requirement: Confirmación de compra
El sistema SHALL permitir a USER confirmar un carrito no vacío sin cobro integrado; SHALL recalcular precios y disponibilidad y crear una orden EN_PROCESO con líneas, totales y datos de empresa históricos.

#### Scenario: Checkout válido
- **WHEN** USER confirma un carrito con productos activos, stock suficiente y datos requeridos válidos
- **THEN** se crea una orden EN_PROCESO, se descuenta el stock y se vacía el carrito como una sola operación consistente

#### Scenario: Cambio de precio
- **WHEN** el precio vigente difiere del total presentado al usuario al iniciar checkout
- **THEN** la compra no se confirma hasta que USER acepte el total actualizado

#### Scenario: Producto no disponible
- **WHEN** una línea ya no está activa o no tiene stock suficiente al confirmar
- **THEN** no se crea la orden ni se descuenta ningún producto y el carrito conserva sus líneas

### Requirement: Confirmación idempotente
La API SHALL reconocer reintentos del mismo checkout y SHALL evitar que creen varias órdenes o descuenten stock repetidamente.

#### Scenario: Reintento por fallo de red
- **WHEN** USER repite una confirmación ya completada con la misma clave de intento
- **THEN** recibe la referencia de la orden original sin un segundo descuento

### Requirement: Historial y permisos
USER SHALL consultar únicamente sus órdenes en Mis Compras; ADMIN y BILLING SHALL consultar y gestionar las órdenes.

#### Scenario: Consulta propia
- **WHEN** USER abre Mis Compras
- **THEN** ve sus órdenes con estado, fecha, líneas e importes históricos

#### Scenario: Consulta ajena
- **WHEN** USER intenta consultar una orden de otra cuenta
- **THEN** la API deniega el acceso

#### Scenario: Listado paginado de Mis Compras
- **WHEN** USER consulta una página de sus órdenes
- **THEN** recibe únicamente sus órdenes y los metadatos de paginación comunes

#### Scenario: Búsqueda administrativa
- **WHEN** ADMIN o BILLING busca y filtra órdenes por cliente, fecha o estado
- **THEN** recibe la página solicitada y el total de órdenes coincidentes

### Requirement: Estados de orden
Una orden nueva SHALL estar EN_PROCESO; la emisión de su factura SHALL pasarla a FACTURADO. El sistema SHALL impedir transiciones que contradigan una factura ya emitida.

#### Scenario: Orden facturada
- **WHEN** se emite exitosamente una factura desde una orden EN_PROCESO
- **THEN** la orden queda FACTURADO y mantiene sus datos comerciales originales

### Requirement: Identidad de empresa histórica
La orden SHALL conservar una copia de la razón social, identificador fiscal y dirección física vigentes de la tienda al confirmarse.

#### Scenario: Cambio posterior del perfil
- **WHEN** ADMIN edita los datos de empresa después de confirmar una orden
- **THEN** la orden existente conserva los datos de empresa originales
