# Sección 1: Segunda versión del caso de negocio

## Presupuesto Pre-Operación

Supuesto para estimacion de desarrollo inicial: 2 meses de construccion y puesta en marcha.

Tarifa de trabajo usada: 17.000 COP/hora.

Dedicacion estimada por desarrollador: 9 horas/semana (6 por fuera + 3 de clase), equivalente a 36 horas/mes.

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) |
|---|---:|---:|---:|---:|
| PERSONAL (desarrollador fullstack) | mes-persona | 612.000 | 6 (3 dev x 2 meses) | 3.672.000 |
| LICENCIAS ACTIVOS DIGITALES (dominio y pruebas en despliegue) | paquete pre-lanzamiento | 120.000 | 1 | 120.000 |
| REGISTRO DE PROPIEDAD INTELECTUAL (marca) | tramite | 1.300.000 | 1 | 1.300.000 |
| PUBLICIDAD (campana de lanzamiento) | campana | 600.000 | 1 | 600.000 |
| **TOTAL** |  |  |  | **5.692.000** |

## Presupuesto de la Operación

### Costos Fijos (mensuales)

| Rubro | Valor mensual (COP) |
|---|---:|
| Hosting en Railway (frontend + backend + BD, plan base estimado) | 200.000 |
| Soporte y mantenimiento evolutivo (bolsa de horas del equipo) | 612.000 |
| Dominio | 10.000 |
| **Total costos fijos/mes** | **822.000** |

### Costos Variables

| Rubro | Valor por unidad o cliente |
|---|---:|
| Empaque y consumibles por pedido | 1.500 COP por pedido |
| Comisión pasarela de pago (estimada, por definir proveedor) | 3,5% + 900 COP por transacción |
| SMS confirmación vía Twilio | ~220 COP por SMS |
| Reparto a domicilio (si aplica) | según distancia y operador |

## Estimado mensual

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

- 822.000 + 110.000 + 531.250 = 1.463.250 COP/mes.

# Riesgos
 
## Inventario de Riesgos
 
| Código | Riesgo | Descripción |
|--------|--------|-------------|
| R1 | Falla del servidor | Interrupción de la potencia durante 5 minutos por falla en la UPS, causando caída de la plataforma y pérdida temporal de operaciones |
| R2 | Cambios de requisitos en el proyecto | El cliente solicita cambios significativos en los requisitos durante el desarrollo, afectando alcance, cronograma y presupuesto |
| R3 | Retrasos en el cronograma | Demoras en hitos de desarrollo críticos debido a complejidad técnica no prevista o disponibilidad limitada del equipo |
| R4 | Falta de adopción del cliente | El usuario administrativo (dueño del restaurante) no adopta completamente la plataforma, continuando con procesos manuales por resistencia al cambio |
| R5 | Pérdida de datos | Fallo en la base de datos o en el sistema de respaldos, causando pérdida de información de pedidos, clientes o historial de ventas |
| R6 | Vulnerabilidades de seguridad | Exposición de datos sensibles de clientes (direcciones, números de teléfono, historial de compras) por fallas en la implementación de seguridad |
| R7 | Bajo rendimiento de la plataforma | Tiempos de carga lentos o problemas de escalabilidad cuando aumenta el número concurrente de usuarios |
| R8 | Incompatibilidad con navegadores | La plataforma no funciona correctamente en navegadores antiguos o menos populares, excluyendo usuarios potenciales |
| R9 | Falta de capacitación del personal | El administrador y los repartidores no están debidamente capacitados en el uso de la plataforma, causando errores operativos |
| R10 | Integración fallida de pasarelas de pago | Problemas en la integración del sistema de pagos, impidiendo que los clientes completen transacciones |
| R11 | Comunicación deficiente con el cliente | Falta de claridad en requisitos, expectativas o entregables, generando desalineación y conflictos durante el proyecto |
| R12 | Dependencia de proveedores terceros | Falla de servicios de hosting, CDN o APIs externas que la plataforma requiere para funcionar correctamente |
 
