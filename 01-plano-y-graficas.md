---
titulo: "El plano cartesiano y la gráfica de una función"
curso: "Funciones"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El plano cartesiano y la gráfica de una función

*Una fórmula dice qué hacerle a cada número; una tabla anota unos cuantos resultados; una curva los muestra todos a la vez. Las tres son la misma función vista de tres maneras, y la curva es la que se entiende de un vistazo. Este capítulo enseña a pasar de una a otra: a ubicar pares en el plano, a dibujar la gráfica de una función como el conjunto de sus puntos, a decidir cuándo una curva es la gráfica de una función y a leer en ella ceros, signo, crecimiento, extremos y simetrías antes de calcular nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El plano cartesiano y los pares ordenados

En una partida de batalla naval nadie dice «tu barco está por ahí». Se dice «B7»: una letra para la columna, un número para la fila. Dos datos, en un orden fijo, bastan para señalar una casilla entre cien. El plano cartesiano hace lo mismo con números reales: dos números, en un orden fijo, señalan un punto entre infinitos.

> **Imagínalo así.** Piensa en el plano de una ciudad con calles numeradas. Para llegar a una esquina te dicen «camina tres cuadras hacia el este y luego dos hacia el norte». Si caminas primero dos al norte y luego tres al este, llegas a otra esquina. Un par ordenado es esa instrucción: el orden cambia el destino, y el punto de partida (el origen) es el mismo para todos.

Dos rectas numéricas perpendiculares que se cortan en el cero (el **origen**, *origin*) forman los **ejes** (*axes*): el horizontal es el **eje $x$** y el vertical el **eje $y$**. Cada punto del plano queda descrito por un **par ordenado** (*ordered pair*) $(a, b)$, con la **abscisa** (*abscissa*) $a$, cuánto se avanza en horizontal, y la **ordenada** (*ordinate*) $b$, cuánto se sube o se baja. Ya conoces este objeto de [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/05-producto-cartesiano-y-relaciones.html): el plano es el **producto cartesiano** (*Cartesian product*) $\mathbb{R}\times\mathbb{R}=\mathbb{R}^2$, y $(a,b)=(c,d)$ solo si $a=c$ y $b=d$. Por eso $(3,2)\neq(2,3)$.

*Diagrama: **El plano y sus cuadrantes.** Una cuadrícula de $-4$ a $4$ en $x$ y de $-3$ a $3$ en $y$, con los ejes y los cuadrantes I a IV rotulados. Cinco puntos: $A(3,2)$ con líneas punteadas hasta los ejes, $B(2,3)$, $C(-2,1)$, $D(-3,-2)$ y $E(2,-2)$. A la derecha, cómo se lee un par, por qué el orden importa y el signo de las coordenadas en cada cuadrante.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-1))

Los ejes dividen el plano en cuatro **cuadrantes** (*quadrants*), que se numeran en sentido contrario a las agujas del reloj desde el de arriba a la derecha. Un punto sobre un eje no está en ningún cuadrante. Con las letras $x$ e $y$ se nombran las coordenadas de un punto cualquiera, y la distancia entre $(x_1,y_1)$ y $(x_2,y_2)$ sale del teorema de Pitágoras:

$$
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}.\tag{1.1}
$$

Una advertencia práctica: la cuadrícula puede tener una escala distinta en cada eje. Cuando importan los ángulos y las formas (un círculo debe verse redondo), se usa la misma escala en los dos.

> **Laboratorio interactivo: Juego de coordenadas: el laboratorio dicta un par y tú lo marcas; luego marca un punto y tú dices el par, con un marcador de aciertos**
>
> Elige uno de los dos juegos. En el primero, el laboratorio dicta un par, por ejemplo $(3,-2)$, y tú lo marcas tocando la cuadrícula (o con los deslizadores y el botón). En el segundo, el laboratorio marca un punto y tú fijas $x$ e $y$ y respondes. El marcador cuenta aciertos, racha y mejor racha; si inviertes el orden de las coordenadas, el laboratorio te lo dice.
>

>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-lab-3

*Diagrama: **El mismo par, dos pantallas.** A la izquierda, el plano matemático: el origen abajo a la izquierda y el eje $y$ hacia arriba, con el punto $(3,2)$. A la derecha, el sistema de una pantalla: el origen arriba a la izquierda y el eje $y$ hacia abajo, con el mismo par $(3,2)$ más abajo. Debajo, la conversión $y_{\text{pantalla}}=\text{alto}-\text{escala}\cdot y$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-2))

