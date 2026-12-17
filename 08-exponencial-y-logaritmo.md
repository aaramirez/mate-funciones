---
titulo: "Exponencial y logaritmo"
curso: "Funciones"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Exponencial y logaritmo

*Hasta ahora la variable estaba en la base: x al cuadrado, x a la un tercio. Aquí pasa al exponente, y la función hace algo que ninguna de las anteriores hacía: multiplica en lugar de sumar. Eso describe poblaciones, desintegraciones y capitales, y su inversa, el logaritmo, convierte productos en sumas, curvas en rectas y números enormes en números cómodos: decibeles, pH, magnitud de un sismo, la regla de cálculo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html.

El material de Matemática está en proceso de curado: puede tener errores.

## De potencias racionales a exponentes reales

Una cuenta duplica su saldo cada año. A los 0 años hay 1, al año 2 y a los 2 años 4: el saldo es $2^t$. ¿Cuánto hay a los seis meses? Si el saldo se duplicó en el año, dos medios años deben multiplicar por 2, y el factor de medio año ha de ser el número que, multiplicado por sí mismo, da 2: $2^{1/2}=\sqrt2$. El [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html) ya hizo ese paso con las raíces. Falta el último: ¿qué significa $2^{\sqrt2}$, si $\sqrt2$ no es una fracción?

*Diagrama: **Cuatro escalones de exponentes.** Cada fila amplía a la anterior sin romper las leyes de los exponentes: naturales ($2^3=8$), enteros ($2^0=1$, $2^{-2}=1/4$), racionales ($2^{1/2}=\sqrt2$) y reales ($2^{\sqrt2}\approx2{,}6651$), definidos con el supremo.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-1))

Conviene fijar la diferencia con lo anterior. En $x^2$ la variable está en la base y el exponente es fijo: es una **potencia**, la del [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html). En $2^x$ la base es fija y la variable está en el exponente: es una **exponencial**. Parecen primas, pero se comportan distinto: $x^2$ crece cada vez más despacio en comparación con $2^x$, y $2^x$ nunca se anula ni cambia de signo.

Para una base $b>0$, la potencia $b^{p/q}=\bigl(\sqrt[q]{b}\bigr)^p$ (con $p/q$ irreducible) no tiene problemas de signo, porque $b$ es positivo. Cumple las leyes $b^{r+s}=b^rb^s$ y $(b^r)^s=b^{rs}$, y si $b>1$ es creciente en el exponente: si $r<s$, entonces $b^{s-r}=\bigl(\sqrt[n]{b}\bigr)^m>1$, porque una raíz de un número mayor que 1 es mayor que 1 ([Proposición 5.7](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-creciente)).

Se pide $b>0$ por la misma razón que el [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html) tuvo que fijar una convención con $x<0$: con base negativa, $(-8)^{1/3}$ existe pero $(-8)^{1/2}$ no, y un exponente real cualquiera ($(-8)^{\sqrt2}$) no tendría ningún valor sensato. Con $b>0$ todo exponente real funciona.

La idea para un exponente irracional es la de una regla con marcas muy finas: $2^{\sqrt2}$ debe quedar **entre** $2^{1{,}41}$ y $2^{1{,}42}$, entre $2^{1{,}414}$ y $2^{1{,}415}$, y así sin parar. Si esas cotas se juntan, solo cabe un número entre ellas. Es también lo que hace una calculadora: nunca maneja el irracional exacto, sino un racional tan cercano como le alcanzan las cifras. Que se junten lo garantiza un cálculo corto.

**Lema 8.1** (la raíz de b se pega a 1). Si $b>1$ y $n$ es un natural, entonces $b^{1/n}-1\le\dfrac{b-1}{n}$.

**Demostración · [Lema 8.1](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-brecha).** Sea $d=b^{1/n}-1>0$. Como $(1+d)^n\ge1+nd$ (el **binomio de Newton**, *binomial theorem*, con todos los términos positivos), $b\ge1+nd$, de donde $d\le(b-1)/n$. $\blacksquare$

∎

**Proposición 8.2** (los racionales encierran el valor). Sea $b>1$ y $r\le s$ racionales con $s-r\le1/n$. Entonces $b^s-b^r\le b^r\,\dfrac{b-1}{n}$. Así, las cotas $b^r$ y $b^s$ se acercan tanto como se quiera si $r$ y $s$ se acercan.

**Demostración · [Proposición 8.2](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-encierro).** $b^s-b^r=b^r\bigl(b^{s-r}-1\bigr)\le b^r\bigl(b^{1/n}-1\bigr)\le b^r\,\dfrac{b-1}{n}$: primero la monotonía y luego el lema. $\blacksquare$

∎

**Definición 8.3** (potencia de exponente real). Sea $b>1$ y $x$ real. Se define $b^x=\sup\{\,b^r : r\in\mathbb{Q},\ r\le x\,\}$. Para $0<b<1$, $b^x=\bigl(1/b\bigr)^{-x}$, y $1^x=1$.

El supremo existe por el **axioma del supremo** (*least upper bound property*) del [capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html): el conjunto no es vacío y cualquier $b^s$ con $s\ge x$ racional es una cota superior. La proposición añade que $b^x$ también es el ínfimo de los $b^s$ con $s\ge x$: las cotas de los dos lados se juntan. Por ejemplo, $2^{1{,}41}\approx2{,}6574$ y $2^{1{,}42}\approx2{,}6759$ ya encierran a $2^{\sqrt2}\approx2{,}6651$.

*Diagrama: **El cerco sobre $2^{\sqrt2}$.** Con cada cifra más de $\sqrt2$, el intervalo de exponentes racionales $[r,s]$ se hace diez veces más corto y el de potencias $[2^r,2^s]$ se encoge en la misma proporción. La línea de puntos es $2^{\sqrt2}$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-2))

**Teorema 8.4** (leyes de los exponentes reales). Para $b,c>0$ y $x,y$ reales: $b^{x+y}=b^xb^y$, $(b^x)^y=b^{xy}$, $(bc)^x=b^xc^x$; y si $b>1$ y $x<y$, entonces $b^x<b^y$.

