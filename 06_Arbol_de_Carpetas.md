# Deliverable 6: Árbol de Carpetas

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 1.0

## 1. Introducción

Este documento define la estructura de directorios para el proyecto. La organización de los archivos está diseñada para reflejar la arquitectura del software (Clean Architecture), promoviendo la modularidad, la separación de responsabilidades y la facilidad de navegación.

## 2. Estructura de Directorios Principal

```
quotation_system/
│
├── .gitignore
├── main.py
├── requirements.txt
├── README.md
│
├── config/
│   ├── settings.py
│   └── __init__.py
│
├── src/
│   ├── __init__.py
│   │
│   ├── domain/
│   │   ├── __init__.py
│   │   ├── entities/
│   │   │   ├── __init__.py
│   │   │   ├── quote.py
│   │   │   ├── customer.py
│   │   │   └── ...
│   │   └── repositories/
│   │       ├── __init__.py
│   │       ├── i_quote_repository.py
│   │       └── i_customer_repository.py
│   │
│   ├── application/
│   │   ├── __init__.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── quote_service.py
│   │   │   └── ...
│   │   └── dtos/
│   │       ├── __init__.py
│   │       └── quote_dto.py
│   │
│   ├── infrastructure/
│   │   ├── __init__.py
│   │   ├── persistence/
│   │   │   ├── __init__.py
│   │   │   ├── sqlalchemy/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── database.py
│   │   │   │   ├── models/ (Mapeo de entidades)
│   │   │   │   └── repositories/ (Implementaciones)
│   │   │       └── ...
│   │   └── logging/
│   │       ├── __init__.py
│   │       └── logger.py
│   │
│   └── presentation/
│       ├── __init__.py
│       ├── ui/ (Archivos .ui de Qt Designer)
│       │   ├── main_window.ui
│       │   └── quote_editor.ui
│       │
│       ├── viewmodels/
│       │   ├── __init__.py
│       │   ├── main_window_vm.py
│       │   └── quote_editor_vm.py
│       │
│       └── views/
│           ├── __init__.py
│           ├── main_window.py
│           └── quote_editor.py
│
├── tests/
│   ├── __init__.py
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── presentation/
│
└── scripts/
    ├── import_data.py
    └── backup_db.py

```

## 3. Descripción de los Directorios

*   **`quotation_system/`**: El directorio raíz del proyecto.
    *   `main.py`: El punto de entrada de la aplicación. Aquí se inicializa la aplicación de PySide6, se configuran las dependencias (Dependency Injection) y se muestra la ventana principal.
    *   `requirements.txt`: Lista de las dependencias de Python.

*   **`config/`**: Para la configuración de la aplicación.
    *   `settings.py`: Carga y expone variables de configuración (rutas, nombre de la base de datos, etc.).

*   **`src/`**: Contiene todo el código fuente de la aplicación, separado por capas.
    *   **`domain/`**: El corazón de la aplicación.
        *   `entities/`: Las clases del modelo de dominio (Python puro).
        *   `repositories/`: Las interfaces (`I...Repository`) que definen cómo se accede a los datos.
    *   **`application/`**: La lógica de los casos de uso.
        *   `services/`: Orquesta las operaciones (ej. `QuoteService`).
        *   `dtos/`: Objetos de transferencia de datos.
    *   **`infrastructure/`**: Implementaciones concretas de la infraestructura.
        *   `persistence/`: Todo lo relacionado con la base de datos.
            *   `sqlalchemy/database.py`: Configuración de la sesión y el motor de SQLAlchemy.
            *   `sqlalchemy/models/`: Mapeo de las entidades de dominio a tablas de SQLAlchemy.
            *   `sqlalchemy/repositories/`: Implementación de las interfaces de repositorio usando SQLAlchemy.
        *   `logging/`: Configuración y utilidades para el registro de eventos.
    *   **`presentation/`**: La interfaz de usuario (MVVM).
        *   `ui/`: Archivos de diseño generados por Qt Designer. Esto permite separar el diseño visual del código.
        *   `viewmodels/`: La lógica de la presentación. Conectan la `View` con la capa de `Application`.
        *   `views/`: El código Python que carga los archivos `.ui` y los conecta con sus `ViewModels`.

*   **`tests/`**: Pruebas unitarias y de integración, con una estructura que refleja la de `src/`.

*   **`scripts/`**: Scripts de utilidad.
    *   `import_data.py`: Script para ejecutar el módulo de importación desde archivos Excel.
    *   `backup_db.py`: Script para realizar respaldos de la base de datos.
