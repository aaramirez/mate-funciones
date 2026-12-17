---
titulo: "Fórmulas, dominio y rango"
curso: "Funciones"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Fórmulas, dominio y rango

*Una calculadora responde casi todo, pero hay entradas que rechaza: pruébale 1 ÷ 0 o la raíz de −4. Esas negativas no son un defecto: son el dominio de la fórmula, el conjunto de números con los que sí se puede trabajar. Este capítulo enseña a decidir ese conjunto mirando las operaciones, a encontrar el rango mirando la gráfica, a armar funciones por tramos, a despejar la fórmula inversa y a no perder la exactitud cuando calcula una computadora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Funciones definidas por una fórmula

Una fórmula es una receta: dice qué hacerle al número que entra. «Multiplícalo por dos y réstale uno» es la receta de $2x-1$. Lo que la receta no dice es qué números pueden entrar. Eso hay que averiguarlo, y de eso trata el capítulo.

> **Imagínalo así.** Piensa en una licuadora con una etiqueta que dice «frutas». La receta (licuar, agregar hielo) funciona con una mora, un mango o una banana, pero no con una piedra. El conjunto de lo que la máquina acepta es su dominio; el conjunto de lo que puede servir en el vaso es su rango.

**Definición 2.1** (función dada por una fórmula). Una **función dada por una fórmula** (*function defined by a formula*) es una expresión $E(x)$ junto con un conjunto $A\subseteq\mathbb{R}$ de entradas: $f(x)=E(x)$ para $x\in A$. El conjunto $A$ es el **dominio** (*domain*), que se escribe $\operatorname{dom}f$. Si no se dice cuál es, se toma el mayor conjunto de reales para el que $E(x)$ tiene sentido: el **dominio natural** (*natural domain*).

El dominio no es un adorno: dos funciones son iguales cuando tienen el mismo dominio y la misma regla, como se vio en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html). Con la misma fórmula $x^2$, la función $f\colon\mathbb{R}\to\mathbb{R}$ y la función $g\colon[0,\infty)\to\mathbb{R}$ son distintas: $f(-2)=f(2)$, así que $f$ repite valores, y $g$ no. Un contraejemplo más sutil: $\dfrac{x^2}{x}$ y $x$ se parecen, pero la primera no existe en $0$ y la segunda sí; son funciones distintas aunque las gráficas coincidan casi en todas partes.

*Diagrama: **La fórmula como máquina con filtro.** La función $f(x)=1/(x-2)$. A la izquierda, el conjunto de entradas permitidas (el dominio, $x\ne 2$) con $x=0,1,3,4$; en medio, la máquina; a la derecha, las salidas $-1/2$, $-1$, $1$ y $1/2$ en el conjunto del rango. Abajo, la entrada $x=2$ choca con una barrera naranja («÷ 0: se detiene») y en la salida el $y=0$ aparece punteado: ninguna entrada lo produce.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-1))

Una fórmula no es la única manera de dar una función: también sirven una tabla, una gráfica o un programa, y una misma función puede tener varias fórmulas. Aquí se trabaja con las que se escriben con las operaciones de siempre, porque son las que dejan su dominio a la vista.

## El dominio natural: denominadores, raíces y logaritmos

Cada operación de una fórmula pone, por su cuenta, una condición sobre $x$. Hay tres que prohíben valores: el denominador de un **cociente** (*quotient*), el radicando de una raíz de índice par y el argumento de un logaritmo.

*Diagrama: **Tres operaciones que prohíben valores.** Tres paneles con su gráfica. $y=1/x$: la vertical $x=0$ en naranja y la regla «el denominador no puede ser 0» ($x\neq0$). $y=\sqrt{x}$: la gráfica nace en el origen y el lado izquierdo está sombreado, porque la raíz de un negativo no es real ($x\ge0$). $y=\ln x$: la gráfica se pega al eje $y$ sin tocarlo y el lado izquierdo está sombreado ($x>0$).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-2))

- **Cociente:** $\dfrac{a}{b}$ exige $b\neq 0$.
- **Raíz de índice par:** $\sqrt[n]{a}$ con $n$ par exige $a\ge 0$ (con $n$ impar, como $\sqrt[3]{a}$, no hay condición).
- **Logaritmo:** $\ln a$ y $\log_b a$ exigen $a>0$.

Hay más prohibiciones que aparecen con otras funciones: la tangente no existe donde el coseno vale $0$, y una potencia con $x$ en el exponente, como $x^x$, pide base positiva. Cada capítulo sobre una función nueva agrega la suya a esta lista.

**Proposición 2.2** (dominio de una suma, un producto y un cociente). Si $f$ y $g$ son funciones, entonces $\operatorname{dom}(f+g)=\operatorname{dom}(f\cdot g)=\operatorname{dom}f\cap\operatorname{dom}g$ y $\operatorname{dom}(f/g)=\operatorname{dom}f\cap\operatorname{dom}g\cap\{x: g(x)\ne 0\}$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#c02-dom-operaciones).** Para sumar, multiplicar o dividir los valores $f(x)$ y $g(x)$ hace falta que los dos existan, así que $x$ tiene que estar en los dos dominios. En el cociente, además, el divisor no puede ser $0$. $\blacksquare$

∎

El método sale de la proposición: se recorre la fórmula, se anota cada condición, se resuelve cada una y se **intersecan** (*intersect*: se toman los valores comunes a todas) las soluciones. Las condiciones del tipo «$\ge 0$» o «$>0$» se resuelven con una **tabla de signos** (*sign table*): se marcan los puntos donde cada factor cambia de signo y se mira el signo en cada intervalo.

