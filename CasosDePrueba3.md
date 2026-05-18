Historia de Usuario | Caso de Prueba | Resultado Esperado | Resultado Obtenido
|-- | -- | -- | --|
HU 21: Comprar productos de un carrito | Pago contra entrega | Pedido en estado PAGO CONTRA ENTREGA | Estado correcto
HU 21: Comprar productos de un carrito | Transferencia + comprobante | Estado PENDIENTE DE VALIDACION | Flujo correcto
HU 21: Comprar productos de un carrito | Validación de upload de acuerdo a su tipo de documento| Rechazo del sistema | Error a la subida del archivo
HU 21: Comprar productos de un carrito | Aprobación manual | Pedido pasa a PAGO APROBADO | Estado actualizado
| HU13 | Asignación de pedidos a repartidores          | El administrador al asignarle un pedido a un repartidor, se ejecuta de manera exitosa y se guarda también la fecha de la asignación | HTTP 200 — el pedido queda con `assigned_courier=<id>` y `assigned_at` registrado.                          |
| HU13 | Permisos de asignación                         | El cliente no tiene permisos para realizar la asignación de un repartidor                                                                       | HTTP 403 — operación denegada por permisos.                                                                 |
| HU14 | Listado de pedidos asignados al repartidor     | Solo se muestra la ruta del domicilio al repartidor al que le fue asignado                                        | HTTP 200 — la respuesta contiene únicamente los pedidos asignados al repartidor autenticado.                |
| HU14 | Separación de visibilidad entre repartidores   | Los pedidos asignados deben ser visibles únicamente por el repartidor al que le fue asignado                                 | HTTP 200 — no se muestran pedidos asignados a otros repartidores; solo los propios.                         |

