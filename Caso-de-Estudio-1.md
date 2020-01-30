[Principal](Home)>[Casos de Estudio](Casos-de-Estudio)>[Caso de Estudio 1](https://github.com/cfbatalla/LenguajesDeAltoNivel/wiki/Caso-de-Estudio-1)

## SisControlDeEstudios
Se debe desarrollar un sistema de registro académico, cuyos usuarios, según el contexto, podrán tener la condición de alumnos y/o profesores. El contexto será la materia en la que dicho usuario estara relacionado. Esta entidad estara representada en el sistema y tendrá las propiedades y los estados de un aula real. El backend de dicho sistema será una aplicación sobre el patrón desarrollada en Nodejs.

<section id="6 Escenario">

### Reglas De Negocio

<table class="table table-sm table-bordered table-striped">

<tbody>

<tr>

<td>REGLAS DE NEGOCIO</td>

<td>DESCRIPCIÓN</td>

</tr>

<tr>

<td>Username:</td>

<td>Solo se aceptarán caracteres numéricos correspodientes al nro. de cédula del usuario</td>

</tr>

<tr>

<td>Correo electrónico:</td>

<td>Solo se aceptarán dominios gmail y ucla.edu.ve</td>

</tr>

</tbody>

</table>

</section>

***

### Modelo
El Modelo es donde toda la lógica del negocio se ejecuta.  La manera de asegurarse que esta se respete, es ejecutandola desde la parte más medular del Modelo, la Base de Datos.  En este Caso de Estudio estamos implementando tres formas distintas de seguir la lógica del negocio en Postgresql: definición de las restricciones en la creacióm de tablas (constraint), triggers y dominios.

##### Validaciones para proteger la Funcionalidad en el Modelo

######  Constraint:
Las restricciones que se imponen a las columnas de una tabla previenen la introducción de datos inválidos que violen la lógica de negocio. De esta forma, crearíamos nuestra tabla de usuarios asi:
```sql
CREATE TABLE tb_user (
          id serial PRIMARY KEY
          ,deleted SMALLINT 
          ,suspended SMALLINT
          ,username VARCHAR(30)
          ,firstname VARCHAR(100) not null
          ,lastname VARCHAR(100) not null
          ,email VARCHAR(100)
          ,CHECK (deleted <1)
          ,CHECK (suspended <1)  
        );
```
###### Trigger:
Un trigger es una función que se ejecuta cuando una acción específica ocurre en la Base de Datos.  En este caso, crearemos un trigger que arroje una excepción cuando traten de almacenarse datos en el modelo que no respeten la lógica del negocio.   

```sql
CREATE TRIGGER trValidaCorreo
 BEFORE INSERT ON tb_user
 FOR EACH ROW EXECUTE PROCEDURE validaCorreo();
 ```
Definimos el trigger trValidaCorreo para que actue sobre nuestra tabla tb_user, antes de la inserción invocando la función que definimos a continuación: 
```sql
CREATE OR REPLACE FUNCTION validaCorreo() RETURNS trigger AS $$ 
          BEGIN 
           IF NEW.email ~* '^[A-Za-z0-9._%-]+@gmail.com+$' OR NEW.email ~* '^[A-Za-z0-9._%-]+@ucla.edu.ve+$' 
            THEN 
            ELSE RAISE EXCEPTION 'Solo son permitidos correos ucla.edu.ve o gmail.com'; 
           END IF; 
          RETURN NEW; 
          END; 
         $$ LANGUAGE plpgsql SECURITY DEFINER; 
 ```
validaCorreo() valida que la entrada cumpla la lógica de negocio.
> RECOMENDACIÓN: El uso de triggers para esta función puede ralentizar el rendimiento del sistema cuando se hacen inserciones por lotes. Se recomienda su uso solo para tablas de administración del sistema y no tablas de usuario.
>
######  Dominio:
El dominio de datos se refiere al conjunto de valores que un elemento de datos puede acceder.  Estos valores estan definidos en el [diccionario de datos](https://github.com/cfbatalla/LenguajesDeAltoNivel/wiki/Conceptos#diccionario-de-datos).  En nuestro caso de Estudio, vamos a crear un dominio que usaremos en la definición de la tabla tb_user. 
```sql
 CREATE EXTENSION citext;
        CREATE DOMAIN dm_email AS citext
        CHECK(
           VALUE ~* '^[A-Za-z0-9._%-]+@gmail.com+$' 
           OR ~* '^[A-Za-z0-9._%-]+@ucla.edu.ve+$' 
           );
```
Postgresql ofrece un mecanismo para probar dominios. 
```sql
db_lenguajesaltonivel_demo=# SELECT 'lenguajesdealtonivel@gmail.com'::**dm_email**;
 dm_email
 --------------------------------
 lenguajesdealtonivel@gmail.com
 (1 row)
```

```sql
 db_lenguajesaltonivel_demo=# SELECT 'lenguajesdealtonivel@gmail'::**dm_email**;
 ERROR: value for domain **dm_email** violates check constraint "dm_email_check"
```
Luego, asignamos este dominio al campo de la tabla sujeto a validación.  
```sql
 CREATE TABLE tb_user (
 id serial primary key
 ,deleted smallint
 ,suspended smallint
 ,username varchar(30)
 ,firstname varchar(100) not null
 ,lastname varchar(100) not null
 ,email **dm_email**
 );
```
Hacemos una prueba final, con un query de inserción con datos que esten fuera del [diccionario de datos](https://github.com/cfbatalla/LenguajesDeAltoNivel/wiki/Conceptos#diccionario-de-datos).
```sql
 INSERT INTO "db_lenguajesaltonivel_demo"."public"."tb_user" (
 deleted
 ,suspended
 ,username
 ,firstname
 ,lastname
 ,email
 )
 VALUES
 (
 0
 ,0
 ,'15598676'
 ,'Carlos'
 ,'Batalla'
 ,'carlos@.com'
 );
 ERROR: value for domain **dm_email** violates check constraint "dm_email_check"
```
Definimos la función 'INSERTAR' a la que llamaremos desde Node.js.
```sql
CREATE OR REPLACE FUNCTION INSERTAR(username varchar(30), nombre varchar(100), apellido varchar(100), correo varchar(100))
LANGUAGE SQL
AS $$
BEGIN
INSERT INTO "db_lenguajesaltonivel_demo"."public"."tb_user" (     
            username
            ,firstname
            ,lastname
            ,email
            )
            VALUES(username, nombre, apellido, correo)
END;
$$ LANGUAGE plpgsql SECURITY DEFINER; 
```

De esta forma, cerramos la inserción de valores a los definidos en la lógica de negocio y el [diccionario de datos](https://github.com/cfbatalla/LenguajesDeAltoNivel/wiki/Conceptos#diccionario-de-datos) desde el Modelo en la Base de Datos.
</section>
 
> RECOMENDACIÓN: La consola de Postgresql es excelente, pero junto a [pgAdmin](https://www.pgadmin.org/)
las capacidades de administración y desarrollo del equipo técnico serán potenciadas ampliamente. Es una herramienta visual y agnóstica de arquitectura que brinda accesos rápidos y efectivos a todas las instancias de Bases de Datos de su servidor Postgresql.

> Desde Visual Studio Code, puede utilizar la extensión [SQL Tools](https://marketplace.visualstudio.com/items?itemName=mtxr.sqltools). Esta herramienta visual permite la conexión y visualización de tablas, funciones y esquemas de una instancia Postgresql.


Ahora, vamos a implementar el código en Node.js del Modelo.  Postgresql no es una Base de Datos con orientación a [Objetos Object Oriented Database OODB](https://www.c-sharpcorner.com/article/what-are-object-oriented-databases-and-their-advantages2/), pero podemos acercar el diseño del sistema  
a ese paradigma. Entonces, el Modelo ofrecerá los métodos necesarios para operar en la Base de Datos como si fuera su interfaz.  En un objeto, solo se puede acceder a los datos a través de la interfaz de usuario.  Así, tenemos el código de los métodos 'obtener' e 'insertar'.  Es opcional programar la lógica del negocio aquí por que ya esta en las tablas, funciones, triggers y dominios de la base de datos.  En situaciones más complejas, requeriremos métodos que traten los datos más ampliamente, pero la lógica del negocio reside en nuestra Base de Datos. 

```js
const conexion = require("../conexion")
module.exports = {
    async insertar(username, nombre, apellido, correo) {
        let resultados = await conexion.query(`SELECT "INSERTAR"($1,$2,$3,$4);`,[username, nombre, apellido, correo]);
        return resultados;
    }
    , async obtener() {
        const resultados = await conexion.query("select username, firstname, lastname, email from tb_user");
        return resultados.rows;
    }
}
```
Incluimos el módulo 'conexion' donde se encuentran las credenciales de accceso a Postgresql e invocamos las funciones previamente programadas.

> RECOMENDACIÓN: En el query de inserción estamos haciendo uso de los placeholders ($1, $2 etc.) para el paso de parámetros y así separar la lógica del query y los datos.  Esto se llama, queries parametrizados y es una técnica para evitar la [inyección SQL](https://medium.com/@chawdamrunal/sql-injection-a400c8fe82f).  
>

</section>

***

### Controlador
Para implementar las funciones del controlador usaremos el framework de JavaScript del lado del servidor: [express](https://expressjs.com/). 
Express nos proveerá de sus funciones como enrutador, al ayudarnos a fijar como el sistema responde a las peticiones del usuario desde la URI a algún método HTTP en particular (GET o POST). Al mismo tiempo, el controlador accede a los métodos del Modelo a través de usuariosModel.  Entonces, express va a renderizar las vistas y a pasar los datos al Modelo.
Cada ruta puede tener una o varias funciones handler las cuales se ejecutarán cuando una determinada ruta sea tipeada o linkeada. En el código de ejemplo se muestran las rutas '/' e '/insertar'.

```js
const express = require('express');
const router = express.Router();

const usuariosModel = require("../models/usuarios");

router.get('/', function (req, res, next) {
    usuariosModel.obtener().then(usuarios => {
        res.render("usuarios/ver", {
            usuarios: usuarios,
        });
    })
        .catch(err => {
            return res.status(500).send("Error obteniendo usuarios");
        });
});

router.post('/insertar', function (req, res, next) {
    usuariosModel.insertar(username, nombre, apellido, correo).then(
        idUsuarioInsertado => {
            res.redirect("/usuarios");
        }
    )
        .catch(err => {
            return res.status(500).send("Error insertando usuarios");
        });
}
);

module.exports = router;
```
> RECOMENDACIÓN: Express se convirtió por mucho tiempo en el estandard de facto para implementar una aplicación web con node.js; al punto de formar [MEAN](https://platzi.com/blog/que-es-mean-full-stack-javascript/) y [MERN](https://platzi.com/blog/que-es-mern-stack-javascript/), stacks muy difundidos en las aplicaciones web full javascript.  Explore alternativas. Han surgido propuestas que amplian las funciones de Express como [Fastify](https://www.fastify.io/) o que dan prioridad al rendimiento como [Koa](https://koajs.com/) y [Restify](http://restify.com/).
>
***

### Vista
Las vistas fueron creadas con [EJS Embedded JavaScript templating](https://ejs.co/). EJS permite ejecutar el código del servidor y acceder a sus variables desde html, usando " <% " como etiqueta de inicio y " %> " como etiqueta final, las variables pasadas como parámetros de render pueden accederse usando <%=nombre_de_la_var%>.
Entonces, tenemos la primera vista index.ejs como página raiz e insertar.ejs para agregar un usuario, que es el ejemplo que mostramos aqui.
```html
<%- include("../header"); %>
<div class="col-12">
    <h1>Insertar usuario</h1>
    <form method="post" action="/usuarios/insertar">
        <div class="form-group">
            <label for="nombre">Nombre</label>
            <input required id="nombre" placeholder="Nombre del usuario" class="form-control" type="text"
                name="firstname">
        </div>
        <div class="form-group">
            <label for="lastname">Apellido</label>
            <input required id="lastname" placeholder="apellido del usuario" class="form-control" type="number"
                name="lastname">
        </div>
        <div class="form-group">
            <button class="btn btn-success">Insertar</button>
            &nbsp;<a href="/usuarios" class="btn btn-primary">Volver</a>
        </div>
    </form>
</div>
<%- include("../footer"); %>
```