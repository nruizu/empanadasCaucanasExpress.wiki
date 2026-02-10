# Sección 1: Generalidades del proyecto

## 1.1 Descripción del problema y la solución software

#### Problema
Empanadas Caucanas Express cede  El Retiro, es un negocio dedicado a la venta de productos de comida, ubicado en el municipio de El Retiro, Antioquia. Actualmente, la empresa realiza sus ventas principalmente de manera presencial en su punto físico, representando aproximadamente el 90% de sus ingresos, mientras que los pedidos a domicilio se gestionan de forma manual a través de un número de WhatsApp.

El negocio no cuenta con una página adecuada para la venta y promoción de sus productos, ni con un uso estratégico de sus redes sociales, limitándose a una cuenta de Instagram que no se utiliza de manera efectiva para atraer, informar o fidelizar clientes. Lo que dificulta la comunicación cercana con clientes potenciales y reduce las oportunidades de crecimiento de la marca.

El proceso actual de pedidos a domicilio presenta múltiples inconvenientes, tales como errores en los pedidos, demoras en la entrega y confusión en la comunicación entre el cliente, el personal que recibe el pedido y la cocina. Estos problemas se deben principalmente a la falta de un sistema centralizado para la gestión de pedidos, lo que genera fricción en el flujo de información y afecta negativamente la experiencia del cliente. Adicionalmente, la empresa no cuenta con un sistema o mecanismo que permitan a los clientes realizar pedidos programados, ya sea para recoger en una hora específica o para encargar productos en una fecha determinada, lo que podría potencialmente aumentar sus ventas no presenciales.

#### Solución
Como solución a las problemáticas identificadas, se propone el desarrollo de una plataforma e-commerce para Empanadas Caucanas Express El Retiro, la cual permita centralizar y automatizar los procesos de venta, mejorar la experiencia del cliente y fortalecer la presencia digital de la marca.

La plataforma funcionará como un canal digital unificado donde los clientes podrán visualizar el catálogo de productos, conocer sus descripciones, precios y disponibilidad, y realizar pedidos de manera rápida y sencilla, reduciendo la fricción existente en el proceso actual basado en WhatsApp. 

El sistema permitirá gestionar pedidos a domicilio, así como pedidos programados, ofreciendo al cliente la opción de solicitar un pedido para recoger de manera presencial a una hora específica y, además de eso, realizar encargos para una fecha determinada. Adicionalmente, la plataforma contará con secciones informativas y promocionales, tales como:
* Página de inicio con información destacada de la marca
* Sección “Productos” para la promoción visual del menú.
* Información de ubicación y contacto.
* Enlaces directos a redes sociales como Instagram, permitiendo que los clientes puedan estar enterados de los movimientos de la marca en otros canales

Con la implementación de este e-commerce, Empanadas Caucanas Express El Retiro podrá potencialmente incrementar sus ventas a domicilio, mejorar la comunicación con sus clientes, reducir errores operativos en los pedidos a domicilios y mejorar su presencia digital como marca. 

## 1.2 Personas y roles del proyecto

