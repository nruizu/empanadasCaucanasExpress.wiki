| **Historia de Usuario Asociada** | **Nombre Caso de Prueba** | **Resultado Esperado** | **Resultado Obtenido** |
|----------------------------------|---------------------------|-------------------------|-----------------------|
| HU2: Agregar productos a un carrito | Agregar producto al carrito | HTTP 200, producto aparece en lista con cantidad correcta | HTTP 200, producto aparece en lista con cantidad correcta |
| HU2: Agregar productos a un carrito | Agregar múltiples productos distintos | HTTP 200, ambos productos en lista, total_items = 3 | HTTP 200, ambos productos en lista, total_items = 3 |
| HU2: Agregar productos al carrito | Agregar mismo producto acumula cantidad | HTTP 200, cantidad acumulada (2+3=5) | HTTP 200, cantidad acumulada (2+3=5) |
| HU2: Agregar productos al carrito | Agregar producto sin autenticación | HTTP 401 | HTTP 401 |
| HU2: Agregar productos al carrito | Agregar producto sin product_id | HTTP 400, "product_id is required" | HTTP 400, "product_id is required" |
| HU2: Agregar productos al carrito | Agregar producto con cantidad negativa | HTTP 400, "quantity must be a positive integer" | HTTP 400, "quantity must be a positive integer" |
| HU2: Agregar productos al carrito | El carrito muestra nombre, cantidad y precio | HTTP 200, campos name/price en product{} y quantity en raíz | HTTP 200, campos name/price en product{} y quantity en raíz |
| HU2: Agregar productos al carrito | Actualizar cantidad de un producto | HTTP 200, nueva cantidad reflejada en respuesta | HTTP 200, nueva cantidad reflejada en respuesta |
| HU2: Agregar productos al carrito | Actualizar cantidad sin autenticación | HTTP 401 | HTTP 401 |
| HU2: Agregar productos al carrito | Eliminar producto del carrito | HTTP 200, producto ausente en lista | HTTP 200, producto ausente en lista |
| HU2: Agregar productos al carrito | Eliminar producto inexistente | HTTP 404 | HTTP 404 |
| HU2: Agregar productos al carrito | my_cart crea carrito si no existe | HTTP 200, carrito creado en BD | HTTP 200, carrito creado en BD |
| HU2: Agregar productos al carrito | my_cart retorna carrito existente con productos | HTTP 200, mismo id y productos | HTTP 200, mismo id y productos |
| HU2: Agregar productos al carrito | Carrito aislado por usuario | Solo se retorna el carrito del usuario autenticado | Solo se retorna el carrito del usuario autenticado |
| HU2: Agregar productos al carrito | my_cart requiere autenticación | HTTP 401 | HTTP 401 |
| HU2: Agregar productos al carrito | CartProduct se elimina en cascada con el carrito | CartProduct no existe en BD tras borrar Cart | CartProduct no existe en BD tras borrar Cart |
| HU2: Agregar productos al carrito | Cantidad por defecto es 1 | CartProduct.quantity = 1 al crearse sin especificar | CartProduct.quantity = 1 al crearse sin especificar |
| HU6: Visualizar el valor total del pedido | Total precio correcto (precio × cantidad) | HTTP 200, total_price = 80.00 | HTTP 200, total_price = 80.00 |
| HU6: Visualizar el valor total del pedido | Total de unidades en carrito | HTTP 200, total_items = 3 | HTTP 200, total_items = 3 |
| HU6: Visualizar el valor total del pedido | Limpiar carrito reinicia total | HTTP 200, products=[], total_items=0 | HTTP 200, products=[], total_items=0  |
| HU22: Registrarse e Iniciar Sesión en la página | Login exitoso retorna token y datos del usuario | HTTP 200, token/user_id/username/is_staff presentes | HTTP 200, token/user_id/username/is_staff presentes |
| HU22: Registrarse e Iniciar Sesión en la página | Token persiste en BD tras login | Token en BD asociado al usuario correcto | Token en BD asociado al usuario correcto |
| HU22: Registrarse e Iniciar Sesión en la página | Login reutiliza token existente | Token retornado es igual al token preexistente | Token retornado es igual al token preexistente |
| HU22: Registrarse e Iniciar Sesión en la página | is_staff es True para usuario administrador | HTTP 200, is_staff = True | HTTP 200, is_staff = True |
| HU22: Registrarse e Iniciar Sesión en la página | Login con username inválido | HTTP 401, error: "invalid credentials" | HTTP 401, error: "invalid credentials" |
| HU22: Registrarse e Iniciar Sesión en la página | Login con contraseña incorrecta | HTTP 401, error: "invalid credentials" | HTTP 401, error: "invalid credentials" |
| HU22: Registrarse e Iniciar Sesión en la página | Login sin username | HTTP 400, "username and password required" | HTTP 400, "username and password required" |
| HU22: Registrarse e Iniciar Sesión en la página | Login sin contraseña | HTTP 400, "username and password required" | HTTP 400, "username and password required" |
| HU22: Registrarse e Iniciar Sesión en la página | Logout elimina el token de la BD | HTTP 200, token no existe en BD | HTTP 200, token no existe en BD |
| HU22: Registrarse e Iniciar Sesión en la página | Token inválido tras logout | HTTP 401 al reutilizar el token | HTTP 401 al reutilizar el token |
| HU22: Registrarse e Iniciar Sesión en la página | Logout sin autenticación | HTTP 401 | HTTP 401 |
| HU22: Registrarse e Iniciar Sesión en la página | /me/ retorna datos propios del usuario | HTTP 200, username y user_id correctos | HTTP 200, username y user_id correctos |
| HU22: Registrarse e Iniciar Sesión en la página | Cada usuario ve solo sus datos en /me/ | username distinto para cada token | username distinto para cada token |
| HU22: Registrarse e Iniciar Sesión en la página | /me/ requiere autenticación | HTTP 401 | HTTP 401 |
| HU22: Registrarse e Iniciar Sesión en la página | Registro exitoso retorna token y datos del usuario | HTTP 201, token/user_id/username/is_staff presentes | HTTP 201, token/user_id/username/is_staff presentes |
| HU22: Registrarse e Iniciar Sesión en la página | Registro crea el usuario en la BD |  Usuario existe en BD con email correcto | Usuario existe en BD con email correcto |
| HU22: Registrarse e Iniciar Sesión en la página | Registro sin email es permitido | HTTP 201, user.email = "" | HTTP 201, user.email = "" |
| HU22: Registrarse e Iniciar Sesión en la página | Registro sin username | HTTP 400 | HTTP 400 |
| HU22: Registrarse e Iniciar Sesión en la página | Registro sin contraseña | HTTP 400 | HTTP 400 |
| HU22: Registrarse e Iniciar Sesión en la página | Username duplicado es rechazado | HTTP 400 | HTTP 400 |
| HU22: Registrarse e Iniciar Sesión en la página | Email duplicado es permitido | HTTP 201, el email no es campo único | HTTP 201, el email no es campo único |
| HU22: Registrarse e Iniciar Sesión en la página | Contraseña muy corta es rechazada | HTTP 400, campo "password" en respuesta | HTTP 400, campo "password" en respuesta |
| HU22: Registrarse e Iniciar Sesión en la página | Token creado y válido tras registro | Token existe en BD asociado al nuevo usuario | Token existe en BD asociado al nuevo usuario |
| HU4: Programar pedido para recoger en sede | Crear pedido pickup válido | HTTP 201, pedido se guarda con fecha y hora correctas, delivery_method="pickup" | ✅ OK - Pedido creado correctamente con fecha y hora válidas |
| HU4: Programar pedido para recoger en sede | Rechazar horario fuera de rango (8AM-8PM) | ValidationError, pedido no se crea | ✅ OK - ValidationError lanzado correctamente para horario 10 PM |
| HU4: Programar pedido para recoger en sede | Requerir fecha y hora para pickup | ValidationError al hacer full_clean() sin fecha ni hora | ✅ OK - ValidationError lanzado cuando faltan fecha y hora |
| HU4: Programar pedido para recoger en sede | Registrar modalidad como pickup | Pedido guardado con delivery_method="pickup" | ✅ OK - Modalidad "pickup" registrada correctamente |
| HU5: Programar pedido para fecha futura | Crear pedido con fecha futura | HTTP 201, pedido se guarda con scheduled_date futura, delivery_method="scheduled" | ✅ OK - Pedido creado correctamente con fecha futura |
| HU5: Programar pedido para fecha futura | Rechazar fecha pasada | ValidationError, pedido no se crea | ✅ OK - ValidationError lanzado correctamente para fecha pasada |
| HU5: Programar pedido para fecha futura | Aceptar fecha de hoy como válida | full_clean() pasa sin errores, pedido se guarda correctamente | ✅ OK - Fecha de hoy aceptada sin errores |
| HU5: Programar pedido para fecha futura | Registrar pedido como scheduled | Pedido guardado con delivery_method="scheduled" | ✅ OK - Modalidad "scheduled" registrada correctamente |