IDENTIDADES, OBJETOS Y ACTORES DEL SISTEMA
En el siguiente recuadro se identifican los actores, objetos y actores de sistemas que
se involucran en el sistema.
![xc](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/tabla%20actores.PNG)
![xda](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/tabla%20mensajes.PNG)

ESCENARIOS
A continuación, se desglosan los escenarios que se pudieran presentar de acuerdo a los casos de uso, esto con fin de comprender de mejor manera la intención entre los objetos y como se debería de comportar el sistema en cada uno de los casos.

Escenario: Registrar

Desde esta opción, el usuario no registrado podrá darse de alta en la base de datos de nuestra aplicación.
Inicialmente se nos pedirá que rellenemos un formulario con los datos personales, así como nuestro identificador y contraseña. Se comprobará que el identificador elegido no este dado de alta por otro usuario en nuestra base de datos, si ya existe mostraremos un mensaje advirtiéndolo, en caso contrario se efectuará el alta, con su respectiva pantalla de confirmación.
![xdd](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/escenario%20registrar.PNG)

Escenario: Buscar producto.

Desde esta opción cualquier usuario puede efectuar la búsqueda de un producto. Se buscarán las coincidencias dentro de la categoría seleccionada y se mostrarán los resultados en un listado.
![sjldj](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/escenario%20buscar%20producto.PNG)

Escenario: Comprar producto.

Una vez seleccionados los productos a comprar, se confirma que se quiere realizar la compra, se guardan los datos del pedido en nuestra base de datos se envía un mensaje de confirmación o en caso contrario un mensaje de advertencia.
![fkfl](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/escenario%20comprar%20producto.PNG)

Escenario: alta categoría.

El administrador una vez identificado, tiene la opción de introducir nuevas categorías en nuestro catálogo de productos. Para ello introducirá el nombre de la nueva categoría y se realizará el alta en nuestra base de datos.
![xdd](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/alta%20categoria.PNG)

Escenario: baja categoría.

Al igual que la operación de alta será el administrador el encargado de efectuar las bajas de categorías. Se seleccionará la categoría que queremos borrar de nuestra base de datos y pulsando el botón de eliminar efectuaremos la operación indicada.
![djdj](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/baja%20categoria.PNG)

Escenario: alta producto.

Nuestro administrador, tendrá la función de dar de alta productos, para realizar esta operación deberá rellenar un pequeño formulario con el nombre del producto, precio, características. Una vez enviado el formulario se procederá al alta del producto.
![djdjd](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/alta%20producto.PNG)

Escenario: Baja producto.

Esta operación consiste en seleccionar un producto y proceder a su eliminación de nuestra base de datos.
![djfkd](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/baja%20producto.PNG)

Escenario: listar pedidos.

El administrador desde esta opción obtiene un listado con los pedidos efectuados.
![djdkjd](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/lista%20pedidos.PNG)

Escenario: Cambio estado pedido.

El administrador dispone de esta funcionalidad consistente en seleccionar el producto y modificar el estado en que se encuentra.

![sdvojvso](https://github.com/JulioCesarLopezSanjuan/ProyectoFinal/blob/main/cambio%20estado%20pedido.PNG)