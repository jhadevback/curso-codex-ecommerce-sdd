# Spec Delta

## Purpose

Registra documentos internos de facturación para Perú, vinculados opcionalmente a una orden, y ofrece una copia PDF estable.

## ADDED Requirements

### Requirement: Factura desde orden
ADMIN o BILLING SHALL poder emitir una factura interna desde una orden EN_PROCESO; la emisión SHALL conservar datos e importes de la orden y cambiarla a FACTURADO de manera consistente.

#### Scenario: Emisión válida
- **WHEN** ADMIN o BILLING factura una orden EN_PROCESO
- **THEN** se crea una factura vinculada con número único y la orden pasa a FACTURADO

#### Scenario: Repetición de factura
- **WHEN** se intenta facturar una orden que ya tiene factura
- **THEN** no se crea una segunda factura ni se cambia inventario

#### Scenario: Emisión concurrente
- **WHEN** dos solicitudes intentan facturar a la vez la misma orden
- **THEN** solo una factura queda vinculada a ella

### Requirement: Factura manual
ADMIN o BILLING SHALL poder emitir una factura interna sin orden con datos del destinatario, líneas, importes y fecha, sin afectar existencias.

#### Scenario: Emisión manual válida
- **WHEN** BILLING aporta los datos obligatorios y líneas válidas
- **THEN** se crea una factura con número único y sin referencia de orden

#### Scenario: Datos incompletos
- **WHEN** faltan destinatario o líneas válidas
- **THEN** la emisión se rechaza sin consumir numeración ni modificar inventario

### Requirement: PDF y consulta
ADMIN y BILLING SHALL poder consultar y descargar un PDF que reproduzca los datos de una factura emitida. El documento SHALL identificarse como interno y no como comprobante fiscal electrónico.

#### Scenario: Descarga repetida
- **WHEN** se solicita de nuevo el PDF de una factura
- **THEN** se obtiene su representación sin emitir otra factura ni alterar sus datos

#### Scenario: Acceso sin permiso
- **WHEN** USER intenta gestionar o descargar una factura administrativa
- **THEN** la API deniega la operación
