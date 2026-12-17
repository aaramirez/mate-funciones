---
titulo: "Composición y función inversa"
curso: "Funciones"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Composición y función inversa

*Casi toda fórmula complicada es una cadena de funciones simples: una recibe a x y le entrega su resultado a la siguiente. Saber encadenar, saber en qué parte del eje la cadena funciona y saber descomponer una fórmula en sus piezas es la mitad de dibujar gráficas. La otra mitad es deshacer la cadena: una función estrictamente monótona se puede invertir, y su gráfica es el reflejo de la original en la recta y = x.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Componer: la salida de una es la entrada de otra

Una tienda anuncia un precio de 100. En la caja pasan dos cosas: se resta un descuento de 5 y se suma un recargo del 10 %. Si primero se descuenta y luego se recarga, se paga $(100-5)\cdot1{,}1=104{,}5$. Si primero se recarga y luego se descuenta, se paga $100\cdot1{,}1-5=105$. Las dos máquinas son las mismas; lo que cambia es el orden, y con él el resultado.

Eso es **componer** funciones: conectar la salida de una con la entrada de otra.

**Definición 4.1** (composición). Dadas dos funciones $f$ y $g$, la **composición** (*composition*) de $g$ con $f$ es la función $g\circ f$ definida por

$$
(g\circ f)(x)=g\bigl(f(x)\bigr).
$$

Se lee «$g$ después de $f$»: primero actúa $f$, que es la máquina más cercana a $x$.

**Ejemplo 4.2** (el orden importa). Sean $f(x)=x+3$ y $g(x)=x^2$. Entonces $(g\circ f)(x)=(x+3)^2$ y $(f\circ g)(x)=x^2+3$. Con $x=2$ la primera da $25$ y la segunda $7$. La composición **no** es conmutativa, y tampoco es el producto: $g(f(x))$ no es $g(x)\cdot f(x)$.

*Diagrama: **Las mismas dos máquinas, en los dos órdenes.** En la fila de arriba entra $x=2$, la máquina $f$ suma 3 y sale 5, la máquina $g$ eleva al cuadrado y sale 25. En la de abajo el mismo 2 pasa primero por $g$ (sale 4) y luego por $f$ (sale 7).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-1))

Lo que sí cumple la composición es la **asociatividad** (*associativity*), $h\circ(g\circ f)=(h\circ g)\circ f$, y que la **función identidad** (*identity function*) $\operatorname{id}(x)=x$ no cambia nada: $f\circ\operatorname{id}=f=\operatorname{id}\circ f$. Ambas se demuestran para funciones cualesquiera en el [capítulo de funciones de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html), junto con la composición de relaciones. Aquí interesa lo que ese capítulo no mira: la gráfica y la fórmula de la función compuesta.

> **Laboratorio interactivo: La cadena de máquinas: conecta dos o tres funciones y sigue un punto por la cadena hasta la gráfica final**
>
> Elige hasta tres máquinas, en orden, y mueve la entrada $x$. La cadena muestra el valor que sale de cada máquina y la gráfica dibuja la composición completa con el punto que sigues; la primera máquina queda en guiones grises. Si una máquina recibe un valor que no acepta, la cadena se corta y el punto se apaga. Cambia el orden de dos máquinas y compara las gráficas.
>
> Arrastra el punto naranja a lo largo de la gráfica, o usa el deslizador (con el teclado, de a una centésima). Si x cae donde una máquina no funciona, el punto se apaga.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-1

## Dominio de una composición

En la caja de la tienda cualquier precio sirve. Con las funciones pasa otra cosa: cada máquina acepta solo ciertos números. Para que $g(f(x))$ exista hacen falta dos cosas: que $f$ acepte a $x$ y que $g$ acepte el valor $f(x)$ que le llega.

**Proposición 4.3** (dominio de la composición). $\operatorname{dom}(g\circ f)=\{x\in\operatorname{dom}f : f(x)\in\operatorname{dom}g\}.$

La proposición es la definición leída con cuidado. Se ve mejor con números: con $f(x)=x-3$ y $g(u)=\sqrt{u}$, los valores $x=1$ y $x=2$ dan $f(x)=-2$ y $-1$, que la raíz no recibe. Solo sobreviven los $x$ con $x-3\ge0$.

*Diagrama: **Quién sobrevive a la cadena.** Cinco entradas pasan por $f(x)=x-3$ y llegan a la raíz cuadrada. La zona verde es el dominio de $g$, $u\ge0$. Las entradas 1 y 2 producen números negativos y sus flechas terminan en una cruz; las otras tres llegan a la salida.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-2))

Un caso que conviene tener presente: el logaritmo natural $\ln$ (la tecla `ln` de la calculadora) solo acepta números positivos, vale $0$ en $x=1$ y es negativo entre $0$ y $1$. Las propiedades de $\ln$ y de la exponencial $e^x$ se desarrollan en el [capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html); aquí basta con esas tres.

