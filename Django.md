[Principal](Home)=>[Framework](Framework)==>[Django](Django)
<p>Django es un framework en python, que se caracteriza por estar hecho para un rápido desarrollo, por su orientación MVC</p>

<p>Django sigue el patrón MVC tan al pie de la letra que puede ser llamado un framework MVC. Someramente, la M, V y C se separan en Django de la siguiente manera:

    M, la porción de acceso a la base de datos, es manejada por la capa de la base de datos de Django en el archivo models.py.
    V, la porción que selecciona qué datos mostrar y cómo mostrarlos, es manejada por la vista y las plantillas.
    C, la porción que delega a la vista dependiendo de la entrada del usuario, es manejada por el framework mismo siguiendo el urlconf y llamando a la función apropiada de Python para la URL obtenida.</p>

<p>El archivo models.py contiene una descripción de la tabla de la base de datos, como una clase Python. A esto se lo llama el modelo. Usando esta clase se pueden crear, buscar, actualizar y borrar entradas de tu base de datos usando código Python sencillo en lugar de escribir declaraciones SQL repetitivas.</p>
<p>    El archivo views.py contiene la lógica de la página, en la función latest_books(). A esta función se la denomina vista.</p>
<p>    El archivo urls.py especifica qué vista es llamada según el patrón URL. En este caso, la URL /latest/ será manejada por la función latest_books().
    El archivo latest_books.html es una plantilla HTML que describe el diseño de la página.
</p>

**_Originalmente Django no poseía la capacidad de manejar constraints, sino solo validaciones a nivel de controlador. Un ticket fue abierto por los desarrolladores para añadir esta funcionalidad, y luego de alrededor de 9 años, la misma fue añadida en la versión 2.2 de Django (Abril 2019), por lo que en el presente manual se encomienda a los usuarios al uso de una versión superior_**



![MVC aplicado en Django](https://user-images.githubusercontent.com/12601431/72821277-add4c080-3c46-11ea-95c3-98ecb4a667f8.png)


