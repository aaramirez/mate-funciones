---
titulo: "Trasladar, estirar y reflejar gráficas"
curso: "Funciones"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Trasladar, estirar y reflejar gráficas

*Casi todas las gráficas que verás en este curso son una gráfica conocida con el papel movido: corrida, estirada o volteada. Aprender qué hace cada operación sobre la fórmula, y por qué las que se hacen dentro de la función actúan al revés de lo esperado, permite dibujar a ojo decenas de curvas a partir de las seis del catálogo: x, x², x³, |x|, √x y 1/x.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Traslaciones verticales y horizontales

Imagina la gráfica de una función dibujada en una hoja de acetato transparente, puesta sobre un tablero con ejes. Puedes deslizar la hoja a la derecha, subirla, estirarla como una goma o voltearla. El dibujo no cambia de forma al deslizarlo: solo cambia dónde está. Este capítulo es el diccionario entre esos movimientos de la hoja y los cambios que se hacen en la fórmula.

El catálogo de partida son seis funciones, las que ya se leen de memoria: $x$, $x^2$, $x^3$, $|x|$, $\sqrt{x}$ y $1/x$. Si se sabe qué hace cada operación sobre cualquiera de ellas, con una sola regla se dibujan cientos de funciones nuevas sin calcular tablas de valores.

Empieza por lo más simple, mover. Hay dos lugares donde se puede sumar un número a una función: **fuera** de ella, $f(x)+d$, o **dentro**, en la variable, $f(x-c)$.

**Definición 3.1** (traslación). Una **traslación** (*translation*) mueve una figura sin girarla ni deformarla: cada punto $(x,y)$ pasa a $(x+c,\,y+d)$, para unos números fijos $c$ y $d$.

**Proposición 3.2** (trasladar una gráfica). Sea $f\colon A\to\mathbb{R}$ y sean $c,d\in\mathbb{R}$. La gráfica de $g(x)=f(x-c)+d$ es la gráfica de $f$ trasladada $c$ unidades a la derecha y $d$ hacia arriba (a la izquierda o hacia abajo si $c$ o $d$ son negativos). El dominio de $g$ es $\{x+c : x\in A\}$.

La idea de la demostración: un punto está en la gráfica de $g$ exactamente cuando el punto desplazado en sentido contrario está en la de $f$.

**Demostración · [Proposición 3.2](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-traslacion).** Un par $(u,v)$ está en la gráfica de $g$ si y solo si $u-c\in A$ y $v=f(u-c)+d$. Con $x=u-c$ y $y=v-d$, eso dice que $x\in A$ y $y=f(x)$, es decir, que $(x,y)=(u-c,\,v-d)$ está en la gráfica de $f$. Por lo tanto $(x,y)$ está en la gráfica de $f$ si y solo si $(x+c,\,y+d)$ está en la de $g$. $\blacksquare$

∎

*Diagrama: **Fuera mueve en vertical; dentro, en horizontal y al revés.** A la izquierda, $y=x^2$ (gris punteado) subida 2 y bajada 3: sumar fuera de la función mueve la gráfica hacia donde dice el signo. A la derecha, la misma parábola con $(x-2)^2$, que va 2 a la derecha, y $(x+3)^2$, que va 3 a la izquierda: restar dentro mueve la gráfica al lado contrario del que parece. Los puntos verdes son el vértice, que viaja con la curva.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-1))

Lo de arriba es fácil de creer: sumar 2 a cada altura sube la curva 2. Lo que sorprende es lo de la derecha. En $(x-2)^2$ el signo es «menos» y la curva se corre a la **derecha**. Hay una razón. La función $f(x-2)$ recibe $x-2$; para que reciba el mismo número que antes, por ejemplo el 3 que daba $f(3)=9$, ahora hay que entrar con $x=5$. Cada valor aparece 2 unidades más a la derecha.

*Diagrama: **Dos máquinas para $f(x)=x^2$.** Arriba, la operación $+2$ está **después** de $f$: entra el 3, $f$ lo eleva al cuadrado (9) y después se suma 2, sale 11. Abajo, la operación $-2$ está **antes** de $f$: hay que entrar con 5 para que $f$ reciba 3 y devuelva 9. Lo que va después de $f$ cambia la salida (vertical); lo que va antes cambia la entrada (horizontal) y se deshace al revés.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-2))

**Ejemplo 3.3** (leer el vértice de una parábola). La función $h(x)=x^2-4x+7$ no parece una traslación, pero completando el cuadrado, $x^2-4x+4+3=(x-2)^2+3$. Es $f(x)=x^2$ con $c=2$ y $d=3$: la parábola de siempre, con el vértice en $(2,3)$. Sin calcular ningún punto se sabe que el mínimo de $h$ es 3 y que se alcanza en $x=2$.

## Dilataciones y contracciones

Estirar una gráfica es como tirar de una banda elástica clavada en un punto. Se puede tirar hacia arriba y hacia abajo, y entonces las alturas se multiplican, o hacia los lados, y entonces se multiplican las distancias horizontales. Estirar o comprimir se llama **dilatación** (*dilation*). De nuevo hay un lugar de fuera, $a\,f(x)$, y un lugar de dentro, $f(bx)$.

**Proposición 3.4** (dilatar una gráfica). Sea $f\colon A\to\mathbb{R}$ y $a,b\neq0$.

