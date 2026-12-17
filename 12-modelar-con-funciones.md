---
titulo: "Modelar datos con funciones"
curso: "Funciones"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelar datos con funciones

*Una tabla de números no explica nada hasta que alguien dice qué función la genera. Este capítulo reúne todo el catálogo: recta, potencia, exponencial, logaritmo y sinusoide, y enseña a elegir la familia mirando los datos, a enderezarlos con escalas logarítmicas, a medir cuánto se equivoca un modelo y a no creerle más de lo que merece.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Del fenómeno a la fórmula: variables, unidades y parámetros

El Banco Mundial publica cuánta gente vivía en cada país cada año. Para Kenia, de 1960 a 2020, son trece cifras cada cinco años: de $7{,}70$ a $52{,}22$ millones. Una tabla así responde lo que ya pasó. Para responder «¿cuántos serán en 2030?» o «¿cuándo se duplica?», hace falta una **función** que reproduzca la tabla y que se pueda evaluar donde no hay datos. Esa función es un modelo.

**Definición 12.1** (modelo). Un **modelo** (*model*) es una función $y=f(x;\,p_1,\dots,p_k)$ que se propone para describir un fenómeno. La $x$ y la $y$ son las **variables** (*variables*: lo que se mide); los $p_i$ son los **parámetros** (*parameters*: números que quedan fijos en el fenómeno y que se ajustan con los datos). La **familia** (*family*) del modelo es el tipo de fórmula: recta $mx+n$, potencia $Cx^p$, exponencial $Cb^x$, etc.

Elegir un modelo son dos decisiones separadas: primero la familia, que dice la *forma*, y después los parámetros, que fijan *cuánto*. Un modelo no es la realidad: es una simplificación útil, y su valor se juzga por lo bien que predice, no por lo bonita que sea la fórmula.

*Diagrama: **El ciclo del modelado.** Seis pasos, desde el fenómeno hasta la predicción, con un camino de vuelta: si el error es grande o la predicción falla, se elige otra familia.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-1))

Antes de mirar datos conviene mirar las **unidades**. Cada variable y cada parámetro mide algo: metros, segundos, grados, personas. Una fórmula solo tiene sentido si sus dos lados miden lo mismo.

**Observación 12.2** (las unidades de los dos lados coinciden). En una fórmula correcta (**homogeneidad dimensional**, *dimensional homogeneity*): **(a)** todos los términos que se suman o se igualan tienen la misma unidad; **(b)** el argumento de $\operatorname{sen}$, $\cos$, $e^{(\cdot)}$, $\ln$ o de una potencia de base fija como $2^{(\cdot)}$ es un número puro, sin unidad. Por (b), en $e^{kt}$ el parámetro $k$ tiene la unidad inversa de $t$.

La razón de (b) es que estas funciones se construyen con potencias y sumas de su argumento: $e^u=1+u+u^2/2+\cdots$ sumaría metros con metros cuadrados. Por eso $\operatorname{sen}(\text{3 s})$ no significa nada y el radián, una longitud entre una longitud, es un número puro ([Observación 9.2](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-sin-unidad)).

**Ejemplo 12.3** (caída libre). La altura de un objeto que cae desde $h_0$ es $h=h_0-\tfrac12\,g\,t^2$. Con $h$ y $h_0$ en metros y $t$ en segundos, el último término debe medir metros, así que $g$ mide $\text{m/s}^2$: la unidad de $g$ se *deduce*. Si alguien escribe $h=h_0-\tfrac12\,g\,t$, el término da $(\text{m/s}^2)\cdot\text{s}=\text{m/s}$, que no es metros: la fórmula está mal, y se descubre sin ningún dato.

**Ejemplo 12.4** (el periodo del péndulo). Un péndulo de largo $L$ (m) en un lugar con gravedad $g$ (m/s²) tiene periodo $P=2\pi\sqrt{L/g}$. Unidades: $\sqrt{\text{m}\big/(\text{m/s}^2)}=\sqrt{\text{s}^2}=\text{s}$. Es una potencia $L^{1/2}g^{-1/2}$ ([capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html)) cuyo exponente $1/2$ no se midió: lo impone el análisis de unidades.

Esta comprobación no demuestra que la fórmula sea cierta (una fórmula con las unidades bien puede tener un coeficiente equivocado), pero descarta de golpe las que no pueden serlo.

> **Laboratorio interactivo: Unidades primero: arma un modelo con variables y parámetros y mira cómo el laboratorio verifica que las unidades de los dos lados coinciden**
>
> Elige un fenómeno (caída libre, enfriamiento, población, marea o péndulo). Las variables tienen su unidad fija; tú eliges la unidad de cada parámetro. Una balanza pone en un platillo la unidad del lado izquierdo y, en el otro, la de cada término del lado derecho: se nivela y se pone verde cuando todas coinciden y los argumentos de $\operatorname{sen}$, $e$ y $2^{(\cdot)}$ no tienen unidad. La casilla «versión con un error» cambia la fórmula por una incorrecta: busca qué unidades la harían pasar.
>
> Variables: unidad fija. Parámetros: elige tú su unidad. La balanza se nivela cuando todos los términos tienen la unidad del lado izquierdo y lo que va dentro de sen, e o una potencia de base fija no tiene unidades.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-lab-3

