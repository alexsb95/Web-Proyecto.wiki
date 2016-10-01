Instituto Tecnológico de Costa Rica
Escuela de Ingeniería en Computación
Electiva IC-8016

Proyecto 1
Diseño del Sitio
Desarrollo del Sitio Web de una organización

II Semestre 2016


# a. Mapa del Sitio

A continuación se presenta el mapa del sitio web a desarrollar:

![Mapa del Sitio](https://s5.postimg.org/az6gmnj13/Sitemap.jpg)


# b. Diseño Gráfico del sitio
## b.1 Formato para las páginas

## b.2 Estándares de Diseño


El equipo de desarrollo del proyecto ha establecido ciertas normas que se deberán cumplir para el diseño de la página, por lo cual a continuación se encontrará la lista de esos estándares a cumplir una vez implementada la página.

* Cumplimiento de requerimientos: La página deberá cumplir con todas las funciones que los requerimientos demandan correctamente.

* Interfaz adecuada: En el caso de la interfaz deberá ser amigable con el usuario, esto para que la experiencia de uso sea la mejor.

* HTML + CSS: Para desarrollo del sitio web, se estará utilizando HTML acompañado de CSS en la parte de diseño del sitio. 

* Navegabilidad de la página: Se espera que la la fluidez del sitio web al cargar las páginas sea a la óptima para brindar una experiencia de uso agradable con el usuario.

* Variedad de buscadores: Se espera que el sitio web no tenga problema alguno para poder cargar en los distintos buscadores que los usuarios tienen a disposición, esto con el fin de que no intervenga en la experiencia y se accesible a muchos usuarios.

* Accesible a tecnologías: Se espera que el sitio esté habilitado para la gran cantidad de aparatos electrónicos donde se pueda realizar una búsqueda en la web, y este tenga el mismo rendimiento

* Idioma: Al ser de uso interno en el país, el sitio web será desarrollado en Español.

* Experiencia del Usuario: La sencillez del sistema será fundamental para la experiencia del usuario, pues el sitio deberá ser práctico para todas las personas.

* Peso de las páginas: Para el desarrollo de las diferentes páginas del sitio web se espera que el peso de estas, sea el adecuado y no instruya en la experiencia del usuario. Por lo que el uso de archivos audiovisuales será mesurado para el sitio.

* Mapa de Sitio: Se espera que la navegación en el sitio sea sencillo tanto para el usuario como para los administradores, esto se verá reflejado en el rendimiento del sitio y en la experiencia del usuario.


# c. Especificación de cada página
De manera detallada veremos cada una de las páginas web del proyecto realizado para la organización de AIESEC.

### Paginas miembros de AIESEC

Las páginas de los miembros que conforman la organización AIESEC son:

### 1. Página de Log in
Esta página será la página donde los miembros de AIESEC ingresaran por medio de un usuario y Contraseña, esta página solamente será mostrada para estos miembros.
[![1.png](https://s3.postimg.org/smdr6xcvn/image.png)](https://postimg.org/image/5xok7cvhr/)

### 2. Lista de Entrevistas
Esta será la página donde se mostraran el listado de entrevistas pendientes por los miembros de AIESEC. Cada ítem de la lista tendrá la información de la entrevista.
[![2.png](https://s17.postimg.org/qco0c59lb/image.png)](https://postimg.org/image/tw9y1ycaz/)

### 3. Perfil y Citas
Cada uno de los miembros de AIESEC contara con un perfil personal, con la información de nombre, correo electrónico y número de teléfono. Además esta misma página contara con la funcionalidad de mostrar un calendario en el cual se elegirá cuáles son los días y horas que el entrevistador (Miembro de AIESEC) puede realizar las entrevistas de los usuarios que quieran realizar el voluntariado.
[![3.png](https://s16.postimg.org/4bsbhnrat/image.png)](https://postimg.org/image/ovx5g571t/)

### 4. Edición de Perfil
Esta otra página será la encargada de poder modificar la información personal del miembro de AIESEC, con lo que se contara con espacios editables en la información.
[![4.png](https://s17.postimg.org/fygfeiba7/image.png)](https://postimg.org/image/49cfqjkbf/)

### Paginas Usuarios

Las páginas para usuarios comunes y que darán mayor uso a la página web son:

### 1. Página de ingreso
Esta página será mostrada a los usuarios que quieran realizar una cita con un miembro de AIESEC, por lo tanto para poder ingresar a las horas de citas deberán de ingresar sus datos personales (Solamente nombre completo y correo electrónico).
[![5.png](https://s11.postimg.org/f5hdbpz77/image.png)](https://postimg.org/image/psb6h57cf/)

### 2. Citas
Esta página mostrara un calendario de citas en el cual los usuarios que desean realizar la cita con un miembro de AIESEC solamente deben de elegir la hora y el día que se marcan como disponibles en el calendario,  a su vez esta página indicara cuales son los horarios no disponibles.
[![6.png](https://s13.postimg.org/gw7zex2av/image.png)](https://postimg.org/image/ftxswdjhf/)

### 3. Mensaje de confirmación
Esta página será la que le muestre al usuario que se ha podido agendar con éxito el horario establecido por el usuario. Además se mostrara información de importancia para el usuario, como el nombre, correo electrónico y número de teléfono del entrevistador (Miembro de AIESEC) y la fecha establecida de la entrevista.
[![7.png](https://s10.postimg.org/e7eqx1up5/image.png)](https://postimg.org/image/uv68zjpgl/)

# d. Especificación de otros medios

En cuanto a los recursos externos, la página requerirá la funcionalidad de cargar imágenes para las fotos de perfil de los ‘AIESECOS’. Al ser una página con un alcance no tan grande momentáneamente estas imágenes serán guardadas en una carpeta del servidor con el identificador del ‘AIESECO’ como nombre. 
En caso de que la página se expanda se tendrá la posibilidad de cargar las imágenes desde servicios de BLOBS como los que ofrece Azure de Microsoft.

# e. Diseño de la BD
Acontinuacion se presenta el diseño de la base usando un diagrama de mySql.

![Diagrama de Modelo](https://s5.postimg.org/pjs4v83dj/Modelo.png)


# f. Análisis de usabilidad

Al definir usabilidad como "el grado en que un producto puede ser utilizado por usuarios específicos para lograr los objetivos específicos con efectividad, eficiencia y satisfacción en un contexto de uso". Por lo tanto podemos decir que las métricas de usabilidad son medidas precisas de calidad utilizadas para evaluar un sistema. Por lo tanto las pruebas que se realizaran deben incluir:

#### Eficacia
La exactitud e integridad con la que los usuarios a lograr los objetivos especificados. Medidas de eficacia de usabilidad: La efectividad se refiere a la exactitud e integridad con la que los usuarios pueden lograr sus objetivos.

Las medidas establecidas son:

* Número de tareas que el usuario puede realizar en un cierto tiempo.

* El porcentaje de tareas completadas con éxito en el primer intento del usuario.

* El porcentaje de funciones relevantes utilizadas por un usuario en un cierto tiempo.

* El porcentaje de usuarios que fueron capaces de completar con éxito una tarea específica.

* El porcentaje de usuarios que pueden llevar a cabo alguna tarea clave sin necesidad de leer algún tipo de manual o tener algún tipo de guía.

* El número de errores encontrados en un cierto tiempo.


#### Eficiencia
Son los recursos gastados en relación con la exactitud e integridad con la que los usuarios pueden llegar a lograr los objetivos. Medidas de eficiencia de usabilidad: La eficiencia se refiere a la cantidad de esfuerzo que los usuarios necesitan para poder alcanzar una meta establecida.

Las medidas establecidas son:

* El tiempo que dura un usuario para ejecutar un conjunto particular de instrucciones.

* El tiempo empleado por el usuario en el primer intento de uso de una tarea específica.

* El tiempo que se duró para poder realizar una tarea determinada.

* El tiempo que se duró para poder realizar una tarea específica en comparación con un experto.

* El tiempo que se duró para poder alcanzar el rendimiento de expertos.

* El número de clicks que se necesitaron para lograr alguna tarea.

* Número de iconos recordados después de la finalización de la tarea.

* El tiempo dedicado en volver a aprender las funciones.

#### Satisfacción
La comodidad y la aceptabilidad de uso. La satisfacción hace referencia a cómo los usuarios se sientan sobre el sistema.

Las medidas establecidas son:
 
+ Porcentaje de los clientes que califican el producto como "más satisfactorio" que un producto anterior.

+ El cambio de uso voluntario de un usuario.

+ El porcentaje de clientes que se sienten "en control" o que dicen ser ya expertos del producto.

+ Porcentaje de clientes que se lo recomendaría a un amigo después de su uso en un cierto tiempo.