1. La gráfica de $a\,f(x)$ se obtiene multiplicando por $a$ todas las alturas de la de $f$: el punto $(x,y)$ pasa a $(x,\,ay)$. Los ceros no se mueven. Si $|a|>1$ se **dilata** (*stretch*) en vertical; si $0<|a|<1$ se **contrae** (*compress*).
2. La gráfica de $f(bx)$ se obtiene dividiendo entre $b$ todas las distancias al eje $y$: el punto $(x,y)$ pasa a $(x/b,\,y)$. Las alturas no cambian. Si $|b|>1$ la gráfica se comprime; si $0<|b|<1$ se estira.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-dilatacion).** (1) Es inmediata: $(x,y)$ está en la gráfica de $f$ si y solo si $(x,ay)$ está en la de $a\,f$. (2) Un par $(u,v)$ está en la gráfica de $g(x)=f(bx)$ si y solo si $bu\in A$ y $v=f(bu)$, es decir, si y solo si $(bu,v)$ está en la gráfica de $f$. Con $x=bu$ queda $u=x/b$. $\blacksquare$

∎

El segundo caso es el que desorienta, y tiene la misma explicación que el corrimiento. En $f(2x)$ la función recibe el doble de lo que recibía: llega a cada valor con la mitad del camino, así que su gráfica **se comprime** a la mitad de ancho aunque haya un 2 multiplicando. Con $f(x/2)$ pasa lo contrario: hay que recorrer el doble para llegar al mismo valor.

**Ejemplo 3.5** (la cúbica x³ − 3x). La función $f(x)=x^3-3x$ cruza el eje en $0$ y en $\pm\sqrt3$, y tiene sus picos en $(-1,2)$ y $(1,-2)$. Entonces $2f(x)$ tiene los mismos ceros y los picos en $(-1,4)$ y $(1,-4)$. En cambio $f(x/2)$ tiene ceros en $0$ y $\pm2\sqrt3$ y picos en $(-2,2)$ y $(2,-2)$: más ancha, igual de alta.

*Diagrama: **Dilatar en vertical y en horizontal.** La cúbica $f(x)=x^3-3x$ en gris punteado. A la izquierda, $2f(x)$ (azul) y $\tfrac12 f(x)$ (rosa): los ceros, en verde, no se mueven; solo cambia la altura. A la derecha, $f(2x)$ (azul), que se comprime hacia el eje $y$, y $f(x/2)$ (rosa), que se estira hacia los lados: los picos siguen valiendo 2 y $-2$, pero se mueven.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-3))

**Observación 3.6**. En el catálogo, dilatar en horizontal es lo mismo que dilatar en vertical: $(bx)^2=b^2x^2$, $|bx|=|b|\,|x|$, $\sqrt{bx}=\sqrt b\sqrt x$ (para $b>0$) y $\frac1{bx}=\frac1b\cdot\frac1x$. Por eso al mover $b$ con una de las seis funciones solo se ve una versión de $a$. Lo cumple casi todo el catálogo (también $x$ y $x^3$, con $(bx)^3=b^3x^3$), pero no la cúbica $x^3-3x$, y por eso se usó en el ejemplo.

> **Laboratorio interactivo: Los cuatro deslizadores: mueve a, b, c y d sobre cualquier función del catálogo y mira la gráfica transformarse**
>
> Elige una de las seis funciones y mueve $a$, $b$, $c$ y $d$: la gráfica de $a\,f(b(x-c))+d$ (azul) se dibuja encima de la de $f$ (gris punteada). El punto naranja es la imagen del origen de $f$ y se arrastra con el dedo o el ratón, lo que mueve $c$ y $d$ a la vez. La lectura escribe la fórmula con los números puestos, dice qué hace cada parámetro y da el dominio y el rango. Prueba $f(x)=1/x$: las asíntotas siguen al punto naranja.
>
> Arrastra el punto naranja (o toca cualquier lugar del tablero): lleva el centro de la gráfica, y con él c y d. Los deslizadores controlan a y b, y también sirven con el teclado.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-lab-1

## Reflexiones en los ejes

El espejo es la tercera operación del acetato: darle la vuelta. Un signo menos puede ir fuera, $-f(x)$, o dentro, $f(-x)$. Son los casos $a=-1$ y $b=-1$ de lo anterior, pero se ven tan distintos que merecen su propia sección.

**Proposición 3.7** (reflejar una gráfica). Sea $f\colon A\to\mathbb{R}$.

1. La gráfica de $-f(x)$ es la reflexión (*reflection*) de la de $f$ en el eje $x$: $(x,y)\mapsto(x,-y)$.
2. La gráfica de $f(-x)$ es la reflexión de la de $f$ en el eje $y$: $(x,y)\mapsto(-x,y)$. Su dominio es $\{-x : x\in A\}$.
3. La gráfica de $-f(-x)$ es la reflexión en los dos ejes, que equivale a un giro de media vuelta alrededor del origen: $(x,y)\mapsto(-x,-y)$.

Se demuestran como las dos proposiciones anteriores (son sus casos $a=-1$ y $b=-1$). Lo que cambia con el espejo es el dominio. La raíz cuadrada existe para $x\ge0$; $\sqrt{-x}$ existe para $x\le0$, y $-\sqrt{-x}$ cuelga del tercer cuadrante.

*Diagrama: **Cuatro caras de $\sqrt{x}$.** De izquierda a derecha: la original, $-f(x)$ (espejo en el eje $x$: cuelga hacia abajo), $f(-x)$ (espejo en el eje $y$: se abre hacia la izquierda) y $-f(-x)$ (los dos espejos a la vez: va al tercer cuadrante). El punto $(4,2)$ de la original viaja a $(4,-2)$, $(-4,2)$ y $(-4,-2)$: cada signo menos cambia el signo de una sola coordenada.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-4))