Aquí se demuestran la primera ley y la monotonía estricta. Las otras dos leyes siguen el mismo esquema (aproximar por racionales y usar la [Proposición 8.2](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-encierro)) y se omiten.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-leyes).** Se toma $b>1$; para $0<b<1$ se usa $b^x=(1/b)^{-x}$, y $b=1$ es trivial. Para $x$ racional, $\sup\{b^r:r\le x\}$ es $b^x$ por la monotonía de los racionales, de modo que la definición no contradice la de los capítulos anteriores.

*Monotonía.* Sea $x<y$. Entre dos reales hay racionales: se toman $r<r'$ con $x<r<r'<y$. Todo racional $q\le x$ cumple $q\le r$, así que $b^q\le b^r$ y por tanto $b^x\le b^r$. Por la monotonía estricta de los racionales, $b^r<b^{r'}$. Y como $r'\le y$, $b^{r'}$ es uno de los números cuyo supremo es $b^y$, de modo que $b^{r'}\le b^y$. Juntas, $b^x\le b^r<b^{r'}\le b^y$. (Con un solo racional entre $x$ e $y$ solo saldría $b^x\le b^r\le b^y$, sin la desigualdad estricta.)

*Suma de exponentes.* Se llama $T=\{\,r+s : r,s\in\mathbb{Q},\ r\le x,\ s\le y\,\}$. El producto de los supremos de dos conjuntos de positivos acotados es el supremo de los productos, y $b^rb^s=b^{r+s}$ para racionales, así que

$$
b^xb^y=\sup\{\,b^t : t\in T\,\}.
$$

Falta ver que ese supremo es $b^{x+y}$. Como todo $t\in T$ es un racional $\le x+y$, el supremo es $\le b^{x+y}$. Para la otra desigualdad basta probar que cada $b^t$ con $t$ racional, $t\le x+y$, es $\le\sup\{b^u:u\in T\}$. Dado un natural $n$, sean $r_n=\lfloor2nx\rfloor/2n$ y $s_n=\lfloor2ny\rfloor/2n$: son racionales con $r_n\le x<r_n+\frac1{2n}$ y $s_n\le y<s_n+\frac1{2n}$, y $u_n=r_n+s_n\in T$ cumple $u_n\le x+y<u_n+\frac1n$. Si $t\le u_n$, entonces $b^t\le b^{u_n}$. Si no, $u_n<t\le x+y<u_n+\frac1n$ y la [Proposición 8.2](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-encierro) da $b^t\le b^{u_n}+b^{u_n}\dfrac{b-1}{n}\le\sup b^T+\dfrac{b^N(b-1)}{n}$, donde $N$ es un entero con $x+y<N$ (así $b^{u_n}\le b^N$). En los dos casos $b^t\le\sup b^T+b^N(b-1)/n$ para todo $n$, y al crecer $n$ queda $b^t\le\sup b^T$. Luego $b^{x+y}=\sup\{b^t:t\le x+y\}\le\sup b^T=b^xb^y$, y con la otra desigualdad, $b^{x+y}=b^xb^y$. $\blacksquare$

∎

**Ejemplo 8.5** (ordenar potencias sin calcularlas). ¿Qué es mayor, $2^{\sqrt2}$ o $2^{1{,}5}$? Como $2>1$ la exponencial crece, y $\sqrt2\approx1{,}414<1{,}5$, así que $2^{\sqrt2}<2^{1{,}5}$: es la comparación de los exponentes, sin calcular ninguna de las dos. (Los valores, $2{,}665$ y $2{,}828$, lo confirman.)

> **Laboratorio interactivo: De 2^(p/q) a 2^x: elige un x irracional y mira los exponentes racionales cada vez más cercanos encerrar el valor**
>
> Elige la base ($2$, $3$ o $10$) y un número irracional $x$ ($\sqrt2$, $\sqrt3$, $\pi$, $e$, $\varphi$ o $\sqrt[3]{2}$), y sube el número de cifras decimales $n$. Los racionales $r=p/10^n$ y $s=r+10^{-n}$ encierran a $x$, y la gráfica es la curva $b^x$ entre ellos, ampliada para llenar el cuadro: las dos esquinas verdes son $b^r$ y $b^s$, y el punto naranja es $b^x$. La lectura da $p/q$ reducido, las cotas y su ancho.
>
> Sube n con el deslizador (o con «Acercar»). Cada cifra más reduce 10 veces el intervalo [r, s] del exponente, y el cuadro se amplía para que siga llenando la pantalla: el punto naranja nunca sale de él.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-lab-3

## La exponencial: crecimiento y decaimiento

Una hoja de papel de $0{,}1$ mm doblada por la mitad 42 veces tendría, en teoría, un grosor de $0{,}1\cdot2^{42}$ mm, unos $440\,000$ km: más que la distancia a la Luna. Doblar es multiplicar por 2, y multiplicar repetidamente crece de un modo que sumar nunca alcanza.

**Definición 8.6** (función exponencial). La **función exponencial de base $b$** (*exponential function*) es $f(x)=b^x$, con $b>0$ y $b\ne1$ ($b=1$ daría la constante $1$). El número $b$ es la **base**.

**Proposición 8.7** (la forma de la exponencial). Sea $f(x)=b^x$. Entonces: **(a)** $\operatorname{dom}f=\mathbb{R}$ y su rango es $(0,\infty)$; **(b)** $f(0)=1$ y $f(1)=b$; **(c)** si $b>1$, $f$ es estrictamente creciente, y si $0<b<1$, estrictamente decreciente; **(d)** $f(x+h)/f(x)=b^h$ para todo $x$: la razón entre dos valores separados por $h$ no depende de $x$; **(e)** la gráfica de $(1/b)^x$ es la de $b^x$ reflejada en el eje vertical.

**Demostración · [Proposición 8.7](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-exp-forma).** (a) $b^x\ge b^r>0$ para algún racional $r\le x$. Con $b>1$, la desigualdad de Bernoulli del lema [Lema 8.1](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-brecha) da $b^n\ge1+n(b-1)$, así que $b^n\to\infty$ y $b^{-n}\to0$: la función toma valores tan grandes y tan cercanos a $0$ como se quiera. Que no haya huecos en $(0,\infty)$ lo garantiza el teorema del valor intermedio de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html), que se aplica porque la [Proposición 8.2](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-encierro) muestra que $b^x$ varía poco cuando $x$ varía poco. (b) $b^0=1$ y $b^1=b$. (c) es la [Teorema 8.4](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-leyes), y para $b<1$ se usa $b^x=1/(1/b)^x$. (d) es $b^{x+h}=b^xb^h$. (e) $(1/b)^x=b^{-x}$, que es $f(-x)$: la reflexión del [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html). $\blacksquare$

∎

La propiedad (d) es la huella de la exponencial: **cada paso de longitud $h$ multiplica por el mismo número**. Una recta suma lo mismo en cada paso; una exponencial multiplica por lo mismo. Si $b>1$ es crecimiento, y si $0<b<1$, decaimiento. Con $b=2$, el tiempo para duplicar es 1 paso; con $b=1/2$ el valor se reduce a la mitad en cada paso.

*Diagrama: **Las familias $b^x$.** A la izquierda, $2^x$, $e^x$ y $10^x$ (crecientes) y $(1/2)^x$ (decreciente) en la misma ventana. Todas pasan por $(0,1)$ y se pegan al eje horizontal por un lado; cuanto mayor es $b>1$, más rápido suben. A la derecha, el resumen de los dos casos.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-3))

