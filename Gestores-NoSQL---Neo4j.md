## ¿Qué son los gestores de bases de datos NoSQL?
Las bases de datos NoSQL hacen referencia a estructuras que permiten almacenar información en situaciones donde las típicas bases de datos relacionales generan problemas de escalabilidad o rendimiento, estos problemas pueden suceder debido a que se citan miles de usuarios de manera simultánea y con millones de consultas por día.  
Estas bases de datos hacen uso de varios formatos como son: clave-valor, por documentos o grafos.

### Ejemplos de gestores de bases de datos NoSQL
* Cassandra
* Redis
* MongoDB
* CouchDB
* Riak
* Neo4j
<img src="https://i.blogs.es/5248c4/nosql/1366_2000.png" alt="NoSQL" width="700" aling="center"/>

## Introducción a Neo4j
Es una base de datos NoSQL específicamente orientada a grafos, que permite almacenar información mediante el uso de grafos, los mismos que están conformados por nodos y aristas.
* **Nodos :** Representan entidades con un concepto de identidad único. Además, pueden tener etiquetas para agrupar nodos similares.
* **Aristas :** Representan las conexiones que existen entre los nodos del grafo.

### Ventajas
* Directamente leíble y fácil de interrogar.
* Mapeo simple del grafo, es decir, fácil uso en lenguajes orientados a objetos como Java, C#, Ruby, etc.
* Es altamente disponible y tolerante a la partición, lo que permite que se puedan devolver datos fuera del sync.

### Desventajas
* Falta de herramientas para ETL, modelado, etc.
* Cypher no es un lenguaje estandarizado.
* Existe dificultad al momento de cambiar el gestor de base de datos.

### Arquitectura
En la actualidad, para poder desplegar una base de datos utilizando Neo4j existen dos arquitecturas que son las siguientes:  

* **High Available Cluster :**  
Esta arquitectura existe desde los inicios de Neo4j y en esta existe un único clúster, el cual está compuesto por una instancia principal o también conocida como "máster". También puede contener otras instancias pero estas no son indispensables como la "máster", estas tienen el nombre de "slave" y puede existir cero o muchas de ellas en un solo clúster.  
Todas las instancias, tienen una copia completa de toda la base de datos creada con Neo4j y además, se comunican constantemente las unas con las otras para coordinarse y conocer su estado.  
Para la escritura, se la puede realizar desde la instancia principal para que se propague a un numero especifico de instancias secundarias o slaves. En caso de que se realice la escritura en una instancia secundaria, se propaga hacia la instancia principal pero para que resulte exitosa la escritura, ambas instancias deben tener los mismos datos el momento de la escritura.
<img src="https://image.slidesharecdn.com/haautocluster-130206043426-phpapp01/95/new-neo4j-auto-ha-cluster-7-638.jpg?cb=1360125353" alt="NoSQL" width="400"/>

* **Casual Cluster :**  
En la arquitectura Casual Cluster existen dos tipos de componentes : _"Core Servers" y "Read replicas"_. Los core servers son los componentes principales ya que su función principal es salvaguardar los datos y propagar los datos entre todos los Core Servers. Por otra parte, los Read replicas únicamente se encargan de contener los datos almacenados en los Core Servers para realizar peticiones de lectura.
<img src="https://neo4j.com/docs/operations-manual/current/_images/causal-clustering.svg" alt="NoSQL" width="400"/>

### Cypher - Lenguaje de consulta y manipulación de datos
Es un lenguaje declarativo, inspirado en SQL y desarrollado por Neo4j, para la creación de bases de datos y funciones principales de un CRUD.  
En Cypher existen dos grupos de tipos de datos :  
* **Básicos :** Booleanos, enteros, cadena, listas, map y float.
* **De estructura :** Nodos, relaciones y path.

