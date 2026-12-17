# Funciones

> Las funciones reales y sus gráficas: dominio y rango, transformaciones, composición e inversa, polinomios, funciones racionales, exponencial y logaritmo, trigonométricas y sus inversas, ecuaciones resueltas con gráficas y modelos a partir de datos.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-funciones/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El lenguaje de las gráficas

Leer una gráfica, deducir su fórmula y obtener gráficas nuevas a partir de las conocidas.

### 01. El plano cartesiano y la gráfica de una función

Pares ordenados, curvas y la prueba de la recta vertical: cuándo una curva es la gráfica de una función.

- El plano cartesiano y los pares ordenados
- La gráfica como conjunto de puntos (x, f(x))
- Curvas que son gráficas y curvas que no: la prueba de la recta vertical
- Estudio descriptivo: ceros, signo, crecimiento, extremos y simetrías a simple vista
- Ecuaciones y curvas: la gráfica de una ecuación en x e y
- La recta, la parábola y el círculo como primeros ejemplos (las cónicas están en Geometría)

**Laboratorios**

- La recta vertical: barre una recta sobre distintas curvas y mira cuándo corta más de una vez
- Lee la gráfica: arrastra un punto sobre la curva y mira cómo se llena la tabla de valores
- Juego de coordenadas: el laboratorio dicta un par y tú lo marcas; luego marca un punto y tú dices el par, con un marcador de aciertos
- Estudio a simple vista: sobre una gráfica, marca ceros, intervalos de signo y de crecimiento y extremos, y compara con la respuesta
- Ecuación y curva: escribe x² + y² = 4 o y² = x y mira qué puntos de una malla fina la cumplen

**Prácticas**

- En GeoGebra, escribe `f(x) = x^3 - 3x` y usa `Raíz`, `Extremo` y `Punto` para leer la gráfica. Qué observar: ceros, extremos y simetría impar aparecen antes de calcular nada.

**La idea clave:** Una función se ve completa en su gráfica: la tabla y la fórmula son otras vistas del mismo objeto.

### 02. Fórmulas, dominio y rango

Funciones definidas por fórmulas, el dominio natural, el rango, las funciones a trozos y despejar fórmulas inversas.

- Funciones definidas por una fórmula
- El dominio natural: denominadores, raíces y logaritmos
- El rango y cómo encontrarlo
- Funciones a trozos
- Manipular fórmulas y despejar: la fórmula inversa
- Calcular con calculadora y con computadora sin perder la exactitud

**Laboratorios**

- Dominio en sombra: escribe una fórmula y mira qué parte del eje x queda prohibida y por qué
- Constructor de funciones a trozos: arma una tarifa por tramos y mira su gráfica
- El rango con una recta horizontal: barre y = k y mira para qué valores de k corta la gráfica; esos k forman el rango
- Despeja paso a paso: escribe y = (2x + 1)/(x − 3) y mira cada paso para despejar x, con el valor que se pierde
- Exacto frente a decimal: calcula (√2)² − 2 y (1/3)·3 en aritmética decimal y en exacta y mira dónde aparece el error

**Prácticas**

- Con `sympy.calculus.util.function_range` y `continuous_domain` calcula dominio y rango de funciones con raíces y cocientes. Qué observar: el resultado coincide con lo que se lee en la gráfica.

**La idea clave:** El dominio lo deciden las operaciones de la fórmula; el rango lo decide la gráfica.

### 03. Trasladar, estirar y reflejar gráficas

Cómo cambian las gráficas al sumar, multiplicar o tomar valor absoluto, y la familia a·f(b(x − c)) + d.

- Traslaciones verticales y horizontales
- Dilataciones y contracciones
- Reflexiones en los ejes
- Funciones pares e impares
- |f(x)| y f(|x|)
- La familia a·f(b(x − c)) + d
- Suma, producto e inversa numérica 1/f de funciones conocidas

**Laboratorios**

- Los cuatro deslizadores: mueve a, b, c y d sobre cualquier función del catálogo y mira la gráfica transformarse
- Adivina la fórmula: aparece una gráfica transformada y tú ajustas los parámetros hasta calzarla
- ¿Par, impar o ninguna? Refleja la gráfica en el eje y y en el origen y mira cuál de las dos copias coincide con la original
- |f(x)| frente a f(|x|): elige f y mira las dos gráficas lado a lado: una dobla hacia arriba lo de abajo, la otra copia la derecha en la izquierda
- El orden importa: aplica primero el corrimiento y luego la dilatación, y al revés; predice cuál gráfica sale antes de verla
- Sumar gráficas punto a punto: suma x y sen x y mira apilarse cada altura; luego 1/f con sus ceros convertidos en asíntotas

**Prácticas**

- En GeoGebra, crea deslizadores `a`, `b`, `c`, `d` y la función `a*f(b*(x - c)) + d`. Qué observar: los cambios dentro del argumento actúan en sentido contrario al que se espera.

**La idea clave:** Lo que se hace fuera de f mueve la gráfica en vertical; lo que se hace dentro, en horizontal y al revés.

### 04. Composición y función inversa

Encadenar funciones, descomponer una función complicada en básicas e invertir una función monótona.

- Componer: la salida de una es la entrada de otra
- Dominio de una composición
- Descomponer: ver a sen(bx + c), e^(−x²) o |f(x)| como composiciones
- Funciones monótonas
- La inversa de una función real: inyectividad en un intervalo
- La gráfica de la inversa es la reflexión en y = x
- La inversa como conjunto de pares está en Lógica y conjuntos

**Laboratorios**

- La cadena de máquinas: conecta dos o tres funciones y sigue un punto por la cadena hasta la gráfica final
- El espejo y = x: dibuja una función, restríngela hasta que sea inyectiva y mira aparecer su inversa
- El dominio de una composición: encadena √ y log en los dos órdenes y mira qué parte del eje x sobrevive a cada etapa
- Descompón la fórmula: aparece e^(−x²) o sen(3x + 1) y arrastra las piezas en orden hasta reconstruirla
- ¿Monótona? Arrastra dos puntos x₁ < x₂ sobre la gráfica y mira si f(x₁) < f(x₂) se sostiene en todo el intervalo

**Prácticas**

- Con SymPy, compón funciones con `f.subs(x, g)` y despeja la inversa con `solve(Eq(y, f), x)`. Qué observar: cuando la función no es inyectiva, `solve` devuelve varias ramas.

**La idea clave:** Una función estrictamente monótona tiene inversa, y su gráfica es el reflejo en la recta y = x.

## Parte 2 · Las funciones algebraicas

Potencias, raíces, polinomios y cocientes de polinomios: lo que se construye con las cuatro operaciones.

### 05. Potencias, raíces, valor absoluto y parte entera

Las funciones básicas del catálogo: identidad, cuadrado, potencias, raíces n-ésimas, valor absoluto y parte entera.

- Identidad, cuadrado y cubo
- Potencias de exponente entero: pares, impares y negativas
- Raíz cuadrada y raíz n-ésima como inversas
- Potencias de exponente racional
- Valor absoluto como función
- Parte entera y parte fraccionaria: funciones con saltos

**Laboratorios**

- La familia xⁿ: mueve n entre −3 y 5 (también fraccionario) y mira cómo cambian forma, dominio y simetría
- Cerca de 0 y lejos: compara x, x² y x³ en [0, 1] y en [1, 10] y mira cómo se invierte cuál queda arriba
- Raíces n-ésimas: mueve n y mira √x, ∛x y ⁴√x aplanarse hacia 1, con dominio distinto para n par e impar
- Exponente racional: escribe x^(p/q) y mira cómo q decide si la función existe para x negativo
- Quiebres del valor absoluto: suma |x − 1| + |x + 2| y mira el quiebre en cada punto donde un término cambia de signo
- Escalera y diente de sierra: arrastra x y mira ⌊x⌋ saltar en cada entero mientras la parte fraccionaria dibuja un diente de sierra

**La idea clave:** El exponente decide la forma: par o impar, positivo o negativo, entero o fraccionario.

### 06. Funciones polinómicas

Grado, raíces, factorización, el teorema del resto y el comportamiento lejos del origen.

- Grado y coeficientes
- Raíces y factores: el teorema del factor y del resto
- División de polinomios y la regla de Ruffini
- Raíces racionales y raíces complejas conjugadas
- Multiplicidad: la gráfica cruza o rebota
- Comportamiento en los extremos y la tabla de signos
- Los polinomios como anillo están en Álgebra abstracta

**Laboratorios**

- Arma el polinomio: arrastra sus raíces sobre el eje y su multiplicidad, y mira la gráfica cruzar o rebotar
- Ruffini paso a paso: divide por x − a y mira que el resto es el valor del polinomio en a
- Coeficiente a coeficiente: mueve a, b, c y d en ax³ + bx² + cx + d y mira qué rasgo de la gráfica controla cada uno
- Raíces que se vuelven complejas: baja una parábola hasta que deja de tocar el eje y mira aparecer el par a ± bi en el plano complejo
- Los extremos mandan: aleja la ventana y mira un polinomio de grado 4 parecerse cada vez más a su término principal
- Tabla de signos: marca las raíces en la recta, predice el signo en cada intervalo y comprueba con la gráfica

**Prácticas**

- Con NumPy, usa `np.roots` y `np.polyval`, y con SymPy, `factor` y `div`. Qué observar: las raíces complejas de un polinomio con coeficientes reales aparecen en pares conjugados.

**La idea clave:** Conocer las raíces y su multiplicidad basta para dibujar un polinomio.

### 07. Funciones racionales

Cocientes de polinomios: ceros, polos, asíntotas verticales, horizontales y oblicuas, vistas sin límites formales.

- Cocientes de polinomios y su dominio
- Ceros y polos
- Asíntotas verticales: cerca de un polo
- Asíntotas horizontales y oblicuas: lejos del origen, con la división de polinomios
- Huecos: cuando numerador y denominador comparten un factor
- La hipérbola 1/x como modelo
- La definición de límite y la descomposición en fracciones simples para integrar están en Cálculo en una variable

**Laboratorios**

- Polos y ceros: arrastra raíces del numerador y del denominador y mira aparecer asíntotas y huecos
- Cerca de un polo: acércate a x = a por la izquierda y por la derecha y mira la tabla de valores dispararse con signos opuestos o iguales
- Asíntota oblicua: divide numerador entre denominador y mira la recta cociente y el resto que se apaga lejos del origen
- El hueco escondido: simplifica (x² − 1)/(x − 1) y haz zoom en x = 1 hasta ver el punto que falta
- La hipérbola trasladada: mueve a, h y k en a/(x − h) + k y mira las asíntotas seguir al centro

**Prácticas**

- Con SymPy, calcula la asíntota oblicua con `div(p, q)` y compárala con la gráfica en Matplotlib. Qué observar: lejos del origen, la gráfica y el cociente de la división se confunden.

**La idea clave:** Una función racional se lee en sus ceros, sus polos y el cociente de la división de polinomios.

## Parte 3 · Las funciones trascendentes

Las que no salen de las cuatro operaciones: crecimiento exponencial, escalas logarítmicas y fenómenos periódicos.

### 08. Exponencial y logaritmo

La función exponencial de cualquier base, el logaritmo como su inversa, el número e y las escalas logarítmicas.

- De potencias racionales a exponentes reales (con el supremo de Sistemas numéricos)
- La exponencial: crecimiento y decaimiento
- El logaritmo como inversa y sus propiedades
- Logaritmo natural y decimal; cambio de base
- El número e en una primera mirada (su definición como límite está en Cálculo en una variable)
- Escalas logarítmicas y semilogarítmicas
- Modelos: poblaciones, radiactividad, decibeles y pH (el interés compuesto está en Matemática financiera)

**Laboratorios**

- La base de la exponencial: mueve la base entre 0 y 5 y mira crecer, aplanarse o decaer la curva y su inversa reflejada
- Semilog: un mismo conjunto de datos en escala lineal y en escala semilogarítmica, donde lo exponencial se vuelve recta
- De 2^(p/q) a 2^x: elige un x irracional y mira los exponentes racionales cada vez más cercanos encerrar el valor
- La regla de cálculo: dos reglas en escala logarítmica; alinéalas y multiplica sumando longitudes
- Cambio de base: mira log₂ x, ln x y log₁₀ x en la misma ventana y estira una hasta calzar con otra
- Vida media con dados: simula 1000 átomos con semilla, cada uno con probabilidad de decaer por paso, repite y compara el conteo con N₀·(1/2)^(t/T)

**Prácticas**

- Con Matplotlib, grafica 2ˣ, eˣ y 10ˣ con `plt.semilogy`. Qué observar: en escala semilogarítmica las tres son rectas, con pendiente log de la base.

