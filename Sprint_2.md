# Sección 1: Segunda versión del caso de negocio

## 1.1 Presupuesto Pre-Operacion

Supuesto para estimacion de desarrollo inicial: 2 meses de construccion y puesta en marcha.

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) |
|---|---:|---:|---:|---:|
| PERSONAL (desarrollador fullstack) | mes-persona | 3.500.000 | 6 (3 dev x 2 meses) | 21.000.000 |
| EQUIPOS (depreciacion/uso de equipos propios) | mes-persona | 250.000 | 6 | 1.500.000 |
| LICENCIAS ACTIVOS DIGITALES (dominio, herramientas colaborativas, diseño) | paquete pre-lanzamiento | 180.000 | 1 | 180.000 |
| TRANSPORTE (reuniones, validaciones de campo) | salida | 25.000 | 6 | 150.000 |
| REGISTRO DE PROPIEDAD INTELECTUAL (marca) | tramite | 1.300.000 | 1 | 1.300.000 |
| PUBLICIDAD (campaña de lanzamiento) | campaña | 600.000 | 1 | 600.000 |
| **TOTAL** |  |  |  | **24.880.000** |

## 1.2 Presupuesto de la Operacion

### 1.2.1 Costos Fijos (mensuales)

| Rubro | Valor mensual (COP) |
|---|---:|
| Hosting en Railway (frontend + backend + BD, plan base estimado) | 200.000 |
| Soporte y mantenimiento evolutivo (bolsa de horas del equipo) | 2.700.000 |
| Dominio y certificados (prorrateado mensual) | 10.000 |
| Herramientas operativas (monitoreo/logs, diseno, colaboracion) | 70.000 |
| Servicios administrativos y conectividad | 120.000 |
| **Total costos fijos/mes** | **3.100.000** |

### 1.2.2 Costos Variables

| Rubro | Valor por unidad o cliente |
|---|---:|
| Empaque y consumibles por pedido | 1.500 COP por pedido |
| Comision pasarela de pago (estimada, por definir proveedor) | 3,5% + 900 COP por transaccion |
| SMS confirmacion via Twilio | ~220 COP por SMS |
| Reparto a domicilio (si aplica) | segun distancia y operador |

## 1.3 Estimado mensual (500 SMS Twilio + 250 transacciones)

Supuestos usados para el estimado:

- 500 SMS de confirmacion al mes.
- 250 transacciones/mes por pasarela.
- Comision pasarela estimada: 3,5% + 900 COP por transaccion.
- Ticket promedio estimado por transaccion: 35.000 COP.

Calculo de costos variables del escenario:

- Twilio: 500 x 220 = 110.000 COP/mes.
- Pasarela (componente fijo): 250 x 900 = 225.000 COP/mes.
- Pasarela (componente porcentual): 250 x 35.000 x 3,5% = 306.250 COP/mes.
- Pasarela total estimada: 531.250 COP/mes.

Estimado mensual total (costos fijos + Twilio + pasarela):

- 1.600.000 + 110.000 + 531.250 = 2.241.250 COP/mes.

## 1.3 Twilio: limites de 500 o 1000 mensajes al mes

Se consideran dos escenarios para SMS de confirmacion:

- Escenario A (500 SMS/mes): 500 x 220 = 110.000 COP/mes.
- Escenario B (1000 SMS/mes): 1000 x 220 = 220.000 COP/mes.

Nota: el costo real depende del pais/destino, tipo de numero y tarifa vigente de Twilio. Se recomienda mantener tope mensual y alertas de consumo para no exceder el presupuesto.

## 1.4 Pasarela de pago (pendiente de seleccion)

Actualmente no hay pasarela de pago integrada en el codigo. Se recomienda evaluar al menos 2 proveedores (por ejemplo Wompi, Mercado Pago, PayU o ePayco) con estos criterios:

- Costo por transaccion y costo fijo por cobro.
- Facilidad de integracion con Django/Next.js.
- Soporte de PSE, tarjetas y billeteras en Colombia.
- Tiempos de abono y calidad de soporte.
- Webhooks y conciliacion de pagos para reportes.

## 1.5 Hallazgos tecnicos del proyecto (revision de codigo)

Tecnologias/herramientas identificadas en el repositorio:

- Backend: Django + Django REST Framework + Token Auth.
- Base de datos: PostgreSQL.
- Frontend: Next.js + React + TypeScript.
- Infra local y despliegue actual de desarrollo: Docker Compose.
- Geocodificacion de direcciones: Nominatim (OpenStreetMap) via requests.
- Visualizacion/reportes: matplotlib, numpy, seaborn.

