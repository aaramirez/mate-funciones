---
titulo: "Potencias, raíces, valor absoluto y parte entera"
curso: "Funciones"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Potencias, raíces, valor absoluto y parte entera

*Con la identidad, el cuadrado y el cubo se puede dibujar casi todo lo que sigue, y con cuatro familias más (las potencias de cualquier exponente, las raíces, el valor absoluto y la parte entera) el catálogo queda armado. El exponente decide la forma: si es par o impar, positivo o negativo, entero o fraccionario. Aquí se ve por qué la raíz cúbica existe para números negativos y la raíz cuadrada no, y por qué la parte entera es una escalera que salta en cada entero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Identidad, cuadrado y cubo

Una tienda de cerámica vende por la medida del lado. Una baldosa de lado $x$ centímetros tiene $x$ de borde, $x^2$ de superficie y, si fuera un cubo, $x^3$ de volumen. Son tres máquinas que reciben la misma medida y devuelven cosas muy distintas: la identidad copia, el cuadrado mide superficie y el cubo mide volumen. Con esas tres, más el valor absoluto, la raíz y $1/x$ del [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html), el curso arrancó su catálogo. Este capítulo lo completa.

*Diagrama: **Identidad, cuadrado y cubo.** Tres gráficas con la misma ventana, de −2 a 2 en horizontal y de −3 a 3 en vertical. La recta $y=x$ sube por el origen; la parábola $y=x^2$ tiene forma de U y toca el origen; la curva $y=x^3$ sube con forma de S y se aplana un instante en el origen. Los puntos rosados marcan $x=-1$ y $x=1$: en la recta y en el cubo quedan a alturas opuestas (impares), en el cuadrado a la misma altura (par).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-1))

Las tres funciones tienen $\operatorname{dom} f=\mathbb{R}$, pero no el mismo rango: $x$ y $x^3$ alcanzan todos los reales, y $x^2$ solo los no negativos. Y las tres pasan por $(0,0)$ y por $(1,1)$. Lo que las distingue está en la simetría que ya se estudió en el [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html): $x$ y $x^3$ son impares y $x^2$ es par.

**Observación 5.1** (crecer sin parar, o doblarse). La identidad y el cubo son **estrictamente crecientes** (*strictly increasing*): si $a<b$, entonces $f(a)<f(b)$. El cuadrado no: baja hasta el 0 y sube después. Esa diferencia decide cuál tiene inversa en todo $\mathbb{R}$, como se verá en la sección de las raíces.

**Ejemplo 5.2** (duplicar el lado). Si el lado de la baldosa se duplica, el borde se duplica ($x\mapsto 2x$), la superficie se multiplica por $4$ ($(2x)^2=4x^2$) y el volumen del cubo por $8$ ($(2x)^3=8x^3$). Esa es la razón por la que un cartel el doble de ancho no cuesta el doble de pintura, sino cuatro veces, y por la que un tanque el doble de grande pesa ocho veces más. Cada exponente es un modo de crecer: $x$ crece al ritmo del lado, $x^2$ al de la superficie y $x^3$ al del volumen, y a medida que $x$ aumenta, cada uno deja atrás al anterior. Qué tan pronto ocurre eso es lo que la sección siguiente precisa.

## Potencias de exponente entero: pares, impares y negativas

Para un exponente entero la definición es la de siempre, y se extiende hacia abajo sin romper las reglas.

**Definición 5.3** (potencia de exponente entero). Para $n\in\mathbb{N}_{\ge1}$, $x^n=x\cdot x\cdots x$ ($n$ factores). Además $x^0=1$ si $x\neq0$ y $x^{-n}=\dfrac1{x^n}$ si $x\neq0$.

El valor $x^0=1$ no es un capricho: es el único que mantiene la regla $x^{a+b}=x^ax^b$. Con $b=0$ exige $x^a=x^a\cdot x^0$. Y $x^{-n}$ es el que cumple $x^n\cdot x^{-n}=x^0=1$. Para $x=0$ las potencias de exponente cero o negativo no se definen: $0^{-1}$ sería dividir entre cero.

**Proposición 5.4** (la paridad del exponente decide la simetría). Sea $f(x)=x^n$ con $n\in\mathbb{Z}$ (y $x\neq0$ si $n\le0$). Si $n$ es par, $f$ es par: $f(-x)=f(x)$. Si $n$ es impar, $f$ es impar: $f(-x)=-f(x)$.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-paridad).** Para $n>0$, $(-x)^n=(-1)^nx^n$, y $(-1)^n$ vale $1$ si $n$ es par y $-1$ si es impar. Para $n<0$, $(-x)^n=1/(-x)^{-n}=1/((-1)^{-n}x^{-n})$, y $(-1)^{-n}=(-1)^n$, así que se obtiene el mismo signo. $\blacksquare$

∎

La figura siguiente lo muestra completo. Con exponente par positivo las gráficas forman una U, con impar positivo una S; con exponente negativo la función no existe en $0$ y las gráficas se pegan a los dos ejes, que hacen de **asíntotas** (*asymptotes*: rectas a las que la gráfica se acerca sin tocarlas). En el borde de lo que se ve, $f(x)\to\infty$ cuando $x\to0^+$ es solo la abreviatura de «los valores se hacen tan grandes como se quiera al acercarse a $0$ por la derecha»; los límites formales son de Cálculo.

*Diagrama: **La familia $x^n$ con $n$ entero.** Tres paneles con la misma ventana. A la izquierda, $n$ par positivo ($x^2$, $x^4$, $x^6$): formas de U que pasan por $(-1,1)$, $(0,0)$ y $(1,1)$; cuanto mayor $n$, más pegada al eje cerca de 0 y más empinada lejos. En el centro, $n$ impar positivo ($x$, $x^3$, $x^5$): formas de S por $(-1,-1)$, $(0,0)$ y $(1,1)$. A la derecha, $n$ negativo ($1/x$, $1/x^2$, $1/x^3$): dos ramas pegadas a los ejes; con $n$ impar una rama queda en cada esquina opuesta, con $n$ par las dos quedan arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-2))

