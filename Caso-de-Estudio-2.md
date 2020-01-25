[Principal](Home)=>[Casos de Estudio](Casos-de-Estudio) ==> [Caso de Estudio 2](https://github.com/cfbatalla/LenguajesDeAltoNivel/wiki/Caso-de-Estudio-2)
<section>

## Escenario

<p>Se decidió usar una aplicación de reservación de mesas de restaurantes realizada por el usuario vtempest y publicada en github, que funciona como ejemplo de separación MVC. En el que usa Bootstrap y JQuery en el FrontEnd y una demostraación de Creación, Lectura, Actualización y Borrado para cada objeto. </p>

### Reglas De Negocio

<table>

<tbody>

<tr>

<td>REGLAS DE NEGOCIO</td>

<td>DESCRIPCIÓN</td>

</tr>

<tr>

<td>Precio</td>

<td>El precio de la reservación no puede ser menor a cero (0).</td>

</tr>

</tbody>

</table>

</section>

<section>
Settings.py

En este archivo se realizan las configuraciones de conexión con la base de datos

` DATABASES = {
    'default': {
      'ENGINE': 'django.db.backends.mysql', 
      'NAME': 'DB_NAME',
      'USER': 'DB_USER',
      'PASSWORD': 'DB_PASSWORD',
      'HOST': 'localhost',   
      'PORT': '3306',
    }
  }`

en `
STATIC_URL = '/static/'`
se define donde se encontrarán las rutas "estáticas".

en la documentación de Django ejemplifican el uso de constraints, las cuales están definidas en django.db.models.constraints, pero por comodidad son importadas en django.db.models. Esta funcionalidad fue añadida en la versión 2.2 de Django, liberada en 2019, luego de 9 años de espera con un ticket abierto.

La convención estándar allí es usar `from django.db import models` y referirse a las constraints como `models.<Foo>Constraint`

</section>