**Ejemplo 4.4** (la raíz y el logaritmo, en los dos órdenes). Para $\sqrt{\ln x}$ se aplica primero $\ln$ y luego la raíz: $\ln x$ existe si $x>0$ y la raíz lo acepta si $\ln x\ge0$, es decir, si $x\ge1$. El dominio es $[1,\infty)$. Para $\ln\sqrt{x}$ se aplica primero la raíz y luego $\ln$: $\sqrt{x}$ existe si $x\ge0$ y $\ln$ lo acepta si $\sqrt{x}>0$, es decir, si $x>0$. El dominio es $(0,\infty)$.

*Diagrama: **Las mismas dos máquinas, dos dominios.** A la izquierda, $\sqrt{\ln x}$: la primera etapa deja $(0,\infty)$ y la segunda exige $\ln x\ge0$, lo que deja $[1,\infty)$. A la derecha, $\ln\sqrt{x}$: la primera deja $[0,\infty)$ y la segunda exige $\sqrt{x}>0$, lo que deja $(0,\infty)$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-3))

El **rango** de la composición también sale de la cadena, etapa por etapa. Para $e^{-x^2}$: $u=x^2$ recorre $[0,\infty)$, $v=-u$ recorre $(-\infty,0]$ y $e^v$ recorre $(0,1]$, porque $e^0=1$ y $e^v$ se acerca a $0$ sin llegar cuando $v$ es muy negativo. El rango es $(0,1]$. En general, $\operatorname{rango}(g\circ f)$ es lo que $g$ hace con el rango de $f$ (el [capítulo 2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html) enseña a hallar rangos).

Hay una trampa frecuente: simplificar una fórmula compuesta puede cambiar su dominio. Se cumple $(\sqrt{x})^2=x$, pero solo para $x\ge0$, mientras que la función $x$ acepta todos los reales. Y $\sqrt{x^2}$ no es $x$ sino $\lvert x\rvert$. Por eso el dominio se calcula **antes** de simplificar, sobre la fórmula tal como llegó (el dominio natural se explica en el [capítulo 2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html)).

> **Laboratorio interactivo: El dominio de una composición: encadena √ y log en los dos órdenes y mira qué parte del eje x sobrevive a cada etapa**
>
> Elige la máquina que va primero y la que va después (están $\sqrt{x}$, $\ln x$, $1/x$ y $x^2-4$) y usa «Cambiar el orden» para intercambiarlas. Tres franjas sobre el eje muestran todos los $x$, los que sobreviven a la primera máquina y los que sobreviven a las dos. Arrastra la línea naranja para ver dónde se pierde un $x$ concreto.
>
> Arrastra la línea naranja sobre las franjas, o usa el deslizador. La franja de abajo es el dominio de la composición: lo que sobrevive a las dos etapas.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-3

## Descomponer: ver a sen(bx + c), e^(−x²) o |f(x)| como composiciones

Componer sirve para armar; descomponer sirve para entender. Delante de una fórmula complicada la pregunta útil es la de una calculadora: **¿qué le hago primero a $x$?** La respuesta, paso a paso, es la cadena.

*Diagrama: **Tres fórmulas descompuestas.** Cada fila lleva a $x$ por tres máquinas. Las dos primeras actúan sobre $x$ (en azul, «dentro»); la última, en rosa, es la función de afuera: $e^{(\cdot)}$, $\operatorname{sen}$ o $\lvert\cdot\rvert$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-4))

Así, $e^{-x^2}$ es la composición de elevar al cuadrado, cambiar de signo y aplicar $e^x$; $\operatorname{sen}(3x+1)$ multiplica por 3, suma 1 y aplica el seno (con ángulos en radianes); y $\lvert x^2-4\rvert$ eleva, resta 4 y toma valor absoluto. En cada caso, la función de afuera es una del catálogo y lo de adentro es más simple que la fórmula entera.

Esto explica el [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html). La familia $a\,f\bigl(b(x-c)\bigr)+d$ es una composición con dos máquinas lineales: una **dentro** de $f$, $x\mapsto b(x-c)$, y otra **fuera**, $t\mapsto at+d$. Lo que se hace fuera mueve la gráfica en vertical; lo que se hace dentro, en horizontal y al revés. Y $\lvert f(x)\rvert$ es simplemente $\lvert\cdot\rvert\circ f$: la máquina de valor absoluto puesta fuera de $f$, que dobla hacia arriba lo que estaba debajo del eje.

**Ejemplo 4.5** (dibujar $e^{-x^2}$ desde sus piezas). La cadena $x\to x^2\to-x^2\to e^{(\cdot)}$ da la gráfica sin tabla. En $x=0$ el interior vale $0$ y $e^0=1$: es el valor más alto, porque $-x^2\le0$ y $e^v\le1$ para $v\le0$. Como $x^2$ no distingue $x$ de $-x$, la gráfica es simétrica respecto del eje vertical. Al alejarse de $0$, $-x^2$ se hace muy negativo y $e^{-x^2}$ se acerca a $0$ por arriba, sin tocarlo. El resultado es la campana de la estadística, y se ha dibujado solo razonando sobre la cadena.

