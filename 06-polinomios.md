---
titulo: "Funciones polinómicas"
curso: "Funciones"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-funciones/06-polinomios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones polinómicas

*Una caja se arma recortando cuadrados de las esquinas de una hoja, y su volumen crece, llega a un máximo y vuelve a cero según el tamaño del corte. Esa curva es un polinomio, la familia de funciones más dócil que existe: se suma, se resta, se multiplica y se evalúa con las cuatro operaciones. Este capítulo enseña a leerla por dentro, con sus raíces y su multiplicidad, y a dibujarla sin calcular casi ningún punto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/06-polinomios.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Grado y coeficientes

Se tiene una hoja cuadrada de 12 cm de lado. Se recorta un cuadrado de lado $x$ en cada esquina y se doblan los lados: sale una caja de base $(12-2x)\times(12-2x)$ y altura $x$. Su volumen es

$$
V(x)=x\,(12-2x)^2=4x^3-48x^2+144x .\tag{6.1}
$$

Es una suma de potencias de $x$ con números fijos delante. Si $x=0$ no hay caja, y si $x=6$ la base desaparece: el volumen es cero en los dos extremos y tiene un máximo en el medio. Las funciones construidas así se llaman polinomios.

**Definición 6.1** (función polinómica). Una **función polinómica** o **polinomio** (*polynomial*) es una función $p\colon\mathbb{R}\to\mathbb{R}$ de la forma

$$
p(x)=a_nx^n+a_{n-1}x^{n-1}+\cdots+a_1x+a_0,
$$

con $n\in\mathbb{N}$ y coeficientes reales $a_0,\dots,a_n$. Si $a_n\ne0$, el número $n$ es el **grado** (*degree*), $a_n$ es el **coeficiente principal** (*leading coefficient*) y $a_0$ es el **término independiente**. El polinomio cero no tiene grado.

Su dominio es todo $\mathbb{R}$: solo usa sumas y productos. Ejemplo: $V(x)$ tiene grado 3, coeficiente principal $4$ y término independiente $0$. Contraejemplos: $\sqrt{x}$ y $x^{1/3}$ (el exponente no es un natural), $1/x=x^{-1}$ (exponente negativo) y $2^x$ (la $x$ está en el exponente). Las potencias $x^n$ con $n$ natural del [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html) son los ladrillos; un polinomio es una combinación de ellos.

Los grados bajos tienen nombre: constante (0), lineal (1), cuadrática (2), cúbica (3), cuártica (4). Los capítulos anteriores ya usaron los de grado 1 y 2; este estudia el caso general.

*Diagrama: **Un polinomio de cada grado, del 0 al 4.** Cinco tableros con la misma ventana de lectura: la recta horizontal $p(x)=3$, la recta inclinada $2x-1$, la parábola $x^2-2$, la cúbica $x^3-3x$ y la cuártica $(x^2-1)(x^2-4)$ con forma de W. Los puntos verdes son las raíces. Debajo de cada una, cuántas raíces y cuántos giros puede tener como máximo: $n$ raíces y $n-1$ giros.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-1))

**Proposición 6.2** (grado de una suma y de un producto). Si $p$ y $q$ son polinomios no nulos, $\operatorname{gr}(pq)=\operatorname{gr}p+\operatorname{gr}q$, y $\operatorname{gr}(p+q)\le\max\{\operatorname{gr}p,\operatorname{gr}q\}$.

**Demostración · [Proposición 6.2](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-grado).** Si $p$ tiene grado $n$ y coeficiente principal $a_n$, y $q$ tiene grado $m$ y coeficiente principal $b_m$, el término de mayor grado de $pq$ sale de multiplicar los dos términos principales: $a_nb_mx^{n+m}$, y $a_nb_m\ne0$ porque en $\mathbb{R}$ un producto de números no nulos no es nulo. En la suma, ningún término supera el grado máximo; el grado puede bajar si los términos principales se cancelan, como en $(x^3+x)+(-x^3+2)=x+2$. $\blacksquare$

∎

Esa cancelación es la que hay que vigilar: $(2x-1)^3(x^2+3)-8x^5$ parece de grado 5 y es de grado 4, porque los términos de $x^5$ se restan entre sí.

Cada coeficiente tiene un trabajo visible en la gráfica. Con $p(x)=ax^3+bx^2+cx+d$: $d=p(0)$ es la altura donde la curva corta el eje vertical; $c$ es la pendiente de la recta que mejor la imita cerca del origen; $b$ la incurva (hacia arriba si $b>0$); y $a$ decide cómo se comporta lejos del origen. El laboratorio siguiente, *Coeficiente a coeficiente*, deja verlo moviendo uno a la vez.

> **Laboratorio interactivo: Coeficiente a coeficiente: mueve a, b, c y d en ax³ + bx² + cx + d y mira qué rasgo de la gráfica controla cada uno**
>
> Mueve los cuatro deslizadores. La gráfica punteada es la referencia (al principio, $x^3-3x+2$; puedes fijar otra con el botón). Las casillas dibujan la recta $y=cx+d$ y la parábola $y=bx^2+cx+d$, que imitan a $p$ cerca del origen. La lectura explica el trabajo de cada coeficiente y, con el **discriminante** (*discriminant*) de la cúbica, cuántas raíces reales hay.
>
> Mueve un deslizador a la vez y compara con la curva punteada de referencia. Con las dos casillas verás qué tan cerca del origen se parece p a una recta y a una parábola.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-lab-3

## Raíces y factores: el teorema del factor y del resto

Las raíces son los puntos donde la gráfica toca el eje horizontal, y resolver $p(x)=0$ es buscarlas.

**Definición 6.3** (raíz). Un número $a$ es una **raíz** o **cero** (*root*, *zero*) de $p$ si $p(a)=0$.

Si se sabe una raíz, el polinomio se parte en dos. Todo descansa en una identidad conocida: para cada $k\ge1$,

$$
x^k-a^k=(x-a)\left(x^{k-1}+ax^{k-2}+\cdots+a^{k-2}x+a^{k-1}\right).\tag{6.2}
$$

**Teorema 6.4** (teorema del resto). Para todo polinomio $p$ de grado $n\ge1$ y todo número $a$ existe un polinomio $q$ de grado $n-1$ tal que