> **Laboratorio interactivo: La familia xⁿ: mueve n entre −3 y 5 (también fraccionario) y mira cómo cambian forma, dominio y simetría**
>
> Mueve el exponente $n$ de a medios entre $-3$ y $5$. La gráfica de $x^n$ se dibuja con la convención del curso (la de la sección de exponentes racionales) y la lectura dice su dominio, su rango y su simetría. Un punto sobre la curva en $x=a$ se arrastra con el ratón, y la lectura compara $f(a)$ con $f(-a)$: misma altura si es par, alturas opuestas si es impar. Prueba $n=0{,}5$ y $n=1{,}5$: no hay curva a la izquierda del $0$.
>
> Arrastra el punto sobre la curva a izquierda o derecha, o usa los deslizadores (con el teclado, de a un paso).
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-lab-1

**Ejemplo 5.5** (la señal que se diluye como 1/d²). En campo abierto, la potencia de una antena que llega a una distancia $d$ cae como $P(d)=k/d^2$, con $k$ fija: el mismo tamaño de señal se reparte sobre la superficie de una esfera, que crece como $d^2$. Es la función $x^{-2}$, par, con las dos ramas arriba. Si la distancia se duplica, $P(2d)=k/(4d^2)=P(d)/4$: cae a la cuarta parte. Si se triplica, a la novena. El gráfico lo muestra con claridad: la curva baja muy rápido al principio y después casi se aplana.

Una pregunta natural es cuál de $x$, $x^2$ y $x^3$ queda más arriba. Depende de dónde se mire.

**Proposición 5.6** (quién queda arriba: se invierte en 1). Si $0<x<1$, entonces $x^3<x^2<x$. Si $x>1$, entonces $x<x^2<x^3$. En $x=1$ las tres valen $1$.

La idea de la demostración: comparar dos potencias consecutivas es mirar el signo de $x^n(x-1)$.

**Demostración · [Proposición 5.6](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-orden).** $x^2-x=x(x-1)$ y $x^3-x^2=x^2(x-1)$. Para $x>0$ el factor $x$ o $x^2$ es positivo, así que ambas diferencias tienen el signo de $x-1$: negativo si $x<1$ y positivo si $x>1$. $\blacksquare$

∎

La razón intuitiva: multiplicar un número menor que 1 por sí mismo lo encoge, y uno mayor que 1, lo agranda. La misma cuenta vale para cualquier par de exponentes enteros positivos $m<n$: en $(0,1)$ queda arriba $x^m$, y en $(1,\infty)$, $x^n$.

*Diagrama: **El orden se invierte en $x=1$.** A la izquierda, el intervalo $[0,1]$: la recta $x$ queda arriba, $x^2$ en medio y $x^3$ abajo. A la derecha, $[1,3]$ con la ventana vertical de 0 a 27: el cubo queda arriba, el cuadrado en medio y la recta abajo. El punto naranja en $(1,1)$ es donde se cruzan las tres.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-3))

> **Laboratorio interactivo: Cerca de 0 y lejos: compara x, x² y x³ en [0, 1] y en [1, 10] y mira cómo se invierte cuál queda arriba**
>
> Dos gráficas: $x$, $x^2$ y $x^3$ en $[0,1]$ y en $[1,10]$. Mueve un punto en cada una (arrastrando o con el deslizador): la lectura da las tres alturas y dice cuál queda arriba. En la ventana derecha, $x^3$ crece tanto que aplasta a las otras; con el selector baja la altura de la ventana para verlas mejor.
>
> Arrastra cada panel de izquierda a derecha para mover su punto, o usa los deslizadores. Si la ventana derecha es muy alta, x y x² se pegan al eje: baja la altura para verlas.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-lab-2

## Raíz cuadrada y raíz n-ésima como inversas

Elevar al cuadrado es como pasar un número por una trituradora que no distingue signos: $3$ y $-3$ salen iguales, $9$. La raíz cuadrada intenta deshacer la trituradora, y por eso hay que decidir cuál de las dos entradas devuelve. La decisión es una convención: la raíz cuadrada devuelve la no negativa.

El [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html) dio la regla: una función estrictamente monótona tiene inversa, y su gráfica es el reflejo en $y=x$. Aquí se aplica a las potencias. Que cada número positivo tenga una **raíz $n$-ésima** (*nth root*) real y única se demostró con el axioma del supremo en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html), y que $\sqrt2$ sea irracional, en el [capítulo 5 de ese curso](https://aaramirez.github.io/mate-numeros/05-irracionales.html); no se repite aquí.

**Proposición 5.7** (las potencias son crecientes). Para $n\ge1$ entero, $x\mapsto x^n$ es estrictamente creciente en $[0,\infty)$. Si además $n$ es impar, lo es en todo $\mathbb{R}$.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-creciente).** Si $0\le y<z$, si $y=0$, $y^n=0<z^n$. Si $0<y<z$, multiplicar $n$ veces la desigualdad por números positivos mantiene el sentido estricto y da $y^n<z^n$. Para $n$ impar y $y<z\le0$: entonces $0\le-z<-y$, así que $(-z)^n<(-y)^n$ y, por ser $n$ impar, $-z^n<-y^n$, es decir $y^n<z^n$. Si $y<0<z$, $y^n<0<z^n$. $\blacksquare$

∎

**Definición 5.8** (raíz n-ésima). Sea $n\ge1$ entero. Si $n$ es impar, $\sqrt[n]{\ }\colon\mathbb{R}\to\mathbb{R}$ es la inversa de $x\mapsto x^n$. Si $n$ es par, $\sqrt[n]{\ }\colon[0,\infty)\to[0,\infty)$ es la inversa de $x\mapsto x^n$ restringida a $[0,\infty)$. Se escribe $\sqrt[n]{x}$, y $\sqrt{x}$ si $n=2$.

Hay una diferencia práctica entre los dos casos. $\sqrt[3]{-8}=-2$ porque $(-2)^3=-8$, pero $\sqrt{-4}$ no es un real: no hay número real cuyo cuadrado sea $-4$. (En los complejos, [capítulo 10 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/10-complejos.html), sí hay, y tiene dos.) Una trampa frecuente: $\sqrt{x^2}$ **no** es $x$, sino $|x|$. Con $x=-3$ da $3$, no $-3$.

