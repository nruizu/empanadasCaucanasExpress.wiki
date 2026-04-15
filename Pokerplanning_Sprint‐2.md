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
| HU 20: Registro del historial de pedidos   | 4                           | 2                         | Es una historia de usuario que solo requiere hacer una nueva tabla en la base de datos y cada que se ejecute un pedido se guarde, entonces creemos que no demanda mucho esfuerzo, y por ende su estimación es tan baja |
| HU 3: Realizar pedido a domicilio | 4                           | 6                         | Tenemos dudas sobre como vamos a recibir el pedido a domicilio, si por ejemplo vamos a hacer que el usuario lo pida a través de la web y que a la propietaria le llegué un WhatsApp o SMS de que se ha realizado un pedido a domicilio y monitoreé el pedido, o si por el contrario la notificación le llega tanto a repartidor como administradora. Pensamos que podríamos utilizar un broker de mensajería como twilio para los mensajes a WHatsApp y SMS|
| HU 12: Gestionar horarios de atención y disponibilidad   | 2                           | 1                         | Es solo poner una reestricción con base a los horarios de la sede y que no permita pedir domicilios durante ese tiempo |
| HU 7: Recibir confirmación del pedido  | 5                           | 4                         | Tenemos la misma duda que en el HU #3, pero creemos que la forma óptima es mandar una notificación a la administradora y que ella propiamente confirme el pedido a través de la web y que le llegué una notificación de confirmación al cliente  |
|HU 17: Consultar reportes de pedidos | 3                           | 3                         | Es desarrollar una vista sencilla de todos los pedidos realizados, añadiendo un filtro para que el usuario administrador pueda filtrar por fecha, orden y por ejemplo precio del pedido |
|HU 18: Visualizar historial de ventas | 3                           | 3                         | Creemos que es muy similar a la HU #17, pero su único distintivo sería que en esa vista se pueden registrar ventas y obtener métricas básicas, por ejemplo, lo más vendido ese mes o el total de productos vendidos |
|HU 19: Integración con servicio de mapas | 3                           | 4                         | La integración con un servicio como Leaflet es sencilla, pues solo necesitamos la API para consumirlo y un mini-sistema que calcule la ubicación actual del usuario y que con base en eso elabore una ruta para que el repartidor pueda seguir y entregar el pedido |
|HU 23: Integración manual de marca front | 2                           | 2                         | Ya tenemos el mockup y los colores que la administradora quiere que usemos muy representativos de la marca, entonces solo sería modificar la hora de estilos de la página para modificar colores y si se quiere la fuente de la letra, pero conservando las cards y todo lo que actualmente está |
|HU 8: Visualizar pedidos realizados | 5                           | 8                         | ES implementar una vista administrador con todos los pedidos que se han realizados, donde se muestre a modo de kanban con aquellos que son para recoger en fecha futura, recogida el mismo día y propiamente a domicilio, cada uno con su pipeline de estados y conexión para notificaciones de recibido y "Esta listo para recoger"|



## Reflexiones
Durante la sesión vimos que habían historias de usuarios que se parecían mucho, por ejemplo la HU 18 y 17, pero que en términos generales vamos alineados con el product owner quiere. También pensamos que una integración con un servicio de mapas podría ser sobre ingeniería y que quizás no era crítico su desarrollo para el MVP, sin embargo, decidimos que se desarrollaría y se le mostraría un adelanto inicial en una sesión a la product owner y que en caso de que le gustara y creyera que le aporta al negocio, se dejaría para su full integración y desarrollo en el próximo sprint. Adicionalmente, hablamos de la integración de un broker de mensajería como twilio y sus costos asociados. Debemos conversar en la próxima sesión con la product owner si está dispuesta a asumir esos costos.