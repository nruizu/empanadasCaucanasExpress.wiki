# Sección 1: Descripción del Negocio

## 1.1 Descripción del Negocio

## 1.2 Misión y Visión

# Sección 2: Análisis del Mercado

## 2.1 Investigación de Mercado

## 2.2 Segmentación del Mercado

## 2.3 Clientes Objetivo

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

# Calidad de Software

## Estándares de nombramiento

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

# Documentación pipeline de integración continua

# Herramientas usadas para el análisis de seguridad y vulnerabilidades de la página

Se utilizó **Bandit**, una herramienta de **análisis estático de seguridad (SAST)** para Python, la cual permite detectar vulnerabilidades comunes directamente en el código fuente antes de su ejecución. 

Para la implementación utilizamos un archivo de configuración "bandit.yaml" donde le indicamos al analizador que excluya ciertos archivos: las migraciones, las pruebas y los entornos virtuales. Pues, son archivos que no deben tenerse en cuenta a la hora de realizar el análisis. Adicionalmente, le indicamos que no aplique la evaluación usando la regla *B101*, debido a que esta detecta el uso de *asserts*, sentencia usada para las pruebas funcionales.  