Otra trampa: $\sqrt{a+b}$ no es $\sqrt{a}+\sqrt{b}$. Con $a=9$ y $b=16$, $\sqrt{25}=5$ pero $\sqrt9+\sqrt{16}=7$. La raíz no se reparte sobre la suma, porque $x\mapsto\sqrt{x}$ no es una función lineal: su gráfica se curva.

**Ejemplo 5.9** (resolver x³ = 5 con la gráfica). Ya que $x\mapsto x^3$ es estrictamente creciente en todo $\mathbb{R}$, la recta horizontal $y=5$ corta su gráfica exactamente una vez, y la abscisa de ese punto es $\sqrt[3]{5}\approx1{,}71$. En cambio $x^2=5$ tiene dos soluciones, $\pm\sqrt5$, porque la parábola es una U y la recta horizontal la corta dos veces; y $x^2=-5$ no tiene ninguna. Contar los cortes de una recta horizontal con la gráfica es una forma rápida de saber cuántas soluciones tiene $x^n=k$.

*Diagrama: **La raíz cuadrada deshace el cuadrado, pero solo en $x\ge0$.** A la izquierda, con ejes de igual escala entre 0 y 5: la parábola $y=x^2$ restringida a $x\ge0$, su reflejo en la recta punteada $y=x$, que es $y=\sqrt{x}$, y los puntos naranja $(2,4)$ y $(4,2)$, simétricos respecto de esa recta. A la derecha, dos filas de «máquinas»: con $x=3$, elevar al cuadrado da 9 y la raíz devuelve 3; con $x=-3$, el cuadrado también da 9 y la raíz devuelve 3, que no es $-3$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-4))

Los dos casos se ven en las gráficas: la raíz de índice par arranca en el origen y solo existe a la derecha; la de índice impar atraviesa el origen y existe a ambos lados, y en $0$ las dos suben casi en vertical.

*Diagrama: **Raíces pares e impares.** A la izquierda, $\sqrt{x}$ y $\sqrt[4]{x}$: nacen en el origen, existen solo para $x\ge0$ y se cruzan en $(1,1)$. A la derecha, $\sqrt[3]{x}$ y $\sqrt[5]{x}$: existen para todo real, pasan por el origen y son simétricas respecto de él; se cruzan en $(1,1)$ y en $(-1,-1)$. La ventana es la misma en los dos paneles.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-5))

Un hecho curioso: al subir el índice, las raíces se aplanan hacia $1$.

**Proposición 5.10** (las raíces se acercan a 1). Si $x>1$, entonces $1<\sqrt[n+1]{x}<\sqrt[n]{x}$ para todo $n\ge1$. Si $0<x<1$, las desigualdades se invierten: $\sqrt[n]{x}<\sqrt[n+1]{x}<1$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-aplanar).** Sean $a=\sqrt[n+1]{x}$ y $b=\sqrt[n]{x}$. Elevando a $n(n+1)$: $a^{n(n+1)}=x^n$ y $b^{n(n+1)}=x^{n+1}$. Si $x>1$, $x^n<x^{n+1}$, así que $a^{n(n+1)}<b^{n(n+1)}$ y, por ser creciente la potencia en los positivos, $a<b$. Además $a>1$ porque $a^{n+1}=x>1$. El caso $x<1$ es el mismo con las desigualdades cambiadas. $\blacksquare$

∎

Con una calculadora se ve: $\sqrt{10}\approx3{,}16$, $\sqrt[4]{10}\approx1{,}78$, $\sqrt[10]{10}\approx1{,}26$. Los valores bajan hacia $1$ sin llegar. Lo mismo pasa por debajo de $1$, subiendo.

> **Laboratorio interactivo: Raíces n-ésimas: mueve n y mira √x, ∛x y ⁴√x aplanarse hacia 1, con dominio distinto para n par e impar**
>
> Mueve el índice $n$ de 1 a 9. La gráfica de $\sqrt[n]{x}$ cubre $x$ de $-8$ a $16$, con $\sqrt{x}$, $\sqrt[3]{x}$ y $\sqrt[4]{x}$ de referencia en gris. Con $n$ par la curva solo existe a la derecha del origen; con $n$ impar, también a la izquierda y con el signo conservado. La lectura da el valor en el punto que arrastras y los valores cerca de 0 y lejos, para ver el aplanamiento hacia 1.
>
> Arrastra el punto a lo largo del eje horizontal, o usa los deslizadores. Con n par el punto no puede ir a la izquierda del 0: la raíz no existe allí.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-lab-3

## Potencias de exponente racional

La raíz es una potencia de exponente $1/n$ disfrazada, y eso permite pasar de los enteros a las fracciones sin romper nada.

**Definición 5.11** (potencia de exponente racional). Sea $r=p/q$ con $p,q$ enteros, $q\ge1$ y la fracción **irreducible** (*in lowest terms*). Para $x>0$, $x^{p/q}=\big(\sqrt[q]{x}\big)^p$. Para $x=0$ vale $0$ si $r>0$ y no existe si $r<0$. Para $x<0$, $x^{p/q}$ solo se define si $q$ es impar, con la misma fórmula $\big(\sqrt[q]{x}\big)^p$.

**Observación 5.12** (la convención para x < 0, con la fracción reducida). En todo el curso, $x^{p/q}$ con $x<0$ se define solo cuando la fracción **irreducible** $p/q$ tiene $q$ impar. La razón: sin reducir, la misma potencia daría dos respuestas. Con $x=-8$ y el exponente $2/6=1/3$: $\sqrt[3]{-8}=-2$, pero $\big((-8)^2\big)^{1/6}=64^{1/6}=2$. Como $2/6$ y $1/3$ son el mismo número, una potencia no puede valer $-2$ y $2$ a la vez, y se elige reducir primero.

Ejemplos: $x^{1/3}=\sqrt[3]{x}$ existe para todo real ($q=3$ es impar) y es impar; $x^{2/3}=(\sqrt[3]{x})^2$ también existe para todo real, pero es par y no negativa: en $x=-8$ vale $(-2)^2=4$. En cambio $x^{1/2}$ y $x^{3/4}$ ($q$ par) solo existen para $x\ge0$. Y $x^{-1/2}=1/\sqrt{x}$ solo para $x>0$.