$$
p(x)=(x-a)\,q(x)+p(a).
$$

Es decir, el resto de dividir $p$ entre $x-a$ es el valor $p(a)$.

La idea de la demostración: $p(x)-p(a)$ es una suma de diferencias $a_k(x^k-a^k)$, y cada una tiene a $x-a$ como factor.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-resto).** $p(x)-p(a)=\sum_{k=1}^{n}a_k\,(x^k-a^k)$, porque el término constante se cancela. Por la [(6.2)](https://aaramirez.github.io/mate-funciones/06-polinomios.html#eq:c06-diferencia), cada sumando es $(x-a)$ por un polinomio de grado $k-1$. Sacando $(x-a)$ como factor común queda $p(x)-p(a)=(x-a)\,q(x)$, y $q$ tiene grado $n-1$ con coeficiente principal $a_n$. $\blacksquare$

∎

*Diagrama: **Dos caminos al mismo número.** Con $p(x)=x^3-2x^2-5x+6$ y $a=2$: por arriba se divide entre $x-2$ y se obtiene cociente $x^2-5$ y resto $-4$; por abajo se evalúa $p(2)=8-8-10+6=-4$. Los dos caminos llegan al mismo resultado. Al pie, la igualdad $p(x)=(x-2)(x^2-5)+(-4)$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-2))

**Teorema 6.5** (teorema del factor). $a$ es raíz de $p$ si y solo si $x-a$ es un factor de $p$, es decir, si $p(x)=(x-a)q(x)$ para algún polinomio $q$.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-factor).** Por el [Teorema 6.4](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-resto), $p(x)=(x-a)q(x)+p(a)$. Si $p(a)=0$, queda $p(x)=(x-a)q(x)$. Recíprocamente, si $p(x)=(x-a)q(x)$, al evaluar en $a$ se obtiene $p(a)=0\cdot q(a)=0$. $\blacksquare$

∎

Ejemplo de uso del teorema del resto: el resto de dividir $x^{100}-1$ entre $x-1$ es $1^{100}-1=0$, sin dividir nada; por eso $x-1$ es factor de $x^{n}-1$ para todo $n$. Otro: para que $x+2$ divida a $x^3+kx^2-x+6$ hace falta $p(-2)=-8+4k+2+6=4k=0$, es decir, $k=0$.

**Corolario 6.6** (un polinomio de grado n tiene a lo sumo n raíces). Un polinomio no nulo de grado $n$ tiene como máximo $n$ raíces reales distintas.

**Demostración · [Corolario 6.6](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cota).** Por inducción en $n$. Un polinomio de grado 0 es una constante no nula y no tiene raíces. Si $p$ tiene grado $n\ge1$ y no tiene raíces, ya está. Si tiene una, $a$, el [Teorema 6.5](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-factor) da $p(x)=(x-a)q(x)$ con $q$ de grado $n-1$. Otra raíz $b\ne a$ de $p$ cumple $(b-a)q(b)=0$ con $b-a\ne0$, así que $q(b)=0$: las demás raíces son raíces de $q$, que por hipótesis son a lo sumo $n-1$. En total, a lo sumo $n$. $\blacksquare$

∎

Una consecuencia útil: si dos polinomios de grado a lo sumo $n$ valen lo mismo en $n+1$ puntos, su diferencia tiene $n+1$ raíces y por eso es el polinomio cero; son iguales coeficiente a coeficiente. Un polinomio queda determinado por su gráfica, y por eso se puede hablar de «sus» coeficientes. Dos puntos fijan una recta; tres, una parábola.

## División de polinomios y la regla de Ruffini

Dividir $17$ entre $5$ da cociente $3$ y resto $2$, con $17=5\cdot3+2$ y el resto menor que el divisor. Los polinomios se dividen igual, con «menor» medido por el grado. Esa división es la herramienta con la que el [capítulo 7](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html) estudiará qué hace una función racional lejos del origen.

**Teorema 6.7** (algoritmo de la división). Si $p$ y $d$ son polinomios con $d\ne0$, existen polinomios únicos $q$ (**cociente**, *quotient*) y $r$ (**resto**, *remainder*) con

$$
p(x)=d(x)\,q(x)+r(x),
$$

donde $r=0$ o $\operatorname{gr}r<\operatorname{gr}d$.

La idea de la demostración: se va quitando el término principal de $p$ con un múltiplo de $d$, hasta que el grado ya no alcanza.

**Demostración · [Teorema 6.7](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-division).** *Existencia*, por inducción en $\operatorname{gr}p$. Si $p=0$ o $\operatorname{gr}p<\operatorname{gr}d$, sirven $q=0$ y $r=p$. Si no, sean $a_nx^n$ y $b_mx^m$ los términos principales de $p$ y $d$, con $n\ge m$. El polinomio $p_1=p-\frac{a_n}{b_m}x^{n-m}d$ tiene el término $x^n$ cancelado, así que es cero o de grado menor que $n$. Por hipótesis $p_1=dq_1+r$ con $r$ como se pide, y entonces $p=d\left(q_1+\frac{a_n}{b_m}x^{n-m}\right)+r$.

*Unicidad.* Si $dq+r=dq'+r'$, entonces $d\,(q-q')=r'-r$. Si $q\ne q'$, el lado izquierdo tiene grado al menos $\operatorname{gr}d$ por la [Proposición 6.2](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-grado), y el derecho, menor que $\operatorname{gr}d$: imposible. Luego $q=q'$ y por tanto $r=r'$. $\blacksquare$

∎

La demostración es el algoritmo de la **división larga** (*long division*). Se divide $2x^3-3x^2+4x-5$ entre $x^2-x+2$: se divide el término principal $2x^3$ entre $x^2$ y sale $2x$; se resta $2x\,(x^2-x+2)$ y queda $-x^2+0x-5$; se divide $-x^2$ entre $x^2$ y sale $-1$; se resta $-1\cdot(x^2-x+2)$ y queda $-x-3$, de grado 1, menor que el del divisor. Se para.

*Diagrama: **La división larga, en dos vueltas.** Los términos de $2x^3-3x^2+4x-5$ van alineados por potencia. Primera vuelta: $2x^3\div x^2=2x$, que va al cociente; se resta $2x\,(x^2-x+2)$ y queda $-x^2+0x-5$. Segunda vuelta: $-x^2\div x^2=-1$; se resta $-1\cdot(x^2-x+2)$ y queda $-x-3$. A la derecha, los cuatro pasos nombrados; al pie, la comprobación: divisor por cociente más resto devuelve el dividendo.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-3))

