# **Manual de Ingeniería de Software en la aplicación de la arquitectura MVC para el Desarrollo de Aplicaciones Web**

<section>

## 7 Modelo

<section>

### 7.1 DB

aqui van las consideraciones al escoger un db. Como se ajusta al mvc

##### Escenario demostrativo PG

aqui vas a colocar escenario demostrativo en PG donde se hagan validaciones que preserven la integridad del modelo. Para esto, debes crear unas tablas y crear unos DOMAINS asociado a esas tablas, con algun sistema de control de estudio como cumlaude. debes incluir un MER de esas hipotetica DB para ilustrarlo mejor. Como en consideraciones, colocaste que el idioma es ingles, los nombres de las tablas seran en ingles.

#### 7.1.1 Validaciones para proteger la Funcionalidad en el Modelo

##### 7.1.1.2 Constraint:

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


##### 7.1.1.3 Trigger:

especificacion tecnica del trigger:

<pre> CREATE TRIGGER trValidaCorreo
 BEFORE INSERT ON tb_user
 FOR EACH ROW EXECUTE PROCEDURE validaCorreo();
 </pre>

<pre> CREATE OR REPLACE FUNCTION validaCorreo() RETURNS trigger AS $
 BEGIN
 IF NEW.email ~* '^[A-Za-z0-9._%-]+@gmail.com+/pre> OR NEW.email ~* '^[A-Za-z0-9._%-]+@ucla.edu.ve+/pre>
 THEN
 ELSE RAISE EXCEPTION 'Solo son permitidos correos ucla.edu.ve o gmail.com';
 END IF;
 RETURN NEW;
 END;
 $ LANGUAGE plpgsql SECURITY DEFINER;
 </pre>

##### 7.1.1.4 Dominio:

<pre> CREATE EXTENSION citext;
 CREATE DOMAIN **dm_email** AS citext
 CHECK(
 VALUE ~* '^[A-Za-z0-9._%-]+@gmail.com+/pre>
 OR ~* '^[A-Za-z0-9._%-]+@ucla.edu.ve+/pre>
 );
 </pre>

<pre> CREATE TABLE tb_user (
 id serial primary key
 ,deleted smallint
 ,suspended smallint
 ,username varchar(30)
 ,firstname varchar(100) not null
 ,lastname varchar(100) not null
 ,email **dm_email**
 );
 </pre>

<pre> db_lenguajesaltonivel_demo=# SELECT 'lenguajesdealtonivel@gmail.com'::**dm_email**;
 dm_email
 --------------------------------
 lenguajesdealtonivel@gmail.com
 (1 row)
 </pre>

<pre> db_lenguajesaltonivel_demo=# SELECT 'lenguajesdealtonivel@gmail'::**dm_email**;
 ERROR: value for domain **dm_email** violates check constraint "dm_email_check"
 </pre>

<pre> INSERT INTO "db_lenguajesaltonivel_demo"."public"."tb_user" (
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
 </pre>

</section>

<section>

### 7.2 Framework

aqui van las consideraciones del framework

</section>

aqui van las consideraciones al escoger un db. Como se ajusta al mvc

<pre> const pg = require('pg')
 const conString = "postgres://db_usr:pwd@serverName/db_lenguajesaltonivel_demo"
 pg.connect(conString, (err, client) => {
 client.query("SELECT * FROM tb_user", (err, res) => {
 //en res.rows esta el arreglo que contiene los regs. del query
 })
 })
 </pre>

</section>