| Integrante del equipo | Rol                                             | Correo                  | Foto |
| --------------------- | ----------------------------------------------- | ----------------------- | ---- |
| Nicolás Ruíz          | Arquitecto software, desarrollador (full stack) | nruizu@eafit.edu.co     |[Foto](https://drive.google.com/file/d/1jzzjSxCsQRrRMGlAyjmXX9LARizRfXXq/view?usp=sharing)      |
| María Clara Medina    | Diseñadora UI/UX, desarrollador (full stack)    | mcmedinag@eafit.edu.co  |[Foto](https://drive.google.com/file/d/1dDVU4dwUXM1iSRHsrbD456tz71pSmffz/view?usp=sharing)      |
| Alejandro HInestroza  | Scrum master, desarrollador (full stack)        | ahinestrog@eafit.edu.co |[Foto](https://drive.google.com/file/d/1Qrj0Zsr3uYWSjA9fpDEfcbI9-wJ8UV6W/view?usp=sharing)      |

## 1.3 Público objetivo y contexto

#### [Diagrama de Contexto](https://miro.com/app/board/uXjVGDqk0QU=/?share_link_id=271829312394)

#### Usuarios:

**Usuarios finales (clientes):** Personas que desean comprar productos de Empanadas Caucanas Express de manera rápida y sencilla desde su teléfono móvil o computador. Estos usuarios utilizan el sistema para consultar el catálogo de productos, realizar pedidos a domicilio o programar pedidos para recoger en la sede ubicada en El Retiro, Antioquia.

**Usuarios administrativos:** La propietaria del negocio y el personal autorizado, quienes interactúan con el sistema para la gestión operativa. Sus funciones incluyen la administración de pedidos, actualización del estado de las compras, comunicación con los clientes y el control básico de la información del sistema.

**Usuarios de supervisión o toma de decisiones:** La propietaria de la sede, quien utiliza la información generada por el sistema, como registros de pedidos y ventas, para apoyar la toma de decisiones relacionadas con la organización del negocio, mejora del servicio y estrategias de atención al cliente.

**Usuarios de reparto (repartidor):** Persona/s encargadas de realizar la entrega de los pedidos a domicilio. Estos usuarios acceden al sistema principalmente desde dispositivos móviles para consultar los pedidos asignados, visualizar direcciones de entrega y confirmar la entrega de los pedidos.


#### Sistemas software que interactúan con el sistema

**Sistema de pago electrónico (externo):** Plataforma externa para el procesamiento de pagos en línea (por ejemplo, pasarela de pagos).

**Redes sociales (Instagram, WhatsApp):** Plataformas externas utilizadas para la promoción de productos y comunicación más cercana para los clientes.

**Servicio de mapas:** Sistema externo que facilita al usuario identificar donde se ubica el punto físico y que pueda calcular la distancia del usuario del mismo, y con base eso que le de una estimación de cuanto más o menos se podría demorar el pedido.

#### Sistemas hardware que interactúan con el sistema

**Dispositivos móviles:** Celulares inteligentes y tablets.

**Computadores:** De escritorio y portátiles.

**Servidor web:** Infraestructura donde se encuentra desplegado el sistema e-commerce. 

## 1.4 Descripción del proceso de interacción

#### 1) Interacción del usuario final (cliente)

1. El cliente accede al sistema de e-commerce desde un dispositivo móvil o computador.
2. El sistema muestra la página de inicio con información general del negocio.
3. El cliente consulta el catálogo de productos disponibles.
4. Selecciona los productos deseados y los agrega al pedido.
5. El cliente elige el tipo de pedido:
	* Pedido a domicilio
	* Pedido para recoger en una hora específica
	* Pedido programado para una fecha determinada
6. Ingresa la información necesaria (dirección, hora, fecha, datos de contacto).
7. El sistema calcula el valor total del pedido.
8. El cliente confirma el pedido y realiza el pago (si aplica).
9. El sistema registra el pedido y envía la confirmación al cliente, junto con una estimación del tiempo de entrega o recogida.

#### 2) El sistema registra el pedido y envía la confirmación al cliente, junto con una estimación del tiempo de entrega o recogida.

1. El usuario administrativo accede al sistema mediante un perfil *administrador*.
2. El sistema muestra el panel de administración.
3. El usuario consulta los pedidos realizados por los clientes.
4. Administra el estado de los pedidos (recibido, en preparación, listo, entregado).
5. Gestiona el catálogo de productos (crear, editar o eliminar productos del catálogo).
6. El sistema actualiza la información y refleja los cambios en tiempo real.

#### 3) Interacción del usuario de supervisión o toma de decisiones

1. El usuario de supervision accede al sistema con permisos de *administrador*.
2. El sistema presenta información general del negocio.
3. El usuario revisa reportes de pedidos y ventas.
4. Analiza la información deseada del sistema.
5. Utiliza los datos obtenidos para apoyar la toma de decisiones relacionadas con la organización del negocio y atención al cliente

#### 4) Interacción del usuario de reparto (repartidor)

1. El repartidor accede al sistema desde un dispositivo móvil.
2. El sistema muestra los pedidos de domicilio asignados.
3. El repartidor consulta la información del pedido y la dirección de entrega.
4. Utiliza la información de ubicación para realizar el domicilio.
5. Una vez entregado el pedido, el repartidor confirma la entrega en el sistema.
6. Una vez entregado el pedido, el repartidor confirma la entrega en el sistema.

## 1.5 Glosario de términos

* **E-commerce:** Plataforma digital que permite la venta de productos a través de internet, facilitando la consulta de un catálogo, la realización de pedidos y la gestión de pagos y entregas.
* **Pedido:** Solicitud realizada por un cliente a través del sistema para adquirir uno o varios productos, indicando tipo de entrega, dirección, fecha y/o hora.
* **Pedido a domicilio:** Tipo de pedido en el cual los productos son entregados en la dirección indicada por el cliente.
* **Pedido para recoger:** Tipo de pedido que el cliente realiza para su recogida en el punto físico de venta a una hora específica.
* **Pedido programado:** Tipo de pedido que el cliente realiza para una fecha futura (días o semanas).
* **Catálogo de productos:** Listado digital de los productos ofrecidos por Empanadas Caucanas Express.
* **Usuario final (cliente):** Persona que accede al sistema para consultar productos y realizar pedidos.
* **Usuario administrativo:** Usuario autorizado encargado de gestionar el funcionamiento operativo del sistema, incluyendo pedidos, productos y comunicación con clientes.
* **Usuario de supervisión o toma de decisiones:** Usuario que consulta la información del sistema tales como la cantidad de pedidos y ventas con el objetivo de analizar el desarrollo del negocio y poder tomar decisiones de mejora de cara al mismo.
* **Repartidor:** Persona encargada de realizar la entrega de los pedidos a domicilio y de confirmar la entrega a través del sistema.
* **Sistema de pagos electrónicos:** Plataforma externa (pasarela de pagos) que procesa los pagos realizados por los clientes y confirma el estado de la transacción al sistema de e-commerce.
* **Estado del pedido:** Condición en la que se encuentra un pedido dentro del sistema (recibido, en preparación, listo, en entrega, entregado).
* **Tiempo estimado de entrega:** El tiempo aproximado que tardará el pedido en llegar al usuario.
* **Servicio de mapas:** Sistema externo (Ej. Google maps (API), Leaflet (API)) para mostrar la ubicación del negocio y apoyar la gestión de direcciones para las entregas a domicilios. 

# Sección 2: Determinación de necesidades

## 2.1 Requisitos funcionales

#### [Evidencias](https://drive.google.com/drive/u/2/folders/1-W8nISIKJ0xcuRqLgkJvqHOKJJPmbLYF)

Para la elicitación de requerimientos funcionales se utilizaron entrevistas con el Product Owner, observación del proceso actual de ventas y análisis de sistemas similares (análisis de la competencia). Las actividades se realizaron durante la fase de planeación del proyecto y establecimiento resultados esperados con el product owner, con la participación de la administradora de Empanadas Caucanas Express (product owner) y el equipo de desarrollo (Nicolás, Maria Clara, Alejandro). Como resultado, se identificaron los principales requerimientos del sistema, presentes en este backlog.

* RF-01: El sistema debe permitir al cliente visualizar el catálogo de productos.
* RF-02: El sistema debe permitir al cliente realizar pedidos a domicilio.
* RF-03: El sistema debe permitir al cliente realizar pedidos para recoger en una hora específica.
* RF-04: El sistema debe permitir al cliente realizar pedidos programados para una fecha futura.
* RF-05: El sistema debe permitir al cliente consultar el estado de su pedido.
* RF-06: El sistema debe permitir al cliente acceder a información de contacto y redes sociales del negocio.
* RF-07: El sistema debe permitir al usuario administrativo gestionar el catálogo de productos.
* RF-08: El sistema debe permitir al usuario administrativo visualizar los pedidos realizados.
* RF-09: El sistema debe permitir actualizar el estado de los pedidos.
* RF-10: El sistema debe permitir la comunicación con el cliente respecto a su pedido.
* RF-11: El sistema debe permitir consultar reportes de pedidos y ventas.
* RF-12: El sistema debe permitir visualizar información histórica del negocio.
* RF-13: El sistema debe permitir al repartidor consultar pedidos asignados.
* RF-14: El sistema debe permitir al repartidor confirmar la entrega del pedido.
* RF-15: El sistema debe permitir al cliente registrarse y autenticarse para almacenar sus datos personales y facilitar futuros pedidos.
* RF-16: El sistema debe permitir al cliente recibir una confirmación del pedido una vez este haya sido registrado correctamente.
* RF-17: El sistema debe permitir al usuario administrativo asignar pedidos a los repartidores disponibles.
* RF-18: El sistema debe permitir al usuario administrativo gestionar los horarios de atención y disponibilidad de pedidos.
* RF-19: El sistema debe permitir integrarse con un servicio de mapas para validar y mostrar direcciones de entrega.
* RF-20: El sistema debe permitir registrar y almacenar el historial de pedidos realizados.

## 2.2 Análisis de la competencia

| Criterios                                                     | **El Machetico**                                                                                                                                                        | **Frisby**                                                                                                                                                                                           | **Mr. Bono**                                                                                                       |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Costo**                                                     | Gratuita para el usuario final                                                                                                                                          | Gratuita para el usuario final                                                                                                                                                                       | Gratuita para el usuario final                                                                                     |
| **Funcionalidad**                                             | Página principalmente informativa. No permite realizar pedidos directamente; redirige a plataformas externas para domicilios. Y permite consultar el menú desde la web. | Permite realizar pedidos a domicilio directamente desde la web y aplicaciones móviles. Y permite consultar el menú desde la web. Adicionalmente, permite agendar pedidos para su posterior recogida. | Permite realizar pedidos en línea y consultar el menú desde la web.                                                |
| **UX**                                                        | Interfaz sencilla pero limitada en interacción y compras online.                                                                                                        | Experiencia de usuario muy completa, intuitiva, clara y orientada a pedidos online.                                                                                                                  | Experiencia simple y funcional. Pero con tiempos de carga en ocasiones lentos.                                     |
| **Tecnologías**                                               | Sitio web meramente informativo con enlaces externos a canales de comunicación y demás servicios.                                                                       | Plataforma web y móvil integrada con sistemas de pago y servicios de mapas para identificar puntos físicos.                                                                                          | Plataforma web con sistema básico de pedidos en línea y de mostrar información promocional o sobre la marca.       |
| **Modelo de negocios**                                        | Venta de productos físicos en tienda y apoyo en plataformas externas de domicilios como Didi Food o Rappi.                                                              | Venta de productos físicos en tienda y venta directa online con canal digital propio y sistema de domicilios propios.                                                                                | Venta de productos físicos en tienda y venta  directa de productos con pedidos en línea.                           |
| **Factor diferencial con la solución para Empanadas Caucanas Express** | La solución propuesta permite realizar pedidos directamente sin redirecciones externas a plataformas como Rappi o Didi Food.                                            | La solución propuesta está diseñada para un negocio local, con menor complejidad, pero adaptando las funcionalidades esenciales a el contexto de Empanadas Caucanas Express.                                  | La solución propuesta incorpora pedidos programados por hora o fecha, funcionalidad con la que no cuenta Mr. Bono. |

# Sección 3: User story mapping y backlog del producto

## 3.1 Story mapping

#### [User Story Mapping](https://miro.com/app/board/uXjVGDHZIhM=/?share_link_id=463323751816)

## 3.2 Backlog
Todas las historias de usuario se encuentran en el [Backlog](https://github.com/users/nruizu/projects/2) del proyecto. Las épicas también se encuentran consignadas en el backlog a través de *labels*, los cuales son:
* **Épica 1: Gestión de pedidos por parte del cliente**
* **Épica 2: Gestión administrativa del sistema**
* **Épica 3: Gestión de domicilios y reparto**
* **Épica 4: Supervisión y toma de decisiones**
* **Épica 5: Integraciones y soporte del sistema**

## 3.3 Sprint-1 Planning
Todas las historias de usuario que se planean desarrollar durante el sprint-1 se encuentran en el [Backlog](https://github.com/users/nruizu/projects/2) del proyecto bajo el label *Sprint-1*. Dentro de cada una se encuentran los elementos requeridos: Lista de tareas que se deben de cumplir, criterios de aceptación, estimación de esfuerzo, responsable.

# Arquitectura

## Alcance

Durante el desarrollo del proyecto se tiene proyectado la entrega de una aplicación que permita una visualización del negocio más adecuada, en la cual se observen claramente los productos ofrecidos, los canales oficiales del negocio, la ubicación y la información histórica del lugar. 

Además de esto, también se proyecta que la aplicación proporcione un sistema de pedidos para recoger en tienda completamente funcional por medio de un sistema de colas y cálculo de tiempo estimado. También se desarrollará un sistema de pedidos a domicilio que tendrá una funcionalidad limitada en cuanto al sistema de pagos se refiere, puesto que dentro del negocio se deberá evaluar si las comisiones que presentan las pasarelas de pagos son aceptables para la implementación dentro de la página. A pesar de esto, se podrá hacer uso del sistema de domicilios por medio del uso del pago contra entrega.

La aplicación también le permitirá al administrador del negocio modificar la cantidad y los productos ofrecidos así como monitorear los pedidos realizados y tendrá disponible una vía de comunicación directa con el cliente en caso de ser necesario.

Finalmente en cuanto al despliegue se proyecta el uso de nube en AWS usando los recursos proporcionados por la universidad. Para un uso posterior de la aplicación el negocio deberá decidir si invierte o no en un sistema en nube como AWS o GCP además de la compra de un dominio propio.

## Dimensiones del sistema y requisitos no funcionales

### Dimensiones del sistema

- Entre 50 y 100 usuarios concurrentes como máximo en horas pico tales como desayuno o cena.
- Máximo de 50 peticiones por segundo con un promedio de 10 peticiones por segundo.
- Entre 100 y 300 pedidos al día con un estimado de 20 pedidos en simultáneo como máximo durante las horas pico.
- Entre 5GB y 20GB de almacenamiento para pedidos e imágenes de la página.

### Requisitos no funcionales

- **RNF-01:** El sistema debe procesar el 95% de las peticiones en menos de 2 segundos, soportando una carga máxima de 50 peticiones por segundo y 100 usuarios concurrentes.
- **RNF-02:** El sistema debe tener una disponibilidad del 99%, con un máximo de 4 horas de mantenimiento mensual programado.
- **RNF-03:** El tiempo máximo de recuperación ante fallos debe ser igual o inferior a 30 minutos.
- **RNF-04:** Todas las comunicaciones deben estar cifradas mediante el protocolo **HTTPS**.
- **RNF-05:** El sistema debe cumplir con la Ley 1581 de 2012 (Protección de Datos Personales en Colombia) y sus decretos reglamentarios.
- **RNF-06:** El sistema debe validar todas las entradas de datos para prevenir ataques de SQL Injection y XSS.
- **RNF-07:** La interfaz debe ser responsiva, adaptándose sin pérdida de funcionalidad a pantallas con un ancho mínimo de 320px.

## Modelado de dominio

### Diagrama de clases

<img width="812" height="679" alt="image" src="https://github.com/user-attachments/assets/979c85d5-3b62-4a11-92c7-6a1dfd06146f" />

**1. Usuario:** Representa a los clientes, administradores y repartidores del sistema.
- Registro y autenticación
- Comunicación con el negocio
- Acceso a pedidos y datos personales

**2. Producto:** Representa los productos disponibles en el catálogo.
- Visualizar y administrar el catálogo

**3. Carrito:** Almacena temporalmente los productos seleccionados por el cliente antes de confirmar el pedido.
- Agregar, modificar y eliminar productos
- Preparar el pedido

**4. CarritoProducto:** Entidad intermedia entre Carrito y Producto.
- Gestionar cantidades de productos en el carrito

**5. Orden:** Representa el pedido confirmado por el cliente.
- Consultar estado
- Programar pedidos
- Registrar historial
- Visualizar pedidos

**6. Pago:** Gestiona la información relacionada con el pago del pedido.
- Registrar transacciones
- Confirmar pedidos

## Descripción de los componentes

**1. Cuenta:** Administra la información de los usuarios y el proceso de autenticación.
- Django Auth
- SQLite o PostgreSQL

**2. Restaurante:** Gestiona la información del restaurante y el catálogo de productos ofrecidos.
- Django REST Framework
- SQLite o PostgreSQL
- API REST

**3. Orden:** Administra el ciclo de vida de los pedidos.
- Django
- API REST

**4. Pago:** Gestiona el procesamiento y la validación de los pagos.
- Stripe, PayU o MercadoPago.
- HTTPS
- API REST

**5. Mapa:** Proporciona servicios de ubicación y rutas.
- Google Maps API o Mapbox
- GPS
- API REST

**6. Notificacion:** Envía información al usuario sobre el estado del pedido.
- Firebase Cloud Messaging
- Google Reminders
- SMTP
- Twilio

**7. Reporte:** Genera información histórica y reportes administrativos.
- Pandas
- NumPy
- Matplotlib o Seaborn
- SQLite o PostgreSQL

## Diagrama de componentes

<img width="686" height="633" alt="Diagrama_componentes_P2" src="https://github.com/user-attachments/assets/35607541-8777-41c5-971f-b624f0a239de" />

# Diseño de interfaces

## Prototipo
Este es el prototipo interactivo creado en Figma 
https://www.figma.com/make/mNRLyfXu3oDhmeFoZ5cqVR/E-commerce-website-mockup?t=PIUtE8bYuSqb20UG-1

## Prueba de prototipo
Se realizó una prueba del prototipo con el product owner, y estos fueron sus comentarios: 
"Me gustó lo que vi 
Sería hacer los cambios en  colores : mostaza y fondo de madera. Agregar un botón de acceso directo a WhatsApp y especificar el método de pago". La evidencia de la reunión con el product owner para la prueba de prototipo [aquí](https://drive.google.com/file/d/1HJ9844IUzJFEjWOPMNL-BuCk0KdkljTk/view?usp=sharing).


<img width="500" alt="image" src="https://github.com/user-attachments/assets/fedf17d9-25a0-4539-9b27-9dd156518803" />