**Ejemplo 2.3** (dominio de una raíz de un cociente). Halla el dominio natural de $f(x)=\sqrt{\dfrac{x+1}{x-2}}$. Hay dos operaciones: el cociente exige $x\neq2$ y la raíz exige $\dfrac{x+1}{x-2}\ge0$. El numerador cambia de signo en $-1$ y el denominador en $2$. En $(-\infty,-1)$ ambos son negativos y el cociente es positivo; en $(-1,2)$ el numerador es positivo y el denominador negativo, así que el cociente es negativo; en $(2,\infty)$ ambos son positivos. En $x=-1$ el cociente vale $0$ y $\sqrt{0}=0$ existe. Luego $\operatorname{dom}f=(-\infty,-1]\cup(2,\infty)$.

*Diagrama: **La tabla de signos de $\sqrt{(x+1)/(x-2)}$.** Una recta con los puntos críticos $-1$ y $2$ y tres intervalos. Las filas $x+1$, $x-2$ y el cociente muestran su signo en cada intervalo (verde para $+$, naranja para $-$), con un $0$ en el $-1$ y un círculo vacío donde el cociente no existe, en el $2$. Debajo, la fila de la raíz: sí en $(-\infty,-1]$, no en $(-1,2)$ y sí en $(2,\infty)$, con punto lleno en $-1$ y círculo vacío en $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-3))

Otro caso con tres condiciones a la vez: $g(x)=\dfrac{\ln(x^2-1)}{x-3}$. El logaritmo pide $x^2-1>0$, es decir, $x<-1$ o $x>1$. El denominador pide $x\neq3$. La intersección es $(-\infty,-1)\cup(1,3)\cup(3,\infty)$.

> **Laboratorio interactivo: Dominio en sombra: escribe una fórmula y mira qué parte del eje x queda prohibida y por qué**
>
> Escribe una fórmula en $x$ o elige un ejemplo. Las franjas sobre el eje $x$ marcan lo prohibido y su color dice por qué: naranja, un denominador que vale $0$; rosa, una raíz de un negativo; morado, un logaritmo de un número que no es positivo. La lectura da el dominio y explica cada condición. Arrastra el punto naranja del eje para probar valores: el laboratorio dice por qué uno está prohibido.
>
> Escribe con ^ para potencias y con sqrt(…), ln(…), log10(…), abs(…), exp(…), cbrt(…) para las funciones. Arrastra el punto naranja sobre el eje, o usa el deslizador, para probar un valor. El laboratorio analiza de −60 a 60.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-1

El dominio se calcula **antes** de simplificar. La fórmula $\dfrac{x^2-1}{x-1}$ prohíbe $x=1$, aunque se simplifique a $x+1$, que no lo prohíbe; el hueco que queda en $1$ se estudia en el [capítulo 7](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html). Y no hace falta saber de antemano qué valor da la fórmula en un punto prohibido: basta con que la operación no se pueda hacer.

> **En la práctica.** **Dominios en el software.** Una hoja de cálculo avisa del dominio con códigos: `=1/0` muestra `#DIV/0!` y `=RAIZ(-4)` muestra `#NUM!`. En Python, `math.sqrt(-4)` lanza un error de dominio, mientras que NumPy devuelve `nan` («no es un número»). Quien programa una fórmula tiene que decidir qué hacer con esas entradas, y esa decisión es el dominio de la función.

## El rango y cómo encontrarlo

El dominio se decide antes de calcular; el rango se descubre después. Es el conjunto de todo lo que la función puede devolver.

**Definición 2.4** (rango). El **rango** (*range*) de $f$ es el conjunto de sus valores: $\operatorname{rango}f=\{f(x): x\in\operatorname{dom}f\}$. En Lógica y conjuntos se llama imagen de $f$.

El rango de $x^2$ es $[0,\infty)$, no $\mathbb{R}$: ningún cuadrado es negativo. El rango de $2x+1$ es $\mathbb{R}$, porque cualquier número $y$ sale de $x=(y-1)/2$. Que un valor esté en el rango se decide preguntando si alguna entrada lo produce.

**Proposición 2.5** (criterio de la recta horizontal). Un número $k$ pertenece a $\operatorname{rango}f$ si y solo si la ecuación $f(x)=k$ tiene al menos una solución $x\in\operatorname{dom}f$, es decir, si y solo si la recta horizontal $y=k$ corta la gráfica de $f$.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#c02-recta-horizontal).** Es la definición reescrita: $k=f(x)$ para algún $x$ del dominio quiere decir que $(x,k)$ está en la gráfica, y ese punto está sobre la recta $y=k$. $\blacksquare$

∎

Hay tres maneras de usar el criterio. **Con la gráfica**: se proyecta la curva sobre el eje $y$ y se lee qué altura cubre. **Acotando**: se reescribe la fórmula para ver que no baja de cierto número. Por ejemplo, $x^2-2x+3=(x-1)^2+2\ge 2$, con igualdad en $x=1$, y cualquier $k\ge 2$ sale de $x=1\pm\sqrt{k-2}$; el rango es $[2,\infty)$. **Despejando**: se intenta resolver $f(x)=k$ para $x$ y se mira qué $k$ lo impiden (la sección de despejar hace esto con cocientes).

