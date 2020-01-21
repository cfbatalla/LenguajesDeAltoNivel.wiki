<p>Django es un framework en python, que se caracteriza por estar hecho para un rápido desarrollo, por su orientación MVC</p>


<p>El archivo models.py contiene una descripción de la tabla de la base de datos, como una clase Python. A esto se lo llama el modelo. Usando esta clase se pueden crear, buscar, actualizar y borrar entradas de tu base de datos usando código Python sencillo en lugar de escribir declaraciones SQL repetitivas.</p>
<p>    El archivo views.py contiene la lógica de la página, en la función latest_books(). A esta función se la denomina vista.</p>
<p>    El archivo urls.py especifica qué vista es llamada según el patrón URL. En este caso, la URL /latest/ será manejada por la función latest_books().
    El archivo latest_books.html es una plantilla HTML que describe el diseño de la página.
</p>
![Esquema Django](https://github.com/cfbatalla/LenguajesDeAltoNivel/blob/master/DjangoMozilla.png)