**La idea clave:** El logaritmo convierte productos en sumas y curvas exponenciales en rectas.

### 09. Funciones trigonométricas

Del círculo unitario a las funciones seno, coseno y tangente, sus identidades y las sinusoides.

- Radianes: medir ángulos con longitudes de arco
- El círculo trigonométrico: seno y coseno como coordenadas
- Ángulos notables
- Tangente, cotangente, secante y cosecante
- Identidades: pitagórica, suma de ángulos, ángulo doble
- Periodicidad y la sinusoide a·sen(bx + c) + d: amplitud, frecuencia y fase
- Las series de Fourier están en Ecuaciones en derivadas parciales

**Laboratorios**

- El círculo que se desenrolla: un punto gira en el círculo unitario y su altura dibuja la gráfica del seno
- Sinusoides: mueve amplitud, frecuencia y fase y suma dos ondas para ver batidos
- Radianes con un hilo: enrolla un hilo de largo r sobre el círculo y mira cuántos caben en una vuelta
- Ángulos notables: ubica 30°, 45°, 60° y sus múltiplos en el círculo y lee su seno y coseno; el laboratorio lleva la cuenta de aciertos
- La tangente como sombra: gira el ángulo y mira la tangente como el segmento sobre la recta x = 1, que se dispara cerca de π/2
- Suma de ángulos con triángulos: arrastra α y β y mira cómo los triángulos rotados arman sen(α + β) = sen α cos β + cos α sen β

**Prácticas**

- Con SymPy, `expand_trig` y `trigsimp` verifican identidades; con NumPy, grafica la suma de sen(x) y sen(1,1x). Qué observar: la suma de dos frecuencias cercanas forma un batido con una envolvente lenta.

**La idea clave:** Seno y coseno son las coordenadas de un punto que gira: toda la trigonometría sale del círculo unitario.

### 10. Funciones trigonométricas inversas y ecuaciones trigonométricas

Restringir para invertir: arcoseno, arcocoseno y arcotangente, y la solución general de una ecuación trigonométrica.

- Por qué el seno no tiene inversa y cómo se restringe
- Arcoseno, arcocoseno y arcotangente: dominios y gráficas
- Composiciones: sen(arcsen x) frente a arcsen(sen x)
- Ecuaciones trigonométricas y su solución general
- atan2: el ángulo de un punto en el plano

**Laboratorios**

- Restringe e invierte: elige el intervalo donde el seno es inyectivo y mira su inversa reflejada
- Soluciones periódicas: traza y = k sobre la sinusoide y mira todas las soluciones repetidas cada periodo
- Arcotangente y la pendiente: gira una recta por el origen y mira su ángulo, siempre entre −π/2 y π/2
- arcsen(sen x) no es x: arrastra x por toda la recta y mira la gráfica en zigzag que devuelve la composición
- atan2 frente a arctan(y/x): arrastra un punto por los cuatro cuadrantes y compara los dos ángulos; arctan se equivoca en dos cuadrantes

**La idea clave:** Para invertir una función periódica hay que quedarse con un tramo donde sea inyectiva.

## Parte 4 · Resolver y modelar con funciones

Usar el catálogo para resolver ecuaciones a la vista y para describir datos reales.

### 11. Ecuaciones e inecuaciones resueltas con gráficas

Una ecuación es la intersección de dos gráficas; una inecuación, la región donde una está por encima de la otra.

- La noción de ecuación en el cuadro funcional
- f(x) = g(x) como intersección de gráficas
- f(x) > g(x) como región
- Ecuaciones sin fórmula de solución: x = cos x
- Acorralar una raíz por bisección (los métodos numéricos están en Análisis numérico)
- Sistemas no lineales en el plano

**Laboratorios**

- Intersecciones: arrastra los parámetros de dos curvas y mira aparecer y desaparecer soluciones
- Bisección a mano: parte el intervalo y elige la mitad donde cambia el signo hasta acorralar la raíz
- La región f > g: arrastra dos curvas y mira sombrearse los intervalos donde una queda encima de la otra
- Ecuaciones sin fórmula: escribe x = cos x o eˣ = 3x y haz zoom en la intersección hasta fijar tres decimales
- ¿Cuántas soluciones? Mueve un círculo y una parábola, predice cuántos puntos de corte tiene el sistema y compruébalo

**Prácticas**

- Con `scipy.optimize.brentq` resuelve x = cos x y compara con la intersección que muestra GeoGebra. Qué observar: hace falta un intervalo donde la diferencia cambie de signo.

**La idea clave:** Si no se puede despejar, se dibuja: las soluciones son los puntos donde las gráficas se cruzan.

### 12. Modelar datos con funciones

Elegir la función que describe un fenómeno: lineal, potencia, exponencial, logarítmica o periódica, y linealizar con escalas.

- Del fenómeno a la fórmula: variables, unidades y parámetros
- Reconocer la familia en una tabla de datos
- Linealizar: escalas log-log para potencias y semilog para exponenciales
- Ajustar a ojo y medir el error
- Modelos periódicos: temperaturas y mareas
- El ajuste por mínimos cuadrados está en Álgebra lineal avanzada, y la regresión, en Modelos lineales

**Laboratorios**

- ¿Qué familia es? Carga datos (población, enfriamiento, mareas) y prueba modelos con deslizadores hasta minimizar el error
- Escalas que enderezan: cambia los ejes a logarítmicos y mira qué datos se vuelven recta
- Unidades primero: arma un modelo con variables y parámetros y mira cómo el laboratorio verifica que las unidades de los dos lados coinciden
- Diferencias que delatan: carga una tabla y mira las primeras diferencias, las segundas y los cocientes; la que queda constante revela la familia
- El error a la vista: ajusta una curva a ojo y mira cada residuo como un segmento vertical y su suma de cuadrados en un contador

**Prácticas**

- Con NumPy, aplica `np.log` a los datos y ajusta una recta con `np.polyfit` para estimar el exponente de una ley de potencia. Qué observar: la pendiente en log-log es el exponente.

**La idea clave:** Elegir bien la escala convierte una curva en una recta, y la recta delata la familia del modelo.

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

---

# Fórmulas, dominio y rango

*Una calculadora responde casi todo, pero hay entradas que rechaza: pruébale 1 ÷ 0 o la raíz de −4. Esas negativas no son un defecto: son el dominio de la fórmula, el conjunto de números con los que sí se puede trabajar. Este capítulo enseña a decidir ese conjunto mirando las operaciones, a encontrar el rango mirando la gráfica, a armar funciones por tramos, a despejar la fórmula inversa y a no perder la exactitud cuando calcula una computadora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Funciones definidas por una fórmula

Una fórmula es una receta: dice qué hacerle al número que entra. «Multiplícalo por dos y réstale uno» es la receta de $2x-1$. Lo que la receta no dice es qué números pueden entrar. Eso hay que averiguarlo, y de eso trata el capítulo.

> **Imagínalo así.** Piensa en una licuadora con una etiqueta que dice «frutas». La receta (licuar, agregar hielo) funciona con una mora, un mango o una banana, pero no con una piedra. El conjunto de lo que la máquina acepta es su dominio; el conjunto de lo que puede servir en el vaso es su rango.

**Definición 2.1** (función dada por una fórmula). Una **función dada por una fórmula** (*function defined by a formula*) es una expresión $E(x)$ junto con un conjunto $A\subseteq\mathbb{R}$ de entradas: $f(x)=E(x)$ para $x\in A$. El conjunto $A$ es el **dominio** (*domain*), que se escribe $\operatorname{dom}f$. Si no se dice cuál es, se toma el mayor conjunto de reales para el que $E(x)$ tiene sentido: el **dominio natural** (*natural domain*).

El dominio no es un adorno: dos funciones son iguales cuando tienen el mismo dominio y la misma regla, como se vio en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html). Con la misma fórmula $x^2$, la función $f\colon\mathbb{R}\to\mathbb{R}$ y la función $g\colon[0,\infty)\to\mathbb{R}$ son distintas: $f(-2)=f(2)$, así que $f$ repite valores, y $g$ no. Un contraejemplo más sutil: $\dfrac{x^2}{x}$ y $x$ se parecen, pero la primera no existe en $0$ y la segunda sí; son funciones distintas aunque las gráficas coincidan casi en todas partes.

*Diagrama: **La fórmula como máquina con filtro.** La función $f(x)=1/(x-2)$. A la izquierda, el conjunto de entradas permitidas (el dominio, $x\ne 2$) con $x=0,1,3,4$; en medio, la máquina; a la derecha, las salidas $-1/2$, $-1$, $1$ y $1/2$ en el conjunto del rango. Abajo, la entrada $x=2$ choca con una barrera naranja («÷ 0: se detiene») y en la salida el $y=0$ aparece punteado: ninguna entrada lo produce.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-1))

Una fórmula no es la única manera de dar una función: también sirven una tabla, una gráfica o un programa, y una misma función puede tener varias fórmulas. Aquí se trabaja con las que se escriben con las operaciones de siempre, porque son las que dejan su dominio a la vista.

## El dominio natural: denominadores, raíces y logaritmos

Cada operación de una fórmula pone, por su cuenta, una condición sobre $x$. Hay tres que prohíben valores: el denominador de un **cociente** (*quotient*), el radicando de una raíz de índice par y el argumento de un logaritmo.

*Diagrama: **Tres operaciones que prohíben valores.** Tres paneles con su gráfica. $y=1/x$: la vertical $x=0$ en naranja y la regla «el denominador no puede ser 0» ($x\neq0$). $y=\sqrt{x}$: la gráfica nace en el origen y el lado izquierdo está sombreado, porque la raíz de un negativo no es real ($x\ge0$). $y=\ln x$: la gráfica se pega al eje $y$ sin tocarlo y el lado izquierdo está sombreado ($x>0$).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-2))

- **Cociente:** $\dfrac{a}{b}$ exige $b\neq 0$.
- **Raíz de índice par:** $\sqrt[n]{a}$ con $n$ par exige $a\ge 0$ (con $n$ impar, como $\sqrt[3]{a}$, no hay condición).
- **Logaritmo:** $\ln a$ y $\log_b a$ exigen $a>0$.

Hay más prohibiciones que aparecen con otras funciones: la tangente no existe donde el coseno vale $0$, y una potencia con $x$ en el exponente, como $x^x$, pide base positiva. Cada capítulo sobre una función nueva agrega la suya a esta lista.

**Proposición 2.2** (dominio de una suma, un producto y un cociente). Si $f$ y $g$ son funciones, entonces $\operatorname{dom}(f+g)=\operatorname{dom}(f\cdot g)=\operatorname{dom}f\cap\operatorname{dom}g$ y $\operatorname{dom}(f/g)=\operatorname{dom}f\cap\operatorname{dom}g\cap\{x: g(x)\ne 0\}$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#c02-dom-operaciones).** Para sumar, multiplicar o dividir los valores $f(x)$ y $g(x)$ hace falta que los dos existan, así que $x$ tiene que estar en los dos dominios. En el cociente, además, el divisor no puede ser $0$. $\blacksquare$

∎

El método sale de la proposición: se recorre la fórmula, se anota cada condición, se resuelve cada una y se **intersecan** (*intersect*: se toman los valores comunes a todas) las soluciones. Las condiciones del tipo «$\ge 0$» o «$>0$» se resuelven con una **tabla de signos** (*sign table*): se marcan los puntos donde cada factor cambia de signo y se mira el signo en cada intervalo.

**Ejemplo 2.3** (dominio de una raíz de un cociente). Halla el dominio natural de $f(x)=\sqrt{\dfrac{x+1}{x-2}}$. Hay dos operaciones: el cociente exige $x\neq2$ y la raíz exige $\dfrac{x+1}{x-2}\ge0$. El numerador cambia de signo en $-1$ y el denominador en $2$. En $(-\infty,-1)$ ambos son negativos y el cociente es positivo; en $(-1,2)$ el numerador es positivo y el denominador negativo, así que el cociente es negativo; en $(2,\infty)$ ambos son positivos. En $x=-1$ el cociente vale $0$ y $\sqrt{0}=0$ existe. Luego $\operatorname{dom}f=(-\infty,-1]\cup(2,\infty)$.

*Diagrama: **La tabla de signos de $\sqrt{(x+1)/(x-2)}$.** Una recta con los puntos críticos $-1$ y $2$ y tres intervalos. Las filas $x+1$, $x-2$ y el cociente muestran su signo en cada intervalo (verde para $+$, naranja para $-$), con un $0$ en el $-1$ y un círculo vacío donde el cociente no existe, en el $2$. Debajo, la fila de la raíz: sí en $(-\infty,-1]$, no en $(-1,2)$ y sí en $(2,\infty)$, con punto lleno en $-1$ y círculo vacío en $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-3))

