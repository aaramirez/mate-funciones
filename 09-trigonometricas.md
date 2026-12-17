---
titulo: "Funciones trigonométricas"
curso: "Funciones"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-funciones/09-trigonometricas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones trigonométricas

*Una cabina de noria sube y baja mientras la rueda gira siempre igual. Su altura, medida en función del ángulo que ha girado, es el seno; su distancia al eje vertical, el coseno. De ese solo dibujo, el círculo de radio 1 recorrido con un hilo, salen los radianes, los valores exactos de los ángulos notables, la tangente y sus primas, las identidades y la gráfica que describe todo lo que vibra: el sonido, la corriente alterna y las ondas de radio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/09-trigonometricas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Radianes: medir ángulos con longitudes de arco

¿Por qué una vuelta mide 360? Por una costumbre de la astronomía babilónica, no por una razón matemática: 360 se reparte bien entre muchos divisores. Para que un ángulo sea el argumento de una función hace falta una medida que no dependa de ninguna costumbre. Existe, y se hace con un hilo: se toma un hilo tan largo como el radio de un círculo y se enrolla sobre el borde. El ángulo que ese hilo abre, visto desde el centro, es la unidad natural.

**Definición 9.1** (radián). Un ángulo con vértice en el centro de un círculo de radio $r$ abre un arco de longitud $s$. Su medida en **radianes** (*radians*) es

$$
\theta=\frac{s}{r}.\tag{9.1}
$$

Un **radián** es el ángulo cuyo arco mide exactamente un radio.

La razón $s/r$ no depende del tamaño del círculo: si se agranda el círculo al doble, el radio y el arco se duplican y el cociente no cambia. Por eso mide el ángulo y no el círculo. Una vuelta completa tiene un arco igual a la circunferencia, $s=2\pi r$, así que **mide $2\pi$ radianes**; media vuelta, $\pi$; un cuarto de vuelta, $\pi/2$. Un radián son $180/\pi\approx57{,}2958$ grados, y la conversión es una regla de tres:

$$
\theta_{\text{rad}}=\theta_{\text{grados}}\cdot\frac{\pi}{180}.\tag{9.2}
$$

*Diagrama: **Un radián y la tabla de conversión.** A la izquierda, un círculo de radio $r$ con el arco azul del mismo largo que el radio: el ángulo que abre es 1 radián, unos $57{,}3^\circ$. Debajo, un hilo recto de largo $r$ para compararlo. A la derecha, los ángulos más usados en grados, en radianes como múltiplo de $\pi$ y en decimales.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-1))

Ejemplo: $60^\circ=60\cdot\pi/180=\pi/3\approx1{,}047$ rad. Y la longitud de un arco sale de despejar: $s=r\theta$. En un círculo de radio $5$ cm, un ángulo de $2$ rad abre un arco de $10$ cm. Contraejemplo: «un arco de 3 cm» no es la medida de ningún ángulo, porque falta el radio: en un círculo de radio 3 cm es 1 rad, y en uno de 1 cm son 3 rad.

> **Laboratorio interactivo: Radianes con un hilo: enrolla un hilo de largo r sobre el círculo y mira cuántos caben en una vuelta**
>
> Elige cuántos hilos de largo $r$ enrollas sobre el borde (con el deslizador o arrastrando el punto naranja) y mueve el radio. Cada hilo está pintado de un color y la lectura dice cuántos radianes y cuántos grados son. Pulsa «Una vuelta» y mira que caben $2\pi\approx6{,}283$ hilos y sobra una fracción, sea cual sea el radio.
>
> Arrastra el punto naranja por el borde (o toca el círculo), o mueve el deslizador de hilos. Con el radio cambias el tamaño del círculo: mira que el número de hilos de una vuelta no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-lab-3

**Observación 9.2** (el radián no lleva unidad). Un radián es una longitud dividida entre otra longitud: es un número puro. Por eso $\operatorname{sen}1$ significa el seno del número $1$, y las funciones $\operatorname{sen}$ y $\cos$ de cualquier calculadora o lenguaje de programación (`math.sin` en Python) esperan radianes. Los grados son una unidad más, como los centímetros. En Cálculo en una variable se verá por qué los radianes son la medida que hace que la derivada del seno sea el coseno, sin factores raros ([Cálculo](https://aaramirez.github.io/mate-calculo/temario.html)).

Cuando el texto no dice «grados», todos los ángulos de este curso están en radianes.

## El círculo trigonométrico: seno y coseno como coordenadas

Una noria de radio 1 gira a velocidad constante, y su eje está en el origen. Una cabina parte del punto más a la derecha, $(1,0)$. Cuando ha recorrido un arco de longitud $\theta$ sobre la rueda, ¿a qué altura está y a qué distancia del eje vertical? Esas dos coordenadas son, por definición, el seno y el coseno.

**Definición 9.3** (seno y coseno). El **círculo trigonométrico** o **círculo unitario** (*unit circle*) es la circunferencia $x^2+y^2=1$, la del [capítulo 1](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html). Para cada $\theta\in\mathbb{R}$ sea $P(\theta)$ el punto al que se llega partiendo de $(1,0)$ y recorriendo sobre la circunferencia un arco de longitud $|\theta|$, en contra de las agujas del reloj si $\theta>0$ y a favor si $\theta<0$. El **coseno** (*cosine*) de $\theta$ es la coordenada $x$ de $P(\theta)$ y el **seno** (*sine*) es su coordenada $y$:

$$
P(\theta)=(\cos\theta,\ \operatorname{sen}\theta).\tag{9.3}
$$

Como el radio es 1, el arco mide lo mismo que el ángulo en radianes: $\theta$ es a la vez la longitud recorrida y el ángulo girado. Ejemplos: $P(0)=(1,0)$, $P(\pi/2)=(0,1)$, $P(\pi)=(-1,0)$, $P(-\pi/2)=(0,-1)$ y $P(2\pi)=(1,0)$, de donde $\operatorname{sen}(\pi/2)=1$ y $\cos\pi=-1$. Contraejemplo: ningún $\theta$ cumple $\cos\theta=2$, porque ningún punto del círculo tiene $x=2$. Así, $\operatorname{sen}$ y $\cos$ están definidas en todo $\mathbb{R}$ y tienen rango $[-1,1]$.

**Observación 9.4** (la trigonometría de los triángulos). Si $0<\theta<\pi/2$, el punto $P(\theta)$, su proyección sobre el eje $x$ y el origen forman un triángulo rectángulo de hipotenusa 1, con cateto adyacente $\cos\theta$ y opuesto $\operatorname{sen}\theta$. Es la regla de los triángulos, «seno = opuesto/hipotenusa», que el círculo extiende a ángulos mayores que un recto y a ángulos negativos.

*Diagrama: **Seno y coseno como coordenadas.** A la izquierda, el punto $P(\theta)$ en el círculo de radio 1: su ancho es $\cos\theta$ (rosa) y su altura es $\operatorname{sen}\theta$ (azul), y forman el triángulo rectángulo de hipotenusa 1. A la derecha, los cuatro **cuadrantes** (*quadrants*) con el signo de $(\cos\theta,\ \operatorname{sen}\theta)$ en cada uno: $(+,+)$, $(-,+)$, $(-,-)$ y $(+,-)$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-2))