## Reconocer la familia en una tabla de datos

Cada familia deja una huella distinta en una tabla de valores con $x$ equiespaciada. Se mira cuánto cambia $y$ de una fila a la siguiente, de dos maneras: restando y dividiendo.

**Proposición 12.5** (la huella de cada familia). Sean $x_i=x_0+ih$ equiespaciados y $y_i=f(x_i)$. Escribimos $\Delta y_i=y_{i+1}-y_i$ y $\Delta^2y_i=\Delta y_{i+1}-\Delta y_i$. **(a)** Si $f(x)=mx+n$, entonces $\Delta y_i=mh$ para todo $i$. **(b)** Si $f(x)=ax^2+bx+c$, entonces $\Delta^2y_i=2ah^2$ para todo $i$. **(c)** Si $f(x)=C\,b^x$, entonces $y_{i+1}/y_i=b^h$ para todo $i$. **(d)** Si $f(x)=C\,x^p$ y los $x_i=x_0r^i$, con $x_0>0$ y $r>0$, se **multiplican** por $r$ en cada paso, entonces $y_{i+1}/y_i=r^p$ para todo $i$.

**Demostración · [Proposición 12.5](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#c12-huella).** Idea: una familia es una ley de crecimiento, y cada fila de diferencias o cocientes la deja al descubierto. (a) $m(x+h)+n-(mx+n)=mh$. (b) $\Delta y_i=a(2x_ih+h^2)+bh$, y restar dos de estas da $2ah^2$. (c) $Cb^{x+h}/(Cb^{x})=b^{h}$: $C$ se cancela y queda un cociente de potencias de la misma base (como en la proposición [Proposición 8.7](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-exp-forma)). (d) $C(x_0r^{i+1})^p/\bigl(C(x_0r^i)^p\bigr)=r^p$, y la cuenta tiene sentido porque $x_0>0$. $\blacksquare$

∎

*Diagrama: **Tres tablas y su huella.** Para $x=0,\dots,5$: una recta ($\Delta y$ constante), una parábola ($\Delta^2y$ constante) y una exponencial (cociente constante). En cada tabla hay una fila que delata la familia: $\Delta y$ en la recta, $\Delta^2y$ en la parábola, el cociente en la exponencial. (En la recta, $\Delta^2y=0$ también es constante, pero $\Delta y$ ya lo avisó.)* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-2))

El resultado se usa al revés: si una fila queda (casi) constante, se sospecha su familia. Con datos reales nunca es exacta: hay medida, redondeo y, sobre todo, el fenómeno no es una fórmula pura.

**Ejemplo 12.6** (la población de Kenia). Los cocientes de las trece cifras de Kenia, cada cinco años, son 1,21; 1,22; 1,19; 1,19; 1,20; 1,19; 1,16; 1,15; 1,17; 1,16; 1,13 y 1,11. Son casi constantes, y eso sugiere una exponencial; pero **bajan**, de $1{,}21$ a $1{,}11$: el crecimiento por periodo se frena. Las diferencias $\Delta y$ van de $1{,}64$ a más de $5$ millones: tampoco es una recta. La familia exponencial es la mejor de las dos y aun así se desgasta: los datos avisan hasta dónde sirve el modelo.

Las cinco familias del catálogo tienen una huella reconocible:

*Diagrama: **Las cinco familias.** La recta suma lo mismo en cada paso (tarifa, [capítulo 1](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html)); la potencia $Cx^p$ ([capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html)) cambia por factores; la exponencial multiplica por lo mismo ([capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html)); el logaritmo crece cada vez más despacio; y la sinusoide ([capítulo 9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html)) se repite.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-3))

La logarítmica $a\ln x+d$ es la inversa de la exponencial: cada vez que $x$ se multiplica por lo mismo, $y$ **suma** lo mismo. Así crecen los decibeles, $L=10\log_{10}(I/I_0)$: duplicar la intensidad suma unos $3$ dB, y multiplicarla por 10 suma 10 dB. La sinusoide $a\operatorname{sen}(bx+c)+d$ es la de la [proposición del capítulo 9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html), con periodo $2\pi/b$.

