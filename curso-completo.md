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
