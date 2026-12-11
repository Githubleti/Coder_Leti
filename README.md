# Coder_Leti
El trigger del flujo parte de un mensaje enviado por un usuario través de WhatsApp, el usuario podrá solicitar la compra de un producto.

El agente consultará una planilla de Excel que contiene los costos vigentes y el stock disponible de cada producto. Con esta información, calculará el valor total de la compra en función de la cantidad de unidades solicitadas y comunicará el resultado al usuario.

Para concretar la operación, el agente deberá realizar las siguientes acciones:

Consultar los costos en una planilla de Excel, donde se almacena el costo por unidad y la cantidad de stock disponible.
Registrar la fecha de entrega en el calendario una vez confirmada la venta.
Registrar el pedido confirmado en una planilla de pedidos.

Para registrar el pedido, deberán almacenarse los siguientes datos:

Fecha del pedido.
Nombre del solicitante.
Producto solicitado.
Cantidad de unidades a comprar.
Fecha de entrega.

Una vez recopilada toda la información, el agente presentará un resumen de la compra al solicitante y solicitará la confirmación final del pedido.

Cuando el pedido sea confirmado, el agente validará si se ha proporcionado una fecha de entrega. Si la fecha está disponible, se registrará automáticamente en el calendario. En caso contrario, la conversación continuará hasta obtener dicho dato.

Posteriormente, el pedido será registrado en la planilla de ventas y se actualizará el stock disponible en la planilla que contiene los productos, costos y existencias.

Una vez registrado el pedido, se enviará automáticamente un correo electrónico al comercio notificando la nueva compra realizada, incluyendo todos los detalles registrados en la planilla.

Arquitectura de la solución

La implementación se realizará mediante n8n alojado en una infraestructura propia en la nube.

Esta decisión se basa en la necesidad de contar con disponibilidad permanente del agente, requisito que no podría garantizarse si la solución se ejecutara en una computadora personal.

Asimismo, no se considera la utilización del servicio cloud administrado de n8n, ya que se trata de una única automatización de complejidad relativamente baja, cuyos requerimientos de infraestructura son limitados y no justifican los costos asociados a una suscripción gestionada.

La solución también será alojada en una infraestructura propia debido a que se manejarán datos de clientes e información operativa de la empresa, lo que permitirá mantener un mayor control sobre la seguridad, privacidad y gestión de la información.