## Matriz de Probabilidad e Impacto
 
| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|------------------------|---|---|---|---|---|
| **Seguro** | Riesgo Bajo | Riesgo Moderado | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Extremo |
| **Posible** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Alto |
| **Poco Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
| **Raro** | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
 
### Ubicación de Riesgos en la Matriz
 
| Código Riesgo | Probabilidad | Impacto | Clasificación | Justificación |
|---|---|---|---|---|
| **R1** - Falla del servidor | Poco Probable | Crítico | **Riesgo Moderado** | Aunque es poco probable, el impacto es crítico pues detiene operaciones. Se mitiga con infraestructura redundante. |
| **R2** - Cambios de requisitos | Muy Probable | Crítico | **Riesgo Moderado** | En proyectos con clientes, los cambios son frecuentes. El impacto es moderado-crítico si son tardíos. |
| **R3** - Retrasos cronograma | Posible | Moderado | **Riesgo Moderado** | Riesgo típico en desarrollo de software. Impacto moderado en cronograma y presupuesto. |
| **R4** - Falta de adopción cliente | Posible | Crítico | **Riesgo Moderado** | Sin adopción, el proyecto falla operacionalmente. Pero mitiga con capacitación y soporte. |
| **R5** - Pérdida de datos | Poco Probable | Catastrófico | **Riesgo Alto** | Muy poco probable con buenas prácticas, pero el impacto es catastrófico para el negocio. |
| **R6** - Vulnerabilidades seguridad | Posible | Crítico | **Riesgo Moderado** | La seguridad es crítica. Se mitiga con análisis estático (Bandit), pruebas y buenas prácticas (PEP 8). |
| **R7** - Bajo rendimiento | Posible | Moderado | **Riesgo Moderado** | Probable con crecimiento de usuarios. Impacto moderado en experiencia del usuario. |
| **R8** - Incompatibilidad navegadores | Posible | Marginal | **Riesgo Bajo** | Impacto marginal pues afecta solo a usuarios de navegadores antiguos. |
| **R9** - Falta capacitación personal | Muy Probable | Moderado | **Riesgo Bajo** | Sin capacitación adecuada es probable. Impacto moderado pero mitigable con documentación y soporte. |
| **R10** - Integración pasarelas pago | Poco Probable | Crítico | **Riesgo Moderado** | Las integraciones de terceros tienen riesgos, pero se prueba en etapas tempranas. |
| **R11** - Comunicación deficiente | Muy Probable | Moderado | **Riesgo Bajo** | Riesgo común, pero el equipo mantiene comunicación regular con el cliente para mitigarlo. |
| **R12** - Dependencia proveedores | Poco Probable | Crítico | **Riesgo Moderado** | Los proveedores terceros son confiables, pero el impacto es crítico si fallan. Se mitiga con SLAs. |
 
## Matriz RACI

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder | Dueño del Restaurante (DR) |
|---|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | I | C |
| 2. Analizar probabilidad e impacto | A | C | R | I | I |
| 3. Priorizar riesgos | A | R | C | C | I |
| 4. Diseñar estrategias de mitigación | A | C | R | C | C |
| 5. Implementar planes de mitigación | C | R | R | I | C |
| 6. Monitorear riesgos | A | R | C | I | I |
| 7. Ejecutar planes de contingencia | R | R | R | C | C |
| 8. Comunicar estado de riesgos | A | R | C | C | C |
 
- **R (Responsible):** Quién ejecuta la tarea
- **A (Accountable):** Quién es responsable final del resultado
- **C (Consulted):** Quién brinda información o perspectiva
- **I (Informed):** Quién necesita estar informado sobre el resultado
 
## Estrategias de Mitigación
 
Después de identificar y analizar los riesgos del proyecto, se propone al menos una estrategia para mitigar o controlar cada uno de ellos. Estas estrategias están alineadas con los responsables, son acordes a la probabilidad de ocurrencia y buscan reducir de manera efectiva el impacto de cada riesgo.
 