**Observación 4.6** (la descomposición no es única). $e^{-x^2}$ también es $e^{u}$ aplicada a $u=-x^2$ en un solo paso, y $\sqrt{x^2+1}$ puede verse como $\sqrt{\cdot}\circ(x^2+1)$ o con tres máquinas. Se descompone hasta que cada pieza sea una función conocida del catálogo; más allá no hace falta.

> **Laboratorio interactivo: Descompón la fórmula: aparece e^(−x²) o sen(3x + 1) y arrastra las piezas en orden hasta reconstruirla**
>
> Elige una fórmula y arrastra las piezas, una por una, a las casillas en el orden en que actúan sobre $x$. Cada pieza correcta se queda y la gráfica azul pasa a ser la de la cadena armada hasta ahí; la gris es la meta. Sobran dos piezas que no pertenecen a la fórmula, y el botón de pista dice cuál sigue.
>
> Arrastra cada pieza a la casilla que sigue, empezando por la que actúa primero sobre x (o toca la pieza y luego la casilla). Sobran dos piezas que no pertenecen a esta fórmula.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-4

## Funciones monótonas

Para invertir una función hay que saber si, a cada salida, le corresponde una sola entrada. La propiedad más cómoda para saberlo es que la función sea siempre «para arriba» o siempre «para abajo».

**Definición 4.7** (creciente, decreciente, monótona). Sea $f$ una función y $I$ un intervalo contenido en su dominio. Se dice que $f$ es:

- **creciente** (*increasing*) en $I$ si $x_1<x_2$ implica $f(x_1)\le f(x_2)$, y **estrictamente creciente** (*strictly increasing*) si implica $f(x_1)<f(x_2)$;
- **decreciente** (*decreasing*) en $I$ si $x_1<x_2$ implica $f(x_1)\ge f(x_2)$, y **estrictamente decreciente** si implica $f(x_1)>f(x_2)$;
- **monótona** (*monotone*) en $I$ si es creciente o decreciente.

La condición se exige para **todas** las parejas de $I$, no solo para algunas. Ejemplos: $x^3$ es estrictamente creciente en $\mathbb{R}$; $x^2$ es estrictamente decreciente en $(-\infty,0]$ y estrictamente creciente en $[0,\infty)$, y por eso no es monótona en $\mathbb{R}$; una tarifa con un tramo plano (una **meseta**, *plateau*) es creciente pero no estrictamente. Un **contraejemplo** (*counterexample*, un caso que muestra que una afirmación general es falsa) útil es $1/x$: baja en $(-\infty,0)$ y baja en $(0,\infty)$, pero no es decreciente en la unión, porque cualquier $x_1<0<x_2$ da $f(x_1)<0<f(x_2)$.

*Diagrama: **Cuatro comportamientos de una función entre dos puntos $x_1<x_2$.** De izquierda a derecha: $x^3$ (estrictamente creciente), $1/x$ para $x>0$ (estrictamente decreciente), una función con meseta (creciente, no estricta) y $x^2$ cerca del cero (no monótona: baja y luego sube).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-5))

Probar que una función es estrictamente monótona es un cálculo con la definición. Por ejemplo, $x^3$: si $x_1<x_2$, entonces $x_2^3-x_1^3=(x_2-x_1)\bigl(x_1^2+x_1x_2+x_2^2\bigr)$, y el segundo factor es $(x_1+\tfrac{x_2}{2})^2+\tfrac34x_2^2$, que es positivo porque $x_1$ y $x_2$ no pueden ser ambos cero. En [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html) la derivada hará esto mucho más corto; aquí basta la definición.

**Proposición 4.8** (composición de monótonas). Si $f$ es monótona en $I$, $g$ es monótona en un intervalo que contiene a $f(I)$ y las dos son estrictas, entonces $g\circ f$ es estrictamente creciente si $f$ y $g$ tienen el mismo sentido, y estrictamente decreciente si tienen sentidos contrarios.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-comp-monotona).** Sea $x_1<x_2$ en $I$. Si $f$ es creciente, $f(x_1)<f(x_2)$; si es decreciente, $f(x_1)>f(x_2)$. Aplicar $g$ conserva la desigualdad si $g$ es creciente y la invierte si es decreciente. Se invierte una vez por cada «decreciente» entre las dos: ninguna o dos veces dejan el sentido creciente, una vez lo vuelve decreciente. $\blacksquare$

∎

Un uso inmediato: en $[0,\infty)$, $x^2$ crece, $-u$ decrece y $e^u$ crece; hay un solo cambio de sentido, así que $e^{-x^2}$ es estrictamente decreciente en $[0,\infty)$. Sin graficar nada.

