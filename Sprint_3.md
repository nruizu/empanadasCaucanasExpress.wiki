# Tercera versión del Caso de Negocio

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