### R1 - Falla del servidor
 
**Descripción del riesgo:** Interrupción de la potencia durante 5 minutos por falla en la UPS, causando caída de la plataforma y pérdida temporal de operaciones.
 
**Estrategia de Mitigación:** 
- **Enfoque:** Prevención y recuperación
- **Acciones:**
  1. Implementar infraestructura redundante con múltiples servidores en diferentes ubicaciones geográficas (High Availability)
  2. Configurar load balancers para distribuir el tráfico automáticamente
  3. Establecer contratos de servicio (SLA) con el proveedor de hosting que garanticen 99.9% de disponibilidad
  4. Realizar pruebas mensuales de failover para asegurar que la conmutación automática funciona correctamente
  5. Mantener un sistema de monitoreo 24/7 que alerte sobre caídas inmediatas
- **Responsable (R):** Tech Lead
- **Accountable (A):** Product Owner
- **Consultado (C):** Scrum Master, Stakeholder
 
### R2 - Cambios de requisitos en el proyecto
 
**Descripción del riesgo:** El cliente solicita cambios significativos en los requisitos durante el desarrollo, afectando alcance, cronograma y presupuesto.
 
**Estrategia de Mitigación:**
- **Enfoque:** Control y comunicación
- **Acciones:**
  1. Establecer un proceso formal de gestión de cambios con el cliente que incluya evaluación de impacto
  2. Realizar sesiones de validación de requisitos al final de cada sprint para confirmar alineación con el cliente
  3. Mantener una lista de cambios solicitados y priorizar según criticidad y costo de implementación
  4. Documentar el alcance del proyecto de forma clara en el contrato para evitar interpretaciones diferentes
  5. Establecer límites de cambios permitidos sin costo adicional vs. cambios que generan reprogramación
- **Responsable (R):** Scrum Master
- **Accountable (A):** Product Owner
- **Consultado (C):** Tech Lead, Dueño del Restaurante
 
### R3 - Retrasos en el cronograma
 
**Descripción del riesgo:** Demoras en hitos de desarrollo críticos debido a complejidad técnica no prevista o disponibilidad limitada del equipo.
 
**Estrategia de Mitigación:**
- **Enfoque:** Planificación y adaptación
- **Acciones:**
  1. Incluir colchones de tiempo (buffers) en la estimación de tareas complejas (30-40% adicional)
  2. Identificar dependencias críticas entre tareas y realizar pruebas técnicas tempranas para detectar complejidad
  3. Mantener un equipo escalable con roles definidos para poder incorporar recursos si es necesario
  4. Realizar revisiones de avance bi-semanales para identificar desviaciones tempranas
  5. Priorizar funcionalidades por valor de negocio para asegurar que el MVP esté disponible a tiempo
- **Responsable (R):** Scrum Master
- **Accountable (A):** Tech Lead
- **Consultado (C):** Product Owner
 
### R4 - Falta de adopción del cliente
 
**Descripción del riesgo:** El usuario administrativo (dueño del restaurante) no adopta completamente la plataforma, continuando con procesos manuales por resistencia al cambio.
 
**Estrategia de Mitigación:**
- **Enfoque:** Capacitación y soporte
- **Acciones:**
  1. Desarrollar documentación clara y videos tutoriales para cada funcionalidad principal
  2. Realizar sesiones de capacitación presencial (mínimo 2 sesiones) con el dueño y administrador antes del go-live
  3. Establecer un período de soporte intenso (2-4 semanas post-lanzamiento) con disponibilidad para resolver dudas
  4. Crear un manual de usuario en formato digital e impreso con pasos paso a paso
  5. Diseñar la interfaz de administrador pensando en usabilidad para usuarios no técnicos (botones claros, flujos intuitivos)
  6. Realizar seguimiento mensual en los primeros 3 meses para evaluar uso real y ajustar según necesidad
- **Responsable (R):** Product Owner, Scrum Master
- **Accountable (A):** Product Owner
- **Consultado (C):** Tech Lead, Dueño del Restaurante
 
