---
titulo: "Funciones racionales"
curso: "Funciones"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones racionales

*Una imprenta cobra por montar la tirada y por cada ejemplar; el costo por ejemplar es un cociente que se dispara cuando se imprime poco y se aplana cuando se imprime mucho. Los cocientes de polinomios son la familia donde una gráfica puede escaparse hacia arriba, acercarse a una recta sin tocarla o tener un punto suelto que falta. Este capítulo enseña a leerlos con tres cosas: sus ceros, sus polos y la división de polinomios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Cocientes de polinomios y su dominio

Una imprenta paga 600 por montar una tirada y 5 por cada ejemplar. Si imprime $x$ ejemplares, el costo por ejemplar es

$$
C(x)=\frac{600+5x}{x}.\tag{7.1}
$$

Es un cociente de dos polinomios. Con pocos ejemplares el costo se dispara; con muchos, los 600 se reparten y $C$ se acerca a $5$. Las funciones así tienen un nombre.

**Definición 7.1** (función racional). Una **función racional** (*rational function*) es un cociente $r(x)=\dfrac{p(x)}{q(x)}$ de dos polinomios, con $q$ distinto del polinomio cero. Su **dominio natural** es el conjunto de los $x$ con $q(x)\ne0$.

Ejemplos: $C(x)$ del párrafo anterior, $\dfrac{x^2+1}{x-1}$, $\dfrac1{x^2}$ y todo polinomio (con $q=1$). Contraejemplos: $\sqrt{x}/(x+1)$ y $2^x/x$, porque el numerador no es un polinomio. El dominio sale de [Corolario 6.6](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cota): $q$ tiene a lo sumo $\operatorname{gr}q$ raíces, de modo que **una función racional deja fuera de su dominio un número finito de puntos** y es una fórmula válida en todos los demás.

**Proposición 7.2** (las racionales se pueden sumar, multiplicar y dividir). La suma, la diferencia y el producto de dos funciones racionales son racionales, y también el cociente si el divisor no es la función cero.

**Demostración · [Proposición 7.2](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-cerrada).** Con $\frac pq$ y $\frac uv$: $\frac pq\pm\frac uv=\frac{pv\pm uq}{qv}$, $\frac pq\cdot\frac uv=\frac{pu}{qv}$ y $\frac pq\Big/\frac uv=\frac{pv}{qu}$. En cada caso numerador y denominador son polinomios, porque los polinomios se suman y se multiplican, y los denominadores no son cero. $\blacksquare$

∎

Así, $\dfrac1x+\dfrac1{x-1}=\dfrac{2x-1}{x(x-1)}$ es racional aunque se escriba como suma. Lo que no sale de las cuatro operaciones queda fuera: raíces, exponenciales y senos no son racionales.

*Diagrama: **Qué rasgo sale de qué dato.** A la izquierda, $r=p/q$ con $p=(x+2)(x-1)$ y $q=(x+1)(x-3)$. A la derecha, cuatro filas: las raíces de $p$ que $q$ no tiene son los ceros; las raíces de $q$ que $p$ no tiene son los polos, asíntotas verticales; las raíces comunes dan huecos; y los grados de $p$ y de $q$, con la división, dan la asíntota horizontal u oblicua.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-1))

Una advertencia: una función es su fórmula **con su dominio**. $\dfrac{x^2-1}{x-1}$ no está definida en $x=1$ y $x+1$ sí, de modo que no son la misma función aunque den igual en los demás puntos. Ese caso es la sección de los huecos.

## Ceros y polos

Los números que anulan el numerador y los que anulan el denominador hacen cosas muy distintas. Para no mezclarlos se usa la fracción sin factores comunes.

**Definición 7.3** (forma reducida, cero y polo). Una función racional $r=p/q$ está en **forma reducida** (*lowest terms*) si $p$ y $q$ no tienen ninguna raíz real común. En forma reducida, un **cero** (*zero*) de $r$ es una raíz real de $p$; un **polo** (*pole*) de $r$ es una raíz real de $q$, y su **orden** (*order*) es su multiplicidad como raíz de $q$.

Ejemplo: $r(x)=\dfrac{(x+2)(x-1)}{(x+1)(x-3)}$ tiene ceros $-2$ y $1$ y polos $-1$ y $3$, todos de orden 1. Contraejemplo: $\dfrac{x(x-1)}{x-1}$ no está en forma reducida; se simplifica en la sección de los huecos. En un cero, $r$ vale $0$ y la gráfica toca el eje; en un polo, $r$ no existe.

Para dibujar hace falta el signo. Como $r=\dfrac{pq}{q^2}$ y $q^2>0$ donde $r$ existe, $r$ tiene siempre el signo del polinomio $pq$, y de ahí sale una tabla de signos como la del capítulo 6.

**Proposición 7.4** (signo de una racional). Sea $r=p/q$ en forma reducida. Entre dos ceros o polos consecutivos, $r$ tiene un solo signo. Al pasar por un cero o un polo de multiplicidad impar el signo cambia, y si la multiplicidad es par, se conserva.

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-signo).** Los ceros y los polos de $r$ son las raíces reales de $pq$, y como $p$ y $q$ no comparten raíces, la multiplicidad de cada una en $pq$ es la que tiene en $p$ o en $q$. $r$ y $pq$ tienen el mismo signo, así que se aplica a $pq$ la [Proposición 6.14](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cruza) y el teorema del valor intermedio que usó el capítulo 6. $\blacksquare$

∎