## Funciones pares e impares

A veces la gráfica es su propia imagen en el espejo: la parábola $y=x^2$ es igual de un lado y del otro del eje $y$. Y a veces vuelve a coincidir tras un giro de media vuelta: la cúbica $y=x^3$ no cambia si se la da vuelta alrededor del origen. Las dos propiedades se escriben con la reflexión de la sección anterior.

**Definición 3.8** (función par y función impar). Sea $f\colon A\to\mathbb{R}$ con $A$ **simétrico** (*symmetric*): si $x\in A$, entonces $-x\in A$.

- $f$ es **par** (*even*) si $f(-x)=f(x)$ para todo $x\in A$.
- $f$ es **impar** (*odd*) si $f(-x)=-f(x)$ para todo $x\in A$.

La gráfica de una función par es simétrica respecto del eje $y$ (su reflexión en ese eje es ella misma), y la de una impar es simétrica respecto del origen (su giro de media vuelta es ella misma). Los nombres vienen de las potencias: $x^2,x^4,x^6$ son pares y $x,x^3,x^5$, impares. De las seis funciones del catálogo, $x^2$ y $|x|$ son pares, y $x$, $x^3$ y $1/x$ son impares. La raíz $\sqrt{x}$ no es par ni impar, porque su dominio $[0,\infty)$ no es simétrico: no tiene sentido hablar de $f(-x)$.

*Diagrama: **El espejo y el centro de giro.** A la izquierda, $y=x^2$ es par: los puntos $(-2,4)$ y $(2,4)$ están a la misma altura, y el eje $y$ funciona como espejo. A la derecha, $y=x^3$ es impar: los puntos $(-1{,}5;\,-3{,}375)$ y $(1{,}5;\,3{,}375)$ son opuestos, y el origen funciona como centro de un giro de media vuelta. Debajo, un recordatorio: $x^2+x$ no es ni una ni otra.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-5))

Un contraejemplo muestra que una función puede no ser ni par ni impar. Sea $f(x)=x^2+x$. Como $f(1)=2$ y $f(-1)=0$, no es par ($0\ne2$) ni impar ($0\ne-2$). Aun así, no es un caso perdido: la función suma una parte par, $x^2$, y una impar, $x$. Eso siempre pasa.

**Teorema 3.9** (descomposición en parte par y parte impar). Sea $f\colon A\to\mathbb{R}$ con $A$ simétrico. Existe una única pareja formada por una función par $p$ y una impar $i$ con $f=p+i$, a saber

$$
p(x)=\frac{f(x)+f(-x)}{2},\qquad i(x)=\frac{f(x)-f(-x)}{2}.\tag{3.1}
$$

La idea de la demostración: reflejar $f$ y promediar da la parte que no cambia; reflejar y restar da la parte que cambia de signo.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-descomposicion).** Con las fórmulas de arriba, $p(-x)=\frac{f(-x)+f(x)}2=p(x)$ y $i(-x)=\frac{f(-x)-f(x)}2=-i(x)$, y $p+i=f$. Para la unicidad, si $f=p'+i'$ con $p'$ par e $i'$ impar, entonces $f(-x)=p'(x)-i'(x)$. Sumando y restando esta igualdad con $f(x)=p'(x)+i'(x)$ salen $p'=p$ e $i'=i$. $\blacksquare$

∎

Con el teorema salen reglas rápidas: una suma de potencias solo pares es par; la de solo impares, impar; y la función cero es la única que es par e impar a la vez. Para un polinomio, $p$ reúne los términos de grado par y $i$, los de grado impar. Por ejemplo, en $x^3-2x^2+x-5$, la parte par es $-2x^2-5$ y la impar es $x^3+x$.

> **Laboratorio interactivo: ¿Par, impar o ninguna? Refleja la gráfica en el eje y y en el origen y mira cuál de las dos copias coincide con la original**
>
> Elige una función. Dos botones activan las copias: $f(-x)$ en rosa (espejo en el eje $y$) y $-f(-x)$ en verde (giro de media vuelta alrededor del origen). Si una copia coincide con la curva azul se ve como un halo grueso a su alrededor. La lectura revisa 161 puntos y dice si la función es par, impar o ninguna, con el motivo cuando el dominio no es simétrico ($\sqrt{x}$). El punto $x$, que se arrastra, marca $f(x)$ y las dos imágenes.
>
> Mueve el punto con el deslizador o arrastrando sobre el tablero. Una copia que coincide con la original se ve como un halo grueso alrededor de la curva azul.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-lab-3

## |f(x)| y f(|x|)

Estas dos operaciones usan el **valor absoluto** (*absolute value*), que ya se estudió como número en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html), pero de dos maneras muy distintas. Para distinguirlas conviene una imagen: **|f|** es doblar la hoja por el eje $x$ y llevar hacia arriba lo que quedó abajo; **f(|x|)** es borrar la mitad izquierda de la gráfica y poner en su lugar el espejo de la derecha.

**Definición 3.10** (|f| y f(|x|)). Sea $f\colon A\to\mathbb{R}$. La función $|f|$ se define por $|f|(x)=|f(x)|$, y la función $f(|x|)$, por $x\mapsto f(|x|)$. Por la definición del valor absoluto,