Las simetrías del círculo dan las propiedades básicas, y cada una se ve como un espejo o un giro.

**Proposición 9.5** (propiedades básicas de seno y coseno). Para todo $\theta\in\mathbb{R}$:

1. **Vueltas:** $\operatorname{sen}(\theta+2\pi)=\operatorname{sen}\theta$ y $\cos(\theta+2\pi)=\cos\theta$.
2. **Paridad:** $\operatorname{sen}(-\theta)=-\operatorname{sen}\theta$ y $\cos(-\theta)=\cos\theta$.
3. **Media vuelta y suplemento:** $\operatorname{sen}(\theta+\pi)=-\operatorname{sen}\theta$, $\cos(\theta+\pi)=-\cos\theta$; y $\operatorname{sen}(\pi-\theta)=\operatorname{sen}\theta$, $\cos(\pi-\theta)=-\cos\theta$.
4. **Complemento:** $\operatorname{sen}(\pi/2-\theta)=\cos\theta$ y $\cos(\pi/2-\theta)=\operatorname{sen}\theta$.

La idea de la demostración: cada igualdad dice que cierta simetría del círculo, que conserva las longitudes de arco, lleva $P(\theta)$ a otro punto $P(\cdot)$.

**Demostración · [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades).** (1) Dar una vuelta de más devuelve al mismo punto. (2) El espejo en el eje $x$ fija $(1,0)$ y cambia el sentido de giro: lleva $P(\theta)$ a $P(-\theta)$, y cambia el signo de la $y$. (3) El giro de media vuelta lleva $P(\theta)$ al punto opuesto $P(\theta+\pi)=(-\cos\theta,-\operatorname{sen}\theta)$. El espejo en el eje $y$ lleva $(1,0)$ a $(-1,0)=P(\pi)$ y $P(\theta)$ al punto que está a distancia $\theta$ de $P(\pi)$ en sentido contrario, que es $P(\pi-\theta)=(-\cos\theta,\operatorname{sen}\theta)$. (4) El espejo en la recta $y=x$ intercambia las coordenadas, lleva $(1,0)$ a $(0,1)=P(\pi/2)$ y $P(\theta)$ a $P(\pi/2-\theta)$; por eso $\cos(\pi/2-\theta)=\operatorname{sen}\theta$ y $\operatorname{sen}(\pi/2-\theta)=\cos\theta$. $\blacksquare$

∎

Según el punto 2, el seno es **impar** y el coseno **par**, en el sentido del [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html) ([Definición 3.8](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-par-impar)). El punto 4 da un hecho de gráficas: $\cos x=\operatorname{sen}(x+\pi/2)$, porque $\operatorname{sen}(x+\pi/2)=\operatorname{sen}(\pi/2-(-x))=\cos(-x)=\cos x$. El coseno es el seno corrido $\pi/2$ hacia la izquierda.

*Diagrama: **El círculo se desenrolla.** A la izquierda, el círculo con puntos cada $30^\circ$. A la derecha, las gráficas de $\operatorname{sen}$ (azul) y $\cos$ (rosa) para $\theta$ de $0$ a $2\pi$. Las rayas horizontales llevan la altura de cada punto del círculo al valor correspondiente del seno. Se ve que el coseno es el seno corrido $\pi/2$ a la izquierda, y que después de $2\pi$ todo se repite.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-3))

Las gráficas dicen lo demás: $\operatorname{sen}\theta=0$ exactamente en $\theta=k\pi$ ($k$ entero), porque son los puntos del círculo con $y=0$; $\cos\theta=0$ en $\theta=\pi/2+k\pi$; el seno vale 1 en $\pi/2+2k\pi$ y $-1$ en $-\pi/2+2k\pi$. Y recuerdan al [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html): son las ondas que más se trasladan y se estiran en la familia $a\,f(b(x-c))+d$.

> **Laboratorio interactivo: El círculo que se desenrolla: un punto gira en el círculo unitario y su altura dibuja la gráfica del seno**
>
> Gira el punto con el deslizador, arrastrándolo por el círculo o con «Girar», que lo hace solo. A la derecha se dibuja la gráfica de $\theta$ contra la altura del punto, y con la opción «el ancho» contra el coseno. La lectura da $\theta$ en radianes y en grados, y las coordenadas del punto.
>
> Arrastra el punto naranja por el círculo (o toca el círculo donde quieras), usa el deslizador o pulsa «Girar». El punto puede dar hasta dos vueltas: la gráfica se repite.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-lab-1

Una nota para quien ya conoce los complejos: $\cos\theta+i\operatorname{sen}\theta$ es el número complejo de módulo 1 y argumento $\theta$, que se escribe $e^{i\theta}$, y es la misma idea con otro nombre ([forma polar en Sistemas numéricos](https://aaramirez.github.io/mate-numeros/11-forma-polar.html)).

## Ángulos notables

Los dibujantes usan dos escuadras: una con ángulos de $45^\circ$, $45^\circ$ y $90^\circ$ y otra de $30^\circ$, $60^\circ$ y $90^\circ$. Con ellas se trazan los **ángulos notables** (*special angles*), los cómodos, y esas dos formas son las que dan los valores exactos del seno y el coseno que conviene saber de memoria.

**Proposición 9.6** (valores de los ángulos notables)

$$
\begin{array}{c|ccccc}
\theta & 0 & \pi/6 & \pi/4 & \pi/3 & \pi/2\\\hline
\operatorname{sen}\theta & 0 & \tfrac12 & \tfrac{\sqrt2}2 & \tfrac{\sqrt3}2 & 1\\[2pt]
\cos\theta & 1 & \tfrac{\sqrt3}2 & \tfrac{\sqrt2}2 & \tfrac12 & 0
\end{array}\tag{9.4}
$$

La idea de la demostración: las dos escuadras, con hipotenusa 1.

**Demostración · [Proposición 9.6](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-notables).** Los valores en $0$ y $\pi/2$ ya se vieron. Para $\pi/4$: $P(\pi/4)$ queda en la recta $y=x$ (es su propio espejo, por el punto 4 de [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades)), así que $\cos=\operatorname{sen}=\ell$ con $2\ell^2=1$ y $\ell=\sqrt2/2$. Para $\pi/3$: el triángulo con vértices en el origen, en $(1,0)$ y en $P(\pi/3)$ tiene dos lados iguales a 1 y un ángulo de $\pi/3$ entre ellos, así que sus tres ángulos valen $\pi/3$ y es equilátero. La altura desde $P(\pi/3)$ cae en el punto medio del lado de $(0,0)$ a $(1,0)$, luego $\cos(\pi/3)=\tfrac12$ y, por Pitágoras, $\operatorname{sen}(\pi/3)=\sqrt{1-\tfrac14}=\tfrac{\sqrt3}2$. Para $\pi/6$ se usa el complemento: $\operatorname{sen}(\pi/6)=\cos(\pi/3)=\tfrac12$ y $\cos(\pi/6)=\operatorname{sen}(\pi/3)$. $\blacksquare$

∎

*Diagrama: **Las dos escuadras con hipotenusa 1.** A la izquierda, la mitad de un cuadrado de lado $\sqrt2/2$: los dos catetos valen $\sqrt2/2$ y la hipotenusa 1, lo que da el seno y el coseno de $45^\circ$. A la derecha, un triángulo equilátero de lado 1 cortado por su altura: queda un triángulo rectángulo con catetos $\tfrac12$ y $\tfrac{\sqrt3}2$, que da los valores de $30^\circ$ y $60^\circ$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-4))

