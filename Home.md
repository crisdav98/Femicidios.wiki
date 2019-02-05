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

De esta manera se crean los nodos, consiguiente realizamos las relaciones entre nodos de la siguiente manera:

** REATE(NombreVict)-[:Asesinada_por]->(NombreAgresor) **

-Donde nombreVict y NombreAgresor son etiquetas
-Entre corchetes seguido por ":" se escribe el peso de la relación.

Para un ejemplo más completo tenemos el siguiente código:

_CREATE(NombreVictima:Victima{nombre:'Jennyfer',apellido:'Sánchez Flores',edad:'25',nacionalidad:'mexicana',ocupacion:'Vigilante de estación'})_

_CREATE(NombreAgresor:Agresor{nombre:'José Francisco',apellido:'',edad:'26',nacionalidad:'mexicana',ocupacion:''})_

_CREATE(TipoRelacion:Relacion{tipo:'Ex-pareja',tiempo:'8años',agresionPrevia:'Maltrato Físico y psicológico'})_

_CREATE(EstaAgre:EstadoAgresor{estado:'Prisión Preventiva',sentencia:''})_

_CREATE(Causa:CausaMuerte{causa:'Degollada'})_

_CREATE(Circuns:Circunstancia{descripcion:'El hombre ingresó a la estación cuando está estaba apunto de cerrar, y comenzó a forzejear con la mujer'})_

_CREATE(Arma: ArmaFem{nombre:'Tapa de inodoro'})_

_CREATE(Lugar:LugarFem{direccion:'Colonia San Cristóbal'})_

_CREATE(Fecha:FechaFem{fecha:'15-09-2018'})_

_CREATE(Hora:HoraFem{hora:'02:00'})_

_CREATE(NombreDepart:Departamento{nombre:'Estado de México'})_

_CREATE(NombreMuni:Municipio{nombre:'Ecatepec'})_

_CREATE(NombrePais:Pais{nombre:'México'})_

// CODIGO PARA RELACIONES ENTRE NODOS

_CREATE(NombreVictima)-[:victima_de]->(NombreAgresor)_

_CREATE(NombreAgresor)-[:se_Encuentra]->(EstaAgre)_

_CREATE(NombreVictima)-[:es]->(TipoRelacion)_

_CREATE(TipoRelacion)-[:de]->(NombreAgresor)_

_CREATE(NombreVictima)-[:causa_muerte]->(Causa)_

_CREATE(Causa)-[:con]->(Arma)_

_CREATE(Causa)-[:Circunstancia]->(Circuns)_

_CREATE(Lugar)-[:asesinada]->(NombreVictima)_

_CREATE(Lugar)-[:en]->(Fecha)_

_CREATE(Fecha)-[:hora]->(Hora)_

_CREATE(Lugar)-[:está_en]->(NombreMuni)_

_CREATE(NombreMuni)-[:dentro_de]->(NombreDepart)_

_CREATE(NombreDepart)-[:en]->(NombrePais)_

Al ejecutar este código nos devuelve el siguiente grafo:

![Ejemplo de Grafo](https://imagizer.imageshack.com/v2/597x388q90/922/Wb4MZ6.png)

Como se había explicado anterormente vamos a escoger 10 femicidios para representarlos mediante nodos desglosando dichos datos. Para ello aplicamos el siguiente código:
![](https://imagizer.imageshack.com/v2/781x435q90/922/CSSUGW.png)
![](https://imagizer.imageshack.com/v2/512x388q90/923/x2f3B8.png)
![](https://imagizer.imageshack.com/v2/616x388q90/924/YZglvE.png)
![](https://imagizer.imageshack.com/v2/572x388q90/923/fmOA9s.png)
![](https://imagizer.imageshack.com/v2/781x401q90/924/S8GsEg.png)
![](https://imagizer.imageshack.com/v2/506x388q90/924/V9xaiZ.png)
![](https://imagizer.imageshack.com/v2/781x382q90/921/qxrGmR.png)

**El resultado de este código es el siguiente:**

![](https://imagizer.imageshack.com/v2/522x388q90/924/hVXP0S.png)

Para entender mejor el grafo podemos ver que como nodo Padre tenemos el Pais de México en color Verde del cual derivan 4 departamentos que están en color azul oscuro, al rededor del Nodo de México, de los departamentos se derivan los municipios de color amarillo con letas blanca. De color Morado oscuro tenemos las direcciones donde ocurrieron los femicidios que están unidos al municipio de ellos se desprende la victima de color celeste, de color verde las fechas, al nodo de fechas se unen varias direcciones ya que el mismo día en diferentes direcciones ocurrió un femicidio. De color rojo tenemos la causa de la meurte que tiene el mismo sistema que fecha, varias victimas han sido asesinadas de las misma manera. Por ejemplo Asfixiadas.

### MongoDB 

Es un sistema de base de datos NoSQL el cual guarda datos BSON.  En nuestro proyeccto nso hemos apoyado en la herramienta mongoDB  Compass permite realizar algunas queries de manera visual a base de clics de ratón sin necesidad de saber la sintaxis del CRUD de MongoDB. 
Dentro de mongoDB Compass creamos 10 documentos para representar los 10 femicidios que representamos en Neo4j que explicamos anteriormente. Como se puede ver en la siguiente imágen así aparecen los documentos creados:

![](https://imagizer.imageshack.com/v2/781x403q90/924/efCi5Y.png)

Para la creación de documentos, para representar un femicidio, simplemente le damos click en _"Insert Document"_ y apartir de ahí empezamos a crear los atributos de nuestro documento, en los cuales nos basamos en el diseño E-R que habíamos creado en nuestra base Relacional, es decir nuestra tabla intermedia donde se relacionan la mayoría de las tablas la representamos en MongoDB Compass de la siguiente manera:

![](https://imagizer.imageshack.com/v2/348x388q90/921/e3GtDT.png)

Donde trabajamos con Objetos que están compuestos por atributos y otros objectos como se observa en agreasor que tiene diferentes atributos como: Nombre, Apellido, edad, Nacionalidad, Ocupacion y por otro Objeto, "EstadoAgresor" que esta compuesta por una situación. En los atributos que no tenemos datos los dejamos vacíos.
Además tenemos la oportunidad de visualizar los docuemntos en forma de lista como en la primera imágen de esta sección, pero también nos da la oportunidad de visulaizar los documentos en forma de tablas como pordemos ver a continuación:

![](https://imagizer.imageshack.com/v2/781x275q90/921/EsmRov.png)

En esta aprte cuando se presentan visualizados en forma de tablas, al lado de cada nombre de los objetos podemos extenderlo para ver los atributos que tienen y sus datos, como por ejemplo lo hicimos con el objecto _femicidio_  mostrandonos lo siguiente:

![](https://imagizer.imageshack.com/v2/781x248q90/921/uvjRPP.png)


Con esto terminamos de representar los 10 femicidios en nuestras basess NoSQL. Explicando de manera detallada como realziamos el proceso para representar los datos. 