$$
|f(x)|=\begin{cases}f(x)&\text{si }f(x)\ge0,\\-f(x)&\text{si }f(x)<0,\end{cases}\qquad
f(|x|)=\begin{cases}f(x)&\text{si }x\ge0,\\f(-x)&\text{si }x<0.\end{cases}\tag{3.2}
$$

Así que $|f|$ mira el **signo de la salida** y refleja en el eje $x$ los tramos donde es negativa, mientras que $f(|x|)$ mira el **signo de la entrada** y copia en el eje $y$ el tramo de $x\ge0$. De la definición salen tres hechos:

- $|f|\ge0$ siempre, y tiene los mismos ceros que $f$; solo cambia donde $f$ era negativa.
- $f(|x|)$ es **par** (porque $|{-x}|=|x|$) y solo usa el tramo $x\ge0$ de $f$; lo que $f$ hacía en $x<0$ se pierde.
- Si $f$ ya es par, $f(|x|)=f(x)$: no hay nada que copiar.

*Diagrama: **Tres gráficas de $f(x)=x^3-x$.** A la izquierda, $f$, con tramos bajo el eje en $x<-1$ y en $0<x<1$. En el centro, $|f|$: el tramo $(0,1)$ se dobla hacia arriba y la curva no baja de 0; los ceros siguen siendo $-1$, $0$ y $1$. A la derecha, $f(|x|)$: se conserva el tramo de $x\ge0$ y se copia en espejo a la izquierda, así que la curva es simétrica respecto del eje $y$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-6))

**Ejemplo 3.11** (dos maneras de poner un valor absoluto). Con $f(x)=x-1$ las dos operaciones dan funciones parecidas pero distintas. $|f(x)|=|x-1|$ es la «V» de $|x|$ corrida 1 a la derecha, con el vértice en $(1,0)$ y siempre sobre el eje. $f(|x|)=|x|-1$ es la misma «V» bajada 1, con el vértice en $(0,-1)$, y cruza el eje en $\pm1$. La primera es una traslación horizontal; la segunda, vertical. Para saber cuál se tiene, hay que ver **dónde** está el valor absoluto.

> **Laboratorio interactivo: |f(x)| frente a f(|x|): elige f y mira las dos gráficas lado a lado: una dobla hacia arriba lo de abajo, la otra copia la derecha en la izquierda**
>
> Elige una función $f$. A la izquierda se dibuja $|f(x)|$ y a la derecha $f(|x|)$, las dos sobre la gráfica gris punteada de $f$. El mismo punto $x$ se marca en los dos tableros y la lectura dice qué valor toma cada operación y por qué: $|f|$ refleja el punto si $f(x)<0$, y $f(|x|)$ toma el valor que $f$ tiene en $-x$ si $x<0$. Con $x^3-x$ y con $\sqrt{x}-1$ se ve que $f(|x|)$ puede tener sentido para $x<0$ aunque $f$ no.
>
> Mueve el punto con el deslizador o arrastrando sobre cualquiera de los dos tableros: la misma x se marca en los dos.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-lab-4

## La familia a·f(b(x − c)) + d

Ahora se juntan las cuatro letras. Cada una controla una operación de las que se vieron, y todas se combinan en una sola fórmula que se mantendrá fija en todo el curso.

**Definición 3.12** (la familia a·f(b(x − c)) + d). A partir de una función $f$ y de cuatro números $a,b,c,d$ con $a\ne0$ y $b\ne0$, la función

$$
g(x)=a\cdot f\big(b\,(x-c)\big)+d\tag{3.3}
$$

es una **transformada** (*transformed function*) de $f$. Los números $a,b,c,d$ son sus **parámetros** (*parameters*): $a$ estira en vertical, $b$ estira en horizontal, $c$ corre en horizontal y $d$ corre en vertical.

**Proposición 3.13** (adónde va cada punto). El punto $(x,y)$ de la gráfica de $f$ pasa al punto

$$
\Big(\frac{x}{b}+c,\ a\,y+d\Big)\tag{3.4}
$$

de la gráfica de $g$, y todos los puntos de $g$ se obtienen así.

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-punto-familia).** Un par $(u,v)$ está en la gráfica de $g$ si y solo si $b(u-c)\in A$ y $v=a\,f(b(u-c))+d$. Con $x=b(u-c)$ y $y=(v-d)/a$ eso dice que $(x,y)$ está en la gráfica de $f$. Despejando, $u=x/b+c$ y $v=ay+d$. $\blacksquare$

∎

*Diagrama: **Los cuatro parámetros en una tabla.** $a$ y $d$ actúan **fuera** de $f$ (barra azul) y mueven en vertical, con la operación que se espera. $b$ y $c$ actúan **dentro** de $f$ (barra naranja) y mueven en horizontal, al revés: dividen en vez de multiplicar y suman donde parecía restar. La última fila junta todo en una sola regla para un punto $(x,y)$ de $f$: $(x/b+c,\ a\,y+d)$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-7))

La fórmula del punto dice cómo dibujar sin tabla de valores: se toma un punto clave de $f$, el vértice, el centro o un pico, y se calcula adónde va. Para dibujar $g$ se hacen primero las operaciones que estiran o voltean ($b$ y $a$) y después las que mueven ($c$ y $d$).

