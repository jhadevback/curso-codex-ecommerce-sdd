# Spec Delta

## Purpose

Gestiona la identidad de compradores y personal administrativo y limita cada operación y recurso a quienes tienen permiso.

## ADDED Requirements

### Requirement: Registro y sesión
El sistema SHALL permitir registrar una cuenta USER con credenciales únicas, iniciar sesión y cerrar la sesión activa.

#### Scenario: Registro válido
- **WHEN** una persona se registra con datos válidos y correo no registrado
- **THEN** se crea una cuenta con rol USER sin privilegios administrativos

#### Scenario: Credenciales inválidas
- **WHEN** se intenta iniciar sesión con credenciales incorrectas
- **THEN** no se crea una sesión autenticada

#### Scenario: Cierre de sesión
- **WHEN** una persona autenticada cierra sesión
- **THEN** la sesión deja de autorizar solicitudes posteriores

### Requirement: Roles administrativos
El sistema SHALL reconocer los roles ADMIN, BILLING y USER y SHALL impedir que un registro público se asigne ADMIN o BILLING.

#### Scenario: Asignación pública indebida
- **WHEN** una solicitud pública de registro incluye el rol ADMIN o BILLING
- **THEN** la cuenta no obtiene ese rol

### Requirement: Autorización por operación y propietario
La API SHALL verificar el permiso en cada solicitud; USER solo SHALL acceder a su propio carrito y órdenes, BILLING a órdenes y facturas, y ADMIN a productos, usuarios, inventario, órdenes, facturas y configuración.

#### Scenario: Orden ajena
- **WHEN** USER consulta el identificador de una orden de otra persona
- **THEN** la API deniega el acceso sin revelar su contenido

#### Scenario: Permiso de facturación
- **WHEN** BILLING solicita emitir una factura válida
- **THEN** la API permite la operación

#### Scenario: Permiso de producto
- **WHEN** BILLING intenta editar un producto
- **THEN** la API deniega la operación

### Requirement: Consulta y administración de usuarios
El sistema SHALL permitir a ADMIN consultar y gestionar cuentas y roles; SHALL impedir que una cuenta sin permiso eleve sus privilegios.

#### Scenario: Cambio de rol autorizado
- **WHEN** ADMIN cambia el rol de una cuenta
- **THEN** las solicitudes posteriores de esa cuenta se evalúan con el nuevo rol

#### Scenario: Búsqueda paginada de clientes
- **WHEN** ADMIN busca usuarios por nombre o correo y solicita una página
- **THEN** recibe solo coincidencias autorizadas, su total filtrado y metadatos de paginación comunes

### Requirement: Cuentas de demostración en desarrollo
El entorno de desarrollo SHALL permitir cargar una cuenta ADMIN y una cuenta USER de ejemplo con credenciales configuradas fuera del repositorio; la carga SHALL ser repetible y no SHALL habilitar cuentas de demostración en producción.

#### Scenario: Primera carga de cuentas
- **WHEN** se ejecuta el seed con credenciales de desarrollo configuradas
- **THEN** existen una cuenta ADMIN y una USER utilizables para probar sus permisos respectivos

#### Scenario: Repetición del seed
- **WHEN** se ejecuta de nuevo el seed de desarrollo
- **THEN** no se duplican las cuentas de ejemplo ni se amplían sus roles

#### Scenario: Entorno de producción
- **WHEN** se intenta ejecutar el seed de demostración en producción
- **THEN** se rechaza sin crear cuentas de ejemplo
