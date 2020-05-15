Se empezó la clase hablando de la tarea moral, en la que había que investigar sobre patrones de arquitectura y el patrón en específico MVC.

## Patrones de Arquitectura
Los patrones de diseño nos ayudan a estructurar software a nivel de clases, y se aplican durante la fase de diseño, pero antes de esta etapa, los arquitectos de software tienen que definir la arquitectura del sistema. La arquitectura se encarga de definir los componentes del sistema, que son las piezas del sistema.

### MVC - Model View Controller  
Es uno de los patrones de arquitectura más comunes para implementar interfaces, e implementa varias capas en el sistema.  
  
**Controller:** envía comandos al modelo para actualizar el estado de este, y también envía comandos al view para actualizar la representación del modelo. Contiene la lógica principal de la aplicación y el flujo de la interacción de usuario.

**Modelo:** almacena la información que el controller solicita y que se le despliega al usuario en el view. Cuando ocurre en cambio en la información, el controller actualiza al modelo.

**View:** solicita información del modelo y así tener una representación de salida para el usuario.  

## Actividad de relajación  
Se hizo una actividad de relajación entre los estudiantes, y se jugaron charadas en equipos.

## Listas vs. Matrices vs. Arreglos  
Después de la actividad, cada uno investiagó los conceptos de listas, matrices y arreglos en Java, a la vez que la diferencia entre ellos.

## Abstract Data Types  
Son un conjunto de objetos que tienen definidos un conjunto de operaciones. Son abstracciones matemáticas. Cuando decimos **tipos de datos**, pensamos en integers, booleans... Pero los **tipos de datos abstractos** se refieren a listas, colas, conjuntos y grafos.  

¿Cómo se implementan los ADT en Java?  
Las clases se pueden usar para implementar ADTs porque permiten esconder los detalles de implementación. Hacer operaciones con los ADT solo es llamar los métodos de la clase. Los ADT no son conceptos de POO.

¿Cuáles operaciones van a ser permitidas en los ADT?  
Es una decisión de diseño del programador, pero hay que tener cuidado de no exponer los detalles de implementación.  

### Arreglos
Tienen un largo limitado, no hay una palabra clave como tal para declarar uno.

## Clase de Repaso (Miércoles 06 de Mayo)  
Al principio de la clase se hizo una actividad con Kahoot. Se repasó el tema de UML y sus tres modelos, Diagrama de Clases y varios tipos de relaciones, y las tres fases para el Diseño en POO.