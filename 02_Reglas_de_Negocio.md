# Deliverable 2: Reglas de Negocio (Preliminar)

**Fecha:** 14 de Julio de 2026
**Autor:** Gemini CLI
**Versión:** 0.1 (Preliminar, sujeta a validación con datos del `tabulador`)

## 1. Introducción

Este documento define las reglas de negocio inferidas del análisis del archivo `Copia de PP-XXX-08-01_R1.csv` y las fórmulas proporcionadas. Estas reglas son la base para la lógica de la aplicación y deben ser validadas una vez que se tenga acceso a la información completa del `tabulador`.

## 2. Entidades de Negocio Principales

*   **Cotización:** El documento principal que agrupa todos los cálculos.
*   **Proyecto:** Contenedor de una o más cotizaciones.
*   **Vuelta/Viaje:** Representa un viaje de ida y vuelta para la ejecución de un trabajo.
*   **Flotilla:** Un equipo de personas que realizan el trabajo.
*   **Material:** Insumos como tubería, pintura, aislamiento, etc.
*   **Servicio:** Actividades como la aplicación de pintura, instalación, etc.
*   **Parámetro General:** Costos y variables base (costo de hotel, comida, sueldos).

## 3. Reglas de Cálculo de Costos

### R-N-001: Costo de Comidas en Tránsito
El costo total de comidas durante el tránsito se calcula multiplicando el número de personas, el número de días de trayecto, la cantidad de comidas por día y el costo promedio por comida.
*   **Fórmula:** `CostoComidas = NumPersonas * DiasTrayecto * ComidasPorDia * CostoPromedioComida`
*   **Dependencias:** `D12*D8*D7*D5`

### R-N-002: Cálculo de Habitaciones
El número de habitaciones requeridas se calcula dividiendo el número de personas entre el número de personas por habitación. Se debe considerar un redondeo hacia el entero superior (techo) si la división no es exacta.
*   **Fórmula:** `NumHabitaciones = CEILING(NumPersonas / PersonasPorHabitacion)`
*   **Dependencias:** `D5/D9` (El Excel original parece truncar, se necesita clarificación).

### R-N-003: Costo de Hospedaje en Operación
El costo total de hospedaje es el producto del número de habitaciones, el costo promedio del hotel y los días de ejecución en planta.
*   **Fórmula:** `CostoHospedaje = NumHabitaciones * CostoPromedioHotel * DiasEjecucionPlanta`
*   **Inferencia:** Esta fórmula no está explícita pero se deduce de la estructura.

### R-N-004: Costo de Gasolina en Operación
El costo total de gasolina para traslados locales es el costo diario de gasolina por los días de ejecución en planta.
*   **Fórmula:** `CostoGasolinaLocal = CostoGasolinaDiario * DiasEjecucionPlanta`
*   **Inferencia:** Deducido de la estructura.

### R-N-005: Días Totales Pagados
Los días totales a pagar a un trabajador son la suma de los días de ejecución en planta y los días de traslados.
*   **Fórmula:** `DiasTotales = DiasEjecucionPlanta + DiasTraslados`
*   **Dependencias:** `D31+D32`

### R-N-006: Costo de Mano de Obra (Sueldos)
El costo total de mano de obra por flotilla se calcula multiplicando los días totales, el sueldo diario sugerido y el número de personas. A este total se le aplica un porcentaje de sobrecosto administrativo.
*   **Fórmula:** `SueldoPorTrabajador = DiasTotales * SueldoDiarioSugerido * (1 + PorcentajeSobrecosto / 100)`
*   `CostoTotalMO = SueldoPorTrabajador * NumPersonas`
*   **Dependencias:** `((100+D34)/100)*D33*D30`, `D35*D5`

### R-N-007: Costo Total por Operación (Vuelta)
El costo total de una "vuelta" es la suma de todos los costos de viáticos (ida y vuelta), hospedaje, gasolina local y mano de obra.
*   **Fórmula:** `CostoTotalVuelta = CostosViaticosIda + CostosViaticosVuelta + CostoHospedaje + CostoGasolinaLocal + CostoTotalMO`
*   **Dependencias:** `D17+D12`, `D13+D14+D18+D19+D23+D27+D36`

### R-N-008: Costo Total del Proyecto
El costo total del proyecto se calcula multiplicando el costo total por vuelta por el número de vueltas y el número de flotillas.
*   **Fórmula:** `CostoTotalProyecto = CostoTotalVuelta * NumVueltas * NumFlotillas`
*   **Inferencia:** Deducido de la sección 8.

### R-N-009: Cálculo de Bonus
Se calcula un bono como un porcentaje del costo total del proyecto.
*   **Fórmula:** `Bonus = CostoTotalProyecto * PorcentajeBonus`
*   **Dependencias:** `D43*D44*D39`

### R-N-010: Costo de Materiales (Regla Hipotética)
*(Esta regla es una suposición basada en la estructura y el nombre "tabulador")*
El costo de materiales (tubería, pintura, etc.) se calcula multiplicando la cantidad requerida (ej. metros lineales, número de piezas) por un costo unitario. Este costo unitario se obtiene de una tabla de referencia (el **tabulador**).
*   **Fórmula Hipotética:** `CostoTuberia = LongitudTuberia * PrecioUnitarioTuberia(Diametro)`
*   **Dependencias:** `D64*D65`, `D64*D67+D66*D68` (estas fórmulas sugieren cálculos basados en cantidad y precio).

### R-N-011: Factor de Seguridad
Se aplica un factor de seguridad (multiplicador, ej. 1.1 para 10%) al costo total de los materiales para cubrir imprevistos.
*   **Fórmula:** `CostoMaterialesAjustado = CostoTotalMateriales * FactorSeguridadMtls`
*   **Dependencias:** `D101*D100`

### R-N-012: Costo Total General
El costo total final de la cotización es la suma del costo total de mano de obra y el costo total de materiales ajustado.
*   **Fórmula:** `CostoTotalGeneral = CostoTotalMOProyecto + CostoMaterialesAjustado`
*   **Dependencias:** `D102+D46`

### R-N-013: Totalización de Múltiples Escenarios
El sistema permite la suma de los costos totales de múltiples escenarios de cotización para obtener un gran total.
*   **Fórmula:** `GranTotal = TotalEscenario1 + TotalEscenario2 + ...`
*   **Dependencias:** `D105+I105+N105+S105+...`

## 4. Suposiciones Clave y Puntos a Validar

1.  **Redondeo:** ¿Cómo se deben redondear los cálculos, especialmente en divisiones como el número de habitaciones? (Ver R-N-002).
2.  **Tabulador:** La existencia y estructura del `tabulador` es la mayor suposición. Se necesita confirmar si contiene precios de materiales, costos de servicios, tarifas, etc., y cómo se realiza la búsqueda en él (ej. por diámetro de tubería, por tipo de pintura, etc.).
3.  **Fórmulas Condicionales:** La lista de fórmulas no muestra lógica condicional (ej. `SI(...)`), pero es muy probable que existan. Por ejemplo, el precio podría cambiar si la cantidad supera un umbral. Esto debe ser investigado.
4.  **Valores Fijos vs. Variables:** Se asume que valores como "Costo Promedio Hotel" son parámetros que el usuario puede cambiar por cotización, pero podrían ser valores fijos o venir de otra tabla.

Este documento deberá ser revisado y expandido una vez que se complete el análisis de los archivos CSV solicitados.