Hay un truco para recordar la tabla: los senos de $0$, $\pi/6$, $\pi/4$, $\pi/3$ y $\pi/2$ son $\sqrt0/2,\sqrt1/2,\sqrt2/2,\sqrt3/2,\sqrt4/2$, y los cosenos, esa lista al revés. Los demás ángulos notables (múltiplos de $\pi/6$ y de $\pi/4$) se reducen a estos con las simetrías: se busca el ángulo agudo que forma $P(\theta)$ con el eje $x$ (el **ángulo de referencia**, *reference angle*) y se pone el signo del cuadrante.

*Diagrama: **Los 16 ángulos notables y sus coordenadas.** Los puntos del círculo en los múltiplos de $30^\circ$ y de $45^\circ$, rotulados en radianes y en grados. A la derecha, la tabla del primer cuadrante, de la que salen todos los demás cambiando el signo según el cuadrante: en el segundo cuadrante el coseno es negativo, en el tercero lo son los dos y en el cuarto lo es el seno.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-5))

**Ejemplo 9.7** (reducir al primer cuadrante). $\cos\tfrac{7\pi}6=\cos(\tfrac\pi6+\pi)=-\cos\tfrac\pi6=-\tfrac{\sqrt3}2$, por el punto 3 de [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades). Y $\operatorname{sen}(-\tfrac{3\pi}4)=-\operatorname{sen}\tfrac{3\pi}4=-\operatorname{sen}(\pi-\tfrac\pi4)=-\operatorname{sen}\tfrac\pi4=-\tfrac{\sqrt2}2$. No todos los ángulos tienen un valor tan simple: $\operatorname{sen}20^\circ$ no se escribe solo con raíces cuadradas, y para él se usa una calculadora.

> **Laboratorio interactivo: Ángulos notables: ubica 30°, 45°, 60° y sus múltiplos en el círculo y lee su seno y coseno; el laboratorio lleva la cuenta de aciertos**
>
> Hay dos modos. En «Ubica el ángulo», el laboratorio dicta un ángulo notable y tú lo marcas en el círculo (con el dedo o con el deslizador de pasos de $15^\circ$). En «Lee seno y coseno», marca un punto y eliges su seno y su coseno exactos. En los dos, el marcador cuenta aciertos e intentos, y cada error se explica con el ángulo de referencia.
>
> En el primer modo, toca o arrastra sobre el círculo (se pega al múltiplo de 15° más cercano) o usa el deslizador. En el segundo, elige los valores exactos de las dos listas.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-lab-4

## Tangente, cotangente, secante y cosecante

Imagina una linterna en el origen que apunta en la dirección $\theta$ y una pared vertical en $x=1$. El punto iluminado en la pared está a cierta altura. Esa altura es la tangente. Cuando la linterna apunta casi vertical, el punto sube sin límite; cuando apunta exactamente en vertical, ya no toca la pared.

**Definición 9.8** (las otras cuatro funciones). Las funciones **tangente**, **cotangente**, **secante** y **cosecante** (*tangent*, *cotangent*, *secant*, *cosecant*) son

$$
\tan\theta=\frac{\operatorname{sen}\theta}{\cos\theta},\quad
\cot\theta=\frac{\cos\theta}{\operatorname{sen}\theta},\quad
\sec\theta=\frac1{\cos\theta},\quad
\csc\theta=\frac1{\operatorname{sen}\theta},\tag{9.5}
$$

definidas donde el denominador no es cero: $\tan$ y $\sec$ para $\theta\ne\pi/2+k\pi$, y $\cot$ y $\csc$ para $\theta\ne k\pi$.

Ejemplo: $\tan(\pi/4)=1$, porque seno y coseno valen lo mismo, y $\tan(\pi/3)=\sqrt3$. Contraejemplo: $\tan(\pi/2)$ no existe, porque $\cos(\pi/2)=0$. (Una calculadora que da un número enorme para «tan(π/2)» no contradice esto: el π que le escribiste no es exactamente $\pi/2$.)

**Proposición 9.9** (la tangente como altura sobre x = 1). Si $\cos\theta\ne0$, la recta que pasa por el origen y por $P(\theta)$ corta a la recta $x=1$ en el punto $(1,\tan\theta)$. Por lo tanto $\tan\theta$ es la **pendiente** de esa recta.

**Demostración · [Proposición 9.9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-tan-sombra).** Los puntos de la recta son $t\,(\cos\theta,\operatorname{sen}\theta)$. La coordenada $x$ vale 1 cuando $t=1/\cos\theta$, y allí la $y$ vale $\operatorname{sen}\theta/\cos\theta$. $\blacksquare$

∎

*Diagrama: **La tangente como sombra.** A la izquierda, el círculo, el rayo en $\theta=50^\circ$ y la recta vertical $x=1$. El tramo azul entre $(1,0)$ y el punto donde el rayo toca la recta mide $\tan\theta\approx1{,}19$. A la derecha, la gráfica de $\tan$ entre $-\pi$ y $\pi$ con sus asíntotas verticales en $\pm\pi/2$; el punto verde es la misma sombra.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-6))

De la proposición salen las propiedades de la gráfica. Como $P(\theta+\pi)=-P(\theta)$, el rayo es el mismo y $\tan(\theta+\pi)=\tan\theta$: la tangente se repite cada $\pi$, no cada $2\pi$. Es impar, porque seno es impar y coseno es par. Su rango es todo $\mathbb{R}$: para cada pendiente $m$, la recta $y=mx$ corta a $x=1$ en $(1,m)$. Y cerca de $\pi/2$ se dispara: $\tan(\pi/2-0{,}1)\approx9{,}97$, $\tan(\pi/2-0{,}01)\approx100{,}0$ y $\tan(\pi/2-0{,}001)\approx1\,000{,}0$. Se puede escribir «$\tan\theta\to\infty$ cuando $\theta\to(\pi/2)^-$» como abreviatura de esa tabla; el significado preciso es tema de Cálculo en una variable.

La secante y la cosecante son recíprocos, y valen las reglas del [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html) ([Proposición 3.18](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-recip)): tienen el signo de la función de la que vienen, tienen asíntotas donde esa se anula y nunca entran en $(-1,1)$.