> **Laboratorio interactivo: ¿Monótona? Arrastra dos puntos x₁ < x₂ sobre la gráfica y mira si f(x₁) < f(x₂) se sostiene en todo el intervalo**
>
> Elige una función y un intervalo y arrastra los dos puntos. La cuerda que los une es verde si $f(x_1)<f(x_2)$ y rosa si no. La lectura clasifica a $f$ en el intervalo, y los botones prueban 2 000 parejas al azar buscando una que rompa «creciente» o «decreciente»: un solo par basta para romperla. Prueba $x^3-3x$ en $[-3,3]$ y en $[1,3]$, y $1/x$ en $[-3,3]$.
>
> Arrastra los dos puntos naranjas sobre la curva (siempre dentro del intervalo sombreado, con x₁ a la izquierda de x₂). Los botones prueban 2 000 parejas al azar y, si hallan una que rompe la propiedad, la ponen en el tablero.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-5

## La inversa de una función real: inyectividad en un intervalo

Si cada salida de $f$ viene de una sola entrada, se puede «correr la máquina al revés»: dado $y$, encontrar el $x$ que lo produjo. Eso es lo que significa que $f$ sea **inyectiva** (*injective*), y en el [capítulo de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html) está definido para cualquier función, con la inversa como conjunto de pares. Para una función real hay una prueba visual: la **prueba de la recta horizontal** (*horizontal line test*). Es inyectiva si ninguna recta horizontal corta su gráfica más de una vez, como la recta vertical decide si una curva es una función.

*Diagrama: **La prueba de la recta horizontal con $x^2$.** En todo $\mathbb{R}$, la recta $y=2$ corta la parábola en dos puntos: no es inyectiva. Si se restringe a $[0,\infty)$ o a $(-\infty,0]$, la recta corta una sola vez.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-6))

La monótona estricta da la propiedad por una vía corta.

**Teorema 4.9** (estrictamente monótona implica inyectiva). Si $f$ es estrictamente monótona en un intervalo $I$, entonces $f$ es inyectiva en $I$.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-monotona-inyectiva).** Sean $x_1\ne x_2$ en $I$; se puede suponer $x_1<x_2$. Si $f$ es estrictamente creciente, $f(x_1)<f(x_2)$; si es estrictamente decreciente, $f(x_1)>f(x_2)$. En ambos casos $f(x_1)\ne f(x_2)$. $\blacksquare$

∎

El recíproco es falso en general: $1/x$ es inyectiva en $\mathbb{R}\setminus\{0\}$ y no es monótona en ese conjunto, que no es un intervalo (en cada intervalo donde está definida sí lo es, pero la unión no). Para funciones continuas en un intervalo sí es verdadero, por el teorema del valor intermedio de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html). Por eso, para buscar un intervalo donde invertir, se busca donde la gráfica sea monótona: entre dos cambios de sentido.

**Definición 4.10** (función inversa). Sea $f$ inyectiva en $I$. Su **inversa** (*inverse function*) $f^{-1}$ tiene como dominio el rango de $f$ en $I$, y a cada $y$ le asigna el único $x\in I$ con $f(x)=y$. Así,

$$
f^{-1}\bigl(f(x)\bigr)=x\ \text{ para } x\in I,\qquad f\bigl(f^{-1}(y)\bigr)=y\ \text{ para } y\in f(I).
$$

Cuidado con la notación: $f^{-1}$ **no** es $1/f$. Si $f(x)=2x+1$, $f^{-1}(x)=(x-1)/2$ mientras $1/f(x)=1/(2x+1)$. Y que una función sea inyectiva depende del intervalo: $x^2$ no lo es en $\mathbb{R}$, pero restringida a $[0,\infty)$ tiene como inversa a $\sqrt{x}$ (el [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html) lo retoma) y restringida a $(-\infty,0]$ tiene como inversa a $-\sqrt{x}$. La restricción elige la **rama** (*branch*) de la inversa. Para calcularla se despeja.

*Diagrama: **Receta para calcular $f^{-1}$.** Cuatro pasos sobre $f(x)=\frac{x+1}{x-2}$: escribir $y=f(x)$, despejar $x$, cambiar los nombres y revisar dominio, rango y una comprobación numérica.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-7))

**Ejemplo 4.11** (invertir una parábola en la rama correcta). Sea $f(x)=x^2-4x$ en $I=[2,\infty)$. Completando el cuadrado, $y=(x-2)^2-4$, y como $x\ge2$ se tiene $x-2=\sqrt{y+4}$, de donde $f^{-1}(y)=2+\sqrt{y+4}$. El rango de $f$ en $I$ es $[-4,\infty)$, que es el dominio de $f^{-1}$. En la rama $(-\infty,2]$ la inversa sería $2-\sqrt{y+4}$.

**Ejemplo 4.12** (una función, varias inversas). La gráfica de $f(x)=x^3-3x$ sube hasta $x=-1$ (donde vale $2$), baja hasta $x=1$ (donde vale $-2$) y vuelve a subir. Es estrictamente monótona en tres intervalos, $(-\infty,-1]$, $[-1,1]$ y $[1,\infty)$, y en cada uno tiene su propia inversa. La del tramo central tiene dominio $[-2,2]$, el rango de $f$ ahí. Para $y$ fuera de $[-2,2]$ la ecuación $f(x)=y$ tiene una sola solución real; para $y$ en $(-2,2)$, tres, una por rama; y para $y=\pm2$, dos (una de ellas doble). En el laboratorio de la sección siguiente, $x^3-3x$ es inyectiva en $[-1,1]$ y no lo es en $[-2,2]$.

