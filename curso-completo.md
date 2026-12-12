# Matemática universitaria de competencia

> Preparación para el Putnam, la IMC y las competencias iberoamericanas interuniversitarias: las familias de problemas de cálculo, análisis, álgebra lineal, álgebra, teoría de números, probabilidad y combinatoria, con técnicas, problemas resueltos, simulacros con reloj y el trabajo del equipo de la universidad.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/matematica-universitaria-de-competencia/

---

# Tabla de contenido

*Los 15 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematica-universitaria-de-competencia/temario.html.

## Parte 1 · El concurso y el método

Cómo son las pruebas universitarias, cómo se califican y qué cambia frente a la olimpiada escolar.

### 01. Putnam, IMC e interuniversitarias: formato, reglas y puntaje

Doce problemas en dos sesiones de tres horas, diez puntos por problema y casi nada de crédito parcial.

- El Putnam: dos sesiones de tres horas, problemas A1 a A6 y B1 a B6
- Cómo se califica el Putnam: 10 puntos por problema y una distribución de notas muy concentrada en cero
- El equipo de la universidad en el Putnam: cómo se forma y cómo se calcula su puesto
- La IMC: dos días de cinco problemas y una delegación por universidad
- Las competencias iberoamericanas interuniversitarias (OIMU y CIIM)
- Qué áreas entran: análisis, álgebra lineal, álgebra, teoría de números, combinatoria, probabilidad y geometría
- Las herramientas del concursante para entrenar: SymPy, mpmath, GeoGebra y un cuaderno con LaTeX

**Laboratorios**

- El tablero de puntaje del Putnam: elige cuántos problemas resuelves completos y cuántos a medias y mira tu percentil sobre una distribución típica
- La posición del equipo: mueve los puntajes de tus integrantes y mira cómo cambia el puesto de la universidad

**Prácticas**

- Abre el archivo público del Putnam de Kiran Kedlaya, lee los doce problemas de un año reciente y clasifícalos por área sin resolverlos. Qué observar: qué áreas aparecen en A1 y B1 y cuáles en A6 y B6.

**La técnica que te llevas:** En el Putnam una solución completa vale todo y una a medias casi nada: elige pocos problemas y termínalos.

### 02. De la olimpiada a la universidad: atacar y redactar con rigor

Las mismas heurísticas con herramientas nuevas: límites, épsilons, matrices y la verificación numérica antes de demostrar.

- Qué cambia: menos geometría sintética, más análisis y álgebra lineal
- Las heurísticas de siempre con un giro: casos pequeños de n, matrices de 2×2 y funciones de prueba
- Explorar con computadora: calcular la integral con mpmath, el determinante con SymPy y la sucesión con 1000 términos
- El rigor que se exige: convergencia, intercambio de límites y existencia
- Redactar para el jurado: corto, completo y sin pasos de cálculo omitidos
- Errores típicos: intercambiar suma e integral sin justificar y confundir un valor numérico con una demostración
- Simulacro: un A1 y un B1 en 60 minutos

**Laboratorios**

- Un problema con pistas que se abren una a una, con el reloj que descuenta el tiempo de cada pista
- El laboratorio de conjeturas: escribe la expresión del enunciado, mira su valor numérico con 30 decimales y busca la constante con un identificador de números

**Prácticas**

- Toma un A1 del archivo público del Putnam, calcula numéricamente con mpmath lo que pide y después demuéstralo. Qué observar: si el valor numérico te sugirió una forma cerrada y qué parte de la demostración no podía darte.

**La técnica que te llevas:** Calcular numéricamente dice qué demostrar; la demostración es otra tarea y se escribe sin la computadora.

## Parte 2 · Análisis

Sucesiones, series, integrales, funciones y desigualdades: el cálculo de siempre usado como herramienta de demostración.

### 03. Problemas de sucesiones y límites

Sucesiones por recurrencia, límites que hay que adivinar y demostrar, y el orden de crecimiento.