*Diagrama: **Las seis funciones de un vistazo.** Una fila por función: su miniatura, su definición con el círculo, su dominio, su rango, su periodo y su paridad. Seno y coseno viven en todo $\mathbb{R}$ y quedan entre $-1$ y $1$; tangente y cotangente cubren todos los reales y se repiten cada $\pi$; secante y cosecante son los recíprocos de coseno y seno y no entran en $(-1,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-7))

> **Laboratorio interactivo: La tangente como sombra: gira el ángulo y mira la tangente como el segmento sobre la recta x = 1, que se dispara cerca de π/2**
>
> Gira el rayo con el deslizador o arrastrándolo. El segmento azul sobre $x=1$ es $\tan\theta$ y el punto verde de la gráfica lo copia. Los botones llevan $\theta$ a $\pi/2-0{,}1$, $\pi/2-0{,}01$ y $\pi/2-0{,}001$ para ver cómo se dispara, y a $\pi/2$ exacto, donde el rayo es paralelo a la pared y no hay sombra.
>
> Arrastra el punto naranja por el círculo (o toca el círculo donde quieras) o usa el deslizador. Cuando el rayo apunta hacia la izquierda, la sombra se mide prolongando el rayo hacia atrás, en la recta punteada.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-lab-5

Las seis funciones no son independientes: la sección siguiente muestra que $1+\tan^2\theta=\sec^2\theta$ y $1+\cot^2\theta=\csc^2\theta$, y que con una de ellas y el cuadrante se obtienen las otras cinco.

## Identidades: pitagórica, suma de ángulos, ángulo doble

Una **identidad** (*identity*) es una igualdad que vale para todos los valores donde las dos partes existen. A diferencia de una ecuación, no se resuelve: se demuestra. Tres alcanzan para casi todo.

**Teorema 9.10** (identidad pitagórica). Para todo $\theta\in\mathbb{R}$,

$$
\operatorname{sen}^2\theta+\cos^2\theta=1.\tag{9.6}
$$

(Es la **identidad pitagórica**, *Pythagorean identity*; aquí $\operatorname{sen}^2\theta$ es $(\operatorname{sen}\theta)^2$.) Dividiendo entre $\cos^2\theta$ y entre $\operatorname{sen}^2\theta$, donde existan, $1+\tan^2\theta=\sec^2\theta$ y $1+\cot^2\theta=\csc^2\theta$.

**Demostración · [Teorema 9.10](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-pitagorica).** $P(\theta)=(\cos\theta,\operatorname{sen}\theta)$ está en el círculo $x^2+y^2=1$. Dividiendo la igualdad entre $\cos^2\theta$ (si $\cos\theta\ne0$) queda $\tan^2\theta+1=\sec^2\theta$, y entre $\operatorname{sen}^2\theta$ (si $\operatorname{sen}\theta\ne0$), $1+\cot^2\theta=\csc^2\theta$. $\blacksquare$

∎

Con ella, de un solo dato se obtienen los demás. Si $\operatorname{sen}\theta=\tfrac35$ y $\theta$ está en el segundo cuadrante, $\cos^2\theta=1-\tfrac9{25}=\tfrac{16}{25}$, y como el coseno es negativo allí, $\cos\theta=-\tfrac45$ y $\tan\theta=-\tfrac34$. La identidad sola deja dos opciones, $\pm\tfrac45$; el cuadrante elige una.

**Teorema 9.11** (seno y coseno de una suma). Para todos $\alpha,\beta\in\mathbb{R}$,

$$
\begin{aligned}
\operatorname{sen}(\alpha\pm\beta)&=\operatorname{sen}\alpha\cos\beta\pm\cos\alpha\operatorname{sen}\beta,\\
\cos(\alpha\pm\beta)&=\cos\alpha\cos\beta\mp\operatorname{sen}\alpha\operatorname{sen}\beta.
\end{aligned}\tag{9.7}
$$

La idea de la demostración: la distancia entre dos puntos del círculo no cambia si se gira todo el círculo, y se puede calcular de dos maneras.

**Demostración · [Teorema 9.11](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-suma).** Sean $A=P(\alpha)$ y $B=P(\beta)$. Su distancia al cuadrado, con las coordenadas, es $(\cos\alpha-\cos\beta)^2+(\operatorname{sen}\alpha-\operatorname{sen}\beta)^2$, que por la [Teorema 9.10](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-pitagorica) vale $2-2(\cos\alpha\cos\beta+\operatorname{sen}\alpha\operatorname{sen}\beta)$. Por otra parte, un giro de ángulo $-\beta$ alrededor del origen lleva $B$ a $(1,0)$ y $A$ a $P(\alpha-\beta)$, sin cambiar la distancia, que ahora es $(\cos(\alpha-\beta)-1)^2+\operatorname{sen}^2(\alpha-\beta)=2-2\cos(\alpha-\beta)$. Igualando, $\cos(\alpha-\beta)=\cos\alpha\cos\beta+\operatorname{sen}\alpha\operatorname{sen}\beta$. Cambiando $\beta$ por $-\beta$ (coseno par, seno impar) sale el coseno de la suma. Para el seno, por el complemento: $\operatorname{sen}(\alpha+\beta)=\cos\big((\tfrac\pi2-\alpha)-\beta\big)=\cos(\tfrac\pi2-\alpha)\cos\beta+\operatorname{sen}(\tfrac\pi2-\alpha)\operatorname{sen}\beta=\operatorname{sen}\alpha\cos\beta+\cos\alpha\operatorname{sen}\beta$, y cambiando $\beta$ por $-\beta$ sale la resta. $\blacksquare$

∎

Fíjate en lo que **no** dice: $\operatorname{sen}(\alpha+\beta)$ no es $\operatorname{sen}\alpha+\operatorname{sen}\beta$. Con $\alpha=\beta=\pi/6$: $\operatorname{sen}(\pi/3)=\tfrac{\sqrt3}2\approx0{,}866$, pero $\tfrac12+\tfrac12=1$. Los complejos dan otra demostración en una línea, multiplicando $e^{i\alpha}\cdot e^{i\beta}$ ([capítulo 11 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/11-forma-polar.html)).

*Diagrama: **Por qué $\operatorname{sen}(\alpha+\beta)=\operatorname{sen}\alpha\cos\beta+\cos\alpha\operatorname{sen}\beta$.** Arriba, el triángulo de hipotenusa 1 y ángulo $\beta$, con catetos $\cos\beta$ y $\operatorname{sen}\beta$, se gira $\alpha$ y se apoya en el rayo de ángulo $\alpha$. La altura de $P(\alpha+\beta)$ es la del punto $Q$ (azul, $\cos\beta\operatorname{sen}\alpha$) más lo que sube el cateto girado (rosa, $\operatorname{sen}\beta\cos\alpha$). Abajo, la cadena de identidades: la pitagórica sale del círculo, la suma de la pitagórica y el complemento, y el ángulo doble y el ángulo mitad de la suma.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-8))