Cuando se encadenan funciones, se deshacen en orden contrario, como los calcetines y los zapatos: se ponen calcetín y zapato, y se quitan zapato y calcetín.

**Proposición 4.13** (inversa de una composición). Si $f$ y $g$ son invertibles, entonces $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$.

**Demostración · [Proposición 4.13](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-inversa-comp).** Se calcula $(f^{-1}\circ g^{-1})\bigl((g\circ f)(x)\bigr)=f^{-1}\bigl(g^{-1}(g(f(x)))\bigr)=f^{-1}\bigl(f(x)\bigr)=x$, y de modo análogo $(g\circ f)\bigl((f^{-1}\circ g^{-1})(y)\bigr)=y$. $\blacksquare$

∎

*Diagrama: **Ida y vuelta.** Arriba, $f$ multiplica por 2 y $g$ suma 3: de 5 a 10 y a 13. Abajo, la vuelta usa primero la inversa de $g$ (resta 3) y después la de $f$ (divide entre 2): de 13 a 10 y a 5.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-8))

### Práctica (en la terminal): Componer, hallar dominios y despejar inversas con SymPy

Vas a componer funciones con `subs`, calcular el dominio de composiciones y pedirle a SymPy la inversa con `solve`, y a ver qué hace cuando la función no es inyectiva. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno.

```
# Windows
mkdir $HOME\funciones
cd $HOME\funciones
python -m venv .venv
.venv\Scripts\activate
pip install sympy

# macOS y Linux
mkdir -p ~/funciones
cd ~/funciones
python3 -m venv .venv
source .venv/bin/activate
pip install sympy
```

1. Guarda este programa como `composicion.py` dentro de `funciones`.

```
"""Composición, dominio e inversa con SymPy.

Uso: python composicion.py
"""
from sympy import Eq, S, Symbol, exp, log, solve, sqrt, symbols
from sympy.calculus.util import continuous_domain

x, y = symbols("x y", real=True)

# 1. Componer es sustituir: g(f(x)) es g.subs(x, f)
f = 2 * x + 1
g = x**2
print("g(f(x)) =", g.subs(x, f))
print("f(g(x)) =", f.subs(x, g))
print("g(f(1)) =", g.subs(x, f).subs(x, 1), "  f(g(1)) =", f.subs(x, g).subs(x, 1))

# 2. El dominio de una composición depende del orden
print("dominio de sqrt(ln x):", continuous_domain(sqrt(log(x)), x, S.Reals))
print("dominio de ln(sqrt x):", continuous_domain(log(sqrt(x)), x, S.Reals))
print("dominio de exp(-x^2): ", continuous_domain(exp(-(x**2)), x, S.Reals))

# 3. La inversa se despeja con solve(Eq(y, f), x)
print("inversa de 2x+1:        ", solve(Eq(y, 2 * x + 1), x))
print("inversa de (x+1)/(x-2): ", solve(Eq(y, (x + 1) / (x - 2)), x))

# 4. Si f no es inyectiva, solve devuelve varias ramas; restringir x a x > 0 deja una
yp = Symbol("y", positive=True)
xp = Symbol("x", positive=True)
print("inversa de x^2:         ", solve(Eq(yp, x**2), x))
print("inversa de x^2, x > 0:  ", solve(Eq(yp, xp**2), xp))
print("x^3 - 3x = 0 en:        ", solve(Eq(0, x**3 - 3 * x), x), "(tres entradas, una salida)")

# 5. La inversa deshace a f: f_inv(f(x)) = x
inv_lin = solve(Eq(y, 2 * x + 1), x)[0]
print("f_inv(f(x)) =", inv_lin.subs(y, 2 * x + 1).simplify())
```

2. Córrelo:

```
# Windows
python composicion.py

# macOS y Linux
python3 composicion.py
```

En esta máquina, la salida fue:

```
g(f(x)) = (2*x + 1)**2
f(g(x)) = 2*x**2 + 1
g(f(1)) = 9   f(g(1)) = 3
dominio de sqrt(ln x): Interval(1, oo)
dominio de ln(sqrt x): Interval.open(0, oo)
dominio de exp(-x^2):  Reals
inversa de 2x+1:         [y/2 - 1/2]
inversa de (x+1)/(x-2):  [(2*y + 1)/(y - 1)]
inversa de x^2:          [-sqrt(y), sqrt(y)]
inversa de x^2, x > 0:   [sqrt(y)]
x^3 - 3x = 0 en:         [0, -sqrt(3), sqrt(3)] (tres entradas, una salida)
f_inv(f(x)) = x
```

**Qué observar:** el orden de la composición cambia la fórmula y el valor (9 frente a 3), y también el dominio: $\sqrt{\ln x}$ empieza en 1 y $\ln\sqrt{x}$ en 0, sin incluirlo, tal como en el ejemplo del texto. `solve` despeja las dos inversas lineal y racional de una vez. Con $x^2$ devuelve dos ramas, $\pm\sqrt{y}$, y deja una sola cuando se le dice que $x>0$: restringir el dominio es escoger una rama. La ecuación $x^3-3x=0$ tiene tres soluciones, una por cada vez que la recta horizontal $y=0$ corta la gráfica: ahí la función no es inyectiva.

