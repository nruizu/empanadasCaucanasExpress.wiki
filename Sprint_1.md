# Sección 1: Descripción del Negocio

## 1.1 Correcciones Sprint 0 

**Acuerdos con el cliente**
[Acuerdos_con_el_Cliente_ECE.pdf](https://github.com/user-attachments/files/26139835/Acuerdos_con_el_Cliente_ECE.pdf)

## 1.2 Descripción del Negocio
Empanadas Caucanas Express sede El Retiro es un negocio dedicado a la venta de productos de comida tradicional, ubicado en el municipio de El Retiro, Antioquia. Con una tradición que se remonta a 1972, el establecimiento se ha consolidado como referente local del autentico sabor de la Empanada Caucana. Actualmente, sus operaciones se centran principalmente en ventas presenciales, que representan aproximadamente el 90% de los ingresos totales. Los pedidos a domicilio se gestionan de manera manual a través de WhatsApp, un método que, si bien es funcional, presenta limitaciones significativas en términos de eficiencia operativa, trazabilidad de pedidos y experiencia del cliente. Esta situación ha motivado el desarrollo de una solución tecnológica que permita digitalizar y optimizar los procesos de venta, mejorar la comunicación con los clientes y fortalecer la presencia digital de la marca.

## 1.3 Misión y Visión

**Misión:** 
Desarrollar y mantener una plataforma web que elimine las ineficiencias operativas de Empanadas Caucanas Express mediante la automatización de pedidos, la centralización de información y la digitalización de procesos, reduciendo errores, mejorando tiempos de respuesta y proporcionando trazabilidad completa de las operaciones.

**Visión:** 
Convertir nuestra plataforma en un sistema robusto, escalable y replicable que sirva como modelo de transformación digital para restaurantes locales, facilitando su crecimiento mediante herramientas tecnológicas profesionales adaptadas a sus necesidades específicas y recursos limitados.

---


# Sección 2: Análisis del Mercado

## 2.1 Investigación de Mercado
La aplicación web que nos encontramos desarrollando responde a una necesidad que ha crecido en todos los sectores, pero especialmente en el sector de restaurantes: la digitalización, específicamente en el proceso de pedidos y la gestión centralizada de la información durante las diferentes operaciones que se desarrollan en un restaurante. El comercio en el sector gastronómico ha crecido significativamente en los últimos años, impulsado por la creciente adopción de nuevas tecnologías especialmente gracias a la situación sanitaria vivida en años recientes, cambiando los hábitos de consumo de los usuarios, quienes cada vez más prefieren opciones que les permitan hacer pedidos desde cualquier lugar, con comodidad y con acceso inmediato a la información del negocio.

En el contexto local de nuestro proyecto, los restaurantes pequeños y medianos frecuentemente dependen de canales informales (llamadas, WhatsApp o redes sociales) para la gestión de pedidos, lo cual genera ineficiencias operativas, errores en pedidos y dificultad para hacer seguimiento de ventas y clientes. Este sistema busca cubrir esta brecha , ofreciendo una plataforma estructurada tanto para los clientes como para los administradores y repartidores del negocio.

Además de este análisis, se presentan una serie de comparaciones con otras aplicaciones similares encontradas en el mercado:

| Criterios                                                     | **El Machetico**                                                                                                                                                        | **Frisby**                                                                                                                                                                                           | **Mr. Bono**                                                                                                       |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Costo**                                                     | Gratuita para el usuario final                                                                                                                                          | Gratuita para el usuario final                                                                                                                                                                       | Gratuita para el usuario final                                                                                     |
| **Funcionalidad**                                             | Página principalmente informativa. No permite realizar pedidos directamente; redirige a plataformas externas para domicilios. Y permite consultar el menú desde la web. | Permite realizar pedidos a domicilio directamente desde la web y aplicaciones móviles. Y permite consultar el menú desde la web. Adicionalmente, permite agendar pedidos para su posterior recogida. | Permite realizar pedidos en línea y consultar el menú desde la web.                                                |
| **UX**                                                        | Interfaz sencilla pero limitada en interacción y compras online.                                                                                                        | Experiencia de usuario muy completa, intuitiva, clara y orientada a pedidos online.                                                                                                                  | Experiencia simple y funcional. Pero con tiempos de carga en ocasiones lentos.                                     |
| **Tecnologías**                                               | Sitio web meramente informativo con enlaces externos a canales de comunicación y demás servicios.                                                                       | Plataforma web y móvil integrada con sistemas de pago y servicios de mapas para identificar puntos físicos.                                                                                          | Plataforma web con sistema básico de pedidos en línea y de mostrar información promocional o sobre la marca.       |
| **Modelo de negocios**                                        | Venta de productos físicos en tienda y apoyo en plataformas externas de domicilios como Didi Food o Rappi.                                                              | Venta de productos físicos en tienda y venta directa online con canal digital propio y sistema de domicilios propios.                                                                                | Venta de productos físicos en tienda y venta  directa de productos con pedidos en línea.                           |
| **Factor diferencial con la solución para Empanadas Caucanas Express** | La solución propuesta permite realizar pedidos directamente sin redirecciones externas a plataformas como Rappi o Didi Food.                                            | La solución propuesta está diseñada para un negocio local, con menor complejidad, pero adaptando las funcionalidades esenciales a el contexto de Empanadas Caucanas Express.                                  | La solución propuesta incorpora pedidos programados por hora o fecha, funcionalidad con la que no cuenta Mr. Bono. |

## 2.2 Segmentación del Mercado

En el problema abordado en el negocio de empanadas caucanas express se identifican tres segmentos específicos:

| **Clientes Finales**                | **Usuario Administrativo**               | **Repartidores**                 |
|-------------------------------------|------------------------------------------|----------------------------------|
| Usuarios que realizan pedidos a domicilio o para recoger, consultan el menú, hacen seguimiento de sus pedidos y acceden a información del restaurante. Buscan comodidad, inmediatez y claridad en la información. | Administradora del restaurante que centraliza la gestión de pedidos, catálogo, horarios, asignación de repartidores y reportes en una sola plataforma. Su necesidad principal es eficiencia y control operativo. | Personal de entrega que consulta los pedidos asignados y confirma las entregas realizadas a través del sistema, facilitando el seguimiento en tiempo real por parte de la administradora y el cliente. | 

Además se identifica un segmento que corresponde a las personas que aún no conocen el restaurante, los cuales pueden llegar al sistema a través de búsquedas o referencias y encontrar allí la información de contacto, redes sociales y el menú completo antes de realizar su primer pedido. Éste segmento se encuentra contemplado en el de Clientes Finales pero a pesar de esto es pertinente hacer la aclaración aunque se esté implícito. 

## 2.3 Clientes Objetivo

### Cliente con pedido a domicilio inmediato
Persona que desea realizar un pedido para entrega en su domicilio en el menor tiempo posible. Necesita visualizar el catálogo del restaurante, registrar su pedido, recibir confirmación y hacer seguimiento de su estado en tiempo real. Valora la rapidez, la claridad en la información y la posibilidad de ver su dirección de entrega reflejada correctamente en el sistema. La comodidad y la comunicación durante el proceso son factores clave para este perfil.

### Cliente con pedido programado
Persona que planifica sus comidas con anticipación y desea realizar pedidos para una fecha u hora futura, ya sea para entrega a domicilio o para recoger en el establecimiento. Este perfil valora poder organizar su tiempo sin depender de llamadas o mensajes, y se beneficia de tener un historial de sus pedidos anteriores para facilitar futuras compras. Es probable que use el sistema de forma recurrente, por lo que le resulta útil registrarse con sus datos para no tener que ingresarlos cada vez.

### Persona que consulta el menú o busca información
Usuario que aún no ha realizado un pedido y accede al sistema para explorar el catálogo de productos o conocer la información de contacto y redes sociales del negocio. Puede tratarse de alguien que llegó por recomendación o búsqueda propia. Este segmento representa una oportunidad de conversión hacia clientes recurrentes, por lo que es importante que la presentación del menú y la información del restaurante sean claras, atractivas y estén actualizadas.

### Administradora del restaurante
Usuaria interna responsable de la operación diaria del negocio. Su principal necesidad es contar con un lugar centralizado desde el cual pueda gestionar el catálogo de productos, visualizar y actualizar el estado de los pedidos, comunicarse con los clientes, asignar pedidos a los repartidores disponibles, administrar los horarios de atención y consultar reportes e históricos de ventas. El sistema le permite reducir los errores propios de los canales informales y tener una visión clara del estado del negocio en todo momento.

### Repartidor
Personal de entrega que interactúa con el sistema para consultar los pedidos que le han sido asignados y confirmar la entrega una vez completada. Este perfil requiere una interfaz clara y funcional que le permita acceder rápidamente a la información relevante del pedido, sin necesidad de gestionar aspectos administrativos. Su participación en el sistema contribuye al seguimiento del estado de los pedidos tanto para la administradora como para el cliente.

# Sección 3: Producto o Servicio

### Funcionalidad 1 - Visualizar catálogo de productos

#### Descripción del Producto / Servicio
El catálogo de productos es accesible desde la pantalla principal de la aplicación, donde se despliegan todos los productos disponibles con su nombre, precio y tamaños disponibles cuando aplica. Los productos están organizados por categorías con accesos directos desde el home, y además cuenta con una barra de búsqueda que permite encontrar productos de forma rápida y precisa.
#### Propuesta de valor
Centraliza la visualización del catálogo junto al módulo de compras en un solo lugar, eliminando la necesidad de consultar listas externas o comunicarse por otros medios para conocer los productos disponibles. Esto reduce significativamente la fricción y los errores al momento de realizar un pedido.

### Funcionalidad 2 y 3 - Agregar productos a un carrito y poder visualizar valor total del pedido

#### Descripción del Producto / Servicio
Los usuarios con sesión iniciada pueden agregar productos a un carrito de compras, donde se listan los artículos seleccionados junto con el subtotal actualizado en tiempo real. La interfaz permite revisar, modificar o eliminar productos antes de confirmar el pedido.

#### Propuesta de valor
Reemplaza la gestión manual de pedidos por WhatsApp por un proceso claro, ordenado y sin ambigüedades. El usuario tiene visibilidad completa de qué está comprando y cuánto pagará, eliminando confusiones sobre productos seleccionados y sus precios.

### Funcionalidad 4 - Programar pedido para recoger en sede el mismo día

#### Descripción del Producto / Servicio
Los usuarios con sesión iniciada pueden indicar que su pedido será recogido en la sede física, especificando la hora de recogida dentro del mismo día en que se realiza el pedido.
#### Propuesta de valor
Elimina la dependencia de la memoria de la administradora para recordar quién pidió qué y a qué hora. Al quedar el pedido registrado digitalmente con todos sus detalles, se reducen las confusiones, los errores en la entrega y las demoras operativas que hoy genera la gestión por WhatsApp.

### Funcionalidad 5 - Programar pedido para fecha futura

#### Descripción del Producto / Servicio
Los usuarios con sesión iniciada pueden programar un pedido para ser recogido en sede en una fecha y hora específica diferente al día actual, permitiendo planificar compras con anticipación.

#### Propuesta de valor
Facilita la planificación tanto para el cliente como para el negocio, al dejar un registro claro y estructurado de pedidos futuros. Elimina la necesidad de que la administradora lleve un seguimiento manual de compromisos pendientes, reduciendo errores, olvidos y malentendidos frecuentes en la gestión por WhatsApp.

### Funcionalidad 6 - Visualizar pedidos realizados

#### Descripción del Producto / Servicio
Los usuarios con sesión iniciada pueden consultar el historial completo de sus pedidos, incluyendo pedidos a domicilio y pedidos para recoger en tienda, con información sobre el estado de cada uno: activo, entregado o cancelado.

#### Propuesta de valor
Brinda al usuario autonomía y transparencia sobre sus compras, evitando que tenga que contactar al negocio para conocer el estado de sus pedidos. Mejora la experiencia del cliente al ofrecer información centralizada, actualizada y de fácil acceso.

### Funcionalidad 7 - Gestionar catálogo de productos

#### Descripción del Producto / Servicio
Los usuarios con rol administrativo y sesión activa pueden gestionar el catálogo de productos directamente desde la sección de administrador en la página principal. Las acciones disponibles incluyen agregar nuevos productos, editar la información de productos existentes y eliminar productos del catálogo.

#### Propuesta de valor
Otorga al administrador control total y en tiempo real sobre el catálogo, garantizando que los clientes siempre vean productos disponibles con información actualizada. Esto reduce los pedidos de productos agotados o con datos incorrectos, mejorando la eficiencia operativa y la experiencia de compra del usuario.


# Diseño de casos de Pruebas Funcionales
[Casos de pruebas](CasosDePrueba)

# Calidad de Software

## Estándares de Nombramiento

El proyecto sigue el estándar **PEP 8 (Python Enhancement Proposal 8)**, que es la guía oficial de estilo para código Python. Este estándar garantiza que el código sea legible, consistente y mantenible a lo largo del proyecto y entre diferentes desarrolladores.

### Convenciones aplicadas:

**Variables y funciones:** `snake_case`
- Nombres descriptivos en minúsculas con palabras separadas por guiones bajos
- Ejemplos: `cart_product`, `quantity`, `related_name`, `on_delete`

**Clases:** `PascalCase`
- Primera letra de cada palabra en mayúscula, sin separadores
- Ejemplos: `CartProduct`, `Cart`, `Product`, `User`

**Constantes:** `UPPER_SNAKE_CASE`
- Todo en mayúsculas con palabras separadas por guiones bajos
- Ejemplos: `CASCADE`, `MAX_LENGTH`, `DEFAULT_TIMEOUT`

**Módulos y paquetes:** `snake_case`
- Nombres cortos, descriptivos, en minúsculas
- Ejemplos: `models.py`, `views.py`, `serializers.py`, `cart/`, `catalog/`

**Métodos privados:** Prefijo con guion bajo `_nombre_metodo`
- Ejemplo: `_calculate_total()`, `_validate_stock()`

**Métodos mágicos de Python:** Doble guion bajo `__nombre__`
- Ejemplo: `__str__()`, `__init__()`, `__repr__()`

### Justificación:

PEP 8 es el estándar oficial de Python adoptado por la comunidad global de desarrolladores. Su uso garantiza:
- **Legibilidad:** Código fácil de entender para cualquier desarrollador Python
- **Consistencia:** Estilo uniforme en todo el proyecto
- **Mantenibilidad:** Facilita la colaboración y el mantenimiento a largo plazo
- **Integración:** Compatible con herramientas de análisis estático como `flake8` y `black`

### Verificación automática:

El cumplimiento de estos estándares es verificado automáticamente mediante:
- **flake8:** Detecta violaciones de PEP 8 en el código
- **black:** Formatea automáticamente el código según el estándar

Ambas herramientas están integradas en el pipeline de CI/CD, bloqueando merges que no cumplan con los estándares definidos.

### Referencias:
- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
- [The Hitchhiker's Guide to Python - Code Style](https://docs.python-guide.org/writing/style/)
## Análisis estático de código

La herramienta utilizada para el análisis estático de código es: **flake8**. Esta se utiliza para detectar errores potenciales, código no utilizado y violaciones de las convenciones *PEP8*, estándar que comprende específicamente convenciones de escritura para que el código sea: Legible, consistente y mantenible. Su integración en el pipeline de CI permite identificar problemas antes de la integración del código, mejorando la mantenibilidad y calidad general del software.

Adicionalmente, se utiliza **black** como formateador de código con el objetivo de garantizar consistencia estilística en todo el proyecto, eliminando discrepancias de formato entre desarrolladores y reduciendo conflictos en los commits. Además, al ejecutarse en el pipeline de CI, asegura que ningún cambio que no cumpla el estándar de formato sea integrado al repositorio en ninguna de sus iteraciones y/o branches.

# Estrategia de Branching para Git

Se decidió utilizar una variante simplificada de Git Flow incorporando únicamente las ramas main, develop y feature, con el objetivo de:

- Garantizar que main contenga únicamente código en producción.
- Permitir integración temprana de múltiples features en develop.
- Reducir el riesgo de introducir errores en producción.
- Facilitar pruebas integradas antes de liberar una versión estable.

La estrategia de Branching por la que se opto fue por una versión simplificada de Git flow, pues en esta versión no tenemos en cuenta las ramas ***release*** y ***hotfix***. Para esta estrategia tenemos en cuenta un total de tres ramas:
* **main** -> Rama de producción (siempre estable)
* **develop** -> Rama de integración, donde nacen las ramas *feature* y se hacen los *merge* de las funcionalidades.
* **feature** -> Ramas efímeras desde develop, para el desarrollo de los feature de la aplicación.

Esta estrategia de tomo con el objetivo de: 
- Garantizar que main contenga únicamente código en producción.
- Permitir integración de múltiples features en develop sin afectar la rama de producción.
- Reducir el riesgo de introducir errores en producción.
- Facilitar pruebas integradas antes de liberar una versión estable. 
- Garantizar que cada funcionalidad pase pruebas unitarias y validaciones de calidad antes de integrarse a la rama develop. 

**Flujo de operación:** 
1. La rama develop se crea inicialmente desde main y posteriormente se mantiene sincronizada con esta tras cada merge estable que se haga de develop con main.
2. Cada feature sale desde develop
3. Se mergean a develop
4. Se prueba todo en develop
5. Si todo está OK → merge a main

# Herramientas usadas para el análisis de seguridad y vulnerabilidades de la página

Se utilizó **Bandit**, una herramienta de **análisis estático de seguridad (SAST)** para Python, la cual permite detectar vulnerabilidades comunes directamente en el código fuente antes de su ejecución. 

Para la implementación utilizamos un archivo de configuración "bandit.yaml" donde le indicamos al analizador que excluya ciertos archivos: las migraciones, las pruebas y los entornos virtuales. Pues, son archivos que no deben tenerse en cuenta a la hora de realizar el análisis. Adicionalmente, le indicamos que no aplique la evaluación usando la regla *B101*, debido a que esta detecta el uso de *asserts*, sentencia usada para las pruebas funcionales.  