*Diagrama: **La sombra de la gráfica.** A la izquierda, $y=\sqrt{4-x^2}$ (media circunferencia): su sombra sobre el eje $x$ es $[-2,2]$ (el dominio, con los dos extremos llenos) y sobre el eje $y$, $[0,2]$ (el rango). A la derecha, $y=1/(x^2+1)$: el dominio es todo el eje $x$ y el rango es $(0,1]$, con un círculo vacío en $0$ porque la curva se acerca al eje sin tocarlo y un punto lleno en $1$. Los puntos naranjas y sus líneas punteadas muestran cómo cada punto de la curva se proyecta a los dos ejes.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-4))

El segundo ejemplo muestra la diferencia entre **máximo** y **cota que no se alcanza**: $1/(x^2+1)$ llega a $1$ (en $x=0$), pero nunca a $0$, que es solo su ínfimo, como en el [capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html).

**Ejemplo 2.6** (rango de una raíz de un cociente). La función del ejemplo anterior, $f(x)=\sqrt{\frac{x+1}{x-2}}$, tiene dominio $(-\infty,-1]\cup(2,\infty)$. Para su rango, se escribe el cociente como $\dfrac{x+1}{x-2}=1+\dfrac{3}{x-2}$ (se divide $x+1$ entre $x-2$). Si $x>2$, el término $\frac{3}{x-2}$ recorre todos los positivos, así que el cociente recorre $(1,\infty)$. Si $x\le-1$, $x-2$ es negativo y menor o igual que $-3$, así que $\frac{3}{x-2}$ recorre $[-1,0)$ y el cociente recorre $[0,1)$. Al sacar la raíz, el rango es $[0,1)\cup(1,\infty)$. El valor $1$ nunca sale: $\frac{x+1}{x-2}=1$ equivale a $1=-2$.

> **Laboratorio interactivo: El rango con una recta horizontal: barre y = k y mira para qué valores de k corta la gráfica; esos k forman el rango**
>
> Elige o escribe una función y mueve la recta $y=k$ (arrastrando sobre el plano, con el deslizador o con «Barrer»). Los puntos verdes son los cortes y la lectura cuenta las soluciones de $f(x)=k$. Sobre el eje $y$, una barra verde se pinta en los $k$ por los que ya pasaste y la recta cortó: esa barra es el rango. Para las funciones del menú, la lectura da además el rango exacto.
>
> Arrastra sobre el plano para subir y bajar la recta, o usa el deslizador. La barra verde del eje y solo se pinta donde ya pasaste la recta, salvo que marques la casilla.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-3

### Práctica (en la terminal): Dominio y rango con SymPy

Vas a pedirle a SymPy (una biblioteca de Python para matemática simbólica, *symbolic mathematics*) el dominio y el rango de cinco funciones y a compararlos con lo que se lee en la gráfica. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno (las líneas `cd` y `activate`) e instala lo que falte (NumPy, la biblioteca de Python para calcular con listas de números, *numerical Python*, y las demás).

```
# Windows
mkdir $HOME\funciones
cd $HOME\funciones
python -m venv .venv
.venv\Scripts\activate
pip install numpy sympy matplotlib scipy

# macOS y Linux
mkdir -p ~/funciones
cd ~/funciones
python3 -m venv .venv
source .venv/bin/activate
pip install numpy sympy matplotlib scipy
```

1. Guarda este programa como `dominio.py` dentro de `funciones`. Para cada función, `continuous_domain` da el conjunto donde está definida y es continua, y `function_range` el conjunto de sus valores sobre ese dominio.

```
"""Dominio y rango de funciones con SymPy.

Uso: python dominio.py
"""
from sympy import S, log, sqrt, symbols
from sympy.calculus.util import continuous_domain, function_range

x = symbols("x", real=True)

casos = {
    "sqrt(4 - x**2)": sqrt(4 - x**2),
    "1/(x**2 + 1)": 1 / (x**2 + 1),
    "(2*x + 1)/(x - 3)": (2 * x + 1) / (x - 3),
    "sqrt((x + 1)/(x - 2))": sqrt((x + 1) / (x - 2)),
    "log(x**2 - 1)": log(x**2 - 1),
}

for texto, f in casos.items():
    dom = continuous_domain(f, x, S.Reals)
    ran = function_range(f, x, dom)
    print(f"f(x) = {texto}")
    print("   dominio:", dom)
    print("   rango:  ", ran)
```

2. Córrelo:

```
# Windows
python dominio.py

# macOS y Linux
python3 dominio.py
```

En esta máquina, la salida fue:

```
f(x) = sqrt(4 - x**2)
   dominio: Interval(-2, 2)
   rango:   Interval(0, 2)
f(x) = 1/(x**2 + 1)
   dominio: Reals
   rango:   Interval.Lopen(0, 1)
f(x) = (2*x + 1)/(x - 3)
   dominio: Union(Interval.open(-oo, 3), Interval.open(3, oo))
   rango:   Union(Interval.open(-oo, 2), Interval.open(2, oo))
f(x) = sqrt((x + 1)/(x - 2))
   dominio: Union(Interval(-oo, -1), Interval.open(2, oo))
   rango:   Union(Interval.Ropen(0, 1), Interval.open(1, oo))
f(x) = log(x**2 - 1)
   dominio: Union(Interval.open(-oo, -1), Interval.open(1, oo))
   rango:   Interval(-oo, oo)
```