## La gráfica como conjunto de puntos (x, f(x))

Una función $f\colon A\to\mathbb{R}$, con $A\subseteq\mathbb{R}$, asigna a cada $x\in A$ un único número $f(x)$. Si el curso de Lógica y conjuntos la presentó como un conjunto de pares, aquí ese conjunto se dibuja. Con una fórmula, una tabla y una gráfica se ve lo mismo desde tres lados.

**Definición 1.1** (gráfica de una función). La **gráfica** (*graph*) de $f\colon A\to\mathbb{R}$ es el conjunto de puntos del plano

$$
\operatorname{Gr}(f)=\{(x,\,f(x)) : x\in A\}\subseteq\mathbb{R}^2.
$$

Con $f(x)=x^2-1$ y $A=\mathbb{R}$: $f(-2)=3$, $f(-1)=0$, $f(0)=-1$, $f(1)=0$, $f(2)=3$. Los puntos $(-2,3)$, $(-1,0)$, $(0,-1)$, $(1,0)$ y $(2,3)$ están en la gráfica; $(1,2)$ no, porque $f(1)=0\neq 2$. Contraejemplo para la idea de que la tabla es la gráfica: entre $x=0$ y $x=1$ la tabla no dice nada, y la gráfica sí; para saber qué hay ahí se calcula, por ejemplo, $f(0{,}5)=-0{,}75$.

*Diagrama: **Tres vistas de $f(x)=x^2-1$.** A la izquierda, la fórmula y una máquina que recibe $x$ y devuelve $x^2-1$. En el centro, una tabla de $x=-2$ a $2$ con los valores $3, 0, -1, 0, 3$ y la fila $x=2$ resaltada. A la derecha, la gráfica: una parábola que pasa por los cinco puntos de la tabla, con $(2,3)$ resaltado. Las flechas dicen «evaluar» (de la fórmula a la tabla) y «marcar» (de la tabla a la gráfica).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-3))

> **Laboratorio interactivo: Lee la gráfica: arrastra un punto sobre la curva y mira cómo se llena la tabla de valores**
>
> Elige una función y arrastra el punto naranja a lo largo de la curva; avanza de medio en medio. Cada posición nueva agrega una fila $(x,f(x))$ a la tabla y deja un punto verde en la gráfica. Si el punto sale del dominio (la raíz en un $x$ negativo, la tarifa fuera de $0<x\le 6$), la lectura te lo dice y la tabla no cambia. «Llenar de −3 a 3» completa la tabla de un golpe.
>
> Arrastra el punto naranja a lo largo de la curva (avanza de medio en medio), o usa el deslizador. Cada posición nueva agrega una fila a la tabla.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-lab-2

Una función no siempre viene dada por una sola fórmula. Un estacionamiento cobra 1 por cada bloque de dos horas, o fracción: $f(x)=1$ si $0<x\le 2$, $f(x)=2$ si $2<x\le 4$ y $f(x)=3$ si $4<x\le 6$. Su gráfica son tres escalones: en cada salto, un círculo hueco marca el extremo que **no** pertenece al tramo y un punto lleno el que sí. En $x=2$ el valor es $1$, no $2$: la gráfica distingue lo que la fórmula dice con una desigualdad.

**Observación 1.2** (una ventana no es la gráfica). Una pantalla muestra un rectángulo, por ejemplo $[-6,6]\times[-4,4]$, pero la gráfica de $x^3-3x$ sigue hacia arriba y hacia abajo sin fin. Dibujar es mirar por una ventana: si la ventana es chica, curvas distintas se parecen (cerca del origen, $x^3-3x$ casi se confunde con la recta $-3x$); si es grande, un detalle chico desaparece. Por eso las conclusiones sobre «lo que pasa lejos» se justifican con tablas, factorizaciones o argumentos, no solo con el dibujo.

## Curvas que son gráficas y curvas que no: la prueba de la recta vertical

No toda curva dibujada en el plano es la gráfica de una función. Piensa en un círculo: arriba de $x=1$ hay un punto y abajo hay otro. Si fuera la gráfica de $f$, el número $f(1)$ tendría dos valores, y una función da uno solo. Esa observación se vuelve un criterio.