**Ejemplo 7.5** (la tabla de (x + 2)(x − 1)/((x + 1)(x − 3))). Los cuatro números $-2,-1,1,3$ parten la recta en cinco intervalos. A la derecha de $3$ ambos polinomios son positivos: $r>0$. Cada raíz es simple, así que el signo cambia al pasar por cada una: $r<0$ en $(1,3)$, $r>0$ en $(-1,1)$, $r<0$ en $(-2,-1)$ y $r>0$ a la izquierda de $-2$. Se comprueba con $r(0)=\frac{2\cdot(-1)}{1\cdot(-3)}=\frac23>0$.

*Diagrama: **Una racional y todos sus rasgos.** La gráfica de $\frac{(x+2)(x-1)}{(x+1)(x-3)}$ con sus ceros en $-2$ y $1$ (puntos verdes), sus polos en $-1$ y $3$ (rectas a rayas) y la recta horizontal $y=1$. Las franjas azules son las zonas positivas y las naranja, las negativas; debajo, la tabla de signos. La curva cruza la horizontal en $x=-\frac13$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-2))

> **Laboratorio interactivo: Polos y ceros: arrastra raíces del numerador y del denominador y mira aparecer asíntotas y huecos**
>
> Activa hasta dos raíces del numerador $p$ y dos del denominador $q$, y arrástralas por su carril (arriba las de $p$, abajo las de $q$) o con los deslizadores. El tablero dibuja $r=k\cdot p/q$: puntos verdes en los ceros, rayas en los polos y un círculo hueco donde una raíz de $p$ coincide con una de $q$. La lectura anota cada cero, polo y hueco y la asíntota de la derecha.
>
> Arrastra los puntos naranja por su carril: los de arriba son raíces de p y los de abajo, de q. También sirven los deslizadores y las casillas. Pon una raíz de p justo sobre una de q y mira el polo convertirse en un hueco.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-lab-1

## Asíntotas verticales: cerca de un polo

El [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html) ya mostró el caso más simple: cada cero de $f$ es una asíntota vertical de $1/f$ ([Proposición 3.18](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-recip)). Con una tabla, $r(x)=\frac1{x-1}$ cerca de $x=1$:

*Diagrama: **Acercarse a un polo.** Tabla de valores de $\frac1{x-1}$ a ambos lados de $x=1$, con $x=1\mp0{,}1$, $\mp0{,}01$, $\mp0{,}001$ y $\mp0{,}0001$. A la izquierda los valores son $-10$, $-100$, $-1\,000$ y $-10\,000$, con barras que se alargan hacia la izquierda; a la derecha, $10$, $100$, $1\,000$ y $10\,000$. En el centro, la recta $x=1$, donde la función no existe.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-3))

Cada vez que $x$ se acerca diez veces más, el valor se multiplica por diez, y el signo depende del lado. Se escribe «$r(x)\to+\infty$ cuando $x\to1^+$» y «$r(x)\to-\infty$ cuando $x\to1^-$» como resumen de esa tabla. La definición precisa de la flecha es de Cálculo en una variable.

**Definición 7.6** (asíntota vertical). La recta $x=a$ es una **asíntota vertical** (*vertical asymptote*) de $r$ si, al acercar $x$ a $a$ por un lado, $\lvert r(x)\rvert$ supera cualquier número dado.

Ejemplo: $x=1$ para $\frac1{x-1}$. Contraejemplo: $x=0$ para $\frac{x^2}{x}$, que vale $x$ y no se dispara. ¿Cuándo hay asíntota? Exactamente en los polos.

**Proposición 7.7** (un polo es una asíntota vertical). Sea $a$ un polo de orden $m$ de $r$, en forma reducida. Entonces $x=a$ es una asíntota vertical de $r$. Cerca de $a$, a la derecha $r$ tiene el signo de $s(a)$, donde $s=p/q_1$ y $q=(x-a)^mq_1$; a la izquierda tiene el mismo signo si $m$ es par y el opuesto si $m$ es impar. Y $r$ no tiene más asíntotas verticales.

La idea de la demostración: el denominador $(x-a)^m$ se hace diminuto y el resto de la fracción casi no se mueve.

**Demostración · [Proposición 7.7](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-polo).** Se escribe $q(x)=(x-a)^mq_1(x)$ con $q_1(a)\ne0$ y $r(x)=\dfrac{s(x)}{(x-a)^m}$, con $s=p/q_1$. Como $p(a)\ne0$ (forma reducida), $s(a)\ne0$. Cerca de $a$ el cociente $s$ varía poco, así que hay un $\delta>0$ con $\tfrac12|s(a)|\le|s(x)|\le\tfrac32|s(a)|$ y el signo de $s(a)$ para $|x-a|<\delta$ (es la continuidad de $s$, que se usa sin demostrar y es de Cálculo). Entonces $|r(x)|\ge\dfrac{|s(a)|}{2\,|x-a|^m}$, que supera cualquier número al acercar $x$ a $a$. El signo de $(x-a)^m$ cambia al cruzar $a$ si $m$ es impar y no si es par, y de ahí sale la regla de los lados. Fuera de los polos, $q(b)\ne0$ y $r$ varía poco cerca de $b$: no se dispara. $\blacksquare$

∎

**Ejemplo 7.8** (dos polos de órdenes distintos). Para $r(x)=\dfrac{x+3}{(x-2)^2(x+1)}$ hay dos polos. En $x=2$ (orden 2) $s(2)=\frac{5}{3}>0$ y los dos lados van a $+\infty$. En $x=-1$ (orden 1) $s(-1)=\frac29>0$: por la derecha $r\to+\infty$ y por la izquierda $r\to-\infty$. Una prueba: $r(-0{,}99)\approx22{,}5$ y $r(-1{,}01)\approx-22$.

