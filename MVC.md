<p>Es un patrón de arquitectura de software orientado a la modularización y medularización, que originalmente define 3 capas:</p>

<p>Modelo: Implementa la lógica de negocio, así, se encarga de los datos, ordenando, procesando, validando y realizando cualquier manipulación de los mismos.</p>

<p>Controlador: es la capa que gestiona las peticiones de los usuarios. Responde a la información con la ayuda del modelo, que entrega los datos, y a la vista, que entrega el formato de presentación.</p>

<p>Vista: Es el conjunto de clases que se encargan de formatear y mostrar la información contenida en el modelo.</p>

> Este paradigma fue introducido en los 70 por Tiygrv Reenskoug para enfrentar las necesidades que surgían en el desarrollo, ya que para el momento existía una gran mezcla de procesos, que daban origen a aquello conocido popularmente como “código espagueti”.

![MVC aplicado en Django](https://user-images.githubusercontent.com/59874907/72783265-61fd2980-3bfc-11ea-831e-9c3d6bd94dea.png)