Otro caso con tres condiciones a la vez: $g(x)=\dfrac{\ln(x^2-1)}{x-3}$. El logaritmo pide $x^2-1>0$, es decir, $x<-1$ o $x>1$. El denominador pide $x\neq3$. La intersección es $(-\infty,-1)\cup(1,3)\cup(3,\infty)$.

> **Laboratorio interactivo: Dominio en sombra: escribe una fórmula y mira qué parte del eje x queda prohibida y por qué**
>
> Escribe una fórmula en $x$ o elige un ejemplo. Las franjas sobre el eje $x$ marcan lo prohibido y su color dice por qué: naranja, un denominador que vale $0$; rosa, una raíz de un negativo; morado, un logaritmo de un número que no es positivo. La lectura da el dominio y explica cada condición. Arrastra el punto naranja del eje para probar valores: el laboratorio dice por qué uno está prohibido.
>
> Escribe con ^ para potencias y con sqrt(…), ln(…), log10(…), abs(…), exp(…), cbrt(…) para las funciones. Arrastra el punto naranja sobre el eje, o usa el deslizador, para probar un valor. El laboratorio analiza de −60 a 60.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-1

El dominio se calcula **antes** de simplificar. La fórmula $\dfrac{x^2-1}{x-1}$ prohíbe $x=1$, aunque se simplifique a $x+1$, que no lo prohíbe; el hueco que queda en $1$ se estudia en el [capítulo 7](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html). Y no hace falta saber de antemano qué valor da la fórmula en un punto prohibido: basta con que la operación no se pueda hacer.

> **En la práctica.** **Dominios en el software.** Una hoja de cálculo avisa del dominio con códigos: `=1/0` muestra `#DIV/0!` y `=RAIZ(-4)` muestra `#NUM!`. En Python, `math.sqrt(-4)` lanza un error de dominio, mientras que NumPy devuelve `nan` («no es un número»). Quien programa una fórmula tiene que decidir qué hacer con esas entradas, y esa decisión es el dominio de la función.

## El rango y cómo encontrarlo

El dominio se decide antes de calcular; el rango se descubre después. Es el conjunto de todo lo que la función puede devolver.

**Definición 2.4** (rango). El **rango** (*range*) de $f$ es el conjunto de sus valores: $\operatorname{rango}f=\{f(x): x\in\operatorname{dom}f\}$. En Lógica y conjuntos se llama imagen de $f$.

El rango de $x^2$ es $[0,\infty)$, no $\mathbb{R}$: ningún cuadrado es negativo. El rango de $2x+1$ es $\mathbb{R}$, porque cualquier número $y$ sale de $x=(y-1)/2$. Que un valor esté en el rango se decide preguntando si alguna entrada lo produce.

**Proposición 2.5** (criterio de la recta horizontal). Un número $k$ pertenece a $\operatorname{rango}f$ si y solo si la ecuación $f(x)=k$ tiene al menos una solución $x\in\operatorname{dom}f$, es decir, si y solo si la recta horizontal $y=k$ corta la gráfica de $f$.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#c02-recta-horizontal).** Es la definición reescrita: $k=f(x)$ para algún $x$ del dominio quiere decir que $(x,k)$ está en la gráfica, y ese punto está sobre la recta $y=k$. $\blacksquare$

∎

Hay tres maneras de usar el criterio. **Con la gráfica**: se proyecta la curva sobre el eje $y$ y se lee qué altura cubre. **Acotando**: se reescribe la fórmula para ver que no baja de cierto número. Por ejemplo, $x^2-2x+3=(x-1)^2+2\ge 2$, con igualdad en $x=1$, y cualquier $k\ge 2$ sale de $x=1\pm\sqrt{k-2}$; el rango es $[2,\infty)$. **Despejando**: se intenta resolver $f(x)=k$ para $x$ y se mira qué $k$ lo impiden (la sección de despejar hace esto con cocientes).

*Diagrama: **La sombra de la gráfica.** A la izquierda, $y=\sqrt{4-x^2}$ (media circunferencia): su sombra sobre el eje $x$ es $[-2,2]$ (el dominio, con los dos extremos llenos) y sobre el eje $y$, $[0,2]$ (el rango). A la derecha, $y=1/(x^2+1)$: el dominio es todo el eje $x$ y el rango es $(0,1]$, con un círculo vacío en $0$ porque la curva se acerca al eje sin tocarlo y un punto lleno en $1$. Los puntos naranjas y sus líneas punteadas muestran cómo cada punto de la curva se proyecta a los dos ejes.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-4))

El segundo ejemplo muestra la diferencia entre **máximo** y **cota que no se alcanza**: $1/(x^2+1)$ llega a $1$ (en $x=0$), pero nunca a $0$, que es solo su ínfimo, como en el [capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html).

**Ejemplo 2.6** (rango de una raíz de un cociente). La función del ejemplo anterior, $f(x)=\sqrt{\frac{x+1}{x-2}}$, tiene dominio $(-\infty,-1]\cup(2,\infty)$. Para su rango, se escribe el cociente como $\dfrac{x+1}{x-2}=1+\dfrac{3}{x-2}$ (se divide $x+1$ entre $x-2$). Si $x>2$, el término $\frac{3}{x-2}$ recorre todos los positivos, así que el cociente recorre $(1,\infty)$. Si $x\le-1$, $x-2$ es negativo y menor o igual que $-3$, así que $\frac{3}{x-2}$ recorre $[-1,0)$ y el cociente recorre $[0,1)$. Al sacar la raíz, el rango es $[0,1)\cup(1,\infty)$. El valor $1$ nunca sale: $\frac{x+1}{x-2}=1$ equivale a $1=-2$.

> **Laboratorio interactivo: El rango con una recta horizontal: barre y = k y mira para qué valores de k corta la gráfica; esos k forman el rango**
>
> Elige o escribe una función y mueve la recta $y=k$ (arrastrando sobre el plano, con el deslizador o con «Barrer»). Los puntos verdes son los cortes y la lectura cuenta las soluciones de $f(x)=k$. Sobre el eje $y$, una barra verde se pinta en los $k$ por los que ya pasaste y la recta cortó: esa barra es el rango. Para las funciones del menú, la lectura da además el rango exacto.
>
> Arrastra sobre el plano para subir y bajar la recta, o usa el deslizador. La barra verde del eje y solo se pinta donde ya pasaste la recta, salvo que marques la casilla.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-3

### Práctica (en la terminal): Dominio y rango con SymPy

Vas a pedirle a SymPy (una biblioteca de Python para matemática simbólica, *symbolic mathematics*) el dominio y el rango de cinco funciones y a compararlos con lo que se lee en la gráfica. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno (las líneas `cd` y `activate`) e instala lo que falte (NumPy, la biblioteca de Python para calcular con listas de números, *numerical Python*, y las demás).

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

1. Guarda este programa como `dominio.py` dentro de `funciones`. Para cada función, `continuous_domain` da el conjunto donde está definida y es continua, y `function_range` el conjunto de sus valores sobre ese dominio.

```
"""Dominio y rango de funciones con SymPy.

Uso: python dominio.py
"""
from sympy import S, log, sqrt, symbols
from sympy.calculus.util import continuous_domain, function_range

x = symbols("x", real=True)

casos = {
    "sqrt(4 - x**2)": sqrt(4 - x**2),
    "1/(x**2 + 1)": 1 / (x**2 + 1),
    "(2*x + 1)/(x - 3)": (2 * x + 1) / (x - 3),
    "sqrt((x + 1)/(x - 2))": sqrt((x + 1) / (x - 2)),
    "log(x**2 - 1)": log(x**2 - 1),
}

for texto, f in casos.items():
    dom = continuous_domain(f, x, S.Reals)
    ran = function_range(f, x, dom)
    print(f"f(x) = {texto}")
    print("   dominio:", dom)
    print("   rango:  ", ran)
```

2. Córrelo:

```
# Windows
python dominio.py

# macOS y Linux
python3 dominio.py
```

En esta máquina, la salida fue:

```
f(x) = sqrt(4 - x**2)
   dominio: Interval(-2, 2)
   rango:   Interval(0, 2)
f(x) = 1/(x**2 + 1)
   dominio: Reals
   rango:   Interval.Lopen(0, 1)
f(x) = (2*x + 1)/(x - 3)
   dominio: Union(Interval.open(-oo, 3), Interval.open(3, oo))
   rango:   Union(Interval.open(-oo, 2), Interval.open(2, oo))
f(x) = sqrt((x + 1)/(x - 2))
   dominio: Union(Interval(-oo, -1), Interval.open(2, oo))
   rango:   Union(Interval.Ropen(0, 1), Interval.open(1, oo))
f(x) = log(x**2 - 1)
   dominio: Union(Interval.open(-oo, -1), Interval.open(1, oo))
   rango:   Interval(-oo, oo)
```

**Qué observar:** SymPy confirma lo calculado a mano: el dominio de la tercera es todo menos el $3$ y su rango, todo menos el $2$; el de la cuarta tiene un extremo cerrado en $-1$ y uno abierto en $2$, y su rango deja fuera el $1$, como en el ejemplo. `Interval.Lopen(0, 1)` es $(0,1]$ y `Ropen`, $[0,1)$. En los dominios, `continuous_domain` también excluye los puntos donde la función no es continua, que aquí coinciden con las prohibiciones de la fórmula.

## Funciones a trozos

Muchos cobros no siguen una sola fórmula: hasta cierto consumo se paga un valor fijo, y desde ahí sube de otra manera. Una **función a trozos** (*piecewise function*) usa una fórmula distinta en cada tramo del dominio.

**Definición 2.7** (función a trozos). Sean $A_1,\dots,A_m$ conjuntos de reales **disjuntos dos a dos** y $f_1,\dots,f_m$ fórmulas. La función a trozos

$$
f(x)=\begin{cases}f_1(x)&\text{si }x\in A_1,\\ \ \vdots\\ f_m(x)&\text{si }x\in A_m\end{cases}
$$

tiene dominio $A_1\cup\dots\cup A_m$ y rango $f_1(A_1)\cup\dots\cup f_m(A_m)$.

Que los tramos no se solapen es esencial: si un $x$ estuviera en dos tramos con fórmulas que dan resultados distintos, tendría dos valores y $f$ no sería función. Por eso los extremos se reparten con cuidado: en cada punto de unión, la desigualdad con el «$=$» decide a qué tramo pertenece.

**Ejemplo 2.8** (una tarifa por tramos). Un plan de datos cobra, según los gigabytes $x$ consumidos, 12 dólares hasta 10 GB; si se pasa de 10, cambia a un plan de 15 dólares más 1,5 por cada GB sobre los 10, hasta los 30 GB; desde ahí, un tope de 45.

$$
T(x)=\begin{cases}12&\text{si }0\le x\le 10,\\ 15+1{,}5\,(x-10)&\text{si }10<x\le 30,\\ 45&\text{si }x>30.\end{cases}
$$

Se evalúa buscando el tramo: $T(10)=12$, $T(10{,}5)=15{,}75$ y $T(35)=45$. El dominio es $[0,\infty)$. El rango es la unión de los de cada tramo: $\{12\}\cup(15,45]\cup\{45\}=\{12\}\cup(15,45]$. Los valores entre $12$ y $15$ nunca se cobran, y la gráfica tiene un salto en $x=10$.

*Diagrama: **La tarifa $T(x)$ con su salto.** Una gráfica con tres tramos: plano en $12$ de $0$ a $10$ GB, un salto a $15$ y una recta hasta $45$ en el GB $30$, y plano en $45$ después. Un punto lleno al final del primer tramo y un círculo vacío al comienzo del segundo marcan el salto. Sobre el eje $y$, en verde, el rango: el punto $12$ solo y la barra de $15$ (círculo vacío) a $45$ (punto lleno). Las líneas punteadas llevan cada valor clave al eje $y$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-5))

Otro ejemplo conocido es el valor absoluto, que a trozos se escribe $\lvert x\rvert=x$ si $x\ge0$ y $-x$ si $x<0$ (el [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html) lo estudia). En un programa, una función a trozos es una cadena de `if` y `elif`, y el orden de las preguntas hace de «extremo que pertenece».

