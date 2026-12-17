---
titulo: "Funciones trigonométricas inversas y ecuaciones trigonométricas"
curso: "Funciones"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones trigonométricas inversas y ecuaciones trigonométricas

*Una calculadora responde «30°» cuando le preguntas qué ángulo tiene seno 1/2, aunque 150°, 390° y una infinidad más también lo tienen. Para que la pregunta tenga una sola respuesta hay que decidir de antemano en qué tramo de la onda se mira. Esa decisión crea el arcoseno, el arcocoseno y la arcotangente; con ella se resuelven ecuaciones como sen x = 1/2 sin perder ninguna de sus infinitas soluciones, y se entiende por qué calcular el ángulo de un punto exige la función atan2 y no solo arctan(y/x).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Por qué el seno no tiene inversa y cómo se restringe

Pregunta: ¿qué ángulo tiene seno $\tfrac12$? La calculadora dice $\pi/6$ (30°). Pero en el círculo, la altura $\tfrac12$ se alcanza en $\pi/6$, en $5\pi/6$ y, dando vueltas, en $13\pi/6$, en $-7\pi/6$ y en infinitos ángulos más. Una máquina que a una misma entrada le responde con infinitas salidas no es una función. Y el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html) dejó claro cuándo una función se puede invertir: [Definición 4.10](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-inversa) pide que sea inyectiva, y [Teorema 4.9](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-monotona-inyectiva) da el método, buscar un tramo donde sea estrictamente monótona.

*Diagrama: **Un seno, infinitos ángulos.** A la izquierda, la gráfica del seno con la recta $y=\tfrac12$: la corta en $\pi/6$, $5\pi/6$, $13\pi/6$, $-7\pi/6$, $-11\pi/6$ y en todos los ángulos que difieren de esos en vueltas completas. A la derecha, la «máquina» con entrada $\tfrac12$ y salidas $\pi/6$, $5\pi/6$, $13\pi/6$, $-7\pi/6$…: una entrada con muchas salidas no es una función.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-1))

**Proposición 10.1** (dónde el seno es inyectivo). El seno no es inyectivo en $\mathbb{R}$. Más precisamente, es inyectivo en un intervalo $I$ si y solo si $I$ no contiene en su interior ningún punto de la forma $\pi/2+k\pi$ ($k$ entero), es decir, ninguna cima ni ningún valle de su gráfica.

La idea de la demostración: la gráfica es simétrica respecto de la vertical que pasa por cada cima o valle, y entre dos de ellos solo sube o solo baja.

**Demostración · [Proposición 10.1](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-no-inyectiva).** Si $c=\pi/2+k\pi$ está en el interior de $I$, hay un $h>0$ pequeño con $c\pm h\in I$, y $\operatorname{sen}(c-h)=\operatorname{sen}(c+h)$: para $k=0$ es $\operatorname{sen}(\pi/2-h)=\cos h=\operatorname{sen}(\pi/2+h)$, por el complemento de [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades); para otros $k$ se suman vueltas ($2\pi$) o medias vueltas, que cambian los dos lados por igual. Luego $I$ no es inyectivo. Si no hay ningún $c$ en su interior, $I$ cabe en un tramo $[-\pi/2+k\pi,\ \pi/2+k\pi]$, donde el punto $P(\theta)$ del [Definición 9.3](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-circulo) sube sin dar la vuelta (o baja, si $k$ es impar): el seno es estrictamente monótono (se ve en el círculo; la prueba formal es de [Cálculo](https://aaramirez.github.io/mate-calculo/temario.html)) y, por [Teorema 4.9](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-monotona-inyectiva), inyectivo. $\blacksquare$

∎

Entonces hay que **elegir un tramo**. Eso se llama restringir.

**Definición 10.2** (restricción y rama principal). La **restricción** (*restriction*) de $f$ a un conjunto $I$ es la función que coincide con $f$ en $I$ y no está definida fuera: es la misma regla con un dominio más pequeño. Cuando hay varios tramos donde $f$ es inyectiva, cada uno da una **rama** (*branch*) de la inversa, y la elegida por convención se llama **rama principal** (*principal branch*).

Cualquier tramo sin cimas ni valles interiores sirve; la convención mundial elige tres, uno por función:

| Función | Tramo elegido | Rango que cubre |
|---|---|---|
| $\operatorname{sen}$ | $[-\pi/2,\ \pi/2]$ | $[-1,\ 1]$ |
| $\cos$ | $[0,\ \pi]$ | $[-1,\ 1]$ |
| $\tan$ | $(-\pi/2,\ \pi/2)$ | $\mathbb{R}$ |

Los criterios son tres: el tramo recorre **todo el rango una sola vez**, es un único intervalo y es el más cercano al origen que contiene los ángulos agudos del primer cuadrante, los de los triángulos. Contraejemplo: $[0,\pi]$ para el seno contiene una cima ($\pi/2$) y repite alturas.

*Diagrama: **Cuatro tramos para restringir el seno.** En cada recuadro, el seno completo en gris y el tramo elegido destacado; los puntos verdes son las soluciones de $\operatorname{sen}x=\tfrac12$ que caen en el tramo. A, B y C son inyectivos (un solo punto verde, rango $[-1,1]$) y A es la rama principal. D, de $0$ a $\pi$, contiene la cima $\pi/2$ y repite alturas: dos puntos verdes.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-2))

> **Laboratorio interactivo: Restringe e invierte: elige el intervalo donde el seno es inyectivo y mira su inversa reflejada**
>
> Elige el inicio y el final del intervalo con los deslizadores o arrastrando los puntos naranjas del seno (se pegan a los múltiplos de $\pi/2$). A la derecha se dibuja el reflejo del tramo en la recta $y=x$: si el tramo no tiene cimas ni valles interiores, es una función (la inversa) y la lectura da su dominio y su rango; si los tiene, aparece una recta vertical que corta el reflejo dos veces. Los botones llevan a la rama principal, a otra rama y a dos tramos que no sirven.
>
> Arrastra los puntos naranjas del seno, o usa los deslizadores: se pegan a los múltiplos de π/2. Prueba un tramo que contenga una cresta o un valle en su interior.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-lab-1