- Cómo reconocerlo: «la sucesión definida por… converge?», «calcula el límite de…»
- Monotonía y acotación; puntos fijos y contracciones
- Stolz-Cesàro y el orden de crecimiento
- Comparación con una integral y desarrollos asintóticos
- Problemas resueltos de dificultad creciente
- Errores típicos: suponer que el límite existe antes de calcularlo
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- La telaraña de una recurrencia: elige la función y el valor inicial y mira los iterados acercarse o alejarse del punto fijo
- Orden de crecimiento: grafica a_n frente a candidatos como √n, log n o n^(1/3) y mira cuál se estabiliza al dividir

**Prácticas**

- Calcula en Python 10⁶ términos de una sucesión de un problema de la IMC del archivo público y divide entre candidatos de crecimiento. Qué observar: qué cociente se estabiliza y qué tan lento converge, lo que dice cuánto cuidado pedirá la demostración.

**La técnica que te llevas:** Para una sucesión, primero adivina el límite o el orden de crecimiento; después elige la herramienta que lo demuestra.

### 04. Problemas de series y sumas

Sumas finitas e infinitas con forma cerrada: telescopios, generatrices e intercambio de sumas.

- Cómo reconocerlo: «calcula la suma…», «¿converge la serie…?»
- Sumas telescópicas y fracciones parciales
- Intercambiar sumas dobles y sumar por diagonales
- Series de potencias y funciones generadoras como herramienta de cálculo
- Criterios de convergencia en versión de concurso
- Problemas resueltos de dificultad creciente
- Errores típicos: reordenar una serie que no converge absolutamente
- Simulacro: tres sumas en 90 minutos

**Laboratorios**

- Sumas parciales en vivo: escribe el término general y mira las sumas parciales, la cola y el candidato a forma cerrada
- El telescopio: descompón el término en fracciones parciales y mira cómo se cancelan los términos intermedios

**Prácticas**

- Evalúa con mpmath y su función `identify` una serie del archivo público del Putnam con 50 dígitos. Qué observar: la combinación de π, log 2 o ζ(3) que propone y cómo esa forma sugiere la técnica de la demostración.

**La técnica que te llevas:** Ante una suma con forma cerrada, busca lo que se cancela o la serie de potencias que la contiene.

### 05. Problemas de integrales con truco

Integrales que no se calculan por primitivas: simetrías, sustituciones que reflejan y derivar respecto a un parámetro.

- Cómo reconocerlo: una integral definida con límites simétricos o una primitiva que no existe en forma elemental
- La sustitución que refleja: x por a + b − x
- Simetrías y paridad
- Derivar bajo el signo integral respecto a un parámetro
- Integrales dobles: cambiar el orden y pasar a polares
- Problemas resueltos de dificultad creciente
- Errores típicos: derivar bajo la integral sin justificar y perder un signo en la sustitución
- Simulacro: tres integrales en 90 minutos

**Laboratorios**

- El espejo de la integral: dibuja f(x) y f(a + b − x) superpuestas y mira por qué su suma se integra fácil
- La integral con parámetro: mueve el parámetro, mira la curva I(t) y su derivada, y encuentra el valor que el problema pide

**Prácticas**

- Calcula numéricamente con SciPy una integral de un problema del Putnam y compárala con la forma cerrada que obtengas. Qué observar: el número de dígitos que coinciden y qué te dice una diferencia en el sexto decimal.

**La técnica que te llevas:** Si la primitiva no existe, busca la simetría: la integral sumada con su reflejo suele ser trivial.

### 06. Problemas de funciones continuas y derivables

Valor intermedio, Rolle y valor medio para demostrar existencia, y ecuaciones funcionales con continuidad.

- Cómo reconocerlo: «demuestra que existe c tal que…», «f es continua y cumple…»
- El teorema del valor intermedio y la función auxiliar que lo activa
- Rolle y el valor medio: cómo construir la función correcta
- Convexidad y la tangente que queda por debajo
- Ecuaciones funcionales con continuidad o derivabilidad (las de olimpiada están en Olimpiadas de matemáticas)
- Problemas resueltos de dificultad creciente
- Errores típicos: aplicar Rolle sin verificar las hipótesis en los extremos
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- La función auxiliar: propone g(x) a partir de f, mira su gráfica y verifica en qué puntos se anula para que Rolle aplique
- El valor medio en vivo: arrastra los extremos del intervalo y mira dónde la tangente es paralela a la secante