> **Laboratorio interactivo: Constructor de funciones a trozos: arma una tarifa por tramos y mira su gráfica**
>
> Fija el límite de cada tramo (arrastra los dos puntos naranjas del eje $x$) y, para cada uno, su valor inicial y su pendiente. Con «Sin saltos», cada tramo sigue donde acabó el anterior y la gráfica no se corta; con «Con saltos», cada uno parte de su valor inicial. La lectura escribe la fórmula por tramos, dice dónde la gráfica salta y da el dominio y el rango (la barra verde del eje $y$). Prueba cargar la tarifa del ejemplo: valor inicial 12 sin pendiente, luego 15 con pendiente 1,5 y 45 sin pendiente.
>
> Arrastra los dos puntos naranjas del eje x para mover los límites de los tramos, o usa los deslizadores. La zona a la izquierda del 0 queda fuera del dominio: no existe un consumo negativo.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-2

## Manipular fórmulas y despejar: la fórmula inversa

Hay una manera de ver qué hace una fórmula: ponerla a andar al revés. Es lo que se hace al calcular en cuántos gigabytes se pasó alguien dado su cobro, o qué temperatura en grados Celsius corresponde a una lectura en Fahrenheit. Se parte de $y=f(x)$ y se **despeja** $x$.

> **Imagínalo así.** Para salir de casa te pones las medias y luego los zapatos. Para deshacerlo, te quitas primero los zapatos y después las medias: los pasos se deshacen **en el orden contrario**, cada uno con su opuesto. Despejar una fórmula es exactamente eso.

Con $f(x)=\sqrt{2x+1}-3$: a $x$ se le hace $\times2$, $+1$, raíz, $-3$. Para deshacer, se parte de $y$: $+3$, al cuadrado, $-1$, $\div2$. Resulta $x=\dfrac{(y+3)^2-1}{2}$. Pero la fórmula solo vale para $y\ge-3$: la raíz nunca da un negativo, así que $y+3\ge0$. Esa condición es el rango de $f$, y el dominio de la fórmula inversa.

*Diagrama: **Deshacer en orden contrario.** Arriba, $f(x)=\sqrt{2x+1}-3$ como cadena de cuatro pasos ($\times 2$, $+1$, raíz, $-3$) con los valores de $x=4$: $4,8,9,3,0$. Abajo, la inversa como cadena en sentido contrario ($+3$, al cuadrado, $-1$, $\div 2$), con los mismos valores al revés. Líneas punteadas verticales unen cada paso con su opuesto. Una nota naranja bajo la raíz inversa dice que solo sirve $y\ge-3$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-6))

**Proposición 2.9** (la fórmula inversa y su dominio). Sea $f$ con dominio $A$ y rango $B$. Si para cada $y\in B$ la ecuación $f(x)=y$ tiene **una sola** solución $x=g(y)$ en $A$, entonces la fórmula que se obtiene al despejar, $g\colon B\to A$ (la «fórmula inversa»), cumple $g(f(x))=x$ para $x\in A$ y $f(g(y))=y$ para $y\in B$. El dominio de $g$ es el rango de $f$ y el rango de $g$ es el dominio de $f$.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#c02-inversa-formula).** Si $x\in A$ e $y=f(x)\in B$, la única solución de $f(t)=y$ es $x$, luego $g(y)=x$. Y por definición de $g(y)$, $f(g(y))=y$. $\blacksquare$

∎

Aquí el despeje es una técnica de cálculo; la definición de **función inversa** y la condición exacta para que exista (la inyectividad) están en [Definición 4.10](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-inversa), en el [capítulo 4](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html). Si la ecuación $f(x)=y$ tiene dos soluciones para algún $y$, el despeje no da una sola fórmula: con $y=x^2$, sale $x=\pm\sqrt{y}$. Se arregla restringiendo el dominio, y el capítulo 4 explica cuándo se puede.

Despejar tiene trampas. Una operación que se puede deshacer sin riesgo es **equivalente**; otra puede **inventar** soluciones (las que se cuelan) o **perderlas**.

*Diagrama: **Operaciones seguras y operaciones con cuidado.** Dos columnas de tarjetas. A la izquierda, en verde: sumar o restar lo mismo ($x+2=5 \Leftrightarrow x=3$), multiplicar o dividir por un número distinto de cero ($2x=6\Leftrightarrow x=3$) y aplicar una función inyectiva ($x^3=8\Leftrightarrow x=2$). A la derecha, en naranja: elevar al cuadrado (inventa $x=-3$), multiplicar por una expresión con $x$ (inventa lo que la anula) y dividir entre una expresión con $x$ (pierde lo que la anula).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-7))

Por eso, al elevar al cuadrado hay que comprobar al final. Con $\sqrt{x+2}=x$: elevar da $x+2=x^2$, es decir, $x=2$ o $x=-1$. Pero $\sqrt{-1+2}=1\neq-1$: el $-1$ se coló. La solución es solo $x=2$.

**Ejemplo 2.10** (despejar un cociente y ver el valor que se pierde). Despejar $x$ de $y=\dfrac{2x+1}{x-3}$ (dominio $x\neq3$). Se multiplica por $(x-3)$, que no es cero: $y(x-3)=2x+1$. Se reparte, $xy-3y=2x+1$, se pasan los $x$ a un lado, $xy-2x=1+3y$, y se saca factor común: $x(y-2)=3y+1$. Para dividir por $(y-2)$ hace falta $y\neq2$, y entonces $x=\dfrac{3y+1}{y-2}$. El valor $y=2$ se **pierde**: ninguna $x$ lo produce, porque $2(x-3)=2x+1$ lleva a $-6=1$. Es justo lo que falta en el rango: $\operatorname{rango}f=\mathbb{R}\setminus\{2\}$, y la inversa es $f^{-1}(x)=\dfrac{3x+1}{x-2}$, con dominio $x\neq 2$.

El valor que se pierde al despejar y el hueco en el rango son lo mismo. Despejar es otra forma de hallar rangos, y encontrar los $y$ para los que no se puede dividir, la manera de encontrar los que faltan.

> **Laboratorio interactivo: Despeja paso a paso: escribe y = (2x + 1)/(x − 3) y mira cada paso para despejar x, con el valor que se pierde**
>
> Escribe un cociente de dos expresiones de primer grado, como $(2x+1)/(x-3)$, o elige un ejemplo. Cada pulsación de «Siguiente paso» muestra una ecuación y por qué es legal. En el paso donde se divide aparece el valor que se pierde, que también marca la gráfica; al terminar se dibuja la inversa, reflejo de $f$ en la recta $y=x$. Con $(2x+4)/(x+2)$ el despeje falla: es una constante con un hueco.
>
> La fórmula tiene que ser un cociente de dos expresiones de primer grado, como (2x + 1)/(x − 3), o una recta. La gráfica de la inversa aparece cuando el despeje termina.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-4

## Calcular con calculadora y con computadora sin perder la exactitud

Una fórmula en el papel es exacta; una calculadora y una computadora la calculan con números que casi nunca lo son. La causa es sencilla: guardan cada número real con una cantidad fija de cifras. Casi todas las computadoras usan la **coma flotante** (*floating point*) de la norma **IEEE 754** (el estándar de la coma flotante) de doble precisión: 53 dígitos binarios, unas 16 cifras decimales. Es suficiente para casi todo y engañosa en lo demás.

El primer problema es que lo exacto en base 10 no lo es en base 2. El $0{,}1$ se guarda como el número más cercano que cabe, $0{,}1000000000000000055\dots$, y $0{,}1+0{,}2$ da $0{,}30000000000000004$, que no es el $0{,}3$ más cercano. Cada operación puede agregar un **error de redondeo** (*rounding error*). Y $\sqrt{2}$ no cabe en ninguna escritura decimal ni en una fracción: ningún sistema de cifras finitas lo escribe exacto, como se vio al hablar de [decimales y aproximación](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html).

*Diagrama: **La rejilla de la coma flotante.** Arriba, una regleta alrededor de $0{,}3$ con cuatro marcas separadas $5{,}55\times10^{-17}$: la segunda es lo que la computadora guarda como $0{,}3$ y la tercera es el resultado de $0{,}1+0{,}2$. El $0{,}3$ exacto cae entre las dos. Abajo, la rejilla cerca de $10^{16}$, con las marcas de $2$ en $2$: $10^{16}+1$ no tiene marca y se redondea a $10^{16}$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-diagrama-8))

Tres lugares donde el error aparece, y cómo evitarlo:

- **Comparar con `==`.** `0.1 + 0.2 == 0.3` es falso. Se compara con tolerancia (`math.isclose`) o se calcula en exacto.
- **Restar números casi iguales.** Es la **cancelación catastrófica** (*catastrophic cancellation*): las cifras buenas se anulan y solo quedan las malas. Con $x=10^{16}$, $\sqrt{x+1}-\sqrt{x}$ da $0$ en la computadora, porque $x+1$ se redondea a $x$; el valor verdadero es $5\times10^{-9}$. Se arregla reescribiendo con el conjugado: $\sqrt{x+1}-\sqrt{x}=\dfrac{1}{\sqrt{x+1}+\sqrt{x}}$, que suma números positivos y no cancela.
- **Los bordes del dominio.** Al evaluar $\sqrt{x^2-2}$ en $x=\sqrt{2}$, el cálculo en coma flotante da $x^2-2\approx4{,}4\times10^{-16}$ en vez de $0$, y la raíz amplifica ese error a $2\times10^{-8}$. Un error pequeño dentro de una raíz se vuelve mucho mayor.

Cuando se necesita exactitud hay dos caminos: **fracciones** de enteros (en Python, `fractions.Fraction`, con enteros sin tope; los números decimales comunes de Python se llaman `float`, de *floating point*) y **cálculo simbólico** (*symbolic computation*), donde $\sqrt{2}$ es un objeto que sabe que $(\sqrt2)^2=2$ (en Python, la biblioteca SymPy, de *symbolic Python*). Cuestan más tiempo, pero no pierden nada.

> **Laboratorio interactivo: Exacto frente a decimal: calcula (√2)² − 2 y (1/3)·3 en aritmética decimal y en exacta y mira dónde aparece el error**
>
> Elige un cálculo y, si hace falta, el número $n$. La tabla corre cada paso de tres maneras: con fracciones exactas de enteros grandes (y con números $a+b\sqrt{n}$ para las raíces), con una calculadora decimal de las cifras que elijas y con la coma flotante real de tu navegador. Las celdas naranjas son los pasos con error. Prueba $n=4$: la raíz es exacta y los errores desaparecen.
>
> Cambia el cálculo, el número n o las cifras de la calculadora decimal. La columna exacta usa fracciones de enteros grandes y, para una raíz, números de la forma a + b√n. Las celdas naranjas son los pasos donde ya hay error.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html#02-lab-5

### Práctica (en la terminal): Lo mismo con float, Fraction y SymPy

Vas a repetir en Python los cálculos del laboratorio con tres herramientas: `float` (la coma flotante), `Fraction` (fracciones exactas) y SymPy (símbolos exactos). Usas la misma carpeta `funciones` de la práctica anterior, con su entorno activado.

1. Guarda este programa como `exacto.py` dentro de `funciones`.

```
"""Exacto frente a decimal: los mismos cálculos con float, Fraction y SymPy.

Uso: python exacto.py
"""
import math
from fractions import Fraction

import sympy as sp

print("0,1 + 0,2 == 0,3 con float:   ", 0.1 + 0.2 == 0.3)
print("0,1 + 0,2 - 0,3 con float:    ", 0.1 + 0.2 - 0.3)
print("0,1 + 0,2 == 0,3 con Fraction:", Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10))
print("(1/49) * 49 con float:        ", (1 / 49) * 49)
print("(1/49) * 49 con Fraction:     ", Fraction(1, 49) * 49)

print("(raiz de 2)^2 - 2 con float:  ", math.sqrt(2) ** 2 - 2)
print("(raiz de 2)^2 - 2 con SymPy:  ", sp.sqrt(2) ** 2 - 2)

x = 1e16
print("raiz(x+1) - raiz(x), x = 1e16:", math.sqrt(x + 1) - math.sqrt(x))
print("1 / (raiz(x+1) + raiz(x)):    ", 1 / (math.sqrt(x + 1) + math.sqrt(x)))

print("isclose(0.1 + 0.2, 0.3):      ", math.isclose(0.1 + 0.2, 0.3))
print("raiz de un error diminuto:    ", math.sqrt(math.sqrt(2) ** 2 - 2))
```

2. Córrelo:

```
# Windows
python exacto.py

# macOS y Linux
python3 exacto.py
```

En esta máquina, la salida fue:

```
0,1 + 0,2 == 0,3 con float:    False
0,1 + 0,2 - 0,3 con float:     5.551115123125783e-17
0,1 + 0,2 == 0,3 con Fraction: True
(1/49) * 49 con float:         0.9999999999999999
(1/49) * 49 con Fraction:      1
(raiz de 2)^2 - 2 con float:   4.440892098500626e-16
(raiz de 2)^2 - 2 con SymPy:   0
raiz(x+1) - raiz(x), x = 1e16: 0.0
1 / (raiz(x+1) + raiz(x)):     5e-09
isclose(0.1 + 0.2, 0.3):       True
raiz de un error diminuto:     2.1073424255447017e-08
```

**Qué observar:** los números de Python se escriben con punto decimal, no con coma. `Fraction` y SymPy dan exactamente $0$ y $1$ donde `float` deja restos de $10^{-16}$. La resta $\sqrt{x+1}-\sqrt{x}$ da `0.0`, y la forma con el conjugado, $5\times10^{-9}$, que es el valor verdadero. La última línea muestra el error de $4{,}4\times10^{-16}$ convertido en $2{,}1\times10^{-8}$ por una raíz.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Halla el dominio natural de $f(x)=\dfrac{\sqrt{x+4}}{x-1}$.

**Pista.** La raíz pide $x+4\ge0$ y el denominador pide $x\neq1$. Interseca.

**Solución.** De la raíz, $x\ge-4$; del denominador, $x\ne1$. El dominio es $[-4,1)\cup(1,\infty)$.

**Ejercicio 2.2** ★☆☆. Halla el dominio de $g(x)=\ln(5-x)$ y de $h(x)=\sqrt{x^2-9}$.

**Pista.** El logaritmo pide $5-x>0$. Para la raíz, factoriza $x^2-9=(x-3)(x+3)$ y haz una tabla de signos.

**Solución.** $g$: $5-x>0$ da $x<5$, así que $\operatorname{dom}g=(-\infty,5)$. $h$: $(x-3)(x+3)\ge0$ se cumple si $x\le-3$ o $x\ge3$, así que $\operatorname{dom}h=(-\infty,-3]\cup[3,\infty)$.

**Ejercicio 2.3** ★★☆. Halla el dominio de $f(x)=\dfrac{\ln(x+2)}{\sqrt{4-x^2}}$.

**Pista.** La raíz está en el denominador: no solo tiene que ser $\ge0$, tampoco puede ser $0$.

**Solución.** El logaritmo exige $x+2>0$, es decir, $x>-2$. La raíz pide $4-x^2\ge0$ y, por estar en un denominador, $4-x^2\ne0$: queda $4-x^2>0$, o sea $-2<x<2$. La intersección es $(-2,2)$.

**Ejercicio 2.4** ★☆☆. Halla el rango de $f(x)=x^2-4x+7$.

**Pista.** Completa el cuadrado: $x^2-4x+7=(x-2)^2+\dots$

**Solución.** $x^2-4x+7=(x-2)^2+3\ge3$, con igualdad en $x=2$. Y cada $k\ge3$ sale de $x=2\pm\sqrt{k-3}$. El rango es $[3,\infty)$.

**Ejercicio 2.5** ★★☆. Para $f(x)=\dfrac{3x}{x+1}$, halla el dominio, despeja $x$ para obtener la fórmula inversa y deduce el rango.

**Pista.** De $y(x+1)=3x$ pasa los términos con $x$ a un lado y saca $x$ como factor común. Fíjate en qué $y$ impide dividir.

**Solución.** El dominio es $x\ne-1$. De $y(x+1)=3x$ sale $xy+y=3x$, luego $x(y-3)=-y$ y $x=\dfrac{-y}{y-3}=\dfrac{y}{3-y}$, válido si $y\ne3$. El valor $y=3$ se pierde: $3(x+1)=3x$ lleva a $3=0$. El rango es $\mathbb{R}\setminus\{3\}$ y $f^{-1}(x)=\dfrac{x}{3-x}$.

**Ejercicio 2.6** ★★☆. Un envío cuesta 5 si el paquete pesa $p$ kg con $0<p\le2$, y desde ahí 5 más 3 por cada kg sobre los 2, hasta un máximo de 10 kg. Escribe $C(p)$ a trozos, da su dominio y su rango y di si la gráfica salta en $p=2$.

**Pista.** El segundo tramo es $5+3(p-2)$ para $2<p\le10$. Calcula su valor en los dos extremos.

**Solución.** $C(p)=5$ si $0<p\le2$, y $C(p)=5+3(p-2)$ si $2<p\le10$. El dominio es $(0,10]$. En el segundo tramo, $C$ crece de $5$ (sin alcanzarlo) a $5+24=29$, así que el rango es $\{5\}\cup(5,29]=[5,29]$. No salta en $p=2$: el primer tramo termina en $5$ y el segundo parte de $5$.

**Ejercicio 2.7** ★★★. Resuelve $\sqrt{x+2}=x$ elevando al cuadrado y comprueba. ¿En qué paso entró la solución falsa?

**Pista.** Después de elevar, resuelve la cuadrática y sustituye cada raíz en la ecuación original.

**Solución.** Al elevar, $x+2=x^2$, es decir, $x^2-x-2=0$, con $x=2$ o $x=-1$. Con $x=2$: $\sqrt4=2$, sirve. Con $x=-1$: $\sqrt1=1\ne-1$, no sirve. La falsa entró al elevar al cuadrado: $x=-1$ cumple $x^2=x+2$ pero no la ecuación original, porque la raíz es siempre positiva. La única solución es $x=2$.

**Ejercicio 2.8** ★★★. (a) Sin ejecutarlo, ¿qué da `0.1 * 3 == 0.3` en Python y por qué? (b) Reescribe $\sqrt{x+1}-\sqrt{x}$ para $x$ grande de modo que no haya cancelación y justifica el arreglo.

**Pista.** Para (b), multiplica y divide por $\sqrt{x+1}+\sqrt{x}$ y usa $(a-b)(a+b)=a^2-b^2$.

**Solución.** (a) Da `False`: $0{,}1$ no es exacto en binario y $0{,}1\cdot3$ da $0{,}30000000000000004$, que no es el mismo número que el $0{,}3$ más cercano. (b) $\sqrt{x+1}-\sqrt{x}=\dfrac{(x+1)-x}{\sqrt{x+1}+\sqrt{x}}=\dfrac{1}{\sqrt{x+1}+\sqrt{x}}$. La suma del denominador es de dos números positivos, que no se anulan entre sí, así que conserva todas las cifras buenas.

## Con la IA

### Prompt para la IA: Practica el dominio

```
Dame cinco fórmulas con un cociente, una raíz o un logaritmo, de dificultad creciente, y no me des las respuestas. Yo te digo el dominio de cada una escrito con intervalos. Después de cada respuesta dime si es correcta y, si no, qué condición se me pasó, pero sin darme el dominio hasta que lo intente de nuevo.
```

### Prompt para la IA: Revisa mi despeje

```
Voy a pegar los pasos con los que despejé $x$ en una fórmula para hallar su inversa. Revisa cada paso y dime si es equivalente o si pudo inventar o perder soluciones (por ejemplo, multiplicar por una expresión con $x$ o elevar al cuadrado). Luego dame un número de prueba para comprobar mi inversa: $f(f^{-1}(y))=y$.
```

## La idea clave

El dominio lo deciden las operaciones de la fórmula: cada cociente, raíz par o logaritmo pone una condición, y el dominio natural es la intersección de todas. El rango lo decide la gráfica: un valor $k$ está en él cuando la recta horizontal $y=k$ corta la curva, y por eso se encuentra proyectando, acotando o despejando. Una función a trozos pega fórmulas sobre tramos que no se solapan, y su dominio y su rango son la unión de los de cada tramo. Despejar es deshacer los pasos de atrás hacia adelante; el valor que impide dividir es el que falta en el rango y también el que prohíbe la inversa. Y calcular con una computadora no es calcular a mano: la coma flotante redondea, y a veces conviene reescribir la fórmula o usar aritmética exacta.

## Pruébate

### Pruébate

- **¿Qué tres operaciones prohíben valores en una fórmula?**
  Respuesta: El denominador (no puede ser $0$), la raíz de índice par (el radicando no puede ser negativo) y el logaritmo (el argumento tiene que ser positivo).
- **¿Es igual $\dfrac{x^2}{x}$ que $x$?**
  Respuesta: No: tienen reglas que coinciden donde ambas existen, pero la primera no existe en $x=0$, así que sus dominios son distintos.
- **¿Cuál es el rango de $1/(x^2+1)$?**
  Respuesta: $(0,1]$: llega a $1$ en $x=0$ y se acerca a $0$ sin alcanzarlo.
- **¿Por qué los tramos de una función a trozos no pueden solaparse?**
  Respuesta: Porque un $x$ en dos tramos con fórmulas distintas tendría dos valores, y una función da uno solo.
- **Al despejar $x$ de $y=\dfrac{2x+1}{x-3}$ no se puede dividir cuando $y=2$. ¿Qué significa?**
  Respuesta: Que $2$ no está en el rango de $f$: ninguna $x$ da $y=2$.
- **¿Por qué $0{,}1+0{,}2\neq0{,}3$ en una computadora?**
  Respuesta: Porque guarda el $0{,}1$, el $0{,}2$ y el $0{,}3$ en binario con un redondeo, y el resultado de la suma no cae en el mismo número que el $0{,}3$ más cercano.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el épsilon de la máquina y qué dice sobre la precisión de la coma flotante de doble precisión?
   Pista: busca «machine epsilon IEEE 754 double».
2. ¿Qué son los números subnormales y por qué la coma flotante los incluye cerca del cero?
   Pista: busca «IEEE 754 subnormal numbers».
3. ¿Qué es la aritmética de intervalos y cómo logra dar resultados con garantía?
   Pista: busca «interval arithmetic».
4. ¿Por qué se usa el módulo `decimal` de Python, y no `float`, para cuentas con dinero?
   Pista: busca «Python decimal module money».
5. ¿Qué significa que una función a trozos sea continua en el punto donde se unen sus tramos?
   Pista: busca «piecewise function continuity» (se estudia en Cálculo en una variable).

## Para saber más

### Para saber más

- [Floating Point Arithmetic: Issues and Limitations](https://docs.python.org/3/tutorial/floatingpoint.html) · el capítulo del tutorial de Python sobre por qué 0{,}1 no es exacto, en inglés
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo clásico de David Goldberg sobre errores de redondeo y cancelación, en inglés
- [The Floating-Point Guide](https://floating-point-gui.de/) · una guía corta con los errores más comunes y cómo evitarlos, en inglés
- [SymPy: calculus.util](https://docs.sympy.org/latest/modules/calculus/index.html) · la documentación del módulo de cálculo de SymPy, donde están continuous_domain y function_range, en inglés
- [Domain of a function](https://en.wikipedia.org/wiki/Domain_of_a_function) · dominio, codominio e imagen con ejemplos, en inglés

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

---

# Composición y función inversa

*Casi toda fórmula complicada es una cadena de funciones simples: una recibe a x y le entrega su resultado a la siguiente. Saber encadenar, saber en qué parte del eje la cadena funciona y saber descomponer una fórmula en sus piezas es la mitad de dibujar gráficas. La otra mitad es deshacer la cadena: una función estrictamente monótona se puede invertir, y su gráfica es el reflejo de la original en la recta y = x.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Componer: la salida de una es la entrada de otra

Una tienda anuncia un precio de 100. En la caja pasan dos cosas: se resta un descuento de 5 y se suma un recargo del 10 %. Si primero se descuenta y luego se recarga, se paga $(100-5)\cdot1{,}1=104{,}5$. Si primero se recarga y luego se descuenta, se paga $100\cdot1{,}1-5=105$. Las dos máquinas son las mismas; lo que cambia es el orden, y con él el resultado.

Eso es **componer** funciones: conectar la salida de una con la entrada de otra.

**Definición 4.1** (composición). Dadas dos funciones $f$ y $g$, la **composición** (*composition*) de $g$ con $f$ es la función $g\circ f$ definida por

$$
(g\circ f)(x)=g\bigl(f(x)\bigr).
$$

Se lee «$g$ después de $f$»: primero actúa $f$, que es la máquina más cercana a $x$.

**Ejemplo 4.2** (el orden importa). Sean $f(x)=x+3$ y $g(x)=x^2$. Entonces $(g\circ f)(x)=(x+3)^2$ y $(f\circ g)(x)=x^2+3$. Con $x=2$ la primera da $25$ y la segunda $7$. La composición **no** es conmutativa, y tampoco es el producto: $g(f(x))$ no es $g(x)\cdot f(x)$.

*Diagrama: **Las mismas dos máquinas, en los dos órdenes.** En la fila de arriba entra $x=2$, la máquina $f$ suma 3 y sale 5, la máquina $g$ eleva al cuadrado y sale 25. En la de abajo el mismo 2 pasa primero por $g$ (sale 4) y luego por $f$ (sale 7).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-1))

Lo que sí cumple la composición es la **asociatividad** (*associativity*), $h\circ(g\circ f)=(h\circ g)\circ f$, y que la **función identidad** (*identity function*) $\operatorname{id}(x)=x$ no cambia nada: $f\circ\operatorname{id}=f=\operatorname{id}\circ f$. Ambas se demuestran para funciones cualesquiera en el [capítulo de funciones de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html), junto con la composición de relaciones. Aquí interesa lo que ese capítulo no mira: la gráfica y la fórmula de la función compuesta.

> **Laboratorio interactivo: La cadena de máquinas: conecta dos o tres funciones y sigue un punto por la cadena hasta la gráfica final**
>
> Elige hasta tres máquinas, en orden, y mueve la entrada $x$. La cadena muestra el valor que sale de cada máquina y la gráfica dibuja la composición completa con el punto que sigues; la primera máquina queda en guiones grises. Si una máquina recibe un valor que no acepta, la cadena se corta y el punto se apaga. Cambia el orden de dos máquinas y compara las gráficas.
>
> Arrastra el punto naranja a lo largo de la gráfica, o usa el deslizador (con el teclado, de a una centésima). Si x cae donde una máquina no funciona, el punto se apaga.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-1

## Dominio de una composición

En la caja de la tienda cualquier precio sirve. Con las funciones pasa otra cosa: cada máquina acepta solo ciertos números. Para que $g(f(x))$ exista hacen falta dos cosas: que $f$ acepte a $x$ y que $g$ acepte el valor $f(x)$ que le llega.

**Proposición 4.3** (dominio de la composición). $\operatorname{dom}(g\circ f)=\{x\in\operatorname{dom}f : f(x)\in\operatorname{dom}g\}.$

La proposición es la definición leída con cuidado. Se ve mejor con números: con $f(x)=x-3$ y $g(u)=\sqrt{u}$, los valores $x=1$ y $x=2$ dan $f(x)=-2$ y $-1$, que la raíz no recibe. Solo sobreviven los $x$ con $x-3\ge0$.

*Diagrama: **Quién sobrevive a la cadena.** Cinco entradas pasan por $f(x)=x-3$ y llegan a la raíz cuadrada. La zona verde es el dominio de $g$, $u\ge0$. Las entradas 1 y 2 producen números negativos y sus flechas terminan en una cruz; las otras tres llegan a la salida.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-2))

