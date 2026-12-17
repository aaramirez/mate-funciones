---
titulo: "Ecuaciones e inecuaciones resueltas con gráficas"
curso: "Funciones"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ecuaciones e inecuaciones resueltas con gráficas

*Una operadora ofrece dos tarifas de datos y alguien pregunta desde cuántos gigabytes conviene la más cara de entrada. Despejar sirve cuando se puede; cuando no, la respuesta está a la vista: es el punto donde dos gráficas se cruzan. Este capítulo convierte ecuaciones en cruces, inecuaciones en regiones, y enseña a acorralar con calculadora o computadora una solución que ninguna fórmula despeja.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La noción de ecuación en el cuadro funcional

Una operadora ofrece dos tarifas de datos. La A cobra 30 al mes más 2 por gigabyte; la B cobra 10 más 4 por gigabyte. Con $x$ gigabytes, $f(x)=30+2x$ y $g(x)=10+4x$ son dos funciones. La pregunta «¿con cuántos gigabytes cuestan lo mismo?» es una **ecuación** (*equation*):

$$
30+2x=10+4x.\tag{11.1}
$$

Hasta ahora una ecuación era una igualdad que se despeja. En este curso, que mira las funciones por su gráfica, es otra cosa: se preguntan los valores de $x$ para los que dos funciones dan lo mismo.

**Definición 11.1** (ecuación e inecuación). Sean $f$ y $g$ funciones reales. Resolver la **ecuación** $f(x)=g(x)$ es hallar su **conjunto solución** (*solution set*), los $x$ que están en el dominio de las dos y cumplen la igualdad. Una **inecuación** (*inequality*) como $f(x)>g(x)$, y sus variantes con $<$, $\le$ y $\ge$, se resuelve igual: su conjunto solución son los $x$ del dominio de ambas que cumplen la desigualdad.

Ejemplo: $x^2=4$ tiene conjunto solución $\{-2,2\}$ y $x^2<4$, el intervalo $(-2,2)$. Contraejemplo: «$x=3$» y «$x^2=9$» no son la misma ecuación: la segunda tiene además a $-3$. Ecuaciones con el mismo conjunto solución se llaman **equivalentes** (*equivalent equations*), y por eso cada paso de un despeje debe conservarlo.

Hay una forma de unificar todos los casos: pasar todo a un lado.

**Proposición 11.2** (la ecuación como un cero). Sea $h=f-g$ definida donde lo están $f$ y $g$. Entonces $f(x)=g(x)$ si y solo si $h(x)=0$, y $f(x)>g(x)$ si y solo si $h(x)>0$. Es decir, resolver la ecuación es hallar los **ceros** de $h$ ([Definición 1.5](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#c01-estudio)) y resolver la inecuación es hallar el **signo** de $h$.

Esto se prueba restando $g(x)$ a los dos lados, y es la razón de que casi todo el capítulo hable de ceros y signos. En el ejemplo, $h(x)=20-2x$ vale $0$ en $x=10$.

*Diagrama: **Tres vistas de la misma ecuación.** Con las tarifas $f=30+2x$ y $g=10+4x$. A la izquierda, la ecuación escrita, que se despeja en el papel y da $x=10$. En el centro, la diferencia $h=f-g=20-2x$ cuya gráfica corta el eje $x$ en $10$. A la derecha, las gráficas de $f$ y de $g$, que se cruzan en $(10;\ 50)$. En las tres, la solución es la misma.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-1))

## $f(x)=g(x)$ como intersección de gráficas

La vista de la derecha es la más útil. La gráfica de $f$ es el conjunto de puntos $(x,f(x))$ ([Definición 1.1](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#c01-grafica)); si $x_0$ es solución, el punto $(x_0,y_0)$ con $y_0=f(x_0)=g(x_0)$ está en las dos gráficas a la vez.

**Proposición 11.3** (solución y cruce). Los $x$ que resuelven $f(x)=g(x)$ son exactamente las abscisas (la coordenada $x$) de los puntos donde las gráficas de $f$ y $g$ se cortan. El valor común $y_0$ es la ordenada del punto.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#c11-interseccion).** Si $f(x_0)=g(x_0)=y_0$, entonces $(x_0,y_0)$ pertenece a las dos gráficas. Al revés, si $(x_0,y_0)$ pertenece a las dos, $y_0=f(x_0)$ y $y_0=g(x_0)$, luego $f(x_0)=g(x_0)$. $\blacksquare$

∎

*Diagrama: **Las dos tarifas.** Las rectas $A=30+2x$ y $B=10+4x$ para $x$ entre $0$ y $20$ gigabytes, que se cruzan en $(10;\ 50)$. A la izquierda del cruce, en naranja, $B$ está debajo y es la más barata; a la derecha, en azul, es $A$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-2))

**Ejemplo 11.4** (el punto de equilibrio). Las tarifas cuestan lo mismo en $x=10$ gigabytes, y ese costo es $50$. Para saber qué pasa antes y después basta mirar quién queda abajo: con poco consumo gana $B$ (no tiene la cuota fija alta) y con mucho gana $A$ (cada gigabyte sale más barato). La gráfica responde también la pregunta de la siguiente sección.

