# **Interfaces en Java**
## **Que es una interface en Java**
### Es similar a un clase abstracta, en la que se puede especificar uno a mas métodos que no tienen cuerpo. Esos métodos deben ser implementados por una clase para que se definan sus acciones.
### Para implementar una interfaz, una clase debe proporcionar cuerpos para los métodos descritos por la interfaz. Cada clase es libre de determinar los detalles de su propia implementación. Dos clases pueden implementar la misma interfaz de diferentes maneras, pero cada clase aún admite el mismo conjunto de métodos. Por lo tanto, el código que tiene conocimiento de la interfaz puede usar objetos de cualquier clase, ya que la interfaz con esos objetos es la misma.
## **Interface en el nuevo JDK**
### JDK 8 agregó una función a interface que hizo un cambio significativo en sus capacidades. Antes de JDK 8, una interfaz no podía definir ninguna implementación de ningún tipo. Por lo tanto, antes de JDK 8, una interfaz podría definir solo el qué, pero no el cómo, como se acaba de describir. JDK 8 cambió esto.
### Hoy, es posible agregar una implementación predeterminada a un método de interfaz. Además, ahora se admiten los métodos de interfaz estática y, a partir de JDK 9, una interfaz también puede incluir métodos privados. Por lo tanto, ahora es posible que la interfaz especifique algún comportamiento.
### Aquí hay una forma general simplificada de una interfaz tradicional:
