Se entregó el primer quiz a cada estudiante.

Para esta clase, se tenía una tarea moral (la de buscar la diferencia entre agregación y composición en las relaciones entre clases). El profesor explicó el trato con las tareas morales: el día de la clase, se escoge a un estudiante para que de la respuesta de la tarea moral. Si responde erróneamente, todos los estudiantes tienen cero en un quiz, o en el siguiente quiz habrán dos preguntas muy difíciles.

![comparison](https://user-images.githubusercontent.com/48813191/76089976-52edf300-5f80-11ea-9855-37556eb4f83a.png)

### Agregación y composición  
La composición es una relación fuerte y la agregación una relación débil. Ambas se refieren a que una clase forma parte de otra (contenedores y contenidos).  

![composition](https://user-images.githubusercontent.com/48813191/76090157-ad874f00-5f80-11ea-8917-b62253b292ed.png)
![aggregation](https://user-images.githubusercontent.com/48813191/76090252-da3b6680-5f80-11ea-8e2a-8eaf0ed6b812.png)

### Herencia
Se enfatizó en que el triángulo de la flecha siempre se dirige hacia la clase padre.

![inheritance](https://user-images.githubusercontent.com/48813191/76090457-3b633a00-5f81-11ea-95a4-8a007046b03d.png)

### Realización  
Se basa en que cierta clase independiente es un cascarón, y hay otras clases que están relacionadas con la otra por medio de realización, y son clases que implementan ciertas acciones de la clase cascarón. Es decir, sin estas clases la clase cascarón existe, pero no puede hacer mucho.

![realization](https://user-images.githubusercontent.com/48813191/76090817-dc51f500-5f81-11ea-872f-ef722b970ed4.png)

### Resumen de las relaciones
![uml](https://user-images.githubusercontent.com/48813191/76090871-02779500-5f82-11ea-972e-bd89ff09a309.png)

### Software para Diagramas de Clases  
Hay software que permiten generar diagramas de clases a partir del código creado (ingeniería inversa), como por ejemplo:  
--> Microsoft Visio  
--> Lucidchart  
--> IBM Rational Software Architect  
--> Eclipse plugins  
--> DIA

## Diseño para POO
Hay ciertos principios o lineamientos para realizar un diseño correcto en POO. El diseño de POO empieza cuando se tiene luz verde para el proyecto. La luz verde en el mercado y las compañías se refiere generalmente a la aprobación del presupuesto y por lo tanto el aval de la empresa.

Para el DOO, se tienen varios pasos:  

**Fase 1 - Modelado conceptual**: se empieza entendiendo el contexto del problema, y creando un modelo conceptual. Con este modelo conceptual se busca tener una idea general del problema, un buen panorama del problema a solucionar. 
 
**Fase 2 - Análisis:** se realiza una investigación más a fondo para entender lo que se necesita hacer. Es importante preguntarle al cliente todas las funcionalidades que este espera que el software tenga. Hay varias maneras de hacer este planeamiento, como el de cascada, en el que el problema total se planea, se ejecuta y luego se le hacen pruebas hasta tenerlo todo listo. También están los modelos de desarrollo ágil, en los que el problema se divide en problemas pequeños, y se va planeando y ejecutando por partes. Las **historias de usuario** son una manera simple de obtener requerimientos que tiene el problema. Otra herramienta útil para entender mejor el problema es crear prototipos. Un prototipo es una solución muy básica que enseña a grandes rasgos cómo se va a comportar el software al terminar el proyecto.

**Fase 3 - Diseño:**  
--> _Paso 1_: poner especial atención en los sustantivos en las historias de usuario. No es buena idea tratar de encontrar todas las clases en el diseño o pensar que todo va a salir bien en el primer intento. En el desarrollo de software las cosas tienden a ir evolucionando. Se pueden identificar clases que en la solución final ya no se encuentran. La solución final puede verse totalmente diferente del diseño inicial.

--> _Paso 2_: identificar cómo las clases interactúan unas con otras. Las clases en un diagrama de clases no deben estar aisladas (una clase que no se relacione con ninguna otra).

--> _Paso 3_: agregar atributos y métodos a cada clase ya identificada. Para las especificaciones de proyectos:  
sustantivos = clases  
adjetivos = atributos  
verbos = métodos

## Patrones de Diseño  
Un **patrón** es una regularidad discernible en el mundo. Un diseñador experto sabe que no tiene que solucionar todos los problemas desde cero. En cambio, reutilizan soluciones que se han utilizado antes.

## Patrón de diseño
Es una solución general reutilizable a un problema común en el diseño de software. Un patrón contiene una descripción de cómo se comunican las clases y los objetos para resolver un problema en cierto contexto. Un patrón es una buena práctica, es una solución probada para un problema.  

El primer catálogo de patrones de diseño se lanzó en 1994 por Erich Gamma, Richard Helm, Ralph Johnson y 
John Vlissides. Ellos recopilaron las mejores prácticas en cuanto a diseño de software y también propusieron patrones diseñados por ellos. 

Los patrones de diseño se pueden clasificar bajo dos criterios: propósito y alcance. El propósito refleja lo que un patrón hace, y el alcance es si el patrón aplica a clases u objetos.

Hay varios tipos de propósitos:  
--> Creacional: proceso de creación de objetos.  
--> Estructurales: aplicar composición entre clases u objetos.  
--> Comportamiento: forma en que clases u objetos pueden distribuirse responsabilidades.

## Clase de Repaso (Miércoles 29 de Abril)  
Se habló de los conceptos de objeto, y de paradigmas, mencionando varos tipos de ellos. Se hizo una sopa de letras para encontrar dichos paradigmas. Luego se repasaron los diferentes conceptos de POO (herencia, modularidad, polimorfismo, etc), y se realizó un crucigrama para enfatizarlos.