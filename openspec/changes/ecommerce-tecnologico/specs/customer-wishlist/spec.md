# Spec Delta

## Purpose

Permite a cada cliente guardar productos de interés y volver a encontrarlos sin reservar existencias ni iniciar una compra.

## ADDED Requirements

### Requirement: Lista de deseos propia
USER SHALL poder agregar y quitar productos de su lista de deseos; un producto SHALL aparecer como máximo una vez por usuario.

#### Scenario: Agregar producto
- **WHEN** USER agrega un producto activo a sus deseos
- **THEN** el producto aparece una vez en su lista y no se modifica el stock

#### Scenario: Agregar de nuevo
- **WHEN** USER intenta agregar otra vez el mismo producto
- **THEN** la lista sigue conteniendo una sola referencia a ese producto

#### Scenario: Quitar producto
- **WHEN** USER confirma que desea quitar un producto
- **THEN** el producto deja de aparecer en su lista sin afectar carrito ni inventario

### Requirement: Consulta privada y paginada
USER SHALL poder consultar únicamente su propia lista de deseos paginada desde la API con la estructura de paginación común.

#### Scenario: Consulta propia
- **WHEN** USER solicita una página de sus deseos
- **THEN** recibe solo sus productos, el total y los metadatos de paginación

#### Scenario: Acceso ajeno
- **WHEN** USER intenta leer o modificar la lista de otra cuenta
- **THEN** la API deniega la operación

### Requirement: Producto retirado
El sistema SHALL señalar los productos deseados que ya no están activos o disponibles y SHALL impedir agregarlos al carrito mientras no puedan comprarse.

#### Scenario: Producto desactivado
- **WHEN** ADMIN desactiva un producto que figura en deseos
- **THEN** la lista conserva la referencia histórica, pero no lo presenta como comprable
