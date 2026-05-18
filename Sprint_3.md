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

# Manual de Usuario
El manual de usuario se encuentra [aquí](https://drive.google.com/file/d/1C9RrKYpppqpr6YXzIwYqFOCCVLNLVdIc/view?usp=sharing).

# Despliegue de la Aplicación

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









