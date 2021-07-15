# **Interfaces en Java**
## **Que es una interface en Java**
### Es similar a un clase abstracta, en la que se puede especificar uno a mas métodos que no tienen cuerpo. Esos métodos deben ser implementados por una clase para que se definan sus acciones.
### Para implementar una interfaz, una clase debe proporcionar cuerpos para los métodos descritos por la interfaz. Cada clase es libre de determinar los detalles de su propia implementación. Dos clases pueden implementar la misma interfaz de diferentes maneras, pero cada clase aún admite el mismo conjunto de métodos. Por lo tanto, el código que tiene conocimiento de la interfaz puede usar objetos de cualquier clase, ya que la interfaz con esos objetos es la misma.
## **Interface en el nuevo JDK**
### JDK 8 agregó una función a interface que hizo un cambio significativo en sus capacidades. Antes de JDK 8, una interfaz no podía definir ninguna implementación de ningún tipo. Por lo tanto, antes de JDK 8, una interfaz podría definir solo el qué, pero no el cómo, como se acaba de describir. JDK 8 cambió esto.
### Hoy, es posible agregar una implementación predeterminada a un método de interfaz. Además, ahora se admiten los métodos de interfaz estática y, a partir de JDK 9, una interfaz también puede incluir métodos privados. Por lo tanto, ahora es posible que la interfaz especifique algún comportamiento.
### Aquí hay una forma general simplificada de una interfaz tradicional:
![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-JAOC1930/blob/main/WhatsApp%20Image%202021-07-15%20at%202.21.04%20PM.jpeg)

### Para una interfaz de nivel superior, acceso es public o no se usa. Cuando no se incluye ningún modificador de acceso, los resultados de acceso predeterminados y la interfaz solo están disponibles para otros miembros de su paquete. Si se declara como public, la interfaz puede ser utilizada por cualquier otro código. (Cuando una interfaz se declara public,, debe estar en un archivo del mismo nombre.) nombre es el nombre de la interfaz y puede ser cualquier identificador válido.
### Las variables declaradas en una interfaz no son variables de instancia. En cambio, son implícitamente public, final, y static, y deben inicializarse. Por lo tanto, son esencialmente constantes.
### Aquí hay un ejemplo de una definición de interfaz. Especifica la interfaz a una clase que genera una serie de números.
![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-JAOC1930/blob/main/WhatsApp%20Image%202021-07-15%20at%202.29.46%20PM.jpeg)

## **Implementación de interfaces**
### Una vez que se ha definido una interfaz, una o más clases pueden implementar esa interfaz. Para implementar una interfaz, incluya la cláusula  en una definición de clase y luego cree los métodos requeridos por la interfaz. La forma general de una clase que incluye la cláusula de implements se ve así:
![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-JAOC1930/blob/main/WhatsApp%20Image%202021-07-15%20at%202.35.01%20PM.jpeg)

### Para implementar más de una interfaz, las interfaces se separan con una coma.

# Principio de segregación de la interfaz
### Este principio establece que los clientes no deberían verse forzados a depender de interfaces que no usan.

### Dicho de otra manera, cuando un cliente depende de una clase que implementa una interfaz cuya funcionalidad este cliente no usa, pero que otros clientes sí usan, este cliente estará siendo afectado por los cambios que fuercen otros clientes en dicha interfaz.

### Imaginemos que queremos definir las clases necesarias para albergar algunos tipos de aves. Por ejemplo, tendríamos loros, tucanes y halcones:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-JAOC1930/blob/main/WhatsApp%20Image%202021-07-15%20at%202.45.16%20PM.jpeg)

### Hasta aquí todo bien. Pero ahora imaginemos que queremos añadir a los pingüinos. Estos son aves, pero además tienen la habilidad de nadar. Podríamos hacer esto:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-JAOC1930/blob/main/WhatsApp%20Image%202021-07-15%20at%202.47.16%20PM.jpeg)

### El problema es que el loro no nada, y el pingüino no vuela, por lo que tendríamos que añadir una excepción o aviso si se intenta llamar a estos métodos. Además, si quisiéramos añadir otro método a la interfaz IAve, tendríamos que recorrer cada una de las clases que la implementa e ir añadiendo la implementación de dicho método en todas ellas. Esto viola el principio de segregación de interfaz, ya que estas clases (los clientes) no tienen por qué depender de métodos que no usan.

### Lo más correcto sería segregar más las interfaces, tanto como sea necesario. En este caso podríamos hacer lo siguiente:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-JAOC1930/blob/main/WhatsApp%20Image%202021-07-15%20at%202.48.48%20PM.jpeg)

### Así, cada clase implementa las interfaces de la que realmente necesita implementar sus métodos. A la hora de añadir nuevas funcionalidades, esto nos ahorrará bastante tiempo, y además, cumplimos con el primer principio.

