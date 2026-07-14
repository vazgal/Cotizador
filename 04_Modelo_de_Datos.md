# Deliverable 4: Modelo de Base de Datos (Preliminar)

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 0.1 (Preliminar, sujeta a validación con datos del `tabulador`)

## 1. Introducción

Este documento describe el modelo de datos propuesto para la base de datos SQLite del sistema de cotizaciones. El diseño está normalizado para reducir la redundancia y mejorar la integridad de los datos, y está basado en las entidades y reglas de negocio identificadas en los documentos anteriores.

**Nota:** Este modelo es preliminar y depende en gran medida de las suposiciones sobre el contenido del archivo `tabulador.xlsx`. Las tablas `Material`, `Price`, `Supplier`, y `Service` son hipótesis que deben ser validadas.

## 2. Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    CUSTOMER {
        int id PK
        string name
        string contact_person
        string contact_email
        string address
    }

    PROJECT {
        int id PK
        int customer_id FK
        string name
        string description
        string status
    }

    QUOTE {
        int id PK
        int project_id FK
        int version
        string name
        string status
        datetime created_at
        datetime updated_at
        int author_id FK
        float travel_days
        float operation_days
        int person_count
        int teams_count
        int trips_count
    }

    QUOTE_LINE_ITEM {
        int id PK
        int quote_id FK
        int item_id FK
        string item_type
        float quantity
        float unit_price
        float total_price
    }

    ITEM {
        int id PK
        string name
        string description
        string unit
    }

    MATERIAL {
        int item_id PK
        string sku
        string dimensions
        int supplier_id FK
    }

    SERVICE {
        int item_id PK
        string category
    }

    SUPPLIER {
        int id PK
        string name
        string contact_info
    }

    PARAMETER {
        int id PK
        string key
        string value
        string description
    }

    USER {
        int id PK
        string username
        string hashed_password
        int role_id FK
    }

    ROLE {
        int id PK
        string name
    }
    
    CUSTOMER ||--o{ PROJECT : "tiene"
    PROJECT ||--o{ QUOTE : "contiene"
    USER ||--o{ QUOTE : "crea"
    QUOTE ||--o{ QUOTE_LINE_ITEM : "compuesta por"
    ITEM ||..o{ QUOTE_LINE_ITEM : "refiere a"
    ITEM |o--|| MATERIAL : "es un"
    ITEM |o--|| SERVICE : "es un"
    SUPPLIER ||--o{ MATERIAL : "provee"
    ROLE ||--o{ USER : "tiene un"

```

## 3. Diseño de Tablas

### Tabla: `customers`
Almacena información sobre los clientes.
*   `id` (PK, INTEGER): Identificador único del cliente.
*   `name` (TEXT, NOT NULL): Nombre de la empresa cliente.
*   `contact_person` (TEXT): Persona de contacto.
*   `contact_email` (TEXT): Email de contacto.
*   `address` (TEXT): Dirección del cliente.

### Tabla: `projects`
Agrupa cotizaciones relacionadas para un cliente.
*   `id` (PK, INTEGER): Identificador único del proyecto.
*   `customer_id` (FK, INTEGER): Referencia a `customers.id`.
*   `name` (TEXT, NOT NULL): Nombre del proyecto (ej. "Proyecto Mexicali").
*   `description` (TEXT): Descripción detallada del proyecto.
*   `status` (TEXT): Estado del proyecto (ej. "Activo", "Completado").

### Tabla: `quotes` (Cotizaciones)
El corazón del sistema. Cada registro es una cotización con una versión específica.
*   `id` (PK, INTEGER): Identificador único de la cotización.
*   `project_id` (FK, INTEGER): Referencia a `projects.id`.
*   `version` (INTEGER, NOT NULL, DEFAULT 1): Versión de la cotización. Permite el versionado.
*   `name` (TEXT, NOT NULL): Nombre descriptivo de la cotización.
*   `status` (TEXT, NOT NULL): "Borrador", "Aprobada", "Rechazada", "Cancelada".
*   `created_at` (DATETIME, NOT NULL): Fecha de creación.
*   `updated_at` (DATETIME, NOT NULL): Última fecha de modificación.
*   `author_id` (FK, INTEGER): Referencia a `users.id` del creador.
*   **Campos de Entrada:**
    *   `travel_days` (REAL): Días de trayecto.
    *   `operation_days` (REAL): Días de ejecución en planta.
    *   `person_count` (INTEGER): Número de personas.
    *   `teams_count` (INTEGER): Número de flotillas.
    *   `trips_count` (INTEGER): Número de vueltas.

### Tabla: `items` (Catálogo general)
Tabla maestra para todos los productos, materiales y servicios cotizables.
*   `id` (PK, INTEGER): ID único del ítem.
*   `name` (TEXT, NOT NULL): Nombre del ítem (ej. "Tubería de Acero", "Servicio de Pintura Epóxica").
*   `description` (TEXT): Descripción.
*   `unit` (TEXT, NOT NULL): Unidad de medida (ej. "mL", "pza", "hr").

### Tabla: `materials`
Extensión de `items` para materiales.
*   `item_id` (PK, FK, INTEGER): Referencia a `items.id`.
*   `sku` (TEXT): Código de producto.
*   `dimensions` (TEXT): Dimensiones, diámetro, etc.
*   `supplier_id` (FK, INTEGER): Referencia a `suppliers.id`.

### Tabla: `services`
Extensión de `items` para servicios.
*   `item_id` (PK, FK, INTEGER): Referencia a `items.id`.
*   `category` (TEXT): Categoría del servicio (ej. "Instalación", "Mantenimiento").

### Tabla: `quote_line_items` (Líneas de la Cotización)
Tabla asociativa que detalla el contenido de una cotización.
*   `id` (PK, INTEGER): ID único de la línea.
*   `quote_id` (FK, INTEGER): Referencia a `quotes.id`.
*   `item_id` (FK, INTEGER): Referencia a `items.id`.
*   `item_type` (TEXT): 'material' o 'service' para saber a qué tabla hija apuntar.
*   `quantity` (REAL, NOT NULL): Cantidad del ítem.
*   `unit_price` (REAL, NOT NULL): Precio unitario al momento de cotizar (se congela aquí).
*   `total_price` (REAL, NOT NULL): `quantity * unit_price`.

### Tabla: `suppliers`
Almacena información de proveedores de materiales.
*   `id` (PK, INTEGER): ID único del proveedor.
*   `name` (TEXT, NOT NULL): Nombre del proveedor.
*   `contact_info` (TEXT): Información de contacto.

### Tabla: `parameters`
Tabla clave-valor para configuraciones y parámetros globales.
*   `id` (PK, INTEGER): ID único.
*   `key` (TEXT, UNIQUE, NOT NULL): Nombre del parámetro (ej. `costo_promedio_hotel`, `factor_seguridad_mtls`).
*   `value` (TEXT, NOT NULL): Valor del parámetro.
*   `description` (TEXT): Explicación del parámetro.

### Tablas de Seguridad
*   `users`: Almacena las credenciales y rol de cada usuario.
    *   `id`, `username`, `hashed_password`, `role_id` (FK).
*   `roles`: Define los roles del sistema (ej. "Administrador", "Vendedor").
    *   `id`, `name`.

## 4. Justificación del Diseño

*   **Normalización:** Se separa `Customers`, `Projects` y `Quotes` para evitar redundancia. Un cliente puede tener múltiples proyectos, y un proyecto múltiples cotizaciones (o versiones).
*   **Flexibilidad de Catálogo:** El uso de una tabla `items` genérica con tablas de especialización (`materials`, `services`) permite añadir nuevos tipos de productos cotizables en el futuro sin alterar el esquema principal. Esto se conoce como "Class Table Inheritance".
*   **Historial de Precios:** El precio unitario (`unit_price`) se guarda en `quote_line_items`. Esto es crucial para que las cotizaciones antiguas no cambien si los precios en el catálogo maestro se actualizan.
*   **Parametrización:** La tabla `parameters` centraliza todas las variables de cálculo (costos de hotel, porcentajes de bono, etc.), facilitando su modificación sin tocar el código. Esto reemplaza las celdas de entrada fijas del Excel.
*   **Versionado:** El campo `version` en la tabla `quotes` permite crear duplicados de una cotización y modificarlos, manteniendo un historial de los cambios.

Este modelo servirá de base para el desarrollo del ORM con SQLAlchemy.
