## 19 de Febrero  

### Introducción de la Clase
Un compañero del grupo hizo un pequeño resumen de la clase anterior.

### Dudas de la Primera Tarea
Se resolvieron dudas de la primera tarea, como el que no se permiten las entregas tardías. También se explicó que aunque no logremos terminar el proyecto, es mejor ir a la revisión.  
Se anunció que el primer taller que va a dar el tutor del curso, es de GitHub, y que el próximo de Sockets en Java.

### Continuación POO
**Métodos**   
Los métodos son operaciones que provocan cambios en los atributos de los objetos. Los métodos definen la interfaz de un objeto, ya que los métodos nos permiten interactuar con el objeto, y son la conexión entre el objeto y el usuario. Son señales o mensajes enviados al objeto con comandos.

**Instancia**    
Cuando se tiene la clase lista, que funciona como el plano para los objetos, es hora de crearlos. La _instanciación_  es esta creación del objeto a partir del molde, es decir, la clase. Una instancia y un objeto son esencialmente lo mismo, ya que están creados a partir de una clase. Las instancias son creadas a partir de la misma clase, pero son entidades completamente independientes. Si se llama un método en una instancia específica, esta lo ejecuta, pero demás instancias no se ven afectadas por este comando.

**Herencia**  
En POO diferentes clases pueden compartir atributos y métodos utilizando _herencia_. En esta dinámica, a la clase hija que hereda las características se le llama _clase derivada_ o _subclase_. Mientras que la clase padre que brinda las características se llama _clase base_ o _superclase_. A la clase hija se le puedan agregar nuevos métodos y atributos que la clase padre no tiene. Por esto, la herencia permite reciclar código, y es un tipo de relación.  

**Polimorfismo**  
El polimorfismo está muy relacionado con la herencia, y permite tratar dos objetos diferentes como si fueran el mismo. Una subclase puede modificar alguno de los métodos que heredó, eso se llama _sobreescritura_.  
Un __método abstracto__ es un método que no tiene detalles de implementación, solo tiene el nombre y los parámetros, y es heredado por la clase hija. Luego, la subclase puede agregarle las especifaciones y pasa a ser un _método concreto_. El polimorfismo se logra con el uso de herencia y sobreescritura.

**Sobrecarga**
Consiste en tener varios métodos que se llamen igual, pero que se diferencian en sus parámetros.

**Modularidad**  
La modularidad permite agrupar lógicamente abstracciones (que son clases) relacionadas. Cada agrupamiento de estos realizados, se vuelve un _módulo reutilizable_ que puede ser utilizado en diferentes proyectos, es decir, se practica la reutilización de código. Implementar módulos es una buena práctica.

**Dinámica**
Se hizo una dinámica en grupos, en donde cada uno investigaba sobre: Java, JVM, ByteCode, Java API, JDK y

--> Java: es un lenguaje de programación orientada a objetos, y es de los lenguajes POO más completos. Una de sus características es su portabilidad.

--> JVM: el Java Virtual Machine se ejecuta justo después del hardware, y por esto es que el lenguaje Java es portable, es decir, un programa creado en Java puede correrse en diferentes plataformas y sistemas operativos gracias a la JVM. Los códigos de Java se comunican con la JVM, y esta con el hardware.

--> ByteCode: los programas de Java no se compilan, si no que generan el ByteCode que interactúa con la JVM.

--> Java API: consiste en todas las clases y paquetes ya predeterminados (incluidos) en Java, para uso del programador.

--> JRE: es el Java Runtime Environment, y consiste en el JVM más algunas clases propias de Java.

--> JDK: Java Development Kit incluye la API y otras herramientas como el Debugger.