Contar cruces es contar soluciones. Con la parábola $f(x)=x^2-2$ y una recta horizontal $g(x)=c$, el número de soluciones cambia con $c$:

*Diagrama: **Dos, una o ninguna.** La parábola $y=x^2-2$ con la recta $y=2$ (dos cruces, $x=\pm2$), con $y=-2$ (un solo punto, el vértice, donde la recta es tangente) y con $y=-3$ (ninguno). El número de soluciones cambia justo cuando la recta toca el vértice.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-3))

Se llega a lo mismo por álgebra: $x^2-2=c$ tiene dos soluciones si $c>-2$, una si $c=-2$ y ninguna si $c<-2$. El dibujo da la respuesta antes de calcular. También sirve de cota: si $h=f-g$ es un polinomio de grado $n$, sus ceros son a lo sumo $n$ ([Corolario 6.6](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cota)), de modo que las gráficas de dos polinomios de grado a lo sumo $n$ se cruzan en a lo sumo $n$ puntos, salvo que sean iguales.

> **Laboratorio interactivo: Intersecciones: arrastra los parámetros de dos curvas y mira aparecer y desaparecer soluciones**
>
> Elige una función $f$ de la familia $a\,u(x-h)+k$ (parábola, hipérbola o valor absoluto) y una recta $g(x)=mx+n$. Arrastra el punto naranja, que es el vértice o el centro $(h,k)$, o usa los deslizadores de $a$, $h$, $k$, $m$ y $n$. Los puntos verdes son los cruces: aparecen de a dos, se juntan en la tangente y desaparecen. La lectura da el número de soluciones y sus valores.
>
> Arrastra el punto naranja (el vértice o el centro de f) por el tablero. Con los deslizadores mueves g. Cada punto verde es una solución de f(x) = g(x).
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-lab-1

Un último cuidado. Una ecuación se despeja con pasos que a veces **agregan** soluciones falsas. Para $\sqrt{x+2}=x$, elevar al cuadrado da $x+2=x^2$, es decir $x^2-x-2=(x-2)(x+1)=0$, con $x=2$ y $x=-1$. Pero $\sqrt{-1+2}=1\neq-1$: la solución $-1$ es falsa. En la gráfica se ve por qué: la raíz cuadrada nunca baja del eje, y la recta $y=x$ solo la corta en $x=2$. Elevar al cuadrado cambió la curva $y=\sqrt{x+2}$ por la parábola completa $y^2=x+2$, que también tiene la rama de abajo.

## $f(x)>g(x)$ como región

Para saber desde cuántos gigabytes conviene $A$ hay que resolver $f(x)<g(x)$. En la gráfica, $f(x)<g(x)$ es la zona del eje $x$ donde la curva de $f$ **queda debajo** de la de $g$. La proposición [Proposición 11.2](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#c11-resta) lo dice con signos: es dónde $h=f-g$ es negativa.

Hay un hecho que hace de esto un método: una función cuya gráfica no se rompe no puede cambiar de signo sin pasar por cero.

**Proposición 11.5** (un solo signo entre ceros). Sea $h$ una función continua en un intervalo $I$ que no tiene ceros en $I$. Entonces $h$ es positiva en todo $I$ o negativa en todo $I$.

**Demostración · [Proposición 11.5](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#c11-signo-region).** Si hubiera $a,b\in I$ con $h(a)>0>h(b)$, el **teorema del valor intermedio** (*intermediate value theorem*), que se usa aquí sin demostrar y es de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html), daría un punto entre $a$ y $b$ con $h=0$. $\blacksquare$

∎

Para polinomios y racionales esto ya se usó: son continuos donde existen ([Proposición 6.14](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cruza), [Proposición 7.4](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html#c07-signo)). De ahí sale un procedimiento:

1. Se pasa todo a un lado: $h=f-g$, y se compara con $0$.
2. Se hallan los **ceros** de $h$ y los puntos **fuera de su dominio** (los **polos**, *poles*). Parten el eje en intervalos.
3. Se prueba **un punto** de cada intervalo, o el signo de cada factor, y se escribe el signo.
4. Se toman los intervalos que cumplen la desigualdad. Los ceros entran si la desigualdad es $\le$ o $\ge$; los puntos fuera del dominio nunca entran.

**Ejemplo 11.6** ($x^2>x+2$). Con $h(x)=x^2-x-2=(x-2)(x+1)$, los ceros $-1$ y $2$ parten el eje en tres intervalos. En $x=0$, $h(0)=-2<0$; como las dos raíces son simples, el signo alterna: $h>0$ en $(-\infty,-1)$, $h<0$ en $(-1,2)$ y $h>0$ en $(2,\infty)$. La solución es $(-\infty,-1)\cup(2,\infty)$. La gráfica lo confirma: la parábola queda sobre la recta fuera de los dos cruces.

*Diagrama: **Una inecuación es una región.** La parábola $f=x^2$ y la recta $g=x+2$, que se cruzan en $x=-1$ y $x=2$. Donde $f$ queda arriba, a la izquierda de $-1$ y a la derecha de $2$, la franja es azul; entre los cruces, donde queda abajo, es naranja. Debajo, la recta numérica con la solución $(-\infty,-1)\cup(2,\infty)$ y círculos huecos en los extremos, que no entran.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-4))

**Ejemplo 11.7** ($1/x<x$ sin multiplicar por $x$). Un error común es multiplicar por $x$ sin mirar su signo, que invierte o no la desigualdad según $x$. Con $h(x)=\frac1x-x=\frac{(1-x)(1+x)}{x}$ el signo se lee factor por factor. Los ceros son $-1$ y $1$ y el polo es $0$. Se pide $h<0$: la tabla da $h<0$ en $(-1,0)$ y en $(1,\infty)$, de modo que la solución es $(-1,0)\cup(1,\infty)$. Una comprobación: en $x=2$, $\frac12<2$ es verdadero; en $x=-2$, $-\frac12<-2$ es falso.

*Diagrama: **La tabla de signos de $\frac1x-x$.** Arriba, la gráfica de $h(x)=\frac1x-x$ con los ceros $\pm1$ y el polo $x=0$ (recta a rayas). Debajo, una fila de signos por cada factor, $1-x$, $1+x$ y $x$, y una última fila con el signo del cociente: $+,-,+,-$. La recta numérica final marca la solución de $\frac1x<x$: los intervalos $(-1,0)$ y $(1,\infty)$ con círculos huecos.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-5))