Cuando el divisor es $x-a$, todo se simplifica: cada paso del cociente es un número, y no hace falta escribir las $x$. Es la **regla de Ruffini** (*synthetic division*), de Paolo Ruffini, hacia 1804. Se escriben los coeficientes de $p$ y a su izquierda el número $a$; se baja el primer coeficiente; y cada número de abajo se multiplica por $a$, se escribe en la columna siguiente y se suma.

*Diagrama: **Ruffini para $x^3-2x^2-5x+6$ entre $x-3$.** Arriba los coeficientes $1,-2,-5,6$ y, a la izquierda, $a=3$. Se baja el $1$; $1\cdot3=3$ se suma a $-2$ y da $1$; $1\cdot3=3$ se suma a $-5$ y da $-2$; $-2\cdot3=-6$ se suma a $6$ y da $0$. La fila de abajo, $1,1,-2$, son los coeficientes del cociente $x^2+x-2$, y el último número, $0$, es el resto.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-4))

¿Por qué funciona? Porque es la división larga con divisor $x-a$: cada coeficiente del cociente es el coeficiente de $p$ más $a$ por el coeficiente anterior del cociente. Y como el último número es el resto, es $p(a)$: Ruffini evalúa el polinomio con una multiplicación y una suma por coeficiente, sin calcular ninguna potencia. En el ejemplo anterior da $0$: $3$ es raíz y $x-3$ es factor, y el cociente $x^2+x-2=(x+2)(x-1)$ entrega las otras dos raíces. Para dividir entre $x+2$ se usa $a=-2$: el signo se invierte.

> **Laboratorio interactivo: Ruffini paso a paso: divide por x − a y mira que el resto es el valor del polinomio en a**
>
> Elige un polinomio de los botones o arma el tuyo con los deslizadores (hasta grado 4), y elige $a$ (en pasos de $0{,}5$, con fracciones exactas). El botón «Siguiente paso» llena la tabla de Ruffini casilla por casilla. En la gráfica, el punto naranja es $(a,p(a))$, que también se arrastra, y el segmento vertical mide el resto: la curva de $p(x)$ menos el resto pasa justo por $(a,0)$.
>
> Arrastra el punto naranja a lo largo de la curva (o mueve a): el segmento vertical mide el resto. Cambia los coeficientes con los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-lab-2

**Ejemplo 6.8** (un adelanto para las asíntotas). Para escribir $\dfrac{x^2+1}{x-1}$ de otra manera, Ruffini con $a=1$ sobre los coeficientes $1,0,1$ da $1,1,2$: cociente $x+1$ y resto $2$. Entonces

$$
\frac{x^2+1}{x-1}=x+1+\frac{2}{x-1}.
$$

Lejos del origen, la fracción $\frac{2}{x-1}$ se vuelve diminuta y la función se pega a la recta $y=x+1$. El capítulo 7 llama a esa recta asíntota oblicua.

Si el divisor no es **mónico** (*monic*: su coeficiente principal es $1$), como $2x-1$, se divide entre $x-\tfrac12$ y el cociente se divide entre $2$: de $p=(x-\tfrac12)q+r$ sale $p=(2x-1)\tfrac q2+r$. El resto no cambia.

## Raíces racionales y raíces complejas conjugadas

Una cúbica como $2x^3-3x^2-11x+6$ no tiene una fórmula cómoda que se pueda recordar. Pero si sus raíces son fracciones hay muy pocos candidatos, y se prueban uno por uno.

**Teorema 6.9** (raíces racionales). Sea $p(x)=a_nx^n+\cdots+a_0$ con coeficientes **enteros**, $a_n\ne0$ y $a_0\ne0$. Si una fracción irreducible $\tfrac uv$ es raíz de $p$, entonces $u$ divide a $a_0$ y $v$ divide a $a_n$.

La idea de la demostración: al sustituir y quitar denominadores, $u$ aparece como factor de todos los términos menos uno, y ese uno tiene que aguantar la divisibilidad.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-racionales).** Se sustituye $x=\tfrac uv$ y se multiplica por $v^n$:

$$
a_nu^n+a_{n-1}u^{n-1}v+\cdots+a_1uv^{n-1}+a_0v^n=0 .
$$

Todos los términos salvo el último tienen a $u$ como factor, así que $u$ divide a $a_0v^n$. Como $u$ y $v$ no tienen factores comunes, $u$ divide a $a_0$. Del mismo modo, todos los términos salvo el primero tienen a $v$, y $v$ divide a $a_n$. $\blacksquare$

∎

**Corolario 6.10** (polinomios mónicos). Si $a_n=1$ y los coeficientes son enteros, toda raíz racional es un entero que divide a $a_0$.

Con esto, $x^2-2$ no puede tener una raíz racional: los candidatos $\pm1$ y $\pm2$ dan $-1$ y $2$. Es otra forma de ver que $\sqrt2$ es irracional, como en el [capítulo 5 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/05-irracionales.html).

**Ejemplo 6.11** (todas las raíces de 2x³ − 3x² − 11x + 6). Los divisores de $a_0=6$ son $1,2,3,6$ y los de $a_n=2$, $1,2$. Los candidatos son $\pm1,\pm2,\pm3,\pm6,\pm\tfrac12,\pm\tfrac32$. Se evalúa en cada uno (con Ruffini o directamente) y solo tres dan cero: $3$, $-2$ y $\tfrac12$. Como el grado es 3, no puede haber más. Ruffini con $a=3$ sobre $2,-3,-11,6$ da $2,3,-2$ y resto $0$, de modo que $p(x)=(x-3)(2x^2+3x-2)=(x-3)(x+2)(2x-1)$.

