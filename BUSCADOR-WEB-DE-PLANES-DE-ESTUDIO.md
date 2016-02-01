Contenido
INTRODUCCIÓN	4
ESPECIFICACIÓN DEL PROBLEMA	5
Descripción del Problema	5
OBJETIVOS	5
Objetivo General	5
Objetivos Específicos	5
MARCO TEÓRICO	6
Herramientas usadas	6
Tecnologías usadas	6
Metodologías usadas	6
DOCUMENTO DE DISEÑO	6
Requerimientos de la solución	6
Casos de uso	6
Diagramas de dominio	6
Uso de patrones	6
Diagramas de secuencia (si fuera necesario)	6
Arquitectura del software	6
DOCUMENTO DE CONSTRUCCIÓN	6
Estándares de construcción	6
Construcción de proyectos	6
Clases	6
Interfaz de usuario	6
Servicios	6
Funcionalidades adicionales	6
DOCUMENTO FINAL (Wiki en GIT TAW)	6
PRESENTACIÓN	7

BUSCADOR DE PLANES DE ESTUDIO

INTRODUCCIÓN
El presente proyecto se lo realiza con la finalidad de culminar la asignatura de Arquitectura de Aplicaciones, donde se obtuvo conocimientos previos de lenguajes de programación y herramientas las cuales nos permiten elaborar el mismo.
El proyecto tiene como finalidad construir un buscador de Planes de Estudio, cuyos documentos se encuentran alojados e indexados en SOLR. 
Las fases para el desarrollo del proyecto se encuentran establecidas de la siguiente manera: Autenticación, Auditoría, Social, y Servicios. Dentro de la fase de autenticación se realizó un registro de usuarios implementado a través de una base de datos (MySQL) a través del servidor XAMPP, el mismo será a través de la cuenta de Facebook. Dentro del proyecto se realizará Auditoría la misma que incluye registro de entradas y salidas, además se registra las acciones de búsqueda que se realizó: cadena de búsqueda, fecha y hora. 
Dentro de lo que es la parte Social, el buscador debe permitir que los usuarios puedan intercambiar resultados y compartir los mismos en algún tipo de red social. Para el tema de Servicios se debe consultar el api de SOLR para determinar los servicios que se van a usar.




ESPECIFICACIÓN DEL PROBLEMA
Descripción del Problema
Se debe construir un buscador de planes de estudio cuyos documentos se encuentran alojados e indexados en SOLR. 
La necesidad de implementar este Buscador Web es debido a que SOLR no posee una interfaz entendible y amigable al usuario final. El Buscador a realizar deberá cumplir con diversas fases: Autenticación, Auditoría, Social y Servicios.
OBJETIVOS
Objetivo General
Construir una aplicación web que nos permita realizar búsqueda de planes de estudios los mismos  que se encuentran alojados e indexados en SOLR  
Objetivos Específicos
 	Utilizar cualquiera de las tecnologías mencionadas: HTML5, CSS3, Java, PHP, Android, .Net, Bootstrap, Jquery, etc. Para el desarrollo de la aplicación.
 	Implementar mecanismos de búsqueda mediante el uso de Api SOLR con servicio Rest o Soap.
 	Incluir mecanismos de facetas cuya información es proporcionada por las Apis de SOLR
 	Implementar búsquedas públicas y privadas 
 	Incluir mecanismo de autenticación mediante Facebook: registro de usuarios implementado a través de una base de datos.
 	Implementar Auditoría: Incluir registro de entradas y salidas, como también las acciones de búsqueda que se realizó.
 	Agrupar y vincular usuarios permitiendo que puedan intercambiar resultados como favoritos o compartir las búsquedas realizadas en alguna red social.


MARCO TEÓRICO
Herramientas y Tecnologías usadas
Las herramientas que se usaron para la implementación del Buscador de Planes de Estudio son las siguientes:
 	Netbeans 8.0.2
Netbeans es un entorno de desarrollo libre y gratuito hecho para el lenguaje de programación Java. La plataforma de Netbeans nos permite usar herramientas de desarrollo como XML. HTML5, CSS3. Las cuales han servido para el desarrollo del proyecto.
 	Xampp - MySQL
XAMPP es un servidor independiente de plataforma, software libre, que consiste principalmente en el sistema de gestión de bases de datos MySQL. 
 	HTML5
HTML5 es un lenguaje markup (de hecho, las siglas de HTML significan Hyper Text Markup Language) usado para estructurar y presentar el contenido para la web.
 	CSS3