### R5 - Pérdida de datos
 
**Descripción del riesgo:** Fallo en la base de datos o en el sistema de respaldos, causando pérdida de información de pedidos, clientes o historial de ventas.
 
**Estrategia de Mitigación:**
- **Enfoque:** Prevención y recuperación
- **Acciones:**
  1. Implementar respaldos automáticos diarios con replicación en múltiples ubicaciones geográficas
  2. Realizar pruebas de restauración mensual para verificar que los respaldos se pueden recuperar correctamente
  3. Utilizar bases de datos con características de redundancia y clustering (ej: PostgreSQL con replicación)
  4. Establecer retención de respaldos de al menos 30 días para recuperarse de eliminaciones accidentales
  5. Implementar auditoría de cambios en la base de datos para rastrear modificaciones sospechosas
  6. Documentar y practicar procedimientos de recuperación ante desastres (Disaster Recovery Plan)
- **Responsable (R):** Tech Lead
- **Accountable (A):** Tech Lead
- **Consultado (C):** Stakeholder, Product Owner
 
### R6 - Vulnerabilidades de seguridad
 
**Descripción del riesgo:** Exposición de datos sensibles de clientes (direcciones, números de teléfono, historial de compras) por fallas en la implementación de seguridad.
 
**Estrategia de Mitigación:**
- **Enfoque:** Implementación y validación de seguridad
- **Acciones:**
  1. Utilizar análisis estático de seguridad (Bandit) en el pipeline de CI/CD para detectar vulnerabilidades comunes antes del deployment
  2. Implementar validación de entrada en todas las formas para prevenir inyección SQL y XSS
  3. Encriptar datos sensibles en reposo (contraseñas con bcrypt o similar) y en tránsito (HTTPS obligatorio)
  4. Seguir el estándar PEP 8 y mejores prácticas de codificación para minimizar vulnerabilidades
  5. Realizar pruebas de seguridad manuales (penetration testing) antes del go-live
  6. Implementar rate limiting y protección contra fuerza bruta en endpoints de autenticación
  7. Mantener dependencias actualizadas y aplicar parches de seguridad inmediatamente
- **Responsable (R):** Tech Lead
- **Accountable (A):** Tech Lead
- **Consultado (C):** Product Owner, Stakeholder
 
### R7 - Bajo rendimiento de la plataforma
 
**Descripción del riesgo:** Tiempos de carga lentos o problemas de escalabilidad cuando aumenta el número concurrente de usuarios.
 
**Estrategia de Mitigación:**
- **Enfoque:** Optimización y escalabilidad
- **Acciones:**
  1. Realizar pruebas de carga durante el desarrollo para identificar cuellos de botella antes del lanzamiento
  2. Implementar caché (Redis) para datos que se consultan frecuentemente (menú, productos)
  3. Optimizar queries de base de datos usando índices y evitando N+1 queries
  4. Usar CDN para servir contenido estático (imágenes, CSS, JavaScript) desde servidores geográficamente cercanos
  5. Implementar paginación en listados largos para reducir consumo de memoria
  6. Monitorear continuamente métricas de rendimiento (tiempo de respuesta, uso de CPU/memoria) con alertas
  7. Diseñar arquitectura escalable horizontalmente desde el inicio del proyecto
- **Responsable (R):** Tech Lead
- **Accountable (A):** Tech Lead
- **Consultado (C):** Product Owner
 
### R8 - Incompatibilidad con navegadores
 
**Descripción del riesgo:** La plataforma no funciona correctamente en navegadores antiguos o menos populares, excluyendo usuarios potenciales.
 