Las inecuaciones con valor absoluto también se leen en la gráfica. $|x-1|<2$ pide que la V de $|x-1|$ quede debajo de la recta horizontal $y=2$, lo que ocurre entre sus dos cruces, $x=-1$ y $x=3$: la solución es $(-1,3)$. Su tratamiento algebraico, con la desigualdad triangular, está en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html); aquí basta el dibujo.

> **Laboratorio interactivo: La región f > g: arrastra dos curvas y mira sombrearse los intervalos donde una queda encima de la otra**
>
> Elige un par de curvas y el signo de la desigualdad ($f>g$, $f<g$, $f\ge g$ o $f\le g$). Arrastra la recta $g$ por el tablero, o mueve sus deslizadores, o los de $f$. Las franjas azules marcan los $x$ que cumplen la desigualdad. La lectura escribe el conjunto solución como unión de intervalos, con los extremos que entran y los que no.
>
> Arrastra el punto naranja o cualquier lugar del tablero para mover la recta g (la pendiente la cambia el deslizador m). La franja azul es el conjunto solución.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-lab-3

## Ecuaciones sin fórmula de solución: $x=\cos x$

Hay ecuaciones a las que ningún despeje llega. $x=\cos x$ mezcla el $x$ de afuera con el de adentro del coseno ([capítulo 9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html)): con las operaciones y las funciones del curso no hay manera de aislarlo. Pero se dibuja: $y=x$ es una recta y $y=\cos x$ una onda.

**Proposición 11.8** (la ecuación $x=\cos x$). La ecuación $x=\cos x$ tiene exactamente una solución real, y está en el intervalo $(0,1)$.

La idea de la demostración: los valores del coseno están entre $-1$ y $1$, así que el cruce solo puede estar en $[-1,1]$; y en $[0,1]$ la recta sube mientras el coseno baja, de modo que se cruzan una sola vez.

**Demostración · [Proposición 11.8](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#c11-cos).** Como $|\cos x|\le1$, una solución cumple $|x|\le1$. Si $x\in[-1,0]$, entonces $\cos x>0\ge x$ (porque $1<\pi/2$, el coseno es positivo en $[-1,1]$): no hay soluciones. En $[0,1]$ sea $h(x)=x-\cos x$. Como $x$ crece y $\cos x$ decrece en $[0,1]$, $h$ es estrictamente creciente, de modo que es inyectiva ([Teorema 4.9](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-monotona-inyectiva)) y tiene a lo sumo un cero. Además $h(0)=-1<0$ y $h(1)=1-\cos1>0$, y el teorema del valor intermedio da un cero en $(0,1)$. $\blacksquare$

∎

El número que resuelve $x=\cos x$ no tiene nombre en la fórmula, pero existe y se calcula: es $0{,}7390851\ldots$ (en radianes). La estrategia es un **acercamiento** (*zoom*): se mira el cruce en una ventana cada vez más estrecha. A una escala pequeña dos curvas lisas parecen rectas, y el cruce se lee con una cifra más cada vez que se divide el ancho entre 10.

*Diagrama: **La lupa sobre $x=\cos x$.** A la izquierda, $y=x$ y $y=\cos x$ en $[-2,2]$, que se cruzan una sola vez. A la derecha, tres acercamientos centrados en $0{,}74$, con ventanas de ancho $1$, $0{,}1$ y $0{,}01$ y la misma escala en los dos ejes. En cada uno el cruce se lee con una cifra más: $0{,}7$, $0{,}74$ y $0{,}739$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-6))