**Prácticas**

- Grafica en GeoGebra la función de un problema de existencia de la IMC del archivo público y prueba funciones auxiliares hasta que una tenga dos ceros. Qué observar: qué relación hay entre la auxiliar que funcionó y la conclusión del enunciado.

**La técnica que te llevas:** Para demostrar que existe un punto, construye la función auxiliar cuyo cero es ese punto.

### 07. Problemas de desigualdades analíticas

Desigualdades con integrales, derivadas y sumas infinitas: Jensen, Hölder, Young y Cauchy-Schwarz integral.

- Cómo reconocerlo: «demuestra que la integral de… es al menos…», funciones positivas con una restricción
- Cauchy-Schwarz y Hölder para integrales y series
- Jensen y la convexidad con pesos
- Comparar sumas con integrales
- Optimizar con cálculo: multiplicadores de Lagrange como herramienta de concurso
- Problemas resueltos de dificultad creciente
- Errores típicos: aplicar Jensen en el sentido equivocado y no comprobar el caso extremo
- Simulacro: dos desigualdades en 60 minutos

**Laboratorios**

- Busca la función extrema: dibuja una función con el ratón que cumpla la restricción y mira el valor de la integral frente a la cota
- Suma frente a integral: mueve n y mira los rectángulos por arriba y por abajo de la curva

**Prácticas**

- Busca numéricamente, con funciones de prueba en Python, el mínimo de un funcional de un problema de desigualdad del Putnam. Qué observar: la forma de la función que se acerca a la cota, que es la que debe alcanzar la igualdad.

**La técnica que te llevas:** En una desigualdad integral, la función que alcanza la igualdad dice qué desigualdad clásica usar.

## Parte 3 · Álgebra lineal y álgebra

Matrices, valores propios y estructuras finitas: el álgebra de los primeros años como herramienta para casi todo.

### 08. Problemas de matrices y determinantes

Determinantes de tamaño n con estructura, rango, traza y matrices con entradas enteras o módulo 2.

- Cómo reconocerlo: «calcula el determinante de la matriz n × n cuyas entradas son…», «demuestra que A es invertible»
- Determinantes con estructura: Vandermonde, circulantes y operaciones de filas
- Rango, traza y la relación entre ellos
- Paridad: calcular el determinante módulo 2
- Matrices de 2×2 como laboratorio de conjeturas
- Problemas resueltos de dificultad creciente
- Errores típicos: generalizar desde n = 2 sin revisar n = 3 y suponer que AB = BA
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- Determinantes de tamaño n: elige la regla de las entradas y mira el determinante para n de 1 a 10 junto a su factorización
- Operaciones de fila animadas: reduce la matriz paso a paso y mira cómo cambia el determinante en cada operación

**Prácticas**

- Calcula con SymPy el determinante de un problema de la IMC para n de 1 a 12 y conjetura la fórmula. Qué observar: la factorización de los valores, que suele delatar la estructura de la demostración.

**La técnica que te llevas:** Calcula los primeros casos, conjetura la fórmula y busca la operación de filas que la vuelve evidente.

### 09. Problemas de valores propios, polinomios y el método del álgebra lineal

Cayley-Hamilton, polinomios de matrices y la dimensión de un espacio como argumento combinatorio.

- Cómo reconocerlo: «A² = A», «Aⁿ = I», «demuestra que hay a lo sumo n conjuntos tales que…»
- Valores propios, polinomio característico y Cayley-Hamilton
- Polinomios de matrices y diagonalización como herramienta
- Polinomios reales y complejos: raíces, multiplicidad e interpolación en versión universitaria
- El método del álgebra lineal en combinatoria: vectores independientes que acotan un conteo
- Problemas resueltos de dificultad creciente
- Errores típicos: suponer que toda matriz es diagonalizable
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- Una matriz de 2×2 en el plano: mueve sus entradas, mira cómo transforma la cuadrícula y dónde están sus vectores propios
- La ciudad de los clubes: arma familias de conjuntos con reglas de paridad y mira cómo sus vectores nunca pasan de la dimensión