> **Laboratorio interactivo: ¿Qué familia es? Carga datos (población, enfriamiento, mareas) y prueba modelos con deslizadores hasta minimizar el error**
>
> Elige un conjunto de datos (población de Kenia, café que se enfría o marea de Boston) y una familia, y mueve los deslizadores de sus parámetros hasta que la curva pase entre los puntos: un contador da la suma de los cuadrados de los residuos. «Afinar solo» lanza una búsqueda automática desde donde estás, y la casilla «ver el mejor error de cada familia» compara las cinco. Prueba una familia equivocada con cada conjunto y mira cuánto cuesta. La exponencial es $Ce^{kx}$, como en el texto (una casilla opcional le añade una constante $d$); la logarítmica es $a\ln(x+1)+d$, el $a\ln x+d$ del texto con $x$ corrido una unidad para que exista en $x=0$.
>
> Mueve los deslizadores hasta que la curva pase entre los puntos: la suma de cuadrados baja. Prueba también otras familias con los mismos datos y compara el error mínimo que logras.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-lab-1

> **Laboratorio interactivo: Diferencias que delatan: carga una tabla y mira las primeras diferencias, las segundas y los cocientes; la que queda constante revela la familia**
>
> Elige una tabla: cuatro con fórmula exacta (recta, parábola, exponencial, potencia con $x$ duplicándose) y dos con datos reales o sintéticos. El laboratorio calcula $\Delta y$, $\Delta^2y$ y $y_{i+1}/y_i$, los dibuja y enmarca en verde la fila que queda constante (con menos del $5\,\%$ de variación; si $\Delta y$ ya es constante, no enmarca $\Delta^2y=0$). En el café, resta una constante $s$ a $y$ hasta que aparezca un cociente constante.
>
> El recuadro verde marca la fila que delata la familia: la que queda constante (si Δy ya es constante, Δ²y vale 0 y no se enmarca). Con el café, resta 20 a la temperatura y mira cómo aparece un cociente constante.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-lab-4

## Linealizar: escalas log-log para potencias y semilog para exponenciales

Una recta es la única curva que el ojo juzga bien: se ve si los puntos caen sobre ella y se lee su pendiente. **Linealizar** (*linearize*) es cambiar las escalas para que una familia se vuelva recta. Ya se hizo en el [capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html): $y=Cb^x$ es una recta en semilog, de pendiente $\log_{10}b$ ([Proposición 8.13](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-semilog)). Una **escala semilog** (*semi-log plot*) pone solo el eje $y$ en logaritmos; una **escala log-log** (*log-log plot*) los dos. Falta la potencia.

**Proposición 12.7** (la potencia es una recta en log-log). Si $y=C\,x^p$ con $C>0$ y $x>0$, entonces $\ln y=\ln C+p\,\ln x$: en los ejes $(\ln x,\ln y)$ es una **recta** de pendiente $p$ y ordenada $\ln C$. Lo mismo vale con $\log_{10}$.

**Demostración · [Proposición 12.7](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#c12-loglog).** Se toma logaritmo de los dos lados y se usa el [Teorema 8.10](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html#c08-log-prop): $\ln(Cx^p)=\ln C+p\ln x$. $\blacksquare$

∎

Un resumen de qué escala endereza qué:

| Ejes | Recta si… | Modelo | Qué se lee |
|---|---|---|---|
| $x$ lineal, $y$ lineal | $y=mx+n$ | recta | $m$ y $n$ |
| $x$ lineal, $y$ log | $\ln y=\ln C+x\ln b$ | exponencial $Cb^x$ | $b$ y $C$ |
| $x$ log, $y$ log | $\ln y=\ln C+p\ln x$ | potencia $Cx^p$ | $p$ y $C$ |
| $x$ log, $y$ lineal | $y=a\ln x+d$ | logarítmica | $a$ y $d$ |

**Ejemplo 12.8** (los planetas y la tercera ley de Kepler). Con la distancia media al Sol $a$ (en **unidades astronómicas**, UA; *astronomical units*, la distancia media de la Tierra al Sol) y el periodo $T$ (en años) de los ocho planetas, la tabla de la NASA va de $(0{,}387;\ 0{,}241)$ para Mercurio a $(30{,}18;\ 163{,}7)$ para Neptuno. En escala lineal es una curva que se aplana contra el eje; en log-log los ocho puntos caen sobre una recta de pendiente $1{,}5$. Entonces $T=a^{1{,}5}$, una **ley de potencia** (*power law*), es decir $T^2=a^3$: la tercera ley de Kepler. Multiplicar $a$ por $10$ multiplica $T$ por $10^{1{,}5}\approx31{,}6$.

*Diagrama: **La ley de potencia de los planetas.** Los ocho planetas en ejes logarítmicos y la recta de pendiente $1{,}5$. El triángulo naranja lee la pendiente: $\times10$ en $a$ da $\times31{,}6$ en $T$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-4))

La [ley de Kleiber](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html), $m^{3/4}$ para el gasto de energía y la masa de los mamíferos, es del mismo tipo: en log-log, una recta de pendiente $3/4$. Y el fenómeno de la población de Kenia, con $N=N_0e^{kt}$, con $k=\ln 2/T$ y $T$ el tiempo de duplicación, es una recta en semilog.