> **Laboratorio interactivo: Suma de ángulos con triángulos: arrastra α y β y mira cómo los triángulos rotados arman sen(α + β) = sen α cos β + cos α sen β**
>
> Arrastra los puntos naranjas, o usa los deslizadores de $\alpha$ y $\beta$. El triángulo de ángulo $\beta$ se gira $\alpha$ y se apoya en el rayo de $\alpha$. La altura de $P(\alpha+\beta)$ se parte en dos tramos, y la lectura comprueba con números que suman $\operatorname{sen}(\alpha+\beta)$. Con la opción «coseno» se hace lo mismo con la distancia al eje $y$, y aparece la resta.
>
> Arrastra el punto naranja del rayo (cambia α) o el punto P (cambia β), o usa los deslizadores. El triángulo con ángulo β se gira α y se apoya en el rayo.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-lab-6

De la suma sale la del **ángulo doble** (*double-angle formula*), poniendo $\beta=\alpha$.

**Corolario 9.12** (ángulo doble y ángulo mitad)

$$
\operatorname{sen}2\theta=2\operatorname{sen}\theta\cos\theta,\qquad
\cos2\theta=\cos^2\theta-\operatorname{sen}^2\theta=2\cos^2\theta-1=1-2\operatorname{sen}^2\theta.\tag{9.8}
$$

Despejando salen las del **ángulo mitad** (*half-angle formulas*): $\operatorname{sen}^2\theta=\tfrac{1-\cos2\theta}2$ y $\cos^2\theta=\tfrac{1+\cos2\theta}2$.

**Demostración · [Corolario 9.12](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-doble).** Con $\alpha=\beta=\theta$ en [Teorema 9.11](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-suma). Las otras dos formas del coseno salen de reemplazar $\operatorname{sen}^2\theta=1-\cos^2\theta$ o $\cos^2\theta=1-\operatorname{sen}^2\theta$ con la [Teorema 9.10](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-pitagorica). $\blacksquare$

∎

**Ejemplo 9.13** (valores exactos fuera de la tabla). $\tfrac\pi{12}=\tfrac\pi3-\tfrac\pi4$ (es $15^\circ$), así que $\cos\tfrac\pi{12}=\cos\tfrac\pi3\cos\tfrac\pi4+\operatorname{sen}\tfrac\pi3\operatorname{sen}\tfrac\pi4=\tfrac12\cdot\tfrac{\sqrt2}2+\tfrac{\sqrt3}2\cdot\tfrac{\sqrt2}2=\tfrac{\sqrt2+\sqrt6}4\approx0{,}9659$. Y si $\operatorname{sen}\theta=\tfrac35$ en el segundo cuadrante, $\cos\theta=-\tfrac45$ y $\operatorname{sen}2\theta=2\cdot\tfrac35\cdot(-\tfrac45)=-\tfrac{24}{25}$, $\cos2\theta=\tfrac{16}{25}-\tfrac9{25}=\tfrac7{25}$.

## Periodicidad y la sinusoide a·sen(bx + c) + d: amplitud, frecuencia y fase

Lo que se repite se llama periódico: el día y la noche, los latidos, una nota sostenida en un violín. Una función es periódica si su gráfica es un patrón que se copia una y otra vez a lo largo del eje.

**Definición 9.14** (función periódica). Una función $f$ es **periódica** (*periodic*) de **periodo** $T>0$ si $f(x+T)=f(x)$ para todo $x$ de su dominio (y $x+T$ también está en él). El menor periodo positivo, si existe, es el **periodo fundamental** (*fundamental period*).

Ejemplos: $\operatorname{sen}$ y $\cos$ tienen periodo $2\pi$, que es el fundamental (por [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades), punto 1; ningún número menor lleva $P(\theta)$ a sí mismo para todo $\theta$) y $\tan$ tiene periodo $\pi$. También $4\pi$ es un periodo del seno, pero no el fundamental. Contraejemplos: $f(x)=x$ no es periódica, y la función constante $1$ lo es con **todo** $T>0$ y no tiene periodo fundamental.

Ahora las ondas. La gráfica de $\operatorname{sen}x$ es el molde, y el [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html) enseñó cómo se estira y se corre un molde con la familia $a\,f(b(x-c))+d$. Para el seno se acostumbra escribirla sin factorizar $b$, como $a\operatorname{sen}(bx+c)+d$, y entonces la $c$ ya no es el **corrimiento** (*shift*):

**Proposición 9.15** (amplitud, periodo, fase y línea media). Sea $g(x)=a\operatorname{sen}(bx+c)+d$ con $a\ne0$ y $b>0$. Como $bx+c=b\big(x-(-c/b)\big)$, es la familia del [Definición 3.12](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-familia) con corrimiento horizontal $-c/b$ (y $b$ de la familia igual a $b$). Entonces:

1. La **amplitud** (*amplitude*) es $|a|$, la **línea media** (*midline*) es $y=d$ y el rango es $[d-|a|,\ d+|a|]$.
2. El periodo fundamental es $T=2\pi/b$, y la **frecuencia** (*frequency*), el número de ciclos por unidad de $x$, es $1/T=b/(2\pi)$. El número $b$ es la **frecuencia angular** (*angular frequency*).
3. El corrimiento horizontal es $-c/b$; el número $c$ es la **fase** (*phase*), en radianes. Con $c>0$ la onda se adelanta (corre a la izquierda).

**Demostración · [Proposición 9.15](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-sinusoide).** (1) $\operatorname{sen}$ toma todos los valores de $[-1,1]$, y multiplicar por $a$ y sumar $d$ los lleva a $[d-|a|,d+|a|]$. (3) Es el [Proposición 3.13](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-punto-familia) con corrimiento $-c/b$. (2) $g(x+T)=g(x)$ para todo $x$ equivale a $\operatorname{sen}(u+bT)=\operatorname{sen}u$ para todo $u$. Con $u=\pi/2$ esto da $\cos(bT)=1$, así que $bT=2\pi k$ con $k$ entero; el menor $T>0$ es $2\pi/b$ (con $k=1$), y ese $T$ sirve para todo $u$ por el punto 1 de [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades). $\blacksquare$

∎

*Diagrama: **Anatomía de $g(x)=2\operatorname{sen}(2x-\pi/2)+1$.** La gráfica de $g$ (azul), con $\operatorname{sen}x$ en gris punteado como molde. La línea media $y=1$ (rayas), la amplitud $|a|=2$ entre la línea media y un máximo, el periodo $T=2\pi/b=\pi$ entre dos mínimos y el corrimiento $-c/b=\pi/4$ que lleva el comienzo del ciclo (punto verde) desde el origen. A la derecha, qué hace cada letra.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-diagrama-9))