**Prácticas**

- Resuelve en el archivo público del Putnam un problema de cotas sobre familias de conjuntos con el método del álgebra lineal. Qué observar: qué espacio vectorial y qué producto interno elegiste, y por qué con otro cuerpo no funcionaba.

**La técnica que te llevas:** Si hay más vectores que la dimensión, son dependientes: un conteo puede acotarse con un rango.

### 10. Problemas de grupos, anillos y cuerpos finitos

La estructura escondida en el enunciado: una operación asociativa, un conjunto finito, los restos módulo p.

- Cómo reconocerlo: «una operación * cumple…», «sea G un grupo finito tal que…»
- Grupos: orden de un elemento, Lagrange y las consecuencias que más se usan
- Anillos y cuerpos finitos: los polinomios módulo p
- Simetrías y acciones: contar órbitas con el lema de Burnside
- Problemas resueltos de dificultad creciente
- Errores típicos: usar conmutatividad que el enunciado no da
- Simulacro: dos problemas en 60 minutos

**Laboratorios**

- La tabla de una operación: rellénala y el laboratorio revisa si es asociativa, si hay neutro e inversos, y marca lo que falla
- Burnside con collares: elige el número de cuentas y de colores y mira las órbitas agrupadas por rotación

**Prácticas**

- Busca por fuerza bruta en Python todas las operaciones en un conjunto de 3 elementos que cumplen la identidad de un problema de la IMC. Qué observar: qué estructura conocida aparece entre las soluciones.

**La técnica que te llevas:** Detrás de una operación con propiedades raras suele haber un grupo: encuéntralo y usa su orden.

## Parte 4 · Números, azar y combinatoria

Las áreas que comparte con la olimpiada, resueltas con las herramientas de la universidad.

### 11. Problemas de teoría de números con herramientas universitarias

Binomiales módulo p, el teorema de Lucas, sumas sobre restos y polinomios sobre cuerpos finitos.

- Cómo reconocerlo: binomiales y factoriales módulo un primo, sumas sobre todos los restos
- El teorema de Lucas y la valuación de un binomial (la base olímpica está en Olimpiadas de matemáticas)
- Sumas de potencias módulo p y raíces primitivas
- Polinomios sobre ℤ/pℤ como herramienta
- Problemas resueltos de dificultad creciente
- Errores típicos: olvidar p = 2 y confundir la congruencia módulo p con la de p²
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- El triángulo de Pascal módulo p: elige p y mira los fractales que aparecen y cómo Lucas los explica dígito a dígito
- Sumas de potencias: elige p y k y mira cuándo la suma de las k-ésimas potencias es cero módulo p

**Prácticas**

- Verifica en Python una afirmación de divisibilidad de un problema del Putnam para todos los primos menores que 1000. Qué observar: si hay primos excepcionales y qué los distingue.

**La técnica que te llevas:** Escribir en base p convierte un binomial módulo p en un producto de binomiales pequeños.

### 12. Problemas de probabilidad y esperanza

Probabilidad geométrica, linealidad de la esperanza y recurrencias de esperanza en procesos aleatorios.

- Cómo reconocerlo: «se eligen al azar…», «¿cuál es el valor esperado de…?»
- Probabilidad geométrica: puntos al azar en segmentos, cuadrados y circunferencias
- La linealidad de la esperanza y las variables indicadoras
- Recurrencias de esperanza: caminatas, urnas y el tiempo hasta un evento
- Simetría: el argumento que evita casi todas las cuentas
- Verificar con simulación: un Monte Carlo de diez líneas antes de demostrar
- Errores típicos: suponer independencia y confundir uniforme en el ángulo con uniforme en el área
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- Monte Carlo en vivo: escribe el experimento, corre un millón de repeticiones y mira la estimación acercarse a tu respuesta exacta
- Probabilidad geométrica: arrastra la región favorable en el cuadrado de posibilidades y mira su área

**Prácticas**

- Simula con NumPy un problema de probabilidad del archivo público del Putnam y compara con tu respuesta exacta. Qué observar: cuántas repeticiones hacen falta para distinguir tu respuesta de una equivocada cercana.