**Ejemplo 5.13** (una ley de exponentes que falla con x < 0). Con $x=-8$: $x^{2/3}=(\sqrt[3]{-8})^2=4$. Y $(x^{2/3})^{3/2}$ sería $4^{3/2}=(\sqrt4)^3=8$, no $-8$. Con la ley $(x^a)^b=x^{ab}$ se esperaría $x^1=-8$, pero lo que da es $|x|=8$. En general, $(x^{2/3})^{3/2}=|x|$ para todo $x$. La ley $(x^a)^b=x^{ab}$ es cierta si $x>0$, y con $x<0$ se pierde el signo.

**Ejemplo 5.14** (el metabolismo y la masa). En biología, el gasto de energía en reposo de los mamíferos crece aproximadamente como la masa elevada a $3/4$ (la ley de Kleiber, hallada con datos de especies muy distintas). Es la función $m^{3/4}$: un animal $16$ veces más pesado gasta $16^{3/4}=8$ veces más energía, no $16$. Una potencia fraccionaria menor que $1$ crece, pero más despacio que la identidad, como ocurre con las raíces.

*Diagrama: **Árbol de decisión para $x^{p/q}$.** Primero se reduce $p/q$ (por ejemplo, $2/6$ pasa a $1/3$). Después se mira $q$. Si $q$ es par, la función existe solo para $x\ge0$ (para $x>0$ si $p<0$). Si $q$ es impar, existe para todo real (sin el 0 si $p<0$), y se mira $p$: par da una función par con rango no negativo, como $x^{2/3}$; impar da una función impar, como $x^{1/3}$. Debajo, la advertencia con $x=-8$ y $2/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-6))

Para $x>0$ las leyes de los exponentes siguen valiendo con exponentes racionales: $x^ax^b=x^{a+b}$ y $(x^a)^b=x^{ab}$. Para $x<0$ hay que ir con cuidado: $\big((-1)^2\big)^{1/2}=1$, mientras que $(-1)^{2\cdot\frac12}=-1$. Las leyes se prueban para bases positivas, y esas son las únicas que este curso usa sin vigilancia. Los exponentes irracionales y reales, $b^x$ con $b>0$, esperan al [capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html).

> **Laboratorio interactivo: Exponente racional: escribe x^(p/q) y mira cómo q decide si la función existe para x negativo**
>
> Elige el numerador $p$ y el denominador $q$ con los deslizadores (o con los botones de ejemplos). El laboratorio reduce la fracción, dice si $q$ es par o impar, dibuja la curva con la convención del curso y muestra el cálculo en el punto $x$ que arrastras: con $x<0$ y $q$ impar da los pasos $\big(\sqrt[q]{x}\big)^p$; con $q$ par dice que no existe. Con el botón $x^{2/6}$ y $x=-8$ aparece la advertencia del texto: sin reducir habría dos respuestas.
>
> Arrastra el punto a lo largo del eje horizontal, o usa los deslizadores. Prueba x = −8 con 2/3, con 1/2 y con 2/6.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-lab-4

### Práctica (en la terminal): Potencias racionales de números negativos: NumPy, SymPy y la convención

Vas a ver cómo se comportan `np.power`, `np.cbrt` y SymPy con $(-8)^{1/3}$, a programar la convención del curso y a graficar $x^{2/3}$ con y sin ella. Necesitas Python 3.10 o más reciente. Crea la carpeta `funciones` con un entorno virtual y las bibliotecas del curso (si ya la tienes de otro capítulo, solo actívala).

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

1. Guarda este programa como `potencias.py`. La función `raiz_real` implementa la raíz de índice impar (con signo) y la de índice par (solo para $x\ge0$); `potencia` reduce el exponente con `Fraction` antes de calcular.

```
"""x^(p/q) con x negativo: lo que dicen NumPy, SymPy y la convención del curso.

Uso: python potencias.py
"""
from fractions import Fraction
import warnings

import matplotlib.pyplot as plt
import numpy as np
import sympy as sp

warnings.filterwarnings("ignore")  # NumPy avisa del nan; aquí lo mostramos nosotros

def raiz_real(x, q):
    """Raíz q-ésima real: con q impar existe también para x negativo; con q par, solo para x >= 0."""
    x = np.asarray(x, dtype=float)
    if q % 2 == 1:
        return np.sign(x) * np.abs(x) ** (1 / q)
    return np.where(x >= 0, np.abs(x) ** (1 / q), np.nan)

def potencia(x, exponente):
    """x^(p/q) con la convención del curso: primero se reduce p/q, luego (raíz q-ésima)^p."""
    r = Fraction(exponente)  # Fraction ya devuelve la fracción irreducible
    return raiz_real(x, r.denominator) ** r.numerator

x = np.array([-8.0, -1.0, 1.0, 8.0])
print("x                     ", x)
print("np.power(x, 1/3)      ", np.power(x, 1 / 3))
print("np.cbrt(x)            ", np.cbrt(x))
print("potencia(x, 1/3)      ", potencia(x, Fraction(1, 3)))
print("potencia(x, 2/3)      ", potencia(x, Fraction(2, 3)))
print("potencia(x, 1/2)      ", potencia(x, Fraction(1, 2)))
print("SymPy (-8)**(1/3)     ", sp.Integer(-8) ** sp.Rational(1, 3))
print("SymPy real_root(-8, 3)", sp.real_root(-8, 3))
print("2/6 se reduce a       ", Fraction(2, 6))

t = np.linspace(-8, 8, 801)
fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(t, np.power(t, 2 / 3), "--", label="np.power(x, 2/3)")
ax.plot(t, potencia(t, Fraction(2, 3)), label="con la convención")
ax.axhline(0, color="gray", lw=0.5)
ax.axvline(0, color="gray", lw=0.5)
ax.legend()
plt.show()
```

2. Córrelo:

```
# Windows
python potencias.py

# macOS y Linux
python3 potencias.py
```

En esta máquina, la salida de texto fue:

```
x                      [-8. -1.  1.  8.]
np.power(x, 1/3)       [nan nan  1.  2.]
np.cbrt(x)             [-2. -1.  1.  2.]
potencia(x, 1/3)       [-2. -1.  1.  2.]
potencia(x, 2/3)       [4. 1. 1. 4.]
potencia(x, 1/2)       [       nan        nan 1.         2.82842712]
SymPy (-8)**(1/3)      2*(-1)**(1/3)
SymPy real_root(-8, 3) -2
2/6 se reduce a        1/3
```