## Funciones principales de Neo4j
### Create
Permite crear nuevos nodos con la siguiente sentencia: `CREATE(LaroNodo:persona {nombre: ‘Laro’, anio_nac: 1988})`  
Donde **CREATE** es la operación para crear nodos, **LaroNodo** es la variable temporal donde se almacena el nodo, **persona** es la etiqueta del nodo y lo que está dentro de las llaves son las propiedades.  
La operación **CREATE** también permite crear las relaciones entre los nodos.
* **Nodo 1 :** `CREATE(LaroNodo:persona {nombre: ‘Laro’, anio_nac: 1988})`
* **Nodo 2 :** `CREATE(ValvanuzNodo:persona {nombre: ‘Valvanuz’, anio_nac: 1993})`
* **Relación :** `CREATE (ValvanuzNodo)-[:AMIGO_DE {anio_desde:[2017]}]->(LaroNodo),
(LaroNodo)-[:AMIGO_DE {anio_desde:[2017]}]->(ValvanuzNodo)`  
En la creación de la relación, se especifica primero el nodo de origen, luego la relación que en el ejemplo es "AMIGO_DE", las propiedades y finalmente el nodo de destino.
### Match
Permite hacer consultas con condiciones sobre los datos de los nodos y sus relaciones.  
`MATCH (p:persona) RETURN p`  
Donde **MATCH** es la operación para hacer las consultas, **p** es la variable para almacenar los datos que se retornaran de la búsqueda, **persona** es la etiqueta del nodo y **RETURN** la operación para retornar los resultados.  
Como Cypher está inspirado en SQL tienen bastantes funciones similares como: WHERE, ORDER BY, LIMIT y DISTINCT. También operadores lógicos y relacionales como son: AND, OR, XOR, <, >, =, <>, <= y >=.  
`MATCH (p:persona) WHERE p.anio_nac>=1980 AND p.anio_nac<1991 AND p.nombre=‘García’ AND p.nombre<>‘Manuel ’RETURN p`.  
En Cypher no existe la clausula GROUP BY, ya que al utilizar los operadores de agregación (count, max, sum, avg, etc) los agrupa de manera implícita.  
`MATCH (p:persona) WHERE p.anio_nac>1980 RETURN p.genero, count(*)`
### Delete
El operador DELETE puede usarse para eliminar nodos como se muestra en la siguiente sentencia:  
`(p:persona) WHERE p.nombre=‘Laro’ DELETE p`   
Pero para eliminar un nodo, primero se debe eliminar las relaciones existentes que este tenga tambien con el operador DELETE.  
`MATCH relation=(p1:persona)-[r:AMIGO_DE] ->(p2:persona) WHERE p1.nombre=‘Laro’ DELETE r`  
Se puede realizar la eliminación de nodos y sus relaciones con una sola operación utilizando **DETACH**.  
`MATCH (p:persona) WHERE p.nombre=‘Laro’ DETACH DELETE p`
### Constraints
Son restricciones que se utilizan para limitar el tipo de dato que se puede insertar. En Cypher existen varios tipos de constraints que son los siguientes:  
* **De unicidad :** Los valores no se pueden repetir en nodos que compartan la misma etiqueta.  
`CREATE CONSTRAINT ON (p:persona) ASSERT p.nif IS UNIQUE`  
* **De existencia :** Esta es una restricción que solo esta disponible en la edición Enterprise de Neo4j y obliga a que la propiedad exista en todos los nodos con la misma etiqueta.  
`CREATE CONSTRAINT ON (p:persona) ASSERT exists (p.nombre)`  
* **De clave :** Es un concepto similar al de "Primary Key" en SQL, obliga a que una propiedad o un conjunto de estas existan y sean únicas.  
`CREATE CONSTRAINT ON (p:persona) ASSERT (p.id) IS NODE KEY`
### Índices
Cypher puede ser utilizado para definir índices que agilicen las consultas, existen 2 tipos de índices:  
* **Simples :** Solo una propiedad es parte del índice.  
`CREATE INDEX ON :persona(dni)`  
* **Compuesto :** Varias propiedades forman parte del índice.  
`CREATE INDEX ON :persona(nombre, fecha_nac)`

## Conclusiones
1. Neo4j es muy interesante ya que esta orientado a los grafos, que en lo personal es algo de lo cual nunca había leído o escuchado. Además, como Cypher está inspirado en SQL, si ya se tiene conocimientos de SQL es muy fácil entender la sintaxis.
2. Se debería trabajar en mas en las herramientas ETL y de modelado para trabajar de manera más completa con Neo4j.