**Ejemplo 3.14** (construir una transformada en cuatro pasos). Se quiere dibujar $g(x)=-2\sqrt{x-1}+3$ a partir de $f(x)=\sqrt x$. Aquí $a=-2$, $b=1$, $c=1$ y $d=3$. El vértice $(0,0)$ de $f$ pasa a $(0/1+1,\ -2\cdot0+3)=(1,3)$. De ahí, la curva sale hacia la derecha y baja con el doble de rapidez que la raíz. El dominio es $[1,\infty)$ y el rango, $(-\infty,3]$, porque la raíz es no negativa, $-2$ la voltea y el 3 la sube.

*Diagrama: **Cuatro pasos hasta $g(x)=-2\sqrt{x-1}+3$.** En cada panel la curva del paso anterior va en gris punteado y la del paso actual, en color. Se parte de $\sqrt{x}$; se resta 1 dentro de la raíz (corre 1 a la derecha); se multiplica por $-2$ (voltea y estira al doble, sin mover el vértice); se suma 3 (sube 3). El punto verde es la imagen del origen: $(0,0)\to(1,0)\to(1,0)\to(1,3)$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-8))

Un tropiezo frecuente: el corrimiento es el número que **resta** a $x$ **solo después de sacar el factor** $b$. La función $f(2x+6)$ no tiene $c=-6$, porque $2x+6=2(x+3)$, de modo que $b=2$ y $c=-3$. Si no se factoriza, el corrimiento sale mal por un factor $b$.

**Ejemplo 3.15** (leer los parámetros en una gráfica). Una parábola tiene el vértice en $(-1,2)$ y pasa por $(1,-6)$. Su fórmula es $a(x+1)^2+2$, con $c=-1$ y $d=2$. Para hallar $a$: $a\cdot(1+1)^2+2=-6$, así que $4a=-8$ y $a=-2$. Es $-2(x+1)^2+2$: la parábola se abre hacia abajo y es más cerrada que $x^2$.

> **Laboratorio interactivo: Adivina la fórmula: aparece una gráfica transformada y tú ajustas los parámetros hasta calzarla**
>
> El laboratorio elige una de las seis funciones del catálogo y dibuja una gráfica transformada (en rosa) sin decir los parámetros. Con los deslizadores, o arrastrando el punto naranja, ajusta la tuya (en azul) hasta que las dos coincidan en todo el tablero. Hay tres niveles: solo $c$ y $d$, con $a$, o los cuatro. Cuenta los aciertos y las respuestas vistas. Si dos fórmulas distintas dan la misma gráfica, la dice (por ejemplo, $b=-1$ no cambia $x^2$ ni $|x|$).
>
> Arrastra el punto naranja para mover tu curva (c y d); los deslizadores ajustan a y b. Cuando las dos curvas coinciden en todo el tablero, suma un acierto.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-lab-2

**Observación 3.16** (el orden importa). Las dos transformaciones de la gráfica «correr $c$ y dilatar con $b$» dan resultados distintos según el orden. Si se corre primero, $f(x-c)$, y después se dilata (se cambia $x$ por $bx$), sale $f(bx-c)=f\big(b(x-c/b)\big)$: el corrimiento real es $c/b$. Si se dilata primero, $f(bx)$, y después se corre, sale $f\big(b(x-c)\big)$, la fórmula de la familia. Solo coinciden cuando $b=1$ o $c=0$.

> **Laboratorio interactivo: El orden importa: aplica primero el corrimiento y luego la dilatación, y al revés; predice cuál gráfica sale antes de verla**
>
> Elige $f$, $b$ y $c$. El orden A es «correr y luego dilatar»; el B, «dilatar y luego correr». Antes de ver nada, el tablero solo muestra $f$ y tú predices qué orden deja la punta de la gráfica más lejos del eje $y$ (o si quedan iguales). Después recorres el paso 1 (una sola operación por orden) y el resultado, con la punta de cada curva marcada, y el laboratorio anota tu acierto.
>
> Primero predice con los botones de arriba: el tablero solo muestra f hasta que eliges. Después recorre los pasos.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-lab-5

### Práctica (en el navegador): Mueve a, b, c y d con deslizadores en GeoGebra

Entra a GeoGebra Clásico (https://www.geogebra.org/classic, gratuito y sin registro). En la barra de entrada escribe, una línea cada vez, `a = Slider(-3, 3, 0.25)`, `b = Slider(-3, 3, 0.25)`, `c = Slider(-4, 4, 0.25)` y `d = Slider(-3, 3, 0.25)`. Después escribe `f(x) = x^2` y `g(x) = a * f(b * (x - c)) + d`, y el punto `V = (c, d)`. Lleva `a` y `b` a 1 y mueve primero `d`, luego `c`. Cambia `f` por `sqrt(x)`, `abs(x)`, `x^3` y `1/x`: no hay que tocar `g`, que se redibuja sola.

**Qué observar:** al mover `d` la curva sube y baja, y al mover `c` se corre hacia el **lado contrario del signo** que ves dentro del paréntesis (con `c` positivo va a la derecha, y `c` está restando a `x`). El punto `V`, que usa `c` y `d` tal como están en la fórmula, siempre queda sobre el vértice de la parábola, de la «V» y de la raíz, y con $1/x$, en el cruce de las asíntotas. Con `b` negativo la gráfica se refleja en el eje $y$; con `a` negativo, en el eje $x$.

## Suma, producto e inversa numérica 1/f de funciones conocidas

Hasta aquí se cambió **una** función de varias maneras. También se pueden combinar dos con las operaciones de siempre, siempre **en el mismo $x$**.

**Definición 3.17** (suma, producto y recíproco de funciones). Sean $f$ y $g$ funciones reales. La **suma** $f+g$ y el **producto** $f\cdot g$ se definen por $(f+g)(x)=f(x)+g(x)$ y $(f\cdot g)(x)=f(x)\,g(x)$, en el conjunto de los $x$ donde las dos existen. La **inversa numérica** o **recíproca** (*reciprocal*) $1/f$ se define por $(1/f)(x)=1/f(x)$, en los $x$ donde $f$ existe y no es cero.

La palabra «inversa» tiene aquí otro sentido que el de la función inversa, que se define en el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html): $1/f$ es el número $1/f(x)$ en cada punto.

