## **Arquitectura de cuatro capas  **
Aun cuando Eric Evans no establece una arquitectura definida, sin embargo enuncia lineamientos de diseño propiciando la separación de capas.
El objetivo principal de DDD es aislar el dominio del resto de la aplicación. La separación de la capa de dominio de las capas infraestructura y de la interfaz de usuario da lugar a un diseño mucho más limpio de cada capa. Capas aisladas son mucho menos costosas de mantener puesto que tienden a evolucionar a diferentes tasas de rapidez y respondiendo a diferentes necesidades. 
La separación también ayuda al despliegue en sistemas distribuidos, permitiendo que diferentes capas se ubiquen en diferentes sitios físicos, servidores o clientes, de manera de minimizar las comunicaciones y optimizar el rendimiento. Siguiendo a Evans, se ha considerado el siguiente conjunto de capas:
 - de presentación o interfaz de usuario,
 - de aplicación,
 - de dominio o capa del modelo y
 - de infraestructura
## **Lenguaje omnipresente.** 
El modelo de dominio también dirige el uso de un lenguaje para un proyecto de software, el cual será compartido por todos los involucrados en el mismo. A este lenguaje común, DDD lo denomina ubiquitous language o lenguaje omnipresente. 
El alcance del lenguaje omnipresente de un proyecto deberá considerar:
 - nombres de clases y sus operaciones destacadas,
 - términos para discutir reglas de negocio que se han incorporado al modelo 
 - nombres de patrones de análisis y de diseño que se aplican al modelo de dominio 
Disponer de un lenguaje común para todo el proyecto implica un proceso iterativo, de continua revisión y re elaboración, en el que se deben mantener sincronizados modelo, lenguaje y código, ya que el código fuente también debe ser escrito respetando el lenguaje único. 
Un cambio en el lenguaje implica un cambio en el modelo y en el código; los tres artefactos deben evolucionar juntos, como un único bloque de conocimiento. Cabe destacar que este principio ya fue establecido por Bertrand Meyer en su clásico libro.