## Arcoseno, arcocoseno y arcotangente: dominios y gráficas

Con los tres tramos de la tabla ya se puede invertir. El nombre viene de que, en el círculo unitario, el ángulo en radianes es la longitud de un **arco**: $\operatorname{arcsen}y$ es «el arco cuyo seno es $y$».

**Definición 10.3** (arcoseno, arcocoseno y arcotangente). Las **funciones trigonométricas inversas** (*inverse trigonometric functions*) son las inversas de las restricciones de la tabla:

- $\operatorname{arcsen}\colon[-1,1]\to[-\pi/2,\pi/2]$: $\operatorname{arcsen}y$ es el **único** $\theta\in[-\pi/2,\pi/2]$ con $\operatorname{sen}\theta=y$.
- $\arccos\colon[-1,1]\to[0,\pi]$: $\arccos y$ es el único $\theta\in[0,\pi]$ con $\cos\theta=y$.
- $\arctan\colon\mathbb{R}\to(-\pi/2,\pi/2)$: $\arctan y$ es el único $\theta\in(-\pi/2,\pi/2)$ con $\tan\theta=y$.

Ejemplos: $\operatorname{arcsen}\tfrac12=\tfrac\pi6$, $\arccos(-\tfrac12)=\tfrac{2\pi}3$, $\arctan1=\tfrac\pi4$ y $\operatorname{arcsen}(-\tfrac{\sqrt3}2)=-\tfrac\pi3$ (se leen de la tabla [Proposición 9.6](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-notables)). Contraejemplos: $\operatorname{arcsen}\tfrac12$ **no** es $\tfrac{5\pi}6$, aunque $\operatorname{sen}\tfrac{5\pi}6=\tfrac12$: $5\pi/6$ queda fuera del tramo. Y $\operatorname{arcsen}2$ no existe, porque ningún ángulo tiene seno 2.

Cuidado con la notación: $\operatorname{arcsen}x$ es un **ángulo**, no $1/\operatorname{sen}x$. Muchas calculadoras y lenguajes lo escriben $\operatorname{sen}^{-1}x$ o `asin`; es la misma confusión que $f^{-1}\ne1/f$ del [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html).

Las gráficas salen del [Teorema 4.14](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-reflejo): la de cada inversa es la reflexión en $y=x$ de la restricción.

*Diagrama: **Las tres inversas de un vistazo.** Gráficas de $\operatorname{arcsen}$ (de $[-1,1]$ a $[-\pi/2,\pi/2]$, creciente), $\arccos$ (de $[-1,1]$ a $[0,\pi]$, decreciente) y $\arctan$ (de $\mathbb{R}$ a $(-\pi/2,\pi/2)$, creciente, con asíntotas horizontales en $\pm\pi/2$). Los puntos cerrados marcan los extremos incluidos.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-3))

*Diagrama: **El espejo $y=x$.** El seno restringido a $[-\pi/2,\pi/2]$ (azul) y su inversa $\operatorname{arcsen}$ (rosa), con la misma escala en los dos ejes. El punto $(\pi/2,1)$ de una pasa a $(1,\pi/2)$ en la otra; el seno completo, en gris punteado, no se refleja en una función. A la derecha, el dominio de cada una es el rango de la otra.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-4))

De los reflejos y de lo ya sabido salen las propiedades que más se usan.

**Proposición 10.4** (propiedades de las inversas). 1. $\operatorname{arcsen}$ y $\arctan$ son estrictamente **crecientes** e **impares**; $\arccos$ es estrictamente **decreciente**.
2. $\arccos(-x)=\pi-\arccos x$.
3. $\operatorname{arcsen}x+\arccos x=\dfrac\pi2$ para $x\in[-1,1]$.
4. La gráfica de $\arctan$ se acerca a $y=\pi/2$ cuando $x$ crece y a $y=-\pi/2$ cuando decrece, sin tocarlas: sus asíntotas son los reflejos de las de $\tan$ (una observación apoyada en la tabla del capítulo 9; la prueba con límites es de Cálculo).

**Demostración · [Proposición 10.4](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-propiedades).** (1) La inversa de una función creciente es creciente ([Corolario 4.15](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-cor-inversa-monotona)) y lo mismo vale para una decreciente. Si $\operatorname{sen}\theta=x$, entonces $\operatorname{sen}(-\theta)=-x$ y $-\theta$ sigue en el tramo, luego $\operatorname{arcsen}(-x)=-\operatorname{arcsen}x$; igual para $\arctan$. (2) Si $\theta=\arccos x\in[0,\pi]$, entonces $\pi-\theta\in[0,\pi]$ y $\cos(\pi-\theta)=-\cos\theta=-x$. (3) Con $\theta=\operatorname{arcsen}x\in[-\pi/2,\pi/2]$, el ángulo $\pi/2-\theta$ está en $[0,\pi]$ y $\cos(\pi/2-\theta)=\operatorname{sen}\theta=x$ por el complemento; por la unicidad, $\arccos x=\pi/2-\theta$. (4) No es una demostración formal, sino una observación. La tabla del capítulo 9 muestra que $\tan(\pi/2-0{,}1)\approx9{,}97$, $\tan(\pi/2-0{,}01)\approx100$ y $\tan(\pi/2-0{,}001)\approx1\,000$: para que $\tan$ valga más y más hay que acercarse a $\pi/2$ sin llegar ([Definición 9.8](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-tangente)). La inversa intercambia los papeles, así que $\arctan x$ se acerca a $\pi/2$ cuando $x$ crece, y lo mismo en $-\pi/2$ por ser impar. La prueba precisa usa límites. $\blacksquare$

∎

La tercera es útil: basta una de las dos funciones para obtener la otra. Y las tablas de valores notables salen del [Proposición 9.6](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-notables):

*Diagrama: **Dónde viven los ángulos y sus valores.** A la izquierda, el círculo unitario con el semicírculo derecho (rango de $\operatorname{arcsen}$ y $\arctan$) y el semicírculo superior (rango de $\arccos$). A la derecha, $\operatorname{arcsen}$ y $\arccos$ de los valores notables; abajo, $\arctan$. Cada fila de $\operatorname{arcsen}$ y $\arccos$ suma $\pi/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-5))