**Ejemplo 9.16** (una temperatura que sube y baja). En un día de verano, la temperatura oscila entre 16 °C a las 3 h y 28 °C a las 15 h. La línea media es $d=22$ y la amplitud $a=6$; el periodo es $T=24$, así que $b=2\pi/24=\pi/12$. El máximo debe caer en $t=15$: $\tfrac\pi{12}\cdot15+c=\tfrac\pi2$ da $c=\tfrac\pi2-\tfrac{5\pi}4=-\tfrac{3\pi}4$. El modelo es $T(t)=22+6\operatorname{sen}\big(\tfrac{\pi t}{12}-\tfrac{3\pi}4\big)$, con corrimiento $-c/b=9$ h: es el seno que arranca a las 9 de la mañana, justo a mitad de camino entre el mínimo y el máximo.

El sonido es el ejemplo más claro. La nota «la» de un diapasón, a 440 ciclos por segundo (440 Hz), es una sinusoide $\operatorname{sen}(2\pi\cdot440\,t)$ de periodo $1/440$ s. Una onda de radio lleva una sinusoide (la portadora) cuya amplitud o frecuencia se modifica para llevar la información, y la corriente alterna de una red de 50 o 60 Hz tiene la misma forma.

¿Qué pasa si se suman dos sinusoides? Del teorema de la suma sale el producto: sumando $\operatorname{sen}(u+v)$ y $\operatorname{sen}(u-v)$ desaparecen los términos de $\cos u\operatorname{sen}v$ y queda

$$
\operatorname{sen}(u+v)+\operatorname{sen}(u-v)=2\operatorname{sen}u\cos v.\tag{9.9}
$$

Con $u=1{,}05x$ y $v=0{,}05x$: $\operatorname{sen}x+\operatorname{sen}(1{,}1x)=2\cos(0{,}05x)\operatorname{sen}(1{,}05x)$. Es una onda rápida (frecuencia angular $1{,}05$) multiplicada por una lenta, $2\cos(0{,}05x)$, que hace de **envolvente** (*envelope*): la onda se hincha y se apaga con periodo $2\pi/0{,}1\approx62{,}8$. Es un **batido** (*beat*). Dos diapasones de 440 y 442 Hz suenan juntos como un solo tono que sube y baja de volumen 2 veces por segundo, y así se afina a oído.

> **Laboratorio interactivo: Sinusoides: mueve amplitud, frecuencia y fase y suma dos ondas para ver batidos**
>
> Con una sola onda, mueve $a$, $b$, $c$ y $d$ (o arrastra el punto naranja, que lleva un máximo) y mira la línea media, la amplitud, el periodo y el corrimiento $-c/b$. Con la opción de dos ondas se suman y aparece la envolvente: el botón «Batido» deja $\operatorname{sen}x+\operatorname{sen}1{,}1x$ en una ventana ancha, y con frecuencias muy distintas la suma ya no se ve como una sola onda.
>
> Arrastra el punto naranja (un máximo si a es positiva): su altura mueve a y su posición mueve c. Los deslizadores controlan todo y sirven con el teclado.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#09-lab-2

### Práctica (en la terminal): Identidades con SymPy y batidos con NumPy

Vas a verificar identidades con SymPy, a sacar valores exactos y a dibujar la suma de $\operatorname{sen}x$ y $\operatorname{sen}1{,}1x$ con su envolvente. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno e instala lo que falte.

```
# Windows
mkdir $HOME\funciones
cd $HOME\funciones
python -m venv .venv
.venv\Scripts\activate
pip install numpy sympy matplotlib

# macOS y Linux
mkdir -p ~/funciones
cd ~/funciones
python3 -m venv .venv
source .venv/bin/activate
pip install numpy sympy matplotlib
```

1. Guarda este programa como `trigonometria.py` dentro de `funciones`.

```
"""Identidades trigonométricas con SymPy y un batido con NumPy.

Uso: python trigonometria.py
"""
import matplotlib
matplotlib.use("Agg")  # guarda la imagen en un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np
from sympy import Symbol, cos, expand_trig, pi, sin, simplify, trigsimp

x, a, b = Symbol("x"), Symbol("a"), Symbol("b")

# 1. SymPy expande y simplifica identidades
print("sen(a + b)     =", expand_trig(sin(a + b)))
print("cos(2a)        =", expand_trig(cos(2 * a)))
print("sen^2 + cos^2  =", trigsimp(sin(x) ** 2 + cos(x) ** 2))
print("sen^4 - cos^4  =", simplify(sin(x) ** 4 - cos(x) ** 4))

# 2. Valores exactos, también fuera de la tabla
print("cos(pi/12)     =", cos(pi / 12))
print("sen(7*pi/6)    =", sin(7 * pi / 6))

# 3. Un batido: sen(x) + sen(1.1 x) = 2 cos(0.05 x) sen(1.05 x)
t = np.linspace(0, 200, 4000)
suma = np.sin(t) + np.sin(1.1 * t)
producto = 2 * np.cos(0.05 * t) * np.sin(1.05 * t)
envolvente = 2 * np.abs(np.cos(0.05 * t))
print("diferencia máxima entre la suma y el producto:", np.max(np.abs(suma - producto)))
print("amplitud máxima de la suma:", round(float(suma.max()), 3))

plt.figure(figsize=(9, 3))
plt.plot(t, suma, linewidth=1, label="sen x + sen 1,1x")
plt.plot(t, envolvente, "--", color="gray", label="envolvente")
plt.plot(t, -envolvente, "--", color="gray")
plt.xlabel("x")
plt.legend(loc="upper right")
plt.tight_layout()
plt.savefig("batido.png", dpi=120)
print("figura guardada en batido.png")
```

2. Córrelo:

```
# Windows
python trigonometria.py

# macOS y Linux
python3 trigonometria.py
```

En esta máquina, la salida fue:

```
sen(a + b)     = sin(a)*cos(b) + sin(b)*cos(a)
cos(2a)        = 2*cos(a)**2 - 1
sen^2 + cos^2  = 1
sen^4 - cos^4  = -cos(2*x)
cos(pi/12)     = sqrt(2)/4 + sqrt(6)/4
sen(7*pi/6)    = -1/2
diferencia máxima entre la suma y el producto: 2.842170943040401e-14
amplitud máxima de la suma: 1.994
figura guardada en batido.png
```

