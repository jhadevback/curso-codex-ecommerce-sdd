# Spec Delta

## Purpose

Registra documentos internos de facturación para Perú, vinculados opcionalmente a una orden, y ofrece una copia PDF estable.

## ADDED Requirements

### Requirement: Factura desde orden
ADMIN o BILLING SHALL poder emitir una factura interna desde una orden EN_PROCESO; la emisión SHALL conservar datos e importes de la orden, incluidos los datos históricos de empresa, y cambiarla a FACTURADO de manera consistente.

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
ADMIN o BILLING SHALL poder emitir una factura interna sin orden para un cliente registrado o destinatario externo, con datos del destinatario, líneas, importes, fecha y datos vigentes de empresa, sin afectar existencias.

#### Scenario: Emisión manual válida
- **WHEN** BILLING aporta los datos obligatorios y líneas válidas
- **THEN** se crea una factura con número único y sin referencia de orden

#### Scenario: Datos incompletos
- **WHEN** faltan destinatario o líneas válidas
- **THEN** la emisión se rechaza sin consumir numeración ni modificar inventario

#### Scenario: Cliente externo
- **WHEN** BILLING ingresa los datos válidos de un destinatario que no tiene cuenta
- **THEN** se puede emitir la factura manual sin crear una cuenta de usuario

### Requirement: Selección asistida para factura manual
El sistema SHALL ofrecer sugerencias buscables de productos y clientes registrados durante la factura manual, sin impedir la entrada de destinatarios externos.

#### Scenario: Buscar producto
- **WHEN** BILLING escribe parte del nombre de un producto
- **THEN** recibe sugerencias coincidentes y puede seleccionar uno para completar una línea, sin descontar stock

#### Scenario: Buscar cliente
- **WHEN** BILLING escribe parte del nombre o correo de un cliente registrado
- **THEN** recibe sugerencias coincidentes y puede usar sus datos como destinatario

### Requirement: PDF y consulta
ADMIN y BILLING SHALL poder consultar y descargar un PDF que reproduzca los datos de una factura emitida. El documento SHALL identificarse como interno y no como comprobante fiscal electrónico.

#### Scenario: Descarga repetida
- **WHEN** se solicita de nuevo el PDF de una factura
- **THEN** se obtiene su representación sin emitir otra factura ni alterar sus datos

#### Scenario: Acceso sin permiso
- **WHEN** USER intenta gestionar o descargar una factura administrativa
- **THEN** la API deniega la operación

### Requirement: Listado administrativo de facturas
La API SHALL permitir a ADMIN y BILLING buscar, filtrar y paginar facturas por número, destinatario, fecha y origen manual o de orden con la estructura de paginación común.

#### Scenario: Facturas filtradas
- **WHEN** BILLING solicita una página de facturas de un destinatario
- **THEN** recibe las facturas coincidentes, su total filtrado y los metadatos de paginación

### Requirement: Datos de empresa inmutables en factura
Cada factura SHALL conservar una copia de la razón social, identificador fiscal y dirección física de la tienda vigentes al emitirla, excepto la factura de orden, que SHALL usar los datos históricos de esa orden.

#### Scenario: Cambio de perfil posterior
- **WHEN** ADMIN cambia la dirección física de la tienda después de emitir una factura
- **THEN** la factura y su PDF conservan la dirección original