La arcotangente tiene un significado geométrico directo. Por [Proposición 9.9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-tan-sombra), la tangente de un ángulo es la pendiente de la recta que forma ese ángulo con el eje $x$. Así, $\arctan m$ es **el ángulo de inclinación de la recta $y=mx$**. Una carretera con pendiente de 10 % ($m=0{,}1$) sube con un ángulo de $\arctan0{,}1\approx0{,}0997$ rad, casi $5{,}7^\circ$. Y como ninguna recta de pendiente $m$ es vertical, el ángulo nunca llega a $\pi/2$: ese es el sentido de las asíntotas.

> **Laboratorio interactivo: Arcotangente y la pendiente: gira una recta por el origen y mira su ángulo, siempre entre −π/2 y π/2**
>
> Cambia la pendiente $m$ con el deslizador, con los botones o arrastrando el punto naranja por el plano. A la izquierda, el ángulo de la recta con el eje $x$ y la pendiente como altura sobre $x=1$; a la derecha, el punto $(m,\arctan m)$ sobre la gráfica. Con $m=10$ la recta es casi vertical y el ángulo se acerca a $\pi/2$ sin llegar.
>
> Arrastra el punto naranja por el plano (aunque lo pongas a la izquierda, la recta es la misma) o usa el deslizador de m. El ángulo se mide siempre desde el eje x, hacia la derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-lab-3

## Composiciones: sen(arcsen x) frente a arcsen(sen x)

Hay dos maneras de componer una función con su inversa, y no son equivalentes. Una siempre devuelve lo mismo que entró; la otra, solo a veces.

**Teorema 10.5** (componer con la inversa). 1. $\operatorname{sen}(\operatorname{arcsen}x)=x$ para todo $x\in[-1,1]$; $\cos(\arccos x)=x$ para $x\in[-1,1]$; $\tan(\arctan x)=x$ para todo $x\in\mathbb{R}$.
2. $\operatorname{arcsen}(\operatorname{sen}\theta)=\theta$ **solo** si $\theta\in[-\pi/2,\pi/2]$; $\arccos(\cos\theta)=\theta$ solo si $\theta\in[0,\pi]$; $\arctan(\tan\theta)=\theta$ solo si $\theta\in(-\pi/2,\pi/2)$.
3. Para cualquier $\theta$, con el entero $k$ adecuado: $\operatorname{arcsen}(\operatorname{sen}\theta)=\theta-2\pi k$ si $\theta\in[-\tfrac\pi2+2\pi k,\ \tfrac\pi2+2\pi k]$, y $=(2k+1)\pi-\theta$ si $\theta\in[\tfrac\pi2+2\pi k,\ \tfrac{3\pi}2+2\pi k]$.

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-composiciones).** (1) Es $f(f^{-1}(y))=y$ de [Definición 4.10](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-inversa), válida en el dominio de la inversa. (2) Es $f^{-1}(f(x))=x$, válida para $x$ en el tramo donde se restringió. Y si $\theta$ está fuera del tramo no puede valer $\theta$, porque $\operatorname{arcsen}$ siempre devuelve un valor del tramo (igual con $\arccos$ y $\arctan$). (3) En el primer caso, $\theta-2\pi k$ está en $[-\pi/2,\pi/2]$ y tiene el mismo seno que $\theta$ (vueltas); por la unicidad de $\operatorname{arcsen}$ es el valor. En el segundo, $u=(2k+1)\pi-\theta$ cumple $u\in[-\pi/2,\pi/2]$ y $\operatorname{sen}u=\operatorname{sen}(\pi-\theta)=\operatorname{sen}\theta$ por [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades). $\blacksquare$

∎

La razón de fondo: $f^{-1}$ solo conoce el tramo; si $\theta$ cae en otro tramo, la cadena $\theta\to\operatorname{sen}\theta\to\operatorname{arcsen}$ olvida cuántas vueltas dio y de qué lado de la cima estaba.

**Ejemplo 10.6** (tres composiciones). $\operatorname{arcsen}(\operatorname{sen}\tfrac{5\pi}6)=\operatorname{arcsen}\tfrac12=\tfrac\pi6$, no $\tfrac{5\pi}6$ (con $k=0$ en el segundo caso: $\pi-\tfrac{5\pi}6$). $\arccos(\cos(-\tfrac\pi3))=\arccos\tfrac12=\tfrac\pi3$, no $-\tfrac\pi3$. Y $\operatorname{arcsen}(\operatorname{sen}4)$: como $4\in[\tfrac\pi2,\tfrac{3\pi}2]$, vale $\pi-4\approx-0{,}858$, y se comprueba: $\operatorname{sen}4\approx-0{,}757$ y $\operatorname{sen}(-0{,}858)\approx-0{,}757$.

*Diagrama: **$\operatorname{arcsen}(\operatorname{sen}x)$ no es $x$.** La gráfica es un zigzag de periodo $2\pi$ que oscila entre $-\pi/2$ y $\pi/2$ y coincide con la recta $y=x$ (gris punteado) solo en el tramo verde, de $-\pi/2$ a $\pi/2$. En $x=5\pi/6$ la composición vale $\pi/6$ (punto naranja) y no $5\pi/6$ (anillo gris).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-6))

> **Laboratorio interactivo: arcsen(sen x) no es x: arrastra x por toda la recta y mira la gráfica en zigzag que devuelve la composición**
>
> Arrastra el punto naranja horizontalmente o usa el deslizador. El segmento naranja une el eje con la gráfica y el anillo gris marca dónde estaría $x$ sobre la recta $y=x$. La lectura dice en qué tramo cae $x$ y qué regla se aplica. El selector cambia a $\arccos(\cos x)$, a $\arctan(\tan x)$ (una **sierra**, *sawtooth*) y a $\operatorname{sen}(\operatorname{arcsen}x)$, que sí es la recta.
>
> Arrastra el punto naranja horizontalmente por la gráfica o usa el deslizador. El anillo gris está sobre la recta y = x: la distancia hasta el punto azul es lo que la composición se equivoca.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-lab-4