**La técnica que te llevas:** La esperanza de una suma es la suma de las esperanzas: parte la variable en indicadoras.

### 13. Problemas de combinatoria, grafos y juegos al estilo Putnam

Conteos con funciones generadoras, grafos y juegos que se resuelven con estructura y no con casos.

- Cómo reconocerlo: tableros de n × n, juegos de dos jugadores y conteos con parámetro
- Funciones generadoras como herramienta analítica
- Grafos: emparejamientos, coloraciones y ciclos con argumentos de álgebra lineal
- Juegos: análisis hacia atrás y estrategias de emparejamiento (las bases están en Olimpiadas de matemáticas)
- Problemas resueltos de dificultad creciente
- Errores típicos: resolver el caso n pequeño y presentarlo como general
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- El juego del Putnam: elige el tamaño del tablero y mira el mapa de posiciones ganadoras calculado hacia atrás
- Conteo con generatrices: arma el producto de series y mira aparecer en los coeficientes la sucesión que pedía el problema

**Prácticas**

- Programa la búsqueda exhaustiva de un problema de combinatoria del Putnam para n de 1 a 8 y busca la sucesión en la OEIS. Qué observar: si la OEIS reconoce la sucesión y qué fórmula o demostración sugiere.

**La técnica que te llevas:** Calcula los primeros valores, búscalos en la OEIS y usa lo que encuentres como pista, nunca como demostración.

## Parte 5 · Entrenamiento y día de prueba

El seminario de la universidad semana a semana y la estrategia para las seis horas del Putnam y los dos días de la IMC.

### 14. El seminario de resolución y el equipo de la universidad

Cómo se entrena un grupo universitario: problemas por área, exposiciones, banco compartido y roles.

- El calendario de la temporada: interuniversitaria, IMC y Putnam
- La sesión semanal: un tema, cinco problemas y una exposición por persona
- Repartir áreas en el equipo: quién es el fuerte en análisis, en álgebra y en combinatoria
- El banco compartido: problemas etiquetados por familia, técnica y año
- Escribir y corregir soluciones ajenas con el criterio del Putnam
- Las herramientas: un repositorio con LaTeX, un cuaderno de Jupyter con SymPy y un registro de tiempos

**Laboratorios**

- El planificador del seminario: marca el nivel del grupo por área y mira el plan de doce semanas con problemas del banco
- Corrige como el jurado: puntúa tres soluciones del mismo problema y compara con la regla de 10, 9, 8, 2, 1 y 0 puntos

**Prácticas**

- Arma con tu grupo un banco de 30 problemas del archivo público del Putnam, etiquetados por familia y técnica. Qué observar: qué familias se repiten en los A1, B1, A2 y B2 de los últimos veinte años.

**La técnica que te llevas:** Un seminario funciona cuando cada uno expone: explicar una solución obliga a entenderla completa.

### 15. Simulacros completos: el Putnam de seis horas y la IMC de dos días

Cómo repartir tres horas entre seis problemas, cuándo abandonar uno y cómo escribir para no perder puntos.

- La estrategia de tiempo: leer todo, elegir dos o tres problemas y poner límites
- Cuándo abandonar: la regla de los cuarenta minutos sin avance
- Escribir completo: por qué un 8 vale mucho más que dos 2
- La pausa entre sesiones y la segunda mañana de la IMC
- Revisar el examen: casos límite, hipótesis y la respuesta que se pidió
- Simulacro completo: un Putnam con reloj y corrección con las soluciones publicadas

**Laboratorios**

- El reloj del Putnam: corre las dos sesiones de tres horas, registra en qué problema estás y mira tu reparto del tiempo
- El tablero de estrategias: compara «A1 y B1 seguros», «tres problemas» y «todo a uno difícil» sobre cien simulacros y mira el puntaje esperado

**Prácticas**

- Haz un simulacro completo con un Putnam de hace al menos cinco años del archivo público, en dos sesiones de tres horas, y califícate con las soluciones de Kedlaya. Qué observar: cuántos puntos perdiste por soluciones incompletas que creías completas.

**La técnica que te llevas:** En el Putnam se gana con pocos problemas bien escritos: elige, pon límites y no dejes huecos.