La gráfica de una suma no se obtiene moviendo una curva: se arma **punto a punto**, apilando alturas. Un ejemplo ilustra la idea. Para $x+\operatorname{sen}x$ (el seno se estudia en el [capítulo 9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html), «Funciones trigonométricas»; aquí basta saber que oscila entre $-1$ y $1$) la altura es la de la recta $y=x$ más un número entre $-1$ y $1$. La curva ondula alrededor de $y=x$ sin alejarse más de una unidad, y se pega a ella cuando $\operatorname{sen}x=0$. Algo parecido pasa con el producto: como $|\operatorname{sen}x|\le1$, la curva $x\operatorname{sen}x$ oscila entre las rectas $y=x$ y $y=-x$ y las toca cuando el seno vale $\pm1$.

El recíproco tiene reglas propias, que se ven bien con la hipérbola $1/x$.

**Proposición 3.18** (el recíproco de una función). Sea $f$ una función real y $1/f$ su recíproca. Para los $x$ del dominio de $1/f$:

1. $1/f(x)$ tiene el mismo signo que $f(x)$.
2. Si $|f(x)|<1$, entonces $|1/f(x)|>1$; si $|f(x)|>1$, entonces $|1/f(x)|<1$; y si $f(x)=\pm1$, $1/f(x)=f(x)$.
3. Si $f(x)$ se acerca a $0$ sin tocarlo, $|1/f(x)|$ crece sin cota: en cada cero de $f$, la gráfica de $1/f$ tiene una **asíntota vertical** (*vertical asymptote*).
4. Si $|f(x)|$ crece sin cota, $1/f(x)$ se acerca a $0$: la gráfica se pega al eje $x$.

La demostración es aritmética: $1/t$ tiene el signo de $t$; dividir 1 entre un número pequeño da uno grande, y entre uno grande da uno pequeño. Cerca de $x=1$ y con $f(x)=x-1$ se ve en una tabla: $f(1{,}1)=0{,}1$ y $1/f=10$; $f(1{,}01)=0{,}01$ y $1/f=100$; $f(1{,}001)=0{,}001$ y $1/f=1\,000$. Del otro lado, $f(0{,}99)=-0{,}01$ y $1/f=-100$. Se puede escribir «$1/f(x)\to\infty$ cuando $x\to1^+$» como abreviatura de esa tabla; el significado preciso de la flecha es tema de Cálculo en una variable.

*Diagrama: **El recíproco de $f(x)=x^2-1$.** En gris punteado, $f$; en azul, $1/f$. Donde $f$ vale cero ($x=\pm1$), $1/f$ tiene asíntotas verticales (rayas). Donde $f$ vale 1 ($x=\pm\sqrt2$, puntos verdes), las dos gráficas se cortan. En $x=0$ ambas valen $-1$ (punto rojo). Lejos del origen, $f$ crece y $1/f$ se pega al eje $x$. A la derecha, una tabla de valores del par $f$ y $1/f$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-diagrama-9))

Y tiene un efecto geométrico más. Si $f$ es creciente en un intervalo donde es positiva, $1/f$ es decreciente ahí: $u<v$ y ambos positivos implica $1/u>1/v$. Es lo que muestra el catálogo: $1/x$ baja a medida que $x$ sube sobre cada lado del cero. Se retomará con las funciones racionales, que son cocientes de polinomios, en el [capítulo 7](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html), «Funciones racionales».

> **Laboratorio interactivo: Sumar gráficas punto a punto: suma x y sen x y mira apilarse cada altura; luego 1/f con sus ceros convertidos en asíntotas**
>
> Elige qué combinar y mueve el punto $x$. En una suma, una barra gris sube hasta $f(x)$ y una barra rosa se apila encima con la altura de $g(x)$: el punto naranja, al final de la barra rosa, es el punto de la suma. En el producto no se apila, se multiplican las alturas. En $1/f$ se dibujan las asíntotas en los ceros de $f$: acerca $x$ a uno de ellos y mira disparar la inversa, con el mismo signo que $f$. La lectura da los valores exactos en el punto elegido.
>
> Mueve x con el deslizador o arrastrando sobre el tablero. En la suma, la barra gris sube hasta f(x) y la rosa se apila encima. En 1/f, acércate a un cero de f y mira disparar la inversa.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#03-lab-6

> **En la práctica.** **Las mismas cuatro letras, en todas partes.** Los programas de dibujo y las páginas web mueven, estiran y voltean figuras con las mismas operaciones de este capítulo: la propiedad `transform` de CSS (el lenguaje que da estilo a las páginas web) tiene `translate`, `scale` (con un factor negativo, voltea) y `rotate`. En audio, $a$ es el volumen y $b$ el tono de una onda $a\operatorname{sen}(bx)$. Y en estadística, estandarizar una variable resta su media y divide entre su **desviación estándar** (*standard deviation*, qué tan dispersos están los datos), una transformación de la forma $(x-c)/s$. Los cambios de unidades de una gráfica (de metros a kilómetros, de grados Celsius a Fahrenheit) también son una traslación y una dilatación.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Describe cómo se obtiene la gráfica de $y=(x+3)^2-5$ a partir de la de $x^2$, da su vértice y di cuál es su valor mínimo.