*Diagrama: **Los doce candidatos y su veredicto.** Arriba, los divisores de $a_0=6$ (numeradores) y de $a_n=2$ (denominadores). Debajo, los doce candidatos en dos filas, positivos y negativos, cada uno con el valor de $p$ en él. Solo $3$, $-2$ y $\tfrac12$ dan cero y están pintados de verde.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-5))

El teorema no dice que haya raíces racionales: $x^3-2$ tiene los candidatos $\pm1,\pm2$ y ninguno funciona, y sin embargo tiene una raíz real, $\sqrt[3]{2}$. Para las demás hay que dibujar y acercarse, como en el [capítulo 11](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html).

Falta un caso: $x^2+1$ no tiene raíces reales, y $x^2-2x+5$ tampoco. Los números complejos del [capítulo 10 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/10-complejos.html) las tienen: $x^2-2x+5=0$ da $x=1\pm2i$. Y el **teorema fundamental del álgebra** (*fundamental theorem of algebra*), del [capítulo 11 de ese curso](https://aaramirez.github.io/mate-numeros/11-forma-polar.html), dice que todo polinomio no constante tiene al menos una raíz compleja; con el teorema del factor, un polinomio de grado $n$ tiene exactamente $n$ raíces complejas contando multiplicidades. Aquí no se demuestra. Lo que sí se ve con las manos es cómo se reparten.

**Proposición 6.12** (raíces complejas conjugadas). Si $p$ tiene coeficientes **reales** y $z\in\mathbb{C}$ es raíz de $p$, entonces el conjugado $\bar z$ también lo es.

**Demostración · [Proposición 6.12](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-conjugadas).** El conjugado respeta sumas y productos: $\overline{u+v}=\bar u+\bar v$ y $\overline{uv}=\bar u\,\bar v$. Como los $a_k$ son reales, $\overline{a_k}=a_k$, y entonces $\overline{p(z)}=\sum\overline{a_kz^k}=\sum a_k\bar z^k=p(\bar z)$. Si $p(z)=0$, $p(\bar z)=\overline{p(z)}=\bar 0=0$. $\blacksquare$

∎

Las raíces no reales vienen en pares $a+bi$ y $a-bi$, simétricos respecto del eje real. Los dos factores se juntan en uno real: $(x-z)(x-\bar z)=x^2-2a\,x+(a^2+b^2)$. Dos consecuencias. Primera: **un polinomio real de grado impar tiene al menos una raíz real**, porque las raíces no reales se emparejan y el total es impar; por eso toda cúbica cruza el eje. Segunda: todo polinomio real se factoriza en factores lineales y cuadráticos sin raíces reales.

*Diagrama: **La parábola $x^2-2x+k$ con tres valores de $k$.** Tres columnas, de arriba abajo la parábola y el plano complejo con las raíces. Con $k=5$ el vértice queda por encima del eje y las raíces son $1+2i$ y $1-2i$, simétricas respecto del eje real. Con $k=1$ el vértice toca el eje y hay una raíz doble en $1$. Con $k=-3$ la parábola corta el eje y las raíces son reales: $-1$ y $3$. El punto naranja marca el vértice.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-6))

> **Laboratorio interactivo: Raíces que se vuelven complejas: baja una parábola hasta que deja de tocar el eje y mira aparecer el par a ± bi en el plano complejo**
>
> Con la parábola que abre hacia abajo ($a=-1$), baja el vértice con el deslizador, arrástralo con el dedo o pulsa «Bajar la parábola» para verlo caer solo. Mientras el vértice está sobre el eje, la parábola lo corta y las dos raíces son puntos verdes del eje real que se acercan; cuando el vértice toca el eje, se juntan en una raíz doble; y apenas el vértice pasa por debajo, la parábola deja de tocar el eje y las raíces salen de él, hacia arriba y hacia abajo en el plano complejo, siempre como pareja conjugada. Con $a>0$ ocurre lo contrario al subir el vértice. La lectura comprueba que $p(z)=0$ para el $z$ complejo.
>
> Arrastra el vértice (punto naranja) en la gráfica de arriba, o usa los deslizadores. Abajo está el mismo polinomio visto en el plano complejo.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-lab-4

## Multiplicidad: la gráfica cruza o rebota

Si $p(x)=(x-1)^2(x+2)$, el número $1$ es raíz «dos veces»: el factor $x-1$ aparece repetido. ¿Se nota en la gráfica?

**Definición 6.13** (multiplicidad). El número $a$ es una raíz de **multiplicidad** (*multiplicity*) $m\ge1$ de $p$ si $p(x)=(x-a)^m\,q(x)$ con $q(a)\ne0$. Si $m=1$ se dice raíz simple; si $m=2$, doble.

Ejemplo: en $x^3-3x+2=(x-1)^2(x+2)$, la raíz $1$ tiene multiplicidad 2 y la raíz $-2$, multiplicidad 1. Contraejemplo: $x^3-x=x(x-1)(x+1)$ no tiene raíces dobles. Para hallar la multiplicidad se divide con Ruffini por $x-a$ una y otra vez, hasta que el resto deje de ser cero. Contando multiplicidades, un polinomio de grado $n$ tiene exactamente $n$ raíces complejas; es lo que dice el teorema fundamental del álgebra.

La gráfica lo delata. Cerca de $a$, el factor $q(x)$ casi no cambia y conserva su signo, de modo que $p(x)$ se parece a $q(a)\,(x-a)^m$: una recta si $m=1$, una parábola si $m=2$, una cúbica aplanada si $m=3$. Las potencias impares cambian de signo al pasar por cero y las pares, no.

**Proposición 6.14** (cruza o rebota). Sea $a$ una raíz de multiplicidad $m$ de $p$. Si $m$ es impar, $p$ cambia de signo en $a$ (la gráfica cruza el eje); si $m$ es par, $p$ conserva su signo (la gráfica toca el eje y rebota).

**Demostración · [Proposición 6.14](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cruza).** Se escribe $p(x)=(x-a)^m q(x)$ con $q(a)\ne0$. Como $q$ tiene finitas raíces, hay un intervalo $(a-\delta,a+\delta)$ donde $q$ no se anula, y como un polinomio no cambia de signo sin pasar por cero (el teorema del valor intermedio, que se usa aquí sin demostrar y que es de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html)), $q$ tiene un solo signo en ese intervalo. El factor $(x-a)^m$ cambia de signo al pasar por $a$ si $m$ es impar y no cambia si es par. $\blacksquare$