*Diagrama: **Sumar frente a multiplicar.** A la izquierda, una sucesión que gana $2$ en cada paso: $1,3,5,7,\dots$ A la derecha, una que se multiplica por $2$ en cada paso: $1,2,4,8,\dots$ Las barras de la derecha dejan de caber enseguida.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-4))

Las transformaciones del [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html) valen igual aquí, con un detalle propio de la exponencial: $2^{x-c}=2^{-c}\cdot2^x$, así que **trasladar en horizontal es lo mismo que estirar en vertical**. Y la asíntota sube o baja con la traslación vertical: la gráfica de $3\cdot2^{x-1}-2$ es la de $2^x$ corrida una unidad a la derecha, estirada tres veces y bajada dos, y su asíntota es $y=-2$ en lugar del eje.

En la práctica, $b$ suele escribirse como $1+r$: un crecimiento del 5 % por paso es $b=1{,}05$, y una pérdida del 20 % por paso es $b=0{,}8$. Con dos datos se encuentra la exponencial entera.

**Ejemplo 8.8** (de dos datos a la función). Una cantidad vale $6$ en $x=1$ y $24$ en $x=3$, y crece de forma exponencial, $y=C\,b^x$. Dividir las dos condiciones elimina $C$: $\dfrac{C\,b^3}{C\,b}=b^2=\dfrac{24}{6}=4$, así que $b=2$ (la base es positiva). Entonces $C=6/2=3$ y la función es $y=3\cdot2^x$: se duplica en cada paso.

Por eso una exponencial con $b>1$ termina superando a cualquier potencia $x^k$: en $x=10$, $2^x=1024$ apenas supera a $x^3=1000$, pero en $x=20$ es $2^x>10^6$ mientras $x^3=8000$.

> **Laboratorio interactivo: La base de la exponencial: mueve la base entre 0 y 5 y mira crecer, aplanarse o decaer la curva y su inversa reflejada**
>
> Mueve la base $b$ con el deslizador, o arrastra el punto naranja $(1,b)$ hacia arriba y abajo. Con $b>1$ la curva sube; con $b<1$ baja; con $b=1$ es la recta $y=1$ y se marca. La curva rosa es el reflejo de $b^x$ en la recta $y=x$, que es $\log_b x$ (la sección siguiente). La lectura da el tiempo de duplicación o la vida media. El menor valor de $b$ es $0{,}1$, porque $b>0$.
>
> Arrastra el punto naranja (1; b) hacia arriba o abajo, o usa el deslizador. Con b mayor que 1 la curva sube; con b menor que 1, baja; con b = 1 se aplana en la recta y = 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-lab-1

## El logaritmo como inversa y sus propiedades

Si $2^x$ responde «¿en cuánto queda el 1 si lo duplico $x$ veces?», el logaritmo hace la pregunta contraria: ¿**cuántas veces** hay que duplicar para llegar a 8? Tres.

**Definición 8.9** (logaritmo). Sea $b>0$, $b\ne1$. El **logaritmo en base $b$** (*logarithm*) de $x>0$ es el único número $y$ tal que $b^y=x$, y se escribe $y=\log_bx$. Es la **inversa** de $b^x$:

$$
\log_b\bigl(b^x\bigr)=x\ \text{ para todo } x,\qquad b^{\log_bx}=x\ \text{ para } x>0.
$$

Esto es la [Definición 4.10](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-inversa) aplicada a una función estrictamente monótona ([Teorema 4.9](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-monotona-inyectiva)), así que existe. Su dominio es el rango de $b^x$, o sea $(0,\infty)$, y su rango es $\mathbb{R}$. Por el [Teorema 4.14](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-reflejo), su gráfica es la de $b^x$ reflejada en $y=x$: el eje horizontal, asíntota de la exponencial, pasa a ser la recta vertical $x=0$, que el logaritmo nunca toca. Se cumple $\log_b1=0$ y $\log_bb=1$; con $b>1$, $\log_bx$ es negativo para $0<x<1$ y crece, lentamente, sin cota. Y por el [Corolario 4.15](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-cor-inversa-monotona), conserva el sentido de $b^x$.

*Diagrama: **Exponencial y logaritmo, reflejos.** La curva $2^x$ (azul) y la curva $\log_2x$ (rosa) son simétricas respecto de $y=x$: $(3,8)$ pasa a $(8,3)$. A la derecha, dominio y rango se intercambian.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-5))

**Teorema 8.10** (propiedades del logaritmo). Para $x,y>0$ y $r$ real: $\log_b(xy)=\log_bx+\log_by$, $\ \log_b(x/y)=\log_bx-\log_by$, $\ \log_b\bigl(x^r\bigr)=r\log_bx$.