## La gráfica de la inversa es la reflexión en y = x

Si el punto $(a,b)$ está en la gráfica de $f$, entonces $f(a)=b$ y por tanto $f^{-1}(b)=a$: el punto $(b,a)$ está en la gráfica de $f^{-1}$. Intercambiar las coordenadas es reflejar el punto en la recta $y=x$.

**Teorema 4.14** (la inversa es el reflejo). La gráfica de $f^{-1}$ es la reflexión de la gráfica de $f$ en la recta $y=x$.

**Demostración · [Teorema 4.14](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-reflejo).** Se tiene $(a,b)$ en la gráfica de $f$ si y solo si $b=f(a)$, y esto equivale a $a=f^{-1}(b)$, es decir, a que $(b,a)$ esté en la gráfica de $f^{-1}$. Falta ver que $(b,a)$ es el reflejo de $(a,b)$ en $y=x$: el punto medio $\bigl(\tfrac{a+b}2,\tfrac{a+b}2\bigr)$ está en la recta y el segmento tiene dirección $(b-a,\,a-b)$, perpendicular a $(1,1)$. $\blacksquare$

∎

*Diagrama: **El espejo $y=x$.** La rama $x\ge0$ de $x^2$ (azul) y su inversa $\sqrt{x}$ (rosa) son reflejos una de otra; el punto $(2,4)$ pasa a $(4,2)$. A la derecha, lo que se intercambia: las coordenadas de cada punto, y el dominio con el rango.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-9))

De este espejo salen varias consecuencias gratis. El dominio de $f^{-1}$ es el rango de $f$ y el rango de $f^{-1}$ es el dominio de $f$: si $f(x)=\sqrt{x-2}+1$ tiene dominio $[2,\infty)$ y rango $[1,\infty)$, su inversa $f^{-1}(x)=(x-1)^2+2$ vive en $[1,\infty)$ y devuelve valores en $[2,\infty)$. Los puntos que están sobre $y=x$ no se mueven. Y el espejo conserva el sentido de la monotonía.

**Corolario 4.15** (la inversa conserva la monotonía). Si $f$ es estrictamente creciente en $I$, $f^{-1}$ es estrictamente creciente en $f(I)$. Lo mismo vale con «decreciente».

**Demostración · [Corolario 4.15](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-cor-inversa-monotona).** Sean $y_1<y_2$ en $f(I)$, con $y_i=f(x_i)$. Si fuera $x_1\ge x_2$, al ser $f$ creciente se tendría $y_1\ge y_2$, contra lo supuesto. Luego $x_1<x_2$, es decir, $f^{-1}(y_1)<f^{-1}(y_2)$. $\blacksquare$

∎

La pareja que más se usará es $e^x$ y $\ln x$: son inversas, $\ln(e^x)=x$ para todo $x$ y $e^{\ln x}=x$ para $x>0$, y por eso la gráfica de $\ln$ es la de $e^x$ reflejada. El dominio de $\ln$, $(0,\infty)$, es el rango de $e^x$. Todo eso se estudia en el [capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html), y en los capítulos [9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html) y [10](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html) se repite la misma idea con el seno y el arcoseno, que es una inversa de una rama del seno.

> **Laboratorio interactivo: El espejo y = x: dibuja una función, restríngela hasta que sea inyectiva y mira aparecer su inversa**
>
> Elige una función, y mueve los extremos $a$ y $b$ del intervalo. Si hay una recta horizontal que corta dos veces, el laboratorio la dibuja y el reflejo queda punteado: no es una función. Acorta el intervalo hasta que no haya cambio de sentido y el reflejo se vuelve la curva rosa de $f^{-1}$. El punto naranja y su reflejo muestran el intercambio de coordenadas.
>
> Arrastra los extremos azules a y b sobre el eje horizontal (o usa los deslizadores) y el punto naranja sobre la curva. El reflejo en la recta y = x aparece rosa cuando es una función y punteado cuando no lo es.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-2

## La inversa como conjunto de pares está en Lógica y conjuntos

Este capítulo trabaja con la gráfica y la fórmula. La versión de conjuntos, donde la inversa es el conjunto de pares con las coordenadas intercambiadas, la inyectividad vale para cualquier conjunto y no solo para los reales, y se distingue la inversa por la izquierda de la inversa por la derecha, está en el [capítulo 7 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html). Allí se demuestra que una función tiene inversa si y solo si es biyectiva; en la práctica real, eso se traduce en restringir el dominio a un intervalo donde sea inyectiva y tomar como codominio su rango.