∎

*Diagrama: **La misma raíz con tres multiplicidades.** Tres gráficas con una raíz marcada en $x=1$. Con multiplicidad 1, $(x+1{,}5)(x-1)(x-2{,}5)$: la curva cruza el eje y por ahí se ve como una recta. Con multiplicidad 2, $(x+1{,}5)(x-1)^2$: toca el eje y rebota, como una parábola. Con multiplicidad 3, $(x+1{,}5)(x-1)^3$: cruza, pero aplanándose, como una cúbica. Debajo la regla: impar cruza, par rebota.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-7))

> **Laboratorio interactivo: Arma el polinomio: arrastra sus raíces sobre el eje y su multiplicidad, y mira la gráfica cruzar o rebotar**
>
> Hay tres raíces. Arrastra cada punto naranja sobre el eje y elige su multiplicidad (0, 1, 2 o 3) en el menú. Si dos raíces coinciden, sus multiplicidades se suman. La lectura escribe el polinomio factorizado y desarrollado, su grado, y dice en cada raíz si la gráfica cruza o rebota. También se elige el coeficiente principal.
>
> Arrastra los puntos naranja sobre el eje, o usa los deslizadores. Pon dos raíces en el mismo lugar y sus multiplicidades se suman.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-lab-1

La caja del comienzo lo muestra en una situación física. Como $V(x)=4x(x-6)^2$, la raíz $x=0$ es simple y la raíz $x=6$ es doble: el volumen vale cero en $6$ y no cambia de signo, de modo que la curva solo roza el eje. En el modelo real solo importa $0<x<6$, y el máximo está en el medio, en $x=2$, con $128\ \mathrm{cm}^3$.

## Comportamiento en los extremos y la tabla de signos

Si se aleja la vista, las curvas de los polinomios se parecen entre sí: lo que manda es el término de mayor grado. Para $p(x)=x^4-3x^3+5x-7$ y $x=1000$, el término $x^4$ vale $10^{12}$ y el resto del polinomio resta unos tres mil millones: el cociente $p(x)/x^4$ ya es $0{,}997$.

**Proposición 6.15** (los extremos mandan). Sea $p(x)=a_nx^n+\cdots+a_0$ con $a_n\ne0$. Existe un número $R$ tal que, para $|x|>R$, se cumple

$$
\tfrac12\,|a_nx^n|\le|p(x)|\le\tfrac32\,|a_nx^n|
$$

y $p(x)$ tiene el mismo signo que $a_nx^n$.

La idea de la demostración: se saca $a_nx^n$ como factor común y lo que queda es $1$ más una suma de términos con $x$ en el denominador, que se hacen pequeños.

**Demostración · [Proposición 6.15](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-extremos).** Sea $M$ el mayor de los números $|a_k/a_n|$ con $k<n$. Para $|x|\ge1$, $p(x)=a_nx^n\,(1+s(x))$ con $s(x)=\frac{a_{n-1}}{a_n}\frac1x+\cdots+\frac{a_0}{a_n}\frac1{x^n}$, y

$$
|s(x)|\le M\left(\frac1{|x|}+\cdots+\frac1{|x|^n}\right)\le\frac{nM}{|x|}.
$$

Con $R=\max\{1,2nM\}$, para $|x|>R$ queda $|s(x)|<\tfrac12$, así que $1+s(x)$ está entre $\tfrac12$ y $\tfrac32$ y es positivo. $\blacksquare$

∎

Del término $a_nx^n$ solo importan dos cosas: la paridad de $n$ y el signo de $a_n$. Con $n$ par, las dos colas apuntan al mismo lado; con $n$ impar, a lados opuestos. El signo de $a_n$ dice cuál es el lado de la derecha. Un polinomio de grado impar va de un infinito al otro y por eso cruza el eje, como ya se concluyó con las raíces conjugadas.

*Diagrama: **Las cuatro formas de los extremos.** Un cuadro de dos por dos. Columnas: coeficiente principal positivo (azul) o negativo (naranja). Filas: grado par o impar. Grado par con $a_n>0$: ambos extremos suben. Grado par con $a_n<0$: ambos bajan. Grado impar con $a_n>0$: baja a la izquierda y sube a la derecha. Grado impar con $a_n<0$: sube a la izquierda y baja a la derecha. Cada celda lleva un polinomio de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-8))

> **Laboratorio interactivo: Los extremos mandan: aleja la ventana y mira un polinomio de grado 4 parecerse cada vez más a su término principal**
>
> Elige un polinomio de grado 4 y ensancha la ventana con el deslizador. La curva continua es $p$ y la punteada es su término principal $a_4x^4$. Con la ventana angosta, el centro de $p$ (sus raíces y sus giros) no se parece en nada a $a_4x^4$; al ensancharla, las dos curvas se confunden. La lectura da, en los bordes, el cociente $p(x)/(a_4x^4)$, que tiende a 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-lab-5

Un polinomio de grado $n$ puede tener hasta $n-1$ giros, pero no más. Por qué lo prueba [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html), con la derivada. Entre los extremos y las raíces ya hay casi todo lo necesario para dibujar.

La herramienta final es la **tabla de signos** (*sign chart*). Entre dos raíces consecutivas, un polinomio no puede cambiar de signo, por el mismo teorema del valor intermedio de la sección anterior; así que basta saber su signo en un solo punto de cada intervalo, o mejor aún, el de cada factor. El procedimiento:

1. Hallar las raíces reales y su multiplicidad.
2. Marcarlas en la recta; quedan intervalos.
3. Poner el signo de cada factor en cada intervalo y multiplicarlos. O, más rápido: tomar el signo de la cola derecha (el de $a_n$) y retroceder, cambiando el signo al pasar cada raíz de multiplicidad **impar** y no cambiándolo al pasar una de multiplicidad par.

