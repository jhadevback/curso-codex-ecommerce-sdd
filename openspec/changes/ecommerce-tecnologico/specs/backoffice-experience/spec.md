# Spec Delta

## Purpose

Ofrece una experiencia administrativa coherente para navegar entre módulos, buscar registros y operar con datos paginados.

## ADDED Requirements

### Requirement: Identidad visual administrativa
El backoffice SHALL presentar una interfaz minimalista, elegante y empresarial con paleta propia, distinta de la identidad comercial del storefront, sin perder legibilidad ni claridad de acciones.

#### Scenario: Cambio entre áreas
- **WHEN** una persona pasa del catálogo público al backoffice
- **THEN** percibe layouts, navegación y tratamiento visual diferenciados, conservando una experiencia coherente dentro de cada área

### Requirement: Dashboard por rol
La entrada del backoffice SHALL mostrar un dashboard con indicadores obtenidos de la API y limitados al rol: ADMIN ve productos activos, productos sin stock, órdenes EN_PROCESO y facturas; BILLING ve órdenes EN_PROCESO y facturas.

#### Scenario: Dashboard de ADMIN
- **WHEN** ADMIN abre el backoffice
- **THEN** ve los cuatro indicadores actualizados sin cargar listas completas en el navegador para contarlos

#### Scenario: Dashboard de BILLING
- **WHEN** BILLING abre el backoffice
- **THEN** ve indicadores de órdenes y facturas, sin datos administrativos de productos o inventario

### Requirement: Temas independientes del backoffice
El backoffice SHALL ofrecer un control accesible para elegir tema claro u oscuro y SHALL conservar esa preferencia para visitas posteriores en el mismo navegador, sin cambiar el tema del storefront.

#### Scenario: Cambiar tema administrativo
- **WHEN** un administrador selecciona el tema oscuro
- **THEN** dashboard, menús, tablas, formularios y diálogos usan el tema oscuro con contenido legible

#### Scenario: Preferencia separada
- **WHEN** la persona cambia el tema del storefront
- **THEN** el backoffice conserva su selección anterior

### Requirement: Plantilla administrativa
El backoffice SHALL usar una plantilla reutilizable con encabezado, área de contenido, pie y menú de navegación lateral izquierdo colapsable para los módulos autorizados.

#### Scenario: Menú contraído
- **WHEN** un administrador contrae el menú izquierdo
- **THEN** el contenido sigue utilizable y puede volver a expandir el menú

#### Scenario: Visibilidad por rol
- **WHEN** BILLING abre el backoffice
- **THEN** solo ve enlaces a las funciones administrativas que tiene autorizadas

### Requirement: Búsqueda y filtros de listados
Los listados de productos, categorías, usuarios, órdenes, facturas e inventario SHALL tener búsqueda sobre la tabla y filtros en un panel lateral derecho colapsable cuando existan criterios de filtro.

#### Scenario: Buscar y filtrar
- **WHEN** un administrador escribe una búsqueda y aplica filtros en un listado
- **THEN** el contenido y el total reflejan ambos criterios y la página vuelve al inicio

#### Scenario: Contraer panel de filtros
- **WHEN** se contrae el panel derecho
- **THEN** la tabla permanece utilizable y los filtros aplicados se conservan

### Requirement: Paginación uniforme desde backend
Todos los listados administrativos SHALL solicitar páginas filtradas a la API y mostrar un total y navegación coherentes; la respuesta SHALL incluir elementos, página, tamaño de página, total y total de páginas.

#### Scenario: Cambio de página
- **WHEN** el administrador solicita la siguiente página de facturas
- **THEN** la API devuelve solo los registros de esa página y el listado mantiene búsqueda y filtros activos

#### Scenario: Página sin resultados
- **WHEN** una búsqueda no devuelve registros
- **THEN** se muestra un estado vacío y el total es cero sin cargar registros de otras páginas

### Requirement: Retroalimentación y confirmación administrativas
Las mutaciones administrativas SHALL mostrar avisos de éxito o error y toda acción de eliminación o desactivación iniciada en la interfaz SHALL requerir confirmación modal previa.

#### Scenario: Producto desactivado
- **WHEN** ADMIN confirma la desactivación de un producto y la API la acepta
- **THEN** ve un aviso de éxito y el listado refleja el nuevo estado

#### Scenario: Cancelar retiro de categoría
- **WHEN** ADMIN cancela el diálogo de retiro de una categoría
- **THEN** la categoría conserva su estado