**Demostración · [Teorema 8.10](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-log-prop).** Sean $u=\log_bx$ y $v=\log_by$, o sea $x=b^u$ e $y=b^v$. Entonces $xy=b^{u+v}$, $x/y=b^{u-v}$ y $x^r=b^{ur}$ por las leyes de los exponentes; el logaritmo de cada uno es el exponente. $\blacksquare$

∎

*Diagrama: **Dos caminos para $8\times16$.** Arriba, multiplicar de frente. Abajo, con logaritmo base 2: $\log_28=3$ y $\log_216=4$ se **suman** y $2^7=128$ devuelve el producto. El logaritmo cambió un producto por una suma.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-6))

Con ellas, $\log_2\bigl(8\cdot16\bigr)=3+4=7$ y $\log_{10}0{,}001=-3$. También permiten **desarmar** una expresión: $\log_2\dfrac{8x^3}{y}=3+3\log_2x-\log_2y$. Y explican que el logaritmo crece muy despacio: $\log_2x$ llega a $20$ solo cuando $x$ pasa del millón. Como $b^x$ es inyectiva ([capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html)), $b^u=b^v$ implica $u=v$: $4^x=8$ se escribe $2^{2x}=2^3$ y da $x=3/2$. Cuando las bases no se pueden igualar, se toma logaritmo: $2\cdot5^x=40$ da $5^x=20$ y $x=\dfrac{\ln20}{\ln5}\approx1{,}861$.

Una trampa: no hay regla para la suma, $\log_b(x+y)\ne\log_bx+\log_by$. Y las propiedades piden $x,y>0$: $\ln\bigl(x^2\bigr)=2\ln\lvert x\rvert$, no $2\ln x$, que ni siquiera existe para $x<0$. Como en el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html), el dominio se mira antes de simplificar. Esta propiedad construyó la **regla de cálculo** (*slide rule*), la herramienta de ingenieros hasta los años setenta: marcas separadas por $\log x$, de modo que juntar dos longitudes multiplica.

> **Laboratorio interactivo: La regla de cálculo: dos reglas en escala logarítmica; alinéalas y multiplica sumando longitudes**
>
> La regla de arriba (naranja) y la de abajo (azul) llevan marcas en escala logarítmica: la distancia desde el 1 hasta $x$ es $\log_{10}x$. Desliza la regla de abajo con el deslizador de $a$ (o arrastrándola) para poner su 1 bajo $a$ y mueve el cursor naranja hasta un $y$ de la regla de abajo: arriba, en la misma vertical, está $a\cdot y$. La lectura suma las dos longitudes, $\log_{10}a+\log_{10}y$, y las compara con $\log_{10}(ay)$.
>
> Arrastra la regla de abajo para deslizarla y la de arriba para mover el cursor, o usa los deslizadores. La distancia entre dos marcas es el logaritmo de su cociente.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-lab-4

## Logaritmo natural y decimal; cambio de base

Dos bases dominan. La base $10$ da el **logaritmo decimal** (*common logarithm*), que cuenta ceros: $\log_{10}1000=3$. La base $e\approx2{,}71828$ da el **logaritmo natural** (*natural logarithm*), $\ln x=\log_ex$. En Python, `math.log` es el natural, `math.log10` el decimal y `math.log2` el de base 2. Las calculadoras no son uniformes: la tecla `log` suele ser el decimal. En este curso, siempre $\ln$ y $\log_{10}$, sin $\log$ a secas.

El logaritmo en base 2 cuenta **bits**: el número de cifras binarias de un entero $n\ge1$ es $\lfloor\log_2n\rfloor+1$ (con $\lfloor\cdot\rfloor$ de la [parte entera](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html)), así que $1000$ cabe en $10$ bits y $10^6$ en $20$ (porque $2^{20}=1\,048\,576$). Con la base 10, $\lfloor\log_{10}n\rfloor+1$ es el número de cifras decimales. En los dos casos, el logaritmo es una forma de preguntar «¿de qué orden de magnitud es este número?».

¿Hacen falta todas las bases? Basta una, porque todas se parecen.

**Teorema 8.11** (cambio de base). Sean $a,b>0$ distintos de 1 y $x>0$. Entonces $\log_bx=\dfrac{\log_ax}{\log_ab}$. En particular, $\log_bx=\dfrac{\ln x}{\ln b}$.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-cambio-base).** Sea $y=\log_bx$, es decir $b^y=x$. Se toma $\log_a$ de los dos lados: $y\log_ab=\log_ax$. $\blacksquare$

∎

La consecuencia visual: $\log_bx=\dfrac1{\ln b}\,\ln x$ es una dilatación **vertical** de $\ln x$, la de la familia $a\cdot f(x)$ del [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html), con factor $1/\ln b$. Así, $\log_2x=1{,}4427\,\ln x$ y $\log_{10}x=0{,}4343\,\ln x$: las tres curvas tienen la misma forma. Sirve para calcular: $\log_21000=\dfrac{\ln1000}{\ln2}\approx\dfrac{6{,}9078}{0{,}6931}\approx9{,}966$ (y $2^{10}=1024$ confirma que va bien), y para despejar exponentes: $3^x=7$ da $x=\dfrac{\ln7}{\ln3}\approx1{,}7712$.

> **Laboratorio interactivo: Cambio de base: mira log₂ x, ln x y log₁₀ x en la misma ventana y estira una hasta calzar con otra**
>
> Elige la curva que vas a estirar y la que quieres alcanzar. Con el deslizador $k$ (o arrastrando el punto naranja hacia arriba y abajo) la curva azul es $k$ veces la elegida; la rosa es la meta, y las punteadas son las tres originales. Cuando coinciden, la lectura marca el valor de $k$ que sirvió y lo compara con $\ln b/\ln a$.
>
> Arrastra el punto naranja (en x = 4) hacia arriba o abajo para estirar la curva azul, o usa el deslizador. Cuando la azul tapa a la rosa, el factor k es el cambio de base.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-lab-5

## El número e en una primera mirada