**Teorema 1.3** (prueba de la recta vertical). Sea $C\subseteq\mathbb{R}^2$ un conjunto de puntos. $C$ es la gráfica de alguna función si y solo si toda recta vertical $x=a$ corta a $C$ en a lo sumo un punto. En ese caso, el **dominio** (*domain*; el conjunto de los $x$ donde la función está definida, tema del [capítulo 2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html)) es el conjunto de las $a$ para las que la recta corta a $C$ en un punto, y $f(a)$ es la altura de ese punto.

La idea de esta **prueba de la recta vertical** (*vertical line test*): «un solo valor de $y$ por cada $x$» es lo mismo que «un solo corte por cada vertical».

**Demostración · [Teorema 1.3](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#c01-recta-vertical).** Si $C=\operatorname{Gr}(f)$ y $x=a$ corta a $C$ en $(a,y)$, entonces $a\in A$ e $y=f(a)$; hay un único candidato. Recíprocamente, si cada vertical corta a lo sumo una vez, sea $A$ el conjunto de las $a$ donde corta, y sea $f(a)$ la altura del único punto de corte. Entonces $f\colon A\to\mathbb{R}$ es una función y $\operatorname{Gr}(f)=C$. $\blacksquare$

∎

Este resultado es el [capítulo 7 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html) vuelto dibujo: una relación es función cuando cada primera coordenada aparece con una sola segunda. La prueba exige mirar **todas** las verticales, también las que quedan fuera de la ventana de dibujo, y una recta que no corta nada no estropea nada: solo dice que ese $x$ no está en el dominio.

*Diagrama: **Cuatro curvas, una recta vertical en $x=1$.** La parábola $y=x^2-1$: un punto de corte, sí es gráfica de función. El círculo $x^2+y^2=4$: dos puntos, no lo es. La parábola acostada $x=y^2$: dos puntos, no lo es. Una tarifa en escalones, con círculos huecos y puntos llenos: un solo punto por vertical, sí lo es (en cada salto cuenta solo el punto lleno).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-4))

> **Laboratorio interactivo: La recta vertical: barre una recta sobre distintas curvas y mira cuándo corta más de una vez**
>
> Elige una de siete curvas (una es una tarifa a trozos distinta de la del texto) y mueve la recta vertical $x=a$ arrastrando sobre la gráfica, con el deslizador o con «Barrer». Los puntos verdes son los cortes, y la lectura los lista. Las franjas naranjas marcan todos los $a$ para los que hay dos cortes o más: si no hay ninguna, la curva pasa la prueba en esta ventana.
>
> Arrastra sobre la gráfica para mover la recta vertical, o usa el deslizador (con el teclado, de a 0,05).
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-lab-1

**Ejemplo 1.4** (dos parábolas, una función y una no). La parábola $y=x^2$ pasa la prueba: a cada $x$ le toca un solo $y=x^2$. La parábola acostada $x=y^2$ es la misma curva reflejada en la recta $y=x$ (intercambiar $x$ e $y$), y no la pasa: con $x=4$ hay dos puntos, $(4,2)$ y $(4,-2)$. Una curva puede ser función y su reflejo no; esa observación reaparece en el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html), donde reflejar una función en $y=x$ da la inversa solo si la función es inyectiva.

Algunas curvas que fallan se arreglan quedándose con un pedazo. Del círculo se puede tomar el semicírculo de arriba, que sí pasa la prueba, o el de abajo. Una función bien definida puede tener una gráfica con saltos, como la tarifa, o con huecos en el dominio (los $x$ donde no está definida), como $y=\sqrt{x}$, que no existe para $x<0$. Lo único que se prohíbe es que una vertical corte dos veces.

## Estudio descriptivo: ceros, signo, crecimiento, extremos y simetrías a simple vista

Una vez que se tiene la gráfica, se pueden leer propiedades sin calcular. Se usa la función $f(x)=x^3-3x$ como ejemplo continuo, la misma de la práctica de este capítulo.

**Definición 1.5** (lo que se lee en una gráfica). Sea $f\colon A\to\mathbb{R}$ y sea $I$ un intervalo contenido en $A$.

- Un **cero** o **raíz** (*zero*, *root*) de $f$ es un $x$ con $f(x)=0$: ahí la gráfica toca el eje $x$.
- $f$ es **positiva** (**negativa**) en $I$ si $f(x)>0$ ($f(x)<0$) para todo $x\in I$; es el **signo** de $f$.
- $f$ es **creciente** (*increasing*) en $I$ si $x_1<x_2$ implica $f(x_1)<f(x_2)$, y **decreciente** si implica $f(x_1)>f(x_2)$.
- $f$ tiene un **máximo local** (*local maximum*) en $c$ si $f(x)\le f(c)$ para los $x$ cercanos a $c$, y un **mínimo local** si $f(x)\ge f(c)$; los dos son **extremos locales**. Si la desigualdad vale en todo el dominio, el extremo es **absoluto**.
- $f$ puede tener una **simetría** (*symmetry*) a simple vista: respecto del eje $y$ (se llama *par*) o respecto del origen, con un giro de $180^\circ$ (se llama *impar*). La definición con fórmulas está en el [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html).

