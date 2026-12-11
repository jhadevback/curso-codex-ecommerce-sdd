# Spec Delta

## Purpose

Mantiene los datos identificatorios de la tienda que se muestran en la interfaz y se copian a órdenes y facturas internas.

## ADDED Requirements

### Requirement: Perfil de empresa administrable
ADMIN SHALL poder consultar y editar el nombre visible de la tienda, razón social, identificador fiscal y dirección física; el sistema SHALL rechazar datos obligatorios vacíos.

#### Scenario: Actualización válida
- **WHEN** ADMIN guarda un perfil con todos los campos obligatorios válidos
- **THEN** el perfil vigente se actualiza y queda disponible para futuras órdenes y facturas

#### Scenario: Datos incompletos
- **WHEN** ADMIN intenta guardar el perfil sin razón social o dirección física
- **THEN** la API rechaza el cambio y conserva el perfil anterior

#### Scenario: Edición no autorizada
- **WHEN** BILLING o USER intenta editar el perfil de empresa
- **THEN** la API deniega la operación

### Requirement: Nombre público de tienda
El encabezado de la tienda SHALL mostrar el nombre visible vigente del perfil junto al logo SVG.

#### Scenario: Cambio del nombre visible
- **WHEN** ADMIN cambia el nombre visible de la tienda
- **THEN** la navegación pública muestra el nuevo nombre sin modificar documentos históricos

### Requirement: Datos históricos para documentos
El sistema SHALL copiar razón social, identificador fiscal y dirección física a cada orden al confirmarla y a cada factura manual al emitirla; una factura de orden SHALL usar los datos históricos de la orden.

#### Scenario: Cambio después de compra
- **WHEN** ADMIN modifica el perfil después de que una orden fue confirmada
- **THEN** la orden y su posterior factura conservan los datos anteriores

#### Scenario: Perfil sin configurar
- **WHEN** USER intenta confirmar una compra antes de que exista un perfil completo
- **THEN** la API rechaza el checkout sin crear orden ni descontar stock