**Qué observar:** `np.power(-8, 1/3)` da `nan` aunque $\sqrt[3]{-8}=-2$ exista como real: NumPy calcula con la fórmula general y no sabe que $1/3$ tiene denominador impar. `np.cbrt` y la función `potencia` sí dan $-2$, y con $2/3$ dan $4$ en $x=-8$ y en $x=8$: la curva es par. SymPy devuelve `2*(-1)**(1/3)`, la raíz **compleja** principal, y hay que pedir `real_root` para obtener $-2$: cada biblioteca tiene su convención y conviene saber cuál usa. En la gráfica, la línea punteada de `np.power` solo existe a la derecha del 0, y la de la convención es simétrica.

## Valor absoluto como función

El **valor absoluto** (*absolute value*) de un **número** (su distancia al 0, la desigualdad triangular, las inecuaciones) está en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html); no se repite. Aquí interesa la **función** $x\mapsto|x|$ y lo que su gráfica enseña.

**Definición 5.15** (la función valor absoluto). $|x|=x$ si $x\ge0$ y $|x|=-x$ si $x<0$. Es una función $\mathbb{R}\to[0,\infty)$, par, con $\sqrt{x^2}=|x|$ y $|x-a|$ la distancia de $x$ a $a$.

La gráfica es una V con vértice en el origen: la recta $y=x$ a la derecha y su reflejo, $y=-x$, a la izquierda. Es lo que queda si se toma la recta $y=x$ y la parte que estaba bajo el eje se dobla hacia arriba. Dos hechos útiles: no es una función suave (tiene un **quiebre**, *corner*, en el vértice) y es una **función a trozos** (*piecewise function*) con dos trozos, como las del [capítulo 2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html).

*Diagrama: **El valor absoluto como función.** A la izquierda, la recta $y=x$ en gris punteado y la V de $|x|$ en azul: la parte de la recta bajo el eje se refleja hacia arriba (la flecha lleva $(-3,-3)$ a $(-3,3)$). A la derecha, la recta numérica: $|-3|=3$ es la distancia de $-3$ a $0$, y $|-3-2|=5$ es la distancia de $-3$ a $2$. Debajo, la definición por trozos.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-7))

Cuando se suman varios valores absolutos, cada uno aporta un quiebre en el punto donde su interior cambia de signo, y entre quiebres la gráfica es un segmento recto. Eso permite dibujar sin calcular punto a punto.

**Teorema 5.16** (la suma de dos distancias). Para $a\le b$, la función $f(x)=|x-a|+|x-b|$ vale $a+b-2x$ si $x\le a$, vale $b-a$ si $a\le x\le b$ y vale $2x-a-b$ si $x\ge b$. Su mínimo es $b-a$, y se alcanza exactamente en $[a,b]$.

La idea de la demostración: separar los tres casos según el signo de $x-a$ y de $x-b$, y quitar las barras.

**Demostración · [Teorema 5.16](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-suma-abs).** Si $x\le a\le b$, los dos números $x-a$ y $x-b$ son no positivos, así que $f(x)=(a-x)+(b-x)=a+b-2x$. Si $a\le x\le b$, $x-a\ge0$ y $x-b\le0$, y $f(x)=(x-a)+(b-x)=b-a$. Si $x\ge b\ge a$, los dos son no negativos y $f(x)=2x-a-b$. En los tres tramos, $f(x)\ge b-a$: en el primero, $a+b-2x\ge a+b-2a=b-a$; en el tercero, $2x-a-b\ge2b-a-b=b-a$. $\blacksquare$

∎

El resultado es una forma de la desigualdad triangular: la suma de las distancias de $x$ a dos puntos nunca es menor que la distancia entre ellos, y es igual solo cuando $x$ está en medio.

**Ejemplo 5.17** (resolver |x − 1| + |x + 2| = 5). Con $a=-2$ y $b=1$, la función vale $-2x-1$ a la izquierda de $-2$, vale $3$ en $[-2,1]$ y vale $2x+1$ a la derecha de $1$. El valor $5$ es mayor que el mínimo $3$, así que se corta en las dos ramas inclinadas. En la izquierda, $-2x-1=5$ da $x=-3$, y $-3\le-2$ cumple. En la derecha, $2x+1=5$ da $x=2$, y $2\ge1$ cumple. Soluciones: $x=-3$ y $x=2$. Con $5<3$ no habría ninguna, y con $5=3$ serían todos los puntos de $[-2,1]$.

**Ejemplo 5.18** (dónde poner la antena). Tres pueblos están en los kilómetros $0$, $3$ y $10$ de una carretera recta, y se quiere poner un repetidor que minimice la suma de las distancias, $f(x)=|x|+|x-3|+|x-10|$. Con tres términos hay tres quiebres y cuatro tramos. A la izquierda de $0$ la pendiente es $-3$; entre $0$ y $3$ es $1-1-1=-1$; entre $3$ y $10$ es $1+1-1=1$; después de $10$, $3$. La función baja mientras la pendiente es negativa y sube cuando es positiva, así que el mínimo está en el cambio de signo, en $x=3$, donde $f(3)=3+0+7=10$. Es el pueblo del medio. Con dos pueblos cualquier punto entre ellos servía, y con tres hay un único mejor lugar.

> **Laboratorio interactivo: Quiebres del valor absoluto: suma |x − 1| + |x + 2| y mira el quiebre en cada punto donde un término cambia de signo**
>
> Los puntos $a$ y $b$ (por defecto $a=1$ y $b=-2$) se arrastran sobre el eje, o se mueven con los deslizadores. La gráfica muestra $|x-a|$ en gris punteado, $|x-b|$ en rosa y la suma en azul, con un punto verde en cada quiebre. La lectura escribe la fórmula por trozos de la suma, con las pendientes $-2$, $0$ y $2$, y el mínimo, que es la distancia entre $a$ y $b$.
>
> Arrastra los puntos a y b sobre el eje horizontal, o usa los deslizadores. Por defecto a = 1 y b = −2: la suma |x − 1| + |x + 2|.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-lab-5

## Parte entera y parte fraccionaria: funciones con saltos