*Diagrama: **Kenia en dos escalas.** A la izquierda, escala lineal: una curva. A la derecha, semilog: los puntos se curvan, por debajo de la recta en los dos extremos y por encima en el medio. De la recta ajustada salen $N_0\approx8{,}25$ millones y $k\approx0{,}0322$ por año, es decir un tiempo de duplicación de $T=\ln2/k\approx21{,}5$ años, que el crecimiento reciente ya no sigue (el ajuste se pasa un $9\,\%$ en 2020).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-5))

Falta una trampa. Muchos fenómenos no tienden a cero sino a un valor de equilibrio, y entonces no son exponenciales: lo es **la distancia al equilibrio**.

**Ejemplo 12.9** (restar el equilibrio). Un café se enfría en un cuarto a 20 °C (datos sintéticos: $20+70\cdot2^{-t/10}$ con una perturbación fija de hasta 0,4 °C). Si se grafica $T$ en semilog, los puntos se curvan, porque $T$ se acerca a $20$ y no a $0$. Si se grafica $D=T-20$, los cocientes de cinco en cinco minutos son 0,71; 0,70; 0,72; 0,69; 0,73; 0,67; 0,75 y 0,70, cerca de $2^{-1/2}\approx0{,}707$, y en semilog $D$ cae sobre una recta: $D=70\cdot2^{-t/10}$ y $T=20+D$. El método exige conocer o estimar el equilibrio (aquí, la temperatura del cuarto).

*Diagrama: **El café en tres vistas.** Temperatura en escala lineal (se acerca a los 20 °C), temperatura en semilog (una curva) y diferencia con el cuarto en semilog (una recta).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-6))

Hay un límite de las escalas logarítmicas ([capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html)): no admiten ceros ni negativos. Datos que cruzan el cero, como una marea, no se linealizan así.

> **Laboratorio interactivo: Escalas que enderezan: cambia los ejes a logarítmicos y mira qué datos se vuelven recta**
>
> Elige datos (planetas, Kenia, café, decibeles, caída libre o una tarifa) y pon cada eje en escala lineal o logarítmica. En los ejes logarítmicos cada línea gruesa multiplica por $10$. La lectura da qué tan recta es la nube de puntos ($R^2\ge0{,}999$) y, si lo es, la familia y el modelo; un $R^2$ alto solo no prueba la familia. En los ejes logarítmicos, la línea más marcada está en el valor $1$, no es un cero. Con el café, el deslizador $s$ resta una constante a $y$: ajústalo a $20$.
>
> Cambia las escalas de los ejes y mira qué conjunto se vuelve recta en cuál. Con el café, resta una constante a la temperatura hasta que el semilog quede recto.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-lab-2

### Práctica (en la terminal): Con NumPy: el exponente de una ley de potencia

Vas a pasar a logaritmos las distancias y los periodos de los planetas y a ajustar una recta con `np.polyfit`: su pendiente es el exponente. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno e instala lo que falta.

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

1. Guarda este programa como `potencia.py` dentro de `funciones`.

```
"""Estima el exponente de una ley de potencia con datos de los planetas.

Uso: python potencia.py   (guarda potencia.png)
"""
import matplotlib
matplotlib.use("Agg")  # guarda un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np

# NASA, Planetary Fact Sheet (valores relativos a la Tierra)
a = np.array([0.387, 0.723, 1.0, 1.52, 5.20, 9.57, 19.17, 30.18])    # distancia media al Sol (UA)
T = np.array([0.241, 0.615, 1.0, 1.88, 11.9, 29.4, 83.7, 163.7])     # periodo (años)

p, log_c = np.polyfit(np.log(a), np.log(T), 1)   # recta ln T = ln C + p ln a
C = np.exp(log_c)
print(f"exponente p = {p:.4f}   constante C = {C:.4f}")
print(f"T de una órbita a 4 UA: {C * 4**p:.3f} años")

# comparación: una recta ajustada directamente a T frente a a
m, n = np.polyfit(a, T, 1)
print(f"recta T = {m:.3f}*a {n:+.3f}: en a = 0,387 predice {m*0.387 + n:.2f} años (el dato es 0,241)")

fig, (izq, der) = plt.subplots(1, 2, figsize=(10, 4))
izq.plot(a, T, "o")
izq.set_title("escala lineal")
der.loglog(a, T, "o")
der.loglog(a, C * a**p, "-")
der.set_title("escala log-log")
for eje in (izq, der):
    eje.set_xlabel("distancia a (UA)")
    eje.set_ylabel("periodo T (años)")
    eje.grid(True)
fig.tight_layout()
fig.savefig("potencia.png", dpi=120)
print("listo: potencia.png")
```

2. Córrelo y abre `potencia.png`:

```
# Windows
python potencia.py

# macOS y Linux
python3 potencia.py
```

En esta máquina, la salida fue:

