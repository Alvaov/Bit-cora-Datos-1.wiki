# Bitácora
Al inició de la clase un estudiante de cada grupo de mesa escribió los conceptos vistos en la clase anterior. 

Luego de la explicación de los estudiantes acerca de cada concepto el profesor brindó la definición formal de los conceptos del OOP y ejemplos que servirán para referirse a ellos a lo largo de todo el curso


# Apuntes de Clase:

## Paradigma orientado a objetos

Nos permite analizar, diseñar y construir programas bajo el hecho de analizar objetos.
Conceptos

> Interfaz: Es una forma de interactuar, por medio de comandos de interacción

* Abstracción: Es una representación no exacta de la realidad.
* Encapsulamiento: Capacidad de ocultar los atributos y el comportamiento de un objeto
Cuando se tiene una entidad (objeto o instancia), se le asignan atributos y
comportamientos de una entidad en específico. Es la propiedad de esconder información que
tenga un objeto adentro.
Pensemos en el microondas…
Se interactúa con una interfaz, (los botones) uno NO hace que caliente, que gire, que se
acabe el tiempo, solo el tiempo porque se ENCAPSULAN.
“Al encapsular, simplificamos”

* Clases: Es un molde, me permite determinar los atributos que va a tener un objeto, PERO no
determina por sí mismo al objeto que se cree en ese “molde”. ^
“Bosquejo de como me va a quedar el objeto, pero no me da el objeto como tal”.
Determinar qué ocupo de esos objetos (atributos y comportamiento) para crear la clase.
* Atributos: Es un elemento de datos de un objeto, son espacios en memoria que puedo cambiarles
el dato que tienen en memoria.
* Métodos: Son las operaciones que nos permiten editar los atributos de un objeto
Al crear métodos lo que se hace a fin de cuentas es crear una interfaz de objetos, es decir, lo que
pueden hacer un objeto, por ejemplo, si un objeto no puede acceder a esos métodos ya no forma
parte de la interfaz
* Instancia (== objeto): proceso de instanciación es mediante el cual yo creo instancias u objetos a
través de las clases creadas.

> “El cambio de una instancia no cambia a otra instancia”.

* Herencia: El padre le hereda a su hijo, una clase puede relacionarse con otra, es decir, el padre le
hereda atributos y comportamientos al hijo y este puede añadir los propios.
A la clase padre se le suele llamar clase abstracta pues está sin definir. No se deben crear objetos a
partir de clases abstractas solo concretas.
* Polimorfismo: capacidad de tratar objetos diferentes como si fuera uno mismo. 
*Sobreescritura: modificar algún método de un padre a un hijo, que esto es distinto a Sobrecarga.
* Sobrecarga: si existen métodos que se llamen igual, pero con distintos parámetros o tipos Java
identifica el método adecuado según los parámetros que se le envíen. Característica de OOP.

> “Herencia + sobreescritura = Polimorfismo en OOP”
* Modularidad: un agrupamiento lógico de abstracciones (de clases).
Módulo = conjunto de funciones = paquete (el package)
Lo importante del módulo es poder reutilizar esa información específica (y no arrastrar todo el
proyecto).