CSS es un lenguaje para definir el estilo o la apariencia de las páginas web, escritas con HTML o de los documentos XML. CSS se creó para separar el contenido de la forma, a la vez que permite a los diseñadores mantener un control mucho más preciso sobre la apariencia de las páginas.
 	JSP
JavaServer Pages (JSP) es una tecnología que ayuda a los desarrolladores de software a crear páginas web dinámicas basadas en HTML, XML, entre otros tipos de documentos. JSP es similar a PHP, pero usa el lenguaje de programación Java.
 	Apache SOLR
Solr es un motor de búsqueda de código abierto basado en la biblioteca Java del proyecto Lucene, con APIs en XML/HTTP y JSON, resaltado de resultados, búsqueda por facetas, caché, y una interfaz para su administración. 


 	Json

JSON es un formato para el intercambios de datos, básicamente JSON describe los datos con una sintaxis dedicada que se usa para identificar y gestionar los datos. Una de las mayores ventajas que tiene el uso de JSON es que puede ser leído por cualquier lenguaje de programación. Por lo tanto, puede ser usado para el intercambio de información entre distintas tecnologías.

 	Glassfish

GlassFish es un servidor de aplicaciones de software libre desarrollado por Sun Microsystems, compañía adquirida por Oracle Corporation, que implementa las tecnologías definidas en la plataforma Java EE y permite ejecutar aplicaciones que siguen esta especificación.

Tecnologías usadas
De acuerdo a lo propuesto en el desarrollo del proyecto las tecnologías que se usaron:
 	Servicio Web

Un servicio web es una tecnología que utiliza un conjunto de protocolos y estándares que sirven para intercambiar datos entre aplicaciones. Distintas aplicaciones de software desarrolladas en lenguajes de programación diferentes, y ejecutadas sobre cualquier plataforma, pueden utilizar los servicios web para intercambiar datos en redes de ordenadores como Internet. La interoperabilidad se consigue mediante la adopción de estándares abiertos. 

Ventajas de los Servicios Web

	Aportan interoperabilidad entre aplicaciones de software independientemente de sus propiedades o de las plataformas sobre las que se instalen.
	Los servicios Web fomentan los estándares y protocolos basados en texto, que hacen más fácil acceder a su contenido y entender su funcionamiento.
	Permiten que servicios y software de diferentes compañías ubicadas en diferentes lugares geográficos puedan ser combinados fácilmente para proveer servicios integrados.


 	RESTFull
REST define un set de principios arquitectónicos por los cuales se diseñan servicios web haciendo foco en los recursos del sistema incluyendo cómo se accede al estado de dichos recursos y como se transfieren por HTTP hacia clientes escritos en diversos lenguajes.
Una implementación concreta de un servicio web REST posee cuatro principios:
a.	Utiliza métodos HTTP de manera explícita
b.	No mantiene estado
c.	Expone URIs con forma de directorios
d.	Transfiere XML, Javascript JSON o ambos.
REST hace que los desarrolladores usen los métodos HTTP explícitamente de manera que resulte consistente con la definición del protocolo. Este principio de diseño básico establece una asociación uno-a-uno entre las operaciones de crear, leer, actualizar y borrar y los métodos HTTP. De acuerdo a esta asociación:
	POST para crear un recurso en el servidor
	GET para obtener un recurso
	PUT para cambiar el estado de un recurso o actualizarlo
	DELETE para eliminar un recurso
Metodologías usadas
La metodología que se utilizó es XP. Es una metodología de desarrollo de la ingeniería de software formulada por Kent Beck. Es el más destacado de los procesos ágiles de desarrollo de software. Al igual que éstos, la programación extrema se diferencia de las metodologías tradicionales principalmente en que pone más énfasis en la adaptabilidad que en la previsibilidad. 
Se puede considerar la programación extrema como la adopción de las mejores metodologías de desarrollo de acuerdo a lo que se pretende llevar a cabo con el proyecto, y aplicarlo de manera dinámica durante el ciclo de vida del software.
Las características fundamentales del método son:
	Desarrollo iterativo e incremental: pequeñas mejoras, unas tras otras.
	Pruebas unitarias continuas, frecuentemente repetidas y automatizadas, incluyendo pruebas de regresión. 


	Frecuente integración del equipo de programación con el cliente o usuario. Se recomienda que un representante del cliente trabaje junto al equipo de desarrollo.
	Corrección de todos los errores antes de añadir nueva funcionalidad. 
	Refactorización del código, es decir, reescribir ciertas partes del código para aumentar su legibilidad y mantenibilidad pero sin modificar su comportamiento. 
	Simplicidad en el código