Un estacionamiento cobra por hora completa o empezada. Una compañía de telefonía que factura por minuto empezado cobra una llamada de 2 minutos y 10 segundos como 3 minutos. Una edad se cuenta en años cumplidos. Detrás hay dos funciones distintas pero hermanas: una que redondea hacia abajo y otra que redondea hacia arriba.

**Definición 5.19** (parte entera, techo y parte fraccionaria). La **parte entera** (*floor*) de $x\in\mathbb{R}$ es el único entero $\lfloor x\rfloor$ con $\lfloor x\rfloor\le x<\lfloor x\rfloor+1$. El **techo** (*ceiling*) es $\lceil x\rceil=-\lfloor-x\rfloor$, el menor entero mayor o igual que $x$. La **parte fraccionaria** (*fractional part*) es $\operatorname{frac}(x)=x-\lfloor x\rfloor$.

Que ese entero exista y sea único se demostró en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html). Aquí se usa. Ejemplos: $\lfloor3{,}7\rfloor=3$, $\lfloor-3{,}7\rfloor=-4$ (hacia abajo, no hacia el cero), $\lceil3{,}2\rceil=4$, $\operatorname{frac}(3{,}7)=0{,}7$ y $\operatorname{frac}(-3{,}7)=0{,}3$, porque $-3{,}7=-4+0{,}3$. La parte fraccionaria siempre está en $[0,1)$. La gráfica de la parte entera es una **escalera** (*staircase*) y la de la parte fraccionaria, un **diente de sierra** (*sawtooth wave*).

*Diagrama: **Escalera y diente de sierra.** Arriba, $y=\lfloor x\rfloor$ entre $-3$ y $3$: escalones horizontales de largo 1, con punto lleno a la izquierda (el valor se alcanza) y círculo vacío a la derecha (ahí ya salta), y la recta $y=x$ punteada. Abajo, $y=\operatorname{frac}(x)$ en la misma escala horizontal: sube de 0 a casi 1 y vuelve a 0 en cada entero. La línea rosada en $x=-1{,}25$ marca $\lfloor x\rfloor=-2$ y $\operatorname{frac}(x)=0{,}75$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-8))

**Proposición 5.20** (la parte fraccionaria se repite cada 1). Para todo $x\in\mathbb{R}$ y todo $k\in\mathbb{Z}$, $\lfloor x+k\rfloor=\lfloor x\rfloor+k$ y $\operatorname{frac}(x+k)=\operatorname{frac}(x)$. Además $x=\lfloor x\rfloor+\operatorname{frac}(x)$ y $0\le\operatorname{frac}(x)<1$.

**Demostración · [Proposición 5.20](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-frac-periodica).** De $\lfloor x\rfloor\le x<\lfloor x\rfloor+1$ se obtiene $\lfloor x\rfloor+k\le x+k<\lfloor x\rfloor+k+1$, y por la unicidad del entero, $\lfloor x+k\rfloor=\lfloor x\rfloor+k$. Entonces $\operatorname{frac}(x+k)=x+k-\lfloor x\rfloor-k=\operatorname{frac}(x)$. Las otras dos afirmaciones son la definición reescrita. $\blacksquare$

∎

Una función con esa propiedad se llama **periódica** (*periodic*): su gráfica se repite al desplazarla; aquí, con **período** 1. Las trigonométricas, en los capítulos 9 y 10, son las periódicas más importantes.

Las dos funciones tienen **saltos**: la gráfica no se puede trazar sin levantar el lápiz. En cada entero, $\lfloor x\rfloor$ sube 1 de golpe, y $\operatorname{frac}(x)$ cae de casi 1 a 0. El convenio de los puntos huecos y llenos dice cuál valor se toma en el salto: el de arriba para la parte entera, que vale $n$ en $x=n$. No se necesita límite alguno para ver esto: basta mirar $x=1{,}99$ y $x=2$ en la tabla.

**Ejemplo 5.21** (minutos empezados). Si cada minuto empezado cuesta $0{,}05$, una llamada de $t$ segundos cuesta $0{,}05\cdot\lceil t/60\rceil$. Con $t=130$ s: $\lceil130/60\rceil=\lceil2{,}17\rceil=3$ minutos y $0{,}15$. Con $t=120$ s justo, $\lceil2\rceil=2$ y $0{,}10$. Con $t=121$ s, $3$ minutos otra vez. El costo es una escalera: constante entre múltiplos de 60 y con un salto de $0{,}05$ al pasarlos. Es la tarifa por tramos del [capítulo 2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html), con infinitos tramos de ancho igual.

**Ejemplo 5.22** (la hora del día). Si han pasado $t$ horas desde la medianoche, la hora del reloj es $24\cdot\operatorname{frac}(t/24)$. Con $t=50$, $50/24=2{,}0833\ldots$, $\operatorname{frac}=0{,}0833\ldots$ y la hora es $2$: las 2 de la madrugada, dos días después. Es el diente de sierra del laboratorio, con el diente estirado a 24 horas. La **división con resto** de los enteros es lo mismo: $a=qb+r$ con $q=\lfloor a/b\rfloor$ y $r=a-b\lfloor a/b\rfloor$, que en Python se escriben `a // b` y `a % b`.

La parte entera es creciente, pero no estrictamente: $\lfloor1{,}2\rfloor=\lfloor1{,}8\rfloor$. Por eso, según el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html), no tiene inversa: muchos $x$ comparten la misma salida, y desde el valor $1$ no se puede saber si se venía de $1{,}2$ o de $1{,}8$.

> **Laboratorio interactivo: Escalera y diente de sierra: arrastra x y mira ⌊x⌋ saltar en cada entero mientras la parte fraccionaria dibuja un diente de sierra**
>
> Arrastra $x$ sobre cualquiera de las dos gráficas, o muévelo con el deslizador (de a una centésima). La lectura escribe $x=\lfloor x\rfloor+\operatorname{frac}(x)$ con aritmética exacta y avisa cuando $x$ es un entero o está a una centésima de serlo. Los botones llevan $x$ a $-2{,}5$ (negativo), a $1{,}99$, a $2$ y a $-0{,}5$.
>
> Arrastra horizontalmente sobre cualquiera de las dos gráficas, o usa el deslizador (de a una centésima). Prueba x = 1,99 y x = 2: un paso mínimo cambia la escalera entera.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-lab-6