**Ejemplo 6.16** (la tabla de (x + 2)(x − 1)²(x − 3)). Las raíces son $-2$, $1$ (doble) y $3$. El coeficiente principal es $1>0$ y el grado es 4, par, así que $p>0$ a la derecha de $3$. Al pasar por $3$ el signo cambia ($m=1$): $p<0$ en $(1,3)$. Al pasar por $1$ no cambia ($m=2$): $p<0$ también en $(-2,1)$. Al pasar por $-2$ cambia: $p>0$ a la izquierda de $-2$. Por tanto $p(x)\ge0$ exactamente en $(-\infty,-2]\cup\{1\}\cup[3,\infty)$: el punto aislado $x=1$ también cumple la desigualdad.

*Diagrama: **La tabla de signos junto a su gráfica.** Arriba, la gráfica de $p(x)=(x+2)(x-1)^2(x-3)$ con sus tres raíces y franjas azul (positivo) y naranja (negativo). Debajo, una fila por factor y la fila del producto, alineadas con la gráfica: $x+2$ cambia en $-2$, $(x-1)^2$ vale cero en $1$ y es positivo a ambos lados, $x-3$ cambia en $3$. El producto es $+,-,-,+$: en $1$ el signo no cambia y la gráfica rebota.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-diagrama-9))

> **Laboratorio interactivo: Tabla de signos: marca las raíces en la recta, predice el signo en cada intervalo y comprueba con la gráfica**
>
> Elige uno de los cuatro polinomios factorizados. Marca en la recta los enteros donde crees que $p$ vale cero (las raíces son enteros entre $-5$ y $5$), toca cada tramo para predecir su signo y pulsa «Comprobar». Aparece la gráfica con franjas de color y la lectura dice qué acertaste, qué raíz te faltó y en cuáles el signo no cambia.
>
> Paso 1: marca en la recta los números donde crees que p vale 0.
>
> Paso 2: toca cada tramo para predecir el signo de p en él (? → + → −).
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/06-polinomios.html#06-lab-6

Con las raíces, su multiplicidad, el comportamiento en los extremos y el término independiente $p(0)=a_0$, el dibujo ya sale: se sitúan los puntos, se traza una curva que cruza en las raíces impares, rebota en las pares y termina como pide $a_nx^n$.

### Práctica (en la terminal): Raíces, evaluación, factorización y división con NumPy y SymPy

Vas a calcular las raíces de un polinomio, evaluarlo, factorizarlo, dividirlo y ver los pares conjugados. Necesitas Python 3.10 o más reciente con NumPy y SymPy. Crea una carpeta y su entorno virtual (la misma que uses en este curso, si ya la tienes):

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

