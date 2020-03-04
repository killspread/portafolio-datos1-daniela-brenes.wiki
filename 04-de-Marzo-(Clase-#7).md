Se entregó el primer quiz a cada estudiante.

Para esta clase, se tenía una tarea moral (la de buscar la diferencia entre agregación y composición en las relaciones entre clases). El profesor explicó el trato con las tareas morales: el día de la clase, se escoge a un estudiante para que de la respuesta de la tarea moral. Si responde erróneamente, todos los estudiantes tienen cero en un quiz, o en el siguiente quiz habrán dos preguntas muy difíciles.

### Agregación y composición  
La composición es una relación fuerte y la agregación una relación débil. Ambas se refieren a que una clase forma parte de otra.  

### Herencia
Se enfatizó en que el triángulo de la flecha siempre se dirige hacia la clase padre.

### Relación de realización  
Se basa en que cierta clase independiente es un cascarón, y hay otras clases que están relacionadas con la otra por medio de realización, y son clases que implementan ciertas acciones de la clase cascarón. Es decir, sin estas clases la clase cascarón existe, pero no puede hacer mucho.

### Software para Diagramas de Clases  
Hay software que permiten generar diagramas de clases a partir del códidgo creado (ingeniería inversa), como por ejemplo:  
--> Microsoft Visio  
--> Lucid chat  
--> Lucid chart  
--> IBM Rational Software Architect  
--> Eclipse plugins  
--> DIA

## Diseño para POO
Hay ciertos principios o lineamientos para realizar un diseño correcto en POO. El diseño de POO empieza cuando se tiene luz verde para el proyecto. La luz verde en el mercado y las compañías se refiere generalmente a la aprobación del presupuesto y por lo tanto el aval de la empresa.

Para el DOO, se tienen varios pasos:  

**Fase 1 - Modelado conceptual** se empieza entendiendo el contexto del problema, y creando un modelo conceptual. Con este modelo conceptual se busca tener una idea general del problema, un buen panorama del problema a solucionar. 
 
**Fase 2 - Análisis:** se realiza una investigación más a fondo para entender lo que se necesita hacer. Es importante preguntarle al cliente todas las funcionalidades que este espera que el software tenga. Hay varias maneras de hacer este planeamiento, como el de cascada, en el que el problema total se planea, se ejecuta y luego se le hacen pruebas hasta tenerlo todo listo. También están los modelos de desarrollo ágil, en el que el problema se divide en problemas pequeños, y se va planeando y ejecutando por partes. Las **historias de usuario** son una manera simple de obtener requerimientos que tiene el problema. Otra herramienta útil para entender mejor el problema es crear prototipos. Un prototipo es una solución muy básica que enseña a grandes rasgos cómo se va a comportar el problema al terminar el proyecto.

**Fase 3 - Diseño: ** 
--> _Paso 1_: poner especial atención en los sustantivos en las historias de usuario. No es buena idea tratar de encontrar todas las clases en el diseño o pensar que todo va a salir bien en el primer intento. En el desarrollo de software las cosas tienden a ir evolucionando. Se pueden identificar clases que en la solución final ya no se encuentran. La solución final puede verse totalmente diferente del diseño inicia.

--> _Paso 2_: identificar cómo las clases interactúan unas con otras. Las clases en un diagrama de clases no deben estar aisladas (una clase que no se relacione con ninguna otra)

--> _Paso 3_: agregar atributos y métodos a cada clase ya identificada. Para las especificaciones de proyectos:  
Sustantivos = clases  
Adjetivos = atributos  
Verbos = métodos

## Patrones de Diseño