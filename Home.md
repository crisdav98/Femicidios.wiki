# PROYECTO BASE DE DATOS
## FEMICIDIOS EN MÉXICO
### Introducción
El desarrollo de este proyecto se basa en la recolección de datos acerca de Femicidios ocurridos en el país de México durante el mes de septiembre del 2018. Aparte de la recolección de datos se creo una base de datos relacional, apartir de una tabla general, y una base de datos no relacional apoyandonos en programas como Workbench para la base de datos relacional, neo4j y mongo db para las bases de datos no relacionales.
### Recolección de datos y Base de datos relacional
Llevamos a cabo una investigación de femicidios en méxico, indagando dentro de paginas web de diarios y periódicos tanto nacionales como internacionales usando como herramienta de búsqueda google y filtros propios de esta herramienta que nos permitieron buscar más específicamente dentro de un rango de fechas determinadas.
Estos datos fueron registrados en un documento excel compartido en el cual registramos la fecha del femicidio, el año, el pais, el lugar del femicidio, el municipio donde ocurrio el femicidio, el departamento al cual pertenece el municipio, circunstancia de los hechos, datos de la victima y del agresor, causa de la muerte, arma y se documentaron las fuentes que nos proporcionaron dicha información.

![](https://imagizer.imageshack.com/v2/781x369q90/924/3upsSF.png)

Una vez que acabamos con la recolección de datos procedimos a normalizar la tabla. Este procedimiento lo llevamo a cabo dentro de otro excel, en le cual pintamos las claves primarias de un color en específico en cada tabla para poder diferenciarlas y tener una idea de con que tablas están relacionadas. En varias oacasiones procedimos a sacar tablas, tipo catálogos, por que al comparar datos nos dimos cuenta que por ejemplo el arma homicida se repite en varias ocasiones, así como la relación entre victima y agresor, el estado del agresor, una agresión previa, si han habido golpes, maltrato físico o psicológico. Dandonos como resultado 14 tablas las cuales están relacionadas entre sí.

![](https://imagizer.imageshack.com/v2/781x343q90/921/DS98Az.png)

A continuación usamos workbench para diseñar nuestra base de datos relacional a partir de las tablas normalizadas que obtuvimos anteriormente, con este programa podemos graficar nuestro modelo entidad-relacion. Relacionando tablas entre sí y creando tablas intermedias en el caso de tener una relación de muchos a muchos.
![](https://imagizer.imageshack.com/v2/781x427q90/922/hBvXR1.png)

Como se puede observar tenemos una tabla "femicidio" la cual tienen la fecha en la que ocurrió, el hecho, causa de la muerte, hora de la muerte, Testigo del femicidio, un idArma que sirve como clave foránea para relacionar dicha tabla con la tabla "Armas" que la generamos como un tipo catálogo, y un idLugar que también sirve como clave foránea para relacionar la tabla "Femicidio" con la tabla "lugar", esta tabla está compuesta por una dirección, y un idMunicipio que la relaciona con la tabla "Municipio" y esta relacionada con la tabla "Departamento" que a su vez está relacionada con la tabla "País", ya un femicidio ocurre en una dirección dentro de un municipio que es parte de un departamento que pertenece a un país. Tamnién tenemos una tabla intermedia llamada "Relacion_Fem" que une varias tablas: "Victima" - "Agresor" ya que un agresor puede tener varias victimas y una víctima puede tener varios agresores, además está relacionada con la tabla "Femicidio", "RelacionVict-Agre" y "Agresion_Previa", ya que de esta manera se nos facilita la consulta de datos y evitamos tener datos redundantes en nuestra base de datos.

Workbench nos crea automáticamente el script de nuestra base de datos basandose en el modelo diseñado. Después ingresamos los datos que teníamos en el documento compartido en nuestra base de datos mediante inserts.
Y de esta manera acabamos nuestra base relacional.
![Script Generado automáticamente](https://imagizer.imageshack.com/v2/602x388q90/924/xBarGR.png)

## Base de datos no relacional
### Neo4j
Neo4j es una base orientada a grafos el cual usa nodos en vez de tablas. Cada nodo posee ciertos atributos, lo que sería en una base relacional una tabla y sus columnas. Para nuestro proyecto hemos usado 10 femicidios de nuestra base de datos para representarlos mediante nodos. Dado que diversos femicidios se producen en un mismo departamento, en una misma fecha o mediante la misma arma decidimos enlazarlos entre sí por cualquiera de estas tres opciones.
Para la creación de un Nodo se ejecuta la siguiente línea de código:

**CREATE(NombreVict:Victima{nombre:'',edad:''})**

_NombreVict_ = Etiqueta que por la cual se va a diferenciar(nombre de la variable).

_Victima_ = Hace referencia al tipo de la etiqueta(Como decir por ejemplo INT)

_{nombre:'',edad:''}_ = Entre comillas se escriben los atributos que va a tener nuestra etiqueta, primer valor el nombre del atributo ':' segundo valor entre comillas simples el contenido del atributo.