> **En la práctica.** **Cadenas que se invierten.** Una conversión de unidades es una composición: de grados Celsius a Fahrenheit con $F=\tfrac95C+32$, y de vuelta con $C=\tfrac59(F-32)$, que es su inversa. Los lenguajes de programación tienen la composición en forma de «tuberías» (*pipelines*): un dato entra a una función, su salida entra a otra, y así. Cifrar y descifrar es una pareja función-inversa, y se deshace en orden contrario. Una red neuronal es una composición de capas, cada una una función simple; que el cálculo de una composición se haga capa por capa es lo que permite entrenarla, con la regla de la cadena de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html). Y las escalas logarítmicas, como los decibeles, funcionan porque $\log_{10}$ y $10^x$ se deshacen entre sí.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Sean $f(x)=3x-2$ y $g(x)=x^2$. Halla $g\circ f$ y $f\circ g$, y calcula ambas en $x=2$.

**Pista.** Sustituye la fórmula de $f$ en el lugar de $x$ de $g$, y al revés.

**Solución.** $(g\circ f)(x)=(3x-2)^2$ y $(f\circ g)(x)=3x^2-2$. En $x=2$: $(g\circ f)(2)=16$ y $(f\circ g)(2)=10$.

**Ejercicio 4.2** ★☆☆. Halla el dominio de $h(x)=\ln(4-x^2)$ y el de $k(x)=\sqrt{1/(x-3)}$.

**Pista.** Para $h$, lo que entra a $\ln$ debe ser positivo. Para $k$, lo que entra a la raíz debe ser mayor o igual que 0, y además $x\ne3$.

**Solución.** $h$: $4-x^2>0$ si $-2<x<2$; dominio $(-2,2)$. $k$: $1/(x-3)\ge0$ exige $x-3>0$ (no puede ser $0$ porque no se divide entre 0); dominio $(3,\infty)$.

**Ejercicio 4.3** ★☆☆. Descompón en máquinas simples: $\sqrt{1-x^2}$, $\ln(1+x^2)$ y $(\operatorname{sen}x)^2$.

**Pista.** Pregúntate qué le haces primero a $x$ y escribe cada resultado intermedio.

**Solución.** $\sqrt{1-x^2}$: $x\to x^2\to1-x^2\to\sqrt{\cdot}$. $\ln(1+x^2)$: $x\to x^2\to1+x^2\to\ln$. $(\operatorname{sen}x)^2$: $x\to\operatorname{sen}x\to(\cdot)^2$.

**Ejercicio 4.4** ★★☆. Calcula la inversa de $f(x)=\dfrac{2x-1}{x+3}$ y da el dominio y el rango de $f$ y de $f^{-1}$.

**Pista.** Escribe $y(x+3)=2x-1$ y junta los términos con $x$.

**Solución.** $xy+3y=2x-1$ da $x(y-2)=-1-3y$, así que $f^{-1}(y)=\dfrac{3y+1}{2-y}$. $f$ tiene dominio $\mathbb{R}\setminus\{-3\}$ y rango $\mathbb{R}\setminus\{2\}$; $f^{-1}$, al revés: dominio $\mathbb{R}\setminus\{2\}$ y rango $\mathbb{R}\setminus\{-3\}$.

**Ejercicio 4.5** ★★☆. La función $f(x)=x^2-6x+5$ no es inyectiva en $\mathbb{R}$. Elige un intervalo que contenga a $x=5$ donde sí lo sea y calcula su inversa.

**Pista.** Completa el cuadrado para ver dónde está el vértice.

**Solución.** $f(x)=(x-3)^2-4$, con vértice en $x=3$. En $[3,\infty)$ es estrictamente creciente, así que es inyectiva. Despejando, $x=3+\sqrt{y+4}$: $f^{-1}(x)=3+\sqrt{x+4}$, con dominio $[-4,\infty)$.

**Ejercicio 4.6** ★★☆. Usa la [Proposición 4.8](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-comp-monotona) para decidir dónde crece y dónde decrece $h(x)=e^{-x^2}$, sin dibujarla. Después compáralo con la gráfica.

**Pista.** En $(-\infty,0]$, $x^2$ decrece. Cuenta cuántas máquinas decrecientes hay en la cadena.

**Solución.** En $[0,\infty)$: $x^2$ crece, $-u$ decrece, $e^u$ crece; un solo cambio, así que $h$ decrece. En $(-\infty,0]$: $x^2$ decrece, $-u$ decrece, $e^u$ crece; dos cambios, así que $h$ crece. La campana sube hasta $x=0$ y baja después.

**Ejercicio 4.7** ★★★. Demuestra que si $f$ es estrictamente decreciente en $I$, entonces $f^{-1}$ es estrictamente decreciente en $f(I)$.

**Pista.** Sigue la demostración del corolario del texto, cambiando el sentido de las desigualdades.

**Solución.** Sean $y_1<y_2$ en $f(I)$, con $y_i=f(x_i)$. Si fuera $x_1\le x_2$, por ser $f$ decreciente se tendría $y_1\ge y_2$, contra lo supuesto. Luego $x_1>x_2$, es decir, $f^{-1}(y_1)>f^{-1}(y_2)$.