*Diagrama: **Las cuatro formas de una asíntota vertical.** Cuatro gráficas con la recta $x=1$: $\frac1{x-1}$ (orden 1, signo $+$), $-\frac1{x-1}$ (orden 1, signo $-$), $\frac1{(x-1)^2}$ (orden 2, signo $+$) y $-\frac1{(x-1)^2}$ (orden 2, signo $-$). Con orden impar la curva sale por lados opuestos; con orden par, por el mismo lado.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-4))

> **Laboratorio interactivo: Cerca de un polo: acércate a x = a por la izquierda y por la derecha y mira la tabla de valores dispararse con signos opuestos o iguales**
>
> Elige una función con un polo en $x=2$. Con el deslizador (o arrastrando sobre el tablero) acerca $x$ al polo desde los dos lados: los puntos naranja se pegan a la recta y la tabla se llena con los valores. Las flechas al borde indican que el valor se salió de la ventana. La lectura dice si los signos son opuestos o iguales.
>
> Mueve h con el deslizador o arrastrando sobre el tablero: cuanto más cerca del polo hagas clic, menor es h. Los dos puntos naranja se pegan a la recta y una flecha dice que el valor se salió de la ventana.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-lab-2

## Asíntotas horizontales y oblicuas: lejos del origen, con la división de polinomios

Ahora se mira el otro extremo: qué hace $r$ cuando $|x|$ es enorme. Aquí entra la división de polinomios del [capítulo 6](https://aaramirez.github.io/mate-funciones/06-polinomios.html) ([Teorema 6.7](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-division)): $p=q\,c+\rho$ con $\rho=0$ o $\operatorname{gr}\rho<\operatorname{gr}q$, y por tanto

$$
\frac{p(x)}{q(x)}=c(x)+\frac{\rho(x)}{q(x)}.\tag{7.2}
$$

El cociente $c$ es un polinomio, y la fracción $\rho/q$ tiene el numerador de menor grado: se apaga. El ejemplo [Ejemplo 6.8](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-ej-asintota) ya lo mostró con $\frac{x^2+1}{x-1}=x+1+\frac2{x-1}$.

**Teorema 7.9** (comportamiento lejos del origen). Sea $r=p/q$ con $\operatorname{gr}p=n$, $\operatorname{gr}q=m$, coeficientes principales $a_n$ y $b_m$, y sea $c$ el cociente de dividir $p$ entre $q$. Para cada $\varepsilon>0$ existe $R$ tal que $|r(x)-c(x)|<\varepsilon$ cuando $|x|>R$ (es la única vez en este curso que aparece $\varepsilon$: la definición general de límite es de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html)). Además:

1. si $n<m$, $c=0$: la gráfica se pega al eje $x$ (**asíntota horizontal**, *horizontal asymptote*, $y=0$);
2. si $n=m$, $c=a_n/b_m$: asíntota horizontal $y=a_n/b_m$;
3. si $n=m+1$, $c$ es una recta: **asíntota oblicua** (*oblique asymptote*) $y=c(x)$;
4. si $n\ge m+2$, $c$ es un polinomio de grado $n-m\ge2$ y la curva se pega a él, que no es una recta.

La idea de la demostración: la fracción $\rho/q$ tiene en el numerador una potencia menor que en el denominador, y los polinomios se parecen a su término principal lejos del origen ([Proposición 6.15](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-extremos)).

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-lejos).** Si $\rho=0$ no hay nada que probar. Si no, sea $k=\operatorname{gr}\rho<m$ y $\rho_k$ su coeficiente principal. Por la [Proposición 6.15](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-extremos) hay un $R_1\ge1$ tal que, para $|x|>R_1$, $|\rho(x)|\le\tfrac32|\rho_k||x|^k$ y $|q(x)|\ge\tfrac12|b_m||x|^m$. Entonces

$$
\left|\frac{\rho(x)}{q(x)}\right|\le\frac{3|\rho_k|}{|b_m|}\,|x|^{k-m}\le\frac{3|\rho_k|}{|b_m|\,|x|},
$$

que es menor que $\varepsilon$ si $|x|>\max\{R_1,\ 3|\rho_k|/(|b_m|\varepsilon)\}$. Los casos salen de comparar grados: si $n<m$, la división da $c=0$ y $\rho=p$; si $n\ge m$, $\operatorname{gr}c=n-m$: el término principal de $qc$ es $b_m c_{n-m}x^{n}$ y debe igualar a $a_nx^n$, porque $\operatorname{gr}\rho<m\le n$. Así $c_{n-m}=a_n/b_m$, que para $n=m$ es la constante $a_n/b_m$. $\blacksquare$

∎

**Ejemplo 7.10** (una de cada). $\dfrac{3x}{x^2+1}$: $n=1<2$, se pega a $y=0$. $\dfrac{6x^2-x}{3x^2+2}$: $n=m$, $y=\frac63=2$. $\dfrac{2x^2-3x+1}{x+1}$: Ruffini con $a=-1$ sobre $2,-3,1$ da $2,-5$ y resto $6$, es decir, $2x-5+\frac6{x+1}$, y la asíntota oblicua es $y=2x-5$. $\dfrac{x^3}{x-1}=x^2+x+1+\dfrac1{x-1}$: ya no es una recta, sino la parábola $x^2+x+1$.

