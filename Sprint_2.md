# Sección 1: Segunda versión del caso de negocio

## 1.1 Presupuesto Pre-Operación

Supuesto para estimación de desarrollo inicial: 2 meses de construcción y puesta en marcha.

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) |
|---|---:|---:|---:|---:|
| PERSONAL (desarrollador fullstack) | mes-persona | 2.500.000 | 6 (3 dev x 2 meses) | 15.000.000 |
| LICENCIAS ACTIVOS DIGITALES (dominio y pruebas en despliegue) | paquete pre-lanzamiento | 120.000 | 1 | 120.000 |
| REGISTRO DE PROPIEDAD INTELECTUAL (marca) | tramite | 1.300.000 | 1 | 1.300.000 |
| PUBLICIDAD (campaña de lanzamiento) | campaña | 600.000 | 1 | 600.000 |
| **TOTAL** |  |  |  | **17.020.000** |

## 1.2 Presupuesto de la Operación

### 1.2.1 Costos Fijos (mensuales)

| Rubro | Valor mensual (COP) |
|---|---:|
| Hosting en Railway (frontend + backend + BD, plan base estimado) | 200.000 |
| Soporte y mantenimiento evolutivo (bolsa de horas del equipo) | 1.200.000 |
| Dominio | 10.000 |
| **Total costos fijos/mes** | **1.410.000** |

### 1.2.2 Costos Variables

| Rubro | Valor por unidad o cliente |
|---|---:|
| Empaque y consumibles por pedido | 1.500 COP por pedido |
| Comisión pasarela de pago (estimada, por definir proveedor) | 3,5% + 900 COP por transacción |
| SMS confirmación vía Twilio | ~220 COP por SMS |
| Reparto a domicilio (si aplica) | según distancia y operador |

## 1.3 Estimado mensual

Supuestos usados para el estimado:

- 500 SMS de confirmación al mes.
- 250 transacciones/mes por pasarela.
- Comisión pasarela estimada: 3,5% + 900 COP por transacción.
- Ticket promedio estimado por transacción: 35.000 COP.

Calculo de costos variables del escenario:

- Twilio: 500 x 220 = 110.000 COP/mes.
- Pasarela (componente fijo): 250 x 900 = 225.000 COP/mes.
- Pasarela (componente porcentual): 250 x 35.000 x 3,5% = 306.250 COP/mes.
- Pasarela total estimada: 531.250 COP/mes.

Estimado mensual total (costos fijos + Twilio + pasarela):

- 1.410.000 + 110.000 + 531.250 = 2.051.250 COP/mes.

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


# Sección 2 


#  Protocolo Pruebas de Usabilidad  
Empanadas Caucanas Express - Sistema de Pedidos en Línea  

---

##  Protocolo

Se planifican pruebas de usabilidad con usuarios finales del sistema, considerando los siguientes perfiles:

- Clientes finales  
- Administradores del restaurante  
- Repartidores  

El objetivo es evaluar la **facilidad de uso, eficiencia y satisfacción** del sistema en tareas reales.

Nota:  
Este documento corresponde únicamente a la **planeación**.  
La ejecución se realizará en el **Sprint 3**.

---

##  Tareas

###  Cliente Final
- Explorar el catálogo de productos  
- Buscar un producto específico  
- Agregar productos al carrito  
- Modificar cantidades en el carrito  
- Programar pedido (inmediato o futuro)  
- Ingresar datos de entrega  
- Confirmar pedido  

###  Cliente Recurrente
- Iniciar sesión  
- Seleccionar productos desde historial  
- Programar pedido futuro  
- Confirmar pedido  
- Consultar pedidos realizados  

###  Administrador
- Iniciar sesión  
- Acceder al panel de administración  
- Crear/editar productos  
- Gestionar catálogo  
- Visualizar pedidos  
- Asignar pedidos a repartidores  

### Repartidor
- Iniciar sesión  
- Consultar pedidos asignados  
- Ver detalles del pedido  
- Actualizar estado del pedido  
- Confirmar entrega  

---

### ✔️ Validación de tareas

- ¿Las tareas están redactadas de forma comprensible?  
  ✔️ Sí, usan lenguaje claro y orientado al usuario  

- ¿Las tareas representan objetivos reales del usuario?  
  ✔️ Sí, corresponden a flujos reales del sistema (compra, gestión y entrega)  

---

##  Hipótesis y Preguntas

###  Hipótesis

- Los usuarios podrán completar las tareas principales sin asistencia  
- La interfaz será intuitiva para usuarios con conocimientos básicos  
- El flujo de compra será rápido y sin fricción  
- Los administradores podrán gestionar el sistema sin dificultad  
- Los repartidores podrán acceder rápidamente a la información crítica  

---

###  Preguntas de investigación

- ¿Los usuarios pueden completar un pedido sin ayuda?  
- ¿Existen puntos de confusión en el flujo de compra?  
- ¿Es clara la diferencia entre pedido inmediato y programado?  
- ¿Los administradores encuentran fácilmente las funciones clave?  
- ¿Los repartidores acceden rápidamente a la información necesaria?  

---

###  Criterios de evaluación

- Tiempo para completar tareas  
- Tasa de éxito  
- Número de errores  
- Número de clics  
- Nivel de satisfacción del usuario  

---

### ✔️ Validación

- ¿Las hipótesis están formuladas con base en el diseño o supuestos previos?  
  ✔️ Sí, se basan en el diseño de la interfaz y flujos definidos  

- ¿Las preguntas de investigación están alineadas con las tareas?  
  ✔️ Sí, evalúan directamente los flujos ejecutados por los usuarios  

- ¿Los criterios de evaluación son medibles?  
  ✔️ Sí, incluyen métricas cuantificables (tiempo, éxito, errores, satisfacción)  

---