Componer una función trigonométrica con la inversa de otra da resultados algebraicos, que se obtienen con el triángulo rectángulo o con la identidad pitagórica:

**Proposición 10.7** (seno de un arco coseno y compañía). Para $x\in[-1,1]$: $\operatorname{sen}(\arccos x)=\sqrt{1-x^2}$ y $\cos(\operatorname{arcsen}x)=\sqrt{1-x^2}$. Para todo real $x$: $\cos(\arctan x)=\dfrac1{\sqrt{1+x^2}}$ y $\operatorname{sen}(\arctan x)=\dfrac x{\sqrt{1+x^2}}$.

**Demostración · [Proposición 10.7](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-algebraicas).** Si $\theta=\arccos x\in[0,\pi]$, $\operatorname{sen}\theta\ge0$ y $\operatorname{sen}^2\theta=1-x^2$ por [Teorema 9.10](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-pitagorica), luego $\operatorname{sen}\theta=\sqrt{1-x^2}$. Igual con $\theta=\operatorname{arcsen}x\in[-\pi/2,\pi/2]$, donde $\cos\theta\ge0$. Para $\theta=\arctan x\in(-\pi/2,\pi/2)$, $\cos\theta>0$ y $\sec^2\theta=1+\tan^2\theta=1+x^2$; despejando, $\cos\theta=1/\sqrt{1+x^2}$ y $\operatorname{sen}\theta=\tan\theta\cos\theta$. $\blacksquare$

∎

Por ejemplo, $\cos(\operatorname{arcsen}\tfrac35)=\sqrt{1-\tfrac9{25}}=\tfrac45$. La raíz positiva no es un descuido: es consecuencia del tramo elegido.

## Ecuaciones trigonométricas y su solución general

Una **ecuación trigonométrica** (*trigonometric equation*) es una ecuación donde la incógnita está dentro de una función trigonométrica. Resolver $\operatorname{sen}x=\tfrac12$ con la calculadora da $\pi/6$ y se pierden las demás. Como el seno es periódico, las soluciones se repiten, y la inversa de la rama principal solo entrega **una** de ellas. La regla es: la solución principal, su hermana por simetría y las vueltas. Todas juntas forman la **solución general** (*general solution*).

**Teorema 10.8** (solución general). Sea $k$ un número real y $n$ un entero cualquiera.

1. $\operatorname{sen}x=k$ tiene solución si y solo si $-1\le k\le1$, y entonces, con $\alpha=\operatorname{arcsen}k$:

$$
x=\alpha+2\pi n\quad\text{o}\quad x=\pi-\alpha+2\pi n.\tag{10.1}
$$

2. $\cos x=k$ tiene solución si y solo si $-1\le k\le1$, y entonces, con $\beta=\arccos k$:

$$
x=\pm\beta+2\pi n.\tag{10.2}
$$

3. $\tan x=k$ tiene solución para **todo** $k$, y con $\gamma=\arctan k$:

$$
x=\gamma+\pi n.\tag{10.3}
$$

La idea de la demostración: dos ángulos tienen el mismo seno cuando sus puntos del círculo están a la misma altura, y eso solo pasa de dos maneras.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-general).** Dos arcos llegan al mismo punto del círculo solo si difieren en un número entero de vueltas, $2\pi n$ ([Definición 9.14](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-periodica)). (1) $\operatorname{sen}x=\operatorname{sen}\alpha$ significa que $P(x)$ y $P(\alpha)$ tienen la misma altura, así que $P(x)=P(\alpha)$ o $P(x)$ es el espejo de $P(\alpha)$ en el eje $y$, que es $P(\pi-\alpha)$ ([Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades)). (2) Con el coseno, la misma coordenada $x$: $P(x)=P(\beta)$ o el espejo en el eje $x$, $P(-\beta)$. (3) $\tan x=\tan\gamma$ significa que $P(x)$ y $P(\gamma)$ están en la misma recta por el origen, es decir, $P(x)=P(\gamma)$ o $P(x)=-P(\gamma)=P(\gamma+\pi)$; las dos cosas se resumen en $x=\gamma+\pi n$. $\blacksquare$

∎

*Diagrama: **$\operatorname{sen}x=k$ con $k=0{,}6$.** La recta $y=k$ corta la sinusoide en dos puntos por periodo: $\alpha\approx0{,}6435$ y su hermana $\pi-\alpha$, y en todos los que salen sumando $2\pi$. Las flechas «$+2\pi$» unen cada solución con la siguiente de su familia. A la derecha, la solución general.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-7))

El método es siempre el mismo y cabe en un diagrama:

*Diagrama: **Cómo resolver una ecuación trigonométrica.** Cinco pasos: aislar hasta $f(u)=k$, comprobar que $k$ cabe en el rango (si no, no hay solución), tomar la solución principal con la inversa, buscar la hermana por simetría y sumar los periodos antes de despejar $x$. Abajo, la tabla con las soluciones generales del seno, el coseno y la tangente.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-8))

**Ejemplo 10.9** (tres ecuaciones). **a)** $\operatorname{sen}x=\tfrac12$: $x=\tfrac\pi6+2\pi n$ o $x=\tfrac{5\pi}6+2\pi n$. En $[0,2\pi)$ hay dos soluciones: $\tfrac\pi6$ y $\tfrac{5\pi}6$.

**b)** $\cos2x=-\tfrac12$. Con $u=2x$: $u=\pm\tfrac{2\pi}3+2\pi n$, y despejando, $x=\pm\tfrac\pi3+\pi n$. El periodo de $x$ es la mitad, $\pi$, porque la incógnita va multiplicada por 2: en $[0,2\pi)$ hay **cuatro** soluciones, $\tfrac\pi3$, $\tfrac{2\pi}3$, $\tfrac{4\pi}3$ y $\tfrac{5\pi}3$.