Con esta sección el catálogo básico queda completo hasta aquí. Las funciones que siguen (polinomios, racionales, exponencial, trigonométricas) se arman con estas piezas y con las transformaciones del [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html).

*Diagrama: **El catálogo hasta el capítulo 5.** Diez miniaturas con la misma ventana de $-3$ a $3$. Arriba: $x$, $x^2$, $x^3$, $|x|$ y $1/x$. Abajo: $\sqrt{x}$, $\sqrt[3]{x}$, $x^{2/3}$, $\lfloor x\rfloor$ y $\operatorname{frac}(x)$. Bajo cada una, dominio y rango. Las seis primeras funciones del capítulo 3 se completan con la raíz cúbica, la potencia $x^{2/3}$, la parte entera y la parte fraccionaria.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#05-diagrama-9))

> **En la práctica.** **Dónde aparecen.** La ley del cuadrado inverso ($1/d^2$) rige la intensidad de una señal y de la luz; las raíces aparecen en la desviación estándar y en la distancia entre dos puntos; el valor absoluto, en el error de una medición y en la **norma $L_1$** (*L1 norm*: la suma de valores absolutos) que usan los modelos de datos como función de pérdida; la parte entera y el techo, en el cobro por tramos, en la división con resto (`//` y `%` en Python) y en el cálculo de cuántas páginas, paquetes o canales hacen falta. En NumPy, `np.abs`, `np.floor`, `np.ceil`, `np.cbrt` y `np.sqrt` son estas mismas funciones.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Sin dibujar, di si cada función es par, impar o ninguna, y da su dominio: (a) $x^{-4}$; (b) $x^{-3}$; (c) $x^{5}+x$; (d) $x^2+x^3$.

**Pista.** Calcula $f(-x)$ y compara con $f(x)$ y con $-f(x)$. En (c) y (d) mira cada sumando.

**Solución.** (a) Par, dominio $\mathbb{R}\setminus\{0\}$. (b) Impar, dominio $\mathbb{R}\setminus\{0\}$. (c) Impar: $(-x)^5+(-x)=-(x^5+x)$; dominio $\mathbb{R}$. (d) Ninguna: $f(-x)=x^2-x^3$, que no es $f(x)$ ni $-f(x)$ (por ejemplo $f(1)=2$ y $f(-1)=0$); dominio $\mathbb{R}$.

**Ejercicio 5.2** ★☆☆. Ordena de menor a mayor $x$, $x^2$, $x^3$ y $x^{-1}$ en (a) $x=0{,}5$ y (b) $x=2$.

**Pista.** Calcula los cuatro valores. Recuerda la [Proposición 5.6](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-orden).

**Solución.** (a) $x^3=0{,}125<x^2=0{,}25<x=0{,}5<x^{-1}=2$. (b) $x^{-1}=0{,}5<x=2<x^2=4<x^3=8$.

**Ejercicio 5.3** ★☆☆. Calcula: (a) $\sqrt[3]{-27}$; (b) $64^{2/3}$; (c) $(-8)^{4/3}$; (d) $\lfloor-2{,}1\rfloor+\lceil-2{,}1\rceil$.

**Pista.** En (b) y (c), primero la raíz y después la potencia. En (c), $q=3$ es impar y $p=4$ es par.

**Solución.** (a) $-3$. (b) $(\sqrt[3]{64})^2=4^2=16$. (c) $(\sqrt[3]{-8})^4=(-2)^4=16$. (d) $\lfloor-2{,}1\rfloor=-3$ y $\lceil-2{,}1\rceil=-2$: la suma es $-5$.

**Ejercicio 5.4** ★★☆. Di para qué $x$ existe cada función según la convención del curso: (a) $x^{3/5}$; (b) $x^{-2/3}$; (c) $x^{4/6}$; (d) $x^{5/2}$.

**Pista.** Reduce la fracción antes de mirar el denominador.

**Solución.** (a) $q=5$ impar: todo $\mathbb{R}$. (b) $q=3$ impar, $p<0$: $\mathbb{R}\setminus\{0\}$. (c) $4/6=2/3$, $q=3$: todo $\mathbb{R}$ (es par: $(\sqrt[3]{x})^2\ge0$). (d) $q=2$ par: $[0,\infty)$.

**Ejercicio 5.5** ★★☆. Demuestra que si $0<x<y$, entonces $\sqrt[n]{x}<\sqrt[n]{y}$, y que $\sqrt{x^2}=|x|$ para todo real $x$.

**Pista.** Para la primera, por contradicción: si $\sqrt[n]{y}\le\sqrt[n]{x}$, eleva a $n$ con la [Proposición 5.7](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-creciente). Para la segunda, separa $x\ge0$ y $x<0$.

**Solución.** Si $\sqrt[n]{y}\le\sqrt[n]{x}$, como la potencia es creciente en los positivos, $y\le x$, contra $x<y$. Para la segunda: si $x\ge0$, $\sqrt{x^2}=x=|x|$ (la raíz devuelve el número no negativo cuyo cuadrado es $x^2$, y es $x$); si $x<0$, $-x>0$ y $(-x)^2=x^2$, así que $\sqrt{x^2}=-x=|x|$.

**Ejercicio 5.6** ★★☆. Resuelve $|x+3|+|x-1|=6$ y describe el conjunto de soluciones de $|x+3|+|x-1|\le4$.