Es la definición intuitiva; el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html) trata las funciones monótonas con cuidado, y el [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html), las pares e impares con precisión. Los extremos se encuentran en [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html) con la derivada; aquí se leen en el dibujo.

Los conceptos son independientes: una función puede ser negativa y creciente a la vez, o positiva y decreciente. En $f(x)=x^3-3x$, sobre $(0,1)$ la gráfica está bajo el eje y baja; sobre $(1,\sqrt3)$ sigue bajo el eje, pero ya sube. El signo mira de qué lado del eje $x$ está la curva; el crecimiento, hacia dónde va. Por eso en la práctica se estudian por separado y después se juntan en una tabla.

Con $f(x)=x^3-3x=x(x^2-3)$: los ceros son $-\sqrt3$, $0$ y $\sqrt3$. Para $x<-\sqrt3$ los tres factores $x$, $x-\sqrt3$ y $x+\sqrt3$ son negativos, y su producto es negativo; el signo cambia en cada cero: $f<0$, $f>0$, $f<0$, $f>0$ de izquierda a derecha. La gráfica sube hasta $(-1,2)$, baja hasta $(1,-2)$ y vuelve a subir. Esos dos puntos son un máximo y un mínimo **locales**, no absolutos: la función toma valores tan grandes o tan negativos como se quiera. Y es simétrica respecto del origen (impar), porque $f(-x)=-x^3+3x=-f(x)$: al punto $(-1,2)$ le corresponde $(1,-2)$.

*Diagrama: **Leer $f(x)=x^3-3x$.** La gráfica de $x=-2{,}1$ a $2{,}1$. Los ceros $-\sqrt3$, $0$ y $\sqrt3$ en verde sobre el eje; el máximo local $(-1,2)$ y el mínimo local $(1,-2)$ en morado; las zonas entre la curva y el eje, en verde donde $f>0$ y en naranja donde $f<0$. A la derecha, una lista de lo que se lee: ceros, signo, extremos, crecimiento y simetría.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-5))

Lo que se lee se organiza en una **tabla de signo y variación** (*sign and variation table*), la herramienta de toda la matemática de este curso: una fila con los $x$ importantes, otra con el signo de $f$ y otra con las flechas que dicen si $f$ sube o baja.

*Diagrama: **Tabla de signo y variación de $x^3-3x$.** Fila de $x$: $-\infty$, $-\sqrt3$, $-1$, $0$, $1$, $\sqrt3$, $+\infty$. Fila de signo: $-,+,+,-,-,+$, con los ceros marcados en $-\sqrt3$, $0$ y $\sqrt3$. Fila de variación: $f$ sube hasta el $2$ en $x=-1$, baja hasta el $-2$ en $x=1$ y vuelve a subir, con $0$ en los tres ceros. Los extremos locales están donde cambia el sentido de la flecha.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-6))

> **Laboratorio interactivo: Estudio a simple vista: sobre una gráfica, marca ceros, intervalos de signo y de crecimiento y extremos, y compara con la respuesta**
>
> Elige una de cuatro funciones y, con el modo «ceros» o «extremos», toca la gráfica para poner marcadores (otro toque encima los quita; hay un deslizador para el teclado). Los marcadores parten el eje en tramos: dale a cada tramo su signo y, entre tus extremos, su crecimiento, pulsando el botón del tramo. Elige también la simetría. «Comparar» muestra los puntos verdaderos, sombrea el signo y marca cada tramo como acertado o no.
>
> Toca la gráfica para poner un marcador (otro toque encima lo quita). Después de marcar, aparecen debajo los tramos entre tus marcadores: dales su signo y su crecimiento.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-lab-4

### Práctica (en el navegador): Lee la gráfica de $x^3-3x$ en GeoGebra