El número de soluciones también depende de la ecuación. $e^x=3x$ tiene dos: la curva $e^x$ pasa por debajo de la recta $y=3x$ entre ellas, y las cruza cerca de $0{,}62$ y de $1{,}51$. Con la recta $y=cx$ y $c>0$ hay soluciones solo si $c\ge e\approx2{,}72$: para $c=e$ la recta toca la curva en $x=1$ sin cruzarla (una solución), y para $0<c<e$ queda por debajo, sin tocarla (ninguna). Con $c\le0$ pasa otra cosa: si $c<0$ la recta baja y corta a $e^x$ una vez, en un $x<0$ (para $c=-1$, en $x\approx-0{,}567$), y si $c=0$ la recta es el eje $x$ y no corta nunca a $e^x$, que siempre es positiva. Dibujar antes de calcular es lo que dice cuántas soluciones buscar.

> **Laboratorio interactivo: Ecuaciones sin fórmula: escribe x = cos x o eˣ = 3x y haz zoom en la intersección hasta fijar tres decimales**
>
> Elige una ecuación entre cuatro y la solución que quieres seguir. Toca el tablero para centrar la ventana, y con el deslizador de zoom divide el ancho entre 10. La lectura anota entre qué valores queda la solución y cuántas cifras decimales ya coinciden. El laboratorio avisa cuando fijas tres decimales.
>
> Toca el tablero para centrar la ventana donde ves el cruce, y acércala con el deslizador. Cada acercamiento divide el ancho entre 10 y fija una cifra más de la solución.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-lab-4

## Acorralar una raíz por bisección

El acercamiento se hace con los ojos. La **bisección** (*bisection*) lo hace con números y sin dibujar: parte un intervalo por la mitad y se queda con la mitad donde $h=f-g$ cambia de signo, porque ahí tiene que estar el cero ([Proposición 11.5](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#c11-signo-region)).

**Teorema 11.9** (bisección). Sea $h$ continua en $[a,b]$ con $h(a)\,h(b)<0$. Entonces $h$ tiene un cero en $(a,b)$. Se parte el intervalo por su punto medio $m$: si $h(m)=0$ se terminó; si no, se elige la mitad $[a,m]$ o $[m,b]$ en cuyos extremos $h$ tiene signos opuestos, y se repite. Después de $n$ pasos, hay un cero en un intervalo de ancho $\dfrac{b-a}{2^n}$.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#c11-biseccion).** La existencia del cero es el teorema del valor intermedio, de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html). Cada elección conserva la propiedad «signos opuestos en los extremos», así que el cero sigue dentro, y cada paso divide el ancho entre 2: tras $n$ pasos mide $(b-a)/2^n$. $\blacksquare$

∎

Para acorralar una raíz a distancia menor que $\varepsilon$ hacen falta $n$ pasos con $(b-a)/2^n\le\varepsilon$, es decir, $n\ge\log_2\frac{b-a}{\varepsilon}$. Cada paso gana un poco menos de un tercio de cifra decimal, y diez pasos reducen el ancho unas mil veces.

**Ejemplo 11.10** ($x^3-x-1=0$ en $[1,2]$). Con $h(x)=x^3-x-1$, $h(1)=-1<0$ y $h(2)=5>0$. El punto medio $1{,}5$ da $h=0{,}875>0$, así que el cero está en $[1;\ 1{,}5]$. El siguiente, $1{,}25$, da $h\approx-0{,}297<0$: queda $[1{,}25;\ 1{,}5]$. Luego $1{,}375$ ($h\approx+0{,}225$) deja $[1{,}25;\ 1{,}375]$, y $1{,}3125$ ($h\approx-0{,}052$) deja $[1{,}3125;\ 1{,}375]$. Con diez pasos el ancho baja de $1$ a menos de $0{,}001$, y el cero se lee como $1{,}325$ (el valor es $1{,}3247\ldots$).

*Diagrama: **Siete pasos de bisección.** Para $x^3-x-1$ en $[1,2]$, numerados del 1 al 7 como en la práctica y en el laboratorio. Cada fila es un paso: la barra es el intervalo que queda, la marca naranja su punto medio $m$, y a la derecha figuran $m$, el signo de $h(m)$ y el intervalo que queda. El ancho se divide entre 2 en cada paso y la raíz, $1{,}3247$ (línea verde), nunca sale de la barra.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-7))

Conviene distinguir dos errores. El **error en $x$** es la distancia entre la solución y el valor que se da, y es lo que acota el ancho del intervalo. El **residuo** (*residual*) es $|h(x)|$, qué tan lejos queda de $0$ la diferencia de las dos fórmulas. Cuando la curva $h$ es casi plana cerca del cero, un residuo diminuto no garantiza una $x$ cercana a la solución: en $h(x)=x^3$, el valor $x=0{,}01$ da un residuo de $10^{-6}$ y sin embargo está a $0{,}01$ de la raíz. Por eso se mira el ancho del intervalo y no solo el valor de $h$.

La bisección tiene condiciones. Necesita el cambio de signo, y por eso falla con una raíz **doble** (*double root*): $x^2=0$ no cambia de signo en $0$ ([Proposición 6.14](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cruza)), así que ningún intervalo tiene signos opuestos. Si hay varias raíces en el intervalo, encuentra una de ellas. Es lenta pero segura, y por eso se usa como respaldo dentro de métodos más rápidos. Cómo se comparan esos métodos, qué error tienen y por qué convergen es de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html); aquí es una idea para entender qué hace la computadora cuando resuelve $x=\cos x$.