Un caso que conviene tener presente: el logaritmo natural $\ln$ (la tecla `ln` de la calculadora) solo acepta números positivos, vale $0$ en $x=1$ y es negativo entre $0$ y $1$. Las propiedades de $\ln$ y de la exponencial $e^x$ se desarrollan en el [capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html); aquí basta con esas tres.

**Ejemplo 4.4** (la raíz y el logaritmo, en los dos órdenes). Para $\sqrt{\ln x}$ se aplica primero $\ln$ y luego la raíz: $\ln x$ existe si $x>0$ y la raíz lo acepta si $\ln x\ge0$, es decir, si $x\ge1$. El dominio es $[1,\infty)$. Para $\ln\sqrt{x}$ se aplica primero la raíz y luego $\ln$: $\sqrt{x}$ existe si $x\ge0$ y $\ln$ lo acepta si $\sqrt{x}>0$, es decir, si $x>0$. El dominio es $(0,\infty)$.

*Diagrama: **Las mismas dos máquinas, dos dominios.** A la izquierda, $\sqrt{\ln x}$: la primera etapa deja $(0,\infty)$ y la segunda exige $\ln x\ge0$, lo que deja $[1,\infty)$. A la derecha, $\ln\sqrt{x}$: la primera deja $[0,\infty)$ y la segunda exige $\sqrt{x}>0$, lo que deja $(0,\infty)$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-3))

El **rango** de la composición también sale de la cadena, etapa por etapa. Para $e^{-x^2}$: $u=x^2$ recorre $[0,\infty)$, $v=-u$ recorre $(-\infty,0]$ y $e^v$ recorre $(0,1]$, porque $e^0=1$ y $e^v$ se acerca a $0$ sin llegar cuando $v$ es muy negativo. El rango es $(0,1]$. En general, $\operatorname{rango}(g\circ f)$ es lo que $g$ hace con el rango de $f$ (el [capítulo 2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html) enseña a hallar rangos).

Hay una trampa frecuente: simplificar una fórmula compuesta puede cambiar su dominio. Se cumple $(\sqrt{x})^2=x$, pero solo para $x\ge0$, mientras que la función $x$ acepta todos los reales. Y $\sqrt{x^2}$ no es $x$ sino $\lvert x\rvert$. Por eso el dominio se calcula **antes** de simplificar, sobre la fórmula tal como llegó (el dominio natural se explica en el [capítulo 2](https://aaramirez.github.io/mate-funciones/02-dominio-rango-y-formulas.html)).

> **Laboratorio interactivo: El dominio de una composición: encadena √ y log en los dos órdenes y mira qué parte del eje x sobrevive a cada etapa**
>
> Elige la máquina que va primero y la que va después (están $\sqrt{x}$, $\ln x$, $1/x$ y $x^2-4$) y usa «Cambiar el orden» para intercambiarlas. Tres franjas sobre el eje muestran todos los $x$, los que sobreviven a la primera máquina y los que sobreviven a las dos. Arrastra la línea naranja para ver dónde se pierde un $x$ concreto.
>
> Arrastra la línea naranja sobre las franjas, o usa el deslizador. La franja de abajo es el dominio de la composición: lo que sobrevive a las dos etapas.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-3

## Descomponer: ver a sen(bx + c), e^(−x²) o |f(x)| como composiciones

Componer sirve para armar; descomponer sirve para entender. Delante de una fórmula complicada la pregunta útil es la de una calculadora: **¿qué le hago primero a $x$?** La respuesta, paso a paso, es la cadena.

*Diagrama: **Tres fórmulas descompuestas.** Cada fila lleva a $x$ por tres máquinas. Las dos primeras actúan sobre $x$ (en azul, «dentro»); la última, en rosa, es la función de afuera: $e^{(\cdot)}$, $\operatorname{sen}$ o $\lvert\cdot\rvert$.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-4))

Así, $e^{-x^2}$ es la composición de elevar al cuadrado, cambiar de signo y aplicar $e^x$; $\operatorname{sen}(3x+1)$ multiplica por 3, suma 1 y aplica el seno (con ángulos en radianes); y $\lvert x^2-4\rvert$ eleva, resta 4 y toma valor absoluto. En cada caso, la función de afuera es una del catálogo y lo de adentro es más simple que la fórmula entera.

Esto explica el [capítulo 3](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html). La familia $a\,f\bigl(b(x-c)\bigr)+d$ es una composición con dos máquinas lineales: una **dentro** de $f$, $x\mapsto b(x-c)$, y otra **fuera**, $t\mapsto at+d$. Lo que se hace fuera mueve la gráfica en vertical; lo que se hace dentro, en horizontal y al revés. Y $\lvert f(x)\rvert$ es simplemente $\lvert\cdot\rvert\circ f$: la máquina de valor absoluto puesta fuera de $f$, que dobla hacia arriba lo que estaba debajo del eje.

**Ejemplo 4.5** (dibujar $e^{-x^2}$ desde sus piezas). La cadena $x\to x^2\to-x^2\to e^{(\cdot)}$ da la gráfica sin tabla. En $x=0$ el interior vale $0$ y $e^0=1$: es el valor más alto, porque $-x^2\le0$ y $e^v\le1$ para $v\le0$. Como $x^2$ no distingue $x$ de $-x$, la gráfica es simétrica respecto del eje vertical. Al alejarse de $0$, $-x^2$ se hace muy negativo y $e^{-x^2}$ se acerca a $0$ por arriba, sin tocarlo. El resultado es la campana de la estadística, y se ha dibujado solo razonando sobre la cadena.

**Observación 4.6** (la descomposición no es única). $e^{-x^2}$ también es $e^{u}$ aplicada a $u=-x^2$ en un solo paso, y $\sqrt{x^2+1}$ puede verse como $\sqrt{\cdot}\circ(x^2+1)$ o con tres máquinas. Se descompone hasta que cada pieza sea una función conocida del catálogo; más allá no hace falta.

> **Laboratorio interactivo: Descompón la fórmula: aparece e^(−x²) o sen(3x + 1) y arrastra las piezas en orden hasta reconstruirla**
>
> Elige una fórmula y arrastra las piezas, una por una, a las casillas en el orden en que actúan sobre $x$. Cada pieza correcta se queda y la gráfica azul pasa a ser la de la cadena armada hasta ahí; la gris es la meta. Sobran dos piezas que no pertenecen a la fórmula, y el botón de pista dice cuál sigue.
>
> Arrastra cada pieza a la casilla que sigue, empezando por la que actúa primero sobre x (o toca la pieza y luego la casilla). Sobran dos piezas que no pertenecen a esta fórmula.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-4

## Funciones monótonas

Para invertir una función hay que saber si, a cada salida, le corresponde una sola entrada. La propiedad más cómoda para saberlo es que la función sea siempre «para arriba» o siempre «para abajo».

**Definición 4.7** (creciente, decreciente, monótona). Sea $f$ una función y $I$ un intervalo contenido en su dominio. Se dice que $f$ es:

- **creciente** (*increasing*) en $I$ si $x_1<x_2$ implica $f(x_1)\le f(x_2)$, y **estrictamente creciente** (*strictly increasing*) si implica $f(x_1)<f(x_2)$;
- **decreciente** (*decreasing*) en $I$ si $x_1<x_2$ implica $f(x_1)\ge f(x_2)$, y **estrictamente decreciente** si implica $f(x_1)>f(x_2)$;
- **monótona** (*monotone*) en $I$ si es creciente o decreciente.

La condición se exige para **todas** las parejas de $I$, no solo para algunas. Ejemplos: $x^3$ es estrictamente creciente en $\mathbb{R}$; $x^2$ es estrictamente decreciente en $(-\infty,0]$ y estrictamente creciente en $[0,\infty)$, y por eso no es monótona en $\mathbb{R}$; una tarifa con un tramo plano (una **meseta**, *plateau*) es creciente pero no estrictamente. Un **contraejemplo** (*counterexample*, un caso que muestra que una afirmación general es falsa) útil es $1/x$: baja en $(-\infty,0)$ y baja en $(0,\infty)$, pero no es decreciente en la unión, porque cualquier $x_1<0<x_2$ da $f(x_1)<0<f(x_2)$.

*Diagrama: **Cuatro comportamientos de una función entre dos puntos $x_1<x_2$.** De izquierda a derecha: $x^3$ (estrictamente creciente), $1/x$ para $x>0$ (estrictamente decreciente), una función con meseta (creciente, no estricta) y $x^2$ cerca del cero (no monótona: baja y luego sube).* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-5))

Probar que una función es estrictamente monótona es un cálculo con la definición. Por ejemplo, $x^3$: si $x_1<x_2$, entonces $x_2^3-x_1^3=(x_2-x_1)\bigl(x_1^2+x_1x_2+x_2^2\bigr)$, y el segundo factor es $(x_1+\tfrac{x_2}{2})^2+\tfrac34x_2^2$, que es positivo porque $x_1$ y $x_2$ no pueden ser ambos cero. En [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html) la derivada hará esto mucho más corto; aquí basta la definición.

**Proposición 4.8** (composición de monótonas). Si $f$ es monótona en $I$, $g$ es monótona en un intervalo que contiene a $f(I)$ y las dos son estrictas, entonces $g\circ f$ es estrictamente creciente si $f$ y $g$ tienen el mismo sentido, y estrictamente decreciente si tienen sentidos contrarios.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-comp-monotona).** Sea $x_1<x_2$ en $I$. Si $f$ es creciente, $f(x_1)<f(x_2)$; si es decreciente, $f(x_1)>f(x_2)$. Aplicar $g$ conserva la desigualdad si $g$ es creciente y la invierte si es decreciente. Se invierte una vez por cada «decreciente» entre las dos: ninguna o dos veces dejan el sentido creciente, una vez lo vuelve decreciente. $\blacksquare$

∎

Un uso inmediato: en $[0,\infty)$, $x^2$ crece, $-u$ decrece y $e^u$ crece; hay un solo cambio de sentido, así que $e^{-x^2}$ es estrictamente decreciente en $[0,\infty)$. Sin graficar nada.