**Pista.** Compara con $a\,f(b(x-c))+d$: aquí $x+3=x-(-3)$.

**Solución.** Es $x^2$ corrida 3 a la izquierda ($c=-3$) y 5 hacia abajo ($d=-5$). El vértice está en $(-3,-5)$ y el mínimo vale $-5$.

**Ejercicio 3.2** ★☆☆. Escribe la fórmula de la gráfica que se obtiene de $f(x)=\sqrt x$ al reflejarla en el eje $x$, correrla 2 a la izquierda y bajarla 1. Da su dominio.

**Pista.** Primero el signo menos fuera: $-\sqrt x$. Después $x\mapsto x+2$ y, al final, $-1$.

**Solución.** $g(x)=-\sqrt{x+2}-1$. El dominio es $x+2\ge0$, es decir $[-2,\infty)$.

**Ejercicio 3.3** ★☆☆. Clasifica como par, impar o ninguna: $x^4+x^2$, $x^3-x$, $x^3+1$, $x\,|x|$ y $1/x^2$.

**Pista.** Calcula $f(-x)$ y compárala con $f(x)$ y con $-f(x)$. Para $x^3+1$ prueba con $x=1$.

**Solución.** $x^4+x^2$ es par; $x^3-x$ es impar; $x^3+1$ no es ni una ni otra ($f(1)=2$, $f(-1)=0$); $x|x|$ es impar, porque $(-x)|-x|=-x|x|$; $1/x^2$ es par.

**Ejercicio 3.4** ★★☆. La gráfica de $f$ pasa por $(1,3)$ y por $(-2,0)$. ¿Por qué puntos pasa la de $g(x)=-2f(3x-6)+1$?

**Pista.** Saca factor de $3$: $3x-6=3(x-2)$, así que $b=3$ y $c=2$. Usa la regla $(x,y)\mapsto(x/b+c,\ ay+d)$.

**Solución.** Con $a=-2$, $b=3$, $c=2$ y $d=1$: $(1,3)\mapsto(\tfrac13+2,\,-6+1)=(\tfrac73,-5)$ y $(-2,0)\mapsto(-\tfrac23+2,\,1)=(\tfrac43,1)$.