> **Laboratorio interactivo: Bisección a mano: parte el intervalo y elige la mitad donde cambia el signo hasta acorralar la raíz**
>
> Elige una ecuación. El laboratorio muestra el intervalo $[a,b]$ y el punto medio $m$ con el signo de $h(m)$. Tú eliges la mitad que contiene la raíz, y avisa si te equivocas. La tabla guarda cada paso y el ancho que queda; cuando baja de la tolerancia, el laboratorio da la raíz.
>
> Mira el signo de h en los extremos y en el punto medio m, y elige la mitad donde el signo cambia: ahí queda el cero. Si te equivocas, el laboratorio lo avisa y no avanza.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-lab-2

### Práctica (en la terminal): Resolver $x=\cos x$ con SciPy, con bisección propia y con GeoGebra

Vas a resolver la ecuación con `brentq`, a comprobar qué pasa sin cambio de signo y a programar la bisección. Necesitas Python 3.10 o más reciente. Usa la carpeta y el entorno virtual del curso (si ya los tienes, solo activa el entorno y salta la instalación):

```
# Windows
mkdir $HOME\funciones
cd $HOME\funciones
python -m venv .venv
.venv\Scripts\activate
pip install numpy matplotlib scipy

# macOS y Linux
mkdir -p ~/funciones
cd ~/funciones
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib scipy
```

1. Guarda este programa como `ecuaciones.py`. `brentq(h, a, b)` busca un cero de `h` en `[a, b]`, y exige que `h(a)` y `h(b)` tengan signos distintos.

```
"""Ecuaciones resueltas con gráficas: x = cos x con SciPy y con bisección propia.

Uso: python ecuaciones.py
"""
import matplotlib
matplotlib.use("Agg")  # guarda la imagen en un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np
from scipy.optimize import brentq

def h(x):
    """Diferencia f(x) - g(x) con f(x) = x y g(x) = cos x."""
    return x - np.cos(x)

# 1. Dónde cambia de signo la diferencia
print("h(0) =", h(0), "  h(1) =", round(float(h(1)), 4))
r = brentq(h, 0, 1, xtol=1e-12)
print("brentq en [0, 1]:", round(r, 10))

# 2. Sin cambio de signo en los extremos, brentq se niega
try:
    brentq(h, 1, 2)
except ValueError as e:
    print("brentq en [1, 2]:", e)

# 3. La bisección: cada paso se queda con la mitad donde cambia el signo
def biseccion(h, a, b, pasos):
    for k in range(1, pasos + 1):
        m = (a + b) / 2
        if h(a) * h(m) <= 0:
            b = m
        else:
            a = m
        print(f"paso {k:2d}: [{a:.6f}, {b:.6f}]  ancho {b - a:.6f}")
    return (a + b) / 2

print("bisección:", round(biseccion(h, 0, 1, 10), 6))

# 4. Una ecuación con dos soluciones: e^x = 3x
k = lambda x: np.exp(x) - 3 * x
print("e^x = 3x:", round(brentq(k, 0, 1), 6), round(brentq(k, 1, 2), 6))

# 5. La gráfica: las dos curvas y su cruce
t = np.linspace(-2, 2, 400)
plt.plot(t, t, label="y = x")
plt.plot(t, np.cos(t), label="y = cos x")
plt.plot(r, r, "o", label=f"cruce: x = {r:.4f}")
plt.legend()
plt.grid(True)
plt.savefig("ecuaciones.png")
print("figura guardada en ecuaciones.png")
```

2. Córrelo:

```
# Windows
python ecuaciones.py

# macOS y Linux
python3 ecuaciones.py
```

En esta máquina, la salida de texto fue:

```
h(0) = -1.0   h(1) = 0.4597
brentq en [0, 1]: 0.7390851332
brentq en [1, 2]: f(a) and f(b) must have different signs
paso  1: [0.500000, 1.000000]  ancho 0.500000
paso  2: [0.500000, 0.750000]  ancho 0.250000
paso  3: [0.625000, 0.750000]  ancho 0.125000
paso  4: [0.687500, 0.750000]  ancho 0.062500
paso  5: [0.718750, 0.750000]  ancho 0.031250
paso  6: [0.734375, 0.750000]  ancho 0.015625
paso  7: [0.734375, 0.742188]  ancho 0.007812
paso  8: [0.738281, 0.742188]  ancho 0.003906
paso  9: [0.738281, 0.740234]  ancho 0.001953
paso 10: [0.738281, 0.739258]  ancho 0.000977
bisección: 0.73877
e^x = 3x: 0.619061 1.512135
figura guardada en ecuaciones.png
```