**c)** $2\operatorname{sen}^2x+\operatorname{sen}x-1=0$. Es una cuadrática en $s=\operatorname{sen}x$: $(2s-1)(s+1)=0$, así que $s=\tfrac12$ o $s=-1$. La primera da el caso (a) y la segunda, $x=-\tfrac\pi2+2\pi n$ (aquí $\operatorname{arcsen}(-1)=-\tfrac\pi2$ y su hermana, $\pi-(-\tfrac\pi2)=\tfrac{3\pi}2$, es la misma familia). Si la cuadrática hubiera dado $s=2$, esa rama no tendría solución.

Otra técnica frecuente es pasar todo a una función: $\operatorname{sen}x=\cos x$ equivale a $\tan x=1$ (donde $\cos x\ne0$), con solución $x=\tfrac\pi4+\pi n$. Y siempre se comprueba que no se perdieron ni se inventaron soluciones al dividir.

> **Laboratorio interactivo: Soluciones periódicas: traza y = k sobre la sinusoide y mira todas las soluciones repetidas cada periodo**
>
> Arrastra la recta horizontal (o usa el deslizador de $k$) y elige seno, coseno o tangente. Cada punto verde es una solución de la ventana de $-4\pi$ a $4\pi$; el anillo es la que devuelve la función inversa. Con $|k|>1$ el seno y el coseno no tienen solución, y con $k=\pm1$ las dos familias se juntan en una. La lectura escribe la solución general con números.
>
> Arrastra la recta horizontal hacia arriba o abajo, o usa el deslizador de k. Cada punto verde es una solución; el anillo es la que devuelve la función inversa.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-lab-2

Las ecuaciones que mezclan la variable con funciones distintas, como $x=\cos x$, no se despejan: se resuelven con gráficas en el [capítulo 11](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html).

## atan2: el ángulo de un punto en el plano

Un robot, una antena o un personaje de videojuego están en el origen y un objetivo en el punto $(x,y)$. ¿Hacia dónde girar? La respuesta natural, $\arctan(y/x)$, falla en la mitad del plano: $(-3,2)$ y $(3,-2)$ tienen el mismo cociente, $-\tfrac23$, y por tanto el mismo $\arctan$, pero apuntan en direcciones **opuestas**. El cociente borra los signos de $x$ y de $y$, y con ellos el cuadrante.

**Definición 10.10** (atan2). Para $(x,y)\ne(0,0)$, $\operatorname{atan2}(y,x)$ es el **único** $\theta\in(-\pi,\pi]$ tal que

$$
(x,y)=r\,(\cos\theta,\ \operatorname{sen}\theta),\qquad r=\sqrt{x^2+y^2}.\tag{10.4}
$$

Es el ángulo que forma, medido desde el semieje positivo de las $x$, la flecha que va del origen a $(x,y)$.

La unicidad viene de que $P(\theta)$ da la vuelta una sola vez cuando $\theta$ recorre un intervalo de longitud $2\pi$ medio abierto, y el semieje negativo de las $x$ recibe $\pi$, no $-\pi$. En el origen no hay flecha: $\operatorname{atan2}(0,0)$ no existe (Python devuelve 0 por convención, pero no es un ángulo).

**Proposición 10.11** (atan2 con arctan). Si $x>0$, $\operatorname{atan2}(y,x)=\arctan(y/x)$. Si $x<0$ y $y\ge0$, es $\arctan(y/x)+\pi$; si $x<0$ y $y<0$, es $\arctan(y/x)-\pi$. Si $x=0$, vale $\pi/2$ para $y>0$ y $-\pi/2$ para $y<0$.

**Demostración · [Proposición 10.11](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-atan2-formula).** Si $x\ne0$, $\tan\theta=y/x$ para $\theta=\operatorname{atan2}(y,x)$, así que $\theta$ y $\arctan(y/x)$ difieren en un múltiplo de $\pi$ ([Teorema 10.8](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-general), punto 3). Con $x>0$, $\cos\theta>0$, y entonces $\theta\in(-\pi/2,\pi/2)$ y coincide con $\arctan$. Con $x<0$ el punto queda a la izquierda: $\theta$ está en $(\pi/2,\pi]$ si $y\ge0$ y en $(-\pi,-\pi/2)$ si $y<0$, y hay que sumar o restar $\pi$ al valor de $\arctan$, que está en $(-\pi/2,\pi/2)$, para llegar ahí. Con $x=0$ el punto está sobre el eje $y$. $\blacksquare$

∎

*Diagrama: **Arctan frente a atan2.** Cuatro puntos, uno por cuadrante, con su rayo y su ángulo $\operatorname{atan2}$. La tabla compara los dos cálculos: coinciden en los puntos con $x>0$ ($A$ y $D$) y difieren en $\pi$ en los de $x<0$ ($B$ y $C$). Al final de cada semieje está su ángulo: $0$, $\pi/2$, $\pi$ y $-\pi/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-diagrama-9))

**Ejemplo 10.12** (los cuatro cuadrantes). $\operatorname{atan2}(2,3)=\arctan\tfrac23\approx0{,}588$. Para $(-3,2)$, $\arctan(-\tfrac23)\approx-0{,}588$ está al otro lado; sumando $\pi$, $\operatorname{atan2}(2,-3)\approx2{,}554$. Para $(-3,-2)$: $\arctan\tfrac23-\pi\approx0{,}588-3{,}142=-2{,}554$. Y para $(3,-2)$ coinciden otra vez: $-0{,}588$. Con ángulos notables, $\operatorname{atan2}(1,-\sqrt3)=\pi-\tfrac\pi6=\tfrac{5\pi}6$ y $\operatorname{atan2}(-1,-1)=-\tfrac{3\pi}4$.

En los lenguajes, la función se llama `atan2` y casi siempre recibe **primero la $y$**: `math.atan2(y, x)` en Python, `Math.atan2(y, x)` en JavaScript, `atan2(y, x)` en C. Las hojas de cálculo (Excel, LibreOffice) son la excepción: `ATAN2(x; y)` recibe primero la $x$, y es una fuente de errores. Sirve para el rumbo de una antena o de un dron, la dirección de un joystick y el giro de un personaje.

Un número complejo $z=x+iy$ es un punto del plano, y su **argumento principal** (*principal argument*) es justamente $\operatorname{Arg}z=\operatorname{atan2}(y,x)$, en $(-\pi,\pi]$. El error de usar solo $\arctan$ es el mismo que advierte [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/11-forma-polar.html) al pasar a la forma polar.