Entra a la calculadora gráfica de GeoGebra (https://www.geogebra.org/calculator, gratuita y sin registro). En la barra de entrada escribe `f(x) = x^3 - 3x`. Después escribe `Raíz(f)` y `Extremo(f)`: aparecen los puntos del eje $x$ donde la curva se anula y las cimas y valles. Escribe `Punto(f)` y arrastra el punto que aparece sobre la curva, mirando cómo cambian sus coordenadas. Por último, escribe `g(x) = f(-x)` y compara las dos gráficas.

**Qué observar:** los ceros (aproximadamente $-1{,}73$, $0$ y $1{,}73$), el máximo $(-1,2)$ y el mínimo $(1,-2)$ aparecen antes de calcular nada, y la gráfica de $g$ coincide con la de $-f$ (es decir, $f$ es impar): el giro de $180^\circ$ la deja igual.

## Ecuaciones y curvas: la gráfica de una ecuación en x e y

Una función tiene la forma $y=f(x)$, pero se pueden escribir relaciones más libres entre $x$ e $y$. La **gráfica de una ecuación** (*graph of an equation*) en $x$ e $y$ es el conjunto de los puntos $(x,y)$ del plano que la cumplen. Si la ecuación es $y=f(x)$, es la gráfica de $f$, y entonces la prueba de la recta vertical pasa. Pero con $x^2+y^2=4$ o con $y^2=x$ la prueba falla, y con razón.

Para ver por qué, se **despeja** $y$. Si $x^2+y^2=4$, entonces $y^2=4-x^2$, y para $|x|\le2$ se obtiene $y=\pm\sqrt{4-x^2}$: **dos** ramas. Con $x=1$, los puntos son $(1,\sqrt3)$ y $(1,-\sqrt3)$. Con $x=2$, $y=0$ y las dos ramas se juntan. Con $|x|>2$ no hay puntos. De la misma manera, $y^2=x$ da $y=\pm\sqrt{x}$ para $x\ge0$.

*Diagrama: **El círculo como unión de dos gráficas.** A la izquierda, $x^2+y^2=4$ con la vertical $x=1$ cortándolo dos veces. En el centro, la rama $y=\sqrt{4-x^2}$, el semicírculo de arriba, que pasa la prueba. A la derecha, $y=-\sqrt{4-x^2}$, el semicírculo de abajo, que también la pasa. Entre los paneles, los signos «=» y «∪»: el círculo es la unión de las gráficas de las dos funciones.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-7))

Dos casos extremos ayudan a no confiarse. La ecuación $x^2+y^2=0$ solo la cumple $(0,0)$, porque una suma de cuadrados es cero solo si cada uno lo es: su gráfica es un único punto. Y $x^2+y^2=-1$ no la cumple ningún punto real, así que su gráfica es el conjunto vacío. Una ecuación puede dar una curva, varias, un punto o nada, y solo mirando los puntos que la cumplen se sabe cuál.

Una ecuación así **define implícitamente** (*implicit equation*) varias funciones, una por cada rama: $y=\sqrt{4-x^2}$ y $y=-\sqrt{4-x^2}$, las dos con dominio $[-2,2]$. Es la primera vez que aparece una regla que se repite en todo el curso: para dibujar una relación, se la parte en pedazos que sí son funciones.

> **Laboratorio interactivo: Ecuación y curva: escribe x² + y² = 4 o y² = x y mira qué puntos de una malla fina la cumplen**
>
> Escribe una ecuación en $x$ e $y$ (o elige una de las seis del menú) y elige el paso de la malla, de $1$ a $0{,}05$. Los puntos verdes de la malla la cumplen exactamente; los azules están a menos de medio paso de la curva. Al achicar el paso, la nube se afina hasta dibujar la curva. La lectura aplica la prueba de la recta vertical a lo dibujado y dice si la ecuación es la gráfica de una función.
>
> Escribe con x, y, + − * / ^, paréntesis, abs(…) y sqrt(…); por ejemplo y^2 = x, x*y = 1 o abs(x) + abs(y) = 3. Achica el paso de la malla y mira cómo la nube se afina hasta ser la curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-lab-5

Que la malla «casi cumpla» es un recurso de dibujo: una computadora no puede resolver la ecuación en cada punto del plano, así que evalúa $F(x,y)=\text{lado izquierdo}-\text{lado derecho}$ en una malla y marca donde $F$ está cerca de cero. Así dibujan las curvas implícitas los programas de gráficas.

## La recta, la parábola y el círculo como primeros ejemplos (las cónicas están en Geometría)

