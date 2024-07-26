# Herencia en Python

La herencia en Python es un concepto de programación orientada a objetos que permite a una clase heredar atributos y métodos de otra clase. La clase que hereda se llama «clase derivada» o «subclase», y la clase de la que se heredan los atributos y métodos se llama «clase base» o «superclase».

No es casualidad que la herencia en Python funcione como un árbol genealógico. Dentro de la estructura del código encontrarás clases base con una serie de atributos y métodos que heredarán las subclases.

* **Clase base**, también conocida como superclase o padre. Contiene atributos que heredarán las clases derivadas.
* **Clase derivada**, hija o subclase, hereda de la superclase. Pero también puede añadir nuevos atributos o extenderlos en las siguientes clases.

> ### Métodos

Además de las clases, la herencia en Python también funciona a través de métodos. Son funciones que están asociadas a un objeto particular y se definen en instancias dentro de una clase.

Cuando se introduce la instancia, el método accede a los atributos. También hay otro tipo de método: el que es estático. De tal forma que el llamamiento se hace directamente sin necesidad de crear una instancia.

> ### Implementando herencia simple

Implementar herencias simples en Python significa crear relaciones en las que una subclase solo responde a una clase base. Por poner un ejemplo: Golondrina sería una subclase de Pájaro, que sería su clase padre y de la extraería los atributos.

> ### Implementar la herencia múltiple

En el caso de una herencia múltiple, la clase derivada puede responder a distintas super clases. Por ejemplo, la subclase murciélago podría responder a las super clases mamífero y ave. Extraería los atributos de ambas clases.

![imagen](https://www.glosarioit.com/GloImg/Herencia.png)


***

# Polimorfismo en Python

Utilizando polimorfismo podemos invocar un mismo método de diferentes objetos y obtener diferentes resultados según la clase de estos.

Esto significa que podemos llamar a un método exactamente igual a otro y el interprete automáticamente detectará a cual de ellos nos referimos según diversos parámetros, por ejemplo el tipo de dato que pasamos como argumento al momento de llamarlo, la clase a la que pertenece, o hasta podemos especificarle a que método nos referimos. El polimorfismo esta estrictamente ligado al concepto de **Herencia.**

> ### Polimorfismo en métodos definidos por el usuario.

Un método definido por el usuario en el lenguaje de programación Python son métodos que crea el usuario y se declara utilizando la palabra clave def con el nombre de la función.

El polimorfismo en el lenguaje de programación Python se logra mediante la sobrecarga y anulación de métodos. Python define métodos con la palabra clave **def** y con el mismo nombre tanto en la clase secundaria como en la primaria.

> ### Polimorfismo en funciones

Las funciones integradas en Python están diseñadas y son compatibles para ejecutar varios tipos de datos. En pitón, Len() es una de las funciones clave integradas.

Funciona con varios tipos de datos: lista, tupla, cadena y diccionario. La función `Len ()` devuelve información definitiva alineada con estos muchos tipos de datos.

![imagen1](https://www.guru99.com/images/polymorphism-in-python-1.webp)

***
### Bibliografia

* https://atareao.es/pyldora/la-herencia-en-python/
* https://www.tokioschool.com/noticias/herencia-en-python/
* https://www.guru99.com/es/polymorphism-in-python.html
* https://pythones.net/polimorfismo-sobrecarga-metodos/