*Diagrama: **Qué hace una racional lejos del origen.** Cuatro gráficas según los grados. $\operatorname{gr}p<\operatorname{gr}q$: $\frac{3x}{x^2+1}$ se pega al eje $x$ y lo cruza en el origen. $\operatorname{gr}p=\operatorname{gr}q$: $\frac{2x^2+1}{x^2-1}$ se pega a $y=2$. $\operatorname{gr}p=\operatorname{gr}q+1$: $\frac{x^2+1}{x-1}$ se pega a $y=x+1$. $\operatorname{gr}p\ge\operatorname{gr}q+2$: $\frac{x^3}{x-1}$ se pega a la parábola $x^2+x+1$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-5))

La diferencia $r-c=\rho/q$ también dice **de qué lado** de la asíntota está la curva y **dónde la cruza**. En $\frac{x^2+1}{x-1}$ la brecha es $\frac2{x-1}$: positiva si $x>1$ (la curva queda arriba de la recta) y negativa si $x<1$. Y la brecha vale cero solo donde $\rho=0$: la curva cruza su asíntota en los ceros del resto. En $\frac{3x}{x^2+1}$ el resto es $3x$ y cruza el eje en $x=0$. Una asíntota vertical nunca se cruza, porque $x=a$ no está en el dominio, pero una horizontal u oblicua sí, a lo sumo $\operatorname{gr}\rho$ veces: el [Teorema 7.9](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-lejos) solo habla de lo que pasa lejos, no es una barrera. Y es la misma asíntota a la derecha y a la izquierda.

*Diagrama: **La brecha que se apaga.** La gráfica de $\frac{x^2+1}{x-1}$ con su recta $y=x+1$ y segmentos naranja entre las dos en $x=-3,-1,2,3,5$. A la derecha, una tabla con $x$, $f(x)$, $x+1$ y la brecha $\frac2{x-1}$, que baja de $2$ a $1$, $0{,}5$, $0{,}2$ y $0{,}02$ para $x=2,3,5,11,101$. Debajo, la descomposición $x+1+\frac2{x-1}$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-6))

> **Laboratorio interactivo: Asíntota oblicua: divide numerador entre denominador y mira la recta cociente y el resto que se apaga lejos del origen**
>
> Elige una función. El laboratorio hace la división larga con fracciones exactas y escribe $p=q\cdot c+\rho$. La recta (o curva) punteada es el cociente $c$; el punto naranja se mueve por la gráfica con el deslizador $x$ o arrastrándolo, y el segmento vertical mide la brecha $\rho/q$. El segundo deslizador aleja la ventana: la brecha desaparece a simple vista, y la tabla de abajo la sigue midiendo.
>
> Mueve el punto con el deslizador o arrastrando sobre el tablero. Ensancha la ventana: el segmento naranja, la brecha entre la curva y su asíntota, se encoge hasta desaparecer. La tabla sigue midiéndola.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-lab-3

## Huecos: cuando numerador y denominador comparten un factor

Si $x\ne1$, $\dfrac{x^2-1}{x-1}=\dfrac{(x-1)(x+1)}{x-1}=x+1$. Pero en $x=1$ la fracción es $\frac00$ y no existe, mientras que $x+1$ vale $2$. La gráfica de la fracción es la recta $y=x+1$ **con un punto quitado**, el $(1,2)$.

**Definición 7.11** (hueco). Sea $r=p/q$ y sea $\tilde r=\tilde p/\tilde q$ su forma reducida, que se obtiene quitando de $p$ y de $q$ todos los factores $x-a$ comunes. Un número $a$ con $q(a)=0$ pero $\tilde q(a)\ne0$ es un **hueco** (*hole*) de $r$: $a$ no está en el dominio, y $r(x)=\tilde r(x)$ para todo $x\ne a$ del dominio, de modo que la gráfica es la de $\tilde r$ con el punto $(a,\tilde r(a))$ quitado. Si $\tilde q(a)=0$, $a$ es un polo.

Ejemplo: en $\dfrac{x^2-x-2}{x^2-1}=\dfrac{(x-2)(x+1)}{(x-1)(x+1)}$ el factor $x+1$ está en los dos y $-1$ es un hueco, con $\tilde r(x)=\frac{x-2}{x-1}$ y $\tilde r(-1)=\frac32$: el punto que falta es $(-1,\frac32)$. En cambio $x=1$ es un polo de orden 1. Contraejemplo: $\frac{1}{x-1}$ no tiene factor común, y $x=1$ es un polo.

La regla para distinguir: se comparan las multiplicidades de $x-a$ en $p$ y en $q$. Si en $q$ hay **más**, queda un polo de orden la diferencia. Si en $p$ hay **igual o más**, queda un hueco (y la altura del hueco es $0$ si en $p$ hay más). El ejemplo extremo es $\frac{(x-2)^2}{x-2}$: la recta $y=x-2$ con el punto $(2,0)$ quitado.

*Diagrama: **La misma recta, con y sin punto.** A la izquierda, $\frac{x^2-1}{x-1}$: la recta $y=x+1$ con un punto hueco en $(1,2)$. A la derecha, $x+1$, la recta completa. Entre las dos, la igualdad vale solo si $x\ne1$. Debajo, una tabla de valores: para $x=0{,}9,\ 0{,}99,\ 0{,}999$ el valor es $1{,}9,\ 1{,}99,\ 1{,}999$; en $x=1$ es $0/0$; para $1{,}001,\ 1{,}01,\ 1{,}1$ es $2{,}001,\ 2{,}01,\ 2{,}1$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-7))