Tres familias de curvas bastan para empezar. Se presentan con la ecuación que las define; las demás cónicas (elipse, hipérbola) y las curvas inclinadas se estudian en [Geometría](https://aaramirez.github.io/mate-geometria/temario.html).

**La recta** $y=mx+n$ es la gráfica de una función. El número $m$ es la **pendiente** (*slope*): por cada unidad que se avanza en $x$, $y$ cambia en $m$. El número $n$ es la **ordenada al origen** (*y-intercept*): la altura donde la recta corta el eje $y$. Con $m=\tfrac12$ y $n=1$, por cada 2 pasos a la derecha sube 1. Las rectas verticales $x=a$ no son gráficas de funciones: una vertical contiene a toda una columna de puntos.

**La parábola** $y=ax^2+bx+c$, con $a\ne0$, también es la gráfica de una función. Abre hacia arriba si $a>0$ y hacia abajo si $a<0$, y tiene un eje de simetría vertical que pasa por su punto más alto o más bajo, el **vértice** (*vertex*). Por ejemplo, $y=x^2-2x-3=(x-3)(x+1)$ corta el eje $x$ en $-1$ y $3$, tiene su eje en $x=1$ (el punto medio de los ceros) y su vértice en $(1,-4)$, porque $f(1)=1-2-3=-4$.

**El círculo** de centro $(h,k)$ y radio $r>0$ es el conjunto de los puntos a distancia $r$ de $(h,k)$. Por la distancia de [(1.1)](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#eq:c01-distancia), su ecuación es

$$
(x-h)^2+(y-k)^2=r^2.\tag{1.2}
$$

No es la gráfica de una función, pero se parte en dos: $y=k\pm\sqrt{r^2-(x-h)^2}$.

*Diagrama: **Las tres primeras curvas.** A la izquierda, la recta $y=\tfrac12x+1$ con su ordenada $n=1$ y el triángulo de la pendiente (2 a la derecha, 1 arriba). En el centro, la parábola $y=x^2-2x-3$ con sus ceros en $-1$ y $3$, su eje en $x=1$ y su vértice $(1,-4)$. A la derecha, el círculo de centro $(1{,}5;\,1{,}5)$ y radio 2. Abajo, una nota: las cónicas completas están en Geometría.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-8))

El orden en que se llegó a todo esto no es casual. Las dos ideas, una ecuación para una curva y una curva para una ecuación, se fueron juntando durante siglos.

*Diagrama: **Cómo se fue fijando la idea.** Una línea de tiempo con cuatro hitos: hacia 1350, Oresme representa cantidades como alturas sobre una línea; en 1637, Descartes y Fermat ligan ecuaciones y curvas con coordenadas; en 1748, Euler define la función como una expresión con variables; en 1837, Dirichlet propone que basta una regla que a cada $x$ le asigne un solo $y$. Abajo, dónde vive hoy la idea: GeoGebra y Desmos, Matplotlib, la hoja de cálculo y la pantalla del celular.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#01-diagrama-9))

La palabra «cartesiano» viene de Descartes (*Cartesius*, en latín), cuyo apéndice *La Géométrie* (1637) cierra el *Discurso del método*. Euler, en su *Introductio in analysin infinitorum* (1748), puso las funciones en el centro de la matemática; la definición de Dirichlet, la de este curso, aceptó que una función no necesita fórmula.

> **En la práctica.** **Coordenadas en la pantalla.** Cada vez que una computadora dibuja una gráfica convierte pares $(x,y)$ en **píxeles** (*pixels*, los puntitos de la pantalla). En los lienzos de un navegador (el `canvas` de HTML, un lienzo para dibujar, o un SVG, un dibujo hecho de formas) y en la mayoría de las pantallas, el origen está arriba a la izquierda y la $y$ **crece hacia abajo**: por eso los programas de gráficas invierten la altura, como en la fórmula del primer diagrama. Matplotlib, GeoGebra, Desmos y la hoja de cálculo hacen esa conversión por ti y dibujan el eje $y$ hacia arriba. En una hoja de cálculo, un «gráfico de dispersión» es justamente un conjunto de pares $(x,y)$; si unes los puntos con líneas, estás aproximando la gráfica de una función con una tabla.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Di en qué cuadrante está cada punto: $(-3,5)$, $(2,-7)$, $(-4,-1)$, $(6,1)$ y $(0,6)$.

**Pista.** Mira primero el signo de $x$ y luego el de $y$. Un cero en una coordenada significa que está sobre un eje.

