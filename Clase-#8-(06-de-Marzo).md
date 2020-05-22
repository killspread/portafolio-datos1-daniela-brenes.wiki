Se realizó el segundo quiz del curso.  
También se habló de la segunda tarea extraclase, y de las revisiones de la primera tarea para la siguiente semana.

## Patrones Creacionales  
Aísla el proceso de instanciación. Se enfoca en:  
--> Encapsular el conocimiento sobre cuáles clases concretas usa el sistema.  
--> Oculta el método en el que se crean las instancias.

### Singleton  
Se asegura de que una clase tenga solo una instancia, e implementa una forma única o global de accesar a esa instancia. Singleton define un método static que le permite al cliente accesar a su única instancia. Se aplica cuando se necesita exactamente solo una instancia de la clase, o un único punto de acceso, como por ejemplo en los sistema bancarios.

![singleton](https://user-images.githubusercontent.com/48813191/76281686-71dbd600-625b-11ea-90d7-058ea5fbe2b2.png)

### Abstract Factory  
Le interesa proveer una interfaz para crear familias de objetos relacionados o independientes sin especificar su clase concreta. Por ejemplo, una familia de productos como carros, puede tener diferentes modelos, como Hyudai, Nissan...
Aplicar cuando:  
--> Un sistema debe ser independiente de cómo sus productos son creados.  
--> El sistema debe ser configurado con una de múltiples familias de productos.  
--> Cuando queremos dar una librería de productos y revelar solo su interfaz, no su implementación.

![abstractfactory](https://user-images.githubusercontent.com/48813191/76281727-8f10a480-625b-11ea-97dc-d84b676948dd.png)

## Patrones Estructurales  
Se enfatiza en la composición de objetos para obtener nuevas funcionalidades. Le concierne la manera en que los objetos y clases usan composición para formar estructuras más grandes.  
  
### Facade
Su propósito es proveer una interfaz unificada a un grupo de interfaces en un subsistema. La fachada define una interfaz de alto nivel que hace a un subsistema más fácil de hacer. Se tienen clientes que se comunican con los subsistemas indirectamente a través de la fachada. Así los clientes no deberían tener acceso directo a los objetos de los subsistemas.  
Aplica cuando se quiere proveer una interfaz sencilla para muchos subsistemas complejos. También para mostrar una vista fácil del subsistema para el cliente, toda la ingeniería del sistema se le oculta. Otra razón es cuando hay muchas dependencias entre clientes y las clases de implementación. Permite desacoplar a los clientes de los subsistemas, y generar una acoplación fuerte entre clientes y la fachada, y la fachada y los subsistemas.

![facade](https://user-images.githubusercontent.com/48813191/76281775-b23b5400-625b-11ea-80ee-fba142685a31.png)

### Adapter  
Su propósito es convertir la interfaz de una clase en otra interfaz que los clientes esperan. Permite a dos clases trabajar juntas cuando antes no podían. Aplica cuando se quiere usar una clase que ya existe pero la interfaz de esa clase no es compatible con lo que se necesita.

![adapter](https://user-images.githubusercontent.com/48813191/76281808-cda65f00-625b-11ea-8f60-47257a2cc4e8.png)

## Patrones de comportamiento  
Les conciernen los algoritmos y la asignación de responsabilidades entre varios objetos para obtener nuevas funcionalidades. Describe los patrones de comunicación entre clases u objetos.  

### Observer  
Propósito: define una dependencia de uno-a-muchos, en donde si en el objeto único hubo un cambio, todos los demás "listeners" se dan cuenta. Una implementación puede ser que si hay un cambio, el propio objeto único se da cuenta y notifica a los demás. Aplica cuando la abstracció que se intenta hacer tiene dos aspectos: uno dependiente de otro. También cuando el cambio en un objeto requiere cambiar otros y no se sabe cuántos otros hay. Y cuando un objeto debe poder notificar a otros.

![observer](https://user-images.githubusercontent.com/48813191/76281960-f9294980-625b-11ea-91b8-e8e3d40a4dfb.png)

Consecuencias:  
--> Desacoplan al sujeto del observador.  
--> Los observadores no tienen conocimiento de la presencia de los otros y no saben el costo de cada cambio en todo el sistema.  
--> Es difícil para los observadores saber qué cambió.

**Tarea moral para la siguiente clase**: investigar qué es un patrón de arquitectura, y sobre el patrón MVC (Model View Controller).