```
exponente p = 1.4976   constante C = 1.0011
T de una órbita a 4 UA: 7.982 años
recta T = 5.339*a -8.658: en a = 0,387 predice -6.59 años (el dato es 0,241)
listo: potencia.png
```

**Qué observar:** la pendiente en log-log, $1{,}4976$, es el exponente: casi $3/2$, y $C\approx1$ (en estas unidades, $T=a^{3/2}$). A 4 UA el modelo da $7{,}98$ años, y $4^{3/2}=8$. En cambio, la recta ajustada a los datos sin transformar predice un periodo **negativo** para Mercurio: ninguna escala lineal sirve para datos que cubren tantos órdenes de magnitud.

## Ajustar a ojo y medir el error

Con la familia elegida quedan los parámetros. Se pueden mover a ojo hasta que la curva «pase entre los puntos», y eso funciona; pero a ojo no se puede decir cuál de dos curvas parecidas es mejor. Hace falta un número.

**Definición 12.10** (residuo y suma de cuadrados). Para los datos $(x_i,y_i)$, $i=1,\dots,n$, y un modelo $f$, el **residuo** (*residual*) en el punto $i$ es $r_i=y_i-f(x_i)$: positivo si el dato queda arriba de la curva, negativo si abajo. La **suma de cuadrados de los residuos** (*sum of squared residuals*) es $S=\sum_{i=1}^{n}r_i^2$. Se mide en el cuadrado de la unidad de $y$.

Se **elevan al cuadrado** por dos razones: así no se cancelan los residuos positivos con los negativos (una curva que cruza los puntos con errores de $+5$ y $-5$ no es perfecta), y los errores grandes pesan más que los pequeños. $S=0$ solo si la curva pasa exactamente por todos los puntos; cuanto menor es $S$, más cerca están los datos del modelo. En la figura, cada segmento naranja es un residuo.

*Diagrama: **Dos modelos, los mismos datos.** A la izquierda, la recta $3+0{,}75\,t$ para Kenia: los segmentos son largos y $S\approx87{,}9$ millones². A la derecha, la exponencial $8{,}25\,e^{0{,}0322\,t}$: más corta, con $S\approx29{,}3$ millones².* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-7))

**Ejemplo 12.11** (comparar dos rectas). Para los puntos $(0;\,1)$, $(1;\,3)$ y $(2;\,4)$, la recta $y=1+1{,}5x$ vale $1;\ 2{,}5;\ 4$, con residuos $0;\ 0{,}5;\ 0$ y $S=0{,}25$. La recta $y=1+x$ vale $1;\ 2;\ 3$, con residuos $0;\ 1;\ 1$ y $S=2$. La primera es mejor, con una sola cuenta y sin dibujar nada.