> **Laboratorio interactivo: ¿Monótona? Arrastra dos puntos x₁ < x₂ sobre la gráfica y mira si f(x₁) < f(x₂) se sostiene en todo el intervalo**
>
> Elige una función y un intervalo y arrastra los dos puntos. La cuerda que los une es verde si $f(x_1)<f(x_2)$ y rosa si no. La lectura clasifica a $f$ en el intervalo, y los botones prueban 2 000 parejas al azar buscando una que rompa «creciente» o «decreciente»: un solo par basta para romperla. Prueba $x^3-3x$ en $[-3,3]$ y en $[1,3]$, y $1/x$ en $[-3,3]$.
>
> Arrastra los dos puntos naranjas sobre la curva (siempre dentro del intervalo sombreado, con x₁ a la izquierda de x₂). Los botones prueban 2 000 parejas al azar y, si hallan una que rompe la propiedad, la ponen en el tablero.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-5

## La inversa de una función real: inyectividad en un intervalo

Si cada salida de $f$ viene de una sola entrada, se puede «correr la máquina al revés»: dado $y$, encontrar el $x$ que lo produjo. Eso es lo que significa que $f$ sea **inyectiva** (*injective*), y en el [capítulo de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html) está definido para cualquier función, con la inversa como conjunto de pares. Para una función real hay una prueba visual: la **prueba de la recta horizontal** (*horizontal line test*). Es inyectiva si ninguna recta horizontal corta su gráfica más de una vez, como la recta vertical decide si una curva es una función.

*Diagrama: **La prueba de la recta horizontal con $x^2$.** En todo $\mathbb{R}$, la recta $y=2$ corta la parábola en dos puntos: no es inyectiva. Si se restringe a $[0,\infty)$ o a $(-\infty,0]$, la recta corta una sola vez.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-6))

La monótona estricta da la propiedad por una vía corta.

**Teorema 4.9** (estrictamente monótona implica inyectiva). Si $f$ es estrictamente monótona en un intervalo $I$, entonces $f$ es inyectiva en $I$.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-monotona-inyectiva).** Sean $x_1\ne x_2$ en $I$; se puede suponer $x_1<x_2$. Si $f$ es estrictamente creciente, $f(x_1)<f(x_2)$; si es estrictamente decreciente, $f(x_1)>f(x_2)$. En ambos casos $f(x_1)\ne f(x_2)$. $\blacksquare$

∎

El recíproco es falso en general: $1/x$ es inyectiva en $\mathbb{R}\setminus\{0\}$ y no es monótona en ese conjunto, que no es un intervalo (en cada intervalo donde está definida sí lo es, pero la unión no). Para funciones continuas en un intervalo sí es verdadero, por el teorema del valor intermedio de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html). Por eso, para buscar un intervalo donde invertir, se busca donde la gráfica sea monótona: entre dos cambios de sentido.

**Definición 4.10** (función inversa). Sea $f$ inyectiva en $I$. Su **inversa** (*inverse function*) $f^{-1}$ tiene como dominio el rango de $f$ en $I$, y a cada $y$ le asigna el único $x\in I$ con $f(x)=y$. Así,

$$
f^{-1}\bigl(f(x)\bigr)=x\ \text{ para } x\in I,\qquad f\bigl(f^{-1}(y)\bigr)=y\ \text{ para } y\in f(I).
$$

Cuidado con la notación: $f^{-1}$ **no** es $1/f$. Si $f(x)=2x+1$, $f^{-1}(x)=(x-1)/2$ mientras $1/f(x)=1/(2x+1)$. Y que una función sea inyectiva depende del intervalo: $x^2$ no lo es en $\mathbb{R}$, pero restringida a $[0,\infty)$ tiene como inversa a $\sqrt{x}$ (el [capítulo 5](https://aaramirez.github.io/mate-funciones/05-potencias-y-raices.html) lo retoma) y restringida a $(-\infty,0]$ tiene como inversa a $-\sqrt{x}$. La restricción elige la **rama** (*branch*) de la inversa. Para calcularla se despeja.

*Diagrama: **Receta para calcular $f^{-1}$.** Cuatro pasos sobre $f(x)=\frac{x+1}{x-2}$: escribir $y=f(x)$, despejar $x$, cambiar los nombres y revisar dominio, rango y una comprobación numérica.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-7))

**Ejemplo 4.11** (invertir una parábola en la rama correcta). Sea $f(x)=x^2-4x$ en $I=[2,\infty)$. Completando el cuadrado, $y=(x-2)^2-4$, y como $x\ge2$ se tiene $x-2=\sqrt{y+4}$, de donde $f^{-1}(y)=2+\sqrt{y+4}$. El rango de $f$ en $I$ es $[-4,\infty)$, que es el dominio de $f^{-1}$. En la rama $(-\infty,2]$ la inversa sería $2-\sqrt{y+4}$.

**Ejemplo 4.12** (una función, varias inversas). La gráfica de $f(x)=x^3-3x$ sube hasta $x=-1$ (donde vale $2$), baja hasta $x=1$ (donde vale $-2$) y vuelve a subir. Es estrictamente monótona en tres intervalos, $(-\infty,-1]$, $[-1,1]$ y $[1,\infty)$, y en cada uno tiene su propia inversa. La del tramo central tiene dominio $[-2,2]$, el rango de $f$ ahí. Para $y$ fuera de $[-2,2]$ la ecuación $f(x)=y$ tiene una sola solución real; para $y$ en $(-2,2)$, tres, una por rama; y para $y=\pm2$, dos (una de ellas doble). En el laboratorio de la sección siguiente, $x^3-3x$ es inyectiva en $[-1,1]$ y no lo es en $[-2,2]$.

Cuando se encadenan funciones, se deshacen en orden contrario, como los calcetines y los zapatos: se ponen calcetín y zapato, y se quitan zapato y calcetín.

**Proposición 4.13** (inversa de una composición). Si $f$ y $g$ son invertibles, entonces $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$.

**Demostración · [Proposición 4.13](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-inversa-comp).** Se calcula $(f^{-1}\circ g^{-1})\bigl((g\circ f)(x)\bigr)=f^{-1}\bigl(g^{-1}(g(f(x)))\bigr)=f^{-1}\bigl(f(x)\bigr)=x$, y de modo análogo $(g\circ f)\bigl((f^{-1}\circ g^{-1})(y)\bigr)=y$. $\blacksquare$

∎

*Diagrama: **Ida y vuelta.** Arriba, $f$ multiplica por 2 y $g$ suma 3: de 5 a 10 y a 13. Abajo, la vuelta usa primero la inversa de $g$ (resta 3) y después la de $f$ (divide entre 2): de 13 a 10 y a 5.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-8))

### Práctica (en la terminal): Componer, hallar dominios y despejar inversas con SymPy

Vas a componer funciones con `subs`, calcular el dominio de composiciones y pedirle a SymPy la inversa con `solve`, y a ver qué hace cuando la función no es inyectiva. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `funciones`: si ya la tienes, solo activa su entorno.

```
# Windows
mkdir $HOME\funciones
cd $HOME\funciones
python -m venv .venv
.venv\Scripts\activate
pip install sympy

# macOS y Linux
mkdir -p ~/funciones
cd ~/funciones
python3 -m venv .venv
source .venv/bin/activate
pip install sympy
```

1. Guarda este programa como `composicion.py` dentro de `funciones`.

```
"""Composición, dominio e inversa con SymPy.

Uso: python composicion.py
"""
from sympy import Eq, S, Symbol, exp, log, solve, sqrt, symbols
from sympy.calculus.util import continuous_domain

x, y = symbols("x y", real=True)

# 1. Componer es sustituir: g(f(x)) es g.subs(x, f)
f = 2 * x + 1
g = x**2
print("g(f(x)) =", g.subs(x, f))
print("f(g(x)) =", f.subs(x, g))
print("g(f(1)) =", g.subs(x, f).subs(x, 1), "  f(g(1)) =", f.subs(x, g).subs(x, 1))

# 2. El dominio de una composición depende del orden
print("dominio de sqrt(ln x):", continuous_domain(sqrt(log(x)), x, S.Reals))
print("dominio de ln(sqrt x):", continuous_domain(log(sqrt(x)), x, S.Reals))
print("dominio de exp(-x^2): ", continuous_domain(exp(-(x**2)), x, S.Reals))

# 3. La inversa se despeja con solve(Eq(y, f), x)
print("inversa de 2x+1:        ", solve(Eq(y, 2 * x + 1), x))
print("inversa de (x+1)/(x-2): ", solve(Eq(y, (x + 1) / (x - 2)), x))

# 4. Si f no es inyectiva, solve devuelve varias ramas; restringir x a x > 0 deja una
yp = Symbol("y", positive=True)
xp = Symbol("x", positive=True)
print("inversa de x^2:         ", solve(Eq(yp, x**2), x))
print("inversa de x^2, x > 0:  ", solve(Eq(yp, xp**2), xp))
print("x^3 - 3x = 0 en:        ", solve(Eq(0, x**3 - 3 * x), x), "(tres entradas, una salida)")

# 5. La inversa deshace a f: f_inv(f(x)) = x
inv_lin = solve(Eq(y, 2 * x + 1), x)[0]
print("f_inv(f(x)) =", inv_lin.subs(y, 2 * x + 1).simplify())
```

2. Córrelo:

```
# Windows
python composicion.py

# macOS y Linux
python3 composicion.py
```

En esta máquina, la salida fue:

```
g(f(x)) = (2*x + 1)**2
f(g(x)) = 2*x**2 + 1
g(f(1)) = 9   f(g(1)) = 3
dominio de sqrt(ln x): Interval(1, oo)
dominio de ln(sqrt x): Interval.open(0, oo)
dominio de exp(-x^2):  Reals
inversa de 2x+1:         [y/2 - 1/2]
inversa de (x+1)/(x-2):  [(2*y + 1)/(y - 1)]
inversa de x^2:          [-sqrt(y), sqrt(y)]
inversa de x^2, x > 0:   [sqrt(y)]
x^3 - 3x = 0 en:         [0, -sqrt(3), sqrt(3)] (tres entradas, una salida)
f_inv(f(x)) = x
```

**Qué observar:** el orden de la composición cambia la fórmula y el valor (9 frente a 3), y también el dominio: $\sqrt{\ln x}$ empieza en 1 y $\ln\sqrt{x}$ en 0, sin incluirlo, tal como en el ejemplo del texto. `solve` despeja las dos inversas lineal y racional de una vez. Con $x^2$ devuelve dos ramas, $\pm\sqrt{y}$, y deja una sola cuando se le dice que $x>0$: restringir el dominio es escoger una rama. La ecuación $x^3-3x=0$ tiene tres soluciones, una por cada vez que la recta horizontal $y=0$ corta la gráfica: ahí la función no es inyectiva.

## La gráfica de la inversa es la reflexión en y = x

Si el punto $(a,b)$ está en la gráfica de $f$, entonces $f(a)=b$ y por tanto $f^{-1}(b)=a$: el punto $(b,a)$ está en la gráfica de $f^{-1}$. Intercambiar las coordenadas es reflejar el punto en la recta $y=x$.

**Teorema 4.14** (la inversa es el reflejo). La gráfica de $f^{-1}$ es la reflexión de la gráfica de $f$ en la recta $y=x$.

**Demostración · [Teorema 4.14](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-reflejo).** Se tiene $(a,b)$ en la gráfica de $f$ si y solo si $b=f(a)$, y esto equivale a $a=f^{-1}(b)$, es decir, a que $(b,a)$ esté en la gráfica de $f^{-1}$. Falta ver que $(b,a)$ es el reflejo de $(a,b)$ en $y=x$: el punto medio $\bigl(\tfrac{a+b}2,\tfrac{a+b}2\bigr)$ está en la recta y el segmento tiene dirección $(b-a,\,a-b)$, perpendicular a $(1,1)$. $\blacksquare$

∎

*Diagrama: **El espejo $y=x$.** La rama $x\ge0$ de $x^2$ (azul) y su inversa $\sqrt{x}$ (rosa) son reflejos una de otra; el punto $(2,4)$ pasa a $(4,2)$. A la derecha, lo que se intercambia: las coordenadas de cada punto, y el dominio con el rango.* ([ver el diagrama](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-diagrama-9))

De este espejo salen varias consecuencias gratis. El dominio de $f^{-1}$ es el rango de $f$ y el rango de $f^{-1}$ es el dominio de $f$: si $f(x)=\sqrt{x-2}+1$ tiene dominio $[2,\infty)$ y rango $[1,\infty)$, su inversa $f^{-1}(x)=(x-1)^2+2$ vive en $[1,\infty)$ y devuelve valores en $[2,\infty)$. Los puntos que están sobre $y=x$ no se mueven. Y el espejo conserva el sentido de la monotonía.