1. Guarda este programa como `polinomios.py`. NumPy guarda un polinomio como la lista de sus coeficientes, del término de mayor grado al de menor. `np.roots` da todas las raíces, reales y complejas; `np.polyval` evalúa (con la **regla de Horner** (*Horner's method*), que es Ruffini); y SymPy trabaja con exactitud: `factor` factoriza, `div` divide y `roots` cuenta multiplicidades.

```
"""Raíces, evaluación, factorización y división de polinomios con NumPy y SymPy.

Uso: python polinomios.py
"""
import numpy as np
from sympy import Poly, Symbol, div, factor, roots

x = Symbol("x")

# 1. NumPy: la lista de coeficientes, de mayor a menor grado
p = [2, -3, -11, 6]                       # 2x^3 - 3x^2 - 11x + 6
print("raíces:", np.roots(p))
print("p(3) =", np.polyval(p, 3), "  p(2) =", np.polyval(p, 2))

# 2. Raíces complejas: x^2 - 2x + 5 y x^3 - 1 (coeficientes reales)
print("x^2 - 2x + 5:", np.roots([1, -2, 5]))
print("x^3 - 1:", np.round(np.roots([1, 0, 0, -1]), 4))

# 3. SymPy factoriza y divide con exactitud
f = 2*x**3 - 3*x**2 - 11*x + 6
print("factor:", factor(f))
print("raíces con multiplicidad:", roots(Poly(f, x)))
q, r = div(2*x**3 - 3*x**2 + 4*x - 5, x**2 - x + 2, x)
print("cociente:", q, "  resto:", r)
q, r = div(x**3 - 2*x**2 - 5*x + 6, x - 2, x)
print("Ruffini con a = 2: cociente:", q, "  resto:", r, "  p(2) =", (x**3 - 2*x**2 - 5*x + 6).subs(x, 2))

# 4. Multiplicidad: (x-1)^2 (x+2)^3
g = (x - 1)**2 * (x + 2)**3
print("expandido:", g.expand())
print("multiplicidades:", roots(Poly(g, x)))

# 5. Los extremos: p(t) / t^4 se acerca a 1
c4 = [1, -3, 0, 5, -7]                    # x^4 - 3x^3 + 5x - 7
for t in (10, 100, 1000):
    print(f"t = {t}: p(t)/t^4 = {np.polyval(c4, t) / t**4:.6f}")
```

2. Córrelo:

```
# Windows
python polinomios.py

# macOS y Linux
python3 polinomios.py
```

En esta máquina, la salida fue:

```
raíces: [ 3.  -2.   0.5]
p(3) = 0   p(2) = -12
x^2 - 2x + 5: [1.+2.j 1.-2.j]
x^3 - 1: [-0.5+0.866j -0.5-0.866j  1. +0.j   ]
factor: (x - 3)*(x + 2)*(2*x - 1)
raíces con multiplicidad: {3: 1, -2: 1, 1/2: 1}
cociente: 2*x - 1   resto: -x - 3
Ruffini con a = 2: cociente: x**2 - 5   resto: -4   p(2) = -4
expandido: x**5 + 4*x**4 + x**3 - 10*x**2 - 4*x + 8
multiplicidades: {1: 2, -2: 3}
t = 10: p(t)/t^4 = 0.704300
t = 100: p(t)/t^4 = 0.970005
t = 1000: p(t)/t^4 = 0.997000
```

3. Para ver el polinomio y sus raíces en el navegador, abre [GeoGebra](https://www.geogebra.org/calculator), escribe `f(x) = 2x^3 - 3x^2 - 11x + 6` y después `Root(f)` (`Raíz(f)` en la interfaz en español).

**Qué observar:** el polinomio $x^2-2x+5$ no tiene raíces reales, pero NumPy devuelve `1+2j` y `1-2j`: un par conjugado, como dice la [Proposición 6.12](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-conjugadas); y las tres raíces de $x^3-1$ son $1$ y el par $-0{,}5\pm0{,}866i$. `factor` y `roots` confirman $2x^3-3x^2-11x+6=(x-3)(x+2)(2x-1)$. El resto de dividir entre $x-2$ es $-4$, igual a `p(2)`. El cociente $p(t)/t^4$ se acerca a $1$ cuando $t$ crece: lo que mostrará la sección de los extremos.

## Los polinomios como anillo están en Álgebra abstracta

Los polinomios se suman, se restan y se multiplican sin salir de la familia, como los enteros, y hay una división con resto, como la de este capítulo. Esas dos propiedades los convierten en un **anillo** (*ring*), un objeto que el curso de [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html) estudia con coeficientes en cualquier cuerpo y no solo en $\mathbb{R}$: allí se demuestra, por ejemplo, la factorización única en irreducibles. Aquí basta recordar que $x-a$ es un factor cuando $a$ es raíz.

> **En la práctica.** **Dónde viven los polinomios.** La regla de Horner, que es la de Ruffini vista como evaluación, es como `numpy.polyval` y las calculadoras evalúan un polinomio con pocas multiplicaciones y sin calcular potencias. Las curvas suaves de los programas de dibujo y de las tipografías son tramos de polinomios cúbicos (curvas de Bézier, *Bézier curves*, y *splines*). Los códigos que corrigen errores en los códigos QR (*quick response*) y en los discos usan polinomios con coeficientes en **cuerpos finitos** (*finite fields*: conjuntos finitos donde se suma, se resta, se multiplica y se divide): los datos son los coeficientes y el error se localiza buscando raíces. Y la ecuación característica de una matriz o de un sistema dinámico es un polinomio, cuyas raíces (reales o complejas conjugadas) deciden si el sistema es estable.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Di el grado y el coeficiente principal de $(2x-1)^3(x^2+3)-8x^5$. ¿Por qué no es de grado 5?

**Pista.** Desarrolla solo los términos de mayor grado del producto.

**Solución.** $(2x-1)^3=8x^3-12x^2+6x-1$; multiplicado por $x^2+3$, el término de mayor grado es $8x^5$, y luego sigue $-12x^4$. Al restar $8x^5$ se cancela, y queda de grado 4 con coeficiente principal $-12$: $-12x^4+30x^3-37x^2+18x-3$.

**Ejercicio 6.2** ★☆☆. Sin dividir, halla el resto de dividir $x^4-3x^2+x-5$ entre $x+2$. Después halla $k$ para que $x-3$ divida a $x^3-4x^2+kx+6$.

**Pista.** El resto de dividir entre $x-a$ es $p(a)$. Aquí $x+2=x-(-2)$.

**Solución.** $p(-2)=16-12-2-5=-3$. Para la segunda parte, $p(3)=27-36+3k+6=3k-3=0$ da $k=1$.

**Ejercicio 6.3** ★☆☆. Divide $3x^3-5x^2+x-2$ entre $x-2$ con la regla de Ruffini y escribe el resultado como $p(x)=(x-2)q(x)+r$.

**Pista.** Coeficientes $3,-5,1,-2$ y $a=2$.

**Solución.** Se baja $3$; $3\cdot2=6$, $-5+6=1$; $1\cdot2=2$, $1+2=3$; $3\cdot2=6$, $-2+6=4$. Entonces $p(x)=(x-2)(3x^2+x+3)+4$, y $p(2)=24-20+2-2=4$ lo confirma.

**Ejercicio 6.4** ★★☆. Haz la división larga de $x^4+2x^2-x+1$ entre $x^2-x+3$ y comprueba el resultado con la igualdad del algoritmo de la división.

**Pista.** Escribe $x^4+0x^3+2x^2-x+1$ con el término de $x^3$ en cero para alinear las columnas.

**Solución.** $x^4\div x^2=x^2$; restar $x^2(x^2-x+3)=x^4-x^3+3x^2$ deja $x^3-x^2-x+1$. $x^3\div x^2=x$; restar $x(x^2-x+3)$ deja $-4x+1$, de grado 1. Cociente $x^2+x$, resto $-4x+1$. Comprobación: $(x^2-x+3)(x^2+x)=x^4+2x^2+3x$, y sumando $-4x+1$ queda $x^4+2x^2-x+1$.

**Ejercicio 6.5** ★★☆. Halla todas las raíces de $2x^3+3x^2-8x+3$ con el teorema de las raíces racionales y factoriza.

**Pista.** Candidatos: divisores de $3$ entre divisores de $2$. Prueba primero $1$.

**Solución.** Los candidatos son $\pm1,\pm3,\pm\tfrac12,\pm\tfrac32$. $p(1)=2+3-8+3=0$. Ruffini con $a=1$ sobre $2,3,-8,3$ da $2,5,-3$ y resto $0$, con cociente $2x^2+5x-3=(2x-1)(x+3)$. Las raíces son $1$, $\tfrac12$ y $-3$, y $p(x)=(x-1)(2x-1)(x+3)$.

**Ejercicio 6.6** ★★☆. Para $p(x)=-(x+1)^2(x-2)^3$, da las raíces con su multiplicidad, di si la gráfica cruza o rebota en cada una, cómo son los extremos y cuánto vale $p(0)$, y describe la curva.

**Pista.** El grado es $2+3=5$. Para el signo de la cola derecha, mira el coeficiente principal.

**Solución.** Raíces: $-1$ (doble: rebota) y $2$ (triple: cruza aplanándose). Grado 5 y coeficiente principal $-1$: sube por la izquierda y baja por la derecha. $p(0)=-(1)(-8)=8$. La curva viene de arriba, baja hasta tocar el eje en $-1$ y rebota, pasa por $(0,8)$, baja y cruza el eje en $2$ con tramo plano, y sigue hacia abajo. Es positiva en todo $(-\infty,2)$ salvo en $-1$, y negativa a la derecha de $2$.

**Ejercicio 6.7** ★★☆. Halla un polinomio mónico, de coeficientes reales y grado 4, con raíz doble en $3$ y raíz $1+2i$. ¿Cuántas veces toca su gráfica el eje horizontal?

**Pista.** Si $1+2i$ es raíz y los coeficientes son reales, ¿qué otra raíz hay? Junta los dos factores complejos en uno real.

**Solución.** La otra raíz es $1-2i$, y $(x-1-2i)(x-1+2i)=(x-1)^2+4=x^2-2x+5$. Entonces $p(x)=(x-3)^2(x^2-2x+5)=x^4-8x^3+26x^2-48x+45$. Solo toca el eje en $x=3$, donde rebota: un punto de contacto, porque las otras dos raíces no son reales.

**Ejercicio 6.8** ★★★. Demuestra que si $p$ es mónico con coeficientes enteros y una fracción irreducible $\tfrac uv$ es raíz, entonces $v=\pm1$. Deduce que $\sqrt[3]{2}$ es irracional.

**Pista.** Usa el teorema de las raíces racionales con $a_n=1$. Para la segunda parte, $\sqrt[3]{2}$ es raíz de $x^3-2$.

**Solución.** Por el [Teorema 6.9](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-racionales), $v$ divide a $a_n=1$, así que $v=\pm1$ y la fracción es un entero. Los enteros que dividen a $-2$ son $\pm1$ y $\pm2$, y $x^3-2$ vale $-1,-3,6,-10$ en $1,-1,2,-2$: ninguno es raíz. Como $\sqrt[3]{2}$ es raíz de $x^3-2$ y no es entero (está entre $1$ y $2$), no es racional.

## Con la IA

### Prompt para la IA: Revisa mi tabla de signos

```
Te paso mi tabla de signos de $p(x)=x^2(x-2)(x+3)$ y el dibujo que hice. No me des el dibujo: dime en cuál raíz me equivoqué entre cruzar y rebotar, qué pasa con el signo cuando la multiplicidad es par, y cómo sé que la cola derecha es positiva.
```

### Prompt para la IA: Polinomios con raíces dadas

```
Dame cinco polinomios de grado 4 o 5, de dificultad creciente, definidos por sus raíces (reales con multiplicidad y complejas conjugadas). Para cada uno pídeme que prediga los extremos, dónde cruza y dónde rebota, y espera mi respuesta antes de darme la solución con una verificación en Python.
```

## La idea clave

Un polinomio es una suma de potencias, y se puede leer entero con tres datos. Las **raíces** fijan dónde corta el eje: por el teorema del factor, cada raíz $a$ aporta un factor $x-a$, y dividir con la regla de Ruffini baja el grado hasta no dejar más raíces. La **multiplicidad** dice cómo lo corta: las impares cruzan, las pares rebotan. Los **extremos** dicen adónde va lejos del origen: lo manda el término $a_nx^n$, según la paridad del grado y el signo de $a_n$. Si hay raíces complejas, vienen en pares conjugados y no tocan la gráfica. Con eso y el valor $p(0)=a_0$ basta para dibujar la curva, y la tabla de signos resuelve las desigualdades. Conocer las raíces y su multiplicidad basta para dibujar un polinomio.

## Pruébate

### Pruébate

- **¿Cuál es el resto de dividir $p(x)$ entre $x-5$?**
  Respuesta: $p(5)$: el teorema del resto lo da sin dividir.
- **Si $p$ tiene grado 6, ¿cuántas raíces reales distintas puede tener como máximo? ¿Y como mínimo?**
  Respuesta: Como máximo 6. Como mínimo 0: por ejemplo $x^6+1$ no tiene ninguna.
- **¿Por qué un polinomio real de grado impar siempre tiene una raíz real?**
  Respuesta: Las raíces no reales vienen en pares conjugados, así que su número es par y, como el total es impar, sobra al menos una real.
- **¿Cruza o rebota la gráfica de $(x-1)^3(x+4)^2$ en $x=-4$ y en $x=1$?**
  Respuesta: Rebota en $-4$ (multiplicidad 2) y cruza en $1$ (multiplicidad 3).
- **Con $2x^3-x^2+4x+3$, ¿qué candidatos a raíz racional hay?**
  Respuesta: Divisores de $3$ sobre divisores de $2$: $\pm1,\pm3,\pm\tfrac12,\pm\tfrac32$.
- **¿Cómo se comporta $-3x^5+x^2$ lejos del origen?**
  Respuesta: Como $-3x^5$: sube a la izquierda y baja a la derecha.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué no existe una fórmula con raíces para resolver todas las ecuaciones de grado 5 o más, y qué demostraron Abel y Galois?
   Pista: busca «teorema de Abel-Ruffini» y «teoría de Galois ecuación quíntica».
2. ¿Cómo se calculan en la práctica las raíces de un polinomio de grado alto, y por qué `np.roots` usa los valores propios de una matriz?
   Pista: busca «matriz compañera de un polinomio».
3. ¿Qué es la regla de los signos de Descartes y qué cuenta exactamente?
   Pista: busca «regla de los signos de Descartes».
4. ¿Qué es el fenómeno de Runge cuando se ajusta un polinomio de grado alto a puntos igualmente espaciados?
   Pista: busca «Runge phenomenon polynomial interpolation».
5. ¿Qué tienen que ver los polinomios con los códigos Reed-Solomon de los códigos QR?
   Pista: busca «Reed-Solomon polynomial finite field QR code».

## Para saber más

### Para saber más

- [Regla de Ruffini](https://es.wikipedia.org/wiki/Regla_de_Ruffini) · la regla de este capítulo, con ejemplos y su relación con el teorema del resto
- [Polynomials and graphing](https://tutorial.math.lamar.edu/Classes/Alg/GraphingPolynomials.aspx) · el apunte de Paul Dawkins sobre cómo dibujar polinomios con raíces, multiplicidad y extremos, en inglés
- [Horner's method](https://en.wikipedia.org/wiki/Horner%27s_method) · la evaluación con una multiplicación y una suma por coeficiente y su historia, en inglés
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · la función de la práctica y el método de la matriz compañera, en inglés
- [Polinomios en SymPy](https://docs.sympy.org/latest/modules/polys/index.html) · factor, div, roots y el resto del módulo, en inglés
