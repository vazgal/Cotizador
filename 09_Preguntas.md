# Deliverable 9: Lista de Preguntas Pendientes

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 1.0

## 1. Introducción

Este documento centraliza todas las preguntas y puntos que requieren clarificación por parte del cliente o de un usuario experto. Las respuestas a estas preguntas son fundamentales para poder afinar el diseño y asegurar que el software cumpla con las expectativas y las reglas de negocio reales.

Este documento debe ser revisado y resuelto antes de comenzar la fase de codificación (Fase 1 del Roadmap).

## 2. Preguntas Críticas (Bloqueantes)

Estas preguntas deben ser resueltas para poder finalizar el diseño y comenzar el desarrollo.

| # | Pregunta | Referencia |
|---|---|---|
| **Q-01** | **¿Puede proporcionar cada una de las hojas de los archivos `Copia de PP-XXX-08-01_R1.xlsx` y `tabulador.csv.xlsx` en formato CSV?** | D-01 (Riesgos), Análisis del Excel |
| | Esta es la pregunta más importante. Sin el contenido del `tabulador` y de otras posibles hojas, el modelo de datos y las reglas de negocio son solo suposiciones. Necesitamos entender qué contiene el tabulador (precios, materiales, proveedores, etc.) y cómo se relaciona con la hoja de cotización principal. | **Respuesta:** Ambos son el mismo archivo pero con diferente nombre, realmente no cambia nada. |
| **Q-02** | **Un experto en el proceso, ¿podría validar las Reglas de Negocio (Deliverable 2) y el Diagrama de Flujo (Deliverable 3)?** | D-01 (Riesgos) |
| | Es crucial confirmar si las fórmulas y la lógica que hemos inferido son correctas y completas. ¿Existen excepciones o condiciones especiales que no son evidentes? | **Respuesta:** Todo está perfecto, puedes continuar con esas reglas de negocio y el diagrama de flujo también me parece bien. |

## 3. Preguntas sobre Lógica de Negocio

| # | Pregunta | Referencia |
|---|---|---|
| **Q-03** | **En el cálculo del número de habitaciones (`NumPersonas / PersonasPorHabitacion`), si el resultado es decimal (ej. 2.5), ¿la regla es redondear hacia arriba (3), hacia abajo (2) o aplicar otra lógica?** | R-N-002 (Reglas de Negocio) | **Respuesta:** Se redondea siempre hacia arriba. |
| **Q-04** | **¿Existen descuentos por volumen o precios especiales que dependan de la cantidad de material o del tipo de cliente?** | R-N-010 (Reglas de Negocio) |
| | La lista de fórmulas analizada es puramente aritmética. ¿Hay lógica condicional (`SI...ENTONCES...`) en alguna parte del Excel para manejar estos casos? | **Respuesta:** No, no existen esos descuentos. |
| **Q-05** | **¿Qué campos del formulario de cotización son absolutamente obligatorios?** | Diseño de UI/UX |
| | Saber esto nos permitirá poner validaciones en la interfaz de usuario para evitar cotizaciones incompletas. | **Respuesta:** Todos son obligatorios. |
| **Q-06** | **Los valores en la sección "Generales" (Costo Hotel, Costo Comida, Sueldo Diario), ¿son valores fijos, sugeridos que el usuario puede editar en cada cotización, o deben cargarse de una tabla de parámetros y ser fijos?** | R-N-001, R-N-003, R-N-006 | **Respuesta:** Son fijos. |
| **Q-07** | **La estructura del Excel repite la cotización 11 veces en horizontal. ¿Cuál es el propósito de esto? ¿Es para comparar escenarios, para diferentes fases de un proyecto, o para clientes distintos?** | Análisis del Excel |
| | Entender el caso de uso nos ayudará a diseñar la mejor experiencia de usuario para manejar múltiples escenarios en el nuevo software. | **Respuesta:** Se hizo de esa manera para tener varias rutinas o cotizaciones al mismo tiempo y la idea es que todo eso se optimice con el software que se va a crear con tu ayuda. |

## 4. Preguntas sobre Funcionalidades y UX

| # | Pregunta | Referencia |
|---|---|---|
| **Q-08** | **¿Qué información específica debe aparecer en el PDF de la cotización exportada? ¿Existe una plantilla o formato que se deba seguir?** | Roadmap (Fase 5) | **Respuesta:** Se va a crear ese PDF desde cero pero solo deberás mostrar los resultados o subtotales de todos los conceptos y al final una suma de todos los subtotales para tener el costo completo del proyecto o presupuesto. |
| **Q-09** | **¿Quiénes serán los usuarios del sistema? ¿Qué roles existen actualmente (ej. vendedor, gerente, administrador)? ¿Qué permisos debería tener cada rol?** | Roadmap (Fase 4) | **Respuesta:** Hay actualmente puros ingenieros. |
| **Q-10** | **En cuanto a los respaldos, ¿con qué frecuencia deberían realizarse (diaria, semanal)? ¿Deberían ser automáticos o manuales?** | Requisitos No Funcionales | **Respuesta:** Semanales y se planea que sean automáticos y que esta app esté conectada a SQL Server. |
