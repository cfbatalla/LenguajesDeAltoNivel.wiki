**Caso de Estudio I**  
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

```js
const conexion = require("../conexion")
module.exports = {
    async insertar(nombre, apellido) {
        let resultados = await conexion.query(`insert into tb_user
        (username
        ,firstname
        ,lastname
        ,email)
        values
        ($1, $2,$3,$4)`, [username, firstname, lastname, email]);
        return resultados;
    },
    async obtener() {
        const resultados = await conexion.query("select id, firstname, lastname from tb_user");
        return resultados.rows;
    },
    async obtenerPorId(id) {
        const resultados = await conexion.query(`select id, firstname, lastname from tb_user where id = $1`, [id]);
        return resultados.rows[0];
    },
    async actualizar(id, nombre, apellido) {
        const resultados = conexion.query(`update tb_user
        set firstname = $1,
        lastname = $2,
        where id = $3`, [firstname, lastname, id]);
        return resultados;
    },
    async eliminar(id) {
        const resultados = conexion.query(`delete from tb_user where id = $1`, [id]);
        return resultados;
    },
}
```


#### Base de Datos

aqui van las consideraciones al escoger un db. Como se ajusta al mvc

##### Escenario demostrativo PG

aqui vas a colocar escenario demostrativo en PG donde se hagan validaciones que preserven la integridad del modelo. Para esto, debes crear unas tablas y crear unos DOMAINS asociado a esas tablas, con algun sistema de control de estudio como cumlaude. debes incluir un MER de esas hipotetica DB para ilustrarlo mejor. Como en consideraciones, colocaste que el idioma es ingles, los nombres de las tablas seran en ingles.

##### Validaciones para proteger la Funcionalidad en el Modelo

######  Constraint:

especificacion tecnica de la creacion de la tabla y su constraint:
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
    usuariosModel
        .obtener()
        .then(usuarios => {
            res.render("usuarios/ver", {
                usuarios: usuarios,
            });
        })
        .catch(err => {
            return res.status(500).send("Error obteniendo usuarios");
        });

});
router.get('/agregar', function (req, res, next) {
    res.render("usuarios/agregar");
});
router.post('/insertar', function (req, res, next) {

    const { firstname, lastname } = req.body;
    if (!firstname || !lastname) {
        return res.status(500).send("No hay firstname o lastname");
    }

    usuariosModel
        .insertar(firstname, lastname)
        .then(idUsuarioInsertado => {
            res.redirect("/usuarios");
        })
        .catch(err => {
            return res.status(500).send("Error insertando usuario");
        });
});
router.get('/eliminar/:id', function (req, res, next) {
    usuariosModel
        .eliminar(req.params.id)
        .then(() => {
            res.redirect("/usuarios");
        })
        .catch(err => {
            return res.status(500).send("Error eliminando");
        });
});
router.get('/editar/:id', function (req, res, next) {
    usuariosModel
        .obtenerPorId(req.params.id)
        .then(usuario => {
            if (usuario) {
                res.render("usuarios/editar", {
                    usuario: usuario,
                });
            } else {
                return res.status(500).send("No existe usuario con ese id");
            }
        })
        .catch(err => {
            return res.status(500).send("Error obteniendo usuario");
        });
});
router.post('/actualizar/', function (req, res, next) {

    const { id, firstname, lastname } = req.body;
    if (!firstname || !lastname || !id) {
        return res.status(500).send("No hay suficientes datos");
    }
    usuariosModel
        .actualizar(id, firstname, lastname)
        .then(() => {
            res.redirect("/usuarios");
        })
        .catch(err => {
            return res.status(500).send("Error actualizando el usuario");
        });
});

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