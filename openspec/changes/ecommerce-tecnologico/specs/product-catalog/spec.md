# Spec Delta

## Purpose

Permite descubrir productos tecnológicos disponibles y mantener su información comercial sin alterar el historial de compras.

## ADDED Requirements

### Requirement: Listado público
El sistema SHALL mostrar únicamente productos activos, con búsqueda por nombre o descripción, filtros por categoría, etiqueta, precio y disponibilidad, orden estable y paginación desde la API con total de resultados.

#### Scenario: Búsqueda paginada
- **WHEN** un visitante busca un término y solicita una página válida
- **THEN** recibe los productos activos coincidentes, el total de coincidencias y la información de paginación

#### Scenario: Filtros combinados
- **WHEN** un visitante combina búsqueda, categoría y disponibilidad
- **THEN** recibe solo productos activos que cumplen todos los criterios y el total corresponde al resultado filtrado

#### Scenario: Parámetros inválidos
- **WHEN** se solicita una página o tamaño fuera de los límites admitidos
- **THEN** la API rechaza la solicitud con un error de validación

### Requirement: Detalle y disponibilidad
El sistema SHALL exponer id, nombre, descripción, precio en PEN, imagen de portada, galería de imágenes, fecha de creación, estado, slug, categoría, etiquetas y stock disponible de cada producto activo.

#### Scenario: Producto activo
- **WHEN** un visitante abre el detalle de un producto activo
- **THEN** ve sus datos y la disponibilidad actual

#### Scenario: Producto inactivo
- **WHEN** un visitante solicita un producto inactivo
- **THEN** el detalle público no revela el producto como disponible para compra

### Requirement: Administración de productos
El sistema SHALL permitir a ADMIN crear y editar productos con nombre, descripción, precio no negativo, portada, imágenes de galería, categoría, etiquetas, slug, estado activo o inactivo y marca de destacado para la home.

#### Scenario: Alta válida
- **WHEN** ADMIN envía datos válidos para un producto nuevo
- **THEN** el producto se guarda y queda consultable según su estado

#### Scenario: Datos inválidos
- **WHEN** ADMIN envía un precio negativo o faltan campos obligatorios
- **THEN** la operación se rechaza sin modificar el producto

#### Scenario: Cambiar producto destacado
- **WHEN** ADMIN activa o desactiva la marca de destacado de un producto
- **THEN** la selección de destacados de la home refleja el cambio si el producto está activo

### Requirement: Imágenes de producto
Cada producto SHALL tener una imagen de portada usada en tarjetas y una galería ordenada para el detalle que incluya la portada; la API SHALL conservar el orden definido por ADMIN.

#### Scenario: Tarjeta de producto
- **WHEN** se muestra un producto en un grid o listado del catálogo
- **THEN** se usa su imagen de portada

#### Scenario: Detalle de producto
- **WHEN** se consulta el detalle de un producto con varias imágenes
- **THEN** la API entrega la galería en el orden configurado e identifica la portada

### Requirement: Retiro de productos
El sistema SHALL desactivar productos en lugar de borrarlos cuando tengan referencias en órdenes o movimientos de inventario.

#### Scenario: Producto con historial
- **WHEN** ADMIN retira un producto que figura en una orden
- **THEN** deja de ofrecerse para nuevas compras y la orden conserva sus datos históricos

#### Scenario: Usuario sin permiso
- **WHEN** USER intenta crear, editar o desactivar un producto
- **THEN** la API deniega la operación

### Requirement: Categorías administrables
El sistema SHALL permitir a ADMIN crear, editar y desactivar categorías con nombre y slug únicos, y asignar hasta dos categorías activas a las posiciones 1 y 2 de la home; una categoría con productos asociados no SHALL borrarse físicamente.

#### Scenario: Crear categoría
- **WHEN** ADMIN crea una categoría con nombre y slug válidos no utilizados
- **THEN** queda disponible para clasificar productos y filtrar el catálogo

#### Scenario: Retirar categoría usada
- **WHEN** ADMIN retira una categoría asociada a productos
- **THEN** se desactiva sin perder las asociaciones históricas y deja de ofrecerse para nuevas asignaciones

#### Scenario: Ordenar categorías de home
- **WHEN** ADMIN asigna o cambia las posiciones de las categorías de home
- **THEN** la API conserva posiciones únicas 1 y 2 y el orden seleccionado, sin permitir una tercera categoría ni publicar una categoría inactiva

### Requirement: Selecciones limitadas para la home
La API SHALL ofrecer tres selecciones sin paginación: los 3 productos activos destacados más recientes, los 9 productos activos más recientes y hasta 3 productos activos más recientes de cada una de las dos categorías activas seleccionadas por ADMIN. Cada selección SHALL ordenarse por fecha de creación descendente e id como desempate; un producto MAY aparecer en más de una sección.

#### Scenario: Productos destacados y recientes
- **WHEN** la home consulta las selecciones y hay más productos elegibles que los límites de cada sección
- **THEN** recibe únicamente los 3 destacados y los 9 recientes correspondientes, aunque un destacado también figure entre los recientes

#### Scenario: Categorías seleccionadas
- **WHEN** hay dos categorías activas posicionadas para la home
- **THEN** la API devuelve ambas en el orden administrado, con hasta 3 productos activos recientes de cada una

#### Scenario: Menos elementos elegibles
- **WHEN** hay menos de 3 destacados, menos de 9 productos activos o menos de 2 categorías activas seleccionadas
- **THEN** cada selección devuelve solo los elementos disponibles, sin completar con productos o categorías inactivos

### Requirement: Etiquetas y slugs
El sistema SHALL permitir asociar varias etiquetas a un producto y SHALL mantener slugs únicos y estables para productos y categorías publicados.

#### Scenario: Etiquetas de producto
- **WHEN** ADMIN asigna etiquetas a un producto
- **THEN** el detalle las muestra y el catálogo permite filtrar por ellas

#### Scenario: Colisión de slug
- **WHEN** ADMIN intenta guardar un slug ya usado por otro recurso del mismo tipo
- **THEN** la API rechaza el cambio sin modificar el recurso

### Requirement: Listados administrativos de catálogo
La API SHALL permitir a ADMIN buscar, filtrar y paginar productos y categorías, incluidos los inactivos, con la estructura de paginación común.

#### Scenario: Administración paginada
- **WHEN** ADMIN busca productos de una categoría con estado inactivo
- **THEN** recibe la página solicitada, el total filtrado y los metadatos de paginación

### Requirement: Catálogo de demostración en desarrollo
El entorno de desarrollo SHALL poder cargarse de forma repetible con 20 productos tecnológicos de ejemplo, cada uno con categoría, precio, stock, portada y al menos otra imagen de galería; el seed SHALL incluir al menos 3 productos destacados activos y 2 categorías activas posicionadas para la home con al menos 3 productos activos cada una, sin duplicar datos al repetir la carga.

#### Scenario: Primera carga de ejemplos
- **WHEN** se ejecuta el seed en una base de desarrollo vacía
- **THEN** quedan disponibles 20 productos de ejemplo con imágenes y existencias para probar catálogo, detalle y las tres secciones de la home

#### Scenario: Repetición del seed
- **WHEN** se ejecuta de nuevo el seed sobre los mismos datos de desarrollo
- **THEN** no se duplican productos ni movimientos iniciales de inventario
