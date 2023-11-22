# Método Simpson
El método de Simpson es una técnica numérica utilizada para aproximar el valor de una integral definida. Se basa en dividir el área bajo una curva en segmentos pequeños y utiliza polinomios de segundo grado para aproximar cada uno de estos segmentos. La fórmula básica del método de Simpson para aproximar la integral de una función f(x) en el intervalo [a, b] con n subintervalos es:

![image](https://github.com/Camello15/Consulta-PF---Camilo-Velepucha/assets/116181666/9bead5fc-bf9d-4b39-8616-8b8b653eaa27)

donde h es la longitud de cada subintervalo y Xi son los puntos de evaluación dentro de cada subintervalo.
Curiosidad: El método de Simpson lleva el nombre del matemático británico Thomas Simpson, quien lo introdujo a mediados del siglo XVIII. Simpson fue un matemático autodidacta y también se le atribuye la regla de Simpson 1/3, una versión específica del método de Simpson para el caso en que el número de subintervalos es par. Este método es especialmente útil para funciones suaves y bien comportadas, proporcionando aproximaciones más precisas en comparación con métodos más simples, como la regla del trapecio.
# Explicación del código
![image](https://github.com/Camello15/Consulta-PF---Camilo-Velepucha/assets/116181666/3eac8a63-8d0d-40e8-a97c-ed6a7034291a)

Esta función contiene 2 valores xm que calcula la media de X y resultado que es la función Simpson. Se le asigna 3 parámetros a y b que son los intervalos y f que son las funciones independientes.

![image](https://github.com/Camello15/Consulta-PF---Camilo-Velepucha/assets/116181666/2bf5e5d1-926d-49f9-bf81-bfb5a28a3afc)

Esta función calcula el error entre el valor esperado y el valor obtenido.

![image](https://github.com/Camello15/Consulta-PF---Camilo-Velepucha/assets/116181666/f7b9ab48-1fc1-4d2f-8900-59e98897f24a)

Esta función recibe como parámetro el termino independiente X y se le asigna la función independiente, luego contamos con el resultado al cual se le llama la función "Integración" y se le asigna como parámetros los intervalos a, b y la función.