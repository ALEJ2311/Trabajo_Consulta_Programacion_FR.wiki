**Programación Funcional y**
**Reactiva**

Trabajo de consulta

Higher Order Functions
***
Objetivos:
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.

***
**Método de integración numérica Simpson 1/3**

La Regla de Simpson 1/3 es un método de integración numérica que se utiliza para aproximar el valor de una integral definida cuando:

* La función no tiene una solución analítica sencilla (no se puede integrar “a mano”).

* La función solo se conoce mediante cálculos puntuales.

* Se requiere una aproximación rápida y precisa.

Es más precisa que métodos más simples como el trapecio y se basa en aproximar la curva mediante un polinomio cuadrático, lo cual mejora la exactitud del área calculada.
 
**Formula:**

<img width="309" height="66" alt="image" src="https://github.com/user-attachments/assets/3c35c8d7-12fa-46c5-97b8-606aca6e9030" />

**Componentes:**

𝑎 → límite inferior

𝑏 → límite superior

𝑥ˉ → punto medio del intervalo:

<img width="94" height="41" alt="image" src="https://github.com/user-attachments/assets/2a115ffa-4cef-4239-b425-bcd99a5e8b95" />

**IMPLEMENTACION EN SCALA:**

Como se puede observar en la imagen, se creó la función integralSimp, la cual es una función de orden superior, pues recibe como parámetro otra función del tipo Double => Double. A través de esta función anónima enviamos nuestra f(x), que será evaluada en los puntos necesarios para aplicar la regla de Simpson 1/3.
Además, integralSimp recibe los límites inferior (a) y superior (b), y con estos valores se calcula la aproximación de la integral definida usando la fórmula correspondiente.

<img width="655" height="87" alt="image" src="https://github.com/user-attachments/assets/b22b0778-34a6-4528-994b-f5aaa51957c9" />

***

**CALCULO DE MARGEN DE ERROR:**

Como podemos obversar, se crea otra funcion la cual tiene el trabajo de calcular el margen de error entre el valor obetnido y el valor resultante del calculo de la integral usando nuestra funcion de orden superior.

<img width="581" height="90" alt="image" src="https://github.com/user-attachments/assets/fdd2a40c-efcc-44df-895d-c68ea7d6503b" />

***

**RESULTADO DEL USO DE LA FUNCION DE ORDEN SUPERIOR:**

Primeramente declaramos nuestas funciones f(x) que vamos a evaluar y por consiguiente llamaremos a nuestra funcion **integralSimp**, enviandole sus parametros correspondientes.

<img width="859" height="481" alt="image" src="https://github.com/user-attachments/assets/08296f4e-361f-4d3f-ba8b-7f6ecf799591" />

<img width="371" height="216" alt="image" src="https://github.com/user-attachments/assets/e39d8b1b-1537-48fe-b6a3-be6a49a6956a" />

***

**RESULTADO DEL USO CALCULO DE MARGEN DE ERROR**

**VALORES ESPERADOS:**

<img width="326" height="429" alt="image" src="https://github.com/user-attachments/assets/fac624f8-110b-4ca3-87a6-3ea854a77dba" />

**VALORES DE ERROR ENTRE ESPERADOS Y RESULTANTES:**

<img width="414" height="222" alt="image" src="https://github.com/user-attachments/assets/4a2952a8-134b-477d-9037-a028b9758f38" />

**Conclusiones:**

* La implementación de la regla de Simpson 1/3 permitió aplicar conceptos fundamentales de la programación funcional, especialmente el uso de funciones de orden superior. El método se adaptó de forma sencilla a Scala y demostró ser una herramienta precisa para aproximar integrales definidas.
* Este trabajo fortaleció la comprensión de las funciones de orden superior en Scala y su aplicación práctica dentro del cálculo numérico. Implementar la regla de Simpson 1/3 ayudó a conectar teoría matemática con programación funcional, mostrando cómo ambos campos pueden integrarse para resolver problemas reales.
* El uso de una función como parámetro permitió generalizar el método, facilitando la evaluación de cualquier 𝑓(𝑥) dentro del intervalo definido.