3. Abre `batido.png`. También puedes ver la suma en [GeoGebra](https://www.geogebra.org/calculator) escribiendo `f(x) = sin(x) + sin(1.1 x)` y `g(x) = 2 abs(cos(0.05 x))`.

**Qué observar:** SymPy reproduce las fórmulas del [Teorema 9.11](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-suma) y del [Corolario 9.12](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-doble) sin que las escribas, y devuelve $\cos\frac\pi{12}=\frac{\sqrt6+\sqrt2}4$, el valor del [Ejemplo 9.13](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-ej-pi12). Además, `trigsimp` y `simplify` llevan $\operatorname{sen}^4x-\cos^4x$ a $-\cos2x$. La diferencia entre la suma y el producto es del orden de $10^{-14}$, puro error de redondeo: son la misma función. La figura muestra dos frecuencias cercanas: una onda rápida encerrada en una envolvente lenta que se anula cerca de $x\approx31{,}4$, $94{,}2$ y $157{,}1$ y llega a 2 en $x=0$, $62{,}8$ y $125{,}7$ (la muestra da $1{,}994$ porque no cae justo en el pico).

## Las series de Fourier están en Ecuaciones en derivadas parciales

La suma de ondas es más poderosa de lo que parece: casi cualquier señal periódica, hasta una onda cuadrada con esquinas, se puede escribir como una suma de sinusoides de frecuencias $b$, $2b$, $3b$, … con amplitudes bien elegidas, por ejemplo $\tfrac4\pi\big(\operatorname{sen}x+\tfrac13\operatorname{sen}3x+\tfrac15\operatorname{sen}5x+\cdots\big)$ para la cuadrada de altura $\pm1$. Esa **serie de Fourier** (*Fourier series*) es el puente entre las sinusoides de este capítulo y el análisis de señales; no se desarrolla aquí: está en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html). Lo que sí queda de este capítulo es lo necesario para entenderla: cada sinusoide es una amplitud, una frecuencia y una fase.

Las inversas de estas funciones, $\operatorname{arcsen}$, $\arccos$ y $\arctan$, y las ecuaciones trigonométricas se ven en el [capítulo 10](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html): ahí se explica por qué hay que restringir el dominio para poder invertir.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Pasa a radianes $135^\circ$ y $300^\circ$, y a grados $\tfrac{5\pi}6$ y $\tfrac{7\pi}4$. Después calcula la longitud del arco que abre un ángulo de $2{,}5$ rad en un círculo de radio $4$ cm.

**Pista.** Multiplica por $\pi/180$ para pasar a radianes, y por $180/\pi$ para volver. El arco es $s=r\theta$.

**Solución.** $135^\circ=\tfrac{135\pi}{180}=\tfrac{3\pi}4$ y $300^\circ=\tfrac{5\pi}3$. $\tfrac{5\pi}6=150^\circ$ y $\tfrac{7\pi}4=315^\circ$. El arco mide $4\cdot2{,}5=10$ cm.

**Ejercicio 9.2** ★☆☆. Da el valor exacto de $\operatorname{sen}\tfrac{7\pi}6$, $\cos\tfrac{5\pi}4$, $\operatorname{sen}(-\tfrac\pi3)$ y $\cos\tfrac{11\pi}6$.

**Pista.** Busca el ángulo agudo que forma cada punto con el eje $x$ y pon el signo según el cuadrante.

**Solución.** $\operatorname{sen}\tfrac{7\pi}6=-\tfrac12$ (tercer cuadrante, referencia $\tfrac\pi6$); $\cos\tfrac{5\pi}4=-\tfrac{\sqrt2}2$; $\operatorname{sen}(-\tfrac\pi3)=-\tfrac{\sqrt3}2$ (el seno es impar); $\cos\tfrac{11\pi}6=\tfrac{\sqrt3}2$ (cuarto cuadrante, referencia $\tfrac\pi6$, coseno positivo).

**Ejercicio 9.3** ★☆☆. Si $\cos\theta=\tfrac45$ y $\theta$ está en el cuarto cuadrante, halla $\operatorname{sen}\theta$, $\tan\theta$ y $\sec\theta$.

**Pista.** Usa la identidad pitagórica y decide el signo con el cuadrante.

**Solución.** $\operatorname{sen}^2\theta=1-\tfrac{16}{25}=\tfrac9{25}$, y en el cuarto cuadrante el seno es negativo: $\operatorname{sen}\theta=-\tfrac35$. Entonces $\tan\theta=-\tfrac34$ y $\sec\theta=\tfrac54$.

**Ejercicio 9.4** ★★☆. Demuestra que $\dfrac{\operatorname{sen}\theta}{1+\cos\theta}+\dfrac{1+\cos\theta}{\operatorname{sen}\theta}=\dfrac2{\operatorname{sen}\theta}$ donde las dos partes existen.

**Pista.** Suma las fracciones con denominador común y reconoce $\operatorname{sen}^2\theta+\cos^2\theta$ en el numerador.

**Solución.** El numerador es $\operatorname{sen}^2\theta+(1+\cos\theta)^2=\operatorname{sen}^2\theta+1+2\cos\theta+\cos^2\theta=2+2\cos\theta=2(1+\cos\theta)$. El denominador es $\operatorname{sen}\theta\,(1+\cos\theta)$. Se cancela $1+\cos\theta$ (distinto de cero donde la expresión existe) y queda $\dfrac2{\operatorname{sen}\theta}$.

**Ejercicio 9.5** ★★☆. Calcula $\operatorname{sen}\tfrac\pi{12}$ y $\cos\tfrac\pi{12}$ y deduce que $\tan\tfrac\pi{12}=2-\sqrt3$.

**Pista.** $\tfrac\pi{12}=\tfrac\pi4-\tfrac\pi6$. Para la tangente, divide y racionaliza el denominador.

**Solución.** $\operatorname{sen}\tfrac\pi{12}=\tfrac{\sqrt2}2\cdot\tfrac{\sqrt3}2-\tfrac{\sqrt2}2\cdot\tfrac12=\tfrac{\sqrt6-\sqrt2}4$ y $\cos\tfrac\pi{12}=\tfrac{\sqrt6+\sqrt2}4$. Entonces $\tan\tfrac\pi{12}=\tfrac{\sqrt6-\sqrt2}{\sqrt6+\sqrt2}=\tfrac{(\sqrt6-\sqrt2)^2}{6-2}=\tfrac{8-2\sqrt{12}}4=2-\sqrt3\approx0{,}268$.

**Ejercicio 9.6** ★★☆. Una señal tiene amplitud 3, periodo $0{,}5$ s y línea media $1$, y cruza la línea media subiendo en $t=0{,}1$ s. Escribe $g(t)=a\operatorname{sen}(bt+c)+d$, da su frecuencia y su valor máximo.

**Pista.** Cruzar la línea media subiendo es el comienzo de un ciclo del seno: el corrimiento $-c/b$ es $0{,}1$.

**Solución.** $a=3$, $d=1$, $b=2\pi/0{,}5=4\pi$. Como $-c/b=0{,}1$, $c=-0{,}4\pi$. Entonces $g(t)=3\operatorname{sen}(4\pi t-0{,}4\pi)+1$. La frecuencia es $1/0{,}5=2$ Hz y el máximo, $d+a=4$.

**Ejercicio 9.7** ★★★. Demuestra que $\operatorname{sen}x+\cos x=\sqrt2\operatorname{sen}(x+\tfrac\pi4)$ y deduce el rango de $\operatorname{sen}x+\cos x$. Generaliza: $A\operatorname{sen}x+B\cos x=R\operatorname{sen}(x+\varphi)$ con $R=\sqrt{A^2+B^2}$.

**Pista.** Desarrolla $\sqrt2\operatorname{sen}(x+\tfrac\pi4)$ con la suma de ángulos. Para el caso general, escribe $A=R\cos\varphi$ y $B=R\operatorname{sen}\varphi$.

