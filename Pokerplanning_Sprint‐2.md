# Poker Planning - Sprint 2

## Objetivo
El objetivo de la sesión de Poker Planning fue estimar el esfuerzo de las historias de usuario para el sprint 2. De esta forma en el equipo nos ayudo a estimar de mejor forma el esfuerzo y el tiempo para completar cada tarea, y para la asignación de las mismas. 

## Detalles de la Sesión
- **Fecha**: 08-04-2026
- **Equipo:**
  - Alejandro Hinestroza
  - Nicolás Ruíz
  - Maria Clara Medina 
- **Herramienta utilizada**: [Backlog del proyecto](https://github.com/users/nruizu/projects/2/views/1)

## Resumen de Estimaciones
Los siguientes requisitos basados en las historias de usuario son los que se trabajarán durante todo el sprint

| Historia de Usuario               | Estimación Inicial (Puntos) | Estimación Final (Puntos) | Discusión/Revisión                          |
|-----------------------------------|-----------------------------|---------------------------|---------------------------------------------|
| HU 8: Visualizar pedidos realizados   | 3                           | 3                         | Creemos que es una historia de usuario de baja complejidad, pues, es simplemente mostrar todos los productos del catálogo|
| HU 20: Registro del historial de pedidos   | 5                           | 7                         | Tenemos duda principalmente con la integración de una pasarela de pagos, y el cómo vamos a simular ese pago teniendo en cuenta que se espera que el E-Commerce salga a producción |
| HU 3: Realizar pedido a domicilio | 4                           | 3                         | Integración sencilla con vista calendario en la página y todos los pedidos que han sido programados o con brokers de mensajería como RabbitMQ|
| HU 12: Gestionar horarios de atención y disponibilidad   | 4                           | 5                         | Es muy parecido a la HU #4 solo que para este tenemos ya manejamos una vista calendario no solo del día, sino hasta de un mes entero, por lo que creemos tenemos que manejar una comunicación asíncrona y ponerlo "pendientes" solo cuando se acerque la fecha o el día de recogida del pedido |
| RF-23: Integración manual de marca front    | 2                           | 1                         | Implementación muy sencilla desde el backend y un script que haga la suma de todos los precios de un pedido       |
| HU 7: Recibir confirmación del pedido  | 5                           | 6                         | Tenemos dudas de cómo vamos a guardar el historial en la base de datos, pues aún no sabemos si vamos a utilizar una relacional o no-relacional, y cómo luciría la tabla de pedidos dentro de la misma  |
|HU 17: Consultar reportes de pedidos | 3                           | 5                         | Nos surge la misma duda que en la HU #8, y es qué motor y qué tipo de bases de datos vamos a usar a lo largo del proyecto, y la integración misma dentro del sistema E-Commerce |
|HU 18: Visualizar historial de ventas | 3                           | 5                         | Nos surge la misma duda que en la HU #8, y es qué motor y qué tipo de bases de datos vamos a usar a lo largo del proyecto, y la integración misma dentro del sistema E-Commerce |
|HU 19: Integración con servicio de mapas | 3                           | 5                         | Nos surge la misma duda que en la HU #8, y es qué motor y qué tipo de bases de datos vamos a usar a lo largo del proyecto, y la integración misma dentro del sistema E-Commerce |



## Reflexiones
Durante la sesión se discutió que algunas historias de usuario no estaban definidas claramente, sobre todo aquellas que tenían algo que ver con el tema de la gestión de los datos, pues desconocemos los sistemas de información de la empresa (Empanadas Caucanas Express). Sin embargo, vimos que la mayoría de las HUs van alineadas con lo que el product owner nos expresó sobre funcionalidades de la página. 

## Acciones a Tomar
- Revisar las historias de usuario 8 y 10 para aclarar el manejo de la información del sistema (Bases de datos) y aclarar con el product owner qué tipo de datos quieren que se manejen al interior del sistema.
- Aclarar con el product owner que no contamos con los recursos como para llevar una pasarela de pagos (Ej. PSE) a producción, a menos que esté interesado en adquirirla, y que por el momento y por lo que corre del proyecto todas serán pruebas simuladas en entornos controlados.
- Aclarar mejor los criterios de aceptación para la HU #5, pues no se tiene suficiente claridad cuando se habla de *"validar fechas permitidas"*, cómo se haría esto? Qué tarea se debe cumplir para lograrlo?.