**Qué observar:** SymPy confirma lo calculado a mano: el dominio de la tercera es todo menos el $3$ y su rango, todo menos el $2$; el de la cuarta tiene un extremo cerrado en $-1$ y uno abierto en $2$, y su rango deja fuera el $1$, como en el ejemplo. `Interval.Lopen(0, 1)` es $(0,1]$ y `Ropen`, $[0,1)$. En los dominios, `continuous_domain` también excluye los puntos donde la función no es continua, que aquí coinciden con las prohibiciones de la fórmula.

## Funciones a trozos

Muchos cobros no siguen una sola fórmula: hasta cierto consumo se paga un valor fijo, y desde ahí sube de otra manera. Una **función a trozos** (*piecewise function*) usa una fórmula distinta en cada tramo del dominio.

**Definición 2.7** (función a trozos). Sean $A_1,\dots,A_m$ conjuntos de reales **disjuntos dos a dos** y $f_1,\dots,f_m$ fórmulas. La función a trozos

$$
f(x)=\begin{cases}f_1(x)&\text{si }x\in A_1,\\ \ \vdots\\ f_m(x)&\text{si }x\in A_m\end{cases}
$$

tiene dominio $A_1\cup\dots\cup A_m$ y rango $f_1(A_1)\cup\dots\cup f_m(A_m)$.

Que los tramos no se solapen es esencial: si un $x$ estuviera en dos tramos con fórmulas que dan resultados distintos, tendría dos valores y $f$ no sería función. Por eso los extremos se reparten con cuidado: en cada punto de unión, la desigualdad con el «$=$» decide a qué tramo pertenece.

**Ejemplo 2.8** (una tarifa por tramos). Un plan de datos cobra, según los gigabytes $x$ consumidos, 12 dólares hasta 10 GB; si se pasa de 10, cambia a un plan de 15 dólares más 1,5 por cada GB sobre los 10, hasta los 30 GB; desde ahí, un tope de 45.

$$
T(x)=\begin{cases}12&\text{si }0\le x\le 10,\\ 15+1{,}5\,(x-10)&\text{si }10<x\le 30,\\ 45&\text{si }x>30.\end{cases}
$$

Se evalúa buscando el tramo: $T(10)=12$, $T(10{,}5)=15{,}75$ y $T(35)=45$. El dominio es $[0,\infty)$. El rango es la unión de los de cada tramo: $\{12\}\cup(15,45]\cup\{45\}=\{12\}\cup(15,45]$. Los valores entre $12$ y $15$ nunca se cobran, y la gráfica tiene un salto en $x=10$.

*Diagrama: **La tarifa $T(x)$ con su salto.** Una gráfica con tres tramos: plano en $12$ de $0$ a $10$ GB, un salto a $15$ y una recta hasta $45$ en el GB $30$, y plano en $45$ después. Un punto lleno al final del primer tramo y un círculo vacío al comienzo del segundo marcan el salto. Sobre el eje $y$, en verde, el rango: el punto $12$ solo y la barra de $15$ (círculo vacío) a $45$ (punto lleno). Las líneas punteadas llevan cada valor clave al eje $y$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-5))

Otro ejemplo conocido es el valor absoluto, que a trozos se escribe $\lvert x\rvert=x$ si $x\ge0$ y $-x$ si $x<0$ (el [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html) lo estudia). En un programa, una función a trozos es una cadena de `if` y `elif`, y el orden de las preguntas hace de «extremo que pertenece».

> **Laboratorio interactivo: Constructor de funciones a trozos: arma una tarifa por tramos y mira su gráfica**
>
> Fija el límite de cada tramo (arrastra los dos puntos naranjas del eje $x$) y, para cada uno, su valor inicial y su pendiente. Con «Sin saltos», cada tramo sigue donde acabó el anterior y la gráfica no se corta; con «Con saltos», cada uno parte de su valor inicial. La lectura escribe la fórmula por tramos, dice dónde la gráfica salta y da el dominio y el rango (la barra verde del eje $y$). Prueba cargar la tarifa del ejemplo: valor inicial 12 sin pendiente, luego 15 con pendiente 1,5 y 45 sin pendiente.
>
> Arrastra los dos puntos naranjas del eje x para mover los límites de los tramos, o usa los deslizadores. La zona a la izquierda del 0 queda fuera del dominio: no existe un consumo negativo.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-2

## Manipular fórmulas y despejar: la fórmula inversa

Hay una manera de ver qué hace una fórmula: ponerla a andar al revés. Es lo que se hace al calcular en cuántos gigabytes se pasó alguien dado su cobro, o qué temperatura en grados Celsius corresponde a una lectura en Fahrenheit. Se parte de $y=f(x)$ y se **despeja** $x$.

> **Imagínalo así.** Para salir de casa te pones las medias y luego los zapatos. Para deshacerlo, te quitas primero los zapatos y después las medias: los pasos se deshacen **en el orden contrario**, cada uno con su opuesto. Despejar una fórmula es exactamente eso.

Con $f(x)=\sqrt{2x+1}-3$: a $x$ se le hace $\times2$, $+1$, raíz, $-3$. Para deshacer, se parte de $y$: $+3$, al cuadrado, $-1$, $\div2$. Resulta $x=\dfrac{(y+3)^2-1}{2}$. Pero la fórmula solo vale para $y\ge-3$: la raíz nunca da un negativo, así que $y+3\ge0$. Esa condición es el rango de $f$, y el dominio de la fórmula inversa.

