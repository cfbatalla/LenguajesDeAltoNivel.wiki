**Caso de Estudio 1**  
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

### Modelo
El Modelo es donde toda la lógica del negocio se ejecuta.  La manera de asegurarse que esta se respete, es ejecutandola desde la parte más medular del Modelo, la Base de Datos.  En este ejemplo estamos implementando tres formas distintas de seguir la lógica del negocio en Postgresql: definición de las restricciones en la creacióm de tablas (constraint), triggers y dominios.

######  Constraint:
Las restricciones que se imponen a las columnas de una tabla previenen la introduccion de datos invalidos que violen la logica de negocio. 
Constraint:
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
especificacion tecnica del trigger:

```sql
CREATE TRIGGER trValidaCorreo
 BEFORE INSERT ON tb_user
 FOR EACH ROW EXECUTE PROCEDURE validaCorreo();
 ```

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

######  Dominio:

```sql
 CREATE EXTENSION citext;
    
        CREATE DOMAIN dm_email AS citext
        CHECK(
           VALUE ~* '^[A-Za-z0-9._%-]+@gmail.com+$' 
           OR ~* '^[A-Za-z0-9._%-]+@ucla.edu.ve+$' 
           );
```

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

</section>
iolen la logica de negocio. 


```js
const conexion = require("../conexion")
module.exports = {

    async insertar(username, nombre, apellido, correo) {
        let resultados = await conexion.query(`INSERT INTO "db_lenguajesaltonivel_demo"."public"."tb_user" (            
            username
            ,firstname
            ,lastname
            ,email
            )
            VALUES
            ($1,$2,$3,$4)`, [username, nombre, apellido, correo]);
        return resultados;
    }
    , async obtener() {
        const resultados = await conexion.query("select username, firstname, lastname, email from tb_user");
        return resultados.rows;
    }
}
```


#### Base de Datos

aqui van las consideraciones al escoger un db. Como se ajusta al mvc



##### Validaciones para proteger la Funcionalidad en el Modelo


<section>

### Framework

aqui van las consideraciones del framework

</section>

aqui van las consideraciones al escoger un db. Como se ajusta al mvc

```js
 const pg = require('pg')
 const conString = "postgres://db_usr:pwd@serverName/db_lenguajesaltonivel_demo"
 pg.connect(conString, (err, client) => {
 client.query("SELECT * FROM tb_user", (err, res) => {
 //en res.rows esta el arreglo que contiene los regs. del query
 })
 })
```

</section>

### Controlador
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
            return res.status(500).send("Error insertando producto");
        });
}
);

module.exports = router;
```
### Vista

```html
<%- include("../header"); %>
<div class="col-12">
    <h1>Agregar usuario</h1>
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
            <button class="btn btn-success">Guardar</button>
            &nbsp;<a href="/usuarios" class="btn btn-primary">Volver</a>
        </div>
    </form>
</div>
<%- include("../footer"); %>
```