El hueco es difícil de ver: un programa de dibujo evalúa en muchos puntos y casi nunca cae justo en $x=1$, y aunque cayera, un punto solo es invisible. La gráfica *parece* la recta entera. Por eso se factoriza antes de graficar. En Cálculo, un hueco se llama **discontinuidad evitable** (*removable discontinuity*): se tapa definiendo $r(a)=\tilde r(a)$.

> **Laboratorio interactivo: El hueco escondido: simplifica (x² − 1)/(x − 1) y haz zoom en x = 1 hasta ver el punto que falta**
>
> Elige una función. El botón «Simplificar» muestra la factorización y el factor que se cancela. El deslizador de zoom estrecha la ventana alrededor del hueco; en la tabla, $f(c\pm h)$ se acerca al mismo valor por los dos lados, y el punto naranja (con su deslizador) cae en el hueco y dice «no existe». El botón «Marcar el hueco» dibuja el círculo hueco, que sin él es invisible.
>
> Arrastra el punto naranja o usa el deslizador: en el centro exacto cae en el hueco. Con el zoom máximo la curva sigue pareciendo continua; el hueco solo se ve si lo marcas, y por eso hay que factorizar antes de graficar.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-lab-4

### Práctica (en la terminal): La división, la asíntota oblicua y el hueco con SymPy y Matplotlib

Vas a dividir con SymPy, medir la brecha entre la curva y su recta, simplificar un hueco y dibujar la función con su asíntota. Necesitas Python 3.10 o más reciente. Usa la carpeta y el entorno virtual del curso (si ya los tienes, solo activa el entorno y salta la instalación):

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

1. Guarda este programa como `racionales.py`. `div(p, q, x)` devuelve cociente y resto, `lambdify` convierte una expresión de SymPy en una función numérica, `cancel` simplifica los factores comunes y `solve` halla las raíces del denominador.

```
"""Asíntotas y huecos de funciones racionales con SymPy y Matplotlib.

Uso: python racionales.py
"""
import numpy as np
import matplotlib.pyplot as plt
from sympy import Symbol, cancel, denom, div, factor, lambdify, solve

x = Symbol("x")

# 1. La división da la asíntota oblicua: p = q*c + r
p, q = x**2 + 1, x - 1
c, r = div(p, q, x)
print("cociente:", c, "  resto:", r)
print("r(x) =", c, "+", r / q)

# 2. La brecha entre la curva y la recta se apaga
f = lambdify(x, p / q)
for t in (10, 100, 1000):
    print(f"x = {t}: f(x) - (x + 1) = {f(t) - (t + 1):.5f}")

# 3. Un hueco: factorizar y simplificar
g = (x**2 - x - 2) / (x**2 - 1)
num, den = g.as_numer_denom()
print(f"factorizada: ({factor(num)}) / ({factor(den)})")
print("simplificada:", cancel(g))
print("ceros del denominador:", solve(denom(g), x))
print("g(-1) sin simplificar:", g.subs(x, -1))
print("valor del hueco:", cancel(g).subs(x, -1))

# 4. La gráfica: curva, polo y asíntota
t = np.linspace(-4, 6, 2001)
with np.errstate(divide="ignore"):
    y = f(t)
y[np.abs(y) > 12] = np.nan          # corta la curva cerca del polo
plt.plot(t, y, label="(x² + 1)/(x − 1)")
plt.plot(t, t + 1, "--", label="asíntota y = x + 1")
plt.axvline(1, color="gray", linestyle=":", label="polo x = 1")
plt.ylim(-8, 12)
plt.legend()
plt.grid(True)
plt.savefig("racional.png")
plt.show()
```

2. Córrelo:

```
# Windows
python racionales.py

# macOS y Linux
python3 racionales.py
```

En esta máquina, la salida de texto fue:

```
cociente: x + 1   resto: 2
r(x) = x + 1 + 2/(x - 1)
x = 10: f(x) - (x + 1) = 0.22222
x = 100: f(x) - (x + 1) = 0.02020
x = 1000: f(x) - (x + 1) = 0.00200
factorizada: ((x - 2)*(x + 1)) / ((x - 1)*(x + 1))
simplificada: (x - 2)/(x - 1)
ceros del denominador: [-1, 1]
g(-1) sin simplificar: nan
valor del hueco: 3/2
```