*Diagrama: **Deshacer en orden contrario.** Arriba, $f(x)=\sqrt{2x+1}-3$ como cadena de cuatro pasos ($\times 2$, $+1$, raíz, $-3$) con los valores de $x=4$: $4,8,9,3,0$. Abajo, la inversa como cadena en sentido contrario ($+3$, al cuadrado, $-1$, $\div 2$), con los mismos valores al revés. Líneas punteadas verticales unen cada paso con su opuesto. Una nota naranja bajo la raíz inversa dice que solo sirve $y\ge-3$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-6))

**Proposición 2.9** (la fórmula inversa y su dominio). Sea $f$ con dominio $A$ y rango $B$. Si para cada $y\in B$ la ecuación $f(x)=y$ tiene **una sola** solución $x=g(y)$ en $A$, entonces la fórmula que se obtiene al despejar, $g\colon B\to A$ (la «fórmula inversa»), cumple $g(f(x))=x$ para $x\in A$ y $f(g(y))=y$ para $y\in B$. El dominio de $g$ es el rango de $f$ y el rango de $g$ es el dominio de $f$.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#c02-inversa-formula).** Si $x\in A$ e $y=f(x)\in B$, la única solución de $f(t)=y$ es $x$, luego $g(y)=x$. Y por definición de $g(y)$, $f(g(y))=y$. $\blacksquare$

∎

Aquí el despeje es una técnica de cálculo; la definición de **función inversa** y la condición exacta para que exista (la inyectividad) están en [Definición 4.10](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-inversa), en el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html). Si la ecuación $f(x)=y$ tiene dos soluciones para algún $y$, el despeje no da una sola fórmula: con $y=x^2$, sale $x=\pm\sqrt{y}$. Se arregla restringiendo el dominio, y el capítulo 4 explica cuándo se puede.

Despejar tiene trampas. Una operación que se puede deshacer sin riesgo es **equivalente**; otra puede **inventar** soluciones (las que se cuelan) o **perderlas**.

*Diagrama: **Operaciones seguras y operaciones con cuidado.** Dos columnas de tarjetas. A la izquierda, en verde: sumar o restar lo mismo ($x+2=5 \Leftrightarrow x=3$), multiplicar o dividir por un número distinto de cero ($2x=6\Leftrightarrow x=3$) y aplicar una función inyectiva ($x^3=8\Leftrightarrow x=2$). A la derecha, en naranja: elevar al cuadrado (inventa $x=-3$), multiplicar por una expresión con $x$ (inventa lo que la anula) y dividir entre una expresión con $x$ (pierde lo que la anula).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-7))

Por eso, al elevar al cuadrado hay que comprobar al final. Con $\sqrt{x+2}=x$: elevar da $x+2=x^2$, es decir, $x=2$ o $x=-1$. Pero $\sqrt{-1+2}=1\neq-1$: el $-1$ se coló. La solución es solo $x=2$.

**Ejemplo 2.10** (despejar un cociente y ver el valor que se pierde). Despejar $x$ de $y=\dfrac{2x+1}{x-3}$ (dominio $x\neq3$). Se multiplica por $(x-3)$, que no es cero: $y(x-3)=2x+1$. Se reparte, $xy-3y=2x+1$, se pasan los $x$ a un lado, $xy-2x=1+3y$, y se saca factor común: $x(y-2)=3y+1$. Para dividir por $(y-2)$ hace falta $y\neq2$, y entonces $x=\dfrac{3y+1}{y-2}$. El valor $y=2$ se **pierde**: ninguna $x$ lo produce, porque $2(x-3)=2x+1$ lleva a $-6=1$. Es justo lo que falta en el rango: $\operatorname{rango}f=\mathbb{R}\setminus\{2\}$, y la inversa es $f^{-1}(x)=\dfrac{3x+1}{x-2}$, con dominio $x\neq 2$.

El valor que se pierde al despejar y el hueco en el rango son lo mismo. Despejar es otra forma de hallar rangos, y encontrar los $y$ para los que no se puede dividir, la manera de encontrar los que faltan.

> **Laboratorio interactivo: Despeja paso a paso: escribe y = (2x + 1)/(x − 3) y mira cada paso para despejar x, con el valor que se pierde**
>
> Escribe un cociente de dos expresiones de primer grado, como $(2x+1)/(x-3)$, o elige un ejemplo. Cada pulsación de «Siguiente paso» muestra una ecuación y por qué es legal. En el paso donde se divide aparece el valor que se pierde, que también marca la gráfica; al terminar se dibuja la inversa, reflejo de $f$ en la recta $y=x$. Con $(2x+4)/(x+2)$ el despeje falla: es una constante con un hueco.
>
> La fórmula tiene que ser un cociente de dos expresiones de primer grado, como (2x + 1)/(x − 3), o una recta. La gráfica de la inversa aparece cuando el despeje termina.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-4

## Calcular con calculadora y con computadora sin perder la exactitud

Una fórmula en el papel es exacta; una calculadora y una computadora la calculan con números que casi nunca lo son. La causa es sencilla: guardan cada número real con una cantidad fija de cifras. Casi todas las computadoras usan la **coma flotante** (*floating point*) de la norma **IEEE 754** (el estándar de la coma flotante) de doble precisión: 53 dígitos binarios, unas 16 cifras decimales. Es suficiente para casi todo y engañosa en lo demás.