Tres precauciones. Primera: $S$ **solo compara modelos para los mismos datos y la misma unidad**; no se puede decir que $S=0{,}08$ m² es mejor que $S=27$ millones². Segunda: dentro de una misma familia, más parámetros siempre ayudan, o al menos no empeoran el error: un polinomio de grado $n-1$ pasa exactamente por $n$ puntos ($S=0$, [capítulo 6](https://aaramirez.github.io/mate-funciones/06-polinomios.html)), y sin embargo es un mal modelo, porque ajusta el ruido y se dispara fuera de los datos. Tercera: un modelo ajustado en un tramo se **extrapola** (*extrapolate*) con cuidado. El ajuste exponencial sobre los 13 puntos de Kenia se pasa en los extremos ($+7\,\%$ en 1960, $+9\,\%$ en 2020) y el crecimiento se frena: proyectarlo a 2050 sobrestimaría la población.

> **Laboratorio interactivo: El error a la vista: ajusta una curva a ojo y mira cada residuo como un segmento vertical y su suma de cuadrados en un contador**
>
> Arrastra los dos puntos naranjas por los que pasa la curva (recta, exponencial o potencia) sobre los datos que elijas. Cada residuo es un segmento morado y el contador suma sus cuadrados; registra tu menor valor. «Mejor y para estos dos x» lanza una búsqueda automática de los dos valores de $y$ que minimizan $S$. Prueba la misma curva sobre datos de otra familia.
>
> Arrastra los dos puntos naranjas, o usa los deslizadores. Cada segmento morado es un residuo; el contador suma sus cuadrados. Cambia la familia de la curva con los mismos datos y compara.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-lab-5

## Modelos periódicos: temperaturas y mareas

Cuando los datos suben y bajan repitiéndose, las otras cuatro familias no sirven y se pasa a la sinusoide $a\operatorname{sen}(bx+c)+d$ del [capítulo 9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html): $|a|$ es la **amplitud** (*amplitude*), $d$ la **línea media** (*midline*), $2\pi/b$ el periodo y el corrimiento horizontal es $-c/b$ ([Proposición 9.15](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html#c09-sinusoide)). Se estiman en orden: primero $d$ y $a$ con el máximo y el mínimo, luego $b$ con el periodo, y al final $c$ con el instante de un máximo.

La **NOAA** (*National Oceanic and Atmospheric Administration*, Administración Nacional Oceánica y Atmosférica), la agencia oceánica de Estados Unidos, publica predicciones de marea para cientos de estaciones. Las alturas horarias de la de Boston el 15 de junio de 2024, en metros sobre el nivel de referencia, oscilan entre $0{,}535$ y $2{,}738$, con máximos hacia las 6 h ($2{,}598$) y las 18 h ($2{,}738$).

**Ejemplo 12.12** (la marea de Boston). La línea media es $d\approx(2{,}738+0{,}535)/2\approx1{,}64$ m y la amplitud $a\approx1{,}10$ m. Los máximos se repiten cada $12{,}42$ horas (medio día lunar: la Luna tarda $24{,}84$ h en volver al mismo punto del cielo y la marea sube dos veces en ese lapso), así que $b=2\pi/12{,}42\approx0{,}506$. Con un máximo hacia $t=5{,}8$ h, $0{,}506\cdot5{,}8+c=\pi/2$ da $c\approx-1{,}36$. Los dos máximos del día difieren, y una sinusoide no alcanza los dos: bajar la amplitud de $1{,}10$ a $1{,}04$ reduce $S$ de $0{,}128$ a $0{,}083$ m², y un retoque de $c$ y $d$ lo baja más. Así, ajustando a ojo, $h(t)=1{,}04\operatorname{sen}(0{,}506\,t-1{,}38)+1{,}63$ deja $S\approx0{,}078$ m² en 24 datos: un error típico de unos $0{,}06$ m por dato.

*Diagrama: **Una sinusoide sobre la marea.** Las 24 alturas horarias, la línea media $d=1{,}63$ (rayas), la amplitud $a=1{,}04$ (naranja) y el periodo de unas $12{,}4$ h entre dos máximos (verde).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-8))

El modelo es muy bueno pero no perfecto: la marea real combina otras ondas (la del Sol, la de la órbita elíptica de la Luna) con otros periodos, y por eso los dos máximos del día no tienen la misma altura ($2{,}60$ y $2{,}74$). Cada onda extra es otra sinusoide, y la suma de sinusoides es la idea de las series de Fourier, de [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html). Lo mismo con una temperatura: el ejemplo del [capítulo 9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html) modela un día de verano con $22+6\operatorname{sen}\bigl(\tfrac{\pi t}{12}-\tfrac{3\pi}4\bigr)$; en el año completo la misma forma, con periodo $365$ días, describe las estaciones, y la suma de ambas, el día y el año.

Una advertencia que se repite: ajustar una sinusoide **supone** que hay un periodo. Con un solo ciclo de datos es imposible distinguir una oscilación de una subida seguida de una bajada. Y como en las otras familias, el modelo vale dentro del rango en que se probó.

## El ajuste por mínimos cuadrados está en Álgebra lineal avanzada, y la regresión, en Modelos lineales

Hasta aquí los parámetros se movieron a ojo o con una búsqueda automática (los laboratorios) o con `np.polyfit` (la práctica), sin decir cómo. Esa búsqueda tiene nombre: **mínimos cuadrados** (*least squares*), que consiste en encontrar los parámetros que hacen mínimo $S$. Para una recta o una potencia (linealizada) la respuesta sale de un sistema de ecuaciones y se demuestra con álgebra lineal: ese es el tema de [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html). Y las preguntas de **cuánto confiar** en los parámetros (intervalos, el coeficiente $R^2$ que muestra el laboratorio de escalas, qué pasa con el ruido) son de la regresión, en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html). Aquí basta saber que existe, que $S$ es lo que minimiza y que las escalas log-log y semilog sirven para llevar un modelo no lineal a una recta antes de ajustar.

*Diagrama: **¿Qué familia es?** Cinco preguntas en orden: ¿se repite?, ¿$\Delta y$ constante?, ¿cocientes constantes?, ¿recta en log-log?, ¿recta contra $\ln x$? La primera que responde «sí» da la familia; si ninguna, se necesitan más datos o un modelo más rico.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/12-modelar-con-funciones.html#12-diagrama-9))

> **En la práctica.** Tres decisiones reales de modelado salen de este capítulo. Un servicio que mide el tráfico de una red y ve una recta en semilog planifica capacidad por duplicaciones, no por sumas. Un laboratorio que ve una recta en log-log entre dosis y respuesta lee el exponente como medida de sensibilidad. Y un analista que no mira el error ni el tramo de validez puede extrapolar una exponencial hasta una población mayor que la del planeta.

## Ejercicios

**Ejercicio 12.1** ★☆☆. La fórmula $v^2=v_0^2+2ad$ relaciona velocidad final $v$, velocidad inicial $v_0$ (en m/s), aceleración $a$ (m/s²) y distancia $d$ (m). ¿Es consistente en unidades?

**Pista.** Calcula la unidad de cada término: $v^2$, $v_0^2$ y $a\,d$.

**Solución.** $v^2$ y $v_0^2$ miden $\text{m}^2/\text{s}^2$, y $2ad$ mide $(\text{m/s}^2)\cdot\text{m}=\text{m}^2/\text{s}^2$. Los tres términos coinciden: es consistente.

**Ejercicio 12.2** ★☆☆. Para cada tabla con $x=0,1,2,3$ di qué familia sugiere y por qué: (a) $y=4,7,10,13$; (b) $y=5,10,20,40$; (c) $y=3,12,27,48$ (con $x=1,2,3,4$).

**Pista.** Calcula $\Delta y$, $\Delta^2y$ y los cocientes, y mira cuál queda constante. En (c) recuerda que $3=3\cdot1^2$.

**Solución.** (a) $\Delta y=3$ constante: recta $y=4+3x$. (b) Cocientes $2$: exponencial $5\cdot2^x$. (c) $\Delta y=9,15,21$, $\Delta^2y=6$ constante: parábola; de hecho $y=3x^2$ (una potencia con $p=2$).

**Ejercicio 12.3** ★☆☆. En un gráfico semilog, una recta pasa por $(0;\,50)$ y $(6;\,400)$. Halla el modelo $y=C\,b^x$ y el tiempo de duplicación.

**Pista.** En 6 pasos $y$ se multiplica por $400/50=8=2^3$.

**Solución.** $C=50$ y $b^6=8$, así que $b=8^{1/6}=\sqrt2\approx1{,}414$. Hay 3 duplicaciones en 6 pasos: el tiempo de duplicación es $2$ pasos. El modelo es $y=50\cdot2^{x/2}$.

**Ejercicio 12.4** ★★☆. En un gráfico log-log, una recta pasa por $(2;\,12)$ y $(8;\,96)$. Halla $y=C\,x^p$ y predice $y$ en $x=32$.

**Pista.** $p$ es la pendiente en logaritmos: $\ln(96/12)/\ln(8/2)$.

**Solución.** $p=\ln8/\ln4=3/2$, y $C=12/2^{3/2}=12/(2\sqrt2)=3\sqrt2\approx4{,}24$. En $x=32$: $y=4{,}24\cdot32^{3/2}=4{,}24\cdot181{,}0\approx768$ (exacto: $3\sqrt2\cdot32\sqrt{32}=768$).

**Ejercicio 12.5** ★★☆. Un café sale a 80 °C en un cuarto a 25 °C y la diferencia con el cuarto se reduce a la mitad cada $8$ minutos. Escribe $T(t)$ y calcula cuándo llega a 40 °C.

**Pista.** La diferencia inicial es $55$. Resuelve $55\cdot2^{-t/8}=15$ con logaritmos ([capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html)).

**Solución.** $T(t)=25+55\cdot2^{-t/8}$. Con $T=40$: $2^{t/8}=55/15=11/3$, $t=8\log_2(11/3)=8\ln(11/3)/\ln2\approx15{,}0$ minutos.

**Ejercicio 12.6** ★★☆. Calcula la suma de cuadrados de $y=2x+1$ para los datos $(0;\,1)$, $(1;\,4)$, $(2;\,4)$, $(3;\,8)$ y compárala con la de $y=2{,}5x+0{,}5$.

**Pista.** Haz una tabla con el dato, el valor del modelo, el residuo y su cuadrado.

**Solución.** Para $2x+1$: valores $1,3,5,7$, residuos $0,1,-1,1$, $S=3$. Para $2{,}5x+0{,}5$: valores $0{,}5;\ 3;\ 5{,}5;\ 8$, residuos $0{,}5;\ 1;\ -1{,}5;\ 0$, $S=0{,}25+1+2{,}25+0=3{,}5$. La primera, con $S=3$, es un poco mejor.

**Ejercicio 12.7** ★★☆. Una marea oscila entre $0{,}6$ m y $3{,}2$ m con periodo $12{,}4$ h y un máximo en $t=2$ h. Escribe $h(t)=a\operatorname{sen}(bt+c)+d$ y revisa que el máximo caiga donde debe.

**Pista.** $d$ es el punto medio, $a$ la mitad de la diferencia, $b=2\pi/12{,}4$. Para $c$, el seno vale $1$ cuando su argumento es $\pi/2$.

**Solución.** $d=1{,}9$ m, $a=1{,}3$ m, $b=2\pi/12{,}4\approx0{,}507$. Con $b\cdot2+c=\pi/2$: $c=1{,}571-1{,}013\approx0{,}557$. Entonces $h(t)=1{,}3\operatorname{sen}(0{,}507\,t+0{,}557)+1{,}9$, y $h(2)=1{,}3\cdot1+1{,}9=3{,}2$.

**Ejercicio 12.8** ★★★. Halla la parábola que pasa exactamente por $(0;\,1)$, $(1;\,3)$ y $(2;\,4)$, y calcula su valor en $x=10$. ¿Por qué $S=0$ no la hace un buen modelo si estos tres datos son, por ejemplo, el costo de un servicio?

**Pista.** Plantea $y=1+ax+bx^2$ y resuelve con los dos puntos restantes.

**Solución.** $a+b=2$ y $2a+4b=3$ dan $b=-1/2$ y $a=5/2$: $y=1+2{,}5x-0{,}5x^2$, con $S=0$. En $x=10$ vale $1+25-50=-24$: un costo negativo, absurdo. Con tantos parámetros como datos el ajuste es perfecto sin explicar nada: se ajusta el ruido, y fuera de los datos el modelo no sirve.

## Con la IA

### Prompt para la IA: Elegir la familia

```
Voy a pegarte una tabla de datos (puede ser una que invente). No me digas la familia: pídeme que calcule diferencias, segundas diferencias y cocientes, y que decida si grafico en semilog o log-log. Después dime si mi elección fue razonable y qué sospecha tendrías de un modelo que ajusta «demasiado bien».
```

### Prompt para la IA: Revisar mis unidades

```
Te pasaré una fórmula de un fenómeno físico con sus variables y parámetros. Revisa si las unidades de los dos lados coinciden y si el argumento de las funciones seno, exponencial o logaritmo es un número puro. Si falla, no me des la fórmula correcta: dime qué término tiene la unidad equivocada.
```

## La idea clave

Elegir bien la escala convierte una curva en una recta, y la recta delata la familia del modelo. La recta suma lo mismo en cada paso, la exponencial multiplica por lo mismo y la potencia cambia por factores; en las escalas semilog y log-log estas dos últimas son rectas. Con la familia elegida, los parámetros se ajustan midiendo el error con la suma de cuadrados de los residuos, y un modelo vale solo dentro del tramo en que se probó.

## Pruébate

### Pruébate

- **¿Qué unidad debe tener $k$ en $e^{kt}$ si $t$ está en segundos?**
  Respuesta: $1/\text{s}$, para que $kt$ sea un número puro.
- **Una fila de cocientes $y_{i+1}/y_i$ es casi constante. ¿Qué familia sugiere?**
  Respuesta: Una exponencial $C\,b^x$, con $b^h$ igual al cociente.
- **Los puntos caen sobre una recta en log-log, con pendiente $2$. ¿Qué modelo es?**
  Respuesta: Una potencia $y=C\,x^2$.
- **¿Por qué los residuos se elevan al cuadrado?**
  Respuesta: Para que no se cancelen los positivos con los negativos y para que los errores grandes pesen más.
- **En un café, $T$ se curva en semilog pero $T-20$ no. ¿Qué significa el $20$?**
  Respuesta: La temperatura de equilibrio del cuarto: la diferencia con el equilibrio es la que decae de forma exponencial.
- **¿Por qué un polinomio de grado $n-1$ que pasa por $n$ puntos no es un buen modelo?**
  Respuesta: Porque ajusta el ruido ($S=0$) y se dispara fuera de los datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué mide el coeficiente de determinación $R^2$ y por qué un $R^2$ alto no prueba que la familia sea la correcta?
   Pista: busca «Anscombe's quartet» y «R squared misleading».
2. ¿Por qué se minimiza la suma de cuadrados y no la de valores absolutos?
   Pista: busca «least squares versus least absolute deviations».
3. ¿Cómo se elige entre dos familias con distinto número de parámetros?
   Pista: busca «AIC BIC model selection» y «cross-validation».
4. ¿Cómo se linealiza el modelo $y=ax/(b+x)$, el de Michaelis-Menten de la cinética enzimática?
   Pista: busca «Lineweaver-Burk plot».
5. ¿Qué tienen en común las leyes de potencia de las ciudades, los terremotos y las palabras?
   Pista: busca «Zipf's law» y «Gutenberg-Richter law».

## Para saber más

### Para saber más

- [Población total de Kenia, Banco Mundial](https://data.worldbank.org/indicator/SP.POP.TOTL?locations=KE) · la serie SP.POP.TOTL del capítulo, con gráfico y descarga
- [Estación de marea de Boston, NOAA](https://tidesandcurrents.noaa.gov/stationhome.html?id=8443970) · mareas y sus predicciones, en inglés
- [Planetary Fact Sheet, NASA](https://nssdc.gsfc.nasa.gov/planetary/factsheet/planet_table_ratio.html) · distancias y periodos de los planetas, en inglés
- [numpy.polyfit](https://numpy.org/doc/stable/reference/generated/numpy.polyfit.html) · la función de la práctica, en inglés
- [Dimensional analysis](https://en.wikipedia.org/wiki/Dimensional_analysis) · unidades, homogeneidad y el péndulo, en inglés
- [Kleiber's law](https://en.wikipedia.org/wiki/Kleiber%27s_law) · la ley de potencia del metabolismo, en inglés