3. Para ver lo mismo en el navegador, abre [GeoGebra](https://www.geogebra.org/calculator), escribe `f(x) = (x^2 + 1)/(x - 1)` y después `Asymptote(f)` (`Asíntota(f)` en la interfaz en español).

**Qué observar:** lejos del origen, la gráfica y el cociente de la división se confunden: la brecha $f(x)-(x+1)$ baja de $0{,}22$ a $0{,}02$ y a $0{,}002$ cuando $x$ se multiplica por 10, que es $\frac2{x-1}$. El denominador de $g$ tiene dos ceros, pero `cancel` quita el factor $x+1$: en $-1$ no hay polo sino un hueco, donde $g$ valdría $\frac32$ pero SymPy sin simplificar da `nan` ($0/0$). Matplotlib no dibuja el polo: por eso se pone `nan` donde $|y|$ es grande, y la curva se corta en lugar de unir los dos lados con una raya vertical. En `racional.png` la curva se pega a la recta punteada a la derecha y a la izquierda.

## La hipérbola 1/x como modelo

La función racional más simple es $y=\dfrac1x$. Su gráfica es una **hipérbola** (*hyperbola*) con dos ramas, una en el primer cuadrante y otra en el tercero, y sus asíntotas son los ejes. Es impar (sus dos ramas son simétricas respecto del origen), decrece en cada rama ([Proposición 3.18](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-recip)) y cumple $x\cdot y=1$ en todos sus puntos. Se refleja en la recta $y=x$ sobre sí misma, porque $1/x$ es su propia inversa: $\frac{1}{1/x}=x$ ([Teorema 4.14](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-reflejo)).

Con la familia $a\,f(b(x-c))+d$ del capítulo 3 ([Definición 3.12](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-familia)) y $f(x)=\frac1x$, se tiene $b=1$, $c=h$ y $d=k$:

$$
r(x)=\frac{a}{x-h}+k.\tag{7.3}
$$

El punto $(x,y)$ de $1/x$ pasa a $(x+h,\ ay+k)$. El centro $(0,0)$ viaja a $(h,k)$, y las asíntotas $x=h$ y $y=k$ lo acompañan. Dominio: $x\ne h$. Rango: todos los $y\ne k$, porque $\frac a{x-h}=y-k$ tiene solución en $x$ exactamente si $y\ne k$.

**Proposición 7.12** (la racional de grado 1 sobre grado 1). Si $\gamma\ne0$ y $\alpha\delta-\beta\gamma\ne0$, entonces

$$
\frac{\alpha x+\beta}{\gamma x+\delta}=\frac{a}{x-h}+k,\qquad h=-\frac\delta\gamma,\quad k=\frac\alpha\gamma,\quad a=\frac{\beta\gamma-\alpha\delta}{\gamma^2}.
$$

Su gráfica es la de $1/x$ estirada y trasladada. Si $\alpha\delta-\beta\gamma=0$ la fracción es una constante con un hueco.

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-hiperbola).** Dividir $\alpha x+\beta$ entre $\gamma x+\delta$ da cociente $\alpha/\gamma$ y resto $\beta-\frac{\alpha\delta}{\gamma}$, así que la fracción es $\frac\alpha\gamma+\dfrac{\beta-\alpha\delta/\gamma}{\gamma x+\delta}$. Se saca $\gamma$ del denominador: $\gamma x+\delta=\gamma(x-h)$, y el numerador queda $\frac{\beta\gamma-\alpha\delta}{\gamma}$, por lo que el segundo sumando es $\dfrac{a}{x-h}$. Si $\alpha\delta=\beta\gamma$, el numerador es proporcional al denominador y la fracción es constante. $\blacksquare$

∎

Ejemplo: $\dfrac{2x+1}{x-3}$ tiene $\gamma=1$, $\delta=-3$, $h=3$, $k=2$ y $a=1-2(-3)=7$, de modo que $\frac{2x+1}{x-3}=\frac7{x-3}+2$. El signo de $a$ decide las ramas: con $a>0$ están arriba a la derecha y abajo a la izquierda del centro, como en $1/x$; con $a<0$, al revés.

*Diagrama: **Tres hipérbolas de la familia.** $\frac1x$ con centro en $(0,0)$, $\frac2{x-1}+3$ con centro en $(1,3)$ y $-\frac2{x+1}+1$ con centro en $(-1,1)$. En cada una, las asíntotas a rayas y el centro en naranja. Con $a>0$ las ramas están arriba a la derecha y abajo a la izquierda del centro; con $a<0$, arriba a la izquierda y abajo a la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-8))

El modelo aparece cada vez que el producto de dos cantidades es fijo: tiempo $=\frac{\text{distancia}}{\text{velocidad}}$, o presión $=\frac{\text{constante}}{\text{volumen}}$ a temperatura fija. Y también en el costo medio del comienzo:

**Ejemplo 7.13** (el costo por ejemplar). $C(x)=\frac{600+5x}{x}=5+\frac{600}{x}$ es la hipérbola con $a=600$, $h=0$ y $k=5$ (solo $x>0$ tiene sentido). La asíntota $y=5$ es el costo variable: por más ejemplares que se impriman, el costo por ejemplar baja hacia $5$ y nunca llega. Para tener $C\le8$ hace falta $\frac{600}{x}\le3$, es decir, $x\ge200$ ejemplares.

> **Laboratorio interactivo: La hipérbola trasladada: mueve a, h y k en a/(x − h) + k y mira las asíntotas seguir al centro**
>
> Mueve $a$, $h$ y $k$ con los deslizadores, o arrastra el punto naranja, que es el centro $(h,k)$ y lleva las dos asíntotas con él. La curva gris punteada es $1/x$. La lectura escribe la función como una sola fracción $\frac{kx+(a-hk)}{x-h}$, su dominio, su rango y de qué lado quedan las ramas.
>
> Arrastra el punto naranja (o toca cualquier lugar del tablero): lleva el centro (h, k) y con él las dos asíntotas. El deslizador de a estira la hipérbola y, si es negativo, cambia las ramas de cuadrante.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-lab-5

Con todo lo anterior, una receta lleva a dibujar cualquier racional.

*Diagrama: **Seis pasos para dibujar una racional.** Factorizar numerador y denominador; simplificar los factores comunes, que son huecos; marcar los ceros y el valor en $x=0$; marcar los polos como rectas verticales y decidir de qué lado sube o baja la curva; dividir $p$ entre $q$ para hallar la asíntota de lejos; y hacer la tabla de signos y trazar.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#07-diagrama-9))

