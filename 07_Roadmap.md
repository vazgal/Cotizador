# Deliverable 7: Roadmap del Desarrollo

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 1.0

## 1. Introducción

Este documento propone un roadmap de desarrollo para la creación del sistema de cotizaciones. El plan está dividido en fases (o Sprints), permitiendo un desarrollo incremental y la entrega de valor de manera continua. Cada fase se basa en la anterior y se enfoca en un conjunto específico de funcionalidades.

El objetivo es tener un **Producto Mínimo Viable (MVP)** funcional en las primeras fases, para luego añadir características más avanzadas.

## 2. Fases del Desarrollo

### Fase 0: Configuración del Proyecto y Pruebas (Sprint 0)
*   **Objetivo:** Establecer las bases técnicas del proyecto.
*   **Tareas:**
    1.  Crear el repositorio en Git con las ramas `main` y `develop`.
    2.  Configurar el entorno de desarrollo virtual (`venv`).
    3.  Añadir las dependencias iniciales a `requirements.txt` (PySide6, SQLAlchemy).
    4.  Crear la estructura de directorios según el Deliverable 6.
    5.  Configurar el motor de base de datos (SQLite) y la conexión inicial con SQLAlchemy.
    6.  Configurar el framework de pruebas (ej. `pytest`).
    7.  Crear un "smoke test" que verifique que el entorno está funcionando.
*   **Entregable:** Un esqueleto de proyecto funcional y listo para el desarrollo.

### Fase 1: MVP - Módulo de Cotizaciones (Core)
*   **Objetivo:** Implementar la funcionalidad central: crear, calcular y guardar una cotización básica.
*   **Tareas:**
    1.  **Domain:** Implementar las entidades `Quote`, `QuoteLineItem`, `Item` y las interfaces de repositorio correspondientes.
    2.  **Infrastructure:** Implementar los repositorios con SQLAlchemy para las entidades de la cotización.
    3.  **Application:** Crear el `QuoteService` con la lógica para `create_quote`, `add_line_item` y `calculate_quote_total`.
    4.  **Presentation:**
        *   Diseñar y crear la ventana principal (`main_window.ui`) con una tabla para listar cotizaciones.
        *   Diseñar y crear la ventana del editor de cotizaciones (`quote_editor.ui`).
        *   Implementar los `ViewModels` para ambas ventanas, conectándolos al `QuoteService`.
    5.  Implementar el módulo de `Parameters` para leer costos base (hotel, comida) desde la BD.
*   **Entregable:** Una aplicación de escritorio donde un usuario puede crear una cotización, añadir líneas de item manualmente, y ver el total calculado. Los datos se persisten en la base de datos.

### Fase 2: Módulos de Soporte (Clientes y Catálogos)
*   **Objetivo:** Añadir la gestión de clientes y un catálogo básico de productos/servicios.
*   **Tareas:**
    1.  **Domain/Infra/App:** Implementar el CRUD completo para `Customer` y `Item`/`Material`/`Service`.
    2.  **Presentation:**
        *   Crear vistas y viewmodels para la gestión de clientes (crear, editar, buscar).
        *   Crear vistas y viewmodels para la gestión del catálogo de ítems.
        *   Modificar el editor de cotizaciones para poder seleccionar un cliente existente y añadir ítems desde el catálogo (con autocompletado).
*   **Entregable:** La aplicación ahora permite gestionar una base de clientes y un catálogo, agilizando la creación de cotizaciones.

### Fase 3: Importación y Funcionalidades Avanzadas de Cotización
*   **Objetivo:** Implementar el importador de Excel y mejorar la gestión de cotizaciones.
*   **Tareas:**
    1.  Crear el módulo `Importer` para leer datos desde archivos Excel/CSV e insertarlos en las tablas de `Customer`, `Item`, etc. (requerirá una librería como `pandas` o `openpyxl`).
    2.  Implementar la funcionalidad de **Versionado**:
        *   "Duplicar Cotización": Crea una nueva versión de una cotización existente.
        *   "Rechazar"/"Aprobar": Cambia el estado de una cotización.
    3.  **Presentation:** Añadir botones y lógica en la interfaz para estas nuevas acciones.
*   **Entregable:** Los usuarios pueden poblar la base de datos desde archivos Excel y gestionar el ciclo de vida de las cotizaciones.

### Fase 4: Seguridad y Usuarios
*   **Objetivo:** Introducir el control de acceso.
*   **Tareas:**
    1.  Implementar el módulo de `Users` y `Roles` (entidades, repositorios, servicios).
    2.  Implementar el hashing de contraseñas.
    3.  Crear una ventana de **Login**.
    4.  Proteger las diferentes funcionalidades basándose en el rol del usuario (ej. solo un "Administrador" puede gestionar usuarios).
*   **Entregable:** La aplicación es segura y requiere autenticación.

### Fase 5: Reportes y Exportación
*   **Objetivo:** Permitir al usuario exportar su trabajo.
*   **Tareas:**
    1.  Implementar el módulo `Exporter`.
    2.  Crear la funcionalidad para generar una vista de impresión de la cotización.
    3.  Añadir la opción de "Exportar a PDF".
    4.  (Opcional) "Exportar a CSV".
*   **Entregable:** Se pueden generar documentos PDF profesionales de las cotizaciones finalizadas.

### Fase 6: Mejoras de UX y Finalización
*   **Objetivo:** Pulir la aplicación.
*   **Tareas:**
    1.  Implementar Atajos de teclado.
    2.  Añadir un "Modo Oscuro".
    3.  Optimizar el rendimiento de las consultas y la carga de la interfaz (paginación en tablas).
    4.  Implementar el sistema de logging de actividad y errores.
    5.  Crear el script de backup.
*   **Entregable:** Una aplicación de escritorio completa, robusta y amigable.

## 3. Post-MVP

Después de la Fase 6, el producto puede considerarse una versión 1.0 completa. Las fases futuras podrían incluir:

*   **Fase 7:** Migración a Web (desarrollo de la API y el frontend web).
*   **Fase 8:** Dashboard con analíticas.
*   **Fase 9:** Envío de cotizaciones por correo electrónico.