El primer problema es que lo exacto en base 10 no lo es en base 2. El $0{,}1$ se guarda como el número más cercano que cabe, $0{,}1000000000000000055\dots$, y $0{,}1+0{,}2$ da $0{,}30000000000000004$, que no es el $0{,}3$ más cercano. Cada operación puede agregar un **error de redondeo** (*rounding error*). Y $\sqrt{2}$ no cabe en ninguna escritura decimal ni en una fracción: ningún sistema de cifras finitas lo escribe exacto, como se vio al hablar de [decimales y aproximación](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html).

*Diagrama: **La rejilla de la coma flotante.** Arriba, una regleta alrededor de $0{,}3$ con cuatro marcas separadas $5{,}55\times10^{-17}$: la segunda es lo que la computadora guarda como $0{,}3$ y la tercera es el resultado de $0{,}1+0{,}2$. El $0{,}3$ exacto cae entre las dos. Abajo, la rejilla cerca de $10^{16}$, con las marcas de $2$ en $2$: $10^{16}+1$ no tiene marca y se redondea a $10^{16}$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-8))

Tres lugares donde el error aparece, y cómo evitarlo:

- **Comparar con `==`.** `0.1 + 0.2 == 0.3` es falso. Se compara con tolerancia (`math.isclose`) o se calcula en exacto.
- **Restar números casi iguales.** Es la **cancelación catastrófica** (*catastrophic cancellation*): las cifras buenas se anulan y solo quedan las malas. Con $x=10^{16}$, $\sqrt{x+1}-\sqrt{x}$ da $0$ en la computadora, porque $x+1$ se redondea a $x$; el valor verdadero es $5\times10^{-9}$. Se arregla reescribiendo con el conjugado: $\sqrt{x+1}-\sqrt{x}=\dfrac{1}{\sqrt{x+1}+\sqrt{x}}$, que suma números positivos y no cancela.
- **Los bordes del dominio.** Al evaluar $\sqrt{x^2-2}$ en $x=\sqrt{2}$, el cálculo en coma flotante da $x^2-2\approx4{,}4\times10^{-16}$ en vez de $0$, y la raíz amplifica ese error a $2\times10^{-8}$. Un error pequeño dentro de una raíz se vuelve mucho mayor.

Cuando se necesita exactitud hay dos caminos: **fracciones** de enteros (en Python, `fractions.Fraction`, con enteros sin tope; los números decimales comunes de Python se llaman `float`, de *floating point*) y **cálculo simbólico** (*symbolic computation*), donde $\sqrt{2}$ es un objeto que sabe que $(\sqrt2)^2=2$ (en Python, la biblioteca SymPy, de *symbolic Python*). Cuestan más tiempo, pero no pierden nada.

> **Laboratorio interactivo: Exacto frente a decimal: calcula (√2)² − 2 y (1/3)·3 en aritmética decimal y en exacta y mira dónde aparece el error**
>
> Elige un cálculo y, si hace falta, el número $n$. La tabla corre cada paso de tres maneras: con fracciones exactas de enteros grandes (y con números $a+b\sqrt{n}$ para las raíces), con una calculadora decimal de las cifras que elijas y con la coma flotante real de tu navegador. Las celdas naranjas son los pasos con error. Prueba $n=4$: la raíz es exacta y los errores desaparecen.
>
> Cambia el cálculo, el número n o las cifras de la calculadora decimal. La columna exacta usa fracciones de enteros grandes y, para una raíz, números de la forma a + b√n. Las celdas naranjas son los pasos donde ya hay error.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-5

### Práctica (en la terminal): Lo mismo con float, Fraction y SymPy

Vas a repetir en Python los cálculos del laboratorio con tres herramientas: `float` (la coma flotante), `Fraction` (fracciones exactas) y SymPy (símbolos exactos). Usas la misma carpeta `funciones` de la práctica anterior, con su entorno activado.

1. Guarda este programa como `exacto.py` dentro de `funciones`.

```
"""Exacto frente a decimal: los mismos cálculos con float, Fraction y SymPy.

Uso: python exacto.py
"""
import math
from fractions import Fraction

import sympy as sp

print("0,1 + 0,2 == 0,3 con float:   ", 0.1 + 0.2 == 0.3)
print("0,1 + 0,2 - 0,3 con float:    ", 0.1 + 0.2 - 0.3)
print("0,1 + 0,2 == 0,3 con Fraction:", Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10))
print("(1/49) * 49 con float:        ", (1 / 49) * 49)
print("(1/49) * 49 con Fraction:     ", Fraction(1, 49) * 49)

print("(raiz de 2)^2 - 2 con float:  ", math.sqrt(2) ** 2 - 2)
print("(raiz de 2)^2 - 2 con SymPy:  ", sp.sqrt(2) ** 2 - 2)

x = 1e16
print("raiz(x+1) - raiz(x), x = 1e16:", math.sqrt(x + 1) - math.sqrt(x))
print("1 / (raiz(x+1) + raiz(x)):    ", 1 / (math.sqrt(x + 1) + math.sqrt(x)))

print("isclose(0.1 + 0.2, 0.3):      ", math.isclose(0.1 + 0.2, 0.3))
print("raiz de un error diminuto:    ", math.sqrt(math.sqrt(2) ** 2 - 2))
```

2. Córrelo:

```
# Windows
python exacto.py

# macOS y Linux
python3 exacto.py
```

En esta máquina, la salida fue:

```
0,1 + 0,2 == 0,3 con float:    False
0,1 + 0,2 - 0,3 con float:     5.551115123125783e-17
0,1 + 0,2 == 0,3 con Fraction: True
(1/49) * 49 con float:         0.9999999999999999
(1/49) * 49 con Fraction:      1
(raiz de 2)^2 - 2 con float:   4.440892098500626e-16
(raiz de 2)^2 - 2 con SymPy:   0
raiz(x+1) - raiz(x), x = 1e16: 0.0
1 / (raiz(x+1) + raiz(x)):     5e-09
isclose(0.1 + 0.2, 0.3):       True
raiz de un error diminuto:     2.1073424255447017e-08
```

**Qué observar:** los números de Python se escriben con punto decimal, no con coma. `Fraction` y SymPy dan exactamente $0$ y $1$ donde `float` deja restos de $10^{-16}$. La resta $\sqrt{x+1}-\sqrt{x}$ da `0.0`, y la forma con el conjugado, $5\times10^{-9}$, que es el valor verdadero. La última línea muestra el error de $4{,}4\times10^{-16}$ convertido en $2{,}1\times10^{-8}$ por una raíz.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Halla el dominio natural de $f(x)=\dfrac{\sqrt{x+4}}{x-1}$.

**Pista.** La raíz pide $x+4\ge0$ y el denominador pide $x\neq1$. Interseca.

**Solución.** De la raíz, $x\ge-4$; del denominador, $x\ne1$. El dominio es $[-4,1)\cup(1,\infty)$.

**Ejercicio 2.2** ★☆☆. Halla el dominio de $g(x)=\ln(5-x)$ y de $h(x)=\sqrt{x^2-9}$.

**Pista.** El logaritmo pide $5-x>0$. Para la raíz, factoriza $x^2-9=(x-3)(x+3)$ y haz una tabla de signos.

**Solución.** $g$: $5-x>0$ da $x<5$, así que $\operatorname{dom}g=(-\infty,5)$. $h$: $(x-3)(x+3)\ge0$ se cumple si $x\le-3$ o $x\ge3$, así que $\operatorname{dom}h=(-\infty,-3]\cup[3,\infty)$.

**Ejercicio 2.3** ★★☆. Halla el dominio de $f(x)=\dfrac{\ln(x+2)}{\sqrt{4-x^2}}$.

**Pista.** La raíz está en el denominador: no solo tiene que ser $\ge0$, tampoco puede ser $0$.

**Solución.** El logaritmo exige $x+2>0$, es decir, $x>-2$. La raíz pide $4-x^2\ge0$ y, por estar en un denominador, $4-x^2\ne0$: queda $4-x^2>0$, o sea $-2<x<2$. La intersección es $(-2,2)$.

**Ejercicio 2.4** ★☆☆. Halla el rango de $f(x)=x^2-4x+7$.

**Pista.** Completa el cuadrado: $x^2-4x+7=(x-2)^2+\dots$

**Solución.** $x^2-4x+7=(x-2)^2+3\ge3$, con igualdad en $x=2$. Y cada $k\ge3$ sale de $x=2\pm\sqrt{k-3}$. El rango es $[3,\infty)$.

**Ejercicio 2.5** ★★☆. Para $f(x)=\dfrac{3x}{x+1}$, halla el dominio, despeja $x$ para obtener la fórmula inversa y deduce el rango.

**Pista.** De $y(x+1)=3x$ pasa los términos con $x$ a un lado y saca $x$ como factor común. Fíjate en qué $y$ impide dividir.

**Solución.** El dominio es $x\ne-1$. De $y(x+1)=3x$ sale $xy+y=3x$, luego $x(y-3)=-y$ y $x=\dfrac{-y}{y-3}=\dfrac{y}{3-y}$, válido si $y\ne3$. El valor $y=3$ se pierde: $3(x+1)=3x$ lleva a $3=0$. El rango es $\mathbb{R}\setminus\{3\}$ y $f^{-1}(x)=\dfrac{x}{3-x}$.

**Ejercicio 2.6** ★★☆. Un envío cuesta 5 si el paquete pesa $p$ kg con $0<p\le2$, y desde ahí 5 más 3 por cada kg sobre los 2, hasta un máximo de 10 kg. Escribe $C(p)$ a trozos, da su dominio y su rango y di si la gráfica salta en $p=2$.

**Pista.** El segundo tramo es $5+3(p-2)$ para $2<p\le10$. Calcula su valor en los dos extremos.

**Solución.** $C(p)=5$ si $0<p\le2$, y $C(p)=5+3(p-2)$ si $2<p\le10$. El dominio es $(0,10]$. En el segundo tramo, $C$ crece de $5$ (sin alcanzarlo) a $5+24=29$, así que el rango es $\{5\}\cup(5,29]=[5,29]$. No salta en $p=2$: el primer tramo termina en $5$ y el segundo parte de $5$.

**Ejercicio 2.7** ★★★. Resuelve $\sqrt{x+2}=x$ elevando al cuadrado y comprueba. ¿En qué paso entró la solución falsa?

**Pista.** Después de elevar, resuelve la cuadrática y sustituye cada raíz en la ecuación original.

**Solución.** Al elevar, $x+2=x^2$, es decir, $x^2-x-2=0$, con $x=2$ o $x=-1$. Con $x=2$: $\sqrt4=2$, sirve. Con $x=-1$: $\sqrt1=1\ne-1$, no sirve. La falsa entró al elevar al cuadrado: $x=-1$ cumple $x^2=x+2$ pero no la ecuación original, porque la raíz es siempre positiva. La única solución es $x=2$.

