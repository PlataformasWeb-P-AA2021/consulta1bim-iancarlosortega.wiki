# Gestores NoSQL - Neo4j

## ¿Qué son los gestores de bases de datos NoSQL?

### Ejemplos de gestores de bases de datos NoSQL

## Introducción a Neo4j
Es una base de datos NoSQL específicamente orientada a grafos, que permite almacenar información mediante el uso de grafos, los mismos que están conformados por nodos y aristas.
* **Nodos :** Representan entidades con un concepto de identidad único. Además, pueden tener etiquetas para agrupar nodos similares.
* **Aristas :** Representan las conexiones que existen entre los nodos del grafo.

### Ventajas de Neo4j

### Desventajas de Neo4j

### Arquitectura de Neo4j
En la actualidad, para poder desplegar una base de datos utilizando Neo4j existen dos arquitecturas que son las siguientes:  

* **High Available Cluster :**  
Esta arquitectura existe desde los inicios de Neo4j y en esta existe un único clúster, el cual está compuesto por una instancia principal o también conocida como "máster". También puede contener otras instancias pero estas no son indispensables como la "máster", estas tienen el nombre de "slave" y puede existir cero o muchas de ellas en un solo clúster.  
Todas las instancias, tienen una copia completa de toda la base de datos creada con Neo4j y además, se comunican constantemente las unas con las otras para coordinarse y conocer su estado.  
Para la escritura, se la puede realizar desde la instancia principal para que se propague a un numero especifico de intancias secundarias o slaves. En caso de que se realice la escritura en una instancia secundaria, se propaga hacia la instancia principal pero para que resulte exitosa la escritura, ambas instancias deben tener los mismos datos el momento de la escritura.

* **Casual Cluster :**  
En la arquitectura Casual Cluster existen dos tipos de componentes : _"Core Servers" y "Read replicas"_. Los core servers son los componentes principales ya que su funcion principal es salvaguardar los datos y propagar los datos entre todos los Core Servers. Por otra parte, los Read replicas unicamente se encargan de contener los datos almacenados en los Core Servers para realizar peticiones de lectura.

### Cypher - Lenguaje de consulta y manipulacion de datos
Es un lenguaje declarativo, inspirado en SQL y desarrollado por Neo4j, para la creacion de bases de datos y funciones principales de un CRUD.  
En Cypher existen dos grupos de tipos de datos :  
* **Basicos :** Booleanos, enteros, cadena, listas, map y float.
* **De estructura :** Nodos, relaciones y path.

## Funciones principales de Neo4j
### Create
### Match
### Constraints
### Indices

