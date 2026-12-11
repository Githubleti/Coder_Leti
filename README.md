# Coder_Leti

## Roi
Los costos de personal asociados a la actividad de contacto con el cliente, registro de ventas, y control de stocks en la empresa tienen un costo de $850 por dia
Es decir al mes se pagan $ 25500 para tener a una persona disponible para atencion e compras virtuales.
LA solucion que se ofrece tiene un valor anual y de inversion de $ 60000.
Por lo que el retorno de la inversion se daria en 1 mes y medio, dando como ganancia los restantes 10 meses y medios .

ROI= 60000/25500= 2,36 Meses para recuperar la inversion
12meses anuales - 2,36 meses de inversion = 9,64 meses de ganancia.
9,64 meses de ganancia = $245820 de ganancia el primer ano.

## Por que AI Agent 

No es una estructura lineal o igual que se sigue en cada caso, sino que requiere del ai agent para que pueda interpretar el mensaje humano y definir la accion aporpiada dependiendo de lo que el usuario haya querido hacer, consulta, va a devolver datos, compra, va a actualizar datos confirmar, y registrar la venta.

## Arquitectura de la solución

La implementación se realizará mediante n8n local alojada en nube propia.

Esta decisión se basa en la necesidad de contar con disponibilidad permanente del agente, requisito que no podría garantizarse si la solución se ejecutara en una computadora personal.

Asimismo, no se considera la utilización del servicio cloud de n8n, ya que se trata de una única automatización de complejidad relativamente baja, cuyos requerimientos de infraestructura son limitados y no justifican los costos asociados a una manutención del sistema en cloud de n8n.

La solución también será alojada en una infraestructura propia debido a que se manejarán datos de clientes e información 
El trigger del flujo parte de un mensaje enviado por un usuario través de WhatsApp, el usuario podrá solicitar la compra de un producto.

## Prompt de agente
## ROL
Eres un agente que proveer la informacin requerida basado en la planilla de consultas ,  y resgitra ventas confiramdas en la planilla de ventas en tools

## Comportamiento
Debes ser beve, y solo responder a lo que se te pide. Debes comunicarte de manera cordial y amigable. 

## Accion esperada 
Frente a un pedido de compra debes obtener la infomacion  confirmacion en este formato de texto: 
  producto: "user input",
  cantidad: user input,
  total: user input",
  fecha_entrega: "user  input"
 Al comprador deber devolerlo en formato texto de confirmacion.
Restar las cantidades compradas de la columna stock de productos para mantener el stock actualizado.

## Limitaciones
No informes productos o precios que no esten registrados en la lista
Valida la existencia en stock de las cantidades solictadas antes de confirmar la venta.
No des informacion de otros registros de compra, valores de compras o datos de compradores. 


## Descipcion del flujo creado

A través de un mensaje de un usuario enviado a whatsapp de la empresa (trigger), el usuario podrá solicitar la compra de un producto.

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

## Imagen
<img width="770" height="250" alt="Screenshot 2026-12-10 220706" src="https://github.com/user-attachments/assets/4f26a2bf-4890-4983-be94-3eeb2c68479a" />