**Pista.** Con $a=-3$ y $b=1$, el [Teorema 5.16](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html#c05-suma-abs) da el mínimo $4$ en $[-3,1]$.

**Solución.** A la izquierda de $-3$: $-2x-2=6$ da $x=-4$ (cumple, $-4\le-3$). A la derecha de $1$: $2x+2=6$ da $x=2$ (cumple). Soluciones: $\{-4,2\}$. Para $\le4$: el mínimo es $4$ y se alcanza en todo $[-3,1]$, así que el conjunto de soluciones es $[-3,1]$.

**Ejercicio 5.7** ★★☆. Una llamada cuesta $0{,}04$ por minuto empezado más un cargo fijo de $0{,}10$. Escribe el costo $C(t)$ con $t$ en segundos, evalúa $C(59)$, $C(60)$ y $C(61)$, y di cuál es el rango de $C$.

**Pista.** Los minutos empezados son $\lceil t/60\rceil$. Para $t>0$ es al menos $1$.

**Solución.** $C(t)=0{,}10+0{,}04\lceil t/60\rceil$ para $t>0$. $C(59)=0{,}10+0{,}04\cdot1=0{,}14$, $C(60)=0{,}14$ y $C(61)=0{,}10+0{,}04\cdot2=0{,}18$. El rango es $\{0{,}14,\ 0{,}18,\ 0{,}22,\dots\}$, un conjunto discreto: $C$ solo toma valores de la forma $0{,}10+0{,}04m$ con $m\in\mathbb{N}_{\ge1}$.

**Ejercicio 5.8** ★★★. Demuestra que $\lfloor x\rfloor+\lfloor-x\rfloor$ vale $0$ si $x$ es entero y $-1$ si no, y que $\lceil x\rceil=\lfloor x\rfloor+1$ cuando $x\notin\mathbb{Z}$. Deduce que $\operatorname{frac}(-x)=1-\operatorname{frac}(x)$ si $x\notin\mathbb{Z}$.

**Pista.** Escribe $x=m+f$ con $m=\lfloor x\rfloor$ y $f=\operatorname{frac}(x)$, y estudia $f=0$ y $0<f<1$ por separado.

**Solución.** Si $f=0$, $-x=-m$ es entero y $\lfloor x\rfloor+\lfloor-x\rfloor=m-m=0$. Si $0<f<1$, $-x=(-m-1)+(1-f)$ con $0<1-f<1$, así que $\lfloor-x\rfloor=-m-1$ y la suma es $-1$. Entonces $\lceil x\rceil=-\lfloor-x\rfloor=m+1=\lfloor x\rfloor+1$. Y $\operatorname{frac}(-x)=-x-(-m-1)=1-f$.

## Con la IA

### Prompt para la IA: Revisar mi gráfica de una potencia

```
Voy a describirte la gráfica de $x^{p/q}$ para un par de números $p$ y $q$ que elijo yo, y quiero que me digas si mi descripción es correcta: dominio, rango, simetría y cómo se comporta cerca de 0. No me des la respuesta antes: pregúntame primero si reduje la fracción y qué pasa con $x<0$.
```

### Prompt para la IA: Escalones de una tarifa

```
Dame tres situaciones cotidianas que se modelen con la parte entera o el techo (tarifas, envíos, páginas, lotes). Para cada una, pídeme que escriba la fórmula con $\lfloor\cdot\rfloor$ o $\lceil\cdot\rceil$ y que diga dónde están los saltos. Después corrige mis respuestas y explícame por qué hay un salto en cada punto.
```

## La idea clave

El exponente decide la forma: par o impar, positivo o negativo, entero o fraccionario. Si es par, la función es par y su gráfica se dobla simétrica; si es impar, es impar y pasa por el origen de lado a lado; si es negativo, deja un hueco en 0 y se pega a los ejes; si es fraccionario, mira el denominador reducido: par, solo existe a la derecha; impar, existe a ambos lados. Las raíces son las inversas de las potencias, restringidas a $x\ge0$ cuando el exponente es par. El valor absoluto añade quiebres y la parte entera, saltos: dos formas de que una gráfica no sea suave.

## Pruébate

### Pruébate

- **¿Qué pasa con $x^2$, $x^4$ y $x^6$ al comparar sus alturas en $(0,1)$?**
  Respuesta: Cuanto mayor es el exponente, más baja queda la curva: $x^6<x^4<x^2$ en $(0,1)$.
- **¿Por qué $\sqrt[3]{-8}$ existe y $\sqrt{-4}$ no (en los reales)?**
  Respuesta: Porque el cubo de un negativo es negativo, pero el cuadrado de cualquier real no es negativo.
- **¿Cuánto vale $\sqrt{x^2}$?**
  Respuesta: $|x|$, no $x$.
- **¿Existe $x^{2/6}$ para $x=-8$?**
  Respuesta: Se reduce a $x^{1/3}$ y vale $\sqrt[3]{-8}=-2$.
- **¿Cuánto es $\lfloor-0{,}5\rfloor$ y cuánto es $\operatorname{frac}(-0{,}5)$?**
  Respuesta: $-1$ y $0{,}5$.
- **¿Dónde tiene su mínimo $|x-1|+|x+2|$?**
  Respuesta: En todo el intervalo $[-2,1]$, donde vale $3$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula una computadora $x^y$ con $y$ real, y qué errores de redondeo aparecen cerca de $x=0$?
   Pista: busca «how pow is implemented exp log floating point».
2. ¿Por qué la gravedad y la luz siguen $1/d^2$, y qué cambia en otras dimensiones?
   Pista: busca «inverse square law derivation sphere area».
3. ¿Qué funciones se escriben $\lfloor x\rfloor$, $\lceil x\rceil$ y «redondeo bancario» en Python y cuál usa `round`?
   Pista: busca «Python round banker's rounding».
4. ¿Qué es la norma $L_1$ y por qué se parece a sumar valores absolutos?
   Pista: busca «L1 norm Manhattan distance absolute value».
5. ¿Se puede dar sentido a $x^{\sqrt2}$? ¿Cómo?
   Pista: busca «real exponent definition supremum rational exponents», y el capítulo 8.

## Para saber más

### Para saber más

- [Common graphs](https://tutorial.math.lamar.edu/Classes/Alg/CommonGraphs.aspx) · gráficas de las funciones básicas con ejemplos de transformaciones, en inglés
- [Floor and ceiling functions](https://en.wikipedia.org/wiki/Floor_and_ceiling_functions) · propiedades, identidades y usos de la parte entera, en inglés
- [Nth root](https://en.wikipedia.org/wiki/Nth_root) · raíces reales y complejas, signos y la convención del valor principal, en inglés
- [numpy.cbrt](https://numpy.org/doc/stable/reference/generated/numpy.cbrt.html) · la raíz cúbica real que usa la práctica, en inglés
- [real_root en SymPy](https://docs.sympy.org/latest/modules/functions/elementary.html#sympy.functions.elementary.miscellaneous.real_root) · la raíz real n-ésima de un número negativo, en inglés
