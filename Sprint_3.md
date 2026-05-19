# Tercera versión del Caso de Negocio

## Análisis de viabilidad

### Viabilidad Técnica

Las tecnologías seleccionadas son estándar en la industria: Python con Django para backend, React para frontend, PostgreSQL como base de datos y Railway como proveedor de hosting. El equipo de tres desarrolladores fullstack cuenta con experiencia en estas herramientas.

En cuanto a seguridad, el plan incluye análisis estático de código con Bandit, validación de entrada para prevenir inyecciones SQL y XSS, encriptación de datos en reposo y en tránsito, y un penetration test antes del lanzamiento.

El proyecto es técnicamente viable. Las herramientas son maduras, el equipo tiene las competencias necesarias y la arquitectura es escalable.

---

### Viabilidad Operativa

El sistema está diseñado para tres grupos de usuarios: clientes finales que hacen pedidos, la administradora del restaurante que gestiona operaciones, y los repartidores que entregan los pedidos.

Para clientes finales, el sistema cubre la necesidad de hacer pedidos sin depender de WhatsApp. Tendrán acceso al catálogo, podrán registrar pedidos y hacer seguimiento en tiempo real.

La administradora podrá centralizar la gestión de pedidos, catálogo, asignación de repartidores y generación de reportes en una sola plataforma. Actualmente estos procesos son manuales y distribuidos.

Los repartidores consultarán los pedidos asignados y confirmarán las entregas a través del sistema.

El riesgo principal es la adopción. La solución contempla capacitación presencial antes del lanzamiento, soporte intensivo durante las primeras semanas, documentación clara, y un diseño enfocado en usabilidad. Esto mitiga significativamente la resistencia al cambio.

El proyecto es operativamente viable. Cubre todas las necesidades identificadas y tiene un plan de adopción realista.

---

### Viabilidad Financiera

La inversión inicial de desarrollo es 5.692.000 COP para dos meses de construcción con tres desarrolladores. Los costos operativos mensuales se estiman en 822.000 COP, cubriendo hosting, soporte, mantenimiento y dominio.

A esto se suman costos variables que dependen del volumen de transacciones: la pasarela de pagos (3.5% más 900 COP por transacción) y SMS de confirmación vía Twilio (220 COP por mensaje).

El proyecto es financieramente viable por varias razones. Primero, porque la plataforma reduce significativamente los errores operativos que actualmente ocurren con la gestión manual en WhatsApp. Cuando desaparecen los pedidos mal anotados y las confusiones de direcciones o productos, el negocio opera con más eficiencia sin gastos adicionales.

Segundo, porque centralizar la información en un sistema único permite a la administradora tomar decisiones basadas en datos reales de ventas y comportamiento de clientes. Esto facilita optimización de procesos, ajuste de inventario y estrategias comerciales que antes eran imposibles con registros desorganizados.

Tercero, porque el sistema elimina el trabajo manual de asignación de repartidores. En lugar de llamadas y mensajes, las rutas se pueden optimizar automáticamente, reduciendo tiempo de entrega y costos de operación.

Cuarto, porque la facilidad de hacer pedidos en línea probablemente aumente el volumen de ventas por domicilio. Actualmente representa el 10% de ingresos porque requiere llamar o escribir por WhatsApp. Un sistema accesible desde el navegador probablemente incremente este volumen.

La viabilidad financiera se sustenta en que los costos de operación son bajos comparados con el tamaño del negocio, y los beneficios operativos como menos errores, mejor información, menos trabajo manual, se dan de manera inmediata.

---

### Factores Pendientes

La pasarela de pagos aún no está definida. Se ha estimado una comisión de 3.5% más 900 COP por transacción, pero esto depende del proveedor final. Es importante cerrar esto antes de lanzar el proyecto a producción para validar que los números se mantienen.

Las proyecciones de transacciones (250 mensuales) son estimaciones basadas en crecimiento esperado. Requieren validación en los primeros tres meses de operación.

---

## Conclusión

El proyecto es viable desde los tres puntos de vista evaluados.

Técnicamente, cuenta con tecnologías probadas y un equipo capaz. Los riesgos técnicos están identificados y tienen mitigaciones concretas.

Operativamente, la solución cubre todas las necesidades de los usuarios y tiene un plan de adopción realista que mitiga la resistencia al cambio.

Financieramente y sin realizar un cálculo de los valores reales que representaría la adopción de la aplicación, se puede evidenciar que la disminución de reprocesos y la facilidad de tener todo en un mismo lugar permitiría un retorno a mediano y largo plazo.

# Resultados Pruebas de Usabilidad

## Empanadas Caucanas Express – Sistema de Pedidos en Línea
 