> **Laboratorio interactivo: atan2 frente a arctan(y/x): arrastra un punto por los cuatro cuadrantes y compara los dos ángulos; arctan se equivoca en dos cuadrantes**
>
> Arrastra el punto naranja por el plano o usa los deslizadores y los botones de cuadrante. La flecha azul y su arco son $\operatorname{atan2}(y,x)$; la recta punteada rosa y su arco son $\arctan(y/x)$. La zona sombreada es $x<0$, donde los dos ángulos difieren en $\pi$. En $x=0$, $y/x$ no existe pero $\operatorname{atan2}$ responde $\pm\pi/2$, y en el origen no hay ángulo.
>
> Arrastra el punto naranja por los cuatro cuadrantes (o usa los deslizadores). La zona sombreada es donde x es negativa: ahí arctan(y/x) apunta hacia el lado contrario.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#10-lab-5

### Práctica (en la terminal): Ramas, soluciones y atan2 con Python

Vas a comprobar con números lo que el capítulo dice con dibujos: que $\operatorname{arcsen}(\operatorname{sen}x)$ no devuelve $x$, que la solución principal y su hermana dan todas las soluciones de $\operatorname{sen}x=0{,}6$ y que $\operatorname{atan2}$ acierta donde $\arctan(y/x)$ falla. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno e instala lo que falte.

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

1. Guarda este programa como `inversas.py` dentro de `funciones`.

```
"""Inversas trigonométricas, soluciones generales y atan2.

Uso: python inversas.py
"""
import math

import matplotlib
matplotlib.use("Agg")  # guarda la imagen en un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np

# 1. arcsen(sen x) no devuelve x fuera de [-pi/2, pi/2]
for x in (0.5, 2.0, 4.0, 7.0):
    print(f"x = {x}: arcsen(sen x) = {math.asin(math.sin(x)):.4f}")

# 2. Todas las soluciones de sen x = k en [0, 4 pi]
k = 0.6
a = math.asin(k)
soluciones = sorted(
    x
    for n in range(-2, 4)
    for x in (a + 2 * math.pi * n, math.pi - a + 2 * math.pi * n)
    if 0 <= x <= 4 * math.pi
)
print("soluciones de sen x = 0.6:", [round(x, 4) for x in soluciones])
print("seno en cada una:", [round(math.sin(x), 6) for x in soluciones])

# 3. atan2 frente a arctan(y/x) en los cuatro cuadrantes
for x, y in ((3, 2), (-3, 2), (-3, -2), (3, -2)):
    print(f"({x:2d}, {y:2d}): arctan(y/x) = {math.atan(y / x):7.4f}   atan2(y, x) = {math.atan2(y, x):7.4f}")

# 4. El zigzag arcsen(sen x)
t = np.linspace(-3 * np.pi, 3 * np.pi, 2000)
plt.figure(figsize=(8, 3))
plt.plot(t, np.arcsin(np.sin(t)), label="arcsen(sen x)")
plt.plot(t, t, "--", color="gray", label="y = x")
plt.ylim(-3, 3)
plt.legend(loc="upper left")
plt.tight_layout()
plt.savefig("zigzag.png", dpi=120)
print("figura guardada en zigzag.png")
```

2. Córrelo:

```
# Windows
python inversas.py

# macOS y Linux
python3 inversas.py
```

En esta máquina, la salida fue:

```
x = 0.5: arcsen(sen x) = 0.5000
x = 2.0: arcsen(sen x) = 1.1416
x = 4.0: arcsen(sen x) = -0.8584
x = 7.0: arcsen(sen x) = 0.7168
soluciones de sen x = 0.6: [0.6435, 2.4981, 6.9267, 8.7813]
seno en cada una: [0.6, 0.6, 0.6, 0.6]
( 3,  2): arctan(y/x) =  0.5880   atan2(y, x) =  0.5880
(-3,  2): arctan(y/x) = -0.5880   atan2(y, x) =  2.5536
(-3, -2): arctan(y/x) =  0.5880   atan2(y, x) = -2.5536
( 3, -2): arctan(y/x) = -0.5880   atan2(y, x) = -0.5880
figura guardada en zigzag.png
```