**Solución.** $\sqrt2\operatorname{sen}(x+\tfrac\pi4)=\sqrt2(\operatorname{sen}x\cos\tfrac\pi4+\cos x\operatorname{sen}\tfrac\pi4)=\sqrt2\cdot\tfrac{\sqrt2}2(\operatorname{sen}x+\cos x)$, que es $\operatorname{sen}x+\cos x$. Como $\operatorname{sen}(x+\tfrac\pi4)$ recorre $[-1,1]$, el rango es $[-\sqrt2,\sqrt2]$. En general, si $(A,B)\ne(0,0)$, existe $\varphi$ con $A=R\cos\varphi$ y $B=R\operatorname{sen}\varphi$ (es el punto $(A,B)/R$ del círculo), y entonces $R\operatorname{sen}(x+\varphi)=R\operatorname{sen}x\cos\varphi+R\cos x\operatorname{sen}\varphi=A\operatorname{sen}x+B\cos x$. La suma de dos ondas de la misma frecuencia es otra onda de esa frecuencia.

**Ejercicio 9.8** ★★★. Demuestra que $\operatorname{sen}3\theta=3\operatorname{sen}\theta-4\operatorname{sen}^3\theta$.

**Pista.** Escribe $3\theta=2\theta+\theta$, aplica la suma y después el ángulo doble, y deja todo en función de $\operatorname{sen}\theta$.

**Solución.** $\operatorname{sen}3\theta=\operatorname{sen}2\theta\cos\theta+\cos2\theta\operatorname{sen}\theta=2\operatorname{sen}\theta\cos^2\theta+(1-2\operatorname{sen}^2\theta)\operatorname{sen}\theta=2\operatorname{sen}\theta(1-\operatorname{sen}^2\theta)+\operatorname{sen}\theta-2\operatorname{sen}^3\theta=3\operatorname{sen}\theta-4\operatorname{sen}^3\theta$.

## Con la IA

### Prompt para la IA: Practicar ángulos notables sin calculadora

```
Dame, de a uno, ángulos como $\frac{5\pi}{4}$, $-\frac{2\pi}{3}$ o $\frac{11\pi}{6}$. Para cada uno espera que yo diga el cuadrante, el ángulo de referencia y los valores exactos de seno, coseno y tangente. Corrígeme y, si me equivoco en un signo, explícamelo con el círculo y no con una regla de memoria.
```

### Prompt para la IA: Revisar mi demostración de una identidad

```
Voy a pasarte una identidad trigonométrica y mi demostración, paso a paso. No me la resuelvas: dime en qué paso aplico mal una identidad, si dividí entre algo que podía valer cero y para qué valores de $\theta$ la igualdad no tiene sentido. Después dame otra identidad parecida para que la demuestre yo.
```

## La idea clave

Seno y coseno son las coordenadas de un punto que recorre el círculo de radio 1, y el ángulo es la longitud del arco recorrido: eso es un radián. De esa definición salen sus valores exactos en los ángulos notables, la paridad, el periodo $2\pi$ y la identidad $\operatorname{sen}^2+\cos^2=1$; de dividir, la tangente como pendiente y las demás; y de girar el círculo, la fórmula de la suma. Todo lo que oscila con regularidad tiene la forma $a\operatorname{sen}(bx+c)+d$: una amplitud, una frecuencia, una fase y una línea media. Toda la trigonometría sale del círculo unitario: un punto que gira.

## Pruébate

### Pruébate

- **¿Cuántos radianes mide un ángulo de $120^\circ$?**
  Respuesta: $120\cdot\pi/180=2\pi/3\approx2{,}094$ rad.
- **¿Por qué el seno es impar y el coseno par?**
  Respuesta: Porque $P(-\theta)$ es el espejo de $P(\theta)$ en el eje $x$: conserva la coordenada $x$ (coseno) y cambia el signo de la $y$ (seno).
- **¿Cuánto vale $\cos\tfrac{2\pi}3$?**
  Respuesta: $-\tfrac12$: está en el segundo cuadrante, con referencia $\tfrac\pi3$ y coseno negativo.
- **¿Cuál es el periodo de $\tan$, y por qué es la mitad del de $\operatorname{sen}$?**
  Respuesta: $\pi$, porque $P(\theta+\pi)$ es el punto opuesto y el cociente $\operatorname{sen}/\cos$ no cambia de signo.
- **¿Qué amplitud, periodo y línea media tiene $3\operatorname{sen}(4x+1)-2$?**
  Respuesta: Amplitud 3, periodo $2\pi/4=\pi/2$ y línea media $y=-2$; el corrimiento es $-1/4$.
- **¿Es cierto que $\operatorname{sen}(2\theta)=2\operatorname{sen}\theta$?**
  Respuesta: No: $\operatorname{sen}2\theta=2\operatorname{sen}\theta\cos\theta$. Con $\theta=\pi/2$, $\operatorname{sen}\pi=0$ pero $2\operatorname{sen}\tfrac\pi2=2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calculan sen y cos una calculadora o un procesador, si solo saben sumar, multiplicar y comparar?
   Pista: busca «algoritmo CORDIC».
2. ¿Qué son el seno y el coseno hiperbólicos y por qué se parecen tanto a los circulares, con $\cosh^2-\operatorname{senh}^2=1$ en lugar de $\cos^2+\operatorname{sen}^2=1$?
   Pista: busca «funciones hiperbólicas hipérbola unidad».
3. ¿Qué es la transformada de Fourier y cómo se usa para comprimir audio y para separar las emisoras de radio?
   Pista: busca «transformada de Fourier audio MP3» y «modulación AM FM».
4. ¿Es periódica la función $\operatorname{sen}x+\operatorname{sen}(\sqrt2\,x)$? ¿Qué son las funciones casi periódicas?
   Pista: busca «función casi periódica Bohr».
5. ¿De dónde vienen los nombres «minuto» y «segundo», y por qué sirven igual para medir ángulos y tiempo?
   Pista: busca «pars minuta prima» «pars minuta secunda».

## Para saber más

### Para saber más

- [GeoGebra Clásico](https://www.geogebra.org/classic) · el tablero gratuito de la práctica, con el círculo unitario y deslizadores, en el navegador
- [Radian (Wikipedia)](https://en.wikipedia.org/wiki/Radian) · la definición, la historia del nombre y por qué no lleva unidad, en inglés
- [Funciones trigonométricas (OpenStax, Precálculo)](https://openstax.org/books/precalculus-2e/pages/5-1-angles) · ángulos, círculo unitario y gráficas con muchos ejemplos, en inglés
- [Batidos (Wikipedia)](https://en.wikipedia.org/wiki/Beat_(acoustics)) · dos frecuencias cercanas y la envolvente lenta, con audios, en inglés
- [Trigonometría en SymPy](https://docs.sympy.org/latest/modules/functions/elementary.html#trigonometric-functions) · la documentación de sin, cos, tan y de las funciones de simplificación, en inglés
