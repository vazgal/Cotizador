# Deliverable 1: Análisis Preliminar del Excel

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI

## 1. Introducción

Este documento presenta un análisis preliminar del sistema de cotizaciones basado en Excel. El análisis se basa en los archivos proporcionados: `Copia de PP-XXX-08-01_R1.csv` y `Formulas de excel.txt`.

**IMPORTANTE: Limitaciones del Análisis**
Mis herramientas actuales no pueden inspeccionar directamente el contenido y la estructura de los archivos `.xlsx` (Excel nativo). Esto incluye:

*   Nombres de las hojas.
*   Macros y código VBA.
*   Rangos nombrados.
*   Validaciones de datos y formato condicional.
*   Tablas dinámicas.
*   Hojas o celdas ocultas/protegidas.
*   Gráficos.

El análisis actual se infiere del archivo `Copia de PP-XXX-08-01_R1.csv`, que parece ser una exportación de una de las hojas, y del archivo de texto con fórmulas. El archivo `tabulador.csv.xlsx` no pudo ser leído al ser un formato binario.

## 2. Archivos Analizados

*   `Copia de PP-XXX-08-01_R1.csv`: Exportación de la hoja principal de cotización.
*   `Formulas de excel.txt`: Lista de fórmulas de la hoja principal.

## 3. Análisis de `Copia de PP-XXX-08-01_R1.csv`

Esta hoja parece ser la plantilla principal para generar una cotización.

### Estructura Identificada:

La hoja está estructurada como un formulario, no como una tabla de datos. Se divide en secciones:

1.  **Generales:** Parámetros base de la cotización.
    *   `Num Personas`
    *   `Costo Promedio Hotel`
    *   `Costo Promedio Comida`
    *   `Comidas por Dia`
    *   `Numero de personas por habitacion`
2.  **Viáticos / Viaje ida:** Costos asociados al viaje de ida.
    *   `Dias de trayecto`
    *   `Gasolina`
    *   `Comidas`
3.  **Viáticos / Viaje Vuelta:** Costos asociados al viaje de regreso.
    *   `Dias de trayecto`
    *   `Gasolina`
    *   `Comidas`
4.  **Hospedaje / Operación:** Costos de hospedaje durante la operación.
    *   `Numero de habitaciones`
    *   `Costo por total de habitaciones`
5.  **Gasolina / Operación:** Costos de combustible para traslados locales.
    *   `Costo Gasolina traslados Diarios`
    *   `Costo Total Gasolina traslados locales`
6.  **Sueldos:** Cálculo de mano de obra.
    *   `Sueldo diario sugerido`
    *   `Dias ejecucion en planta`
    *   `Dias de traslados`
    *   `Sobrecosto por temas Adm.`
7.  **Costo Total Operación por vuelta:** Un subtotal de la operación.
8.  **Proyecto Mexicali:** Parámetros generales del proyecto.
    *   `Numero de vueltas`
    *   `Numero de Flotillas`
    *   `Bonous` (Bonus)
    *   `Costo Total MO del proyecto`
9.  **Aviones y renta auto:** Sección para un modo de transporte alternativo.
10. **Tuberia, Pintura, Aislamiento, Soporteria:** Secciones para distintos tipos de materiales/servicios. Parecen repetirse y estar parametrizados.
11. **Generales (Maniobras):** Costos de grúas y consumibles.
12. **Resumen:** Subtotales y totales.
    *   `Costo total por materiales`
    *   `Factor de seguridad Mtls`
    *   `Costo Tot MO + Mtls`
13. **Analítica de costos:** Un resumen final con porcentajes.

### Observaciones:

*   **Duplicidad de Información:** La estructura completa de la cotización (secciones 1 a 13) se repite horizontalmente 11 veces en el archivo CSV. Esto sugiere que la hoja permite calcular múltiples cotizaciones en paralelo. En un sistema de software, esto se manejaría con registros de cotización individuales en una base de datos.
*   **Campos para la Base de Datos:** Muchos de los campos de entrada deberían ser parámetros en una base de datos, no valores fijos.
    *   `Costo Promedio Hotel`, `Costo Promedio Comida`, `Sueldo diario sugerido`, etc., deberían estar en una tabla de `Configuraciones` o `Parametros`.
    *   `Num Personas`, `Dias ejecucion en planta`, `Numero de vueltas`, etc., son **entradas** para cada cotización.
*   **Formato de Datos:** Los valores monetarios incluyen `$` y comas (ej. `"$1,500.00"`), lo que requiere pre-procesamiento para convertirlos a números.

## 4. Análisis de `Formulas de excel.txt`

Este archivo contiene una lista de fórmulas de la columna `D`. La referencia a celdas (ej. `D12`, `D8`) confirma que los cálculos se basan en la posición de los datos en la hoja.

### Fórmulas Clave y Lógica Inferida:

*   `=D12*D8*D7*D5`: Parece un cálculo de costo total de comidas (Personas * Comidas/Día * Días * Costo).
*   `=D5/D9`: Cálculo de `Numero de habitaciones` (Personas / Personas por habitación).
*   `=((100+D34)/100)*D33*D30`: Cálculo de sueldo, aplicando un `Sobrecosto Adm.` (porcentaje).
*   `=SUMA(D94:D95)`: Suma simple.
*   `=D105+I105+N105+...`: Estas fórmulas con `+I105`, `+N105`, etc., confirman la estructura de cotizaciones múltiples en horizontal. Suman los totales de cada cotización para obtener un gran total.
*   La lógica es principalmente aritmética (suma, resta, multiplicación, división). No se observan fórmulas condicionales complejas (como `SI`, `BUSCARV`) en esta lista, aunque podrían existir en otras partes del Excel.

## 5. Análisis de `tabulador.csv.xlsx` (Fallido)

No se pudo leer el contenido de este archivo al ser un formato binario no soportado por mis herramientas de lectura de texto.

**Inferencia:** El nombre "Tabulador" sugiere que este archivo contiene tablas de consulta (lookup tables) que son cruciales para el negocio. Posibles contenidos:

*   Lista de precios de materiales por diámetro o tipo.
*   Costos unitarios de servicios (pintura, aislamiento).
*   Tarifas de sueldos por rol.
*   Parámetros de proveedores.

**Esta es la pieza de información más crítica que falta.** Sin ella, el modelo de datos y las reglas de negocio estarán incompletos.

## 6. Conclusiones Preliminares

*   El proceso de cotización es un cálculo de costos detallado, sumando viáticos, mano de obra y materiales.
*   El sistema actual permite cotizar múltiples escenarios en una misma vista, sumando los totales.
*   Existe una dependencia crítica en un "tabulador" externo que probablemente contiene los precios y costos unitarios.
*   Las fórmulas son mayormente aritméticas, pero la estructura del Excel hace que el mantenimiento sea frágil.

## 7. Próximos Pasos y Requsitos

Para poder continuar con los siguientes entregables, es indispensable resolver las limitaciones de este análisis.

**Acción Requerida:**
Por favor, exporte **cada una de las hojas** de los archivos `Copia de PP-XXX-08-01_R1.xlsx` y `tabulador.csv.xlsx` a formato **CSV**. Esto me permitirá analizarlas y construir un modelo de negocio y de datos preciso.
