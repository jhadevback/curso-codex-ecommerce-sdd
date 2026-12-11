# Spec Delta

## Purpose

Ofrece una tienda pública coherente y reutilizable para descubrir productos, navegar, comprar y recibir confirmación visible de las acciones.

## ADDED Requirements

### Requirement: Identidad visual de tienda online
El storefront SHALL usar una presentación comercial distinta del backoffice, con jerarquía visible para productos, imágenes, precios, disponibilidad y acciones de compra.

#### Scenario: Catálogo comercial
- **WHEN** un visitante abre la home o el catálogo
- **THEN** reconoce los productos como elementos comprables con imagen, precio y acceso claro al detalle o carrito, sin adoptar el aspecto de un panel administrativo

### Requirement: Temas independientes de la tienda
El storefront SHALL ofrecer un control accesible para elegir tema claro u oscuro y SHALL conservar esa preferencia para visitas posteriores en el mismo navegador, sin cambiar el tema del backoffice.

#### Scenario: Cambiar tema público
- **WHEN** una persona selecciona el tema oscuro en la tienda
- **THEN** las páginas públicas usan el tema oscuro y mantienen legibles texto, controles e imágenes

#### Scenario: Preferencia separada
- **WHEN** la persona vuelve a la tienda después de usar el backoffice con otro tema
- **THEN** la tienda conserva su propia selección

### Requirement: Plantilla pública reutilizable
La tienda SHALL presentar un encabezado con navegación superior, un cuerpo de página y un pie de página coherentes en home, catálogo, detalle, carrito y páginas de cuenta.

#### Scenario: Navegación entre páginas
- **WHEN** un visitante cambia de la home al detalle de un producto
- **THEN** conserva la navegación superior y el pie de página de la tienda

### Requirement: Navegación contextual
El encabezado SHALL mostrar el nombre de la tienda con logo SVG, enlace a home, enlace al carrito con cantidad total de unidades y enlaces de login o logout según la sesión.

#### Scenario: Carrito actualizado
- **WHEN** USER agrega unidades al carrito o cambia su cantidad
- **THEN** el contador del enlace al carrito refleja la cantidad actual

#### Scenario: Sesión iniciada
- **WHEN** USER inicia sesión
- **THEN** la navegación presenta las opciones de cuenta y logout en lugar del enlace de login

### Requirement: Home con hero y búsqueda
La home SHALL mostrar un hero con imagen temática de tecnología y superposición semitransparente que mantenga legible el contenido, además de un buscador que lleve al catálogo filtrado.

#### Scenario: Búsqueda desde hero
- **WHEN** un visitante envía un término desde el buscador del hero
- **THEN** ve el catálogo paginado filtrado por ese término

### Requirement: Secciones de productos en home
Debajo del hero, la home SHALL mostrar, en este orden, los 3 productos destacados activos más recientes, los 9 productos activos más recientes y hasta 3 productos activos recientes de cada una de las 2 categorías activas seleccionadas y ordenadas por ADMIN. Las secciones SHALL usar el orden estable y los límites devueltos por la API, no tendrán paginador y ofrecerán acceso al catálogo completo o a la vista filtrada de la categoría. Un producto MAY aparecer en varias secciones.

#### Scenario: Home con catálogo amplio
- **WHEN** hay más productos elegibles que los límites de cada sección
- **THEN** la home muestra primero 3 destacados, luego 9 recientes y después las 2 categorías en el orden administrado, con 3 productos por categoría, sin paginador

#### Scenario: Home con pocos productos o categorías
- **WHEN** alguna selección contiene menos productos o hay menos de 2 categorías activas seleccionadas
- **THEN** la home muestra solo los elementos disponibles y omite las secciones vacías, sin completar con elementos inactivos

#### Scenario: Producto presente en varias secciones
- **WHEN** un producto destacado también está entre los 9 más recientes o en una categoría seleccionada
- **THEN** puede mostrarse en cada sección correspondiente sin alterar el orden ni el límite de las otras selecciones

### Requirement: Catálogo completo separado
La página de productos SHALL ofrecer todos los productos activos mediante búsqueda, filtros y paginación desde la API, independientemente del límite de la home.

#### Scenario: Navegar desde home
- **WHEN** un visitante sigue el enlace para ver todos los productos
- **THEN** llega al catálogo completo con buscador, filtros y paginador

### Requirement: Galería en detalle de producto
El detalle SHALL mostrar la portada y las imágenes adicionales en un carrusel accesible, con controles para avanzar, retroceder y seleccionar una imagen sin alterar la selección de producto.

#### Scenario: Recorrer imágenes
- **WHEN** un visitante abre un producto con varias imágenes y usa los controles del carrusel
- **THEN** la imagen principal visible cambia siguiendo el orden de la galería

#### Scenario: Navegación por teclado
- **WHEN** un visitante enfoca los controles del carrusel y usa el teclado
- **THEN** puede recorrer las imágenes y conocer cuál está seleccionada

### Requirement: Filtros públicos colapsables
El catálogo SHALL mostrar filtros en una barra lateral izquierda colapsable; al aplicarlos, la lista y el total se actualizan desde la API y la paginación vuelve al inicio.

#### Scenario: Contraer filtros
- **WHEN** un visitante contrae la barra de filtros
- **THEN** el catálogo sigue visible y los filtros seleccionados permanecen aplicados

### Requirement: Avisos de operación
La interfaz SHALL mostrar mensajes breves de éxito o error tras operaciones de autenticación, productos, carrito y demás mutaciones, sin ocultar el resultado de la operación.

#### Scenario: Agregar al carrito
- **WHEN** USER agrega un producto correctamente
- **THEN** ve un aviso de confirmación y el contador del carrito actualizado

#### Scenario: Error al iniciar sesión
- **WHEN** el login falla
- **THEN** ve un aviso de error comprensible sin aparecer como autenticado

### Requirement: Confirmación de eliminación
Antes de una operación de eliminación o retiro iniciada en la interfaz, el sistema SHALL pedir confirmación mediante un diálogo modal y SHALL permitir cancelarla sin modificar datos.

#### Scenario: Cancelar eliminación de línea
- **WHEN** USER cancela el diálogo para quitar una línea del carrito
- **THEN** la línea permanece en el carrito
