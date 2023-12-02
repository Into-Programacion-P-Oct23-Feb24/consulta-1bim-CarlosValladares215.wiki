
***

## 1. ¿Cómo ingresar datos por teclado en Python? 

***

Para ingresar datos por teclado en Python se usa la función **"input()"**. Esta función generará una interrupción en el programa, esperando un dato por entrada.

Existen diversas formas de ingresar datos por teclado en Python, y una de ellas es tan solo dejar el **"input()"**, pero si se requiere guardar el dato que el usuario digite por pantalla se deberá usar una variable de la siguiente forma **"variable = input()"**. Incluso, si se desea se podrá poner un texto que guie al usuario al momento de digitar un valor, como por ejemplo **"variable = input("Ingrese su nombre: ")"**, sin embargo el dato que el usuario digite se guardará como cadena, es por ello que para querer ingresar datos de tipo entero o decimal se realizan las siguientes  fórmulas:

* Para datos de tipo cadena: **input()**

* Para datos de tipo entero: **int(input())**

* Para datos de tipo decimal: **float(input())**

***

## 2. Condicionales en Python y ciclo while en Python

***

<h3 align="center"> Condicionales </h3>

Las condicionales en Python permiten establecer una serie de condiciones al interior de nuestro programa, que nos ayuda a determinar qué acciones llevar a cabo dadas ciertas circunstancias. 

En python existen dos formas de realizar una condicional, esta la condicional simple y la condicional compuesta.

**1. Condicional simple:**

La palabra clave **if** inicia la condicional y solo se ejecuta cuando la condición propuesta es verdadera, además se deberá poner al final de la línea unos dos puntos, la palabra clave **else** funciona cuando la condición realizada en **if** es falsa, y asi mismo en su misma línea de código termina con dos puntos
La estructura de la condicional simple es la siguiente:

```
if condicion == condicion2:
       print("Si es verdadero")
else:
       print("Si es falso")
```

 
**2. Condicional compuesta:**

En este caso se agrega como segunda opción la palabra clave **elif**, la cual se ejecuta una vez que la condición del **if** es falsa y su condición es verdadera
La estructura de la condicional compuesta es la siguiente:

```
if condicion = condicion2:
       print("Caso verdadero")
elif condicion > condicion2:
       print("Caso verdadero 2")
else:
       print("Si es falso")
```

<h3 align="center"> Ciclo Repetitivo </h3>

**Ciclo While:**

Los ciclos **while** son una estructura cíclica, que nos permite ejecutar una o varias líneas de código de manera repetitiva sin necesidad de tener un valor inicial e incluso a veces sin siquiera conocer cuando se va a dar el valor final que esperamos. En Python este ciclo repetitivo consta de la palabra clave **while** que se encarga de iniciar esta estructura repetitiva y también de verificar si la condición es verdadera, así mismo al final de la línea de código se deberá poner dos puntos. El ciclo while tiene la siguiente estructura

```
n = 0 
while n != 6:
       n = n + 1
       print("Numero",n)
```
### Fuentes de informaciónn

**Fuentes de información 1:** [¿Cómo ingresar datos por teclado en Python?](https://www.programarya.com/Cursos/Python/entrada-y-lectura-de-datos)

**Fuentes de información 2:** [Condicionales en Python](https://www.programarya.com/Cursos/Python/Condicionales)

**Fuentes de informacion 3:** [Ciclo Repetitivo](https://www.programarya.com/Cursos/Python/Ciclos/Ciclo-while)
