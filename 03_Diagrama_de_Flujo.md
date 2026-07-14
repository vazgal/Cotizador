# Deliverable 3: Diagrama de Flujo del Proceso de Cotización (Preliminar)

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 0.1 (Preliminar)

## 1. Introducción

Este documento presenta un diagrama de flujo de alto nivel que describe el proceso para generar una cotización, basado en el análisis de los artefactos existentes. El diagrama utiliza la sintaxis de Mermaid.js para su representación.

## 2. Diagrama de Flujo

```mermaid
graph TD
    A[Inicio: Crear Nueva Cotización] --> B{Paso 1: Ingresar Parámetros Generales};
    B --> C[Num. Personas, Días de Ejecución, Num. Vueltas, etc.];
    C --> D{Paso 2: Calcular Costos de Mano de Obra (MO)};
    D --> E[Calcular Días Totales a Pagar];
    E --> F[Calcular Sueldo por Trabajador (con sobrecosto adm.)];
    F --> G[Calcular Costo Total MO por Flotilla];
    
    C --> H{Paso 3: Calcular Costos de Viáticos y Operación};
    H --> I[Calcular Costo Comidas (Tránsito)];
    I --> J[Calcular Costo Gasolina (Tránsito)];
    J --> K[Calcular Num. Habitaciones];
    K --> L[Calcular Costo Hospedaje (Operación)];
    L --> M[Calcular Gasolina (Operación)];

    subgraph "Costo por Vuelta"
        G --> N[Sumar: MO];
        M --> N[Sumar: Viáticos y Operación];
    end

    N --> O[Costo Total por Vuelta];
    O --> P{Paso 4: Calcular Costo Total del Proyecto};
    P --> Q[Multiplicar Costo por Vuelta * Num. Vueltas * Num. Flotillas];
    Q --> R[Costo Total MO del Proyecto];
    
    R --> S{Paso 5: Calcular Costos de Materiales y Servicios};
    S --> T[Para cada tipo de material (Tubería, Pintura, etc.)];
    T --> U{"Leer datos del 'Tabulador' (Precios Unitarios)"};
    U --> V[Calcular Costo Total por Tipo de Material];
    V --> W[Sumar todos los costos de materiales];
    W --> X[Costo Total de Materiales];
    X --> Y{Aplicar Factor de Seguridad};
    Y --> Z[Costo Total de Materiales (Ajustado)];

    subgraph "Costo Final"
        R --> AA[Costo Total MO Proyecto];
        Z --> AA[Costo Total Materiales Ajustado];
    end

    AA --> AB{Paso 6: Calcular Totales Finales};
    AB --> AC[Sumar: Costo Total MO Proyecto + Costo Materiales Ajustado];
    AC --> AD[Calcular Bonus];
    AD --> AE[Sumar Bonus al Total];
    AE --> AF[Costo Final de la Cotización];
    AF --> G1{Paso 7: Repetir para otros escenarios?};
    G1 -- Sí --> B;
    G1 -- No --> H1[Fin: Generar Reporte/PDF];

```

## 3. Descripción de los Pasos

1.  **Ingresar Parámetros Generales:** El usuario introduce las variables principales de la cotización, como el número de personas, los días de trabajo, el destino, etc. Estos son los *inputs* del cálculo.
2.  **Calcular Costos de Mano de Obra:** El sistema calcula los sueldos totales, incluyendo días de traslado y sobrecostos administrativos.
3.  **Calcular Costos de Viáticos y Operación:** El sistema calcula los gastos de viaje (comida, gasolina) y los gastos durante la operación (hospedaje, gasolina local).
4.  **Calcular Costo Total del Proyecto:** Se consolidan los costos por "vuelta" y se multiplican por el número de viajes y de equipos para obtener el costo total de la mano de obra del proyecto.
5.  **Calcular Costos de Materiales:** Para cada categoría (tubería, pintura, etc.), el sistema consulta los precios unitarios en el "tabulador" (o la base de datos equivalente), calcula los subtotales y los suma. Finalmente, aplica un factor de seguridad. Este paso depende críticamente de la información del `tabulador`.
6.  **Calcular Totales Finales:** Se suman el costo total de mano de obra y el costo total de materiales (ajustado) para obtener el costo final. Se calcula y añade un bono.
7.  **Repetir/Finalizar:** El sistema permite agregar y calcular múltiples escenarios en paralelo (como en el Excel original). Una vez finalizado, se puede generar el documento de salida (PDF, reporte).
 
## 4. Notas

*   Este diagrama de flujo es lineal para simplificar, pero en la aplicación real, los pasos podrían ser recalculados dinámicamente a medida que el usuario modifica los parámetros.
*   El paso `U` ("Leer datos del 'Tabulador'") es un punto crítico. En la aplicación final, esto será una consulta a la base de datos (a las tablas de `Materiales`, `Precios`, `Servicios`, etc.).
*   El bucle para múltiples escenarios (`G1 --> B`) se manejará en la interfaz de usuario permitiendo al usuario crear y gestionar diferentes versiones o escenarios de una cotización.
 
