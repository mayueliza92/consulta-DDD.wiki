### **Entities**
Son objetos que tienen identidad propia en el sistema y donde sus atributos o propiedades no identifican quién es. Un ejemplo es cuando un usuario se identifica por un código único.
### **Value Objects**
Son objetos que no pueden ser cambiados o alterados .
Servicios de dominio
Son todos aquellos comportamientos que debemos tener en nuestra aplicación en si son operaciones, funciones, métodos. 
### **Módulos**
Cuando un aplicación comienza a ser compleja debemos mantener la máxima de alta cohesión y bajo acoplamiento. Así que para ello, lo que hacemos es agrupar conceptos dentro del modelo de dominio.
### **Agregaciones**
Los agregados son grupos de entidades que se relacionan entre sí donde se define la dependencia entre ellas. En dichos agregados hay que definir qué está dentro del agregado y qué no.
### **Factorías**
Es un patrón usado para encapsular la complejidad de construcción o creación de agregaciones.
### **Repositorios**
Los repositorios son elementos que se encargan de persistir y recuperar los objetos de dominio que necesitamos que pervivan en el tiempo.
### **Contextos delimitados**
El contexto delimitado es uno en el que los lenguajes Ubicuos y los modelos correspondientes son válidos. Da al equipo un entendimiento claro de lo que ha de ser consistente y lo que puede desarrollar independientemente.