**Corolario 4.15** (la inversa conserva la monotonía). Si $f$ es estrictamente creciente en $I$, $f^{-1}$ es estrictamente creciente en $f(I)$. Lo mismo vale con «decreciente».

**Demostración · [Corolario 4.15](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-cor-inversa-monotona).** Sean $y_1<y_2$ en $f(I)$, con $y_i=f(x_i)$. Si fuera $x_1\ge x_2$, al ser $f$ creciente se tendría $y_1\ge y_2$, contra lo supuesto. Luego $x_1<x_2$, es decir, $f^{-1}(y_1)<f^{-1}(y_2)$. $\blacksquare$

∎

La pareja que más se usará es $e^x$ y $\ln x$: son inversas, $\ln(e^x)=x$ para todo $x$ y $e^{\ln x}=x$ para $x>0$, y por eso la gráfica de $\ln$ es la de $e^x$ reflejada. El dominio de $\ln$, $(0,\infty)$, es el rango de $e^x$. Todo eso se estudia en el [capítulo 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html), y en los capítulos [9](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html) y [10](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html) se repite la misma idea con el seno y el arcoseno, que es una inversa de una rama del seno.

> **Laboratorio interactivo: El espejo y = x: dibuja una función, restríngela hasta que sea inyectiva y mira aparecer su inversa**
>
> Elige una función, y mueve los extremos $a$ y $b$ del intervalo. Si hay una recta horizontal que corta dos veces, el laboratorio la dibuja y el reflejo queda punteado: no es una función. Acorta el intervalo hasta que no haya cambio de sentido y el reflejo se vuelve la curva rosa de $f^{-1}$. El punto naranja y su reflejo muestran el intercambio de coordenadas.
>
> Arrastra los extremos azules a y b sobre el eje horizontal (o usa los deslizadores) y el punto naranja sobre la curva. El reflejo en la recta y = x aparece rosa cuando es una función y punteado cuando no lo es.
>
> Se usa en la página: https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#04-lab-2

## La inversa como conjunto de pares está en Lógica y conjuntos

Este capítulo trabaja con la gráfica y la fórmula. La versión de conjuntos, donde la inversa es el conjunto de pares con las coordenadas intercambiadas, la inyectividad vale para cualquier conjunto y no solo para los reales, y se distingue la inversa por la izquierda de la inversa por la derecha, está en el [capítulo 7 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html). Allí se demuestra que una función tiene inversa si y solo si es biyectiva; en la práctica real, eso se traduce en restringir el dominio a un intervalo donde sea inyectiva y tomar como codominio su rango.

> **En la práctica.** **Cadenas que se invierten.** Una conversión de unidades es una composición: de grados Celsius a Fahrenheit con $F=\tfrac95C+32$, y de vuelta con $C=\tfrac59(F-32)$, que es su inversa. Los lenguajes de programación tienen la composición en forma de «tuberías» (*pipelines*): un dato entra a una función, su salida entra a otra, y así. Cifrar y descifrar es una pareja función-inversa, y se deshace en orden contrario. Una red neuronal es una composición de capas, cada una una función simple; que el cálculo de una composición se haga capa por capa es lo que permite entrenarla, con la regla de la cadena de [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/temario.html). Y las escalas logarítmicas, como los decibeles, funcionan porque $\log_{10}$ y $10^x$ se deshacen entre sí.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Sean $f(x)=3x-2$ y $g(x)=x^2$. Halla $g\circ f$ y $f\circ g$, y calcula ambas en $x=2$.

**Pista.** Sustituye la fórmula de $f$ en el lugar de $x$ de $g$, y al revés.

**Solución.** $(g\circ f)(x)=(3x-2)^2$ y $(f\circ g)(x)=3x^2-2$. En $x=2$: $(g\circ f)(2)=16$ y $(f\circ g)(2)=10$.

**Ejercicio 4.2** ★☆☆. Halla el dominio de $h(x)=\ln(4-x^2)$ y el de $k(x)=\sqrt{1/(x-3)}$.

**Pista.** Para $h$, lo que entra a $\ln$ debe ser positivo. Para $k$, lo que entra a la raíz debe ser mayor o igual que 0, y además $x\ne3$.

**Solución.** $h$: $4-x^2>0$ si $-2<x<2$; dominio $(-2,2)$. $k$: $1/(x-3)\ge0$ exige $x-3>0$ (no puede ser $0$ porque no se divide entre 0); dominio $(3,\infty)$.

**Ejercicio 4.3** ★☆☆. Descompón en máquinas simples: $\sqrt{1-x^2}$, $\ln(1+x^2)$ y $(\operatorname{sen}x)^2$.

**Pista.** Pregúntate qué le haces primero a $x$ y escribe cada resultado intermedio.

**Solución.** $\sqrt{1-x^2}$: $x\to x^2\to1-x^2\to\sqrt{\cdot}$. $\ln(1+x^2)$: $x\to x^2\to1+x^2\to\ln$. $(\operatorname{sen}x)^2$: $x\to\operatorname{sen}x\to(\cdot)^2$.

**Ejercicio 4.4** ★★☆. Calcula la inversa de $f(x)=\dfrac{2x-1}{x+3}$ y da el dominio y el rango de $f$ y de $f^{-1}$.

**Pista.** Escribe $y(x+3)=2x-1$ y junta los términos con $x$.

**Solución.** $xy+3y=2x-1$ da $x(y-2)=-1-3y$, así que $f^{-1}(y)=\dfrac{3y+1}{2-y}$. $f$ tiene dominio $\mathbb{R}\setminus\{-3\}$ y rango $\mathbb{R}\setminus\{2\}$; $f^{-1}$, al revés: dominio $\mathbb{R}\setminus\{2\}$ y rango $\mathbb{R}\setminus\{-3\}$.

**Ejercicio 4.5** ★★☆. La función $f(x)=x^2-6x+5$ no es inyectiva en $\mathbb{R}$. Elige un intervalo que contenga a $x=5$ donde sí lo sea y calcula su inversa.

**Pista.** Completa el cuadrado para ver dónde está el vértice.

**Solución.** $f(x)=(x-3)^2-4$, con vértice en $x=3$. En $[3,\infty)$ es estrictamente creciente, así que es inyectiva. Despejando, $x=3+\sqrt{y+4}$: $f^{-1}(x)=3+\sqrt{x+4}$, con dominio $[-4,\infty)$.

**Ejercicio 4.6** ★★☆. Usa la [Proposición 4.8](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html#c04-comp-monotona) para decidir dónde crece y dónde decrece $h(x)=e^{-x^2}$, sin dibujarla. Después compáralo con la gráfica.

**Pista.** En $(-\infty,0]$, $x^2$ decrece. Cuenta cuántas máquinas decrecientes hay en la cadena.

**Solución.** En $[0,\infty)$: $x^2$ crece, $-u$ decrece, $e^u$ crece; un solo cambio, así que $h$ decrece. En $(-\infty,0]$: $x^2$ decrece, $-u$ decrece, $e^u$ crece; dos cambios, así que $h$ crece. La campana sube hasta $x=0$ y baja después.

**Ejercicio 4.7** ★★★. Demuestra que si $f$ es estrictamente decreciente en $I$, entonces $f^{-1}$ es estrictamente decreciente en $f(I)$.

**Pista.** Sigue la demostración del corolario del texto, cambiando el sentido de las desigualdades.

**Solución.** Sean $y_1<y_2$ en $f(I)$, con $y_i=f(x_i)$. Si fuera $x_1\le x_2$, por ser $f$ decreciente se tendría $y_1\ge y_2$, contra lo supuesto. Luego $x_1>x_2$, es decir, $f^{-1}(y_1)>f^{-1}(y_2)$.

**Ejercicio 4.8** ★★★. Halla todas las rectas $y=mx+n$ que son su propia inversa ($f^{-1}=f$) y explica qué dice la gráfica.

**Pista.** La inversa de $mx+n$ es $(x-n)/m$ (con $m\ne0$). Iguala sus coeficientes con los de $mx+n$.

**Solución.** Hace falta $\tfrac1m=m$ y $-\tfrac nm=n$. De la primera, $m=\pm1$. Con $m=1$, $-n=n$ da $n=0$: la recta $y=x$. Con $m=-1$, $n=n$ se cumple siempre: todas las rectas $y=-x+n$. Geométricamente, una gráfica es su propio reflejo en $y=x$ si es simétrica respecto de esa recta, y las rectas de pendiente $-1$ son perpendiculares a ella.

## Con la IA

### Prompt para la IA: Revisar mi descomposición

```
Te paso tres fórmulas y mi descomposición de cada una en máquinas simples, de adentro hacia afuera. No me des la respuesta: dime en cuál me equivoqué de orden, en cuál usé una pieza que no es del catálogo básico y en cuál el dominio de la composición cambia si simplifico antes.
```

### Prompt para la IA: Invertir sin trampa

```
Dame cinco funciones reales, mezclando las inyectivas y las que no lo son. Yo te digo en cuáles hay inversa y, si no la hay, en qué intervalo la restringiría. Después corrige mis respuestas con la prueba de la recta horizontal y pídeme comprobar $f^{-1}(f(x))=x$ en una de ellas.
```

## La idea clave

Componer es conectar máquinas: $(g\circ f)(x)=g(f(x))$, con $f$ primero. Funciona en los $x$ que $f$ acepta cuyo resultado $g$ también acepta, y no es conmutativa. Descomponer una fórmula es descubrir esa cadena, y de ella se deduce todo: el dominio, la monotonía y, en el capítulo 3, la gráfica. Una función estrictamente monótona en un intervalo es inyectiva, y por eso tiene inversa allí; la gráfica de la inversa es el reflejo de la de $f$ en la recta $y=x$, con el dominio y el rango intercambiados.

## Pruébate

### Pruébate

- **¿Qué significa $g\circ f$ y cuál de las dos máquinas actúa primero?**
  Respuesta: $(g\circ f)(x)=g(f(x))$: actúa primero $f$, y $g$ recibe su salida.
- **¿Cuál es el dominio de $\sqrt{x-3}$ visto como composición?**
  Respuesta: Los $x$ con $f(x)=x-3\ge0$, es decir, $[3,\infty)$.
- **¿Es $f^{-1}$ lo mismo que $1/f$?**
  Respuesta: No. $f^{-1}$ deshace a $f$; $1/f$ es el inverso multiplicativo del número $f(x)$.
- **¿Por qué $x^2$ no tiene inversa en $\mathbb{R}$ pero sí en $[0,\infty)$?**
  Respuesta: En $\mathbb{R}$ la recta $y=4$ la corta en $x=\pm2$: dos entradas para una salida. En $[0,\infty)$ es estrictamente creciente, y por tanto inyectiva.
- **Si $(3,7)$ está en la gráfica de $f$, ¿qué punto está en la de $f^{-1}$?**
  Respuesta: El $(7,3)$.
- **¿Cuál es la inversa de $g\circ f$?**
  Respuesta: $f^{-1}\circ g^{-1}$: se deshace en orden contrario.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de la función inversa del cálculo y qué condición sobre la derivada garantiza que una función tiene inversa cerca de un punto?
   Pista: busca «inverse function theorem one variable».
2. ¿Qué es la función $W$ de Lambert y por qué la inversa de $x\,e^x$ no se puede escribir con las funciones del catálogo?
   Pista: busca «Lambert W function».
3. ¿Por qué el cifrado ROT13 es una involución, es decir, una función que es su propia inversa?
   Pista: busca «ROT13 involution».
4. ¿Cómo se calcula la derivada de una composición y qué relación tiene con el entrenamiento de las redes neuronales?
   Pista: busca «chain rule backpropagation».
5. ¿Cómo se demuestra que una función continua e inyectiva en un intervalo es estrictamente monótona?
   Pista: busca «continuous injective function interval strictly monotone proof».

## Para saber más

### Para saber más

- [Function composition](https://en.wikipedia.org/wiki/Function_composition) · la composición, sus propiedades y su notación en distintos campos, en inglés
- [Inverse function](https://en.wikipedia.org/wiki/Inverse_function) · la inversa, la prueba de la recta horizontal y las inversas de funciones no inyectivas, en inglés
- [Funciones inversas, de Paul's Online Notes](https://tutorial.math.lamar.edu/Classes/Alg/InverseFunctions.aspx) · una introducción con ejemplos para despejar inversas, en inglés
- [Resolución de ecuaciones con SymPy](https://docs.sympy.org/latest/modules/solvers/solvers.html) · la documentación de solve que usa la práctica, en inglés
- [Dominio y continuidad con SymPy](https://docs.sympy.org/latest/modules/calculus/index.html) · la documentación de continuous_domain, en inglés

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