¿Por qué $e$ y no otro número? Hay dos caminos para verlo. El primero viene de un banco: un capital de 1 gana el 100 % anual. Si el interés se paga una vez al año, queda $2$; dos veces (50 % cada semestre), $\bigl(1+\tfrac12\bigr)^2=2{,}25$; cada mes, $\bigl(1+\tfrac1{12}\bigr)^{12}\approx2{,}6130$; cada día, $\approx2{,}7146$; y con un millón de pagos al año, $\approx2{,}71828$. Pagar más seguido ayuda cada vez menos: la sucesión $\bigl(1+\tfrac1n\bigr)^n$ se estabiliza en un número, $e=2{,}718281828\ldots$, irracional. Que de verdad converge, y por qué a un número, se demuestra en [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html); el interés compuesto, con todas sus fórmulas, está en [Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/temario.html).

*Diagrama: **Dos pistas hacia $e$.** A la izquierda, $\bigl(1+\tfrac1n\bigr)^n$ sube y se acerca a $e$ (línea de puntos). A la derecha, la pendiente con que cada base sale del punto $(0,1)$, medida con un paso de $0{,}001$: para $e$ es casi exactamente 1.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-7))

El segundo camino es geométrico: cada $b^x$ pasa por $(0,1)$ pero sube con distinta inclinación. Midiendo la pendiente entre $x=0$ y $x=0{,}001$ se obtiene $0{,}693$ para $b=2$, $1{,}099$ para $b=3$ y $2{,}305$ para $b=10$; con $b=e$ sale $1{,}0005$, que es 1 salvo el error del paso. **$e$ es la base cuya curva sale de $(0,1)$ con pendiente 1**, y esa es la razón de que en el cálculo todo sea más simple con ella. Los números $0{,}693$, $1{,}099$ y $2{,}305$ son $\ln2$, $\ln3$ y $\ln10$: no es casualidad, como muestra lo siguiente.

**Proposición 8.12** (toda exponencial es una e^(kx)). Para $b>0$, $b^x=e^{x\ln b}$. Es decir, $b^x=e^{kx}$ con $k=\ln b$.

**Demostración · [Proposición 8.12](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-base-e).** Como $b=e^{\ln b}$, $b^x=\bigl(e^{\ln b}\bigr)^x=e^{x\ln b}$ por la [Teorema 8.4](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-leyes). $\blacksquare$

∎

Para tener a mano: $e^{-1}\approx0{,}368$, $e^{0{,}5}\approx1{,}649$, $e\approx2{,}718$ y $e^2\approx7{,}389$; la tecla $e^x$ de una calculadora y `math.exp` en Python calculan esta función, y $\ln$ la deshace. La combinación $e^{rt}$ describe un crecimiento a tasa $r$ **continua**, sin saltos de pago.

Con ella, el signo de $k$ decide: $k>0$ es crecimiento, $k<0$ decaimiento. Por ejemplo, $2^x=e^{0{,}693x}$ y $(1/2)^x=e^{-0{,}693x}$. Se puede trabajar siempre con $e$ y cambiar de base solo al final.

## Escalas logarítmicas y semilogarítmicas

En una escala lineal, pasos iguales son **diferencias** iguales. En una **escala logarítmica** (*logarithmic scale*) los pasos iguales son **razones** iguales: del 1 al 10 hay la misma distancia que del 10 al 100. Así caben en una regla datos que van de lo diminuto a lo enorme. Por eso hay tres escalas logarítmicas que usamos sin pensarlo: el **decibelio** (sonido), el **pH** (acidez) y la **magnitud** de un sismo, donde cada unidad equivale a unas 32 veces más energía.

*Diagrama: **Los mismos cinco números, en dos reglas.** Arriba, escala lineal: $1$, $10$ y $100$ se amontonan junto al $0$. Abajo, escala logarítmica: los cinco quedan a la misma distancia. Debajo, tres usos: decibeles, pH y magnitud.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-8))

Un gráfico **semilogarítmico** (*semilog plot*) deja el eje $x$ lineal y pone el $y$ en escala logarítmica. Es la herramienta para reconocer una exponencial.

**Proposición 8.13** (la exponencial es una recta en semilog). Si $y=C\,b^x$ con $C>0$, entonces $\log_{10}y=\log_{10}C+x\log_{10}b$: en escala semilogarítmica es una **recta** de pendiente $\log_{10}b$ y ordenada $\log_{10}C$.

**Demostración · [Proposición 8.13](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-semilog).** Se toma $\log_{10}$ de los dos lados y se aplican las propiedades del [Teorema 8.10](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-log-prop): $\log_{10}(C\,b^x)=\log_{10}C+x\log_{10}b$. $\blacksquare$

∎

**Ejemplo 8.14** (leer una gráfica semilog). En un gráfico semilog, una recta pasa por $(0;\,100)$ y por $(10;\,1000)$. En 10 pasos el valor se multiplicó por 10, es decir, la pendiente es $\log_{10}(1000/100)/10=0{,}1$. Entonces $b=10^{0{,}1}\approx1{,}259$: crece cerca del $26\,\%$ por paso, y el modelo es $y=100\cdot10^{0{,}1x}$.

Cuando lo que se vuelve recta es el gráfico con **los dos** ejes logarítmicos (*log-log*), el fenómeno es una potencia, $y=Cx^k$, y la pendiente es $k$. La semilog es para exponenciales; la log-log, para potencias.

Una escala logarítmica tiene una limitación: **no tiene cero ni negativos**, porque $\log_bx$ no existe para $x\le0$. Un dato que puede valer $0$ no se puede graficar en semilog, y el cero se quedaría infinitamente lejos del 1.

Así se lee un fenómeno: si los puntos de un gráfico semilog caen sobre una recta, es exponencial, y de la recta salen $C$ y $b$; si se curvan hacia arriba, crece más rápido que una exponencial, y hacia abajo, más lento (un polinomio, por ejemplo).