3. Abre `zigzag.png`. También puedes ver el zigzag en [GeoGebra](https://www.geogebra.org/calculator) escribiendo `f(x) = asin(sin(x))` y `g(x) = x`.

**Qué observar:** $\operatorname{arcsen}(\operatorname{sen}x)$ devuelve $x$ solo para $x=0{,}5$, que está en $[-\pi/2,\pi/2]$; para $x=2$ da $\pi-2\approx1{,}1416$, para $x=4$ da $\pi-4\approx-0{,}8584$ y para $x=7$ da $7-2\pi\approx0{,}7168$, las reglas de [Teorema 10.5](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-composiciones). Las cuatro soluciones de $\operatorname{sen}x=0{,}6$ en $[0,4\pi]$ salen de $\alpha\approx0{,}6435$, de su hermana $\pi-\alpha\approx2{,}4981$ y de sumar $2\pi$ a las dos, y todas tienen seno $0{,}6$. En la tabla de $\operatorname{atan2}$, los puntos con $x<0$ difieren de $\arctan(y/x)$ en $\pi$: $2{,}5536=-0{,}5880+\pi$ y $-2{,}5536=0{,}5880-\pi$. En la figura, el zigzag toca la recta $y=x$ solo en el tramo central.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Da el valor exacto de $\operatorname{arcsen}(-\tfrac{\sqrt2}2)$, $\arccos(-\tfrac{\sqrt3}2)$, $\arctan(-\sqrt3)$ y $\operatorname{arcsen}(\operatorname{sen}\tfrac{7\pi}6)$.

**Pista.** Busca el ángulo en el tramo de la rama principal con ese valor. En el último, $\tfrac{7\pi}6$ no está en $[-\tfrac\pi2,\tfrac\pi2]$: usa la regla $\pi-\theta$.

**Solución.** $-\tfrac\pi4$; $\tfrac{5\pi}6$ (el coseno es negativo, ángulo en el segundo cuadrante); $-\tfrac\pi3$; y $\operatorname{sen}\tfrac{7\pi}6=-\tfrac12$, así que el resultado es $\operatorname{arcsen}(-\tfrac12)=-\tfrac\pi6$ (que también es $\pi-\tfrac{7\pi}6$).

**Ejercicio 10.2** ★☆☆. Resuelve $\operatorname{sen}x=\tfrac{\sqrt3}2$ y $\cos x=-\tfrac12$. Da la solución general y las que caen en $[0,2\pi)$.

**Pista.** Usa [Teorema 10.8](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-general): la solución principal, su hermana y las vueltas.

**Solución.** Para el seno, $\alpha=\tfrac\pi3$: $x=\tfrac\pi3+2\pi n$ o $x=\tfrac{2\pi}3+2\pi n$; en $[0,2\pi)$ son $\tfrac\pi3$ y $\tfrac{2\pi}3$. Para el coseno, $\beta=\tfrac{2\pi}3$: $x=\pm\tfrac{2\pi}3+2\pi n$; en $[0,2\pi)$ son $\tfrac{2\pi}3$ y $\tfrac{4\pi}3$ (porque $-\tfrac{2\pi}3+2\pi=\tfrac{4\pi}3$).

**Ejercicio 10.3** ★☆☆. Di si son verdaderas y corrige las falsas: (a) $\arccos(\cos2\pi)=2\pi$; (b) $\operatorname{sen}(\operatorname{arcsen}0{,}3)=0{,}3$; (c) $\arctan(\tan\tfrac{3\pi}4)=\tfrac{3\pi}4$; (d) $\operatorname{sen}(\operatorname{arcsen}2)=2$.

**Pista.** Antes de calcular, pregunta si el ángulo de entrada está en el tramo de la rama principal.

**Solución.** (a) Falsa: $\cos2\pi=1$ y $\arccos1=0$. (b) Verdadera, porque $0{,}3\in[-1,1]$. (c) Falsa: $\tan\tfrac{3\pi}4=-1$ y $\arctan(-1)=-\tfrac\pi4$. (d) Sin sentido: $\operatorname{arcsen}2$ no existe.

**Ejercicio 10.4** ★★☆. Resuelve $2\cos^2x-\cos x-1=0$ y da todas las soluciones.

**Pista.** Es una cuadrática en $c=\cos x$; factoriza y recuerda que $c$ debe estar en $[-1,1]$.

**Solución.** $2c^2-c-1=(2c+1)(c-1)$, así que $c=-\tfrac12$ o $c=1$. Con $c=-\tfrac12$: $x=\pm\tfrac{2\pi}3+2\pi n$. Con $c=1$: $x=2\pi n$. Las dos raíces están en $[-1,1]$, así que ninguna se descarta.

**Ejercicio 10.5** ★★☆. Resuelve $\tan2x=\sqrt3$ y da las soluciones de $[0,2\pi)$. ¿Cuántas esperabas antes de calcular?

**Pista.** Pon $u=2x$, resuelve para $u$ con [Teorema 10.8](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-general) y divide entre 2 al final: el periodo se divide también.

**Solución.** $u=\tfrac\pi3+\pi n$, luego $x=\tfrac\pi6+\tfrac{\pi n}2$. En $[0,2\pi)$: $\tfrac\pi6,\ \tfrac{2\pi}3,\ \tfrac{7\pi}6,\ \tfrac{5\pi}3$. Como $\tan2x$ tiene periodo $\tfrac\pi2$, en un intervalo de longitud $2\pi$ caben cuatro periodos y una solución por periodo: cuatro.

**Ejercicio 10.6** ★★☆. Sin calculadora, halla $\cos(\operatorname{arcsen}\tfrac5{13})$ y $\tan(\arccos\tfrac35)$, y los valores de $\operatorname{atan2}(1,-\sqrt3)$, $\operatorname{atan2}(-3,0)$ y $\operatorname{atan2}(-1,-1)$.

**Pista.** Para los primeros, usa [Proposición 10.7](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-algebraicas) y el signo que fija la rama principal. Para atan2, ubica el cuadrante y usa [Proposición 10.11](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html#c10-atan2-formula).

**Solución.** $\cos(\operatorname{arcsen}\tfrac5{13})=\sqrt{1-\tfrac{25}{169}}=\tfrac{12}{13}$. Con $\theta=\arccos\tfrac35$, $\operatorname{sen}\theta=\tfrac45$ (positivo en $[0,\pi]$) y $\tan\theta=\tfrac43$. $\operatorname{atan2}(1,-\sqrt3)=\tfrac{5\pi}6$; $\operatorname{atan2}(-3,0)=-\tfrac\pi2$; $\operatorname{atan2}(-1,-1)=-\tfrac{3\pi}4$.

**Ejercicio 10.7** ★★★. Demuestra que $\arctan x+\arctan\tfrac1x=\tfrac\pi2$ si $x>0$. ¿Qué vale la suma si $x<0$?

**Pista.** Sea $\theta=\arctan x$. Mira $\tfrac\pi2-\theta$: ¿en qué intervalo está y cuánto vale su tangente? Para $x<0$ usa que $\arctan$ es impar.

**Solución.** Con $x>0$, $\theta\in(0,\tfrac\pi2)$ y $\tfrac\pi2-\theta\in(0,\tfrac\pi2)$, con $\tan(\tfrac\pi2-\theta)=\cot\theta=\tfrac1x$ por el complemento de [Proposición 9.5](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-propiedades). Por la unicidad de $\arctan$, $\arctan\tfrac1x=\tfrac\pi2-\theta$. Con $x<0$, aplicando lo anterior a $-x>0$ y la imparidad, la suma es $-\tfrac\pi2$.

**Ejercicio 10.8** ★★★. Resuelve $\operatorname{sen}x+\cos x=1$. Usa el [Ejercicio 9.7](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-ejr-7) del capítulo 9 y comprueba las soluciones.

**Pista.** $\operatorname{sen}x+\cos x=\sqrt2\operatorname{sen}(x+\tfrac\pi4)$: queda una ecuación de seno con $k=\tfrac{\sqrt2}2$.

**Solución.** $\operatorname{sen}(x+\tfrac\pi4)=\tfrac{\sqrt2}2$, con $\alpha=\tfrac\pi4$: $x+\tfrac\pi4=\tfrac\pi4+2\pi n$ o $x+\tfrac\pi4=\tfrac{3\pi}4+2\pi n$. Entonces $x=2\pi n$ o $x=\tfrac\pi2+2\pi n$. Comprobación: en $0$, $0+1=1$; en $\tfrac\pi2$, $1+0=1$.

## Con la IA

### Prompt para la IA: Practicar ramas y composiciones

```
Dame, de a una, expresiones como $\operatorname{arcsen}(\operatorname{sen}\tfrac{9\pi}{7})$, $\arccos(\cos(-2))$ o $\arctan(\tan 5)$. Para cada una espera que yo diga en qué tramo cae el ángulo, qué regla aplico y el valor. Si me equivoco, no me des el resultado: pídeme que dibuje el zigzag o la sierra y que ubique el ángulo.
```

### Prompt para la IA: Revisar la solución general de una ecuación

```
Te paso una ecuación trigonométrica y mi solución general. No la resuelvas: dime si me faltó la familia hermana ($\pi-\alpha$ o $-\beta$), si dividí mal el periodo cuando la incógnita iba multiplicada, y si descarté o inventé soluciones al dividir entre una función que puede valer cero. Después dame otra ecuación parecida.
```

## La idea clave

Una función periódica repite sus valores, así que no tiene inversa hasta que se elige un tramo donde sea inyectiva. La convención elige $[-\pi/2,\pi/2]$ para el seno, $[0,\pi]$ para el coseno y $(-\pi/2,\pi/2)$ para la tangente, y de ahí salen $\operatorname{arcsen}$, $\arccos$ y $\arctan$, reflejos de esos tramos en la recta $y=x$. Componer en un orden devuelve el dato, pero $\operatorname{arcsen}(\operatorname{sen}x)$ solo devuelve $x$ dentro del tramo. Una ecuación como $\operatorname{sen}x=k$ tiene la solución principal, su hermana por simetría y todas las vueltas; y $\operatorname{atan2}$ recupera el cuadrante que el cociente $y/x$ borra. Para invertir una función periódica hay que quedarse con un tramo donde sea inyectiva.

## Pruébate

### Pruébate

- **¿Por qué el seno no tiene inversa en todo $\mathbb{R}$?**
  Respuesta: Porque no es inyectivo: cada altura entre $-1$ y $1$ se alcanza infinitas veces, así que una «inversa» tendría infinitas salidas por entrada.
- **¿Cuánto vale $\arccos(-1)$ y por qué no $-\pi$?**
  Respuesta: $\pi$: la rama principal del coseno es $[0,\pi]$, y $-\pi$ queda fuera aunque $\cos(-\pi)=-1$.
- **¿Es cierto que $\operatorname{arcsen}(\operatorname{sen}x)=x$ para todo $x$?**
  Respuesta: No: solo si $x\in[-\pi/2,\pi/2]$. Por ejemplo, $\operatorname{arcsen}(\operatorname{sen}\pi)=0$.
- **Si $\operatorname{sen}x=0{,}4$, ¿cómo salen todas las soluciones?**
  Respuesta: $x=\operatorname{arcsen}0{,}4+2\pi n$ y $x=\pi-\operatorname{arcsen}0{,}4+2\pi n$, con $n$ entero.
- **¿Cuántas soluciones tiene $\cos x=\tfrac12$ en $[0,2\pi)$?**
  Respuesta: Dos: $\tfrac\pi3$ y $\tfrac{5\pi}3$.
- **¿Por qué $\arctan(y/x)$ no basta para el ángulo de un punto?**
  Respuesta: Porque $(x,y)$ y $(-x,-y)$ dan el mismo cociente y el mismo $\arctan$ aunque apunten a lados opuestos; $\operatorname{atan2}$ usa los dos signos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué devuelve `cmath.phase` de Python para $-1$ y para $-1-0\mathrm{j}$ (con un cero negativo), y por qué difieren?
   Pista: busca «cero con signo atan2 branch cut».
2. ¿Qué pasa con $\operatorname{arcsen}2$ si se admiten números complejos?
   Pista: busca «arcoseno de un número complejo rama principal».
3. ¿Qué es un «corte de rama» (*branch cut*) y por qué $\operatorname{atan2}$ salta de $\pi$ a $-\pi$ sobre el semieje negativo?
   Pista: busca «atan2 discontinuity branch cut».
4. ¿Cómo se calcula el rumbo inicial entre dos coordenadas del globo con $\operatorname{atan2}$?
   Pista: busca «initial bearing formula atan2 latitude longitude».
5. ¿Qué son $\operatorname{arcsec}$, $\operatorname{arccsc}$ y $\operatorname{arccot}$ y por qué los libros no se ponen de acuerdo en sus rangos?
   Pista: busca «arcsec range convention».

## Para saber más

### Para saber más

- [Funciones trigonométricas inversas (OpenStax, Precálculo)](https://openstax.org/books/precalculus-2e/pages/6-3-inverse-trigonometric-functions) · dominios, rangos, composiciones y ejemplos resueltos, en inglés
- [Ecuaciones trigonométricas (OpenStax, Precálculo)](https://openstax.org/books/precalculus-2e/pages/7-5-solving-trigonometric-equations) · soluciones en un intervalo y generales, con muchos ejercicios, en inglés
- [Inverse trigonometric functions (Wikipedia)](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions) · definiciones, rangos alternativos y propiedades, en inglés
- [atan2 (Wikipedia)](https://en.wikipedia.org/wiki/Atan2) · definición, casos por cuadrante y usos, en inglés
- [math.atan2 en Python](https://docs.python.org/3/library/math.html#math.atan2) · la documentación oficial, con el orden de los argumentos
- [GeoGebra Clásico](https://www.geogebra.org/classic) · para trazar y=\operatorname{arcsen}(\operatorname{sen}x) y las rectas y=k sobre una sinusoide