**Ejercicio 3.5** ★★☆. Descompón $f(x)=x^3-2x^2+x-5$ en su parte par y su parte impar con la [(3.1)](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#eq:c03-par-impar). Comprueba que suman $f$.

**Pista.** $f(-x)=-x^3-2x^2-x-5$.

**Solución.** $p(x)=\frac{f(x)+f(-x)}2=-2x^2-5$ e $i(x)=\frac{f(x)-f(-x)}2=x^3+x$. Suman $x^3-2x^2+x-5$.

**Ejercicio 3.6** ★★☆. Sea $f(x)=x^2-4$. Describe $|f(x)|$ y $f(|x|)$. ¿Cuántos ceros tiene cada una y dónde?

**Pista.** $f$ es par. Mira qué pasa con $f(|x|)$ cuando la función ya es par, y dónde es negativa $f$.

**Solución.** Como $f$ es par, $f(|x|)=|x|^2-4=x^2-4=f(x)$: la misma parábola, con ceros en $\pm2$. En $|f|$, el tramo con $-2<x<2$, donde $f<0$, se dobla hacia arriba, y queda una «W» con ceros en $\pm2$ y un máximo local de $|f(0)|=4$ en $x=0$. Las dos tienen dos ceros, en $x=\pm2$.

**Ejercicio 3.7** ★★★. Demuestra que la gráfica de $f$ es simétrica respecto de la recta vertical $x=c$ si y solo si $f(c+t)=f(c-t)$ para todo $t$. Aplica el resultado a $x^2-6x+5$.

**Pista.** La simetría respecto de $x=c$ es la reflexión $(x,y)\mapsto(2c-x,y)$. También se puede trasladar: $h(t)=f(c+t)$ es par si y solo si la condición se cumple.

**Solución.** Sea $h(t)=f(c+t)$, que es $f$ trasladada $c$ unidades a la izquierda, con el eje de simetría $x=c$ pasando al eje $y$. Por la [Proposición 3.2](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-traslacion), la gráfica de $f$ es simétrica respecto de $x=c$ si y solo si la de $h$ lo es respecto del eje $y$, es decir, si y solo si $h$ es par: $f(c+t)=f(c-t)$. En $f(x)=x^2-6x+5=(x-3)^2-4$, con $c=3$: $f(3+t)=t^2-4=f(3-t)$. El eje de simetría es $x=3$.

**Ejercicio 3.8** ★★★. Sea $g(x)=\dfrac1{x^2-4x+3}$. Usa que $g=1/f$ con $f(x)=(x-2)^2-1$ para describir su dominio, sus asíntotas verticales, su signo y su extremo local en $x=2$, sin calcular una tabla.

**Pista.** $f$ es la parábola con vértice en $(2,-1)$. Halla sus ceros y usa la [Proposición 3.18](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html#c03-recip).

**Solución.** Los ceros de $f$ son $x=1$ y $x=3$: el dominio de $g$ es $\mathbb{R}\setminus\{1,3\}$ y las rectas $x=1$ y $x=3$ son sus asíntotas verticales. $g$ tiene el signo de $f$: positiva si $x<1$ o $x>3$ y negativa en $(1,3)$. En el vértice, $f(2)=-1$ y $g(2)=-1$. Como $f$ está entre $-1$ y $0$ en $(1,3)$, allí $g\le-1$: es el valor más alto de ese tramo, un máximo local de $g$. Lejos del origen, $f$ es enorme y $g$ se pega al eje $x$.

## Con la IA

### Prompt para la IA: Practicar la lectura de parámetros

```
Dame cinco fórmulas de la forma $a\,f(b(x-c))+d$ con $f$ del catálogo $\{x,\ x^2,\ x^3,\ |x|,\ \sqrt x,\ 1/x\}$, de a una. Para cada una espera mi respuesta: dónde queda el punto clave, qué hace cada parámetro, el dominio y el rango. Corrígeme, y si me equivoco en el sentido de un corrimiento, explícamelo con la máquina «antes o después de $f$».
```

### Prompt para la IA: Revisar mi descomposición

```
Quiero ver si entendí par e impar. Dame tres funciones definidas con fórmula (una par, una impar y una mezcla) sin decirme cuál es cuál. Yo te mando mi clasificación con la comprobación de $f(-x)$; revisa cada paso y dime si me faltó mirar que el dominio fuera simétrico. Luego pídeme la descomposición $f=p+i$ de la mezcla.
```

## La idea clave

Lo que se hace **fuera** de $f$ mueve la gráfica en vertical, con la operación que se espera: sumar sube, multiplicar estira, un menos voltea en el eje $x$. Lo que se hace **dentro** la mueve en horizontal, y al revés: restar $c$ corre a la derecha, multiplicar por $b$ comprime, un menos voltea en el eje $y$. Con las cuatro letras, $a\cdot f(b(x-c))+d$, cada punto $(x,y)$ de $f$ pasa a $(x/b+c,\ ay+d)$. Las simetrías de $f$ (par e impar), el valor absoluto de la salida o de la entrada, y los recíprocos y las sumas de funciones conocidas completan lo que hace falta para dibujar casi cualquier curva de este curso: lo de fuera, en vertical; lo de dentro, en horizontal y al revés.

## Pruébate

### Pruébate

- **¿Hacia dónde se corre la gráfica de $f(x-4)$?**
  Respuesta: Cuatro unidades a la derecha: $f$ recibe $x-4$, así que cada valor aparece 4 unidades más a la derecha.
- **¿Qué hace $f(3x)$ con la gráfica de $f$?**
  Respuesta: La comprime a un tercio de su ancho: las distancias al eje $y$ se dividen entre 3 y las alturas no cambian.
- **¿Qué punto de $f$ se convierte en $(x/b+c,\ ay+d)$ al pasar a $g$?**
  Respuesta: El punto $(x,y)$ de $f$. Por ejemplo, el origen $(0,0)$ de $f$ viaja a $(c,d)$.
- **¿Qué diferencia hay entre $|f(x)|$ y $f(|x|)$?**
  Respuesta: $|f|$ dobla hacia arriba lo que está bajo el eje $x$ y $f(|x|)$ copia en espejo la parte de $x\ge0$ a la izquierda: la primera mira el signo de la salida, la segunda, el de la entrada.
- **¿$\sqrt{x}$ es par, impar o ninguna?**
  Respuesta: Ninguna: su dominio $[0,\infty)$ no es simétrico, así que $f(-x)$ no existe para $x>0$.
- **Si $f(x)=0{,}5$, ¿cuánto vale $1/f(x)$, y si $f(x)=0$?**
  Respuesta: Vale 2, y si $f(x)=0$ no existe: ahí $1/f$ tiene una asíntota vertical.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se representan en un computador un corrimiento, una dilatación y una reflexión del plano con una sola multiplicación de matrices, y qué son las coordenadas homogéneas?
   Pista: busca «transformaciones afines matrices coordenadas homogéneas», tema de Álgebra lineal.
2. ¿Por qué todo sonido se puede escribir como suma de ondas seno y coseno, y qué papel juegan las partes par e impar de una función?
   Pista: busca «serie de Fourier función par impar senos cosenos».
3. ¿Qué son los grupos de simetría de una figura y por qué las simetrías de una gráfica (espejos y giros) se pueden componer?
   Pista: busca «grupo de simetría reflexión rotación composición».
4. ¿Cómo hacen las pantallas y los videojuegos para trasladar y escalar millones de puntos por segundo?
   Pista: busca «transformaciones gráficos por computadora shaders».

## Para saber más

### Para saber más

- [GeoGebra Clásico](https://www.geogebra.org/classic) · el tablero gratuito de la práctica, con deslizadores, en el navegador
- [Transformaciones de funciones (OpenStax College Algebra)](https://openstax.org/books/college-algebra-2e/pages/3-5-transformation-of-functions) · desplazamientos, reflexiones y estiramientos con muchos ejemplos, en inglés
- [Funciones pares e impares (Wikipedia)](https://en.wikipedia.org/wiki/Even_and_odd_functions) · propiedades, la descomposición en parte par e impar y ejemplos, en inglés
- [Desmos Graphing Calculator](https://www.desmos.com/calculator) · otra calculadora gráfica gratuita en el navegador, para probar cualquier a\,f(b(x-c))+d
