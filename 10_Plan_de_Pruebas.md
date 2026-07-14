# Deliverable 10: Plan de Pruebas

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 1.0

## 1. Introducción

Este documento describe la estrategia de pruebas que se seguirá durante el desarrollo del sistema de cotizaciones. El objetivo es asegurar la calidad, la fiabilidad y el correcto funcionamiento de la aplicación, cumpliendo con los requisitos y las reglas de negocio. Se persigue una cobertura de pruebas mínima del 80%.

## 2. Niveles de Pruebas

### 2.1. Pruebas Unitarias (Unit Tests)

*   **Objetivo:** Verificar que los componentes más pequeños (unidades) del software funcionan correctamente de forma aislada.
*   **Alcance:**
    *   **Capa de Dominio:** Probar los métodos de las entidades que contienen lógica de negocio. (Ej. `quote.calculate_total()`).
    *   **Capa de Aplicación:** Probar los servicios de aplicación (`QuoteService`, etc.). Se utilizarán "mocks" (dobles de prueba) para simular los repositorios y probar la lógica del servicio sin depender de la base de datos.
    *   **Capa de Presentación:** Probar la lógica de los `ViewModels`. Se simularán los servicios de aplicación para aislar el `ViewModel`.
*   **Herramientas:**
    *   **Framework:** `pytest`
    *   **Mocks:** `pytest-mock` (un wrapper para `unittest.mock`)
*   **Ejecución:** Estas pruebas se ejecutarán automáticamente en cada `commit` a la rama `develop` en un futuro entorno de Integración Continua (CI).

### 2.2. Pruebas de Integración (Integration Tests)

*   **Objetivo:** Verificar que diferentes partes del sistema funcionan correctamente juntas.
*   **Alcance:**
    *   **Integración de la Persistencia:** Probar la implementación de los repositorios de SQLAlchemy contra una base de datos de prueba (una instancia separada de SQLite, en memoria o en archivo). Se verificará que los datos se guardan y se leen correctamente.
    *   **Integración de Casos de Uso:** Probar el flujo completo de un caso de uso, desde el servicio de aplicación hasta la base de datos. Por ejemplo, llamar a `quote_service.create_new_quote()` y verificar que el registro se ha creado correctamente en la base de datos de prueba.
*   **Herramientas:**
    *   `pytest`
    *   Base de datos SQLite de prueba.
*   **Ejecución:** Se ejecutarán antes de hacer un `merge` a la rama `main`.

### 2.3. Pruebas de Interfaz de Usuario (UI Tests)

*   **Objetivo:** Probar la funcionalidad de la aplicación desde la perspectiva del usuario, interactuando con la interfaz gráfica.
*   **Alcance:**
    *   Simular interacciones del usuario: hacer clic en botones, rellenar formularios, verificar que los datos se muestran correctamente en las tablas.
    *   Probar la navegación entre ventanas.
    *   Validar el `data binding` entre la `View` y el `ViewModel`.
*   **Herramientas:**
    *   `pytest-qt`: Un plugin de `pytest` que facilita la simulación de interacciones con widgets de Qt.
*   **Ejecución:** Se pueden ejecutar manualmente o como parte de un conjunto de pruebas de regresión antes de una nueva release.

### 2.4. Pruebas de Aceptación del Usuario (UAT)

*   **Objetivo:** Que el cliente o un usuario final valide que la aplicación cumple con sus necesidades y expectativas.
*   **Alcance:**
    *   Al final de cada fase del roadmap, se entregará una versión funcional de la aplicación al cliente.
    *   El cliente ejecutará una serie de casos de prueba definidos (o explorará la aplicación libremente) para validar la funcionalidad entregada.
*   **Herramientas:** La propia aplicación.
*   **Ejecución:** Manualmente por el cliente al final de cada hito importante (especialmente al final de cada Fase del Roadmap).

## 3. Estrategia y Métricas

*   **Cobertura de Código:** Se utilizará la herramienta `pytest-cov` para medir la cobertura de las pruebas unitarias y de integración. El objetivo es mantener una **cobertura mínima del 80%** sobre las capas de Dominio y Aplicación.
*   **Estructura de Pruebas:** El directorio `tests/` replicará la estructura del directorio `src/`, facilitando la localización de las pruebas correspondientes a cada módulo.
*   **Base de Datos de Prueba:** Las pruebas de integración no se ejecutarán contra la base de datos de producción. Se creará una base de datos temporal en cada sesión de pruebas para asegurar el aislamiento.
*   **Automatización:** En un futuro, se configurará un pipeline de Integración Continua (CI) usando herramientas como GitHub Actions. Este pipeline ejecutará automáticamente las pruebas unitarias y de integración en cada `push` o `pull request`, asegurando que no se introduzcan regresiones en el código base.

## 4. Plan de Ejecución

1.  **Fase 0:** Configurar `pytest`, `pytest-cov`, `pytest-mock` y `pytest-qt`.
2.  **Durante cada Fase (1-6):**
    *   Desarrollar pruebas unitarias en paralelo con el código de la aplicación.
    *   Desarrollar pruebas de integración a medida que se implementan los repositorios y servicios.
    *   Desarrollar pruebas de UI para los nuevos componentes visuales.
3.  **Final de cada Fase:**
    *   Ejecutar todas las pruebas para asegurar que no hay regresiones.
    *   Generar un reporte de cobertura.
    *   Preparar una versión ejecutable para las Pruebas de Aceptación del Usuario (UAT).