Sobre pagos y mensajeria:

- No se detecto SDK o dependencia de pasarela de pago integrada aun.
- No se detecto dependencia instalada de Twilio en requirements actuales; se considera integracion planificada para mensajes de confirmacion.

## 1.6 Recomendaciones financieras rapidas

- Definir presupuesto objetivo mensual maximo para operacion (ejemplo: 3,5M COP/mes).
- Implementar control de gasto por SMS con topes y alertas.
- Modelar margen neto por pedido incorporando comision de pasarela y SMS.
- Revisar costos reales durante 2-3 meses y ajustar las estimaciones.


## 1.1 Finanzas

### Presupuesto Pre-Operación
| RUBROS                             | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|-----------------------------------|--------|----------------|----------|----------|
| PERSONAL                          |        |                |          |          |
| EQUIPOS                           |        |                |          |          |
| LICENCIAS ACTIVOS DIGITALES       |        |                |          |          |
| TRANSPORTE                        |        |                |          |          |
| REGISTRO DE PROPIEDAD INTELECTUAL |        |                |          |          |
| PUBLICIDAD                        |        |                |          |          |
| TOTAL                             |        |                |          |          |

### Presupuesto de la Operación

**Costos Fijos**

Costos que se mantienen independientes del número de productos o clientes, estime su valor aproximado mensual.

| Rubro | Valor mensual |
|-------|--------------|
|       |              |
|       |              |
|       |              |

**Costos Variables**

Son costos asociados a la cantidad de productos o clientes.

| Rubro | Valor por unidad o cliente |
|-------|---------------------------|
|       |                           |
|       |                           |
|       |                           |

## 1.2 Riesgos

### Inventario de Riesgos

| Código | Riesgo            | Descripción                                                        |
|--------|------------------|---------------------------------------------------------------------|
| R1     | Falla del servidor | Interrupción de la potencia durante 5 minutos por falla en la UPS |
| R2     | (...)            |                                                                     |

### Matriz de Probabilidad e Impacto

| Probabilidad \ Impacto | Despreciable   | Marginal         | Moderado        | Crítico         | Catastrófico    |
|------------------------|----------------|------------------|-----------------|-----------------|-----------------|
| Seguro                 | Riesgo Bajo    | Riesgo Moderado  | Riesgo Alto     | Riesgo Extremo  | Riesgo Extremo  |
| Muy Probable           | Riesgo Mínimo  | Riesgo Bajo      | Riesgo Moderado | Riesgo Moderado | Riesgo Extremo  |
| Posible                | Riesgo Mínimo  | Riesgo Bajo      | Riesgo Moderado | Riesgo Moderado | Riesgo Alto     |
| Poco Probable          | Riesgo Mínimo  | Riesgo Bajo      | Riesgo Bajo     | Riesgo Moderado | Riesgo Alto     |
| Raro                   | Riesgo Mínimo  | Riesgo Mínimo    | Riesgo Bajo     | Riesgo Moderado | Riesgo Alto     |

### Matriz RACI

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder | (...)|
|--------------------------------|--------------------|-------------------|----------------|-------------|-------|
| 1. Identificar riesgos         | A                  | R                 | C              | I           |       |
| 2. (...)                       |                     |                    |                |               |        |

### Estrategias de Mitigación


# Protocolo Pruebas de Usabilidad

## Funcionalidades Sprint-01

Para ver todos los casos de prueba del sprint, puede ir aquí: [Casos de prueba Sprint-01](CasosDePrueba).

| Funcionalidad (FR) | Tipo de Prueba | Justificación |
|-------------------|----------------|---------------|
| FR1               |                |               |
| FR2               |                |               |
| FR3               |                |               |
| FR4               |                |               |
| FR5               |                |               |
| FR6               |                |               |
| FR7               |                |               |

## Funcionalidades Sprint-02

Para ver todos los casos de prueba del sprint, puede ir aquí: [Casos de prueba Sprint-02](CasosDePrueba2).

| Funcionalidad (FR) | Tipo de Prueba | Justificación |
|-------------------|----------------|---------------|
| FR1               |                |               |
| FR2               |                |               |
| FR3               |                |               |
| FR4               |                |               |
| FR5               |                |               |
| FR6               |                |               |
| FR7               |                |               |
| FR8               |                |               |
| FR9               |                |               |