**Ejercicio 4.8** ★★★. Halla todas las rectas $y=mx+n$ que son su propia inversa ($f^{-1}=f$) y explica qué dice la gráfica.

**Pista.** La inversa de $mx+n$ es $(x-n)/m$ (con $m\ne0$). Iguala sus coeficientes con los de $mx+n$.

**Solución.** Hace falta $\tfrac1m=m$ y $-\tfrac nm=n$. De la primera, $m=\pm1$. Con $m=1$, $-n=n$ da $n=0$: la recta $y=x$. Con $m=-1$, $n=n$ se cumple siempre: todas las rectas $y=-x+n$. Geométricamente, una gráfica es su propio reflejo en $y=x$ si es simétrica respecto de esa recta, y las rectas de pendiente $-1$ son perpendiculares a ella.

## Con la IA

### Prompt para la IA: Revisar mi descomposición

```
Te paso tres fórmulas y mi descomposición de cada una en máquinas simples, de adentro hacia afuera. No me des la respuesta: dime en cuál me equivoqué de orden, en cuál usé una pieza que no es del catálogo básico y en cuál el dominio de la composición cambia si simplifico antes.
```

### Prompt para la IA: Invertir sin trampa

```
Dame cinco funciones reales, mezclando las inyectivas y las que no lo son. Yo te digo en cuáles hay inversa y, si no la hay, en qué intervalo la restringiría. Después corrige mis respuestas con la prueba de la recta horizontal y pídeme comprobar $f^{-1}(f(x))=x$ en una de ellas.
```

## La idea clave

Componer es conectar máquinas: $(g\circ f)(x)=g(f(x))$, con $f$ primero. Funciona en los $x$ que $f$ acepta cuyo resultado $g$ también acepta, y no es conmutativa. Descomponer una fórmula es descubrir esa cadena, y de ella se deduce todo: el dominio, la monotonía y, en el capítulo 3, la gráfica. Una función estrictamente monótona en un intervalo es inyectiva, y por eso tiene inversa allí; la gráfica de la inversa es el reflejo de la de $f$ en la recta $y=x$, con el dominio y el rango intercambiados.

## Pruébate

### Pruébate

- **¿Qué significa $g\circ f$ y cuál de las dos máquinas actúa primero?**
  Respuesta: $(g\circ f)(x)=g(f(x))$: actúa primero $f$, y $g$ recibe su salida.
- **¿Cuál es el dominio de $\sqrt{x-3}$ visto como composición?**
  Respuesta: Los $x$ con $f(x)=x-3\ge0$, es decir, $[3,\infty)$.
- **¿Es $f^{-1}$ lo mismo que $1/f$?**
  Respuesta: No. $f^{-1}$ deshace a $f$; $1/f$ es el inverso multiplicativo del número $f(x)$.
- **¿Por qué $x^2$ no tiene inversa en $\mathbb{R}$ pero sí en $[0,\infty)$?**
  Respuesta: En $\mathbb{R}$ la recta $y=4$ la corta en $x=\pm2$: dos entradas para una salida. En $[0,\infty)$ es estrictamente creciente, y por tanto inyectiva.
- **Si $(3,7)$ está en la gráfica de $f$, ¿qué punto está en la de $f^{-1}$?**
  Respuesta: El $(7,3)$.
- **¿Cuál es la inversa de $g\circ f$?**
  Respuesta: $f^{-1}\circ g^{-1}$: se deshace en orden contrario.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de la función inversa del cálculo y qué condición sobre la derivada garantiza que una función tiene inversa cerca de un punto?
   Pista: busca «inverse function theorem one variable».
2. ¿Qué es la función $W$ de Lambert y por qué la inversa de $x\,e^x$ no se puede escribir con las funciones del catálogo?
   Pista: busca «Lambert W function».
3. ¿Por qué el cifrado ROT13 es una involución, es decir, una función que es su propia inversa?
   Pista: busca «ROT13 involution».
4. ¿Cómo se calcula la derivada de una composición y qué relación tiene con el entrenamiento de las redes neuronales?
   Pista: busca «chain rule backpropagation».
5. ¿Cómo se demuestra que una función continua e inyectiva en un intervalo es estrictamente monótona?
   Pista: busca «continuous injective function interval strictly monotone proof».

## Para saber más

### Para saber más

- [Function composition](https://en.wikipedia.org/wiki/Function_composition) · la composición, sus propiedades y su notación en distintos campos, en inglés
- [Inverse function](https://en.wikipedia.org/wiki/Inverse_function) · la inversa, la prueba de la recta horizontal y las inversas de funciones no inyectivas, en inglés
- [Funciones inversas, de Paul's Online Notes](https://tutorial.math.lamar.edu/Classes/Alg/InverseFunctions.aspx) · una introducción con ejemplos para despejar inversas, en inglés
- [Resolución de ecuaciones con SymPy](https://docs.sympy.org/latest/modules/solvers/solvers.html) · la documentación de solve que usa la práctica, en inglés
- [Dominio y continuidad con SymPy](https://docs.sympy.org/latest/modules/calculus/index.html) · la documentación de continuous_domain, en inglés
