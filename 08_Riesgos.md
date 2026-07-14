# Deliverable 8: Lista de Riesgos

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 1.0

## 1. Introducción

Este documento identifica los riesgos potenciales que podrían impactar el desarrollo, el cronograma o el éxito del proyecto del sistema de cotizaciones. La identificación temprana de estos riesgos es clave para planificar estrategias de mitigación.

## 2. Riesgos Técnicos

| # | Riesgo | Probabilidad | Impacto | Estrategia de Mitigación |
|---|---|---|---|---|
| **T-01** | **Complejidad del Data Binding en PySide6** | Media | Alto | El patrón MVVM puede ser complejo de implementar en PySide6 sin un framework que lo facilite. Se debe investigar y seleccionar una librería de data binding (como `qt-binding`) o desarrollar un sistema de señales/slots robusto desde el inicio. Realizar una Prueba de Concepto (PoC) en la Fase 0. |
| **T-02** | **Rendimiento con Grandes Volúmenes de Datos** | Media | Medio | SQLite es un motor de base de datos de escritorio, y podría volverse lento con cientos de miles de líneas de cotización o de ítems de catálogo. **Mitigación:** 1. Diseño de base de datos bien indexado. 2. Implementar paginación y carga "lazy" en la interfaz desde el principio. 3. Considerar la opción de migrar a un motor más robusto (PostgreSQL) si las pruebas de carga fallan. |
| **T-03** | **Complejidad de la Generación de PDF** | Baja | Medio | Crear PDFs con formato complejo (tablas, encabezados, logos) puede ser tedioso. **Mitigación:** Utilizar una librería robusta como `ReportLab` o generar un HTML intermedio y convertirlo a PDF con `WeasyPrint`. La estructura de la plantilla del PDF debe ser definida y aprobada tempranamente. |
| **T-04** | **Gestión de Dependencias y Empaquetado** | Media | Medio | Empaquetar una aplicación PySide6 con todas sus dependencias (incluyendo SQLAlchemy, etc.) en un único archivo `.exe` puede presentar desafíos (tamaño del archivo, compatibilidad). **Mitigación:** Utilizar una herramienta estándar como `PyInstaller` o `cx_Freeze` y realizar pruebas de empaquetado desde las primeras fases del desarrollo. |

## 3. Riesgos del Proyecto y de Gestión

| # | Riesgo | Probabilidad | Impacto | Estrategia de Mitigación |
|---|---|---|---|---|
| **P-01** | **"Scope Creep" (Ampliación del Alcance)** | Alta | Alto | El cliente podría solicitar nuevas funcionalidades no contempladas en el roadmap inicial. **Mitigación:** 1. Mantener una comunicación fluida con el cliente. 2. Presentar el roadmap y obtener su acuerdo. 3. Toda nueva solicitud debe ser evaluada en términos de impacto y priorizada para futuras fases, no para el sprint actual. |
| **P-02** | **Disponibilidad del Cliente para Validación** | Media | Alto | El proyecto depende de la validación del cliente en cada fase, especialmente para aclarar las reglas de negocio. **Mitigación:** Agendar reuniones de revisión y validación al final de cada fase. Dejar claro desde el inicio que la falta de feedback bloqueará el avance. |
| **P-03** | **Estimaciones de Tiempo Incorrectas** | Media | Medio | La complejidad de algunas tareas puede ser subestimada, afectando el cronograma. **Mitigación:** Dividir las tareas en subtareas más pequeñas y manejables. Re-evaluar las estimaciones al final de cada fase. El roadmap está diseñado para ser flexible. |

## 4. Riesgos Relacionados con los Datos y Requisitos

| # | Riesgo | Probabilidad | Impacto | Estrategia de Mitigación |
|---|---|---|---|---|
| **D-01** | **Reglas de Negocio Ocultas o Incorrectas (CRÍTICO)** | Alta | **Crítico** | El análisis actual se basa en inferencias. El archivo `tabulador.xlsx` y otras partes del Excel pueden contener lógica condicional, excepciones y reglas no documentadas. **Mitigación:** **Prioridad máxima en obtener los archivos CSV solicitados.** Realizar una sesión de validación de las reglas de negocio (Deliverable 2) con un usuario experto del Excel actual. No iniciar la Fase 1 (codificación del MVP) hasta que este riesgo sea mitigado. |
| **D-02** | **Calidad y Formato de los Datos a Importar** | Alta | Medio | Los archivos Excel/CSV a importar pueden tener un formato inconsistente, errores manuales, celdas combinadas, etc. **Mitigación:** El módulo de importación debe ser robusto: 1. Debe validar los datos antes de importarlos. 2. Debe generar un reporte de errores detallado (ej. "Fila 25: El precio 'N/A' no es un número válido"). 3. El usuario debe poder corregir los datos y reintentar la importación. |
| **D-03** | **Falta de Acceso a un Entorno de Pruebas Realista** | Baja | Medio | Probar la aplicación solo con datos de prueba puede no revelar problemas de rendimiento o de lógica que solo aparecen con datos reales. **Mitigación:** Solicitar al cliente un conjunto de datos anonimizados pero realistas (copias de cotizaciones reales) para realizar pruebas de integración y de carga. |