**Solución.** $(-3,5)$ está en el II; $(2,-7)$, en el IV; $(-4,-1)$, en el III; $(6,1)$, en el I. El punto $(0,6)$ está sobre el eje $y$ y no está en ningún cuadrante.

**Ejercicio 1.2** ★☆☆. Para $f(x)=x^2-2x$, completa la tabla de $x=-1$ a $x=3$ y marca los puntos. ¿Dónde corta la gráfica el eje $x$?

**Pista.** Calcula $f(-1), f(0), f(1), f(2)$ y $f(3)$. Los cortes con el eje $x$ son los $x$ con $f(x)=0$.

**Solución.** Los valores son $3, 0, -1, 0, 3$, así que pasa por $(-1,3)$, $(0,0)$, $(1,-1)$, $(2,0)$ y $(3,3)$. Corta el eje $x$ en $0$ y $2$, que son las soluciones de $x(x-2)=0$.

**Ejercicio 1.3** ★☆☆. Aplica la prueba de la recta vertical a estas curvas: (a) $y=|x|$; (b) $y^2=x^2$; (c) $x=3$; (d) $x^2+y^2=1$.

**Pista.** Para cada una, elige un $x$ y cuenta los $y$ que le tocan.

**Solución.** (a) Pasa: cada $x$ tiene un solo $y=|x|$. (b) No pasa: $y=\pm x$, y con $x=1$ salen $y=1$ e $y=-1$; son dos rectas que se cruzan. (c) No pasa: es una recta vertical y contiene todos los $y$ para $x=3$. (d) No pasa: con $x=0$ salen $y=1$ e $y=-1$.

**Ejercicio 1.4** ★★☆. ¿Cuáles de estos puntos están en la gráfica de $f(x)=x^3-3x$: $(1,2)$, $(-2,-2)$, $(2,2)$ y $(0,0)$?

**Pista.** Un punto $(a,b)$ está en la gráfica si y solo si $f(a)=b$.

**Solución.** $f(1)=-2\ne2$: $(1,2)$ no está. $f(-2)=-8+6=-2$: sí. $f(2)=8-6=2$: sí. $f(0)=0$: sí.

**Ejercicio 1.5** ★★☆. Estudia $f(x)=x^2-4$ como en el capítulo: ceros, signo, crecimiento, extremo y simetría.

**Pista.** Factoriza $x^2-4=(x-2)(x+2)$. La gráfica es una parábola que abre hacia arriba.

**Solución.** Ceros: $-2$ y $2$. Signo: positiva para $x<-2$ y para $x>2$, negativa en $(-2,2)$. Decrece hasta $x=0$ y crece después; el mínimo es $(0,-4)$ y es absoluto, porque $x^2\ge0$ da $f(x)\ge-4$. No tiene máximo. Es par: $f(-x)=x^2-4=f(x)$.

**Ejercicio 1.6** ★★☆. Sobre la circunferencia $x^2+y^2=25$: halla los $y$ que corresponden a $x=3$, escribe dos funciones cuya unión de gráficas sea la circunferencia y da su dominio.

**Pista.** Despeja $y^2$ y toma las dos raíces.

**Solución.** Con $x=3$, $y^2=16$ e $y=\pm4$. Las funciones son $y=\sqrt{25-x^2}$ y $y=-\sqrt{25-x^2}$, las dos con dominio $[-5,5]$. En $x=\pm5$ valen $0$ y las dos ramas se tocan.

**Ejercicio 1.7** ★★★. Demuestra que si $f$ es par, su gráfica es simétrica respecto del eje $y$, y que si $f$ es impar y $0\in\operatorname{dom}f$, entonces $f(0)=0$.

**Pista.** Para lo primero, si $(x,y)$ está en la gráfica, ¿qué vale $f(-x)$? Para lo segundo, usa $x=0$ en $f(-x)=-f(x)$.

**Solución.** Si $(x,y)\in\operatorname{Gr}(f)$, entonces $y=f(x)=f(-x)$, así que $(-x,y)$ también está en la gráfica, y $(-x,y)$ es el reflejo de $(x,y)$ en el eje $y$. Si $f$ es impar, $f(0)=f(-0)=-f(0)$, es decir $2f(0)=0$ y $f(0)=0$.

**Ejercicio 1.8** ★★★. Describe la curva $(x-1)^2+(y+2)^2=9$: qué figura es, si es gráfica de una función y qué valores de $y$ tiene sobre $x=1$. ¿Entre qué valores de $x$ hay puntos?

