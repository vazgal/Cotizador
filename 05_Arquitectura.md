# Deliverable 5: Arquitectura Completa

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 1.0

## 1. Introducción

Este documento describe la arquitectura de software para el nuevo sistema de cotizaciones. La arquitectura está diseñada para ser robusta, mantenible, escalable y testeable, siguiendo los patrones y principios solicitados para facilitar la futura migración a una aplicación web.

## 2. Principios y Patrones Arquitectónicos

La arquitectura se fundamenta en los siguientes pilares:

*   **Clean Architecture:** Separa el software en capas concéntricas (Domain, Application, Infrastructure, Presentation). La regla principal es que las dependencias siempre apuntan hacia adentro: la lógica de negocio (Domain) no sabe nada de las capas externas. Esto asegura que la lógica de negocio sea independiente de la base de datos, la interfaz de usuario y cualquier framework externo.
*   **MVVM (Model-View-ViewModel):** Se utilizará en la capa de Presentación.
    *   **Model:** Representa los datos del dominio y la lógica de negocio (proviene de las capas de Application y Domain).
    *   **View:** La interfaz de usuario (ventanas, botones, etc.), construida con PySide6. La View es "tonta" y solo se encarga de mostrar datos y notificar al ViewModel de las interacciones del usuario.
    *   **ViewModel:** Actúa como intermediario. Expone los datos del Model en un formato que la View puede consumir fácilmente (a través de data binding) y maneja la lógica de la presentación y las acciones del usuario (ej. "el usuario hizo clic en Guardar"). No tiene referencia directa a los widgets de la View.
*   **Repository Pattern:** Abstrae la capa de acceso a datos. Los repositorios ofrecen una interfaz simple para consultar y persistir entidades de dominio (ej. `get_quote_by_id`, `save_customer`), ocultando la implementación específica (SQLAlchemy, SQLite).
*   **Dependency Injection (DI):** Los componentes no crean sus propias dependencias; se las "inyectan" desde fuera. Por ejemplo, un `QuoteService` en la capa de aplicación recibirá una instancia de `IQuoteRepository` en su constructor. Esto desacopla los componentes y facilita enormemente las pruebas, ya que podemos inyectar "mocks" (repositorios falsos) en lugar de conectar con la base de datos real.

## 3. Diagrama de Arquitectura

```mermaid
graph TD
    subgraph Presentation Layer (PySide6)
        V[View];
        VM[ViewModel];
    end

    subgraph Application Layer
        APP_SERVICES[Servicios de Aplicación <br/>(Use Cases)];
        DTOs[Data Transfer Objects];
    end

    subgraph Domain Layer
        ENTITIES[Entidades <br/>(Quote, Customer, ...)];
        INTERFACES[Interfaces de Repositorios <br/>(IQuoteRepository)];
        BIZ_LOGIC[Lógica de Dominio Pura];
    end

    subgraph Infrastructure Layer
        DB[Base de Datos <br/>(SQLite)];
        ORM[SQLAlchemy];
        REPOSITORIES[Implementación de Repositorios];
        LOG[Logging];
        CONFIG[Configuración];
    end

    V -- Data Binding & Commands --> VM;
    VM -- Llama a --> APP_SERVICES;
    APP_SERVICES -- Usa --> INTERFACES;
    APP_SERVICES -- Trabaja con --> ENTITIES;
    APP_SERVICES -- Usa --> DTOs;
    
    REPOSITORIES -- Implementa --> INTERFACES;
    REPOSITORIES -- Usa --> ORM;
    ORM -- Habla con --> DB;
    
    %% Dependencias
    VM --> APP_SERVICES;
    APP_SERVICES --> ENTITIES;
    APP_SERVICES --> INTERFACES;
    REPOSITORIES --> ENTITIES;

    direction LR
```

## 4. Descripción de las Capas

### 4.1. Domain Layer (Capa de Dominio)

*   **Propósito:** Contiene la lógica y las reglas de negocio más puras y fundamentales del sistema. Es el corazón de la aplicación. No depende de ninguna otra capa.
*   **Componentes:**
    *   **Entidades:** Modelos de los objetos de negocio (ej. `Quote`, `Project`, `Customer`), con sus atributos y métodos que encapsulan lógica de negocio (ej. un método `Quote.calculate_total()` que no depende de la base de datos). Estos serán mapeados por SQLAlchemy.
    *   **Interfaces de Repositorios:** Contratos que definen qué operaciones de persistencia se pueden realizar sobre las entidades (ej. `IQuoteRepository` con métodos `add`, `get`, `list`). No contienen código de implementación.
*   **Tecnologías:** Python puro.

### 4.2. Application Layer (Capa de Aplicación)

*   **Propósito:** Orquesta los casos de uso del sistema. Contiene la lógica de la aplicación, pero no la lógica de negocio del dominio. Actúa como un puente entre la presentación y el dominio.
*   **Componentes:**
    *   **Servicios de Aplicación (Use Cases):** Clases que manejan un flujo de trabajo específico. Por ejemplo, `QuoteService` podría tener un método `create_new_quote(customer_id, quote_data)` que crea una nueva entidad `Quote`, la valida y usa el repositorio para guardarla.
    *   **Data Transfer Objects (DTOs):** Objetos simples para transferir datos entre capas (especialmente entre la Presentación y la Aplicación) para evitar acoplar la capa de presentación a los modelos de dominio.
*   **Tecnologías:** Python puro.

### 4.3. Infrastructure Layer (Capa de Infraestructura)

*   **Propósito:** Contiene las implementaciones concretas de las abstracciones definidas en las capas internas. Se encarga de la comunicación con el mundo exterior (base de datos, sistema de archivos, redes, etc.).
*   **Componentes:**
    *   **Implementación de Repositorios:** Clases que implementan las interfaces de la capa de Dominio (ej. `SQLAlchemyQuoteRepository` que usa SQLAlchemy para ejecutar las consultas en SQLite).
    *   **ORM/Mapeo de Base de Datos:** Configuración de SQLAlchemy para mapear las Entidades de dominio a las tablas de la base de datos SQLite.
    *   **Logging:** Implementación del sistema de logs (ej. usando la librería `logging` de Python).
    *   **Configuración:** Lógica para leer archivos de configuración.
*   **Tecnologías:** SQLAlchemy, SQLite, Python.

### 4.4. Presentation Layer (Capa de Presentación)

*   **Propósito:** Mostrar la interfaz de usuario y capturar las interacciones del usuario. Es la capa más externa.
*   **Componentes (MVVM):**
    *   **Views:** Widgets de PySide6 (ventanas, botones, tablas). Se definen preferiblemente en archivos `.ui` (creados con Qt Designer) para separar el diseño del código.
    *   **ViewModels:** Clases en Python que exponen datos a la View y procesan comandos (clics, etc.). Utilizan los servicios de la capa de Aplicación para realizar el trabajo real.
*   **Tecnologías:** PySide6, Python.

## 5. Preparación para la Migración a Web

Esta arquitectura es ideal para una futura migración a la web:

*   Las capas **Domain** y **Application** no tienen conocimiento de la interfaz de usuario (sea de escritorio o web). **Se pueden reutilizar al 100% sin cambios.**
*   Para migrar a la web, solo se necesita reemplazar la **Presentation Layer**. En lugar de PySide6, se construiría una API (ej. con FastAPI o Flask) que consumiría los mismos servicios de la capa de aplicación. El frontend sería una aplicación web (ej. en React, Vue, Angular) que se comunicaría con esa API.
*   La capa de **Infrastructure** también se mantiene, ya que la lógica de la base de datos es independiente de la interfaz.
