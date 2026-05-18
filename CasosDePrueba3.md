Historia de Usuario | Caso de Prueba | Resultado Esperado | Resultado Obtenido
|-- | -- | -- | --|
HU 21: Comprar productos de un carrito | Pago contra entrega | Pedido en estado PAGO CONTRA ENTREGA | Estado correcto
HU 21: Comprar productos de un carrito | Transferencia + comprobante | Estado PENDIENTE DE VALIDACION | Flujo correcto
HU 21: Comprar productos de un carrito | Validación de upload de acuerdo a su tipo de documento| Rechazo del sistema | Error a la subida del archivo
HU 21: Comprar productos de un carrito | Aprobación manual | Pedido pasa a PAGO APROBADO | Estado actualizado
| HU13 | Asignación de pedidos a repartidores          | Dado que soy administrador y estoy en la vista de gestión de pedidos, cuando selecciono un pedido pendiente y lo asigno a un repartidor existente, entonces el sistema asigna el repartidor al pedido y registra la fecha de asignación. | HTTP 200 — el pedido queda con `assigned_courier=<id>` y `assigned_at` registrado.                          |
| HU13 | Permisos de asignación                         | Dado que no soy administrador (cliente u otro rol), cuando intento asignar un repartidor a un pedido mediante la API, entonces el sistema niega la operación.                                                                       | HTTP 403 — operación denegada por permisos.                                                                 |
| HU14 | Listado de pedidos asignados al repartidor     | Dado que soy un usuario con rol repartidor y tengo pedidos asignados, cuando consulto la ruta de pedidos asignados, entonces el sistema devuelve solo los pedidos que me fueron asignados.                                          | HTTP 200 — la respuesta contiene únicamente los pedidos asignados al repartidor autenticado.                |
| HU14 | Separación de visibilidad entre repartidores   | Dado que existen pedidos asignados a distintos repartidores, cuando me autentico como repartidor A y consulto mis pedidos asignados, entonces no debo ver los pedidos asignados al repartidor B.                                   | HTTP 200 — no se muestran pedidos asignados a otros repartidores; solo los propios.                         |