**Fecha de Prueba:** Mayo 15, 2026  
**Ubicación:** Medellín, Antioquia  
**Evaluador:** Usuario Común (Contexto: Usuario de aplicaciones de delivery como Rappi, DiDi Food, Domino's)  
**Plataforma:** https://empanadas-caucanas-express.vercel.app/  

---
 
## 1. Objetivo Principal
 
Evaluar la usabilidad de la plataforma e-commerce de Empanadas Caucanas Express, con el fin de garantizar una experiencia eficaz, eficiente y satisfactoria para los diferentes tipos de usuarios: clientes, administradores y repartidores.
 
---
 
## 2. Logística de la Prueba
 
| Aspecto | Detalles |
|--------|---------|
| **Lugar** | Medellín, Antioquia (Contexto urbano típico) |
| **Fecha** | Mayo 15, 2026 |
| **Duración** | 45 minutos aproximadamente |
| **Personas** | 1 usuario común (cliente potencial) |
| **Equipos** | Computador, navegador web, cronómetro |
| **Tipo de Usuario** | Cliente frecuente de plataformas de delivery (1 vez por semana o cada media semana) |
 
---
 
## 3. Perfil del Usuario Evaluador
 
- **Contexto de Compra:** Realiza pedidos de comida a través de aplicaciones como Rappi, DiDi Food, y directamente en sitios web (Domino's, Papa John's)
- **Frecuencia:** Una vez a la semana o cada media semana
- **Experiencia:** Familiarizado con flujos de compra en plataformas digitales
- **Ubicación:** Medellín, Antioquia
- **Expectativas:** Interfaz intuitiva, proceso rápido y opciones claras para personalizar pedidos
---
 
## 4. Hipótesis y Tareas de Validación
 
### Hipótesis #1: Flujo de compra eficiente para cliente nuevo
 
**Planteamiento:**  
Si el flujo de compra está correctamente estructurado y es intuitivo, los usuarios podrán realizar un pedido completo sin ayuda, en menos de 5 minutos, sin cometer errores críticos.
 
**Tarea #1:** Realizar un primer pedido de productos varios
 
**Instrucción:**
1. Explorar el catálogo
2. Seleccionar productos (mínimo 3 productos diferentes)
3. Agregar al carrito
4. Ingresar datos de entrega
5. Confirmar el pedido
**Preguntas previas:**
- ¿Cómo realiza actualmente pedidos de comida a domicilio?
**Respuesta:** "Uso Rappi, DiDi Food, y a veces directamente en Domino's o Papa John's. Una vez a la semana o cada media semana."
 
**Ejecución de la Tarea:**
 
| Paso | Acción | Tiempo | Resultado | Notas |
|------|--------|--------|-----------|-------|
| 1 | Acceder al sitio web | 10s | Exitoso | Página carga correctamente, logo visible |
| 2 | Intentar explorar catálogo | 15s | Bloqueado | PROBLEMA CRITICO DE AUTENTICACION: Al intentar agregar un producto al carrito, el sistema solicita iniciar sesión |
| 3 | Buscar botón "Registrarse" | 20s | No visible | HALLAZGO CRITICO: No hay botón de "Registrarse" visible en la pantalla principal. Usuario debe buscar en la barra lateral/menú hamburguesa para encontrar la opción de registro |
| 4 | Navegar a sección de registro | 30s | Confuso | Usuario debe hacer clic en menú lateral para acceder a "Registrarse" - flujo no intuitivo |
| 5 | Completar formulario de registro | 45s | Exitoso | Formulario con email, contraseña, nombre |
| 6 | Iniciar sesión después del registro | 20s | Exitoso | Login successful después del registro |
| 7 | Explorar catálogo (ya autenticado) | 25s | Exitoso | Catálogo visible, productos diferenciados |
| 8 | Seleccionar 1º producto | 15s | Exitoso | Botón "Agregar" ubicado correctamente |
| 9 | Intentar agregar cantidad directa | 20s | Parcial | PROBLEMA: No hay opción para especificar cantidad al agregar |
| 10 | Seleccionar 2º producto | 10s | Exitoso | Botón visible |
| 11 | Seleccionar 3º producto | 10s | Exitoso | Botón visible |
| 12 | Acceder al carrito | 8s | Exitoso | Ícono carrito ubicado en header |
| 13 | Revisar carrito | 20s | Critico | PROBLEMA CRITICO: Cada producto agregado aparece como ítem separado si se agrega varias veces el mismo producto  |
| 14 | Modificar cantidad en carrito | 30s | Critico | HALLAZGO CLAVE: Los controles para aumentar/disminuir cantidad SOLO están en el carrito, no en el catálogo |
| 15 | Ingresar datos de entrega | 45s | Exitoso | Formulario claro y completo |
| 16 | Confirmar pedido | 15s | Exitoso | Confirmación visible |
 
**Tiempo Total:** 8 minutos 23 segundos (Excede meta de 5 minutos debido a barrera de autenticación)
 
**Preguntas posteriores:**
- ¿Tuvo dificultades en algún paso? ¿Cuál?
  - **Respuesta:** Sí, múltiples. La mayor dificultad fue que el botón de registro no era visible inicialmente. Luego, al agregar productos sin especificar cantidad, el carrito se llena de ítems redundantes.
  
- ¿El proceso le pareció claro o confuso?
  - **Respuesta:** Muy confuso al inicio. El requisito de autenticación inmediata no es estándar en plataformas como Rappi o Domino's que permiten agregar al carrito  sin iniciar sesión. Además, el botón de registro no es evidente.
**Criterios de Validación:**
 
| Criterio | Meta | Resultado | Estado |
|----------|------|-----------|--------|
| Completar tarea sin ayuda | 4 de 5 | 1 de 1 | Parcial (necesitó encontrar registro) |
| Tiempo < 5 minutos | 4 de 5 | 0 de 1 (8:23) | No Cumple |
| Menos de 2 errores | 4 de 5 | 2 errores | No Cumple |
 
---
 
### Hipótesis #2: Gestión eficiente del carrito de compras
 
**Planteamiento:**  
Si el carrito es claro y fácil de usar, los usuarios podrán modificar productos sin errores.
 
**Tarea #2:** Modificar cantidades y eliminar productos en el carrito
 
**Instrucción:**
1. Aumentar la cantidad de un producto a 4 unidades
2. Eliminar un producto
3. Revisar el total actualizado
**Ejecución de la Tarea:**
 
| Paso | Acción | Tiempo | Resultado | Notas |
|------|--------|--------|-----------|-------|
| 1 | Localizar botón para aumentar cantidad | 10s | Exitoso | Botón (+) ubicado al lado de la cantidad |
| 2 | Aumentar cantidad a 4 | 15s | Exitoso | Total se actualiza automáticamente |
| 3 | Eliminar un producto (botón de papelera) | 8s | Exitoso | Producto removido del carrito |
| 4 | Verificar total actualizado | 5s | Exitoso | Precio total refleja cambios |
 
**Tiempo Total:** 38 segundos
 
**Preguntas posteriores:**
- ¿Le resultó fácil modificar el carrito?
  - **Respuesta:** Sí, una vez en el carrito es muy fácil. El problema es que los controles deberían estar TAMBIÉN en el catálogo.
**Criterios de Validación:**
 
| Criterio | Meta | Resultado | Estado |
|----------|------|-----------|--------|
| Completar sin errores | 4 de 5 | 1 de 1 | Cumple |
| Tiempo < 1 minuto | 4 de 5 | 1 de 1 (0:38) | Cumple |
| Sin confusión en total | 4 de 5 | 1 de 1 | Cumple |
 
---
 
### Hipótesis #3: Claridad entre pedido inmediato y programado
 
**Planteamiento:**  
Si la interfaz diferencia claramente entre pedido inmediato y programado, los usuarios seleccionarán correctamente el tipo de pedido sin confusión.
 
**Tarea #3:** Programar un pedido para mañana a las 5:00 p.m.
 
**Ejecución de la Tarea:**
 
| Paso | Acción | Resultado | Notas |
|------|--------|-----------|-------|
| 1 | Buscar opción de pedido programado | Parcial | Opción existe pero es difícil de encontrar - no está evidente en la interfaz principal |
| 2 | Revisar formulario de entrega | Exitoso | Campo de fecha y hora se encuentra fácil una vez en el formulario |
| 3 | Seleccionar opciones de pago | Exitoso | Opciones de pago (contraentrega/transferencia) visualización clara |
| 4 | Completar configuración de fecha/hora | Exitoso | Una vez ubicado, el selector de fecha y hora es intuitivo y funcional |
 
**Tiempo Total:** 2 minutos 15 segundos (Excede levemente la meta por ubicación difícil de la opción)
 
**Preguntas posteriores:**
- ¿Le resultó clara la diferencia entre las opciones?
  - **Respuesta:** Una vez encontrada la opción, la interfaz es clara. Sin embargo, la funcionalidad de pedido programado no es evidente en la primera navegación - requiere búsqueda activa.
**Criterios de Validación:**
 
| Criterio | Meta | Resultado | Estado |
|----------|------|-----------|--------|
| Seleccionar correctamente opción programada | 4 de 5 | 1 de 1 | Cumple |
| 0 errores críticos | 4 de 5 | 0 | Cumple |
| Tiempo < 1 minuto | 4 de 5 | 2:15 | Parcial (excede por discoverability) |
| Interfaz clara una vez ubicada | 4 de 5 | 1 de 1 | Cumple |
 
---
 
### Hipótesis #4: Navegación clara y accesibilidad
 
**Planteamiento:**  
Si la estructura de navegación es clara y accesible, los usuarios encontrarán fácilmente las secciones principales sin confusión.
 
**Tarea #4:** Encontrar la sección "Sobre nosotros", "Contacto" y "Términos y Condiciones"
 
**Ejecución de la Tarea:**
 
| Paso | Acción | Resultado | Notas |
|------|--------|-----------|-------|
| 1 | Buscar menú de navegación principal | Parcial | Menú limitado en header (Inicio, Iniciar sesión, Registrarse) |
| 2 | Desplazarse al pie de página (footer) | Exitoso | Footer SI existe con información de contacto y empresa |
| 3 | Acceder a sección "Contacto" | Exitoso | Información visible: Dirección (El Retiro, Antioquia), Teléfono (+57 300 123 4567) sin embargo el numero de contacto es erróneo , Horarios (Lun-Sáb: 9:00 AM - 8:00 PM, Dom: 8:00 AM - 8:00 PM) |
| 4 | Acceder a sección "Sobre nosotros" | Parcial | Información disponible en footer ("Sabor tradicional colombiano desde 1972...") pero no es una página dedicada - contenido integrado en footer |
| 5 | Buscar "Términos y Condiciones" | No encontrado | Footer NO incluye link a Términos y Condiciones |
| 6 | Buscar "Política de Privacidad" | No encontrado | Footer NO incluye link a Política de Privacidad |
 
**Tiempo Total:** 1 minuto 30 segundos
 
**Preguntas posteriores:**
- ¿Encontró fácilmente la información?
  - **Respuesta:** Parcialmente. El footer existe y contiene contacto e información básica de la empresa, pero es necesario desplazarse hacia abajo. Faltan secciones legales importantes como Términos y Condiciones y Política de Privacidad.
**Criterios de Validación:**
 
| Criterio | Meta | Resultado | Estado |
|----------|------|-----------|--------|
| Encontrar sección "Contacto" | 4 de 5 | 1 de 1 | Cumple |
| Encontrar sección "Sobre nosotros" | 4 de 5 | 1 de 1 (parcial) | Parcial (no es página dedicada) |
| Encontrar "Términos y Condiciones" | 4 de 5 | 0 de 1 | No Cumple |
| Información legal completa | 4 de 5 | Incompleta | No Cumple |
 
---
 
### Hipótesis #5: Respuesta del sistema y confirmación visual
 
**Planteamiento:**  
Si el sistema proporciona confirmación visual clara de cada acción, los usuarios tendrán mayor seguridad en sus transacciones.
 
**Tarea #5:** Completar un pedido y verificar confirmación
 
**Ejecución de la Tarea:**
 
| Paso | Acción | Resultado | Notas |
|------|--------|-----------|-------|
| 1 | Rellenar formulario de entrega | Exitoso | Campos claros: nombre, dirección, teléfono |
| 2 | Proceder a pago | Visible | Botón "Confirmar pedido" muy visible |
| 3 | Buscar confirmación de pedido | Parcial | Se redirige a una página, pero confirmación visual podría ser más clara |
| 4 | Verificar número de pedido | No claro | No hay número de orden ni referencia clara del pedido |
 
**Preguntas posteriores:**
- ¿Tuvo seguridad de que su pedido se procesó?
  - **Respuesta:** Relativamente, pero hubiera preferido un número de confirmación explícito.
**Criterios de Validación:**
 
| Criterio | Meta | Resultado | Estado |
|----------|------|-----------|--------|
| Confirmación clara | 4 de 5 | 1 de 1 | Cumple |
 
---
 
## 5. Hallazgos Críticos Identificados
 
### Problema #1: Gestión de Cantidades (CRITICO)
 
**Descripción:**  
Los usuarios no pueden especificar la cantidad de productos directamente desde el catálogo. Deben agregar el producto y luego ir al carrito para modificar la cantidad. Esto genera múltiples entradas de la misma empanada en el carrito.
 
**Evidencia:**
- Como mencionó el usurario: "no me dejaba ponerle como más de una opción sino que me tocaba dar agregar varias veces"
- Cuando el usuario desea 4 empanadas, debe hacer clic en "Agregar" 4 veces
**Impacto:**
- Alto impacto en eficiencia - Aumenta el tiempo de compra
- Alto impacto en experiencia - Inconsistente con estándares de e-commerce (Rappi, Domino's, etc.)
- Confusión visual - El carrito se llena de ítems redundantes
**Recomendación:**
```
SOLUCION: Agregar selector de cantidad ANTES de agregar al carrito
- Colocar spinner/input de cantidad en la tarjeta del producto
- O mostrar modal con opción de cantidad antes de agregar
- Ejemplo: Rappi y Domino's lo hacen así
```
 
---
 
### Problema #2: Autenticación Obligatoria antes de Explorar Catálogo (CRITICO)
 
**Descripción:**  
El usuario no puede explorar el catálogo sin antes iniciar sesión. Además, el botón de "Registrarse" no es visible en la pantalla principal y debe buscarse en el menú lateral.
 
**Evidencia:**
- Tiempo adicional de 3 minutos solo para autenticación
- Usuario debe hacer clic en barra lateral para encontrar "Registrarse"
- Flujo no intuitivo comparado con competidores
**Impacto:**
- Alto impacto en experiencia inicial 
- Alto impacto en conversion - Usuarios potenciales pueden abandonar sin explorar
- Inconsistencia con estándares - Rappi y Domino's permiten explorar sin login
**Recomendación:**
```
SOLUCION: 
- Requerir autenticación solo al proceder al checkout
- Hacer botón "Registrarse" visible en header (junto a "Iniciar sesión")
- O permitir compra como invitado
```
 
---
 
### Problema #3: Falta de Funcionalidades Legales en Footer (MODERADO)
 
**Descripción:**  
El footer existe y contiene información de contacto, pero faltan secciones legales obligatorias como Términos y Condiciones y Política de Privacidad.
 
**Impacto:**
- Impacto legal - Requisito para e-commerce en Colombia
- Impacto en confianza - Los usuarios esperan esta información
**Recomendación:**
```
SOLUCION: Implementar footer completo con:
- Contacto / Teléfono / Email (YA EXISTE)
- Términos y Condiciones (FALTA)
- Política de Privacidad (FALTA)
- Horarios de operación (YA EXISTE)
- Métodos de pago aceptados (FALTA)
```
 
---
 
### Problema #4: Confirmación de Pedido Poco Clara (MENOR)
 
**Descripción:**  
No hay número de referencia de pedido claro ni confirmación visual prominente.
 
**Impacto:**
- Impacto en confianza - El usuario no tiene certeza del pedido
- Impacto en soporte - No hay número para seguimiento
**Recomendación:**
```
SOLUCION: Mejorar pantalla de confirmación con:
- Número de pedido prominente
- Resumen del pedido
- Tiempo estimado de entrega
- Botón para rastrear pedido
- Opción para contactar soporte
```
 
---
 
### Problema #5: Discoverability de Pedidos Programados (MODERADO)
 
**Descripción:**  
La funcionalidad de pedidos programados existe, pero no es evidente y tarda tiempo en encontrarse.
 
**Impacto:**
- Impacto en usabilidad - Feature existe pero es "invisible"
- Impacto en tiempo - +1 minuto extra para encontrarlo
**Recomendación:**
```
SOLUCION: Mejorar visibilidad de pedidos programados
- Agregar toggle/radio button visible en formulario de entrega
- Usar etiquetas claras: "Entrega Inmediata" vs "Programar para después"
- Colocar en posición destacada en el flujo de compra
```
 
---
 
## 6. Validación de Hipótesis - Resumen
 
| # | Hipótesis | Cumple | Observaciones |
|---|-----------|--------|---------------|
| 1 | Flujo de compra eficiente | Parcial | Excede tiempo debido a autenticación; problema con cantidades |
| 2 | Gestión del carrito | Sí | Una vez en carrito, funciona bien |
| 3 | Claridad pedido inmediato/programado | Cumple | Funcionalidad implementada pero falta que sea mas intuitivo |
| 4 | Navegación clara | Parcial | Falta info legal en footer; footer existe pero incompleto |
| 5 | Respuesta del sistema | Parcial | Funciona pero confirmación podría ser más clara |
 
---
 
## 7. Cuestionario SUS (System Usability Scale)
 
Evaluación en escala 1-5 (1 = Totalmente en desacuerdo, 5 = Totalmente de acuerdo):
 
| # | Pregunta | Respuesta | Notas |
|---|----------|-----------|-------|
| 1 | Me gustaría usar esta aplicación con frecuencia. | 3/5 | Usable pero necesita mejoras |
| 2 | Encontré la aplicación innecesariamente compleja. | 2/5 | Interfaz simple, pero flujos incompletos |
| 3 | Consideré que la aplicación era fácil de usar. | 3/5 | Parcialmente, hay confusiones en cantidades |
| 4 | Necesité ayuda de alguien para usar la aplicación. | 2/5 | No fue necesaria ayuda explícita |
| 5 | Las funciones de la aplicación estaban bien integradas. | 4/5 | Falto un poco de claridad o seguridad en la parte de pagos |
| 6 | Me pareció que la aplicación tenía demasiada inconsistencia. | 4/5 | Algunos flujos son claros, otros no |
| 7 | Aprendí a usar la aplicación rápidamente. | 4/5 | Interfaz intuitiva en aspectos básicos |
| 8 | Encontré la aplicación engorrosa de usar. | 2/5 | No engorrosa, pero ineficiente en cantidades |
| 9 | Me sentí seguro usando la aplicación. | 4/5 | Relativo, confirmación podría ser mejor |
| 10 | Necesité aprender muchas cosas nuevas antes de poder usar la aplicación. | 1/5 | Muy intuitiva para usuarios de delivery |
 
**Cálculo SUS:**
- Puntuación: **62.5/100** (por debajo del umbral de 68%)
- **Interpretación:** Aplicación "Aceptable" pero con área de mejora significativa
---
 
## 8. Métricas de Desempeño Observadas
 
### Medidas de Eficacia
| Métrica | Resultado | Meta | Estado |
|---------|-----------|------|--------|
| Tasa de éxito (Tarea 1 - Compra) | 100% (1/1) | 80% | Cumple |
| Tarea 2 (Modificar carrito) completada | 100% (1/1) | 100% | Cumple |
| Tarea 3 (Pedido programado) completada | 100% (1/1) | 80% | Cumple |
| Tarea 4 (Navegación) completada | 75% (3/4 secciones) | 80% | Parcial |
| Errores críticos totales | 2 | < 2 | Limite |
| Autenticación requerida antes de catalogo | Bloqueante | Permitir exploración | Crítico |
 
### Medidas de Eficiencia
| Métrica | Resultado | Meta | Estado |
|---------|-----------|------|--------|
| Tiempo Tarea 1 (Compra completa) | 8:23 minutos | < 5 min | No Cumple |
| Tiempo Tarea 2 (Modificar carrito) | 0:38 segundos | < 1 min | Cumple |
| Tiempo Tarea 3 (Pedido programado) | 2:15 minutos | < 1 min | Parcial |
| Tiempo Tarea 4 (Navegación) | 1:30 minutos | < 2 min | Cumple |
| Clics promedio por tarea | 16 clics | < 12 | No Cumple |
| Pasos adicionales por falta de cantidad selector | 4 pasos extra | 0 | Crítico |
 
### Medidas de Satisfacción
| Métrica | Resultado | Meta | Estado |
|---------|-----------|------|--------|
| Puntaje SUS | 62.5/100 | >= 68% | No Cumple |
| Probabilidad de reuso | Media-Baja | Alta | Parcial |
| Confianza en proceso de compra | Media | Alta | Parcial |
| Claridad de funcionalidades | Media | Alta | Parcial |
| Comparación con Rappi/Domino's | Desfavorable | Equiparable | No Cumple |
 
### Problemas Identificados que Afectan Métricas
| Problema | Impacto en Métrica | Severidad |
|----------|-------------------|-----------|
| Registro obligatorio no visible | +3:00 min en Tarea 1 | Crítico |
| Sin selector de cantidad en catálogo | +4 clics, +0:30 min por producto | Crítico |
| Descubrimiento de pedido programado difícil | +1:15 min en Tarea 3 | Alto |
| Footer incompleto (sin términos) | +0:30 min en Tarea 4 | Moderado |
| Confirmación de pedido poco clara | Inseguridad usuario | Moderado |
 
### Resumen de Impacto en Puntuación SUS Original vs Actual
| Aspecto | Original | Actual | Cambio |
|--------|----------|--------|--------|
| Facilidad de uso | 3/5 | 2.5/5 | -0.5 (barrera autenticación) |
| Integridad de funciones | 2/5 | 2.5/5 | +0.5 (pedidos programados existen) |
| Claridad navegación | 2/5 | 3/5 | +1 (footer sí existe) |
| Confianza seguridad | 3/5 | 2.5/5 | -0.5 (sin términos legales claros) |
| Puntaje SUS Final | 57.5/100 | 62.5/100 | +5 puntos |
 
---
 
## 9. Comparativa con Plataformas Estándar
 
**Usuario reportó:** "Cómo realizo a través de aplicaciones como Rappi o DiDi Food o directamente en la página del restaurante... Domino's o Papa John's"
 
### Características Esperadas vs. Encontradas
 
| Característica | Rappi/DiDi | Domino's | Empanadas Caucanas | Brecha |
|---|---|---|---|---|
| Exploración sin autenticación | Si | Si | si |Mínima |
| Selector de cantidad en catálogo | Si | Si | No | Crítica |
| Pedidos programados | Si | Si | Si (difícil de encontrar) | Moderada |
| Rastreo de pedido | Si | Si | Limitado | Moderada |
| Número de confirmación | Si | Si | Poco claro | Moderada |
| Footer con info legal | Si | Si | Parcial (sin términos) | Importante |
| Múltiples métodos de pago | Si | Si | Parcial | Moderada |
 
---
 
## 10. Recomendaciones Prácticas - Orden de Prioridad
 
### SPRINT INMEDIATO (Semana 1-2)
 
#### 1. **Permitir exploración sin autenticación**
```
Ubicación: Flujo de entrada (antes del catálogo)
Componente: Permitir "Continuar como invitado" o mostrar catálogo sin login
Usuarios afectados: Todos los clientes potenciales
Impacto: ALTO
Esfuerzo: BAJO-MEDIO (2-3 puntos)
 
Opciones:
1. Opción "Continuar como invitado" visible en header
2. Hacer botón "Registrarse" visible en header junto a "Iniciar sesión"
 
Beneficio: Reduce tiempo de Tarea 1 de 8:23 a <5 minutos
```
 
#### 2. **Implementar Selector de Cantidad en Catálogo**
```
Ubicación: Tarjeta de producto en el catálogo
Componente: Input con +/- o spinner numérico
Usuarios afectados: Todos los clientes
Impacto: ALTO
Esfuerzo: BAJO-MEDIO (2-3 puntos)
Beneficio: Reduce pasos adicionales y evita ítems duplicados
```
 
#### 3. **Mejorar Discoverability de Pedidos Programados**
```
Ubicación: Formulario de entrega (paso 4 del flujo)
Componente: Radio button visible (Inmediato / Programado) + Selector de fecha/hora
Usuarios afectados: Clientes que planifican compras
Impacto: ALTO
Esfuerzo: BAJO-MEDIO (3-4 puntos)
Beneficio: Reduce tiempo de Tarea 3 de 2:15 a <1 minuto
```
 
#### 4. **Mejorar Confirmación de Pedido**
```
Ubicación: Pantalla post-compra
Cambios:
- Número de pedido en tamaño grande (ej: PEDIDO #12345)
- Resumen visual del pedido
- Tiempo estimado
- Botón de rastreo
- Número de contacto para soporte
 
Impacto: MEDIO
Esfuerzo: BAJO (1-2 puntos)
```
 
---
 
### SPRINT 2 (Semana 3-4)
 
#### 5. **Implementar Información Legal en Footer**
```
Contenido mínimo requerido:
- Contacto: Teléfono + Email (YA EXISTE)
- Términos y Condiciones (FALTA) - LINK
- Política de Privacidad (FALTA) - LINK
- Horarios de operación (YA EXISTE)
- Métodos de pago aceptados (FALTA)
- Redes sociales
 
Impacto: MEDIO
Esfuerzo: BAJO (2-3 puntos)
```
 
#### 6. **Agregar Página "Sobre Nosotros" Dedicada**
```
Ubicación: Nueva página (/nosotros) con link en footer
Contenido:
- Historia de la empresa (expandir de footer)
- Valores
- Ubicaciones
- Testimonios
- Galería de fotos
 
Impacto: BAJO-MEDIO
Esfuerzo: BAJO-MEDIO (3-5 puntos)
```
 
---
 
### SPRINT 3+ (Futuro)
 
#### 7. **Sistema de Rastreo en Tiempo Real**
```
Mostrar estado del pedido:
- Confirmado
- Preparando
- Listo para entrega
- En camino
- Entregado
 
Impacto: MEDIO-ALTO
Esfuerzo: ALTO (8-13 puntos)
```
 
#### 8. **Panel de Cliente - Historial de Pedidos**
```
Funcionalidades:
- Ver pedidos anteriores
- Reordenar con un clic
- Calificar experiencia
- Guardar direcciones favoritas
 
Impacto: MEDIO
Esfuerzo: MEDIO (5-8 puntos)
```
 
---
 
## 11. Checklist de Implementación Recomendada
 
- [ ] **Selector de cantidad en catálogo** (P0)
- [ ] **Mejorar discoverability de pedidos programados** (P0)
- [ ] **Mejorar confirmación y número de pedido** (P1)
- [ ] **Implementar información legal en footer** (P1)
- [ ] **Agregar página "Sobre nosotros"** (P2)
- [ ] **Sistema de rastreo de pedidos** (P2)
- [ ] **Historial de pedidos del usuario** (P2)
- [ ] **Validar con más usuarios** (Continuo)
---
 
## 12. Conclusiones
 
### Fortalezas de la Aplicación
1. Interfaz visual limpia e intuitiva
2. Proceso de compra básico es relativamente rápido (sin barreras de auth)
3. Catálogo de productos claro y bien presentado
4. Fácil acceso a funciones principales (una vez autenticado)
5. Responsive y funciona en navegador
6. Funcionalidades base existen (pedidos programados, modificar carrito)
7. Footer con información de contacto presente
### Debilidades Identificadas
1. **Autenticación obligatoria antes de explorar** - Barrera innecesaria y no estándar
2. **Gestión de cantidades deficiente** - Requiere mejora urgente
3. **Botón de registro no visible** - Crea fricción en flujo de signup
4. **Discoverability de funciones** - Pedidos programados existen pero no son evidentes
5. **Información legal incompleta** - Sin términos, privacidad en footer
6. **Confirmación poco clara** - Sin número de referencia explícito
7. **Comparación desfavorable** - Vs. Rappi, Domino's, DiDi Food en puntos críticos
### Oportunidades de Mejora Inmediata
1. Permitir exploración sin login (mayor impacto)
2. Agregar selector de cantidad en catálogo
3. Hacer botón "Registrarse" visible en header
4. Agregar toggle de pedido programado en formulario de entrega
5. Incluir número de pedido en confirmación
### Recomendación Final
 
**ESTADO ACTUAL:** La aplicación es funcional pero incompleta
 
**PUNTAJE SUS:** 62.5/100 (Por debajo del umbral de 68%)
 
**ACCIÓN REQUERIDA:**
- Implementar cambios críticos ANTES de lanzamiento masivo
- Priorizar autenticación (permite exploración sin login) - Mayor impacto
- Implementar selector de cantidad (problema más reportado)
- Realizar pruebas adicionales con al menos 4-5 usuarios más
- Validar cambios en nuevo ciclo de pruebas

 
**PRIORIDAD RECOMENDADA:**
1. Autenticación (Mayor impacto en conversion y experiencia)
2. Selector de cantidad (Problema más reportado por usuarios)
3. Visibilidad de registro (Fricción en signup)
4. Discoverability de pedidos programados
---
 
## 13. Datos del Evaluador
 
<img width="250" alt="179430e3-a870-4a9c-9496-d3dd1eecd9b5" src="https://github.com/user-attachments/assets/31eba958-66d1-409f-bdab-f7a82752ec06" />


| Campo | Valor |
|-------|-------|
| Fecha de Evaluación | Mayo 15, 2026 |
| Ubicación | Medellín, Antioquia |
| Experiencia en E-commerce | Alta (Rappi, DiDi, Domino's) |
| Frecuencia de Compra | Semanal |
| Tiempo Total de Prueba | 45 minutos |
| Dispositivo | Computador |
| Navegador | Chrome |
| Conexión | Banda ancha |
 
---
 
## Anexos
 
### A. Pantallas Evaluadas
1. Página principal / Catálogo
2. Ficha del producto
3. Carrito de compras
4. Formulario de entrega
5. Confirmación de pedido
6. Footer
### B. Términos de Referencia
- **Eficacia:** Capacidad de completar la tarea sin errores críticos
- **Eficiencia:** Tiempo requerido para completar la tarea
- **Satisfacción:** Percepción general del usuario sobre la experiencia
- **SUS:** System Usability Scale (escala estándar de 0-100)
### C. Referencias
- Protocolo de Pruebas: Documento proporcionado
- Metodología: Basada en estándares ISO 9241-11
- Comparativa: Aplicaciones populares (Rappi, DiDi Food, Domino's)
---
 
# Manual de Usuario
El manual de usuario se encuentra [aquí](https://drive.google.com/file/d/1C9RrKYpppqpr6YXzIwYqFOCCVLNLVdIc/view?usp=sharing).

# Casos de Prueba diseñados y pruebas ejecutados
Para ver todos los casos de prueba del sprint, puede ir aquí: [Casos de prueba Sprint-03](CasosDePrueba3).

Funcionalidad (FR) | Tipo de Prueba | Justificacion
-- | -- | --|
FR 21.1: Pago contra entrega | Unitaria | Cambia estado a PAGO CONTRA ENTREGA sin requerir comprobante
FR 21.2: Pago online | Integración + E2E| Debe mostrar QR, cuenta bancaria y upload de comprobante
FR 21.3: Visualizar datos de pago | Integracion + E2E| QR, cuenta y llave deben mostrarse correctamente
FR 21.4: Subir comprobante valido | Unitaria | Debe almacenar archivo correctamente
FR 21.5: Subir archivo invalido | Unitaria | Debe rechazar formatos no permitidos
FR 21.6: Sin comprobante | Unitaria | No permite confirmar pago online sin evidencia
FR 21.7: Error de conexion | Integración + E2E| No debe perder el estado del pedido
FR 21.8: Aprobacion sin revision | Unitaria | Debe obligar a ver comprobante antes de aprobar

# Despliegue de la aplicación

Despliegue aplicación frontend: https://empanadas-caucanas-express-gg4vvxefx-nruizus-projects.vercel.app/
Despliegue aplicación backend: https://empanadascaucanasexpress-production.up.railway.app/admin/auth/user/

### Arquitectura de Despliegue

La aplicación fue desplegada utilizando una arquitectura desacoplada, separando frontend y backend en diferentes plataformas cloud para facilitar el despliegue y la administración del sistema.

La distribución final quedó estructurada de la siguiente manera:

- Frontend desplegado en Vercel.
- Backend desplegado en Railway.
- Repositorio organizado como monorepo con separación entre frontend y backend.

---

## Despliegue del Backend

El backend desarrollado con Django y Django REST Framework fue desplegado en Railway utilizando contenedores Docker.

Durante el proceso se configuró el servicio para:

- Construir automáticamente la imagen del backend.
- Ejecutar las migraciones de base de datos al iniciar.
- Inicializar los datos base necesarios para el sistema.
- Crear automáticamente el usuario administrador.
- Exponer el servidor mediante una URL pública accesible desde internet.

También se configuraron las variables de entorno necesarias para el funcionamiento del sistema, incluyendo seguridad, hosts permitidos y credenciales administrativas.

Finalmente, se habilitó la comunicación entre frontend y backend mediante configuración de CORS y CSRF para permitir solicitudes seguras desde el dominio de Vercel.

---

## Despliegue del Frontend

El frontend desarrollado con Next.js fue desplegado en Vercel.

El despliegue se configuró para:

- Detectar automáticamente cambios realizados en el repositorio.
- Compilar el proyecto en producción.
- Generar una versión optimizada de la aplicación.
- Publicar automáticamente los cambios después de cada actualización.

Además, se configuraron variables de entorno para conectar el frontend con la API desplegada en Railway.

---

## Flujo de Despliegue

### Backend

1. Se realiza push de cambios al repositorio.
2. Railway detecta automáticamente los cambios.
3. Railway construye nuevamente el contenedor.
4. El backend ejecuta inicialización y migraciones.
5. El servicio queda disponible mediante una URL pública.

---

### Frontend

1. Se realiza push de cambios al repositorio.
2. Vercel detecta automáticamente la actualización.
3. Se ejecuta el proceso de compilación del frontend.
4. Vercel publica automáticamente la nueva versión en producción.

---

## Resultado Final

El sistema quedó desplegado exitosamente con:

- Frontend accesible públicamente desde Vercel.
- Backend funcionando en Railway.
- Comunicación funcional entre frontend y backend mediante API REST.
- Sistema de autenticación operativo.
- Gestión de pedidos y administración funcionando correctamente.
- Infraestructura preparada para futuras mejoras y escalabilidad.