> **Laboratorio interactivo: Semilog: un mismo conjunto de datos en escala lineal y en escala semilogarítmica, donde lo exponencial se vuelve recta**
>
> Elige un tipo de datos (exponencial creciente, exponencial decreciente, cuadrática o recta) y el ruido. A la izquierda están los puntos en escala lineal y a la derecha los mismos en semilog (cada línea de la cuadrícula multiplica por 10). Activa «Ajustar» para trazar la recta de **mínimos cuadrados** (*least squares*) de $\log_{10}y$ contra $x$: la lectura da $C$ y $b$ del modelo $C\,b^x$ y qué tan bien calza ($R^2$).
>
> Cambia el tipo de datos y mira qué forma toman a la izquierda y a la derecha. Solo lo exponencial se vuelve recta a la derecha; la cuadrática y la recta se curvan.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-lab-2

### Práctica (en la terminal): Con Matplotlib: 2ˣ, eˣ y 10ˣ en escala semilogarítmica

Vas a graficar las tres exponenciales con escala lineal y con `semilogy`, y a medir la pendiente de cada recta. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno e instala lo que falta.

```
# Windows
mkdir $HOME\funciones
cd $HOME\funciones
python -m venv .venv
.venv\Scripts\activate
pip install numpy matplotlib

# macOS y Linux
mkdir -p ~/funciones
cd ~/funciones
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib
```

1. Guarda este programa como `semilog.py` dentro de `funciones`.

```
"""2^x, e^x y 10^x en escala lineal y semilogarítmica.

Uso: python semilog.py   (guarda semilog.png)
"""
import matplotlib
matplotlib.use("Agg")  # guarda un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 101)
bases = {"2^x": 2.0, "e^x": np.e, "10^x": 10.0}

fig, (izq, der) = plt.subplots(1, 2, figsize=(10, 4))
for nombre, b in bases.items():
    y = b**x
    izq.plot(x, y, label=nombre)
    der.semilogy(x, y, label=nombre)
    pendiente = np.polyfit(x, np.log10(y), 1)[0]
    print(f"{nombre}: pendiente en semilog = {pendiente:.5f}   log10(base) = {np.log10(b):.5f}")

izq.set_ylim(0, 1000)
izq.set_title("escala lineal (cortada en 1000)")
der.set_title("escala semilogarítmica")
for eje in (izq, der):
    eje.set_xlabel("x")
    eje.legend()
    eje.grid(True)
fig.tight_layout()
fig.savefig("semilog.png", dpi=120)
print("listo: semilog.png")
```

2. Córrelo y abre `semilog.png`:

```
# Windows
python semilog.py

# macOS y Linux
python3 semilog.py
```

En esta máquina, la salida fue:

```
2^x: pendiente en semilog = 0.30103   log10(base) = 0.30103
e^x: pendiente en semilog = 0.43429   log10(base) = 0.43429
10^x: pendiente en semilog = 1.00000   log10(base) = 1.00000
listo: semilog.png
```

**Qué observar:** en el panel lineal, $10^x$ se sale del cuadro casi enseguida y $2^x$ parece pegada al eje; en el semilog las tres son rectas, cada una con su pendiente, y la pendiente impresa coincide con $\log_{10}b$: $0{,}301$ para $2^x$, $0{,}434$ para $e^x$ y $1$ para $10^x$ (proposición [Proposición 8.13](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-semilog)). Una base mayor se ve como una recta más inclinada.

## Modelos: poblaciones, radiactividad, decibeles y pH

Con la exponencial y su inversa se resuelven preguntas de las dos direcciones: «¿cuánto habrá dentro de $t$?» (evaluar $b^x$) y «¿cuándo se llegará a tal cantidad?» (usar el logaritmo). El modelo común es $N(t)=N_0\,b^{t/T}$, donde $N_0$ es la cantidad inicial y $T$ el tiempo que tarda en multiplicarse por $b$. Con $b=2$ es el **tiempo de duplicación** (*doubling time*); con $b=1/2$, la **vida media** (*half-life*).

**Ejemplo 8.15** (una población que se duplica). Un cultivo de bacterias se duplica cada 20 minutos. En 3 horas hay $9$ duplicaciones: $2^9=512$ veces más. ¿Cuándo llega a $1000$ veces la población inicial? $2^{t/20}=1000$ da $t=20\log_21000=20\cdot\dfrac{\ln1000}{\ln2}\approx199$ minutos, unas $3{,}3$ horas.

**Ejemplo 8.16** (carbono 14). El carbono 14 tiene vida media $T=5730$ años. Tras $10\,000$ años queda la fracción $\bigl(\tfrac12\bigr)^{10000/5730}\approx0{,}30$: cerca del 30 %. Para que quede solo el 10 %: $\bigl(\tfrac12\bigr)^{t/5730}=0{,}1$ da $t=5730\log_210\approx19\,000$ años. Así se fechan restos orgánicos antiguos.

*Diagrama: **La vida media.** Cada intervalo de longitud $T$ reduce la cantidad a la mitad: $N_0$, $N_0/2$, $N_0/4$, $N_0/8$… A la derecha, los tiempos del carbono 14.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-diagrama-9))

**Decibelios** (*decibels*, dB). El nivel de un sonido es $L=10\log_{10}(I/I_0)$ dB, con $I_0$ la intensidad mínima audible. Duplicar la intensidad suma $10\log_{10}2\approx3$ dB, y multiplicarla por 10 suma 10 dB: por eso una conversación (unos 60 dB) tiene un millón de veces la intensidad del umbral. **pH.** Es $\mathrm{pH}=-\log_{10}[\mathrm{H^+}]$, con la concentración en mol/L: bajar una unidad de pH multiplica por 10 la concentración de iones de hidrógeno, y de pH 6 a pH 3 es mil veces más. Con 100 altavoces idénticos, la intensidad se multiplica por $100$, y el nivel sube $20$ dB, no $100$: la escala logarítmica comprime. En ambos casos, escribir la escala con un logaritmo hace comparables cosas que difieren en millones de veces.