**Pista.** Compárala con [(1.2)](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html#eq:c01-circulo): identifica $h$, $k$ y $r$.

**Solución.** Es el círculo de centro $(1,-2)$ y radio $3$. No es la gráfica de una función. Con $x=1$ queda $(y+2)^2=9$, es decir $y=1$ o $y=-5$. Hay puntos para $x\in[-2,4]$, de $1-3$ a $1+3$. Se parte en $y=-2\pm\sqrt{9-(x-1)^2}$.

## Con la IA

### Prompt para la IA: Dame curvas para la prueba de la recta

```
Dame diez curvas en el plano, con su ecuación, y para cada una pídeme que decida si es la gráfica de una función usando la prueba de la recta vertical. No me des la respuesta: espera la mía, dime si acerté y, si me equivoco, dame el valor de $x$ donde la vertical corta dos veces.
```

### Prompt para la IA: Estudia mi función

```
Voy a escribir una función cuadrática o cúbica sencilla. Yo te daré los ceros, el signo, el crecimiento, los extremos y la simetría que leo en su gráfica; revisa cada afirmación, dime cuál es falsa y por qué, y pídeme que dibuje de nuevo la parte equivocada antes de darme la solución.
```

## La idea clave

Una función se ve completa en su gráfica: la tabla y la fórmula son otras vistas del mismo objeto. La gráfica de $f$ es el conjunto de los puntos $(x,f(x))$, y una curva es la gráfica de una función exactamente cuando ninguna recta vertical la corta dos veces. De la gráfica se leen ceros, signo, crecimiento, extremos y simetrías sin calcular. Cuando una curva no pasa la prueba, como el círculo, se parte en ramas que sí la pasan.

## Pruébate

### Pruébate

- **¿Por qué $(3,2)$ y $(2,3)$ son puntos distintos?**
  Respuesta: Porque en un par ordenado importa el orden: la primera coordenada es la horizontal y la segunda la vertical.
- **¿Cómo se define la gráfica de $f$?**
  Respuesta: Como el conjunto de los puntos $(x,f(x))$ con $x$ en el dominio.
- **¿Qué dice la prueba de la recta vertical?**
  Respuesta: Que una curva es la gráfica de una función si y solo si toda recta vertical la corta a lo sumo una vez.
- **¿Una curva con un salto puede ser la gráfica de una función?**
  Respuesta: Sí, mientras cada vertical la corte una sola vez, como la tarifa por tramos.
- **¿Cómo se ve que $f$ es impar en su gráfica?**
  Respuesta: Un giro de $180^\circ$ en torno al origen la deja igual, es decir, $f(-x)=-f(x)$.
- **¿Por qué el círculo no es la gráfica de una función?**
  Respuesta: Porque todo $x$ con $|x|<r$ tiene dos valores de $y$, $\pm\sqrt{r^2-x^2}$ (los extremos $x=\pm r$ tienen uno solo).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo es la gráfica de la función de Dirichlet, que vale $1$ en los racionales y $0$ en los irracionales, y por qué no se puede dibujar?
   Pista: busca «Dirichlet function graph».
2. ¿Qué dice el teorema de la función implícita y cuándo una curva se puede escribir, cerca de un punto, como $y=f(x)$?
   Pista: busca «implicit function theorem».
3. ¿Qué son las coordenadas polares y qué curvas se vuelven sencillas en ellas?
   Pista: busca «polar coordinates curves».
4. ¿Por qué Descartes usó las primeras letras del alfabeto para lo conocido y las últimas para las incógnitas?
   Pista: busca «Descartes La Géométrie notation x y z».
5. ¿Cómo se representa una función de dos variables, y qué reemplaza a la prueba de la recta vertical?
   Pista: busca «graph of a function of two variables surface».

## Para saber más

### Para saber más

- [GeoGebra, calculadora gráfica](https://www.geogebra.org/calculator) · para dibujar funciones y ecuaciones y arrastrar puntos, gratuita
- [Desmos, calculadora gráfica](https://www.desmos.com/calculator) · otra calculadora gráfica en el navegador, en inglés y en español
- [René Descartes en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Descartes/) · su vida y La Géométrie, en inglés
- [Cartesian coordinate system](https://en.wikipedia.org/wiki/Cartesian_coordinate_system) · historia y usos de las coordenadas, en inglés
- [Vertical line test](https://en.wikipedia.org/wiki/Vertical_line_test) · la prueba de la recta vertical con ejemplos, en inglés