**Ejercicio 2.8** ★★★. (a) Sin ejecutarlo, ¿qué da `0.1 * 3 == 0.3` en Python y por qué? (b) Reescribe $\sqrt{x+1}-\sqrt{x}$ para $x$ grande de modo que no haya cancelación y justifica el arreglo.

**Pista.** Para (b), multiplica y divide por $\sqrt{x+1}+\sqrt{x}$ y usa $(a-b)(a+b)=a^2-b^2$.

**Solución.** (a) Da `False`: $0{,}1$ no es exacto en binario y $0{,}1\cdot3$ da $0{,}30000000000000004$, que no es el mismo número que el $0{,}3$ más cercano. (b) $\sqrt{x+1}-\sqrt{x}=\dfrac{(x+1)-x}{\sqrt{x+1}+\sqrt{x}}=\dfrac{1}{\sqrt{x+1}+\sqrt{x}}$. La suma del denominador es de dos números positivos, que no se anulan entre sí, así que conserva todas las cifras buenas.

## Con la IA

### Prompt para la IA: Practica el dominio

```
Dame cinco fórmulas con un cociente, una raíz o un logaritmo, de dificultad creciente, y no me des las respuestas. Yo te digo el dominio de cada una escrito con intervalos. Después de cada respuesta dime si es correcta y, si no, qué condición se me pasó, pero sin darme el dominio hasta que lo intente de nuevo.
```

### Prompt para la IA: Revisa mi despeje

```
Voy a pegar los pasos con los que despejé $x$ en una fórmula para hallar su inversa. Revisa cada paso y dime si es equivalente o si pudo inventar o perder soluciones (por ejemplo, multiplicar por una expresión con $x$ o elevar al cuadrado). Luego dame un número de prueba para comprobar mi inversa: $f(f^{-1}(y))=y$.
```

## La idea clave

El dominio lo deciden las operaciones de la fórmula: cada cociente, raíz par o logaritmo pone una condición, y el dominio natural es la intersección de todas. El rango lo decide la gráfica: un valor $k$ está en él cuando la recta horizontal $y=k$ corta la curva, y por eso se encuentra proyectando, acotando o despejando. Una función a trozos pega fórmulas sobre tramos que no se solapan, y su dominio y su rango son la unión de los de cada tramo. Despejar es deshacer los pasos de atrás hacia adelante; el valor que impide dividir es el que falta en el rango y también el que prohíbe la inversa. Y calcular con una computadora no es calcular a mano: la coma flotante redondea, y a veces conviene reescribir la fórmula o usar aritmética exacta.

## Pruébate

### Pruébate

- **¿Qué tres operaciones prohíben valores en una fórmula?**
  Respuesta: El denominador (no puede ser $0$), la raíz de índice par (el radicando no puede ser negativo) y el logaritmo (el argumento tiene que ser positivo).
- **¿Es igual $\dfrac{x^2}{x}$ que $x$?**
  Respuesta: No: tienen reglas que coinciden donde ambas existen, pero la primera no existe en $x=0$, así que sus dominios son distintos.
- **¿Cuál es el rango de $1/(x^2+1)$?**
  Respuesta: $(0,1]$: llega a $1$ en $x=0$ y se acerca a $0$ sin alcanzarlo.
- **¿Por qué los tramos de una función a trozos no pueden solaparse?**
  Respuesta: Porque un $x$ en dos tramos con fórmulas distintas tendría dos valores, y una función da uno solo.
- **Al despejar $x$ de $y=\dfrac{2x+1}{x-3}$ no se puede dividir cuando $y=2$. ¿Qué significa?**
  Respuesta: Que $2$ no está en el rango de $f$: ninguna $x$ da $y=2$.
- **¿Por qué $0{,}1+0{,}2\neq0{,}3$ en una computadora?**
  Respuesta: Porque guarda el $0{,}1$, el $0{,}2$ y el $0{,}3$ en binario con un redondeo, y el resultado de la suma no cae en el mismo número que el $0{,}3$ más cercano.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el épsilon de la máquina y qué dice sobre la precisión de la coma flotante de doble precisión?
   Pista: busca «machine epsilon IEEE 754 double».
2. ¿Qué son los números subnormales y por qué la coma flotante los incluye cerca del cero?
   Pista: busca «IEEE 754 subnormal numbers».
3. ¿Qué es la aritmética de intervalos y cómo logra dar resultados con garantía?
   Pista: busca «interval arithmetic».
4. ¿Por qué se usa el módulo `decimal` de Python, y no `float`, para cuentas con dinero?
   Pista: busca «Python decimal module money».
5. ¿Qué significa que una función a trozos sea continua en el punto donde se unen sus tramos?
   Pista: busca «piecewise function continuity» (se estudia en Cálculo en una variable).

## Para saber más

### Para saber más

- [Floating Point Arithmetic: Issues and Limitations](https://docs.python.org/3/tutorial/floatingpoint.html) · el capítulo del tutorial de Python sobre por qué 0{,}1 no es exacto, en inglés
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo clásico de David Goldberg sobre errores de redondeo y cancelación, en inglés
- [The Floating-Point Guide](https://floating-point-gui.de/) · una guía corta con los errores más comunes y cómo evitarlos, en inglés
- [SymPy: calculus.util](https://docs.sympy.org/latest/modules/calculus/index.html) · la documentación del módulo de cálculo de SymPy, donde están continuous_domain y function_range, en inglés
- [Domain of a function](https://en.wikipedia.org/wiki/Domain_of_a_function) · dominio, codominio e imagen con ejemplos, en inglés