**Estrategia de Mitigación:**
- **Enfoque:** Diseño compatible y pruebas
- **Acciones:**
  1. Definir lista de navegadores soportados (ej: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
  2. Usar frameworks y librerías modernas que soporten estándares web (React, Django)
  3. Realizar pruebas de compatibilidad en navegadores reales antes de cada release
  4. Implementar fallbacks para características no soportadas en navegadores antiguos
  5. Usar polyfills cuando sea necesario para características de JavaScript modernas
  6. Probar en dispositivos móviles (iOS, Android) para asegurar responsive design
- **Responsable (R):** Tech Lead
- **Accountable (A):** Tech Lead
- **Consultado (C):** Product Owner
 
### R9 - Falta de capacitación del personal
 
**Descripción del riesgo:** El administrador y los repartidores no están debidamente capacitados en el uso de la plataforma, causando errores operativos.
 
**Estrategia de Mitigación:**
- **Enfoque:** Capacitación y soporte continuo
- **Acciones:**
  1. Crear manual de usuario detallado con screenshots y explicaciones paso a paso para cada rol
  2. Grabar videos tutoriales de 2-3 minutos para funcionalidades clave (crear pedido, asignar repartidor, ver reportes)
  3. Realizar 2-3 sesiones de capacitación presencial antes del go-live (administrador, repartidores, dueño)
  4. Establecer un sistema de soporte técnico con disponibilidad los primeros 30 días post-lanzamiento
  5. Crear guía rápida de referencia (1-2 páginas) para situaciones comunes
  6. Realizar seguimiento post-capacitación en la primera semana para identificar dudas
  7. Incluir capacitación en el onboarding de cualquier nuevo personal que se incorpore después del lanzamiento
- **Responsable (R):** Product Owner, Scrum Master
- **Accountable (A):** Product Owner
- **Consultado (C):** Tech Lead, Dueño del Restaurante
 
### R10 - Integración fallida de pasarelas de pago
 
**Descripción del riesgo:** Problemas en la integración del sistema de pagos, impidiendo que los clientes completen transacciones.
 
**Estrategia de Mitigación:**
- **Enfoque:** Validación temprana y alternativas
- **Acciones:**
  1. Realizar integración de pasarela de pago en etapa temprana del proyecto (no esperar al final)
  2. Utilizar sandbox de la pasarela de pago durante desarrollo para probar sin dinero real
  3. Implementar manejo robusto de errores y reintentos automáticos en transacciones fallidas
  4. Probar casos edge (monto cero, moneda diferente, timeout de red) antes del go-live
  5. Mantener documentación clara de la integración con ejemplos de requests/responses
  6. Establecer contacto directo con soporte técnico del proveedor de pagos para resolución rápida de incidentes
  7. Tener plan B: método alternativo de pago (transferencia bancaria, pago en efectivo al recoger) si pasarela falla
  8. Monitorear tasa de éxito de transacciones diariamente post-lanzamiento
- **Responsable (R):** Tech Lead
- **Accountable (A):** Tech Lead
- **Consultado (C):** Product Owner, Stakeholder
 
### R11 - Comunicación deficiente con el cliente
 
**Descripción del riesgo:** Falta de claridad en requisitos, expectativas o entregables, generando desalineación y conflictos durante el proyecto.
 
**Estrategia de Mitigación:**
- **Enfoque:** Comunicación regular y documentación
- **Acciones:**
  1. Establecer reuniones de sincronización regulares (mínimo bi-semanales) con el cliente
  2. Documentar todos los acuerdos en actas de reunión que sean revisadas y aprobadas por ambas partes
  3. Mantener un registro de requisitos clara y accesible (backlog del producto) que se revisa con el cliente
  4. Usar herramientas de comunicación asincrónica (ej: email, Slack) para documentar decisiones importantes
  5. Realizar demostraciones de funcionalidades completadas al final de cada sprint
  6. Crear un documento de expectativas al inicio del proyecto que defina alcance, cronograma y presupuesto
  7. Identificar puntos de contacto únicos del cliente para evitar confusiones por múltiples canales de comunicación
  8. Realizar retros regulares para identificar y resolver problemas de comunicación
- **Responsable (R):** Product Owner, Scrum Master
- **Accountable (A):** Product Owner
- **Consultado (C):** Tech Lead
 
### R12 - Dependencia de proveedores terceros
 
**Descripción del riesgo:** Falla de servicios de hosting, CDN o APIs externas que la plataforma requiere para funcionar correctamente.
 
**Estrategia de Mitigación:**
- **Enfoque:** Diversificación y monitoreo
- **Acciones:**
  1. Seleccionar proveedores de hosting con SLA mínimo de 99.9% de disponibilidad y historial comprobado
  2. Utilizar múltiples proveedores o regiones cuando sea posible para reducir dependencia de uno solo
  3. Implementar circuit breakers y fallbacks para APIs externas (ej: si servicio de maps falla, mostrar dirección textual)
  4. Monitorear proactivamente salud de servicios terceros con alertas en tiempo real
  5. Tener documentación clara del impacto si cada servicio tercero falla
  6. Realizar pruebas periódicas de degradación (qué funciona si X servicio cae)
  7. Establecer SLAs en contratos con proveedores críticos
  8. Mantener comunicación directa con soporte de proveedores críticos para resolución rápida
- **Responsable (R):** Tech Lead
- **Accountable (A):** Tech Lead
- **Consultado (C):** Product Owner, Stakeholder


# Protocolo de Pruebas de Usabilidad  
**Empanadas Caucanas Express – Sistema de Pedidos en Línea**

---

## Objetivo Principal
Evaluar la usabilidad de la plataforma e-commerce de Empanadas Caucanas Express, con el fin de garantizar una experiencia **eficaz, eficiente y satisfactoria** para los diferentes tipos de usuarios: clientes, administradores y repartidores.

---

## Metodología
Se plantea realizar pruebas de usabilidad con usuarios representativos de cada rol, asignándoles tareas reales dentro del sistema. Durante la ejecución se evaluarán métricas como:

- Tiempo de ejecución  
- Tasa de éxito  
- Número de errores  
- Número de clics  
- Nivel de satisfacción del usuario  

---

## Hipótesis, Tareas y Validación

---

### Hipótesis #1: Flujo de compra eficiente para cliente nuevo

**Hipótesis**  
Si el flujo de compra está correctamente estructurado y es intuitivo, los usuarios podrán realizar un pedido completo sin ayuda, en menos de **5 minutos**, sin cometer errores críticos.

**Tarea #1**  
**Escenario:** Desea realizar un pedido de empanadas desde la plataforma por primera vez.  

**Instrucción:**  
- Explorar el catálogo  
- Seleccionar productos  
- Agregarlos al carrito  
- Ingresar datos de entrega  
- Confirmar el pedido  

**Preguntas previas**  
- ¿Cómo realiza actualmente pedidos de comida a domicilio?  

**Preguntas posteriores**  
- ¿Tuvo dificultades en algún paso? ¿Cuál?  
- ¿El proceso le pareció claro o confuso?  

**Criterios de validación**  
- 4 de 5 usuarios completan la tarea sin ayuda  
- 4 de 5 usuarios lo hacen en menos de 5 minutos  
- Menos de 2 errores por usuario  

---

### Hipótesis #2: Claridad entre pedido inmediato y programado

**Hipótesis**  
Si la interfaz diferencia claramente entre pedido inmediato y programado, los usuarios seleccionarán correctamente el tipo de pedido sin confusión.

**Tarea #2**  
**Escenario:** Desea programar un pedido para recoger mañana a las 5:00 p.m.  

**Instrucción:**  
Seleccionar la opción correcta y configurar el pedido programado.

**Preguntas previas**  
- ¿Ha realizado pedidos programados antes?  

**Preguntas posteriores**  
- ¿Le resultó clara la diferencia entre las opciones?  

**Criterios de validación**  
- 4 de 5 usuarios seleccionan correctamente pedido programado  
- 0 errores críticos en la selección  
- Tiempo menor a 1 minuto para elegir opción  

---

### Hipótesis #3: Gestión eficiente del carrito de compras

**Hipótesis**  
Si el carrito es claro y fácil de usar, los usuarios podrán modificar productos sin errores.

**Tarea #3**  
**Escenario:** Desea cambiar la cantidad de productos antes de confirmar su pedido.  

**Instrucción:**  
- Modificar cantidades  
- Eliminar un producto  
- Revisar el total  

**Preguntas posteriores**  
- ¿Le resultó fácil modificar el carrito?  

**Criterios de validación**  
- 4 de 5 usuarios completan la tarea sin errores  
- Tiempo menor a 1 minuto  
- Sin confusión en el total del pedido  

---

### Hipótesis #4: Usabilidad del panel de administración

**Hipótesis**  
Si el panel administrativo tiene una estructura clara, los administradores podrán gestionar productos y pedidos sin dificultad.

**Tarea #4**  
**Escenario:** Necesita agregar un nuevo producto al catálogo.  

**Instrucción:**  
- Iniciar sesión  
- Crear un producto  
- Editar su información  

**Preguntas posteriores**  
- ¿Encontró fácilmente las funciones?  

**Criterios de validación**  
- 3 de 5 usuarios completan la tarea sin ayuda  
- Tiempo menor a 2 minutos  
- Sin errores críticos  

---

### Hipótesis #5: Acceso rápido a información para repartidores

**Hipótesis**  
Si la interfaz del repartidor muestra información clara y priorizada, podrá acceder rápidamente a los datos del pedido.

**Tarea #5**  
**Escenario:** Tiene un pedido asignado para entrega.  

**Instrucción:**  
- Consultar pedidos asignados  
- Revisar dirección  
- Marcar como entregado  

**Preguntas posteriores**  
- ¿La información fue suficiente para realizar la entrega?  

**Criterios de validación**  
- 4 de 5 usuarios encuentran la información en menos de 30 segundos  
- 0 errores en actualización del estado  
- Navegación sin confusión  

---

### Hipótesis #6: Satisfacción general del usuario

**Hipótesis**  
Si el sistema es usable e intuitivo, los usuarios tendrán un nivel de satisfacción alto.

**Validación (SUS)**  
Se aplicará el cuestionario SUS (System Usability Scale).

**Criterios de validación**  
- Puntaje SUS ≥ 68%  

---

# Pruebas Automáticas de Software

## Funcionalidades Sprint-01

Para ver todos los casos de prueba del sprint, puede ir aquí: [Casos de prueba Sprint-01](CasosDePrueba). En cuanto a las pruebas asociadas a las funcionalidades del Sprint 01, todas corresponden a **pruebas unitarias**, enfocadas en validar el correcto funcionamiento de cada componente de manera individual.

## Funcionalidades Sprint-02

Para ver todos los casos de prueba del sprint, puede ir aquí: [Casos de prueba Sprint-02](CasosDePrueba2).

| Funcionalidad (FR) | Tipo de Prueba | Justificación |
|-------------------|----------------|---------------|
| FR 7.1: Normalizar números telefónicos | Unitaria | Valida la lógica aislada de normalización de teléfonos en diferentes formatos (con código de país, sin código, con prefijo 57, con caracteres especiales). Requiere 4 casos de prueba unitarios sin dependencias externas. |
| FR 7.2: Construir mensajes de confirmación personalizados | Unitaria | Valida que los mensajes se construyan correctamente según el tipo de entrega (pickup, delivery, scheduled). Requiere 3 casos de prueba unitarios que validen contenido de mensaje sin llamadas externas. |
| FR 7.3: Validar credenciales de Twilio | Unitaria | Valida que el sistema detecte la presencia completa de credenciales (TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_WHATSAPP_FROM). Requiere 2 casos de prueba unitarios para verificar completitud de configuración. |
| FR 7.4: Enviar notificaciones por WhatsApp (Twilio API) | Integración | Valida el flujo completo de envío: creación de orden → construcción de mensaje → llamada a Twilio API → persistencia de registro en BD. Requiere 5 casos de prueba de integración con mock de Twilio y validación de relaciones ORM. |
| FR 18.1: Controlar acceso administrativo al historial de ventas | Integración + E2E API | Valida que solo usuarios con rol admin puedan acceder a endpoints de historial, métricas y registro de ventas manuales. Requiere 4 casos de prueba que validen autorización en diferentes endpoints. |
| FR 18.2: Filtrar historial de ventas por criterios | Integración + E2E API | Valida filtros por fecha de creación, fecha de servicio, y método de entrega. Requiere 4 casos de prueba que validen queries dinámicas a BD y rechazo de parámetros inválidos. |
| FR 18.3: Generar agregaciones y métricas de ventas | Integración + E2E API | Valida que se retornen agregaciones correctas (sum, count, average) y desglose por método de entrega. Requiere 1 caso de prueba que valide cálculos sobre datos persistidos. |
| FR 18.4: Registrar ventas manuales con items | Integración + E2E API | Valida la creación de ventas manuales con múltiples items, validación de duplicados, cálculo de totales, y que se reflejen inmediatamente en historial y métricas. Requiere 4 casos de prueba que validen transacciones complejas. |
| FR 18.5: Validar reglas de dominio en pedidos | Integración | Valida que pedidos con delivery_method="delivery" requieran dirección, y que pedidos scheduled requieran fecha futura. Requiere 2 casos de prueba que validen restricciones de negocio. |
| FR 8.1: Visualizar pedidos realizados (historial del cliente) - Happy path | Integracion + E2E API | Se valida el flujo completo autenticado `GET /api/report/orders/me/`, comprobando que el cliente vea sus pedidos persistidos y no dependa de datos mostrados en frontend. |
| FR 8.1: Visualizar pedidos realizados (historial del cliente) - Flujo alternativo | Integracion + E2E API | Se valida control de acceso del mismo endpoint cuando no hay autenticacion, asegurando respuesta 401/403 y cumplimiento de reglas de seguridad. |
| FR 20.1: Registro de historial de pedidos (ventas manuales visibles en historial admin) - Happy path | Integracion + E2E API | Se prueba la secuencia `POST /api/admin/sales/register/` seguida de `GET /api/admin/sales/history/` para verificar persistencia real y trazabilidad inmediata del registro en historial. |
| FR 20.2: Registro de historial de pedidos (validacion de filtros de historial) - Flujo alternativo | Integracion + E2E API | Se verifica rechazo de parametros invalidos (por ejemplo `time_basis` invalido) en `GET /api/admin/sales/history/`, garantizando robustez de reglas de consulta y consistencia de errores esperados. |
| FR 17.1: Consultar reportes de ventas (analitica) - Happy path | Integracion + E2E API | Se valida `GET /api/report/admin/sales/analysis/` con filtros validos para comprobar que se generan resumen, series y graficas en base64 sobre datos reales de BD. |
| FR 17.2: Consultar reportes de ventas (analitica) - Flujo alternativo | Integracion + E2E API | Se valida que un usuario no administrador no pueda consultar reportes (`403`), cubriendo el criterio de autorizacion para informacion sensible de negocio. |
| FR 3.1: Realizar un pedido a domicilio - Happy path | Integración + E2E API | Se valida el flujo completo de creación de un pedido a domicilio con dirección válida, asociación a la modalidad `delivery` y cálculo del tiempo estimado de entrega sobre datos reales del backend. |
| FR 3.2: Realizar un pedido a domicilio - Flujo alternativo | Integración + E2E API | Se valida el rechazo del pedido cuando la dirección no es válida o falta información obligatoria, confirmando que el sistema aplica reglas de negocio y no crea órdenes inconsistentes. |
| FR 12.1: Gestionar horarios de atención y disponibilidad - Happy path | Integración + E2E API | Se valida que el administrador pueda actualizar la configuración de horarios y que los cambios se reflejen de forma inmediata en la validación de pedidos. |
| FR 12.2: Gestionar horarios de atención y disponibilidad - Flujo alternativo | Integración + E2E API | Se valida que un pedido fuera del horario configurado sea rechazado, asegurando que la restricción temporal se aplique correctamente desde la capa de dominio. |