**Ejemplo 7.14** (la receta completa con (x + 2)(x − 1)/((x − 1)(x − 3)²)). Se simplifica $x-1$: $r(x)=\frac{x+2}{(x-3)^2}$ salvo en $x=1$, donde hay un hueco de altura $\frac{3}{4}$, el punto $(1,\frac34)$. El cero es $-2$ (simple). El polo es $3$, de orden 2, con $s(3)=5>0$: la curva sube a $+\infty$ por los dos lados. Como $1<2$, la asíntota es $y=0$. Tabla de signos: el numerador cambia en $-2$ y el denominador nunca, así que $r<0$ a la izquierda de $-2$ y $r>0$ a la derecha (salvo en el polo). Con $r(0)=\frac29$ ya se dibuja: viene por debajo del eje, lo cruza en $-2$ y sube hasta el polo; después del polo baja hacia el eje por arriba.

## La definición de límite y la descomposición en fracciones simples para integrar están en Cálculo en una variable

Aquí «$\to\infty$» es una abreviatura de una tabla. [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html) define el límite con exactitud y prueba que las racionales «varían poco» donde el denominador no se anula. Allí también aparece el otro lado de la división: escribir $\frac1{x(x-1)}=\frac1{x-1}-\frac1x$ como suma de fracciones con denominadores simples, para integrar. Aquí basta con usar la división para ver qué hace una racional en los extremos.

> **En la práctica.** **Dónde viven las racionales.** El costo medio por unidad de cualquier producto con costo fijo es una hipérbola, y su asíntota es el costo variable. Las lentes delgadas obedecen $\frac1f=\frac1{d_o}+\frac1{d_i}$, es decir, $d_i=\frac{f\,d_o}{d_o-f}$: un objeto en el foco ($d_o=f$) es un polo, y la imagen se va lejos. En ingeniería de control y de filtros, un sistema se describe con una función racional, la **función de transferencia** (*transfer function*): sus ceros y sus polos dicen qué frecuencias deja pasar o amplifica. Y las bibliotecas numéricas calculan funciones difíciles, como la exponencial de una matriz, con aproximaciones racionales (*Padé approximants*), que se ajustan mejor que un polinomio.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Da el dominio natural de $\dfrac{x+1}{x^2-4x+3}$ y de $\dfrac{x^2+1}{x^2+4}$.

**Pista.** Factoriza el denominador. ¿Puede $x^2+4$ valer $0$?

**Solución.** $x^2-4x+3=(x-1)(x-3)$, así que el dominio es $\mathbb{R}\setminus\{1,3\}$. $x^2+4\ge4>0$, y el segundo dominio es todo $\mathbb{R}$.

**Ejercicio 7.2** ★☆☆. Para $r(x)=\dfrac{x(x-2)}{(x+1)(x-3)}$ da los ceros, los polos y la tabla de signos.

**Pista.** Todas las raíces son simples: el signo cambia en cada una. Mira el signo a la derecha de $3$.

**Solución.** Ceros $0$ y $2$, polos $-1$ y $3$. A la derecha de $3$, $r>0$. Luego $r<0$ en $(2,3)$, $r>0$ en $(0,2)$, $r<0$ en $(-1,0)$ y $r>0$ para $x<-1$.

**Ejercicio 7.3** ★☆☆. Halla la asíntota horizontal de $\dfrac{3x^2+1}{x^2-5}$ y de $\dfrac{5x}{2x+1}$, y di si $\dfrac{x+1}{x^2+1}$ la tiene.

**Pista.** Compara los grados y, si son iguales, los coeficientes principales.

**Solución.** La primera: $y=3$ (también $3x^2+1=3(x^2-5)+16$). La segunda: $y=\frac52$. La tercera: $\operatorname{gr}p=1<2$, la asíntota es $y=0$.

**Ejercicio 7.4** ★★☆. Halla la asíntota oblicua de $\dfrac{x^3-2x+1}{x^2+1}$ y decide si la curva queda arriba o abajo de ella a la derecha.

**Pista.** Divide: $x^3-2x+1=(x^2+1)\,x+(-3x+1)$. Mira el signo del resto $-3x+1$ para $x$ grande.

**Solución.** El cociente es $x$ y el resto $-3x+1$, así que la asíntota es $y=x$. La brecha es $\frac{-3x+1}{x^2+1}$, negativa para $x>\frac13$: a la derecha la curva queda debajo de la recta.

**Ejercicio 7.5** ★★☆. Estudia $\dfrac{x^2-x-6}{x^2-9}$: factoriza, halla el hueco y el polo, y el valor del hueco.

**Pista.** $x^2-x-6=(x-3)(x+2)$ y $x^2-9=(x-3)(x+3)$.

**Solución.** Se cancela $x-3$: queda $\frac{x+2}{x+3}$. El hueco está en $x=3$, con valor $\frac56$: el punto $(3,\frac56)$ no pertenece a la gráfica. El polo es $x=-3$. La asíntota horizontal es $y=1$.

**Ejercicio 7.6** ★★☆. Escribe $\dfrac{3x-1}{x+2}$ como $\frac a{x-h}+k$ y da dominio y rango.

**Pista.** Divide, o usa la fórmula de la [Proposición 7.12](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-hiperbola).

**Solución.** $\frac{3x-1}{x+2}=3-\frac7{x+2}$, de modo que $a=-7$, $h=-2$, $k=3$. Dominio: $x\ne-2$. Rango: $y\ne3$.

**Ejercicio 7.7** ★★☆. Un viaje de $120$ km a velocidad constante $v$ más media hora de parada dura $T(v)=\dfrac{120}{v}+\dfrac12$ horas. ¿Qué velocidad hace falta para tardar a lo sumo $2{,}5$ horas? ¿Se puede tardar menos de media hora?