El mismo modelo se escribe con $e$: como $b^{t/T}=e^{(\ln b/T)\,t}$, resulta $N(t)=N_0\,e^{kt}$ con $k=\ln2/T$ para duplicar y $k=-\ln2/T$ para decaer. En el carbono 14, $k=-\ln2/5730\approx-1{,}21\cdot10^{-4}$ por año: la **constante de decaimiento** (*decay constant*). Las dos formas son la misma función; $e^{kt}$ es la que usan las ecuaciones diferenciales de otros cursos.

**Ejemplo 8.17** (un café que se enfría). La **ley de enfriamiento de Newton** (*Newton's law of cooling*) dice que la **diferencia** entre la temperatura del café y la del cuarto decae de forma exponencial. Un café a $90\,°$C en un cuarto a $20\,°$C tiene diferencia $70$; si esa diferencia se reduce a la mitad cada 10 minutos, $D(t)=70\cdot2^{-t/10}$. A los 30 minutos, $D=70/8=8{,}75$ y el café está a unos $28{,}75\,°$C. Para llegar a $30\,°$C (diferencia $10$): $2^{t/10}=7$ da $t=10\log_27\approx28$ minutos. El modelo es exponencial, pero **de la diferencia**, no de la temperatura.

**La regla del 70** (*rule of 70*). Si algo crece un $r\,\%$ por paso, ¿cuántos pasos tarda en duplicarse? $T=\dfrac{\ln2}{\ln(1+r/100)}\approx\dfrac{70}{r}$, porque $\ln2\approx0{,}69$ y $\ln(1+u)\approx u$ para $u$ pequeño. Con $r=7$: $T\approx10$ pasos (el valor exacto es $10{,}24$). Sirve para estimar de cabeza, y vale tanto para una población como para una cuenta.

La advertencia que acompaña a todo modelo: ninguna exponencial dura para siempre. Una población se topa con el alimento y el espacio, y la exponencial solo describe bien el tramo inicial; el resto de la historia necesita otras funciones. Los datos son los que dicen cuándo el modelo deja de servir: en un gráfico semilog, el tramo recto es exponencial y donde se curva, ya no.

> **Laboratorio interactivo: Vida media con dados: simula 1000 átomos con semilla, cada uno con probabilidad de decaer por paso, repite y compara el conteo con N₀·(1/2)^(t/T)**
>
> Cada átomo, en cada paso, decae con probabilidad $p$. La simulación usa un generador pseudoaleatorio con semilla escrito en el propio laboratorio, así que la misma semilla da siempre la misma historia. La curva azul es $N_0(1/2)^{t/T}$ con $T=\ln2/(-\ln(1-p))$, y los puntos rosas son el conteo simulado. «Repetir» añade otra corrida con la semilla siguiente; con más átomos, las corridas se pegan más a la curva. La casilla de semilog dibuja el eje $y$ en escala logarítmica.
>
> Arrastra la línea naranja para mover t. Cada pulsación de «Repetir» agrega otra corrida con la semilla siguiente: con pocos átomos las corridas se dispersan; con muchos se pegan a la curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#08-lab-6

## Ejercicios

**Ejercicio 8.1** ★☆☆. Calcula sin calculadora: $8^{2/3}$, $16^{-3/4}$ y $2^{1/2}\cdot2^{3/2}$.

**Pista.** Primero la raíz, después el exponente entero. Para el producto, suma exponentes.

**Solución.** $8^{2/3}=(\sqrt[3]{8})^2=4$. $16^{-3/4}=1/(\sqrt[4]{16})^3=1/8$. $2^{1/2}\cdot2^{3/2}=2^2=4$.

**Ejercicio 8.2** ★☆☆. Halla $\log_232$, $\log_3\tfrac19$, $\log_{10}0{,}01$ y $\ln e^5$.

**Pista.** Pregunta en cada caso a qué exponente hay que elevar la base.

**Solución.** $5$, $-2$, $-2$ y $5$.

**Ejercicio 8.3** ★☆☆. Si $\log_{10}2\approx0{,}30$ y $\log_{10}3\approx0{,}48$, calcula $\log_{10}6$, $\log_{10}1{,}5$, $\log_{10}8$ y $\log_{10}18$.

**Pista.** Descompón cada número en factores 2 y 3 y usa la [Teorema 8.10](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-log-prop).

**Solución.** $\log_{10}6=0{,}30+0{,}48=0{,}78$. $\log_{10}1{,}5=\log_{10}3-\log_{10}2=0{,}18$. $\log_{10}8=3\cdot0{,}30=0{,}90$. $\log_{10}18=0{,}30+2\cdot0{,}48=1{,}26$.

**Ejercicio 8.4** ★★☆. Resuelve $3^{2x-1}=7$ y da el resultado aproximado.

**Pista.** Toma $\ln$ de los dos lados y despeja $2x-1$.

**Solución.** $(2x-1)\ln3=\ln7$, así que $x=\dfrac12\Bigl(1+\dfrac{\ln7}{\ln3}\Bigr)\approx\dfrac{1+1{,}7712}2\approx1{,}386$.

**Ejercicio 8.5** ★★☆. Resuelve $\log_2x+\log_2(x-2)=3$ y revisa cada solución en la ecuación original.

**Pista.** Junta los logaritmos en uno y obtén una cuadrática; después mira el dominio.

**Solución.** $\log_2\bigl(x(x-2)\bigr)=3$ da $x^2-2x=8$, es decir $x=4$ o $x=-2$. Pero la ecuación original exige $x>2$, y $-2$ no la cumple: la única solución es $x=4$ ($\log_24+\log_22=2+1=3$).

**Ejercicio 8.6** ★★☆. Halla el dominio y el rango de $f(x)=\ln(x-3)+2$, su inversa, y el dominio y el rango de la inversa.

**Pista.** Despeja $x$ de $y=\ln(x-3)+2$ y recuerda que el dominio de la inversa es el rango de $f$.

**Solución.** $\operatorname{dom}f=(3,\infty)$ y su rango es $\mathbb{R}$. De $y-2=\ln(x-3)$ sale $x=3+e^{y-2}$, así que $f^{-1}(x)=3+e^{x-2}$, con dominio $\mathbb{R}$ y rango $(3,\infty)$.

**Ejercicio 8.7** ★★☆. Un cultivo pasa de $500$ a $4000$ bacterias en 6 horas, con crecimiento exponencial. Halla el tiempo de duplicación y cuándo llegará a $10^6$.

**Pista.** $4000/500=8=2^3$: ¿cuántas duplicaciones hubo?

**Solución.** Hubo 3 duplicaciones en 6 h, así que $T=2$ h y $N(t)=500\cdot2^{t/2}$. $500\cdot2^{t/2}=10^6$ da $2^{t/2}=2000$ y $t=2\log_22000=2\ln2000/\ln2\approx21{,}9$ horas.

**Ejercicio 8.8** ★★★. Demuestra que $\log_ba\cdot\log_ab=1$ y que $\log_{b^k}x=\dfrac1k\log_bx$ para $k\ne0$.

**Pista.** Usa el [Teorema 8.11](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-cambio-base) con una base común, por ejemplo $\ln$, y $\ln(b^k)=k\ln b$.

**Solución.** $\log_ba\cdot\log_ab=\dfrac{\ln a}{\ln b}\cdot\dfrac{\ln b}{\ln a}=1$. Y $\log_{b^k}x=\dfrac{\ln x}{\ln(b^k)}=\dfrac{\ln x}{k\ln b}=\dfrac1k\log_bx$.

**Ejercicio 8.9** ★★☆. Un sonido sube de 50 dB a 80 dB. ¿Cuántas veces aumenta su intensidad? Y si el pH de una solución baja de 7 a 4,5, ¿cuántas veces aumenta la concentración de iones de hidrógeno?

**Pista.** Una diferencia $\Delta$ en dB es $10\log_{10}$ de la razón de intensidades; una diferencia de pH es $-\log_{10}$ de la razón de concentraciones.

**Solución.** $80-50=30=10\log_{10}(I_2/I_1)$ da $I_2/I_1=10^3=1000$. Para el pH, $-\log_{10}(c_2/c_1)=4{,}5-7=-2{,}5$, así que $c_2/c_1=10^{2{,}5}\approx316$ veces.

## Con la IA

### Prompt para la IA: Revisar mi despeje

```
Voy a resolver ecuaciones con exponentes y logaritmos y te mostraré mis pasos. No me des la respuesta: busca dónde apliqué mal una propiedad (por ejemplo, $\log(x+y)$) o dónde olvidé revisar el dominio, y dime qué ecuación original no cumple una solución falsa. Empieza con $\log_3x+\log_3(x-8)=2$.
```

### Prompt para la IA: Escalas en la vida real

```
Dame tres magnitudes que se miden en escala logarítmica fuera de este capítulo. Para cada una, pídeme que calcule cuántas veces es más grande una medida que otra con una diferencia dada en la escala, y corrige mis cuentas paso a paso.
```

## La idea clave

El logaritmo convierte productos en sumas y curvas exponenciales en rectas. La exponencial $b^x$ multiplica por $b$ en cada paso; su inversa, $\log_bx$, cuenta cuántos pasos hicieron falta. Con el supremo se define $b^x$ para cualquier real, con $e$ toda exponencial es $e^{kx}$, y el cambio de base muestra que todos los logaritmos son el mismo estirado en vertical. Una escala logarítmica da a razones iguales la misma distancia, y en un gráfico semilog los datos exponenciales caen sobre una recta.

## Pruébate

### Pruébate

- **¿Por qué $2^{\sqrt2}$ tiene sentido?**
  Respuesta: Porque es el supremo de las potencias $2^r$ con $r$ racional, $r\le\sqrt2$, y esos valores encierran un solo número.
- **¿Cuál es el dominio y el rango de $\log_bx$?**
  Respuesta: Dominio $(0,\infty)$ y rango $\mathbb{R}$.
- **¿Es cierto que $\ln(x^2)=2\ln x$ para todo $x$?**
  Respuesta: No: vale $2\ln\lvert x\rvert$, y $\ln x$ no existe para $x\le0$.
- **¿Cuánto vale $\log_28+\log_24$?**
  Respuesta: $3+2=5=\log_232$.
- **¿Cómo se ve una función $C\,b^x$ en un gráfico semilog?**
  Respuesta: Como una recta de pendiente $\log_{10}b$.
- **Si un sonido sube 20 dB, ¿cuántas veces aumenta su intensidad?**
  Respuesta: $100$ veces: cada 10 dB multiplican por 10.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula una computadora $2^x$ y $\ln x$ si solo sabe sumar y multiplicar?
   Pista: busca «CORDIC algorithm» y «how are exp and log computed».
2. ¿Para qué existen `math.log1p` y `math.expm1` en Python?
   Pista: busca «log1p expm1 numerical precision».
3. ¿Por qué el decibelio usa $10\log_{10}$ para la potencia y $20\log_{10}$ para la amplitud?
   Pista: busca «decibel power versus amplitude 20 log».
4. ¿Qué dice la ley de Benford y qué tiene que ver con los logaritmos?
   Pista: busca «Benford's law logarithmic distribution first digit».
5. ¿Cómo inventó John Napier los logaritmos y por qué las tablas dominaron el cálculo durante siglos?
   Pista: busca «Napier logarithms 1614 history».

## Para saber más

### Para saber más

- [Exponential functions](https://tutorial.math.lamar.edu/Classes/Alg/ExpFunctions.aspx) · definición, propiedades y gráficas de b^x y e^x, en inglés
- [Logarithm functions](https://tutorial.math.lamar.edu/Classes/Alg/LogFunctions.aspx) · gráfica, propiedades y ecuaciones, en inglés
- [E (mathematical constant)](https://en.wikipedia.org/wiki/E_(mathematical_constant)) · historia, definiciones y propiedades de e, en inglés
- [Logarithmic scale](https://en.wikipedia.org/wiki/Logarithmic_scale) · usos de las escalas logarítmicas en ciencia, en inglés
- [Slide rule](https://en.wikipedia.org/wiki/Slide_rule) · cómo funcionaba la regla de cálculo, en inglés
- [matplotlib.pyplot.semilogy](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.semilogy.html) · la función de la práctica, en inglés