3. Para ver lo mismo en el navegador, abre [GeoGebra](https://www.geogebra.org/calculator), escribe `f(x) = x` y `g(x) = cos(x)` y después `Intersect(f, g)` (en español, `Intersección`). Pon el ángulo en radianes en la configuración.

**Qué observar:** `brentq` necesita un intervalo donde la diferencia cambie de signo: en $[0,1]$ lo hay y devuelve $0{,}7390851332$; en $[1,2]$, donde $h(1)$ y $h(2)$ son positivos, se niega con un error. La bisección propia divide el ancho a la mitad en cada paso: tras diez pasos mide menos de $0{,}001$ y su punto medio, $0{,}73877$, ya da $0{,}739$ con ese error, aunque la raíz está en $0{,}73909$. Para $e^x=3x$ hay que dar un intervalo por cada solución. El punto de GeoGebra coincide con el de `ecuaciones.png`.

## Sistemas no lineales en el plano

Dos incógnitas, dos ecuaciones: el **sistema** (*system*) pide los pares $(x,y)$ que cumplen las dos. Si las ecuaciones son rectas, su cruce es el de siempre. Cuando alguna es una curva, el sistema es **no lineal** (*nonlinear system*), y el mismo principio sigue valiendo: cada ecuación $F(x,y)=0$ dibuja una curva en el plano ([Definición 1.1](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#c01-grafica) y la sección de ecuaciones y curvas del capítulo 1), y las soluciones son los puntos donde las curvas se cruzan.

La técnica de cálculo es la **sustitución**: de una ecuación se despeja una incógnita y se reemplaza en la otra, y queda una ecuación en una sola variable, del tipo que ya se sabe leer.

**Ejemplo 11.11** (círculo y parábola). El sistema $x^2+y^2=4$ e $y=x^2-2$ pide el cruce de un círculo de radio $2$ con una parábola. De la segunda, $x^2=y+2$. Se sustituye en la primera: $(y+2)+y^2=4$, es decir $y^2+y-2=(y+2)(y-1)=0$, con $y=-2$ o $y=1$. Si $y=1$, $x^2=3$ y $x=\pm\sqrt3$; si $y=-2$, $x^2=0$ y $x=0$. Son tres soluciones: $(-\sqrt3,\,1)$, $(\sqrt3,\,1)$ y $(0,-2)$, donde la parábola solo toca al círculo.

En ese caso no se pierde nada al sustituir, pero hay que comprobar cada valor de $y$ en la segunda ecuación ($x^2=y+2$ pide $y\ge-2$) por si hubiera valores falsos, como en la sección de la raíz cuadrada.

**Proposición 11.12** (a lo sumo cuatro cruces). Un círculo $(x-p)^2+(y-q)^2=r^2$ y una parábola $y=ax^2+k$, con $a\ne0$, se cortan en a lo sumo $4$ puntos.

**Demostración · [Proposición 11.12](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#c11-cuatro).** Al sustituir $y=ax^2+k$ en el círculo queda $(x-p)^2+(ax^2+k-q)^2-r^2=0$, un polinomio de grado $4$ en $x$, que tiene a lo sumo $4$ raíces ([Corolario 6.6](https://aaramirez.github.io/mate-funciones/06-polinomios.html#c06-cota)). Cada raíz $x$ da un solo punto, porque $y=ax^2+k$ queda determinado. $\blacksquare$

∎

La figura muestra que los cinco números $0,1,2,3$ y $4$ ocurren.

*Diagrama: **Cuántas soluciones tiene un sistema.** El círculo $x^2+y^2=4$ y la parábola $y=x^2+k$ para $k=3,2,-1,-2,-3$. Al bajar la parábola, el sistema pasa por 0, 1, 2, 3 y 4 soluciones. El caso $k=-2$ es el del ejemplo, con un cruce tangente en $(0,-2)$ y dos cruces simétricos.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-8))

> **Laboratorio interactivo: ¿Cuántas soluciones? Mueve un círculo y una parábola, predice cuántos puntos de corte tiene el sistema y compruébalo**
>
> Mueve el centro del círculo (arrastrándolo) y su radio, y los coeficientes de la parábola $y=ax^2+k$ (el deslizador de $a$ salta el $0$, porque con $a=0$ la «parábola» sería una recta y el polinomio ya no tendría grado $4$). Antes de mirar, elige con los botones cuántos puntos de corte predices, de 0 a 4, y pulsa «Comprobar»: el laboratorio cuenta los cruces por cálculo y lleva el marcador de aciertos.
>
> Arrastra el centro naranja del círculo, o usa los deslizadores. Primero predice cuántos puntos de corte hay y pulsa «Comprobar»: los puntos verdes aparecen y el marcador cuenta tus aciertos. Si mueves algo, los puntos se ocultan y vuelves a predecir.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-lab-5

Para elegir qué hacer con una ecuación cualquiera, la figura resume el recorrido del capítulo.

*Diagrama: **Qué hacer con $f(x)=g(x)$.** Primero se pregunta si se puede despejar con álgebra: si sí, se despeja y se comprueba cada candidato en la ecuación original. Si no, se dibujan $f$ y $g$ y se cuentan los cruces. Si $f-g$ cambia de signo en un intervalo, se acorrala con bisección o con acercamientos hasta fijar las cifras que se piden; si no cambia, se ajusta la ventana. En todos los casos se termina verificando.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html#11-diagrama-9))

> **En la práctica.** **Dónde se resuelven ecuaciones sin despejar.** El punto de equilibrio de una empresa es el cruce de la curva de ingresos con la de costos. La oferta y la demanda de un mercado se cruzan en el precio de equilibrio. El GPS (sistema de posicionamiento global) ubica un receptor como el cruce de varios círculos, uno por satélite, y eso es un sistema no lineal. Las hojas de cálculo tienen botones como «Buscar objetivo» y «Solver», que hacen una bisección o un método parecido por dentro, y las bibliotecas de cálculo científico, como SciPy, traen funciones del estilo de `brentq` para este trabajo.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Una tercera tarifa C cobra $50$ fijos más $1$ por gigabyte. ¿Con cuántos gigabytes cuesta lo mismo que la A ($30+2x$)? ¿A partir de cuántos es más barata la C?

**Pista.** Resuelve $50+x=30+2x$, y luego $50+x<30+2x$.

**Solución.** $50+x=30+2x$ da $x=20$. $50+x<30+2x$ equivale a $20<x$: la C es más barata con más de $20$ gigabytes. A $20$ gigabytes ambas cuestan $70$.

**Ejercicio 11.2** ★☆☆. ¿Cuántas soluciones reales tiene $x^2=a$ para $a=-1$, $a=0$ y $a=4$? Respóndelo mirando las gráficas de $y=x^2$ y $y=a$.

**Pista.** Dibuja la parábola y una recta horizontal que sube.

**Solución.** Con $a=-1$ la recta queda debajo de la parábola: ninguna. Con $a=0$ la toca en el vértice: una ($x=0$). Con $a=4$ la corta dos veces: $x=\pm2$.

**Ejercicio 11.3** ★☆☆. Resuelve $x^2-3x-4\le0$ con la tabla de signos y dibuja la región que sombrearía la gráfica.

**Pista.** Factoriza: $x^2-3x-4=(x-4)(x+1)$. Como es $\le$, los ceros entran.

**Solución.** La parábola abre hacia arriba y tiene ceros $-1$ y $4$: es negativa entre ellos. La solución es el intervalo cerrado $[-1,4]$. En la gráfica, es la parte del eje $x$ donde la curva queda debajo del eje.

**Ejercicio 11.4** ★★☆. Resuelve $\dfrac{2}{x-1}\le1$ sin multiplicar por $x-1$.

**Pista.** Pasa todo a un lado: $h(x)=\frac2{x-1}-1=\frac{3-x}{x-1}$. Ceros y polos: $3$ y $1$.

**Solución.** Con $h=\frac{3-x}{x-1}\le0$, hay cero en $3$ (entra) y polo en $1$ (no entra). Para $x>3$, $h<0$; en $(1,3)$, $h>0$; para $x<1$, $h<0$. La solución es $(-\infty,1)\cup[3,\infty)$.

**Ejercicio 11.5** ★★☆. Resuelve $|x-4|=x+2$ dibujando las dos gráficas, y comprueba con álgebra.

**Pista.** La V de $|x-4|$ tiene vértice en $(4,0)$. Prueba $x+2=4-x$ (rama izquierda) y $x+2=x-4$ (rama derecha).

**Solución.** La recta $y=x+2$ cruza la V una sola vez, en la rama izquierda: $x+2=4-x$ da $x=1$, y $|1-4|=3=1+2$. La rama derecha daría $x+2=x-4$, que no tiene solución. Conjunto solución: $\{1\}$.

**Ejercicio 11.6** ★★☆. Aplica tres pasos de bisección a $h(x)=x^3-5$ en $[1,2]$. ¿Cuántos pasos garantizan un ancho menor que $0{,}01$?

**Pista.** $h(1)=-4$ y $h(2)=3$. Para el ancho, $\frac{1}{2^n}<0{,}01$.

**Solución.** $m=1{,}5$: $h=-1{,}625<0$, queda $[1{,}5;\ 2]$. $m=1{,}75$: $h\approx0{,}359>0$, queda $[1{,}5;\ 1{,}75]$. $m=1{,}625$: $h\approx-0{,}709<0$, queda $[1{,}625;\ 1{,}75]$. Como $2^7=128>100$, bastan $7$ pasos (ancho $1/128\approx0{,}0078$). El valor es $\sqrt[3]5\approx1{,}71$.

**Ejercicio 11.7** ★★☆. Muestra que $x^2=2^x$ tiene una solución negativa, e indica entre qué enteros está. ¿Cuántas soluciones tiene en total?

**Pista.** Toma $h(x)=x^2-2^x$ y evalúa en $-1$ y en $0$. Luego busca soluciones enteras positivas.

**Solución.** $h(-1)=1-\frac12>0$ y $h(0)=0-1<0$: hay una solución en $(-1,0)$ (teorema del valor intermedio). Además $x=2$ ($4=4$) y $x=4$ ($16=16$) lo son. En total son tres: $x\approx-0{,}77$, $2$ y $4$, que el dibujo de la parábola y la exponencial confirma.

**Ejercicio 11.8** ★★★. La hipérbola $xy=2$ y la recta $x+y=k$ forman un sistema. Resuélvelo para $k=3$ y decide, según $k$, cuántas soluciones tiene.

**Pista.** Sustituye $y=k-x$ en $xy=2$ y mira el discriminante de $x^2-kx+2=0$.

**Solución.** Con $k=3$: $x^2-3x+2=0$ da $x=1$ o $x=2$: las soluciones son $(1,2)$ y $(2,1)$. En general el discriminante es $k^2-8$: hay dos soluciones si $|k|>2\sqrt2$, una si $|k|=2\sqrt2$ (la recta toca la hipérbola) y ninguna si $|k|<2\sqrt2$.

## Con la IA

### Prompt para la IA: Resuelve y verifica mi inecuación

```
Te paso una inecuación racional, por ejemplo $\frac{x+1}{x-2}\ge\frac{1}{x}$, y mi solución con la tabla de signos. No me des la respuesta: dime en qué paso me equivoqué, por qué no se puede multiplicar por $x(x-2)$ sin mirar su signo y qué puntos nunca pueden entrar al conjunto solución. Luego dame una prueba en Python con una malla de puntos que confirme el resultado.
```

### Prompt para la IA: Cuántas soluciones antes de calcular

```
Dame cinco ecuaciones del tipo $f(x)=g(x)$ con una exponencial, un seno o un logaritmo, y pídeme que adivine cuántas soluciones tienen mirando las gráficas. Después de mi respuesta, muestra los cruces con una gráfica y calcula cada solución con una bisección en Python, y dime en cuáles el intervalo hay que elegirlo con cuidado.
```

## La idea clave

Una ecuación $f(x)=g(x)$ se puede leer de tres maneras equivalentes: como los $x$ que igualan dos fórmulas, como los ceros de $h=f-g$ y como los cruces de las gráficas de $f$ y $g$. La inecuación $f(x)>g(x)$ es la zona del eje donde la gráfica de $f$ queda arriba, y se resuelve hallando los ceros y los puntos fuera del dominio y probando un punto en cada intervalo. Cuando no hay despeje, como en $x=\cos x$, se dibuja, se cuenta el número de cruces y se acorrala cada uno con acercamientos o con bisección: un intervalo con cambio de signo y la mitad que lo conserva. Los sistemas no lineales son lo mismo en el plano: curvas que se cruzan, y la sustitución las reduce a una variable. Si no se puede despejar, se dibuja: las soluciones son los puntos donde las gráficas se cruzan.

## Pruébate

### Pruébate

- **¿Por qué resolver $f(x)=g(x)$ es lo mismo que hallar los ceros de $f-g$?**
  Respuesta: Porque restar $g(x)$ en los dos lados no cambia el conjunto solución, y $f(x)-g(x)=0$ es la definición de cero de $h=f-g$.
- **¿Cómo se ve en una gráfica que $f(x)<g(x)$?**
  Respuesta: Es la parte del eje $x$ donde la curva de $f$ queda debajo de la curva de $g$.
- **¿Qué puntos nunca entran en la solución de una inecuación racional, aunque sea $\le$?**
  Respuesta: Los puntos fuera del dominio, como los polos: ahí $h$ no existe.
- **¿Qué condición exige la bisección y qué falla sin ella?**
  Respuesta: $h(a)$ y $h(b)$ de signos opuestos; sin ella el intervalo puede no contener ningún cero que se detecte, como en una raíz doble.
- **¿Cuántos pasos de bisección bajan el ancho de $1$ a menos de $0{,}001$?**
  Respuesta: Diez, porque $2^{10}=1\,024>1\,000$.
- **¿Cuántas soluciones puede tener un sistema de un círculo y una parábola $y=ax^2+k$?**
  Respuesta: De $0$ a $4$, porque al sustituir queda un polinomio de grado $4$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método de Newton y por qué converge mucho más rápido que la bisección cuando funciona?
   Pista: busca «método de Newton-Raphson».
2. ¿Por qué iterar $x\mapsto\cos x$ en una calculadora converge a la solución de $x=\cos x$?
   Pista: busca «iteración de punto fijo» y «número de Dottie».
3. ¿Qué dice el teorema de Abel-Ruffini sobre las ecuaciones que no se pueden despejar con radicales?
   Pista: busca «teorema de Abel-Ruffini».
4. ¿Cómo se resuelve un sistema no lineal con más de dos incógnitas por computadora?
   Pista: busca «método de Newton para sistemas» y `scipy.optimize.fsolve`.
5. ¿Qué es la aritmética de intervalos y cómo certifica que una ecuación no tiene soluciones?
   Pista: busca «aritmética de intervalos».

## Para saber más

### Para saber más

- [Teorema del valor intermedio](https://es.wikipedia.org/wiki/Teorema_del_valor_intermedio) · la garantía de que un cambio de signo encierra un cero, en español
- [Método de la bisección](https://es.wikipedia.org/wiki/M%C3%A9todo_de_bisecci%C3%B3n) · el algoritmo y su error, en español
- [scipy.optimize.brentq](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.brentq.html) · la función que usa la práctica, en inglés
- [Dottie number](https://en.wikipedia.org/wiki/Dottie_number) · la solución de x=\cos x, en inglés
- [GeoGebra: Intersect command](https://geogebra.github.io/docs/manual/en/commands/Intersect/) · el comando Intersect de la práctica (Intersección en la interfaz en español), en inglés