**Pista.** $T\le2{,}5$ equivale a $\frac{120}{v}\le2$, con $v>0$.

**Solución.** $\frac{120}v\le2$ da $v\ge60$ km/h. No se puede tardar menos de media hora: $T>\frac12$ siempre, porque $\frac12$ es la asíntota horizontal y $\frac{120}{v}>0$.

**Ejercicio 7.8** ★★★. Halla $a$ y $b$ para que $r(x)=\dfrac{ax^2+bx+1}{x-3}$ tenga la asíntota oblicua $y=2x+1$, y comprueba que $x=3$ es un polo.

**Pista.** Divide con Ruffini por $x-3$ en términos de $a$ y $b$: el cociente es $ax+(b+3a)$.

**Solución.** Ruffini con $3$ da cociente $ax+(3a+b)$ y resto $9a+3b+1$. Se pide $a=2$ y $3a+b=1$, así que $b=-5$. El resto es $18-15+1=4\ne0$: $p(3)\ne0$, el numerador no se anula en $3$ y el polo es real, de orden 1.

## Con la IA

### Prompt para la IA: Revisa mi dibujo de una racional

```
Te paso la función $r(x)=\frac{(x-1)(x+2)}{(x+1)(x-2)^2}$ y mi lista de ceros, polos, huecos, asíntotas y tabla de signos. No me des el dibujo: dime en qué paso de la receta me equivoqué, por qué el orden del polo en $x=2$ decide si la curva sale por el mismo lado o por lados opuestos, y cómo sé de qué lado de la asíntota horizontal queda la curva.
```

### Prompt para la IA: Distinguir hueco y polo

```
Dame cinco funciones racionales con numerador y denominador factorizables, de dificultad creciente, que mezclen huecos y polos. Para cada una pídeme los puntos que faltan del dominio, cuáles son huecos y cuáles polos, y espera mi respuesta antes de mostrarme la gráfica con una verificación en Python.
```

## La idea clave

Una función racional es un cociente de polinomios, y se lee con tres datos. Los **ceros** son las raíces del numerador que el denominador no tiene: la curva toca el eje. Los **polos** son las raíces del denominador: cerca de cada uno la curva se dispara hacia $+\infty$ o $-\infty$, y el orden dice si sale por lados opuestos (impar) o por el mismo (par). Los **huecos** son las raíces comunes: la gráfica es la de la fracción simplificada con un punto quitado. Y lejos del origen manda la división: $\frac pq=c+\frac\rho q$, y la curva se pega a $c$, que es una constante, una recta o un polinomio, según los grados. La hipérbola $\frac a{x-h}+k$ es el caso más simple, con asíntotas $x=h$ y $y=k$. Una función racional se lee en sus ceros, sus polos y el cociente de la división de polinomios.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un polo y un hueco en $x=a$?**
  Respuesta: En ambos $q(a)=0$ y $r$ no existe. En el polo, $a$ sigue siendo raíz del denominador después de simplificar y la curva se dispara; en el hueco, el factor $x-a$ se cancela y falta un solo punto.
- **¿Qué pasa con el signo de $r$ en un polo de orden 2?**
  Respuesta: No cambia: los dos lados van al mismo infinito, los dos a $+\infty$ o los dos a $-\infty$.
- **¿Cuál es la asíntota horizontal de $\dfrac{4x^3+x}{2x^3-7}$?**
  Respuesta: Los grados son iguales: $y=\frac42=2$.
- **¿Cuándo tiene una racional asíntota oblicua?**
  Respuesta: Cuando el grado del numerador es exactamente uno más que el del denominador; la recta es el cociente de la división.
- **¿Puede una gráfica cruzar su asíntota horizontal? ¿Y la vertical?**
  Respuesta: La horizontal sí, en los ceros del resto de la división; la vertical no, porque $x=a$ no está en el dominio.
- **¿Cuál es el rango de $\dfrac{2}{x-1}+3$?**
  Respuesta: Todos los reales salvo $3$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa de verdad «$f(x)\to\infty$ cuando $x\to a$», y por qué una racional «varía poco» donde el denominador no se anula?
   Pista: busca «definición épsilon-delta de límite» y «límites infinitos».
2. ¿Cómo se descompone una racional en fracciones simples y para qué sirve al integrar?
   Pista: busca «descomposición en fracciones parciales».
3. ¿Qué es una aproximación de Padé y por qué una racional puede aproximar mejor que un polinomio?
   Pista: busca «aproximante de Padé».
4. ¿Qué son los polos y los ceros de una función de transferencia en un filtro o en un sistema de control?
   Pista: busca «polos y ceros función de transferencia».
5. ¿Qué pasa con las racionales en los complejos: los polos son los únicos puntos malos?
   Pista: busca «función meromorfa».

## Para saber más

### Para saber más

- [Función racional](https://es.wikipedia.org/wiki/Funci%C3%B3n_racional) · la definición, los polos, los ceros y el comportamiento en el infinito, en español
- [Asíntota](https://es.wikipedia.org/wiki/As%C3%ADntota) · los tres tipos de asíntota y cómo se calculan, en español
- [Rational function](https://en.wikipedia.org/wiki/Rational_function) · las propiedades de las funciones racionales, con sus gráficas y su comportamiento en el infinito, en inglés
- [Padé approximant](https://en.wikipedia.org/wiki/Pad%C3%A9_approximant) · la aproximación de funciones con cocientes de polinomios, en inglés
- [Polinomios en SymPy](https://docs.sympy.org/latest/modules/polys/index.html) · div, cancel y el resto del módulo, en inglés
