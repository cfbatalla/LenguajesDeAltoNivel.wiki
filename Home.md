# **Manual de Ingeniería de Software en la aplicación de la arquitectura MVC para el Desarrollo de Aplicaciones Web**

<section>

## 1 Objetivos Generales:

Proveer al DCyT metodologÃ­a para el desarrollo de aplicaciones web en la arquitectura MVC

</section>

<section>

## 2 Objetivos Específicos

*   Listar las etapas y procedimientos necesarios para la ejecución exitosa de un proyecto de desarrollo web con metodología OOP.
*   Listar los instrumentos necesarios para el apoyo en c/u de las etapas del punto anterior.

![test_Image](https://cfbv.neocities.org/images/manual_01_mapaconceptual.jpeg)

</section>

<section>

## 3 Integrantes

<table>

<tbody>

<tr>

<td>Carlos F. Batalla</td>

<td>Ing. en Informatica de la Universidad Centroccidental Lisandro Alvarado con experiencia en desarrollo en los lenguajes de programación ABAP,C# y SQL para PostgreSQL y SQL Server. Experiencia en administración de sistemas Linux y ambientes de virtualización.</td>

</tr>

<tr>

<td>Fidel Palma</td>

<td>Ingeniero Electrónico: Mención Comunicaciones. Especialista de Telecom, trabaja en el área de Redes y Telefonía IP, actualmente está encargado de gestionar la seguridad de redes y la conectividad entre sitios usando tecnología de Fortinet, Mikrotik y Ubiquiti. Actualmente adquiriendo responsabilidad en el área de gestión de servidores virtualizados con XenServer y Servicios Cloud, utilizando Docker y AWS.;</td>

</tr>

<tr>

<td>Yimi Rosendo</td>

<td>Ingeniero en informática, Especialista en Gerencia de Telecomunicaciones, he trabajado más en el área de redes, he desarrollado pocas aplicaciones web, un sistema de control de estudio para una escuela de postgrado de la Universidad Militar Bolivariana y un sistema registro y control de personal militar, desarrollo con el servidor Apache, PHP, PHP MY ADMIN.</td>

</tr>

<tr>

<td>Ivan Puertas</td>

<td>Ingeniero Electrónico mención control, trabajé en programación de PLC y sistemas SCADA. He sido docente de las siguientes cátedras: Sistemas de control, Laboratorio de Instrumentación Industrial, sistemas digitales I y II, y Electrónica. He trabajado también en el área de soporte técnico. Actualmente mi interés se centra en la elaboración de prototipos con la plataforma Arduino y en Phyton como lenguaje de desarrollo. Adicionalmente trabajo en otra área distinta de la ingeniería como docente Investigador en el área cultural, con una maestría en educación por parte de la Universidad Experimental Rómulo Gallegos, siendo facilitador y asesor en cursos de licenciatura y especialización.</td>

</tr>

</tbody>

</table>

</section>

<section>

## 4 Conceptos

### MVC:

Es un patrón de arquitectura de software orientado a la modularización y medularización, que originalmente define 3 capas:

*   Modelo: Implementa la lógica de negocio, así, se encarga de los datos, ordenando, procesando, validando y realizando cualquier manipulación de los mismos.
*   Controlador: es la capa que gestiona las peticiones de los usuarios. Responde a la información con la ayuda del modelo, que entrega los datos, y a la vista, que entrega el formato de presentación.
*   Vista: Es el conjunto de clases que se encargan de formatear y mostrar la información contenida en el modelo.  
    Este paradigma fue introducido en los 70 por Tiygrv Reenskoug para enfrentar las necesidades que surgían en el desarrollo, ya que para el momento existía una gran mezcla de procesos, que daban origen a aquello conocido popularmente como “código espagueti”. Fuentes: Varias

### IDEs:

Entorno de Desarrollo Integrado, por sus siglas en inglés, es una aplicación que proporciona servicios que permiten facilitar el trabajo de desarrollo de software.  
Usualmente el IDE consiste en un editor de código fuente, un compilador (o intérprete) y un depurador. Muchos IDE modernos cuentan también con un navegador de clases, buscador de objetos y un diagrama de jerarquía de clases, para desarrollo POO. Fuente: Wikipedia

### Frontend:

Es la parte de un sitio web que interactúa con los usuarios, por eso se dice que está del lado del cliente. Fuente: Platzi.com

### Backend:

 es la parte que se conecta con la base de datos y el servidor que utiliza dicho sitio web, esto es invisible para el usuario y allí decimos que funciona del lado del servidor. Fuente: Platzi.

### An Object-Oriented Architectural Pattern

### The Client-Server Architectural Pattern

### Dominio:

### DBMS:

Un sistema manejador de bases de datos o DataBase Management System (DBMS) son aplicaciones cuya función es servir de interfaz entre la base de datos, el usuario y las distintas aplicaciones utilizadas. Fuente: Clases

</section>

<section>

## 5 Consideraciones

aqui debe ir la definicion del lenguaje: Ingles

11/22/19, 09:03 *QUIERE DECIR* que todas las variables y entidades dentro de la codificación se definen *EN INGLÉS*

</section>

<section>

## 6 Escenario

Se debe desarrollar un sistema de registro académico, cuyos usuarios, según el contexto, podrán tener la condición de alumnos y/o profesores. El contexto será la materia en la que dicho usuario estara relacionado. Esta entidad estara representada en el sistema y tendra las propiedades y los estados de un aula real. El backend de dicho sistema será una API desarrollada en Nodejs.

### 6.1 Reglas De Negocio

<table>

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

<section>

## 8 Controlador

</section>

<section>

## 9 Vista

</section>

### 4.5 Pruebas

En la etapa de /testing/ es importante apuntar a la automatización de las pruebas, ya que a medida que un sistema va a creciendo, se hará insostenible el /testing/ manual.

Es necesario entonces que utilizar un framework con el que hacer un código de automatización que sea estable, mantenible y reusable.

<table><colgroup><col><col><col><col><col><col><col><col><col></colgroup>

<tbody>

<tr>

<td>

Características

</td>

</tr>

<tr>

<td>

Framework

</td>

<td>

Lenguajes

</td>

<td>

Integración

</td>

<td>

Comunidad

</td>

<td>

Documentación

</td>

<td>

Licencia

</td>

<td>

Actualizado

</td>

<td>

Ejemplos de Uso

</td>

</tr>

<tr>

<td>

Selenium

</td>

<td>

Java, C#, Ruby, Groovy, Perl, PHP, Python

</td>

<td>

-

</td>

<td>

Si

</td>

<td>

Si

</td>

<td>

Apache

</td>

<td>

Si

</td>

<td>

Ejecutar scripts que actúen como un usuario, para abrir ventanas e ingresar datos

</td>

</tr>

<tr>

<td>

Jmeter

</td>

<td>

Java, NodeJS, PHP, ASP.NET

</td>

<td>

-

</td>

<td>

Si

</td>

<td>

Si

</td>

<td>

Open source

</td>

<td>

Si

</td>

<td>

Pruebas de estrés

</td>

</tr>

<tr>

<td>

Junit

</td>

<td>

Java

</td>

<td>

-

</td>

<td>

Si

</td>

<td>

Si

</td>

<td>

CPL

</td>

<td>

Si

</td>

<td>

Probar los métodos de las clases, pasándo parámetros y confirmando que el resultado sea el esperado

</td>

</tr>

<tr>

<td>

REST Assured

</td>

<td>

Ruby, Groovy, Python, .Net

</td>

<td>

-

</td>

<td>

Si

</td>

<td>

Si

</td>

<td>

Apache

</td>

<td>

Si

</td>

<td>

Test que crean una interacción con el endpoint http

</td>

</tr>

<tr>

<td>

Spock

</td>

<td>

Java, Groovy

</td>

<td>

-

</td>

<td>

Si

</td>

<td>

Si

</td>

<td>

Apache

</td>

<td>

Si

</td>

<td>

Test orientados a BDD, alta compatibilidad por estar basado en Junit

</td>

</tr>

</tbody>

</table>