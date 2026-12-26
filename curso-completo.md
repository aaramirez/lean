# Lean: demostraciones que se compilan

> Aprender a escribir demostraciones que una computadora verifica: proposiciones como tipos, tácticas, cuantificadores, reescritura, inducción, conjuntos y funciones, la biblioteca Mathlib, límites, medida y probabilidad, categorías y un proyecto propio.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/lean/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El lenguaje

Qué revisa Lean, cómo se escribe una proposición y las dos formas de demostrarla: con un término o con tácticas.

### 01. Primer contacto: el editor, el panel y la primera demostración

Qué es un asistente de demostración, cómo se abre Lean sin instalar nada y cómo se lee lo que responde.

- Qué revisa Lean y qué no: el núcleo, el enunciado y los axiomas (la historia está en Lógica simbólica)
- Todo tiene un tipo: números, funciones, proposiciones y demostraciones
- El editor y el panel de metas: hipótesis arriba, lo que falta demostrar después de ⊢
- Preguntarle a Lean: #check, #eval y #print
- Leer un mensaje de error: qué esperaba y qué recibió
- Instalarlo: elan, el editor VS Code y la versión de cada proyecto

**Laboratorios**

- Anatomía de un teorema: toca cada parte de una línea de Lean (nombre, hipótesis, enunciado, demostración) y mira su lectura en español
- ¿Qué tipo tiene? Apuesta el tipo de cada expresión antes de ver la respuesta de #check
- El traductor: elige un enunciado en español y arma su versión en Lean con fichas
- Detective de errores: lee el mensaje, señala la palabra que lo causa y comprueba

**Prácticas**

- En el editor en línea de Lean, escribe el contrarrecíproco, cambia una hipótesis y vuelve a compilar. Qué observar: el mensaje dice qué tipo esperaba y cuál recibió.
- Instala Lean y crea un archivo con tu primer teorema. Qué observar: la versión que muestra lean --version y el archivo que la fija en un proyecto.

**La idea clave:** Lean no opina sobre si algo es interesante: solo comprueba que cada paso está justificado.

### 02. Proposiciones como tipos: demostrar es construir

Una demostración de P → Q es una función; una de P ∧ Q es un par. Los conectivos, escritos como programas.

- Una implicación es una función que convierte demostraciones
- La conjunción es un par y la disyunción es una elección con etiqueta
- Lo falso, la negación como función hacia lo falso y el absurdo
- La doble implicación: dos funciones
- El contrarrecíproco, el silogismo y los casos, demostrados con un término
- Lo que no se puede construir: el tercero excluido y la lógica clásica

**Laboratorios**

- La máquina de funciones: conecta demostraciones como piezas y construye P → R a partir de P → Q y Q → R
- Pares y etiquetas: arma una demostración de P ∧ Q → Q ∧ P moviendo las componentes
- Rellena el hueco: cada hueco muestra el tipo que falta; elige la pieza que encaja
- ¿Constructiva o clásica? Predice cuáles de ocho leyes lógicas se construyen sin axiomas y cuáles necesitan uno, y comprueba

**Prácticas**

- Demuestra con términos los días 1 a 6 del tomo 1, que no usan cuantificadores. Qué observar: #print axioms dice cuáles usan la lógica clásica.

**La idea clave:** Una proposición es un tipo y una demostración es un programa de ese tipo.

### 03. Tácticas: demostrar hablando con la meta

Las órdenes que transforman lo que falta demostrar: introducir, aplicar, separar, elegir y razonar por casos.

- Del término a la táctica: by y el estado de la demostración
- Introducir y cerrar: intro, exact y assumption
- Ir hacia atrás con apply y hacia adelante con have
- Separar y elegir: constructor, left, right y obtain
- Casos y absurdo: rcases, by_cases, by_contra y contradiction
- Estructurar: puntos, sangrías y nombres que se entienden

**Laboratorios**

- El panel de metas: aplica tácticas con botones y mira cambiar las hipótesis y la meta en cada paso
- ¿Atrás o adelante? Resuelve el mismo teorema con apply y con have y compara los árboles
- Papel y Lean en paralelo: avanza línea por línea en las dos demostraciones a la vez
- Ordena las líneas: una demostración desarmada que solo compila en el orden correcto

**Prácticas**

- Reescribe con tácticas tres demostraciones del capítulo anterior y pon el cursor al final de cada línea. Qué observar: qué hipótesis aparece y qué meta queda después de cada táctica.

**La idea clave:** Una táctica cambia la meta por otras más fáciles; la demostración termina cuando no quedan metas.

## Parte 2 · Las herramientas de todos los días

Cuantificadores, cálculos, inducción, conjuntos y funciones: lo que hace falta para las primeras 125 demostraciones.

### 04. Para todo y existe

Tomar un elemento arbitrario, dar un testigo y negar cuantificadores sin equivocarse.

- Para todo es una función: intro y especializar
- Existe es un testigo con su demostración
- Abrir un existe con obtain
- Negar cuantificadores: push_neg y lo que hace por dentro
- El orden importa: ∃∀ y ∀∃
- Existe un único: ∃!

**Laboratorios**

- El juego de los dos turnos: uno elige con ∀ y el otro responde con ∃; gana quien tiene estrategia
- Busca el testigo: propón un valor y mira si la condición se cumple
- Empuja la negación: predice cada paso de ¬∀∃ antes de verlo
- Cambiar el orden: una tabla de relaciones donde ∀∃ es verdadero y ∃∀ no

**Prácticas**

- Demuestra en Lean «Negar cuantificadores» y «El orden de los cuantificadores», del tomo 1. Qué observar: el recíproco falso se refuta dando un ejemplo concreto.

**La idea clave:** Para usar un «para todo» eliges tú; para usar un «existe» eligió otro.

### 05. Igualdad, reescritura y cálculo

Reemplazar iguales por iguales, encadenar pasos y dejar que Lean haga la aritmética.

- Iguales por definición: rfl
- Reescribir con rw, en los dos sentidos y en una hipótesis
- Cadenas de igualdades y desigualdades con calc
- Simplificar con simp sin perder el control: simp? y simp only
- La aritmética automática: norm_num, ring, omega y linarith, y qué resuelve cada una
- Pares, impares y divisores: los días 9 a 20 del tomo 1

**Laboratorios**

- Reescritura en vivo: elige una igualdad y mira qué parte de la expresión cambia
- La cadena rota: encuentra el eslabón de un calc que no se justifica
- ¿Qué táctica lo cierra? Clasifica metas entre ring, omega, linarith y norm_num
- Izquierda o derecha: resuelve una meta con el menor número de reescrituras

**Prácticas**

- Demuestra que el producto de dos impares es impar y que si n² es par, n es par. Qué observar: qué parte es una idea tuya y qué parte resuelve la aritmética automática.

**La idea clave:** La idea la pones tú; la cuenta se la dejas a una táctica que deja una demostración verificable.

### 06. Inducción y tipos inductivos

Los naturales, las listas y los árboles se definen igual, y por eso se demuestra sobre ellos igual.

- Los naturales como tipo inductivo: cero y sucesor
- Funciones por recursión y por qué terminan
- La táctica induction y la hipótesis de inducción
- Inducción fuerte y buen orden
- Listas y árboles: un caso por constructor
- Reglas como tipos inductivos: la inducción sobre derivaciones

**Laboratorios**

- ¿Termina? Decide si una función recursiva baja en cada llamada
- Fichas de dominó: quita el caso base o el paso y mira hasta dónde llega la demostración
- La suma de 1 a n en papel, en dibujo y en Lean, sincronizada
- Un caso por constructor: define un tipo y mira el principio de inducción que resulta

**Prácticas**

- Demuestra la suma de 1 a n, la suma geométrica y la desigualdad de Bernoulli. Qué observar: el paso inductivo usa la hipótesis de inducción exactamente una vez.

**La idea clave:** La forma de construir un objeto dicta la forma de demostrar sobre él.

### 07. Conjuntos, funciones y relaciones

Un conjunto es una propiedad; una igualdad de conjuntos se demuestra tomando un elemento.

- Un conjunto en Lean: una función a proposiciones
- Igualdades de conjuntos: ext y doble inclusión
- Familias, uniones e intersecciones
- Imagen e imagen inversa
- Inyectiva, sobreyectiva, biyectiva e inversa
- Relaciones de equivalencia y cocientes
- El teorema de Cantor en pocas líneas

**Laboratorios**

- Tomar un elemento: sigue un punto por las regiones de un diagrama de Venn mientras avanza la demostración
- Imagen e imagen inversa: arma una función con flechas y mira cuál respeta la intersección
- Bien definida o no: elige una función en las clases y busca dos representantes que la contradigan
- La diagonal de Cantor: propón una función de A en sus partes y mira el subconjunto que se escapa

**Prácticas**

- Demuestra De Morgan para familias, «la imagen inversa lo respeta todo» y Cantor. Qué observar: ext convierte cada igualdad de conjuntos en una equivalencia lógica.

**La idea clave:** Dos conjuntos son iguales si tienen los mismos elementos, y la demostración empieza siempre igual: sea x.

## Parte 3 · Mathlib

No empezar de cero: encontrar lo que ya está demostrado, entender cómo está organizado y usarlo en análisis y probabilidad.

### 08. Estructuras y clases: cómo se define un grupo

Reunir datos y propiedades en un solo objeto, y por qué un mismo teorema sirve para los enteros y las matrices.

- Estructuras: datos con sus propiedades
- Clases de tipos: cómo sabe Lean qué suma usar
- La jerarquía: del monoide al cuerpo ordenado
- Instancias: enseñarle a Lean un ejemplo nuevo
- Subtipos, coerciones y las flechas ↑
- Homomorfismos como estructuras

**Laboratorios**

- Sigue la instancia: mira la búsqueda que hace Lean para encontrar una suma
- La escalera algebraica: elige propiedades y mira qué estructura resulta y qué ejemplos la cumplen
- Llena la ficha: completa los campos de un monoide y mira cuál propiedad falla
- ¿De dónde vino esa flecha? Identifica las coerciones en una expresión

**Prácticas**

- Define un monoide de tres elementos y demuestra que su neutro es único. Qué observar: el teorema general de Mathlib se aplica sin cambios a tu ejemplo.

**La idea clave:** Se demuestra una vez para la estructura y sirve para todos sus ejemplos.

### 09. Buscar en Mathlib y trabajar con una IA

Cómo se llaman los teoremas, cómo encontrarlos y cómo revisar lo que propone un asistente.

- Crear un proyecto con Mathlib: lake, la versión fija y los archivos precompilados
- Cómo se nombran los teoremas: leer y adivinar un nombre
- Buscar desde el editor: exact?, apply? y rw?
- Buscar fuera: la documentación, Loogle y los buscadores por significado
- Leer un enunciado general de Mathlib sin asustarse
- Pedir ayuda a una IA y verificarla: enunciado correcto, sin sorry y sin axiomas nuevos

**Laboratorios**

- Adivina el nombre: arma el nombre de un teorema a partir de su enunciado
- El filtro de búsqueda: agrega condiciones a un patrón y mira cómo se reduce la lista
- Del enunciado general al caso: reemplaza cada variable hasta llegar a los números reales
- Auditoría: encuentra cuál de cuatro demostraciones que compilan demuestra otra cosa

**Prácticas**

- Busca en la documentación cinco teoremas del tomo 1. Qué observar: en qué hipótesis el enunciado de Mathlib es más general que el nuestro.
- Pide a una IA una demostración en Lean, compílala y revisa #print axioms. Qué observar: si el enunciado dice lo que querías.

**La idea clave:** Que compile garantiza la demostración; que el enunciado sea el correcto lo revisas tú.

### 10. Límites y análisis: de ε y N a los filtros

La definición de siempre escrita en Lean, y la idea con que Mathlib trata todos los límites a la vez.

- Los reales en Lean y su supremo
- La definición con ε y N, y las primeras demostraciones
- Desigualdades: gcongr, positivity y linarith
- Filtros: qué quiere decir «a partir de cierto momento»
- Tendsto: un solo límite para sucesiones, puntos e infinito
- Pasar de la versión con ε a la de Mathlib y volver
- Continuidad y derivada en Mathlib

**Laboratorios**

- El juego de ε y N: el rival elige ε y tú respondes con N
- La cadena de desigualdades: justifica cada paso de una cota
- Un filtro por dentro: elige qué conjuntos son «casi todo» y mira qué límite resulta
- Un límite, tres dibujos: sucesión, punto e infinito con la misma definición

**Prácticas**

- Demuestra con ε que el límite es único y el teorema del emparedado; después búscalos en Mathlib. Qué observar: cuánto más corta es la versión con filtros.

**La idea clave:** Un filtro dice qué cuenta como «casi todo», y con eso todos los límites son el mismo.

### 11. Medida y probabilidad en Mathlib

Cómo se escriben un espacio de probabilidad, una esperanza y un núcleo, y qué teoremas del tomo 1 ya están.

- Espacios medibles y medidas como estructuras y clases
- Funciones medibles y la táctica measurability
- «Casi en todas partes» es un filtro
- Dos integrales: con valores en [0, ∞] y la general
- Variables aleatorias, leyes e independencia
- Núcleos, esperanza condicional y martingalas
- Qué hay en Mathlib del tomo 1 y qué está en otros proyectos

**Laboratorios**

- De simples a medibles: mira la escalera que usa la inducción sobre funciones medibles
- ¿Qué hipótesis falta? Quita una condición de convergencia dominada y mira el contraejemplo
- Traduce el enunciado: une cada notación de probabilidad con su forma en Mathlib
- El mapa del tomo 1: elige un día y mira si su teorema está en Mathlib, en otro proyecto o por hacer

**Prácticas**

- Demuestra en Lean la desigualdad de Markov y compárala con la de Mathlib. Qué observar: dónde se usa que la función es medible.

**La idea clave:** La probabilidad en Lean es la del tomo 1: un espacio de medida de masa 1, escrito sin omitir ninguna hipótesis.

## Parte 4 · Proyectos

Usar Lean para algo propio: las categorías del tomo 2 y un teorema de principio a fin.

### 12. Categorías y mónadas en Lean

Las mónadas de dos maneras: como parte del lenguaje con que se programa y como objeto matemático en Mathlib.

- Categorías, funtores y transformaciones naturales en Mathlib
- Demostrar que un diagrama conmuta: reescrituras y la táctica aesop_cat
- Lean también es un lenguaje de programación: la notación do
- La mónada del azar finito, programada y demostrada
- La mónada de Giry en Mathlib
- Un lenguaje pequeño: sintaxis, tipos e inducción sobre las reglas
- Qué partes del tomo 2 no están formalizadas

**Laboratorios**

- Persigue el diagrama: elige qué camino reemplazar y mira la reescritura correspondiente
- Desarma un do: mira cada línea convertida en una operación de encadenar
- Las tres leyes: comprueba una mónada propuesta y encuentra la ley que falla
- Un árbol de tipos: construye la derivación de un término eligiendo reglas

**Prácticas**

- Define la mónada de las distribuciones finitas para un dado y una moneda, y demuestra una de sus leyes. Qué observar: la demostración es intercambiar dos sumas.

**La idea clave:** En Lean la mónada con que programas y la mónada que demuestras son la misma idea, escrita dos veces.

### 13. Un proyecto propio: formalizar un día de 365

Elegir un teorema, escribir el plano, llenar los huecos y dejarlo verificado y publicado.

- Elegir bien: tamaño, dependencias y qué hay en Mathlib
- El enunciado primero: probarlo con ejemplos antes de demostrarlo
- El plano: lemas con sorry y su grafo de dependencias
- Llenar los huecos y mantener la demostración legible
- Verificar todo en cada cambio: compilación automática en GitHub
- Actualizar la versión de Mathlib sin romper el proyecto
- Contribuir a Mathlib: qué se espera de un aporte

**Laboratorios**

- ¿El enunciado es el correcto? Encuentra el caso límite que lo vuelve trivial o falso
- Del papel al plano: marca en una demostración las frases que esconden un lema
- El plano: parte un teorema en lemas y mira cuáles se pueden hacer en paralelo
- Tablero del proyecto: cierra huecos y mira qué teoremas quedan verificados de verdad

**Prácticas**

- Formaliza un día de nivel 2 o 3 del tomo 1 con al menos tres lemas propios. Qué observar: al terminar, #print axioms no muestra sorryAx.

**La idea clave:** Una formalización se planifica como un programa: primero la forma, después los huecos.

---

# Primer contacto: el editor, el panel y la primera demostración

*En papel, una demostración convence a otra persona. En Lean convence a un programa que no acepta «es claro que». Este capítulo abre el editor sin instalar nada, escribe en papel y en Lean la misma demostración (el contrarrecíproco, el día 1 de 365 demostraciones), explica qué comprueba Lean y qué no, enseña a leer el panel de metas y los mensajes de error, y termina con la instalación en tu computadora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/01-primer-contacto.html.

El material de Matemática está en proceso de curado: puede tener errores.

Imagina un revisor que lee tu demostración línea por línea y que jamás se cansa, jamás se distrae y jamás acepta «es evidente» como justificación. Si todo está justificado, te dice «correcto»; si no, te señala la línea exacta y te cuenta qué esperaba y qué recibió. Ese revisor existe y es un programa: un **asistente de demostración** (*proof assistant*). El que usa este curso se llama **Lean**.

Se supone que ya hiciste algunas demostraciones a mano (por ejemplo, los primeros días de [365 demostraciones](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), o el curso [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/01-proposiciones-y-conectivos.html)). **No hace falta saber programar**: cada palabra de programación (función, tipo, compilar, biblioteca, terminal) se explica donde sale.

## Qué revisa Lean y qué no: el núcleo, el enunciado y los axiomas

La historia de los asistentes de demostración y el panorama de los que existen está en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html); aquí solo se usa uno.

### La primera demostración, en papel y en Lean

> **Imagínalo así.** Un árbitro de video. En el estadio, el público opina; el árbitro de video no opina: revisa la jugada cuadro por cuadro y dice si cumple la regla o no. No le importa si la jugada fue bonita ni si el equipo merecía ganar. Lean es ese árbitro: no juzga si un teorema es interesante, solo revisa que cada paso cumple las reglas de la lógica.

Empecemos por el día 1 de la galería de 365 demostraciones, el **contrarrecíproco** (*contrapositive*): si $P$ implica $Q$ y $Q$ es falso, entonces $P$ es falso. En papel:

**Ejemplo 1.1** (el contrarrecíproco, en papel). **Enunciado.** Si $P\Rightarrow Q$ y no vale $Q$, entonces no vale $P$.

**Demostración.** Supongamos que $P\Rightarrow Q$ y que no vale $Q$. Para probar que no vale $P$ supongamos, por el contrario, que vale $P$. Como $P\Rightarrow Q$, valdría $Q$. Pero no vale $Q$: contradicción. Luego no vale $P$.

**Observación 1.2** (La galería). **Día 1, el contrarrecíproco** (entra aquí; vuelve en el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html), escrito como un término, y en el [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html), con tácticas). En Lean se llama `dia001_contrarreciproco`.

La misma demostración en Lean es esta. Cada bloque de código del curso **compila** (*compile*: que Lean revise el archivo entero y diga si todo está justificado) de verdad: está comprobado con Lean 4.37.1.

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq (hpq hp)
```

Se lee línea por línea así:

- `theorem dia001_contrarreciproco` declara un **teorema** (*theorem*) y le pone nombre. El nombre es una etiqueta para citarlo después; no puede llevar espacios.
- `(P Q : Prop)` son los datos con que empieza el teorema: dos proposiciones cualesquiera, llamadas `P` y `Q`. `Prop` es el tipo de las proposiciones; la sección siguiente explica qué es un tipo.
- `: (P → Q) → ¬Q → ¬P` es el **enunciado** (*statement*): «si $P$ implica $Q$, entonces, si no vale $Q$, no vale $P$». La flecha `→` se lee «implica» y `¬` se lee «no».
- `:= by` dice «la demostración empieza aquí, y la voy a escribir con órdenes». Esas órdenes se llaman **tácticas** (*tactics*): son verbos que le dices a Lean.
- `intro hpq hnq hp` es la táctica «supongamos»: introduce tres suposiciones y les da nombre: `hpq` es «$P$ implica $Q$», `hnq` es «no vale $Q$» y `hp` es «vale $P$». Es el «supongamos, por el contrario, que vale $P$» del papel.
- `exact hnq (hpq hp)` dice «esto cierra lo que falta»: `hpq hp` es la demostración de $Q$ (aplicar «$P$ implica $Q$» a «vale $P$»), y `hnq` aplicado a ella da la contradicción.

*Diagrama: **La misma demostración en dos idiomas.** A la izquierda, cada frase del papel; a la derecha, la línea de Lean que la dice. Las flechas unen cada frase con su línea: «supongamos» es `intro`, y «luego es contradictorio» es el `exact` que usa `hnq` sobre `hpq hp`. El nombre de cada táctica va en verde; el enunciado, en azul.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-1))

> **Laboratorio interactivo: Anatomía de un teorema: toca cada parte de una línea de Lean y lee su significado en español**
>
> Elige uno de los tres teoremas y toca cada trozo del código: el nombre, los datos, el enunciado y la demostración. Debajo aparece qué papel juega ese trozo y cómo se lee en español. Cada parte tiene su color y su rótulo (el color nunca va solo). No es Lean: es un simulador para practicar la lectura; el Lean verdadero está en las prácticas.
>
> Toca cada trozo del código. Debajo aparece su nombre, su papel y su lectura en español.
>
> Se usa en la página: https://aaramirez.github.io/lean/01-primer-contacto.html#01-lab-1

### Qué comprueba Lean y qué no

Lean tiene en su centro una parte muy pequeña llamada **núcleo** (*kernel*). Todo lo demás (las tácticas, las búsquedas, la ayuda automática) son ayudantes que fabrican una demostración completa y se la entregan al núcleo, y este la revisa paso a paso desde cero. Si un ayudante se equivoca, el núcleo lo descubre: por eso se puede confiar en el resultado sin confiar en cada ayudante. Existen también verificadores externos, como [lean4checker](https://github.com/leanprover/lean4checker), que repiten la revisión.

Entonces, **qué garantiza** que Lean diga «correcto»: que la demostración que escribiste demuestra **el enunciado que escribiste**, usando solo las reglas de la lógica de Lean y los axiomas que se declaren. Y **qué no garantiza**: que el enunciado diga lo que tú querías. Un ejemplo claro: este teorema compila, pero su enunciado es inútil.

```
theorem todo_vale (P Q : Prop) (h : P) (hn : ¬P) : Q :=
  False.elim (hn h)
```

Dice «si $P$ vale y no vale $P$, entonces vale cualquier $Q$». Las hipótesis se contradicen, así que el teorema es cierto, pero vacío: de lo falso se sigue lo que sea. Lean lo acepta con razón. Si en un proyecto grande escribes mal una hipótesis y las hipótesis quedan contradictorias, Lean aceptará una demostración de cualquier cosa. **Revisar que el enunciado sea el correcto es trabajo tuyo.** Lo vas a repetir en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) (con las demostraciones que da una inteligencia artificial, IA, *artificial intelligence*) y en el [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html).

La tercera cosa son los **axiomas** (*axioms*): verdades que se aceptan sin demostrar. Lean usa unos pocos estándar; cualquier otro que se agregue queda registrado. La orden `#print axioms` los lista. Tres casos, con la salida real de Lean al lado de cada uno:

```
theorem dia006_absurdo (P : Prop) : (¬P → False) → P := by
  intro h
  by_contra hn
  exact h hn

#print axioms dia006_absurdo
```

```
'dia006_absurdo' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Estos tres son los axiomas estándar de Lean: `Classical.choice` es lo que hace falta para el razonamiento por contradicción en su forma clásica (el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) lo explica), `propext` dice que dos proposiciones equivalentes son iguales y `Quot.sound` es lo que permite los **cocientes** (*quotients*: identificar objetos que se consideran «el mismo»; el [cap. 7](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html)). Aceptarlos es lo normal. En cambio, un axioma que tú agregas aparece con su nombre:

```
axiom milagro : 1 = 2

theorem falso : 1 = 2 := milagro

#print axioms falso
```

```
'falso' depends on axioms: [milagro]
```

Aquí «demostramos» algo falso, y Lean lo acepta porque dijimos que `milagro` se acepta sin demostración. Pero `#print axioms` delata el truco: la lista contiene `milagro`. Por último, una demostración a medias deja una marca:

```
theorem a_medias (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  sorry
```

La palabra `sorry` significa «déjame esta parte para después». Lean compila, pero avisa con un mensaje amarillo (``declaration uses `sorry` ``) y `#print axioms a_medias` dice `depends on axioms: [sorryAx]`. Es una promesa sin cumplir, no una demostración.

*Diagrama: **Quién revisa qué.** Arriba, lo que pones tú: el enunciado (en azul) y la demostración. En medio, el núcleo de Lean, que revisa la demostración contra el enunciado. Abajo, tres respuestas posibles: «compila» (verde), «error» o `sorry` (con guiones) y la lista de axiomas que `#print axioms` entrega. A la derecha, con un recuadro punteado, lo que Lean no puede revisar: que el enunciado diga lo que querías.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-2))

### Cómo leer este curso: colores, laboratorios y versiones

Todas las figuras y los laboratorios usan la misma **leyenda de colores**. Aprenderla ahora ahorra explicaciones después:

*Diagrama: **La leyenda del curso.** Las hipótesis y el texto, en el color normal de la página. La meta (`⊢`) y el enunciado, en azul. La táctica o el paso que transforma, en naranja (la flecha), y su nombre en el código, en verde. Lo que está cerrado (`No quedan metas`) o compila, en verde. Un error, un `sorry` o un hueco, en naranja con línea de guiones. Lo que viene de Mathlib, en una caja con borde azul. El color nunca va solo: siempre lo acompaña una forma o un rótulo.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-3))

Tres avisos más sobre cómo leer el curso:

1. **Los laboratorios son simulaciones.** Corren en tu navegador y practican una idea (leer un teorema, apostar un tipo, armar un enunciado). Simulan el panel de Lean, pero no son Lean. El Lean verdadero está en las **prácticas** de cada capítulo.
2. **Todo el código se verificó con Lean 4.37.1 y Mathlib v4.37.1.** **Mathlib** es la gran **biblioteca** (*library*; un conjunto de teoremas y definiciones ya escritos que se pueden usar) de matemáticas de Lean, y se desarrolla en comunidad. El editor en línea puede traer otra versión, y alguna salida puede diferir en una palabra; no es un error tuyo.
3. **Cada archivo tuyo empieza con `import Mathlib`.** Esa línea le dice a Lean que cargue la biblioteca. Los bloques del curso no la repiten para ahorrar espacio, pero cada archivo que escribas va con ella en la primera línea. El editor en línea ([https://live.lean-lang.org/](https://live.lean-lang.org/)) ya trae Mathlib instalada y ya pone `import Mathlib` al abrirlo; si lo borras, vuelve a escribirla.

Los símbolos matemáticos se escriben con una barra invertida y una palabra; al pulsar espacio o tabulador, el editor los convierte:

| Escribe | Sale | Se lee |
|---|---|---|
| `\to` | → | implica |
| `\and` | ∧ | y |
| `\or` | ∨ | o |
| `\not` | ¬ | no |
| `\iff` | ↔ | si y solo si |
| `\forall` | ∀ | para todo |
| `\exists` | ∃ | existe |
| `\N` | ℕ | los naturales |
| `\mapsto` | ↦ | (para funciones) |
| `\<` y `\>` | ⟨ ⟩ | agrupar un par |

## Todo tiene un tipo: números, funciones, proposiciones y demostraciones

> **Imagínalo así.** Las etiquetas de un almacén. Un paquete etiquetado «frágil» se trata distinto de uno etiquetado «refrigerado»; nadie mete un helado en el estante de vidrio. En Lean, cada cosa lleva una etiqueta que dice qué clase de cosa es, y esa etiqueta se llama **tipo** (*type*). Con la etiqueta, Lean sabe qué se puede hacer con cada cosa: sumar dos números tiene sentido, sumar un número y una frase no.

La notación de Lean para decir «esto tiene este tipo» es el signo de dos puntos: `e : T` se lee «`e` es de tipo `T`». Ya apareció arriba sin decirlo: en `(P Q : Prop)`, el tipo de `P` es `Prop`. Algunos ejemplos:

- `12 : ℕ`: el número 12 es un **natural** (*natural number*; ℕ son los enteros no negativos: 0, 1, 2, …).
- `-7 : ℤ`: el número −7 es un **entero** (*integer*).
- `n : ℕ` dice que `n` es un natural cualquiera, y lo vas a ver en el panel de metas.
- Los **reales** (*real numbers*) se escriben `ℝ`, y los **racionales** (*rational numbers*, fracciones de enteros), `ℚ`.

Un tipo también puede describir una **función** (*function*): una regla que recibe algo y devuelve algo. El tipo `ℕ → ℕ` es el de las funciones que reciben un natural y devuelven un natural. La flecha de los tipos es la misma que la de «implica», y eso no es casualidad, como se ve enseguida.

Los tipos mismos tienen un tipo. Por ejemplo, `ℕ : Type`: `ℕ` es una cosa de la clase «tipo». Y las proposiciones también tienen su tipo, que es `Prop`:

- `P : Prop` dice que `P` es una **proposición** (*proposition*): un enunciado que puede ser verdadero o falso. Por ejemplo, `1 + 1 = 2 : Prop`.
- `h : P` dice que `h` es una **demostración** (*proof*) de `P`: un comprobante de que `P` vale.

Esta es la idea central de Lean y la que sostiene todo el curso: **una proposición es un tipo, y una demostración es un habitante de ese tipo**. Así como `12 : ℕ` dice «12 es un natural», `h : P` dice «`h` es una prueba de `P`». Por eso, para saber si Lean cree una demostración, le basta comprobar que el tipo de la demostración coincide con el enunciado, y eso es lo que hace el núcleo. A esta correspondencia entre lógica y programas se la llama **correspondencia de Curry-Howard** (*Curry-Howard correspondence*): la observaron Haskell Curry (1934 y 1958) y William Howard (1969; su texto se publicó en 1980). No todo tipo es una proposición: `ℕ` no lo es. El [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) la desarrolla.

*Diagrama: **Todo tiene un tipo.** Arriba, `Type` es la clase de los tipos. De ella cuelgan tres tipos: `ℕ` (con `12 : ℕ`), la función `ℕ → ℕ` (con `Nat.succ`) y `Prop` (con `P : Prop` y, debajo, `h : P`, una demostración). Cada flecha lee «es de tipo». La proposición `P` está en azul porque es un enunciado; la demostración `h` está en verde porque es lo que se construye.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-4))

Si en el panel de Lean ves `hp : P`, léelo como «tengo una demostración de $P$ y la llamé `hp`». Si ves `n : ℕ`, léelo como «tengo un natural cualquiera, `n`».

Para preguntarle a Lean cuál es el tipo de algo se usa la orden `#check`, que la sección 4 explica. Antes, a ver qué tan bien se te dan los tipos.

> **Laboratorio interactivo: ¿Qué tipo tiene? Apuesta el tipo de cada expresión antes de ver la respuesta de #check**
>
> Verás una expresión de Lean. Escoge, entre cuatro opciones, el tipo que crees que le asignará `#check`, y solo entonces pulsa «Comprobar con #check»: aparece la respuesta real de Lean (compilada con Lean 4.37.1) y tu marcador. Hay doce expresiones: números, funciones, proposiciones, parejas y demostraciones. No es Lean en vivo: es un simulador; el Lean verdadero está en las prácticas.
>
> Primero escoge una opción: la respuesta de Lean no aparece hasta que pulses «Comprobar con #check».
>
> Se usa en la página: https://aaramirez.github.io/lean/01-primer-contacto.html#01-lab-2

## El editor y el panel de metas: hipótesis arriba, lo que falta demostrar después de ⊢

> **Imagínalo así.** La lista de pendientes de un taller. En la parte de arriba están las herramientas y los materiales que ya tienes; abajo, escrito con claridad, el encargo que falta entregar. Cada vez que haces algo, el tablero se actualiza: cambia lo que tienes o lo que falta. El panel de metas de Lean es ese tablero.

Lean se escribe en un **editor** (*editor*), un programa para redactar texto con ayudas. Hay dos formas de empezar y las dos muestran lo mismo:

- **El editor en línea**, [https://live.lean-lang.org/](https://live.lean-lang.org/): sin instalar, sin registro y gratuito. A la izquierda escribes; a la derecha aparece el panel con lo que Lean piensa.
- **VS Code con la extensión «Lean 4»**, la que usan quienes escriben Lean a diario. La sección 6 la instala.

En los dos casos, al poner el cursor al final de una línea, el panel de la derecha muestra **el estado de la demostración en ese punto**. Es la herramienta principal para escribir Lean: en lugar de imaginar qué falta, lo lees.

El estado se llama **panel de metas** (*goal view*; en VS Code, *infoview*) y siempre tiene la misma forma:

```
P Q : Prop
hpq : P → Q
⊢ ¬Q → ¬P
```

Arriba del símbolo `⊢` (se lee «torniquete») están las **hipótesis** (*hypotheses*): lo que ya tienes, cada una con su nombre y su tipo. Después de `⊢` está la **meta** (*goal*): lo que falta demostrar. Demostrar es lograr que no quede ninguna meta; en ese momento el panel dice **«No quedan metas»**.

*Diagrama: **Anatomía del panel de metas.** Un panel con tres hipótesis arriba (`P Q : Prop`, `hpq : P → Q`, `hnq : ¬Q`) y la meta `⊢ ¬P` debajo de la línea. Un corchete a la izquierda de las hipótesis dice «lo que ya tengo»; otro a la izquierda de la meta dice «lo que falta». A la derecha, una nota: cada hipótesis es «nombre : tipo», y el tipo de una hipótesis es el enunciado que se supone.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-5))

Veamos ahora cómo se mueve el panel con la demostración del día 1. Cada fila de la tabla pone la frase del papel, la línea de Lean y lo que cambia en el panel después de esa línea (comprobado con `trace_state`, la orden que imprime el estado):

| Papel | Lean | Hipótesis que se suman | Meta (después de ⊢) |
|---|---|---|---|
| Hay que probar: si $P\Rightarrow Q$, entonces, si no vale $Q$, no vale $P$ | (antes de empezar) | `P Q : Prop` | `(P → Q) → ¬Q → ¬P` |
| Supongamos que $P\Rightarrow Q$ | `intro hpq` | `hpq : P → Q` | `¬Q → ¬P` |
| Supongamos que no vale $Q$ | `intro hnq` | `hnq : ¬Q` | `¬P` |
| Supongamos, por el contrario, que vale $P$ | `intro hp` | `hp : P` | `False` |
| Entonces valdría $Q$, y eso contradice que no vale $Q$ | `exact hnq (hpq hp)` | (ninguna) | No quedan metas |

Las hipótesis se acumulan: después de `intro hp` el panel muestra las cuatro (`P Q : Prop`, `hpq`, `hnq` y `hp`).

Dos cosas para notar. Primera: `intro` **mueve cosas de la meta a las hipótesis**: lo que estaba antes de la flecha pasa a ser una suposición con nombre. Segunda: la meta `¬P` («no vale $P$») se muestra al final como `False`, porque «no vale $P$» significa, por definición, «si vale $P$, entonces llegamos a una contradicción». La **contradicción** es `False` (*False*, la proposición que nunca tiene demostración). Esa lectura de `¬` se explica en el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html).

*Diagrama: **El panel en tres momentos.** Tres paneles en columna, unidos por flechas naranjas con el nombre de la táctica. «Al empezar» tiene `P Q : Prop` y la meta `(P → Q) → ¬Q → ¬P`. Una flecha con `intro hpq hnq hp` (las tres suposiciones de una vez, que la tabla de arriba separa paso a paso) lleva a «Después de intro», con las tres hipótesis nuevas resaltadas en verde y la meta `False`. Otra flecha con `exact hnq (hpq hp)` lleva a «Después de exact», que dice «No quedan metas» en verde.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-6))

Otro ejemplo, esta vez de un teorema con una hipótesis desde el comienzo. «Si valen $P$ y $Q$, entonces valen $Q$ y $P$» (la conjunción es conmutativa):

```
theorem conmuta_y (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  exact ⟨h.2, h.1⟩
```

| Papel | Lean | Hipótesis que se suman | Meta (después de ⊢) |
|---|---|---|---|
| Hay que probar: si valen $P$ y $Q$ juntas, entonces valen $Q$ y $P$ | (antes de empezar) | `P Q : Prop` | `P ∧ Q → Q ∧ P` |
| Supongamos que valen $P$ y $Q$ juntas | `intro h` | `h : P ∧ Q` | `Q ∧ P` |
| Entonces $Q$ vale (segunda parte de $h$) y $P$ vale (primera parte), y las dos juntas son lo que queremos | `exact ⟨h.2, h.1⟩` | (ninguna) | No quedan metas |

Aquí aparecen dos notaciones nuevas. `h.1` y `h.2` son la primera y la segunda parte de una demostración de «$P$ y $Q$» (`h.1 : P` y `h.2 : Q`). Y `⟨a, b⟩` arma una demostración de «y» a partir de una de cada lado. Se explican en el cap. 2; por ahora léelas como «la parte izquierda», «la parte derecha» y «las dos juntas».

> **Laboratorio interactivo: El traductor: elige un enunciado en español y arma su versión en Lean con fichas**
>
> Lee el enunciado en español y toca las fichas, en orden, para armar su versión en Lean. Si lo que armaste es el mismo enunciado (aunque esté escrito con otros paréntesis), el simulador lo confirma y te muestra la línea completa de `theorem`. Si es otro enunciado, te dice cómo se lee en español lo que armaste, para que veas la diferencia. Hay cinco enunciados, con fichas de más para distraer.
>
> Fichas disponibles (tócalas en orden; tocar una ficha de la línea la devuelve):
>
> Tu enunciado en Lean:
>
> Se usa en la página: https://aaramirez.github.io/lean/01-primer-contacto.html#01-lab-3

Un último elemento del panel que conviene conocer desde ya: cuando la demostración tiene varias partes, el panel muestra **varias metas**, una debajo de otra, cada una con su nombre (`case left`, `case right`). El [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html) enseña a recorrerlas.

## Preguntarle a Lean: #check, #eval y #print

Además de las demostraciones, Lean contesta preguntas. Las órdenes que empiezan con `#` no demuestran nada: **preguntan**. La respuesta aparece en el panel al poner el cursor en esa línea (o en la lista de mensajes). Son tres.

### `#check`: ¿qué tipo tiene?

`#check` responde el tipo de una expresión. Sobre el teorema del día 1:

```
#check dia001_contrarreciproco
#check @dia001_contrarreciproco
```

```
dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P
dia001_contrarreciproco : ∀ (P Q : Prop), (P → Q) → ¬Q → ¬P
```

La primera respuesta muestra el enunciado con los datos a la izquierda, como se escribió. La segunda (con `@`) muestra el tipo de todo el teorema como una sola cosa: «para toda pareja de proposiciones $P$ y $Q$, si $P$ implica $Q$ …». Es decir: **el enunciado de un teorema es su tipo**. Compruébalo con otras expresiones:

```
#check 12
#check Nat.le_refl
#check (1, 2)
```

```
12 : ℕ
Nat.le_refl (n : ℕ) : n ≤ n
(1, 2) : ℕ × ℕ
```

`ℕ × ℕ` es el tipo de las parejas de naturales (*product type*). Cuando no dices el tipo de un número, Lean elige `ℕ`. Si quieres otro, se lo pides: `(12 : ℤ)`. `Nat.le_refl` es un teorema de la biblioteca (que todo natural es menor o igual que él mismo) y el nombre lleva por delante su **espacio de nombres** (*namespace*), `Nat`, como si fuera su apellido.

### `#eval`: calcular

`#eval` (de *evaluate*) hace el cálculo y da el resultado:

```
#eval 2 + 2
#eval 7 / 2
#eval 2 - 3
#eval (7 : ℚ) / 2
#eval 2 ^ 100
#eval [1, 2, 3].map (· * 2)
```

```
4
3
0
7 / 2
1267650600228229401496703205376
[2, 4, 6]
```

Dos respuestas sorprenden y las dos tienen la misma causa: en los naturales, `7 / 2` es **división entera** (*integer division*: el cociente sin parte decimal; da 3) y `2 - 3` es una **resta que se detiene en cero** (da 0), porque 2 − 3 no es un natural. Si se quiere la división habitual, se cambia el tipo a `ℚ`, los racionales: `7 / 2`. Este detalle muerde después ([cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)). `#eval` calcula con programas; no sirve para demostrar enunciados con variables.

### `#print`: ¿cómo está definido?

`#print` muestra la definición de un nombre, y `#print axioms` (que ya usaste) la lista de axiomas de un teorema. Sobre el teorema del día 1, con las mismas definiciones de arriba:

```
#print dia001_contrarreciproco
#print axioms dia001_contrarreciproco
#print Not
```

```
theorem dia001_contrarreciproco : ∀ (P Q : Prop), (P → Q) → ¬Q → ¬P :=
fun P Q hpq hnq hp => hnq (hpq hp)
'dia001_contrarreciproco' does not depend on any axioms
@[implicit_reducible] def Not : Prop → Prop :=
fun a => a → False
```

Tres lecturas. Primera: lo que escribimos con tácticas (`intro`, `exact`) Lean lo guardó como una **función** (`fun P Q hpq hnq hp => …`): la demostración es, por dentro, un programa; el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) lo explica. (La palabra `fun` también se escribe con la flecha `↦`; en este curso se usa `↦`, y Lean al mostrar usa `=>`: es lo mismo.) Segunda: `does not depend on any axioms` dice que este teorema no usó ningún axioma. Tercera: `Not` es una definición, `¬P` significa `P → False`, justo lo que vimos en el panel.

> **En la práctica.** **Dónde vive esto hoy.** `#check`, `#eval` y `#print` son las tres preguntas que quien escribe Lean se hace a diario. Cuando recibes una demostración de otra persona (o de una IA), `#print axioms` es la primera comprobación. La [documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) muestra cada teorema con su enunciado, como lo daría `#check`.

## Leer un mensaje de error: qué esperaba y qué recibió

Los errores no son el fracaso: son el modo en que Lean te habla. Un error de Lean casi siempre dice dos cosas: **qué esperaba** y **qué recibió**. Leerlo con calma ahorra horas.

Un mensaje tiene siempre las mismas partes: la **posición** (línea y columna donde Lean se detuvo), el **tipo de problema** (`error` o `warning`, aviso) y el **texto**, que a menudo termina con el panel de metas tal como estaba. Veamos tres errores típicos. En todos, el código es el del día 1 con una pieza cambiada, y los mensajes son los reales de Lean 4.37.1 (sin la ruta del archivo).

**Error 1: se usó la hipótesis equivocada.**

```
theorem error_hipotesis (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq hp
```

```
error (línea 3, columna 12): Application type mismatch: The argument
  hp
has type
  P
but is expected to have type
  Q
in the application
  hnq hp
```

Se lee así: «en la aplicación `hnq hp`, el argumento `hp` tiene tipo `P`, pero se esperaba `Q`». Y claro: `hnq` es «no vale $Q$», que solo sabe recibir una demostración de $Q$. La corrección es pasarle `hpq hp`, que sí tiene tipo `Q`. La columna 12 señala justamente el `hp`.

**Error 2: la demostración se quedó corta.**

```
theorem error_meta_pendiente (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
```

```
error (línea 1, columna 65): unsolved goals
P Q : Prop
hpq : P → Q
hnq : ¬Q
hp : P
⊢ False
```

`unsolved goals` (metas sin resolver) dice que la demostración terminó y todavía queda algo por probar. Aquí el mensaje trae el panel de metas completo: falta demostrar `False`. La posición marca el `by` donde empezaba la demostración.

**Error 3: una táctica que no alcanza.**

```
theorem error_rfl (a b : ℕ) : a + b = b + a := by
  rfl
```

```
error (línea 2, columna 2): Tactic `rfl` failed: The left-hand side
  a + b
is not definitionally equal to the right-hand side
  b + a

a b : ℕ
⊢ a + b = b + a
```

`rfl` solo cierra igualdades que valen «por definición» (el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)), y `a + b = b + a` con variables no es una de ellas: es un teorema que hay que demostrar. El mensaje dice qué táctica falló y por qué: los dos lados no son idénticos por definición.

Y hay un tipo de mensaje que **no** es error:

```
warning: declaration uses `sorry`
```

Es el aviso de que hay un `sorry`: la demostración quedó incompleta.

Una regla práctica para muchos errores a la vez: **lee siempre el primero**. Los demás suelen ser consecuencia. Y un error de sintaxis (un paréntesis sin cerrar, por ejemplo) a veces se reporta **más adelante**, en la línea siguiente, porque Lean no se da cuenta hasta que algo ya no tiene sentido.

*Diagrama: **Cómo leer un error.** Un diagrama de flujo con cuatro pasos. 1: ¿hay varios errores? Lee solo el primero. 2: ¿qué dice la primera línea del mensaje? («Unknown identifier» es un nombre mal escrito; «type mismatch» es un tipo distinto del esperado; «unsolved goals» es que falta demostrar algo.) 3: mira la posición: la columna señala la palabra. 4: compara «qué esperaba» con «qué recibió» y corrige esa palabra o agrega la línea que falta. Del último paso una flecha vuelve a compilar.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-7))

> **Laboratorio interactivo: Detective de errores: lee el mensaje, señala la palabra que lo causa y comprueba**
>
> Cada caso muestra un trozo de código y el mensaje real que Lean dio al compilarlo. Toca la palabra que crees que causa el error (o el botón «Falta algo al final» si el problema es una línea que no está) y pulsa «Comprobar». El simulador te dice si acertaste, por qué Lean señala donde señala y cómo se corrige. Son seis casos. No es Lean en vivo: los mensajes se copiaron de compilaciones reales.
>
> Toca la palabra que crees que causa el error, o «Falta algo al final» si falta una línea. Después pulsa «Comprobar».
>
> Se usa en la página: https://aaramirez.github.io/lean/01-primer-contacto.html#01-lab-4

### Práctica (en el navegador): Escribir el contrarrecíproco en el editor en línea, cambiar una hipótesis y leer el error

1. Abre [https://live.lean-lang.org/](https://live.lean-lang.org/) en tu navegador. Borra lo que traiga el editor y pega el código siguiente. Si el editor ya trae `import Mathlib` arriba, déjalo y pega el código debajo; si lo borraste, escríbelo en la primera línea, como en cada archivo del curso.

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq (hpq hp)
```

2. Pon el cursor al final de cada línea y mira cómo cambia el panel de la derecha. Al final de la última debe decir «No quedan metas».
3. Ahora cambia el enunciado: pon una tercera proposición `R` y reemplaza `P → Q` por `P → R` (el resto igual):

```
theorem cambiado (P Q R : Prop) : (P → R) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq (hpq hp)
```

4. Espera a que el editor vuelva a compilar y lee el mensaje de error.

En una instalación de prueba (Lean 4.37.1) el mensaje fue este:

```
error: Application type mismatch: The argument
  hpq hp
has type
  R
but is expected to have type
  Q
in the application
  hnq (hpq hp)
```

**Qué observar:** el mensaje dice qué tipo esperaba (`Q`, porque `hnq` es «no vale $Q$») y cuál recibió (`R`, porque ahora `hpq hp` demuestra `R`). Esa pareja «esperaba / recibió» es la que hay que leer siempre. Cambia ahora `exact hnq (hpq hp)` por `sorry` y observa que el error desaparece pero aparece un aviso amarillo.

## Instalarlo: elan, el editor VS Code y la versión de cada proyecto

El editor en línea alcanza para todos los capítulos. Instalar Lean en tu computadora da algo más: archivos que guardas, proyectos y compilación automática. Hay cuatro piezas, y es bueno distinguirlas.

- **`elan`**: el instalador y administrador de versiones de Lean. Es lo primero que se instala.
- **`lean`**: el programa que lee un archivo y lo **compila**, como se dijo en la sección 1: lo revisa entero y comprueba que cada demostración es correcta.
- **`lake`**: el administrador de proyectos. Crea proyectos, descarga bibliotecas y compila todo en orden.
- **VS Code**: un editor de texto gratuito (*Visual Studio Code*) con una extensión oficial llamada «Lean 4» que muestra el panel de metas.

*Diagrama: **Las piezas de la instalación.** A la izquierda, `elan` (en un recuadro con borde azul porque es lo que se instala primero). De él salen dos flechas: una a `lean` (el compilador) y otra a `lake` (el administrador de proyectos). A la derecha, la carpeta de un proyecto con tres archivos: `lean-toolchain` (la versión de Lean, y es lo que `elan` lee para elegirla), `lakefile.toml` (la descripción del proyecto) y la carpeta con los archivos `.lean`. Abajo, VS Code con la extensión «Lean 4», conectado al proyecto.* ([ver el diagrama](https://aaramirez.github.io/lean/01-primer-contacto.html#01-diagrama-8))

La instalación se hace en la **terminal** (*terminal*: una ventana donde se escriben órdenes de texto; en Windows, PowerShell; en macOS y Linux, la aplicación «Terminal»). Las órdenes son estas, y vienen de la página oficial:

```
# Windows
curl.exe -O --location https://elan.lean-lang.org/elan-init.ps1
powershell -ExecutionPolicy Bypass -f elan-init.ps1
del elan-init.ps1

# macOS y Linux
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
```

Cuando el instalador pregunte, elige la opción `1` (instalación por defecto) y, al terminar, **cierra y abre la terminal** para que reconozca los programas nuevos. Después, instala VS Code desde [https://code.visualstudio.com/](https://code.visualstudio.com/) y, dentro, la extensión «Lean 4» (publicada por `leanprover`, que aparece al buscarla en la pestaña de extensiones). Las instrucciones oficiales están en [https://lean-lang.org/install/](https://lean-lang.org/install/).

### Práctica (en la terminal): Instalar Lean, comprobar la versión y crear tu primer proyecto con un teorema

1. Instala `elan` con los comandos de arriba. Cierra y abre la terminal y comprueba que quedó instalado:

```
lean --version
```

2. Crea un proyecto llamado `primeros` y entra en él.

```
lake new primeros
cd primeros
```

3. Mira qué creó `lake` y cuál es la versión de Lean que fija el proyecto.

```
# Windows
dir
type lean-toolchain

# macOS y Linux
ls
cat lean-toolchain
```

4. Compila el proyecto de ejemplo.

```
lake build
```

5. Crea el archivo `Primeros/Primero.lean` con tu primer teorema y compílalo. (Este proyecto todavía no tiene Mathlib, así que el archivo no lleva `import Mathlib`; el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) crea el proyecto con Mathlib.)

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq (hpq hp)

#print axioms dia001_contrarreciproco
```

Luego agrega la línea `import Primeros.Primero` al archivo `Primeros.lean` y vuelve a compilar:

```
lake build
```

En una instalación de prueba, `lean --version` imprimió lo siguiente (el nombre de la plataforma cambia en tu sistema):

```
Lean (version 4.37.1, x86_64-w64-windows-gnu, commit 6be762c4573d467cf3159beda61a8e74cc269a36, Release)
```

El archivo `lean-toolchain` del proyecto nuevo contiene una sola línea:

```
leanprover/lean4:v4.37.1
```

y `lake build` terminó con `Build completed successfully`. Abre la carpeta `primeros` en VS Code (menú «Abrir carpeta») y pon el cursor en el teorema: debe aparecer el panel de metas.

**Qué observar:** la versión que muestra `lean --version` y la que fija `lean-toolchain` en el proyecto deben coincidir: cada proyecto lleva su propia versión de Lean escrita en ese archivo, y `elan` descarga la que pide el proyecto. Por eso un proyecto escrito hoy se compila igual dentro de un año.

Lo que más importa de la instalación: **la versión de Lean es parte del proyecto**, no de tu computadora. Dos proyectos pueden usar versiones distintas y convivir, porque `elan` elige la correcta al entrar en cada carpeta. Con Mathlib, su versión también se fija ([cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) y [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html)).

## Ejercicios

**Ejercicio 1.1** ★☆☆. Escribe en Lean el enunciado «si valen $P$ y $Q$ juntas, entonces vale $P$» y demuéstralo con las dos tácticas del capítulo, `intro` y `exact`. (Una pista de lectura: la primera parte de una demostración `h : P ∧ Q` se escribe `h.1`; el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) lo explica.)

**Pista.** Después de `intro h`, el panel tiene `h : P ∧ Q` y la meta es `P`.

**Solución**

```
theorem ej1 (P Q : Prop) : P ∧ Q → P := by
  intro h
  exact h.1
```

**Ejercicio 1.2** ★☆☆. Sin ejecutarlo, ¿qué respuestas crees que dan `#eval (7 : ℤ) / 2` y `#eval (7 : ℚ) / 2`? Compruébalo en el editor en línea y explica la diferencia.

**Solución.** La primera da `3` y la segunda `7 / 2`. En `ℤ` la división es entera (el cociente sin parte decimal); en `ℚ` es la división de racionales y el resultado es el racional $7/2$.

```
#eval (7 : ℤ) / 2
#eval (7 : ℚ) / 2
```

**Ejercicio 1.3** ★★☆. Este código no compila. Sin ejecutarlo, di cuál es el error y cómo se corrige; después compruébalo.

```
theorem ej3 (P Q : Prop) (hp : P) : P ∧ Q := by
  exact ⟨hp⟩
```

**Pista.** Lean dice que la construcción `⟨…⟩` recibe pocos campos: mira cuántas partes tiene una demostración de «$P$ y $Q$».

**Solución.** Una demostración de `P ∧ Q` necesita dos partes (una de `P` y otra de `Q`) y aquí solo hay una; además, no hay manera de probar `Q` sin más hipótesis. Lean responde `Insufficient number of fields for ⟨...⟩ constructor: Constructor And.intro has 2 explicit field, but only 1 was provided`. El enunciado se corrige agregando una hipótesis `(hq : Q)` y escribiendo `⟨hp, hq⟩`:

```
theorem ej3 (P Q : Prop) (hp : P) (hq : Q) : P ∧ Q := by
  exact ⟨hp, hq⟩
```

**Ejercicio 1.4** ★★☆. Escribe un teorema que Lean acepte y que sea inútil: «si $P$ y no $P$ valen juntas, entonces $1 = 2$». Demuéstralo y comprueba con `#print axioms` que no usa ningún axioma. ¿Por qué Lean lo acepta si $1 = 2$ es falso?

**Pista.** Una hipótesis `h : P ∧ ¬P` tiene dos partes que se contradicen. `absurd` toma una demostración de `P` y una de `¬P` y da cualquier cosa.

**Solución**

```
theorem vacuo (P : Prop) (h : P ∧ ¬P) : 1 = 2 := absurd h.1 h.2

#print axioms vacuo
```

La respuesta es `'vacuo' does not depend on any axioms`. Lean lo acepta porque el teorema no dice que $1 = 2$ sea cierto: dice que **si** existiera una demostración de `P ∧ ¬P`, entonces lo sería. Como esa hipótesis nunca se cumple, el teorema es verdadero y vacío: es el caso de un enunciado correcto que no dice lo que alguien querría.

**Ejercicio 1.5** ★★★. Agrega al archivo el axioma `axiom mentira : 2 + 2 = 5`, demuestra con él que `2 + 2 = 5` y averigua, con una sola orden, qué axioma usaste. Después explica cómo se descubre que un teorema «demostrado» en un proyecto de otra persona descansa en un axioma agregado.

**Solución**

```
axiom mentira : 2 + 2 = 5

theorem cuatro_es_cinco : 2 + 2 = 5 := mentira

#print axioms cuatro_es_cinco
```

La respuesta es `'cuatro_es_cinco' depends on axioms: [mentira]`. En un proyecto ajeno se corre `#print axioms` sobre cada teorema importante: si aparece algo fuera de `propext`, `Classical.choice` y `Quot.sound`, o aparece `sorryAx`, hay una promesa sin cumplir o un axioma agregado.

## Con la IA

### Prompt para la IA: Explícame este mensaje de error de Lean

```
Pega aquí el código de tu teorema y el mensaje de error completo que da Lean. Explícame con palabras de un curso de lógica, sin jerga de programación, qué esperaba Lean y qué recibió, y cuál es la palabra o la línea que debo cambiar. No me des el código corregido: dime solo qué mirar para que lo corrija yo.
```

### Prompt para la IA: Ponme a prueba con tipos

```
Dame diez expresiones de Lean (números, funciones, proposiciones y demostraciones) y yo diré el tipo de cada una antes de que tú me lo des. Cuando me equivoque, explícame qué regla de la sección «Todo tiene un tipo» debí aplicar. Después pídeme que verifique tus respuestas con `#check` en el editor en línea.
```

## La idea clave

Lean no es un oráculo: es un revisor con memoria perfecta. Revisa que cada paso de la demostración tenga el tipo que debe tener, y la demostración entera es un objeto cuyo tipo es el enunciado. Lo que revisa tiene límites claros: no sabe si el enunciado es el que querías, y los axiomas agregados o los `sorry` se declaran con nombre. **Lean no opina sobre si algo es interesante: solo comprueba que cada paso está justificado.**

## Pruébate

### Pruébate

- **¿Qué le garantiza a un lector que Lean haya dicho «compila»?**
  Respuesta: Que la demostración demuestra el enunciado escrito, usando solo las reglas de Lean y los axiomas que `#print axioms` lista.
- **¿Qué NO garantiza que compile?**
  Respuesta: Que el enunciado diga lo que se quería decir: por ejemplo, un teorema con hipótesis contradictorias compila y no dice nada.
- **¿Qué significa `h : P`?**
  Respuesta: Que `h` es una demostración de la proposición `P` (un habitante del tipo `P`).
- **¿Qué hay antes y qué hay después de `⊢` en el panel de metas?**
  Respuesta: Antes, las hipótesis (lo que ya se tiene); después, la meta (lo que falta demostrar).
- **¿Qué hace `intro h` con la meta `A → B`?**
  Respuesta: Pasa `A` a las hipótesis con el nombre `h` y deja `B` como meta.
- **¿Cuál es la diferencia entre `#check`, `#eval` y `#print`?**
  Respuesta: `#check` da el tipo de una expresión, `#eval` calcula su valor y `#print` muestra su definición (o, con `axioms`, los axiomas de un teorema).
- **¿Dónde está la versión de Lean de un proyecto?**
  Respuesta: En su archivo `lean-toolchain`, que `elan` lee para descargar la versión correcta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué quiere decir `Type 1` y por qué `Type : Type 1` en lugar de `Type : Type`?
   Pista: busca «universe levels» y «Girard's paradox».
2. ¿Cómo logra el editor de Lean responder mientras escribes, línea por línea, sin esperar a que termines el archivo?
   Pista: busca «Language Server Protocol» y «Lean server».
3. ¿Qué es el cálculo de construcciones inductivas y qué papel tiene en el núcleo de Lean?
   Pista: busca «calculus of inductive constructions».
4. ¿Qué verificadores de demostraciones de Lean, escritos por otras personas y en otros lenguajes, existen, y en qué se diferencian sus núcleos del de Lean?
   Pista: busca «Lean kernel reimplementation» y «Lean type checker in Rust».
5. ¿Qué avisos de estilo (como «unused variable») da Lean aunque la demostración sea correcta, y quién los define?
   Pista: busca «Lean linter».

## Para saber más

### Para saber más

- [Instalar Lean](https://lean-lang.org/install/) · la guía oficial de instalación, con VS Code y la instalación manual con elan
- [Editor en línea de Lean](https://live.lean-lang.org/) · el editor del navegador de las prácticas, gratuito y sin registro
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) · el libro oficial sobre Lean como asistente de demostración, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · un libro de la comunidad que formaliza matemática de pregrado, en inglés
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · el juego para aprender a demostrar con los naturales, en inglés
- [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) · Lean como lenguaje de programación, en inglés
- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · todos los teoremas y definiciones de la biblioteca, en inglés
- [Foro de Lean en Zulip](https://leanprover.zulipchat.com/) · donde la comunidad responde dudas, en inglés
- [Correspondencia de Curry-Howard](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence) · la idea de que una demostración es un programa, en inglés

---

# Proposiciones como tipos: demostrar es construir

*En papel, «si P entonces Q» se demuestra suponiendo P y llegando a Q. En Lean esa frase es una función: recibe una demostración de P y entrega una de Q. Este capítulo escribe los conectivos (implicación, y, o, falso, negación, si y solo si) como programas pequeños, demuestra con ellos los días 1 a 6 del tomo 1 sin una sola táctica y descubre qué leyes no se pueden construir sin un axioma extra: el tercero excluido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una demostración en papel se parece a una receta: «supón que $P \to Q$ y que no vale $Q$; para ver que no vale $P$, supón $P$; entonces, por la primera hipótesis, vale $Q$; esto contradice la segunda». Cada frase usa algo que ya se tenía (una hipótesis) o fabrica algo nuevo a partir de lo que se tenía. Este capítulo toma esa observación al pie de la letra: **una demostración es algo que se construye**, y Lean comprueba que la construcción tiene la forma que el enunciado pide.

El ejemplo es el contrarrecíproco, el día 1 del tomo 1. El [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html) ya mostró que en Lean todo tiene un tipo: `2 : ℕ`, `P : Prop`, `h : P`. Aquí se usa el último renglón en serio: `h : P` dice «`h` es una demostración de `P`», así que demostrar es fabricar un objeto del tipo correcto, y cada conectivo dice cómo se fabrica el suyo.

> **Imagínalo así.** Una ventanilla de trámites. Quien trae el certificado de residencia (una demostración de $P$) recibe el comprobante de pago (una demostración de $Q$): la ventanilla **es** la demostración de «si $P$ entonces $Q$», porque convierte un papel en otro. Y dos ventanillas en fila (certificado a comprobante, comprobante a permiso) forman una ventanilla nueva de certificado a permiso.

**Observación 2.1** (La galería). **Día 1: el contrarrecíproco** (entró en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html)): `dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P`. Vuelve aquí en la sección 5 como un término, y en el [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html) con tácticas. Los días del curso son los de [365 demostraciones, tomo 1](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), en preparación.

A esta idea, «proposiciones como tipos, demostraciones como programas», se le llama **correspondencia de Curry-Howard** (*Curry-Howard correspondence*). El lógico Haskell Curry notó en 1934, y desarrolló en su libro de 1958 con Robert Feys, que los tipos de las funciones tienen la forma de las implicaciones; William Howard escribió en 1969 la versión para la deducción natural, que circuló como manuscrito y se publicó en 1980. Detrás está la lectura de Brouwer, Heyting y Kolmogorov: demostrar $P \to Q$ es dar un método que transforme demostraciones de $P$ en demostraciones de $Q$. La correspondencia no dice que **todo** tipo sea una proposición, sino que, para esta lógica, los dos mundos tienen la misma forma. El cálculo lambda en que se apoyan los tipos está en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html).

*Diagrama: **El diccionario de Curry-Howard.** A la izquierda, lo que se dice en lógica; a la derecha, su escritura en Lean. Una proposición es un tipo (`P : Prop`) y una demostración es un término de ese tipo (`h : P`). La **implicación** (*implication*) es una función, la **conjunción** (*conjunction*, el «y») un par, la **disyunción** (*disjunction*, el «o») una elección con etiqueta, lo falso un tipo sin demostraciones y la negación una función hacia lo falso.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-1))

**Todas las demostraciones de este capítulo son términos**: no usan la palabra `by` ni ninguna táctica (las tácticas arman el término por dentro y son del [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html)). Cada bloque se compiló con Lean 4.37.1 y Mathlib v4.37.1, y los mensajes que aparecen son los reales, en inglés tal como los da Lean.

Los símbolos se escriben en el editor con una barra invertida y un nombre, que se convierte en el símbolo al teclear un espacio: `\to` da →, `\mapsto` da ↦, `\and` da ∧, `\or` da ∨, `\not` da ¬, `\iff` da ↔, `\<` y `\>` dan ⟨ y ⟩.

## Una implicación es una función que convierte demostraciones

Un **teorema** (*theorem*) en Lean tiene cuatro partes: la palabra `theorem`, un nombre, los datos y el enunciado después de dos puntos, y la demostración después de `:=`. Para $P \to P$ ("si $P$, entonces $P$"):

```
theorem identidad (P : Prop) : P → P :=
  fun h ↦ h
```

`(P : Prop)` declara que `P` es una proposición cualquiera. El enunciado, `P → P`, es el **tipo**; lo que sigue a `:=` es un **término** (*term*) de ese tipo. Aquí es una **función anónima** (*anonymous function*) que se escribe `fun h ↦ h`: «dada una demostración `h`, devuelvo `h`». Se lee igual que en papel: «supongamos `h : P`; entonces `P` vale, por `h`».

**Observación 2.2** (fun x ↦ … y fun x => …). En Lean 4 una función anónima se puede escribir `fun x ↦ cuerpo` o `fun x => cuerpo`: son **exactamente lo mismo**, dos grafías del mismo símbolo. La flecha `=>` está en el teclado; la `↦` se teclea con `\mapsto` y se parece a la de las matemáticas. El curso usa siempre `↦`, y Mathlib también; si ves `=>` en un libro o un foro, léela igual. Varios argumentos se escriben juntos: `fun a b ↦ …` es `fun a ↦ fun b ↦ …`.

Lo mismo con la regla de aplicar una implicación (en lógica se llama *modus ponens*, «modo que afirma»): de $P \to Q$ y $P$ se obtiene $Q$.

```
theorem aplicar (P Q : Prop) : (P → Q) → P → Q :=
  fun f p ↦ f p
```

Tres cosas se leen aquí. Primero, la flecha agrupa hacia la derecha: `(P → Q) → P → Q` es una función de **dos** argumentos (una demostración de `P → Q` y una de `P`) que entrega una de `Q`, y `fun f p ↦ …` los introduce de una vez. Segundo, **aplicar** una función se escribe con un espacio, sin paréntesis: `f p`. Tercero, `f p` demuestra `Q` porque `f : P → Q` y `p : P`: Lean lo comprueba mirando solo los tipos.

Una demostración puede ignorar un dato. La que dice «si $P$, entonces ($Q$ implica $P$)» devuelve su primer argumento y deja el segundo sin usar; el guion bajo `_` en un argumento significa «no le pongo nombre»:

```
theorem constante (P Q : Prop) : P → Q → P :=
  fun p _ ↦ p
```

Lo importante es **qué se puede construir con qué**. De `f : P → Q` y `g : Q → R` sale una demostración de `P → R`: se recibe `p : P`, se la pasa por `f` y el resultado por `g`. Es la composición de funciones, la ventanilla de la analogía.

*Diagrama: **Dos ventanillas en fila.** Entra una demostración `p : P`; la primera máquina, `f : P → Q`, la convierte en una demostración de `Q`; la segunda, `g : Q → R`, la convierte en una de `R`. Lo que se construye es `g (f p)`, y la máquina completa, `fun p ↦ g (f p)`, es una demostración de `P → R`. Cada flecha solo se puede conectar con otra que empiece donde ella termina.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-2))

> **Laboratorio interactivo: La máquina de funciones: conecta demostraciones como piezas y construye P → R a partir de P → Q y Q → R**
>
> Elige un objetivo y empuja la demostración `p` por las máquinas disponibles, tocando cada una en el orden que quieras. Una máquina solo acepta lo que tiene su tipo de entrada: si no encaja, el mensaje es el que daría Lean. Cuando el tipo de la salida coincide con el que pide el objetivo, pulsa «Entregar»: el simulador comprueba el término `fun p ↦ …` y dice qué axiomas usa. Hay objetivos que no tienen solución con las piezas dadas. Es un panel simulado: el Lean verdadero está en la práctica de este capítulo.
>
> Se usa en la página: https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-lab-1

El laboratorio fija la **regla de las ventanillas**: una función solo se aplica a un argumento cuyo tipo coincide con su entrada. Es la regla que en papel se escribe «de $P \to Q$ y $P$ se obtiene $Q$». Por eso hay implicaciones que **no** se pueden construir con las piezas dadas (como $R \to P$ a partir de las dos máquinas): sin piezas que encajen, no hay demostración.

## La conjunción es un par y la disyunción es una elección con etiqueta

> **Imagínalo así.** Un formulario con **dos** casillas obligatorias, «nombre» y «cédula»: para entregarlo hay que llenar las dos, y quien lo recibe puede leer cualquiera. Eso es $P \land Q$: tener una demostración de $P$ **y** una de $Q$, juntas. Una disyunción $P \lor Q$ es otra cosa: un sobre cerrado con una etiqueta por fuera, «izquierda» o «derecha», y adentro una sola demostración. Quien lo abre mira primero la etiqueta; por eso quien quiere **usar** un sobre debe estar preparado para los dos casos.

Una demostración de `P ∧ Q` es un **par** (*pair*): se arma con los paréntesis angulares `⟨p, q⟩`, que Lean llama «constructor anónimo» (*anonymous constructor*), y se desarma con `.1` y `.2` (también se escribe `.left` y `.right`):

```
theorem conmuta_y (P Q : Prop) : P ∧ Q → Q ∧ P :=
  fun h ↦ ⟨h.2, h.1⟩
```

Línea por línea: `fun h ↦ …` supone `h : P ∧ Q`; `h.1` es la componente `P` y `h.2` la `Q`; `⟨h.2, h.1⟩` arma el par que `Q ∧ P` pide. En papel: «de $P \land Q$ saco $P$ y $Q$; con ellas armo $Q \land P$». También se puede abrir el par en el argumento, con un patrón: `fun ⟨p, q⟩ ↦ ⟨q, p⟩` es la misma demostración.

La disyunción tiene dos constructores, `Or.inl` (de *left*, «izquierda») y `Or.inr` (de *right*), cada uno con la etiqueta del lado que elige:

```
theorem desde_la_izquierda (P Q : Prop) : P → P ∨ Q :=
  fun p ↦ Or.inl p
```

Para **usar** una disyunción hay que cubrir los dos casos: `Or.elim h f g` recibe la disyunción `h : P ∨ Q`, una función `f` que sabe qué hacer si el sobre dice «izquierda» y otra `g` para «derecha», y entrega el resultado común. Lean muestra su tipo así (comando `#check` del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html)):

```
@Or.elim : ∀ {a b c : Prop}, a ∨ b → (a → c) → (b → c) → c
```

(Las llaves `{a b c : Prop}` quieren decir que Lean adivina esos tres datos solo; el `∀` se explica en el [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html).) Con eso, la conmutatividad de la disyunción:

```
theorem conmuta_o (P Q : Prop) : P ∨ Q → Q ∨ P :=
  fun h ↦ Or.elim h (fun p ↦ Or.inr p) (fun q ↦ Or.inl q)
```

Hay una forma más corta, `h.elim f g`, que es `Or.elim h f g` con la misma notación de punto de `h.1`.

Esta demostración se puede armar **con huecos** (*placeholders*). Un guion bajo `_` en lugar de un término le dice a Lean «aquí falta algo»: no compila, pero responde con lo que se tiene a la mano (el **contexto**, *context*) y lo que debe entregarse (después de `⊢`). Es el panel de metas que se verá con tácticas en el [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html), pero sin tácticas. Primero, con los dos casos sin definir:

```
example (P Q : Prop) : P ∨ Q → Q ∨ P :=
  fun h ↦ Or.elim h _ _
```

```
error: don't know how to synthesize placeholder for argument `right`
context:
P Q : Prop
h : P ∨ Q
⊢ Q → Q ∨ P

error: don't know how to synthesize placeholder for argument `left`
context:
P Q : Prop
h : P ∨ Q
⊢ P → Q ∨ P
```

Falta una función para cada caso. Con los cuerpos vacíos aparece el contexto de cada caso:

```
example (P Q : Prop) : P ∨ Q → Q ∨ P :=
  fun h ↦ Or.elim h (fun p ↦ _) (fun q ↦ _)
```

```
error: don't know how to synthesize placeholder
context:
P Q : Prop
h : P ∨ Q
q : Q
⊢ Q ∨ P

error: don't know how to synthesize placeholder
context:
P Q : Prop
h : P ∨ Q
p : P
⊢ Q ∨ P
```

Las dos demostraciones se leen en paralelo, con lo que Lean sabe después de cada línea:

| Paso en papel | Línea de Lean | Lo que Lean muestra |
|---|---|---|
| Supón $P \lor Q$ | `fun h ↦ …` | `h : P ∨ Q` ⊢ `Q ∨ P` |
| Veamos los dos casos | `Or.elim h _ _` | ⊢ `P → Q ∨ P` y ⊢ `Q → Q ∨ P` |
| Caso $P$: tengo `p` | `(fun p ↦ _)` | `p : P` ⊢ `Q ∨ P` |
| Entonces vale $Q \lor P$, por la derecha | `Or.inr p` | cerrado: `p : P` es lo que `Or.inr` pide |
| Caso $Q$: tengo `q`; vale por la izquierda | `(fun q ↦ Or.inl q)` | cerrado |

*Diagrama: **Un par y una elección con etiqueta.** A la izquierda, `h : P ∧ Q` es un par con dos compartimentos: `h.1 : P` y `h.2 : Q`, y se arma con `⟨p, q⟩`. A la derecha, `h : P ∨ Q` es un sobre con etiqueta (`inl` o `inr`) y una demostración dentro; para usarlo, `Or.elim` pide una función por cada etiqueta, y las dos deben entregar lo mismo.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-3))

> **Laboratorio interactivo: Pares y etiquetas: arma una demostración de P ∧ Q → Q ∧ P moviendo las componentes**
>
> Elige un enunciado y completa cada casilla del término con la pieza que encaja: las componentes de un par se toman con `h.1` y `h.2`, y una disyunción se arma con `Or.inl` o `Or.inr`. Cada casilla muestra el tipo que necesita. Cuando todas están llenas, el simulador comprueba el término completo. El enunciado de la conmutatividad del «y» es el primero; los otros pedidos mezclan pares y etiquetas. Panel simulado: el Lean verdadero está en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-lab-2

## Lo falso, la negación como función hacia lo falso y el absurdo

`False` es la proposición **sin demostraciones**: se declara como un tipo que no tiene ningún constructor (en la lista que Lean imprime con `#print False`, la lista de constructores está vacía). Por eso no hay manera de fabricar un término de `False` a partir de nada. Lo que sí se puede hacer es **usar** uno si alguien lo entregara: con un `False` en la mano, se puede construir cualquier cosa, porque no hay ningún caso que cubrir. La función que lo hace se llama `False.elim` y su tipo es:

```
@False.elim : {C : Sort u_1} → False → C
```

(`Sort u_1` es la manera de Lean de decir «cualquier tipo, también una proposición».) Es el **principio de explosión** (*ex falso quodlibet*, «de lo falso, lo que sea»).

> **Imagínalo así.** Un contrato con dos cláusulas que se contradicen: «la entrega es el lunes» y «la entrega nunca es el lunes». Si alguien lograra firmarlo, podría exigir cualquier cosa, porque de una contradicción se sigue todo. Pero un buen abogado se concentra en lo contrario: demuestra que las dos cláusulas no pueden firmarse a la vez. Eso es la negación.

La **negación** `¬P` (*negation*, se lee «no $P$») no es un símbolo nuevo: es una abreviatura de `P → False`. Lean lo muestra con `#print`:

```
@[implicit_reducible] def Not : Prop → Prop :=
fun a => a → False
```

Demostrar `¬P` es, entonces, dar una función que reciba una demostración de `P` y entregue `False`. Es **exactamente** lo que en papel se llama «supongamos $P$ y lleguemos a una contradicción». Y usar un `np : ¬P` es aplicarlo a una `p : P`, lo cual da `False`:

```
theorem no_falso : ¬False :=
  fun h ↦ h

theorem de_p_a_no_no (P : Prop) : P → ¬¬P :=
  fun p np ↦ np p
```

En la segunda, `¬¬P` es `(P → False) → False`; por eso la función toma dos argumentos: `p : P` y `np : ¬P`, y entrega `np p : False`. En papel: «si $P$ vale, no puede valer $\neg P$».

Con `False` y la negación se escriben los dos movimientos que tiene el absurdo. Uno es **llegar** a una contradicción: aplicar una negación a lo que niega. El otro es **salir** de ella: `False.elim`, o su versión con dos premisas, `absurd`, que de `a` y `¬a` entrega lo que se quiera. El tipo de `absurd` es:

```
@absurd : {a : Prop} → {b : Sort u_1} → a → ¬a → b
```

```
theorem no_contradiccion (P : Prop) : ¬(P ∧ ¬P) :=
  fun ⟨p, np⟩ ↦ np p

theorem explosion (P Q : Prop) : P → ¬P → Q :=
  fun p np ↦ absurd p np
```

La primera dice que una proposición y su negación no pueden valer juntas; la segunda es la explosión: si valen las dos, vale cualquier `Q`. La segunda también se escribe `fun p np ↦ (np p).elim`.

*Diagrama: **La negación y la explosión.** `¬P` es la función `P → False`. A la izquierda, una `np : ¬P` recibe una `p : P` y entrega un `False`. A la derecha, `False.elim` toma ese `False` y lo convierte en una demostración de cualquier proposición `Q`: ahí termina el absurdo. La caja con guiones es lo que no se puede fabricar sin ayuda: un término de `False` a partir de nada.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-4))

Si se intenta demostrar `False` sin más, el mensaje es:

```
example : False :=
  fun h ↦ h
```

```
error: Type mismatch
  fun h => h
has type
  ?m.1 → ?m.1
but is expected to have type
  False
```

Dice que `fun h ↦ h` es una función, y lo que se pidió no es una función sino un `False`. (El `?m.1` es un tipo que Lean no pudo averiguar.) Es la misma forma de mensaje que enseña a leer el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): lo que Lean esperaba y lo que recibió.

## La doble implicación: dos funciones

`P ↔ Q` («$P$ si y solo si $Q$») se define como un **par de funciones**: una de ida, `P → Q`, y una de vuelta, `Q → P`. Es una estructura con dos campos que Lean llama `Iff.mp` (*modus ponens*, la ida) e `Iff.mpr` (la vuelta, *mp reversed*):

```
structure Iff (a b : Prop) : Prop
number of parameters: 2
fields:
  Iff.mp : a → b
  Iff.mpr : b → a
constructor:
  Iff.intro {a b : Prop} (mp : a → b) (mpr : b → a) : a ↔ b
```

Como un par, se arma con `⟨ida, vuelta⟩` y se desarma con `.mp` y `.mpr` (o con `.1` y `.2`). Con eso se escribe el segundo día de la galería:

**Observación 2.3** (La galería). **Día 2: el si y solo si** (entra aquí): `dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P)`. Dice que `↔` y «las dos implicaciones» son lo mismo; la demostración es, casi, el recorrido de un par que se desarma y se vuelve a armar.

En papel: «($\Rightarrow$) si $P \leftrightarrow Q$, entonces tengo $P \to Q$ y tengo $Q \to P$, juntas. ($\Leftarrow$) si tengo las dos implicaciones, tengo la doble». En Lean:

```
theorem dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) :=
  ⟨fun h ↦ ⟨h.mp, h.mpr⟩, fun h ↦ ⟨h.1, h.2⟩⟩
```

Es un par de funciones: la primera recibe `h : P ↔ Q` y entrega `⟨h.mp, h.mpr⟩`; la segunda recibe `h : (P → Q) ∧ (Q → P)` y entrega `⟨h.1, h.2⟩`. Con huecos:

```
example (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) :=
  ⟨fun h ↦ ⟨h.mp, _⟩, fun h ↦ _⟩
```

```
error: don't know how to synthesize placeholder
context:
P Q : Prop
h : (P → Q) ∧ (Q → P)
⊢ P ↔ Q

error: don't know how to synthesize placeholder for argument `right`
context:
P Q : Prop
h : P ↔ Q
⊢ Q → P
```

Faltan la vuelta `Q → P` de la primera componente y la doble implicación entera de la segunda. En paralelo:

| Paso en papel | Línea de Lean | Lo que Lean muestra |
|---|---|---|
| ($\Rightarrow$) supón $P \leftrightarrow Q$ | `⟨fun h ↦ …, …⟩` | `h : P ↔ Q` ⊢ `(P → Q) ∧ (Q → P)` |
| tengo la ida | `h.mp` | cerrado: es una `P → Q` |
| tengo la vuelta | `h.mpr` | cerrado: es una `Q → P` |
| ($\Leftarrow$) supón las dos implicaciones | `fun h ↦ …` | `h : (P → Q) ∧ (Q → P)` ⊢ `P ↔ Q` |
| las junto | `⟨h.1, h.2⟩` | cerrado |

Una propiedad inmediata de este par de funciones es la simetría y la transitividad:

```
theorem simetria_iff (P Q : Prop) : (P ↔ Q) → (Q ↔ P) :=
  fun h ↦ ⟨h.mpr, h.mp⟩

theorem transitividad_iff (P Q R : Prop) : (P ↔ Q) → (Q ↔ R) → (P ↔ R) :=
  fun h g ↦ ⟨fun p ↦ g.mp (h.mp p), fun r ↦ h.mpr (g.mpr r)⟩
```

La primera cambia el orden de las dos funciones. La segunda compone las idas (`g.mp` después de `h.mp`) y las vueltas: el laboratorio de las ventanillas, dos veces.

Con esto ya están todos los conectivos. Cada uno tiene una manera de **construir** una demostración (**introducción**, *introduction*) y una de **usarla** (**eliminación**, *elimination*), y son la tabla que hay que tener a mano en el resto del curso:

*Diagrama: **Cómo se construye y cómo se usa cada conectivo.** Implicación: se construye con `fun x ↦ …` y se usa aplicándola, `f x`. Conjunción: se construye con `⟨a, b⟩` y se usa con `h.1` y `h.2`. Disyunción: se construye con `Or.inl a` u `Or.inr b` y se usa con `Or.elim h f g`. Si y solo si: se construye con `⟨ida, vuelta⟩` y se usa con `h.mp` y `h.mpr`. Negación: se construye como una implicación hacia `False` y se usa aplicándola. Lo falso: no tiene manera de construirse y se usa con `False.elim`.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-5))

## El contrarrecíproco, el silogismo y los casos, demostrados con un término

Ahora se pueden escribir, sin tácticas, los días 1, 3, 4 y 5: cada uno en papel y después en Lean.

**Observación 2.4** (La galería). **Días 3, 4 y 5** (entran aquí): el día 3 es De Morgan; en esta sección, la ley para la disyunción, `dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q`, y su compañera, para la conjunción, queda para la sección siguiente. El día 4 es el **silogismo** (*syllogism*: de $P \to Q$ y $Q \to R$ se concluye $P \to R$), `dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R`, y el día 5, la demostración por casos, `dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R)`.

### El día 1, otra vez

**En papel.** Se supone $P \to Q$ y $\neg Q$, y se quiere $\neg P$. Para eso se supone $P$ y se busca una contradicción. Por la primera hipótesis, de $P$ sale $Q$; pero $\neg Q$ dice que $Q$ lleva a una contradicción. Se llegó a `False`.

**En Lean**, con una sola línea:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  fun hpq hnq hp ↦ hnq (hpq hp)
```

Tres argumentos: `hpq : P → Q`, `hnq : ¬Q` y `hp : P` (el tercero sale de que `¬P` es `P → False`). El cuerpo se lee de adentro hacia afuera: `hpq hp` demuestra `Q`, y `hnq` aplicada a ella entrega `False`. Con un hueco en cada paso:

```
example (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  fun hpq hnq hp ↦ _
```

```
error: don't know how to synthesize placeholder
context:
P Q : Prop
hpq : P → Q
hnq : ¬Q
hp : P
⊢ False
```

```
example (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  fun hpq hnq hp ↦ hnq _
```

```
error: don't know how to synthesize placeholder
context:
P Q : Prop
hpq : P → Q
hnq : ¬Q
hp : P
⊢ Q
```

```
example (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  fun hpq hnq hp ↦ hnq (hpq _)
```

```
error: don't know how to synthesize placeholder
context:
P Q : Prop
hpq : P → Q
hnq : ¬Q
hp : P
⊢ P
```

En paralelo, con lo que cada línea deja en el panel:

| Paso en papel | Línea de Lean | Lo que Lean muestra |
|---|---|---|
| Supongo $P \to Q$, supongo $\neg Q$, supongo $P$ | `fun hpq hnq hp ↦ …` | `hpq : P → Q`, `hnq : ¬Q`, `hp : P` ⊢ `False` |
| Con $\neg Q$ basta tener $Q$ para llegar a lo falso | `hnq _` | las mismas hipótesis ⊢ `Q` |
| Con $P \to Q$ basta tener $P$ para tener $Q$ | `hnq (hpq _)` | las mismas hipótesis ⊢ `P` |
| Pero $P$ es la hipótesis | `hnq (hpq hp)` | cerrado: no queda ningún hueco |

*Diagrama: **Papel y Lean, línea por línea.** Tres columnas para el día 1: la frase en papel, el término que la escribe y el estado que muestra Lean con un hueco `_` en ese lugar. Cada paso cambia un solo detalle: el hueco baja de `False` a `Q` y a `P`, hasta que `hp` lo llena.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-6))

La misma demostración es un **árbol**:

*Diagrama: **El término como árbol.** La raíz es `fun hpq hnq hp ↦ …`, que entrega `¬P` (con las tres hipótesis a la vista). Su cuerpo es `hnq (…)`, de tipo `False`. Adentro, `hpq (…)` de tipo `Q`. Y la hoja es `hp`, de tipo `P`. Cada nodo cuelga del que lo usa, y el tipo de cada nodo es el que su padre pide.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-7))

> **Laboratorio interactivo: Rellena el hueco: cada hueco muestra el tipo que falta; elige la pieza que encaja**
>
> Elige un enunciado. El término empieza con un solo hueco. Tócalo para ver el contexto (lo que tienes) y la meta (el tipo que falta) y elige en el menú la pieza que quieres poner: una hipótesis, una función aplicada con huecos nuevos, un par o una etiqueta. Si la pieza no encaja, el mensaje es el que daría Lean y el hueco sigue ahí. Cuando no queda ningún hueco, el término se comprueba completo. Panel simulado: el Lean verdadero está en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-lab-3

Falta preguntarle a Lean qué axiomas usó. El comando `#print axioms` (del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html)) enumera los **axiomas** (*axioms*) de los que depende un teorema: las afirmaciones que Lean acepta sin demostrar. Para el día 1:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  fun hpq hnq hp ↦ hnq (hpq hp)

#print axioms dia001_contrarreciproco
```

```
'dia001_contrarreciproco' does not depend on any axioms
```

No depende de **ningún** axioma: se construyó solo con las reglas de arriba. En este curso eso es una demostración **constructiva** (*constructive*).

### Silogismo, De Morgan y casos

**El día 4 en papel.** Si $P \to Q$ y $Q \to R$, entonces $P \to R$: se supone $P$, se pasa a $Q$ y de ahí a $R$. En Lean es la composición de las dos ventanillas del laboratorio 1:

```
theorem dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R :=
  fun f g p ↦ g (f p)
```

**El día 3 (ley para la disyunción) en papel.** ($\Rightarrow$) Si $\neg(P \lor Q)$, entonces $\neg P$: si valiera $P$, valdría $P \lor Q$, y eso contradice la hipótesis; igual con $\neg Q$. ($\Leftarrow$) Si $\neg P$ y $\neg Q$, y suponemos $P \lor Q$, se hace por casos: en el caso $P$, $\neg P$ lo contradice; en el caso $Q$, $\neg Q$. Cada cuadro de papel es una línea de Lean:

```
theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q :=
  ⟨fun h ↦ ⟨fun p ↦ h (Or.inl p), fun q ↦ h (Or.inr q)⟩,
   fun h hpq ↦ Or.elim hpq (fun p ↦ h.1 p) (fun q ↦ h.2 q)⟩
```

La ida arma un par: dado `p`, `Or.inl p` pasa a la disyunción y se la entrega a `h`; la segunda componente hace lo mismo por el otro lado. La vuelta recibe `h : ¬P ∧ ¬Q` y `hpq : P ∨ Q` y abre la disyunción con `Or.elim`. En paralelo, para la vuelta:

| Paso en papel | Línea de Lean | Lo que Lean muestra |
|---|---|---|
| Supón $\neg P$ y $\neg Q$, y supón $P \lor Q$ | `fun h hpq ↦ …` | `h : ¬P ∧ ¬Q`, `hpq : P ∨ Q` ⊢ `False` |
| Por casos | `Or.elim hpq _ _` | ⊢ `P → False` y ⊢ `Q → False` |
| Si es $P$, contradice $\neg P$ | `fun p ↦ h.1 p` | `p : P` ⊢ `False`; `h.1 : ¬P` |
| Si es $Q$, contradice $\neg Q$ | `fun q ↦ h.2 q` | `q : Q` ⊢ `False`; `h.2 : ¬Q` |

**El día 5 en papel.** ($\Rightarrow$) Si $P \lor Q \to R$, entonces $P \to R$ (de $P$ se pasa a $P \lor Q$ y de ahí a $R$), y también $Q \to R$. ($\Leftarrow$) Con $P \to R$ y $Q \to R$ se demuestra $P \lor Q \to R$ por casos. En Lean:

```
theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) :=
  ⟨fun h ↦ ⟨fun p ↦ h (Or.inl p), fun q ↦ h (Or.inr q)⟩,
   fun h hpq ↦ Or.elim hpq h.1 h.2⟩
```

`h.1` y `h.2` ya tienen el tipo que `Or.elim` pide (`P → R` y `Q → R`), así que se pasan tal cual. Con `#print axioms`:

```
theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q :=
  ⟨fun h ↦ ⟨fun p ↦ h (Or.inl p), fun q ↦ h (Or.inr q)⟩,
   fun h hpq ↦ Or.elim hpq (fun p ↦ h.1 p) (fun q ↦ h.2 q)⟩

theorem dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R :=
  fun f g p ↦ g (f p)

theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) :=
  ⟨fun h ↦ ⟨fun p ↦ h (Or.inl p), fun q ↦ h (Or.inr q)⟩,
   fun h hpq ↦ Or.elim hpq h.1 h.2⟩

#print axioms dia003_de_morgan_o
#print axioms dia004_silogismo
#print axioms dia005_casos
```

```
'dia003_de_morgan_o' does not depend on any axioms
'dia004_silogismo' does not depend on any axioms
'dia005_casos' does not depend on any axioms
```

Los días 1 a 5 se construyen sin axiomas; lo demás se ve después.

## Lo que no se puede construir: el tercero excluido y la lógica clásica

Cada conectivo tiene un modo de construir y uno de usar. Pero hay leyes que en papel se usan sin pensarlo y que, escritas como tipos, **no tienen término**. Antes de ver cuáles, el laboratorio las pone a prueba.

> **Laboratorio interactivo: ¿Constructiva o clásica? Predice cuáles de ocho leyes lógicas se construyen sin axiomas y cuáles necesitan uno, y comprueba**
>
> Cada fila es una ley lógica sobre `P` y `Q`. Para cada una, apuesta si se puede escribir como un término **sin** axiomas («constructiva») o si hace falta uno de los axiomas de la lógica clásica. Cuando hayas elegido todas, pulsa «Comprobar»: el simulador muestra para cada ley el término que la demuestra, verifica que Lean lo aceptaría y da la salida de `#print axioms` de esa demostración. Tu puntaje cuenta aciertos; puedes reiniciar y cambiar la apuesta. Panel simulado: el Lean verdadero está en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-lab-4

Una demostración es **constructiva** (*constructive*) si usa solo las reglas de los conectivos de este capítulo: términos armados con `fun`, pares, `Or.inl` y `Or.inr`, y desarmados con aplicaciones, `.1`, `.2`, `Or.elim` y `False.elim`. En la lógica de Brouwer y Heyting (**lógica intuicionista**, *intuitionistic logic*) esas son todas las reglas. Una ley que necesita algo más es **clásica** (*classical*).

El «algo más» es una afirmación: **para toda proposición `P`, `P ∨ ¬P`** (el **tercero excluido**, *law of excluded middle*). Para construir ese término habría que elegir una etiqueta, `Or.inl` o `Or.inr`, y para elegirla hay que **saber** si `P` vale, sin conocer nada de `P`: ninguna regla de los conectivos decide. Que no exista un término de ese tipo se demuestra con modelos de la lógica intuicionista (los de Kripke, por ejemplo: mundos ordenados en que lo ya demostrado sigue valiendo, pero lo que falta puede decidirse después) en que esa fórmula no vale: no es falsa, es que no se deduce de las reglas. Lean la recibe como un **axioma**, `Classical.em`:

```
Classical.em : ∀ (p : Prop), p ∨ ¬p
```

(`em` es de *excluded middle*; el `∀` se estudia en el [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html).) De él sale también el absurdo clásico, `Classical.byContradiction`, con la forma del día 6:

**Observación 2.5** (La galería). **Día 6: el absurdo** (entra aquí): `dia006_absurdo (P : Prop) : (¬P → False) → P`. Es la demostración por contradicción que se hace en papel: «supongamos $\neg P$ y lleguemos a una contradicción; entonces $P$». Y la ley de De Morgan que faltaba del día 3, `dia003_de_morgan_y (P Q : Prop) : ¬(P ∧ Q) ↔ ¬P ∨ ¬Q`, que se demuestra completa en esta sección.

```
theorem dia006_absurdo (P : Prop) : (¬P → False) → P :=
  fun h ↦ Classical.byContradiction h

#print axioms dia006_absurdo
```

```
'dia006_absurdo' depends on axioms: [propext, Classical.choice, Quot.sound]
```

La novedad es `Classical.byContradiction`, de tipo `(¬p → False) → p`, y Lean registra tres axiomas. Hay que leerlos con cuidado:

- `Classical.choice` es el axioma de elección: «de un conjunto no vacío se puede sacar un elemento» (más en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)). Con él se prueba `Classical.em`, y es el que **delata** a la lógica clásica.
- `propext` es la **extensionalidad de proposiciones** (*propositional extensionality*): dos proposiciones equivalentes son iguales. Aparece al probar `Classical.em`, pero también en demostraciones nada clásicas.
- `Quot.sound` es el axioma de los cocientes; lo estudia el [cap. 7](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html).

Un resultado de la biblioteca que dice que $P \land \text{True}$ es igual a $P$, claramente constructivo:

```
#print axioms and_true
```

```
'and_true' depends on axioms: [propext]
```

Depende de `propext` y no de `Classical.choice`. **La señal de la lógica clásica es `Classical.choice`, no `propext`**: muchas tácticas (como `simp`, del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)) usan `propext` por dentro aunque el razonamiento sea constructivo. Si `#print axioms` menciona `Classical.choice`, hubo tercero excluido, o una ley equivalente, en algún lugar.

Ahora, la ley de De Morgan que faltaba. **En papel**: si $\neg(P \land Q)$, entonces $\neg P \lor \neg Q$. Se mira $P$: si vale, $Q$ no puede valer (valdría $P \land Q$), así que vale $\neg Q$; si no vale, vale $\neg P$. «Se mira $P$: vale o no vale» es el tercero excluido. En Lean, con `Classical.em P` como elección con etiqueta:

```
theorem dia003_de_morgan_y (P Q : Prop) : ¬(P ∧ Q) ↔ ¬P ∨ ¬Q :=
  ⟨fun h ↦ Or.elim (Classical.em P)
    (fun p ↦ Or.inr (fun q ↦ h ⟨p, q⟩))
    (fun np ↦ Or.inl np),
   fun h ⟨p, q⟩ ↦ Or.elim h (fun np ↦ np p) (fun nq ↦ nq q)⟩

#print axioms dia003_de_morgan_y
```

```
'dia003_de_morgan_y' depends on axioms: [propext, Classical.choice, Quot.sound]
```

La ida usa `Classical.em P`: en cada caso elige un lado de la conclusión, la elección con etiqueta que no se puede hacer sin saber si vale `P`. La vuelta es constructiva: separada como teorema propio, `#print axioms` dice «does not depend on any axioms». El axioma lo trae solo la ida.

El laboratorio muestra el patrón. Las leyes que usan un «no» que se tiene (como `¬P ∨ ¬Q → ¬(P ∧ Q)`) se construyen. Las que **extraen** información de un «no» (pasar de `¬(P ∧ Q)` a una de las dos negaciones, o de `¬¬P` a `P`) piden el tercero excluido: no hay de dónde sacar la etiqueta. Y `¬¬(P ∨ ¬P)` queda del lado constructivo aunque `P ∨ ¬P` no: el tercero excluido no se puede **construir**, pero tampoco **refutar**.

*Diagrama: **Dos zonas.** A la izquierda, lo que se construye con los conectivos de este capítulo y `#print axioms` dice que no usa ningún axioma: los días 1, 2, 3 (para ∨), 4 y 5, la ley `¬P ∨ ¬Q → ¬(P ∧ Q)` y `P → ¬¬P`. A la derecha, lo que necesita `Classical.choice`: el día 6, la ida de De Morgan para la conjunción y la ley `¬¬P → P`. En medio, `Classical.em` y `Classical.byContradiction` son los dos pasos que cruzan la frontera, siempre con el aviso de `#print axioms`.* ([ver el diagrama](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html#02-diagrama-8))

¿Es malo usar lógica clásica? No: casi todo Mathlib la usa. Lo que cambia es que la demostración ya no se lee como un programa que calcula: `Classical.em P` existe pero no se puede ejecutar, porque nada decide `P`. En el resto del curso la lógica clásica se usa con libertad (con `by_contra` y `by_cases`, del [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html)), y `#print axioms` dice **cuándo**. El [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) lo usa para revisar lo que propone una inteligencia artificial (IA, *artificial intelligence*).

### Práctica (en el navegador): Demostrar con términos los días 1 a 6 y mirar sus axiomas

Abre el editor en línea de Lean, https://live.lean-lang.org/ (gratuito y sin registro; ya trae Mathlib). Borra lo que haya en la ventana de la izquierda y pega este plano, en que cada demostración es un `sorry`, una promesa vacía que Lean acepta con un aviso.

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  sorry

theorem dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) :=
  sorry

theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q :=
  sorry

theorem dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R :=
  sorry

theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) :=
  sorry

theorem dia006_absurdo (P : Prop) : (¬P → False) → P :=
  sorry

#print axioms dia001_contrarreciproco
```

1. Mira el panel de la derecha: cada `sorry` da el aviso ``declaration uses `sorry` ``, y `#print axioms` muestra `sorryAx`. Así se ve un hueco.
2. Reemplaza cada `sorry` por un término, empezando por el día 1. Si no te sale, usa un hueco `_` para que Lean diga qué falta.
3. Agrega una línea `#print axioms diaNNN_…` por teorema y pon el cursor al final de esa línea.
4. En el día 3 o en el 5, cambia un `Or.inl` por `Or.inr` y lee el error.

Con Lean instalado ([cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html)), pega lo mismo en un archivo de tu proyecto (o en tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), que ya trae Mathlib) y ejecuta `lake build` en la terminal.

**Qué observar:** los días 1 a 5 dan «does not depend on any axioms»; el día 6 depende de `Classical.choice`. Un `propext` solo no es lógica clásica. El día 7 usa cuantificadores y entra en el [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html).

**Solución**

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  fun hpq hnq hp ↦ hnq (hpq hp)

theorem dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) :=
  ⟨fun h ↦ ⟨h.mp, h.mpr⟩, fun h ↦ ⟨h.1, h.2⟩⟩

theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q :=
  ⟨fun h ↦ ⟨fun p ↦ h (Or.inl p), fun q ↦ h (Or.inr q)⟩,
   fun h hpq ↦ Or.elim hpq (fun p ↦ h.1 p) (fun q ↦ h.2 q)⟩

theorem dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R :=
  fun f g p ↦ g (f p)

theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) :=
  ⟨fun h ↦ ⟨fun p ↦ h (Or.inl p), fun q ↦ h (Or.inr q)⟩,
   fun h hpq ↦ Or.elim hpq h.1 h.2⟩

theorem dia006_absurdo (P : Prop) : (¬P → False) → P :=
  fun h ↦ Classical.byContradiction h

#print axioms dia001_contrarreciproco
#print axioms dia006_absurdo
```

> **En la práctica.** **Dónde vive cada idea.** El **núcleo** (*kernel*) de Lean, el programa pequeño que revisa cada demostración, comprueba exactamente esto: que el término tiene el tipo que el enunciado dice. Por eso se confía en el resultado aunque el término lo haya escrito una persona, una táctica o una IA. Coq (hoy Rocq) y Agda se apoyan en la misma correspondencia. En programación el diccionario está en los tipos algebraicos: en Haskell, el par es `(a, b)`, la elección con etiqueta es `Either a b` y el tipo sin valores es `Void`, solo que sin la exigencia de que los programas terminen, que Lean sí impone ([cap. 6](https://aaramirez.github.io/lean/06-induccion.html)). Los tipos algebraicos están en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html).

## Ejercicios

**Ejercicio 2.1** ★☆☆. Demuestra con un término `P → Q → P ∧ Q`.

**Pista.** Para armar un `∧` hace falta un par; después de `fun p q ↦` ya tienes las dos componentes.

**Solución**

```
theorem ejercicio_1 (P Q : Prop) : P → Q → P ∧ Q :=
  fun p q ↦ ⟨p, q⟩
```

**Ejercicio 2.2** ★☆☆. Demuestra con un término `P ∨ P → P`.

**Pista.** Es una disyunción que se usa: `Or.elim` pide una función por cada caso, y los dos casos entregan lo mismo.

**Solución**

```
theorem ejercicio_2 (P : Prop) : P ∨ P → P :=
  fun h ↦ Or.elim h (fun p ↦ p) (fun p ↦ p)
```

**Ejercicio 2.3** ★★☆. Demuestra con términos la asociatividad de la conjunción: `(P ∧ Q) ∧ R ↔ P ∧ (Q ∧ R)`.

**Pista.** Cada lado es un par. Con un patrón de pares anidado se abre la primera hipótesis de una vez: `fun ⟨⟨p, q⟩, r⟩ ↦ …`. Y `⟨p, q, r⟩` es lo mismo que `⟨p, ⟨q, r⟩⟩`.

**Solución**

```
theorem ejercicio_3 (P Q R : Prop) : (P ∧ Q) ∧ R ↔ P ∧ (Q ∧ R) :=
  ⟨fun ⟨⟨p, q⟩, r⟩ ↦ ⟨p, q, r⟩, fun ⟨p, q, r⟩ ↦ ⟨⟨p, q⟩, r⟩⟩
```

**Ejercicio 2.4** ★★☆. Demuestra con un término `P ∧ (Q ∨ R) → (P ∧ Q) ∨ (P ∧ R)`.

**Pista.** Abre la disyunción de adentro con `Or.elim h.2`; en cada caso arma el par con `h.1` y elige el lado.

**Solución**

```
theorem ejercicio_4 (P Q R : Prop) : P ∧ (Q ∨ R) → (P ∧ Q) ∨ (P ∧ R) :=
  fun h ↦ Or.elim h.2 (fun q ↦ Or.inl ⟨h.1, q⟩) (fun r ↦ Or.inr ⟨h.1, r⟩)
```

**Ejercicio 2.5** ★★☆. Demuestra con un término `(P → Q) → ¬¬P → ¬¬Q`. ¿Usa axiomas?

**Pista**

`¬¬Q` es `(Q → False) → False`: tres argumentos. Compón `f` con el tercero.

**Solución**

```
theorem ejercicio_5 (P Q : Prop) : (P → Q) → ¬¬P → ¬¬Q :=
  fun f h nq ↦ h (fun p ↦ nq (f p))

#print axioms ejercicio_5
```

No usa ningún axioma: es constructiva.

**Ejercicio 2.6** ★★☆. Demuestra con un término `¬¬¬P → ¬P`. Es la manera de ver que tres negaciones son una.

**Pista.** Después de `fun h p ↦`, `h` pide una demostración de `¬¬P`, es decir, una función que reciba `np : ¬P` y entregue `False`. Tienes `p`.

**Solución**

```
theorem ejercicio_6 (P : Prop) : ¬¬¬P → ¬P :=
  fun h p ↦ h (fun np ↦ np p)
```

**Ejercicio 2.7** ★★★. Demuestra con un término que `P ↔ ¬P` es imposible: `¬(P ↔ ¬P)`.

**Pista.** Dentro de `fun h ↦`, primero fabrica `np : ¬P` con la ida de `h` aplicada dos veces; después úsalo con la vuelta de `h`.

**Solución**

```
theorem ejercicio_7 (P : Prop) : ¬(P ↔ ¬P) :=
  fun h ↦ (fun np ↦ np (h.mpr np)) (fun p ↦ h.mp p p)
```

Se lee de adentro hacia afuera: `fun p ↦ h.mp p p` demuestra `¬P` (de `p`, `h.mp p : ¬P` y, aplicada otra vez a `p`, da `False`); esa demostración se la pasa a `fun np ↦ np (h.mpr np)`, que con `h.mpr np : P` y `np` llega a `False`.

**Ejercicio 2.8** ★★★. Demuestra con un término que, si se acepta eliminar la doble negación para la proposición `P ∨ ¬P`, entonces vale el tercero excluido: `(¬¬(P ∨ ¬P) → P ∨ ¬P) → P ∨ ¬P`.

**Pista.** Hay que dar una demostración de `¬¬(P ∨ ¬P)`: suponiendo `h : ¬(P ∨ ¬P)`, se elige el lado derecho de la disyunción, para lo cual hay que probar `¬P`, y ahí se usa `h` con el lado izquierdo.

**Solución**

```
theorem ejercicio_8 (P : Prop) : (¬¬(P ∨ ¬P) → P ∨ ¬P) → P ∨ ¬P :=
  fun dn ↦ dn (fun h ↦ h (Or.inr (fun p ↦ h (Or.inl p))))
```

Nótese que `¬¬(P ∨ ¬P)` se demuestra sin axiomas; lo que cuesta es pasar de ahí a `P ∨ ¬P`.

## Con la IA

### Prompt para la IA: Ponme a prueba: cómo se construye cada conectivo

```
Dame ocho enunciados de lógica proposicional (con →, ∧, ∨, ¬ y ↔), uno por uno. Para cada uno, yo te escribo en Lean un término sin tácticas. Dime si compila, qué hipótesis usé en cada paso y, si no compila, qué tipo esperaba Lean y cuál recibió, sin darme el término corregido hasta que lo intente otra vez. Al final dime cuáles de los ocho necesitan el tercero excluido.
```

### Prompt para la IA: Revisa mi demostración clásica

```
Voy a pegarte una demostración en Lean que usa `Classical.em` o `Classical.byContradiction`. Dime en qué paso exacto hace falta la lógica clásica y si existe una versión constructiva de ese paso. Después dime qué debería decir `#print axioms` y por qué `propext` por sí solo no es una señal de lógica clásica.
```

## La idea clave

Una proposición es un tipo y una demostración es un programa de ese tipo. Una implicación es una función, una conjunción es un par, una disyunción es una elección con etiqueta, lo falso es un tipo sin término y la negación es una función hacia lo falso. Con eso se escribe, sin ninguna táctica, todo lo que no necesita elegir entre `P` y `¬P` sin saber cuál vale; para lo demás, `Classical.em` es un axioma, y `#print axioms` lo delata con `Classical.choice`. **Una proposición es un tipo y una demostración es un programa de ese tipo.**

## Pruébate

### Pruébate

- **¿Qué es una demostración de `P → Q` en Lean?**
  Respuesta: Una función que recibe una demostración de `P` y entrega una de `Q`.
- **¿Cómo se arma y cómo se usa una demostración de `P ∧ Q`?**
  Respuesta: Se arma con un par `⟨p, q⟩` y se usa con `h.1` y `h.2`.
- **¿Qué hace falta para usar una demostración de `P ∨ Q`?**
  Respuesta: Una función por cada caso, `Or.elim h f g`, y las dos deben entregar lo mismo.
- **¿Qué significa `¬P` en Lean?**
  Respuesta: Es una abreviatura de `P → False`: una función que convierte demostraciones de `P` en una demostración de `False`.
- **¿Por qué `False.elim` permite construir cualquier proposición?**
  Respuesta: Porque `False` no tiene casos que cubrir: de lo falso se sigue lo que sea.
- **¿Una demostración con `#print axioms` que solo menciona `propext` es clásica?**
  Respuesta: No: `propext` aparece también en razonamientos constructivos; la señal de lógica clásica es `Classical.choice`.
- **¿Por qué no se puede construir `P ∨ ¬P` con las reglas de este capítulo?**
  Respuesta: Habría que elegir `Or.inl` o `Or.inr` sin saber si `P` vale; las reglas de los conectivos no dan ninguna manera de decidirlo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. En Lean, dos funciones que dan el mismo resultado en cada punto son iguales (`funext`). ¿Es otro axioma o se demuestra a partir de los tres estándar? ¿De cuál?
   Pista: busca «funext Quot.sound» y «function extensionality Lean».
2. ¿Qué es una proposición **decidible** (`Decidable`) y por qué, para ellas, `P ∨ ¬P` sí se puede construir sin axiomas?
   Pista: busca «Decidable instance Lean» y «decidable proposition».
3. ¿Cómo funciona la semántica de Kripke de la lógica intuicionista y cómo se usa para probar que `P ∨ ¬P` no se deduce de las reglas de los conectivos?
   Pista: busca «Kripke semantics intuitionistic logic».
4. Lean dice que las proposiciones son **irrelevantes**: dos demostraciones de la misma proposición se consideran iguales. ¿Qué es la irrelevancia de las demostraciones (*proof irrelevance*) y por qué las demostraciones de `Prop` se tratan distinto de los programas?
   Pista: busca «proof irrelevance Lean».
5. `Prop` es **impredicativo**: una proposición puede hablar de todas las proposiciones, incluida ella misma. ¿Qué significa esto y por qué `Type` no lo permite?
   Pista: busca «impredicativity Prop Lean» y «Girard's paradox».

## Para saber más

### Para saber más

- [Theorem Proving in Lean 4: Propositions and Proofs](https://lean-lang.org/theorem_proving_in_lean4/propositions_and_proofs.html) · el capítulo del libro oficial que cubre esta misma correspondencia, en inglés
- [Theorem Proving in Lean 4: Axioms and Computation](https://lean-lang.org/theorem_proving_in_lean4/axioms_and_computation.html) · propext, Classical.choice, Quot.sound y por qué existen, en inglés
- [Curry–Howard correspondence](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence) · la historia y la tabla completa de la correspondencia, en inglés
- [Brouwer–Heyting–Kolmogorov interpretation](https://en.wikipedia.org/wiki/Brouwer%E2%80%93Heyting%E2%80%93Kolmogorov_interpretation) · la lectura de los conectivos como construcciones, en inglés
- [Law of excluded middle](https://en.wikipedia.org/wiki/Law_of_excluded_middle) · el tercero excluido y su historia, en inglés
- [Intuitionistic Logic](https://plato.stanford.edu/entries/logic-intuitionistic/) · la lógica sin tercero excluido, en la Stanford Encyclopedia of Philosophy, en inglés
- [Lógica simbólica: deducción natural](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html) · las reglas de introducción y eliminación de este capítulo, en el curso de lógica
- [Lógica y conjuntos: proposiciones y conectivos](https://aaramirez.github.io/mate-logica-y-conjuntos/01-proposiciones-y-conectivos.html) · los conectivos y sus tablas de verdad, en el curso de lógica
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · un juego para aprender a demostrar en Lean desde cero, en inglés

---

# Tácticas: demostrar hablando con la meta

*Una demostración con términos se escribe de un golpe, como una receta terminada. Con tácticas se escribe como una conversación: Lean muestra lo que falta demostrar, tú das una orden (supongamos, apliquemos, separemos en casos) y la lista de pendientes cambia. Este capítulo enseña las órdenes básicas de la lógica (intro, exact, assumption, apply, have, constructor, left, right, obtain, rcases, by_cases, by_contra, contradiction, exfalso), rehace con ellas los días 1 a 6 y muestra cómo ordenar una demostración para que se lea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/03-tacticas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una demostración del día 1 de *365 demostraciones*, en papel: **si $P$ implica $Q$ y $Q$ es falso, entonces $P$ es falso**.

1. Supongamos que $P \Rightarrow Q$ y que $Q$ es falso.
2. Queremos ver que $P$ es falso, es decir, que suponer $P$ lleva a una contradicción. Supongamos $P$.
3. Como $P \Rightarrow Q$ y tenemos $P$, resulta $Q$.
4. Pero $Q$ es falso: contradicción. $\blacksquare$

Observa cómo está escrita. Cada paso empieza con «supongamos», «como» o «resulta», y cada uno cambia lo que **falta** por hacer: después del paso 1 ya no hay que probar una implicación sino un «$P$ es falso»; después del paso 2, solo una contradicción. Nadie escribe el resultado final de un tirón: se avanza hablando con lo que falta. Las **tácticas** (*tactics*) de Lean son exactamente esa forma de hablar, y el programa lleva la cuenta de lo que falta. En el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) esa misma demostración era un término de una línea; aquí es una conversación de cuatro.

**Observación 3.1** (La galería). **Los días 1 a 6** del tomo 1 [vuelven aquí](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), esta vez con tácticas. El día 1 (`dia001_contrarreciproco`) entró en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html) y los días 2 a 6 (`dia002_iff`, `dia003_de_morgan_o` y `dia003_de_morgan_y`, `dia004_silogismo`, `dia005_casos`, `dia006_absurdo`) en el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html), con términos. Los días 7 y 8 esperan al [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html) y la aritmética al [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html).

## Del término a la táctica: by y el estado de la demostración

> **Imagínalo así.** La lista de pendientes de una obra. Al empezar, el único pendiente es «construir la casa». Con cada orden del maestro de obra el pendiente se cambia por otros más pequeños («cimientos», «muros», «techo»), y cada uno se tacha cuando queda hecho. Nadie dibuja la casa terminada de antemano: la obra termina cuando la lista queda vacía. Una táctica es una de esas órdenes, y el **panel de metas** es la lista.

En el cap. 2 una demostración era un **término** (*term*): una expresión que, escrita completa, tiene como tipo el enunciado. La del contrarrecíproco, con una función de tres argumentos:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P :=
  fun hpq hnq hp ↦ hnq (hpq hp)
```

Con **tácticas** se escribe la misma demostración después de la palabra `by`. Lo que sigue son órdenes, una por línea, y Lean las ejecuta en orden:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq (hpq hp)
```

(Si pegas los dos teoremas en el mismo archivo, cámbiale el nombre a uno: Lean no acepta dos teoremas con el mismo nombre.) La segunda línea ya la conoces: es el cuerpo de la función. La primera, `intro hpq hnq hp`, es nueva y dice «supongamos las tres cosas que el enunciado pide suponer, y llamémoslas `hpq`, `hnq` y `hp`». Entre una orden y otra, Lean mantiene el **estado de la demostración** (*proof state*), que se ve en el panel de metas del editor ([cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html)), con dos tipos de renglón:

- **Hipótesis** (*hypothesis*): lo que se supone o ya se sabe, con su nombre. Las variables también cuentan (`P Q : Prop` dice que $P$ y $Q$ son proposiciones). Todas juntas forman el **contexto** (*local context*).
- **Meta** (*goal*): lo que falta demostrar, después del signo `⊢` (se lee «entonces se cumple» o «se tiene que»).

Cuando hay varias metas pendientes, el panel las muestra una debajo de otra, cada una con su contexto y a veces con un nombre (`case mp`, `case left`).

El panel se puede escribir como texto con la orden `trace_state`, que sirve para este capítulo porque deja ver el estado en cada punto. Este es el contrarrecíproco, con el estado antes y después de `intro`:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  trace_state
  intro hpq hnq hp
  trace_state
  exact hnq (hpq hp)
```

Las dos salidas de `trace_state`, tal como las da Lean:

```
P Q : Prop
⊢ (P → Q) → ¬Q → ¬P

P Q : Prop
hpq : P → Q
hnq : ¬Q
hp : P
⊢ False
```

Antes de cualquier táctica hay una sola meta: el enunciado completo. Después de `intro`, las tres suposiciones están en el contexto y la meta es `False`: hay que llegar a una contradicción, exactamente el paso 4 del papel. Cuando la meta se cierra, el panel dice «No quedan metas» y el teorema está demostrado.

*Diagrama: **El ciclo de una demostración con tácticas.** Se parte de una meta (el enunciado). Cada táctica la transforma: la cierra, la cambia por una más fácil o la reparte en varias. El ciclo se repite mientras haya metas; cuando no quedan, Lean revisa el término que las tácticas fueron armando. El código resaltado a la izquierda es el del contrarrecíproco.* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-1))

Un detalle importante: **las tácticas no son otra clase de demostración**. Al terminar, Lean ha construido un término, el mismo tipo de objeto que el cap. 2 escribía a mano, y su núcleo lo revisa igual. Con `#print` se ve:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq (hpq hp)

#print dia001_contrarreciproco
```

```
theorem dia001_contrarreciproco : ∀ (P Q : Prop), (P → Q) → ¬Q → ¬P :=
fun P Q hpq hnq hp => hnq (hpq hp)
```

Es el mismo término de antes (Lean lo escribe con `=>`; en el curso se usa `↦`, es lo mismo). Por eso `#print axioms dia001_contrarreciproco` dice lo mismo que en el cap. 2: no depende de ningún axioma. La táctica es una forma cómoda de escribir el término; lo que se verifica es el término.

Las tácticas ganan cuando hay muchos pasos, casos o suposiciones, porque **el panel muestra lo que falta en cada punto**.

Esta es la regla que organiza todo el capítulo:

**Definición 3.2** (táctica). Una **táctica** es una orden que actúa sobre la primera meta pendiente. Puede **cerrarla**, **cambiarla** por otra más fácil (a veces agregando hipótesis) o **repartirla** en varias metas. La demostración termina cuando no quedan metas.

El resto del capítulo presenta las órdenes básicas de la lógica, cada una con su figura del panel antes y después. Las que sirven para calcular (`rw`, `simp`, `ring`, `omega`) son del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html), y las de los cuantificadores, del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html).

## Introducir y cerrar: intro, exact y assumption

Tres órdenes bastan para demostrar lo más sencillo. Una **introduce** lo que la meta supone; las otras dos **cierran** la meta con algo que ya se tiene.

**`intro`** (*introduce*, introducir) funciona cuando la meta es una implicación $A \to B$: pasa $A$ al contexto como hipótesis y deja $B$ como meta. Es lo que se escribe en papel como «supongamos $A$». Se le da el nombre que tendrá la hipótesis: `intro hp` crea `hp`. Con varias implicaciones seguidas se pueden poner varios nombres: `intro hpq hnq hp` equivale a tres `intro`. Funciona también con la negación porque $\neg P$ se define como $P \to \text{False}$ (cap. 2): `intro hp` sobre la meta `¬P` pone `hp : P` y deja `False`.

**`exact`** (*exact*, exactamente) cierra la meta con un término: `exact e` le pide a Lean que compruebe que `e` demuestra justo la meta. Todo lo del cap. 2 sirve aquí dentro: aplicar hipótesis, `⟨a, b⟩`, `h.1`, `Or.inl`, `fun`. Si el tipo de `e` no es el de la meta, Lean se queja:

```
example (P Q : Prop) (hp : P) : Q := by
  exact hp
```

```
error: Type mismatch
  hp
has type
  P
but is expected to have type
  Q
```

La lectura: «`hp` demuestra $P$, pero la meta pide $Q$». Es el mismo mensaje que se aprendió a leer en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): primero lo que se dio, después lo que se esperaba.

**`assumption`** (*assumption*, suposición) cierra la meta si alguna hipótesis es **exactamente** la meta. Es un `exact` en el que Lean busca la hipótesis en lugar de que tú la nombres:

```
example (P Q : Prop) (hp : P) (hq : Q) : P := by
  assumption
```

Y falla con un mensaje corto cuando ninguna hipótesis es la meta:

```
example (P Q : Prop) (hp : P) : Q := by
  assumption
```

```
error: Tactic `assumption` failed

P Q : Prop
hp : P
⊢ Q
```

Lean copia el panel dentro del mensaje: es la mejor pista.

*Diagrama: **El panel antes y después de `intro`, `exact` y `assumption`.** Arriba, `intro hpq hnq hp` pasa de una meta con tres implicaciones a cuatro hipótesis (resaltadas, las nuevas) y la meta `False`. En medio, `exact hpq hp` cierra la meta `Q` con una hipótesis aplicada a otra. Abajo, `assumption` cierra `P` porque `hp : P` está en el contexto. En los tres casos el panel de la derecha es el que ves en el editor después de ejecutar esa línea.* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-2))

La demostración del día 1, esta vez **en paralelo**: cada paso del papel, la línea de Lean que lo hace y cómo queda el panel después de esa línea. Las hipótesis nuevas se mencionan; las demás siguen ahí.

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| Supongamos que $P \Rightarrow Q$. | `intro hpq` | nueva `hpq : P → Q`; meta `¬Q → ¬P` |
| Supongamos que $Q$ es falso. | `intro hnq` | nueva `hnq : ¬Q`; meta `¬P` |
| Supongamos $P$ (para contradecirlo). | `intro hp` | nueva `hp : P`; meta `False` |
| Entonces $Q$; pero $Q$ es falso: contradicción. | `exact hnq (hpq hp)` | **No quedan metas** |

La última línea hace dos pasos del papel a la vez: `hpq hp` es el «entonces $Q$» y `hnq (…)` el «pero $Q$ es falso». Se podría separar, y la sección siguiente enseña a hacerlo.

El laboratorio siguiente es un panel simulado: aplicas tácticas con botones y ves cómo cambian las hipótesis y la meta. Empieza por «Modus ponens» o por el contrarrecíproco, que solo piden `intro` y `exact`.

> **Laboratorio interactivo: El panel de metas: elige un teorema, aplica tácticas con los botones (o escríbelas) y mira cambiar las hipótesis y la meta en cada paso**
>
> Elige el enunciado en el menú. Debajo del panel aparecen las tácticas que puedes probar con la meta actual: tócalas o escribe la tuya y pulsa «Aplicar». Las hipótesis nuevas salen resaltadas. Algunas opciones fallan a propósito para que veas el mensaje de Lean y su lectura. «Deshacer» quita la última línea. Al cerrar todas las metas aparece lo que respondería `#print axioms`. Es un panel simulado: el Lean verdadero está en la práctica.
>
> Panel simulado: el Lean verdadero está en la práctica. La viñeta `·` y la sangría se agregan solas cuando una táctica reparte la meta.
>
> Se usa en la página: https://aaramirez.github.io/lean/03-tacticas.html#03-lab-1

## Ir hacia atrás con apply y hacia adelante con have

Hay dos maneras de avanzar en una demostración, y las dos aparecen en el papel sin que uno las nombre.

> **Imagínalo así.** Armar una ruta en un mapa. **Hacia atrás**: parto del destino y pregunto «¿qué calle llega aquí?»; luego «¿qué calle llega a esa?», hasta dar con el punto donde estoy. **Hacia adelante**: parto de donde estoy y voy avanzando calle por calle hasta ver el destino. Las dos rutas son la misma; cambia el orden en que se descubre.

**`apply`** (*apply*, aplicar) trabaja **hacia atrás**. Si `f : A → B` y la meta es `B`, la orden `apply f` cambia la meta por `A`: «para obtener $B$ basta obtener $A$». El día 4, el silogismo, en papel: «para probar $R$, como $Q \Rightarrow R$, basta probar $Q$; como $P \Rightarrow Q$, basta probar $P$; y $P$ lo tenemos». En Lean:

```
theorem dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R := by
  intro hpq hqr hp
  apply hqr
  apply hpq
  exact hp
```

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| Supongamos $P \Rightarrow Q$, $Q \Rightarrow R$ y $P$. | `intro hpq hqr hp` | `hpq`, `hqr`, `hp`; meta `R` |
| Para $R$, como $Q \Rightarrow R$, basta $Q$. | `apply hqr` | meta `Q` |
| Para $Q$, como $P \Rightarrow Q$, basta $P$. | `apply hpq` | meta `P` |
| $P$ es una hipótesis. | `exact hp` | **No quedan metas** |

La meta se fue transformando: `R`, después `Q`, después `P`, cada una más cerca de lo que ya se tiene. Eso es ir hacia atrás. Y también funciona con la negación, porque `hnq : ¬Q` es una función de `Q` a `False`: sobre la meta `False` del contrarrecíproco, `apply hnq` deja la meta `Q`, y `apply hpq` deja `P`. La demostración del día 1 sale así:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  apply hnq
  apply hpq
  exact hp
```

Si la implicación tiene dos premisas, `apply` deja **dos metas**, una por cada premisa. Las dos quedan pendientes, y cada una se atiende en una viñeta `·` (la sección «Estructurar» explica el estilo):

```
example (P Q R : Prop) (h : P → Q → R) (hp : P) (hq : Q) : R := by
  apply h
  · exact hp
  · exact hq
```

Tras `apply h`, el panel muestra las dos metas, `⊢ P` y `⊢ Q`, ambas con las tres hipótesis `h`, `hp` y `hq` (Lean les pone el nombre interno `case a`). Si falla la unión entre la conclusión de la hipótesis y la meta, Lean lo dice:

```
example (P Q : Prop) (hq : Q) : P := by
  apply hq
```

```
error: Tactic `apply` failed: could not unify the type of `hq`
  Q
with the goal
  P

P Q : Prop
hq : Q
⊢ P
```

**`have`** (*have*, «tengamos») trabaja **hacia adelante**: agrega al contexto un hecho nuevo, demostrado con un término, y la meta no cambia. `have hq : Q := hpq hp` dice «sea `hq` una demostración de `Q`, y es la que se obtiene aplicando `hpq` a `hp`». El mismo silogismo, hacia adelante:

```
theorem dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R := by
  intro hpq hqr hp
  have hq : Q := hpq hp
  have hr : R := hqr hq
  exact hr
```

Después de la primera línea el contexto ganó `hq : Q` y la meta sigue siendo `R`; después de la segunda, ganó `hr : R` y `exact hr` cierra. El tipo después de los dos puntos se puede omitir (`have hq := hpq hp`: Lean lo deduce), pero escribirlo documenta lo que se va sabiendo, y es el primer lugar donde Lean te avisa si te equivocaste. Lo mismo para el contrarrecíproco:

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  have hq : Q := hpq hp
  exact hnq hq
```

*Diagrama: **`apply` va hacia atrás.** El panel antes y después de `apply hqr` sobre el silogismo: la hipótesis `hqr : Q → R` y la meta `R` se transforman en la misma hipótesis y la meta `Q`; las hipótesis no cambian, solo la meta. Abajo, el camino completo: la meta baja de `R` a `Q` y a `P`, y se cierra con `hp`.* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-3))

*Diagrama: **`have` va hacia adelante.** El panel antes y después de `have hq : Q := hpq hp`: aparece una hipótesis nueva y la meta es la misma. Debajo, los dos caminos del silogismo lado a lado: con `apply` se achica la meta hasta tocar `hp`; con `have` crece el contexto hasta tocar la meta. Los dos terminan en `exact`.* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-4))

¿Cuál usar? La regla práctica: **hacia atrás** cuando la meta es lo que concluye una hipótesis (`apply hqr`); **hacia adelante** cuando tienes datos y quieres juntarlos (`have`). El laboratorio resuelve el mismo teorema de las dos maneras, para comparar.

> **Laboratorio interactivo: ¿Atrás o adelante? Resuelve el mismo teorema con apply y con have y compara los dos caminos**
>
> Elige un teorema. Hay dos paneles: el de la izquierda solo acepta tácticas hacia atrás (`intro`, `apply`, `exact`), el de la derecha hacia adelante (`intro`, `have`, `exact`). Avanza en cada uno con los botones; debajo de cada panel va quedando la lista de pasos, con la meta y el número de hipótesis en cada uno. Cuando termines los dos, la lectura compara cuántas líneas usó cada camino, qué creció y qué se achicó, y dibuja el **árbol** de cada uno: hacia atrás una rama que baja de la meta hasta tocar una hipótesis; hacia adelante, una que se lee de la meta hacia el principio, con cada paso apoyado en el de abajo. Panel simulado: el Lean verdadero está en la práctica.
>
> Panel simulado: el Lean verdadero está en la práctica. A la izquierda la meta se va achicando; a la derecha el contexto va creciendo.
>
> Se usa en la página: https://aaramirez.github.io/lean/03-tacticas.html#03-lab-2

## Separar y elegir: constructor, left, right y obtain

Las órdenes de esta sección tienen que ver con la forma de los enunciados: «$A$ y $B$», «$A$ o $B$», «$A$ si y solo si $B$». En el cap. 2 se vio que una demostración de «$A$ y $B$» es un par, y una de «$A$ o $B$», una elección con etiqueta. Con tácticas se hace en dos tiempos: primero se **separa** lo que hay que probar, después se prueba cada parte.

**`constructor`** (*constructor*, constructor) aplica el constructor del tipo que es la meta. En una conjunción $A \wedge B$ deja **dos metas**, una por cada lado; en una equivalencia $A \leftrightarrow B$ deja dos también, las dos direcciones (`mp`, «modus ponens», la ida, y `mpr`, la vuelta). Es lo que en papel es «hay que probar las dos cosas».

**`left`** y **`right`** (*left*, *right*, izquierda y derecha) sirven cuando la meta es una disyunción $A \vee B$ y se elige cuál de los dos lados se va a demostrar: `left` deja la meta `A` y `right` deja `B`. Ojo: es una **decisión tuya** que puede salir mal; si eliges el lado que no se puede demostrar, te quedas atascado.

**`obtain`** (*obtain*, obtener) abre una hipótesis en sus partes. Con una conjunción `h : A ∧ B`, la orden `obtain ⟨ha, hb⟩ := h` quita `h` del contexto y pone `ha : A` y `hb : B`. Es el «como $A$ y $B$, en particular $A$ y también $B$» del papel. El patrón `⟨ha, hb⟩` va entre ángulos y con comas. Funciona igual con una equivalencia (`⟨hab, hba⟩` da las dos implicaciones).

*Diagrama: **Separar la meta y abrir la hipótesis.** Arriba, `constructor` sobre `⊢ P ∧ Q`: una meta se reparte en dos (`case left` y `case right`), con las mismas hipótesis. Abajo, `obtain ⟨hp, hq⟩ := h` sobre `h : P ∧ Q`: la hipótesis se desarma en `hp` y `hq` (resaltadas) y la meta no cambia. Son dos caras de lo mismo: `constructor` parte la meta, `obtain` parte la hipótesis.* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-5))

*Diagrama: **Elegir un lado de un «o».** Sobre `hp : P` y la meta `P ∨ Q`, `left` deja `⊢ P` y `right` deja `⊢ Q`. Solo uno de los dos caminos se puede cerrar con `exact hp`; el otro queda sin salida (guiones). Al elegir un lado, la meta se vuelve más fuerte, no más fácil: por eso conviene mirar la hipótesis antes de decidir.* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-6))

El día 2, la doble implicación, junta todo. En papel: «$P \Leftrightarrow Q$ equivale a $(P \Rightarrow Q) \wedge (Q \Rightarrow P)$. ($\Rightarrow$) Si $P \Leftrightarrow Q$, entonces vale cada dirección. ($\Leftarrow$) Si valen las dos direcciones, entonces $P \Leftrightarrow Q$».

```
theorem dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) := by
  constructor
  · intro h
    constructor
    · exact h.mp
    · exact h.mpr
  · intro h
    obtain ⟨hpq, hqp⟩ := h
    constructor
    · exact hpq
    · exact hqp
```

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| La equivalencia se prueba en las dos direcciones. | `constructor` | dos metas: `case mp` (`(P ↔ Q) → (P → Q) ∧ (Q → P)`) y `case mpr` |
| ($\Rightarrow$) Supongamos $P \Leftrightarrow Q$. | `· intro h` | `h : P ↔ Q`; meta `(P → Q) ∧ (Q → P)` |
| Hay que probar las dos implicaciones. | `constructor` | dos metas: `⊢ P → Q` y `⊢ Q → P` |
| La primera es la ida de $h$. | `· exact h.mp` | queda `⊢ Q → P` |
| La segunda, su vuelta. | `· exact h.mpr` | se cierra la primera meta del paso 1 |
| ($\Leftarrow$) Supongamos las dos implicaciones. | `· intro h` y `obtain ⟨hpq, hqp⟩ := h` | `hpq : P → Q`, `hqp : Q → P`; meta `P ↔ Q` |
| Entonces vale la equivalencia. | `constructor`, `· exact hpq`, `· exact hqp` | **No quedan metas** |

En la tabla se ve que cada viñeta `·` atiende **una** meta, y el panel dice cuál con el nombre `case`. Además, `intro h` y `obtain` se pueden juntar con un patrón (`rintro ⟨hpq, hqp⟩`; es un atajo, no hace falta). El mismo día 2 con términos era `⟨fun h ↦ ⟨h.mp, h.mpr⟩, fun h ↦ ⟨h.1, h.2⟩⟩`: más corto, y el panel explica lo que ese término hace por dentro.

El siguiente laboratorio avanza a la vez en el papel y en Lean, una línea cada vez. Una de las demostraciones usa `rcases` (casos), que se explica en la sección siguiente: por ahora basta leer el paso del papel y ver cómo el panel se bifurca.

> **Laboratorio interactivo: Papel y Lean en paralelo: avanza línea por línea en las dos demostraciones a la vez**
>
> Elige una demostración. A la izquierda está el paso del papel; a la derecha, el código de Lean con el cursor al final de la línea que corresponde, y debajo, el panel de metas tal como queda después de esa línea. Usa «Siguiente» y «Anterior», o mueve el deslizador. El paso del papel y la línea de Lean se resaltan juntos. Panel simulado: el Lean verdadero está en la práctica.
>
> Panel simulado: el Lean verdadero está en la práctica. Las hipótesis nuevas salen resaltadas.
>
> Se usa en la página: https://aaramirez.github.io/lean/03-tacticas.html#03-lab-3

## Casos y absurdo: rcases, by_cases, by_contra y contradiction

Estas órdenes se usan cuando el razonamiento **se bifurca** o cuando se **busca una contradicción**.

**`rcases`** (*recursive cases*, casos recursivos) abre una hipótesis disyuntiva `h : A ∨ B` y deja **dos metas**, una por cada caso: en la primera se tiene `A`, en la segunda `B`. Se escribe `rcases h with ha | hb`, con la barra `|` entre los nombres de los casos. En papel: «hay dos casos: si $A$…; si $B$…». `obtain ha | hb := h` hace lo mismo: las dos órdenes son una misma herramienta con distinta sintaxis. Lo que va después de `with` o de `obtain` se llama **patrón** (*pattern*): `⟨a, b⟩` abre un par y `a | b` abre dos casos. Cada caso tiene un nombre en el panel: `case inl` es el lado **izquierdo** del «o» y `case inr` el **derecho** (de *left* y *right*, «inyección izquierda» y «derecha»); en `by_cases` los casos se llaman `pos` y `neg`.

**`by_cases`** (*by cases*, por casos) razona por el **tercero excluido** (*law of excluded middle*: toda proposición es verdadera o es falsa): `by_cases hp : P` abre dos metas, una con `hp : P` y otra con `hp : ¬P`, y sirve para **cualquier** proposición, aunque nadie sepa si es verdadera. Es **lógica clásica** (cap. 2): aparece `Classical.choice` en `#print axioms`.

**`by_contra`** (*by contradiction*, por contradicción) prueba la meta `G` suponiendo `¬G` y buscando una contradicción: `by_contra hn` pone `hn : ¬G` en el contexto y deja la meta `False`. Si la meta ya es una negación `¬G`, pone `hn : G`, sin doble negación. Es la reducción al absurdo del papel, y también es clásica.

**`exfalso`** (*ex falso*, desde lo falso) cambia cualquier meta por `False`: «basta llegar a una contradicción». **`contradiction`** (*contradiction*) la cierra sola si encuentra en el contexto una hipótesis `False` o un par `P` y `¬P`.

*Diagrama: **Casos.** Arriba, `rcases h with hp | hq` sobre `h : P ∨ Q`: la hipótesis `h` desaparece y quedan dos metas, `case inl` con `hp : P` y `case inr` con `hq : Q`, las dos con la misma meta `Q ∨ P`. Abajo, `by_cases hp : P` sobre la meta `¬P ∨ ¬Q` (con `h : ¬(P ∧ Q)`): dos metas, `case pos` con `hp : P` y `case neg` con `hp : ¬P`. En el primero se cumple `P`; en el segundo, no.* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-7))

El día 5 (casos) en papel: «$(P \vee Q \Rightarrow R)$ equivale a $(P \Rightarrow R) \wedge (Q \Rightarrow R)$. ($\Rightarrow$) Si de «$P$ o $Q$» sale $R$, entonces de $P$ sale $R$ y de $Q$ sale $R$. ($\Leftarrow$) Si de $P$ sale $R$ y de $Q$ sale $R$, y se tiene «$P$ o $Q$», se razona por casos». En Lean:

```
theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) := by
  constructor
  · intro h
    constructor
    · intro hp
      exact h (Or.inl hp)
    · intro hq
      exact h (Or.inr hq)
  · intro h hpq
    obtain ⟨hpr, hqr⟩ := h
    rcases hpq with hp | hq
    · exact hpr hp
    · exact hqr hq
```

La mitad ($\Leftarrow$), en paralelo:

| En papel | En Lean | Panel después de la línea |  |
|---|---|---|---|
| Supongamos las dos implicaciones y «$P$ o $Q$». | `· intro h hpq` | `h : (P → R) ∧ (Q → R)`, `hpq : P ∨ Q`; meta `R` |  |
| En particular, $P \Rightarrow R$ y $Q \Rightarrow R$. | `obtain ⟨hpr, hqr⟩ := h` | `hpr : P → R`, `hqr : Q → R` (sale `h`) |  |
| Hay dos casos. | `rcases hpq with hp \ | hq` | dos metas: `case inl` y `case inr` |
| Primer caso: tenemos $P$, luego $R$. | `· exact hpr hp` | `hp : P`; se cierra y queda el caso `inr` |  |
| Segundo caso: tenemos $Q$, luego $R$. | `· exact hqr hq` | **No quedan metas** |  |

Con términos, el mismo día 5 es `⟨fun h ↦ ⟨fun p ↦ h (Or.inl p), fun q ↦ h (Or.inr q)⟩, fun ⟨f, g⟩ h ↦ h.elim f g⟩`: una línea. Para demostraciones de dos o tres pasos se prefiere el término; para las de muchos casos, las tácticas.

Ahora el absurdo. El día 6 dice: «si $\neg P$ lleva a una contradicción, entonces $P$». En papel es la reducción al absurdo clásica: «supongamos $\neg P$; llegamos a una contradicción; luego $P$».

```
theorem dia006_absurdo (P : Prop) : (¬P → False) → P := by
  intro h
  by_contra hn
  exact h hn
```

Después de `intro h`, el panel dice `h : ¬P → False` con meta `P`. Después de `by_contra hn` la meta cambia a `False` y aparece `hn : ¬P`. Y `exact h hn` cierra aplicando `h` a `hn`. Se puede preguntar qué axiomas usa:

```
'dia006_absurdo' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Aparece `Classical.choice`: es la lógica clásica del cap. 2. `propext` lo usan muchas tácticas aunque el razonamiento sea constructivo; lo que marca el tercero excluido es `Classical.choice`.

El día 3 tiene dos teoremas. El de $\neg(P \vee Q)$ se demuestra con `contradiction`, que encuentra sola el par `hp : P` y `hnp : ¬P`:

```
theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q := by
  constructor
  · intro h
    constructor
    · intro hp
      exact h (Or.inl hp)
    · intro hq
      exact h (Or.inr hq)
  · intro h hpq
    obtain ⟨hnp, hnq⟩ := h
    rcases hpq with hp | hq
    · contradiction
    · contradiction
```

Línea por línea. `constructor` (línea 2) parte la equivalencia en la ida y la vuelta. **Ida**: `intro h` deja `h : ¬(P ∨ Q)`; el segundo `constructor` parte la meta `¬P ∧ ¬Q` en `¬P` y `¬Q`; en la primera, `intro hp` pone `hp : P` y deja `False`, y `h (Or.inl hp)` es la contradicción (si valiera $P$, valdría «$P$ o $Q$»); la segunda es igual con `Or.inr`. **Vuelta**: `intro h hpq` pone `h : ¬P ∧ ¬Q` y `hpq : P ∨ Q`, con meta `False`; `obtain ⟨hnp, hnq⟩ := h` separa `hnp : ¬P` y `hnq : ¬Q`; `rcases hpq with hp | hq` abre los dos casos, y en cada uno hay un par `P` y `¬P` (o `Q` y `¬Q`), que `contradiction` reconoce sin ayuda.

Este teorema sale sin axiomas (`'dia003_de_morgan_o' does not depend on any axioms`). En el otro, el de $\neg(P \wedge Q)$, la ida **necesita lógica clásica**: hay que decidir si $P$ es verdadero, y eso es `by_cases`. En papel: «supongamos que $P \wedge Q$ es falso. Hay dos casos: si $P$ es verdadero, entonces $Q$ tiene que ser falso (si no, valdrían los dos); si $P$ es falso, ya está».

```
theorem dia003_de_morgan_y (P Q : Prop) : ¬(P ∧ Q) ↔ ¬P ∨ ¬Q := by
  constructor
  · intro h
    by_cases hp : P
    · right
      intro hq
      exact h ⟨hp, hq⟩
    · left
      exact hp
  · intro h hpq
    obtain ⟨hp, hq⟩ := hpq
    rcases h with hnp | hnq
    · exact hnp hp
    · exact hnq hq
```

En el primer caso, con `hp : P` en la mano solo se puede esperar `¬Q`: por eso `right`, y `intro hq` deja `False`, donde `h ⟨hp, hq⟩` es la contradicción. En el segundo, `hp : ¬P` es justo el lado izquierdo: `left` y `exact hp`. `#print axioms dia003_de_morgan_y` sale con `[propext, Classical.choice, Quot.sound]`: la ida de la conjunción es clásica y la vuelta, no; el teorema entero lo es por la ida.

Quedan `exfalso` y `contradiction` fuera de un `by_contra`. Cuando las hipótesis ya son contradictorias, cualquier meta se cierra («de lo falso se sigue todo»):

```
example (P Q : Prop) (hp : P) (hnp : ¬P) : Q := by
  contradiction

example (P Q : Prop) : P → ¬P → Q := by
  intro hp hnp
  exfalso
  exact hnp hp
```

En el segundo, `exfalso` cambia la meta `Q` por `False` y `exact hnp hp` la cierra. `by_contra` y `exfalso` se parecen: los dos dejan la meta `False`, pero `by_contra` agrega la hipótesis `¬G` y es clásica, mientras `exfalso` no agrega nada y es constructiva.

*Diagrama: **El absurdo, tres maneras.** A la izquierda, `by_contra hn` sobre la meta `P`: aparece `hn : ¬P` y la meta pasa a `False` (usa lógica clásica). En medio, `exfalso` sobre la meta `Q`: no cambia el contexto y la meta pasa a `False`. A la derecha, `contradiction` sobre `hp : P` y `hnp : ¬P`: cierra la meta, cualquiera que sea. El panel de la derecha dice «No quedan metas».* ([ver el diagrama](https://aaramirez.github.io/lean/03-tacticas.html#03-diagrama-8))

## Estructurar: puntos, sangrías y nombres que se entienden

Con las órdenes anteriores se demuestra cualquier proposición de la lógica proposicional. Falta **escribirla bien**, que tiene reglas simples.

**El punto `·`** (se escribe `\.` en el editor y aparece `·`) marca una meta. Cuando hay varias, cada una se atiende en una viñeta, y todo lo que va bajo el punto (con **dos espacios más de sangría**) es la demostración de esa meta. Fíjate en el día 5: el primer `·` tiene dentro un `intro h`, un `constructor` y dos viñetas más, cada una a dos espacios más a la derecha. Así la demostración se lee como un árbol: cada rama de la sangría es una submeta.

Dos errores típicos con las viñetas, con los mensajes reales. Si una viñeta se olvida de cerrar su meta, Lean marca todo el bloque con las metas que quedaron:

```
example (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  constructor
  · exact h.2
```

```
error: unsolved goals
case right
P Q : Prop
h : P ∧ Q
⊢ P
```

(Falta la meta `case right`, `⊢ P`.) Y si sobra una línea porque la meta ya estaba cerrada:

```
example (P : Prop) (hp : P) : P := by
  exact hp
  exact hp
```

```
error: No goals to be solved
```

**Los nombres.** Si en lugar de `intro hp` escribes `intro` sin nombre, Lean inventa nombres con una cruz, `a✝`, que no se pueden escribir después:

```
example (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro
  intro
  intro
  trace_state
  sorry
```

```
P Q : Prop
a✝² : P → Q
a✝¹ : ¬Q
a✝ : P
⊢ False
```

(Lean sugiere juntar las tres líneas; en el curso se prefiere ponerles nombre.) Los nombres que se entienden siguen una convención corta que usa todo el curso:

| Qué es | Cómo se llama | Ejemplo |  |  |
|---|---|---|---|---|
| Demostración de una proposición `P` | `h` y el nombre de la proposición en minúscula: `hp`, `hq` | `hp : P` |  |  |
| Demostración de una implicación `P → Q` | `hpq` | `hpq : P → Q` |  |  |
| Demostración de una negación `¬Q` | `hnq` (la `n` es «no») | `hnq : ¬Q` |  |  |
| Partes de una conjunción | `hp`, `hq` o `h₁`, `h₂` (con `\1`) | `obtain ⟨hp, hq⟩ := h` |  |  |
| Casos de una disyunción | `hp \ | hq` | `rcases h with hp \ | hq` |
| Una hipótesis de una sola vez | `h` | `intro h` |  |  |

Dos reglas más. **Una táctica por línea**: se puede juntar con `;` (`right; exact hp`), pero cada línea separada deja poner el cursor en medio y ver el panel. Y **un `have` con tipo** cuando la demostración es larga: `have hq : Q := …` dice qué se está probando sin obligar al lector a calcular el tipo.

Una demostración larga se planea con `sorry` (el hueco del cap. 1): se escribe la estructura con un `sorry` en cada meta, Lean la acepta con el aviso «declaration uses `sorry`» y se llena hueco por hueco; el panel de cada `sorry` dice qué falta ahí:

```
theorem dia003_de_morgan_y (P Q : Prop) : ¬(P ∧ Q) ↔ ¬P ∨ ¬Q := by
  constructor
  · intro h
    by_cases hp : P
    · sorry
    · sorry
  · sorry
```

Y por último, **cuál táctica elegir**. Casi siempre se decide mirando la **forma** de la meta, y si no sirve, la de una hipótesis:

| Si la meta es… | Usa | Si una hipótesis es… | Usa |  |
|---|---|---|---|---|
| `A → B` o `¬A` | `intro` | `A ∧ B` o `A ↔ B` | `obtain ⟨_, _⟩ := h` |  |
| `A ∧ B` o `A ↔ B` | `constructor` | `A ∨ B` | `rcases h with _ \ | _` |
| `A ∨ B` | `left` o `right` | `A → B` (y la meta es `B`) | `apply h` |  |
| `False` | `apply hn` (con `hn : ¬A`), `contradiction` | `False` o `P` y `¬P` | `contradiction` |  |
| una hipótesis ya lo es | `assumption` o `exact h` | cualquiera, para derivar un hecho | `have h2 := h …` |  |
| cualquier cosa, por contradicción | `by_contra hn` | cualquier `P` en la que se razone por casos | `by_cases hp : P` |  |

Hay más órdenes: `tauto` resuelve a veces una proposición de lógica de una vez, y `exact?` busca el teorema que cierra la meta (es del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)). Lo que importa es el hábito: **mirar la forma de la meta, elegir una orden, mirar el panel**.

Ahora, un acomodo. Cada línea de una demostración se ejecuta en el orden en que está escrita, y el panel de cada línea depende de lo que pasó antes. En el siguiente laboratorio las líneas de una demostración están desordenadas: la compilación simulada se detiene en la primera que no se puede ejecutar y dice por qué.

> **Laboratorio interactivo: Ordena las líneas: una demostración desarmada que solo compila en el orden correcto**
>
> Elige una demostración. Las líneas están mezcladas (la semilla inicial es 2026; «Otra semilla» las baraja de nuevo). Selecciona una línea y súbela o bájala con los botones, o toca «Compilar»: el panel simulado ejecuta las líneas en el orden en que están y se detiene en la primera que falla, con el mensaje de Lean y su lectura. Cuando todas las metas se cierran aparece «No quedan metas». Las viñetas `·` y las sangrías vienen con la línea. Panel simulado: el Lean verdadero está en la práctica.
>
> Panel simulado: el Lean verdadero está en la práctica. Las viñetas `·` y la sangría vienen con cada línea.
>
> Se usa en la página: https://aaramirez.github.io/lean/03-tacticas.html#03-lab-4

### Práctica (en el navegador): Reescribir con tácticas tres demostraciones del capítulo anterior y mirar el panel en cada línea

Abre el editor en línea de Lean, [live.lean-lang.org](https://live.lean-lang.org/), que no pide registro y ya trae Mathlib. Si el archivo no empieza con `import Mathlib`, ponlo en la primera línea. Pega este archivo: son tres demostraciones del capítulo anterior con un `sorry` en lugar de las tácticas.

```
theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q := by
  sorry

theorem dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) := by
  sorry

theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) := by
  sorry
```

1. Sustituye cada `sorry` por tácticas, una por línea, con las viñetas `·` donde haga falta. Después de cada línea, **pon el cursor al final** y mira el panel de metas.
2. Cuando una línea falle, lee el mensaje: dice qué esperaba y qué recibió.
3. Si te trabas, escribe `sorry` en la meta que no puedes y sigue con las demás: el panel de ese `sorry` muestra lo que falta.
4. Al terminar, agrega al final `#print axioms dia003_de_morgan_o` y compáralo con el de `dia003_de_morgan_y`, que usa `by_cases` (esa demostración no está en el archivo pegado: cópiala de la sección «Casos y absurdo»).

También puedes hacerlo en tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), cuando lo tengas.

**Qué observar:** qué hipótesis aparece y qué meta queda después de cada táctica (`intro` agrega, `obtain` reparte, `constructor` parte la meta); cuántas metas quedan después de `constructor` y de `rcases`; y que `#print axioms` no menciona `Classical.choice` si solo usaste `intro`, `constructor`, `obtain`, `rcases` y `exact`.

**Solución**

```
theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q := by
  constructor
  · intro h
    constructor
    · intro hp
      exact h (Or.inl hp)
    · intro hq
      exact h (Or.inr hq)
  · intro h hpq
    obtain ⟨hnp, hnq⟩ := h
    rcases hpq with hp | hq
    · exact hnp hp
    · exact hnq hq

theorem dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) := by
  constructor
  · intro h
    constructor
    · exact h.mp
    · exact h.mpr
  · intro h
    obtain ⟨hpq, hqp⟩ := h
    constructor
    · exact hpq
    · exact hqp

theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) := by
  constructor
  · intro h
    constructor
    · intro hp
      exact h (Or.inl hp)
    · intro hq
      exact h (Or.inr hq)
  · intro h hpq
    obtain ⟨hpr, hqr⟩ := h
    rcases hpq with hp | hq
    · exact hpr hp
    · exact hqr hq
```

## Ejercicios

**Ejercicio 3.1** ★☆☆. Demuestra con tácticas `P → Q → P ∧ Q`.

**Pista.** Introduce las dos hipótesis. La meta es un «y»: sepárala.

**Solución**

```
example (P Q : Prop) : P → Q → P ∧ Q := by
  intro hp hq
  constructor
  · exact hp
  · exact hq
```

**Ejercicio 3.2** ★☆☆. Demuestra con tácticas `P ∧ Q → P ∨ Q`. ¿Por qué da igual elegir `left` que `right`?

**Pista.** Abre la hipótesis con `obtain` y, para elegir el lado, mira qué tienes en el contexto.

**Solución**

```
example (P Q : Prop) : P ∧ Q → P ∨ Q := by
  intro h
  obtain ⟨hp, hq⟩ := h
  left
  exact hp
```

Con `right` y `exact hq` también sale: la hipótesis da las dos cosas, así que cualquiera de los dos lados se puede demostrar.

**Ejercicio 3.3** ★★☆. Demuestra con tácticas `(P → Q) → (R → S) → P ∧ R → Q ∧ S`, de dos maneras: una hacia atrás (con `apply`) y una hacia adelante (con `have`).

**Pista.** Después de `intro hpq hrs h` y de abrir `h`, la meta es un «y»: sepárala. Cada mitad es `apply` o `have` más `exact`.

**Solución**

```
example (P Q R S : Prop) : (P → Q) → (R → S) → P ∧ R → Q ∧ S := by
  intro hpq hrs h
  obtain ⟨hp, hr⟩ := h
  constructor
  · apply hpq
    exact hp
  · apply hrs
    exact hr

example (P Q R S : Prop) : (P → Q) → (R → S) → P ∧ R → Q ∧ S := by
  intro hpq hrs h
  obtain ⟨hp, hr⟩ := h
  have hq : Q := hpq hp
  have hs : S := hrs hr
  constructor
  · exact hq
  · exact hs
```

**Ejercicio 3.4** ★★☆. Demuestra con tácticas `¬P ∨ Q → P → Q`. ¿Se necesita lógica clásica?

**Pista.** La hipótesis es un «o»: haz casos con `rcases`. En el primer caso hay una contradicción a la vista.

**Solución**

```
example (P Q : Prop) : ¬P ∨ Q → P → Q := by
  intro h hp
  rcases h with hnp | hq
  · contradiction
  · exact hq
```

No: solo se usaron `intro`, `rcases`, `contradiction` y `exact`; `#print axioms` lo confirmaría con «does not depend on any axioms».

**Ejercicio 3.5** ★★☆. Demuestra con tácticas `(P → Q) → ¬P ∨ Q`. Esta dirección sí es clásica: explica en qué línea.

**Pista.** No se puede elegir `left` ni `right` sin saber si $P$ es verdadero: razona por casos sobre $P$ con `by_cases`.

**Solución**

```
example (P Q : Prop) : (P → Q) → ¬P ∨ Q := by
  intro hpq
  by_cases hp : P
  · right
    exact hpq hp
  · left
    exact hp
```

La línea clásica es `by_cases hp : P`: decide $P$ o $\neg P$ sin saber cuál es cierto.

**Ejercicio 3.6** ★★★. Demuestra con tácticas `¬(P ↔ ¬P)`.

**Pista.** Introduce la hipótesis `h : P ↔ ¬P` y busca `False`. Razona por casos sobre $P$: en cada caso, una de las dos direcciones de `h` da la contradicción.

**Solución**

```
example (P : Prop) : ¬(P ↔ ¬P) := by
  intro h
  by_cases hp : P
  · exact h.mp hp hp
  · exact hp (h.mpr hp)
```

En el primer caso, `h.mp hp : ¬P` y se aplica a `hp : P`. En el segundo, `h.mpr hp : P` contradice `hp : ¬P`.

**Ejercicio 3.7** ★★★. Demuestra con tácticas la equivalencia `(P → Q) ↔ (¬Q → ¬P)`. Marca qué mitad usa lógica clásica y comprúebalo con `#print axioms`.

**Pista.** La ida es el contrarrecíproco del día 1. En la vuelta, para llegar a `Q` desde `¬Q → ¬P` conviene `by_contra`.

**Solución**

```
theorem contrarreciproco_iff (P Q : Prop) : (P → Q) ↔ (¬Q → ¬P) := by
  constructor
  · intro h hnq hp
    exact hnq (h hp)
  · intro h hp
    by_contra hnq
    exact h hnq hp
```

La ida no usa axiomas; la vuelta usa `by_contra`, y por eso el teorema entero depende de `Classical.choice`.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿qué táctica va aquí?

```
Dame cinco metas lógicas con sus hipótesis, escritas como las muestra el panel de Lean (con `⊢`). Yo diré qué táctica usaría y por qué. Corrige cada respuesta explicando qué parte de la forma de la meta o de la hipótesis debí mirar, sin darme la demostración completa.
```

### Prompt para la IA: Revisa el orden de mi demostración

```
Voy a pegar una demostración con tácticas que no compila. Dime en qué línea falla y cómo quedaba el panel de metas justo antes de esa línea, sin arreglarla. Después dame una pista de una frase.
```

## La idea clave

Una demostración con tácticas es una conversación con lo que falta: el panel muestra la meta y las hipótesis, cada orden la cierra, la cambia por otra más fácil o la reparte en varias, y la demostración termina cuando no quedan metas. Lean construye por detrás el mismo término que el cap. 2 escribía a mano, y su núcleo lo revisa igual: las tácticas cambian la comodidad de escribir, no lo que se garantiza. **Una táctica cambia la meta por otras más fáciles; la demostración termina cuando no quedan metas.**

## Pruébate

### Pruébate

- **¿Qué hace `intro hp` sobre la meta `P → Q`?**
  Respuesta: Pasa `P` al contexto con el nombre `hp : P` y deja la meta `Q`.
- **¿Qué diferencia hay entre `exact hp` y `assumption`?**
  Respuesta: Con `exact` nombras la demostración; con `assumption` Lean busca una hipótesis que sea exactamente la meta.
- **Si `hqr : Q → R` y la meta es `R`, ¿qué deja `apply hqr`?**
  Respuesta: La meta `Q`: para obtener `R` basta obtener `Q`.
- **¿Cómo cambia el contexto con `have hq : Q := hpq hp`?**
  Respuesta: Gana la hipótesis `hq : Q`; la meta no cambia.
- **¿Cuántas metas deja `constructor` sobre `A ∧ B`, y cuántas `rcases h with ha | hb` sobre `h : A ∨ B`?**
  Respuesta: Dos en los dos casos: `constructor` una por cada lado del «y»; `rcases`, una por cada caso del «o».
- **¿Qué es lógica clásica en este capítulo: `by_cases`, `by_contra`, `exfalso` o `contradiction`?**
  Respuesta: `by_cases` y `by_contra`; aparece `Classical.choice` en `#print axioms`. `exfalso` y `contradiction` son constructivas.
- **¿Para qué sirve la viñeta `·` y por qué las líneas de abajo llevan dos espacios más?**
  Respuesta: Marca la demostración de una meta; la sangría indica que esas líneas pertenecen a esa meta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿De dónde vienen las tácticas? ¿Qué fue el sistema LCF (*Logic for Computable Functions*), quién lo creó y qué idea de diseño (un tipo de datos cuyos únicos valores son teoremas) heredaron los asistentes actuales?
   Pista: busca «Robin Milner LCF theorem prover history».
2. ¿Qué es una táctica «por dentro»? ¿Se puede escribir una propia?
   Pista: busca «Lean 4 metaprogramming tactics».
3. ¿Qué relación hay entre `intro`, `apply` y `obtain` y las reglas de introducción y eliminación de la deducción natural?
   Pista: busca «natural deduction introduction elimination rules».
4. ¿Qué es el torniquete `⊢` y de dónde viene?
   Pista: busca «turnstile symbol logic Frege».
5. ¿Cómo decide `tauto` por dentro? ¿Qué clase de proposiciones puede resolver y cuáles no (por ejemplo, con `∀` o con aritmética)?
   Pista: busca «tauto tactic Mathlib propositional logic decision procedure».

## Para saber más

### Para saber más

- [Theorem Proving in Lean 4, capítulo Tactics](https://lean-lang.org/theorem_proving_in_lean4/tactics.html) · el capítulo de tácticas del libro oficial, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · un libro de matemática con Lean y Mathlib, en inglés
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · un juego para aprender tácticas demostrando propiedades de los naturales, en inglés
- [Referencia de Lean: tácticas](https://lean-lang.org/doc/reference/latest/Tactic-Proofs/) · la lista de tácticas del lenguaje, en inglés
- [Editor en línea de Lean](https://live.lean-lang.org/) · para repetir las pruebas de este capítulo sin instalar nada, en inglés
- [Lógica simbólica: deducción natural](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html) · las reglas que las tácticas ejecutan, en español

---

# Para todo y existe

*Casi todo lo que se demuestra en matemática dice «para todo» o «existe». Este capítulo enseña a Lean las dos palabras: tomar un elemento cualquiera, dar un testigo, abrir una afirmación de existencia, negar cuantificadores con push Not sin equivocarse (y ver qué hace por dentro), distinguir ∃∀ de ∀∃ y escribir «existe un único». Los días 7 y 8 de 365 demostraciones salen en papel y en Lean, línea por línea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/04-cuantificadores.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una demostración corta, en papel. Es el día 7 de *365 demostraciones*: negar un «para todo» equivale a decir que **alguien** falla.

**Teorema 4.1** (negar un «para todo» (día 7)). Sea $P(x)$ una propiedad de los elementos de un conjunto. Entonces

$$
\neg\,\forall x\; P(x)\ \iff\ \exists x\; \neg P(x).\tag{4.1}
$$

**Demostración · [Teorema 4.1](https://aaramirez.github.io/lean/04-cuantificadores.html#lean04-dia7).** ($\Rightarrow$) Supón que no todos cumplen $P$. Si no existiera ningún $x$ que la incumple, todos la cumplirían, contra la hipótesis. Luego existe un $x$ con $\neg P(x)$.

($\Leftarrow$) Supón que $x_0$ cumple $\neg P(x_0)$. Si todos cumplieran $P$, en particular $x_0$ cumpliría $P(x_0)$, y eso contradice $\neg P(x_0)$. $\blacksquare$

∎

Esa demostración usa cuatro movimientos: *suponer lo contrario*, *tomar un elemento*, *nombrar el que falla*, *aplicar un «para todo» a un caso*. Lean obliga a nombrar cada uno, y este capítulo los enseña uno por uno.

> **Imagínalo así.** Un debate entre dos personas. En un «**para todo**» (*for all*, ∀) el **rival elige**: tú afirmas «todos los números cumplen esto» y el rival te trae el número que más le conviene; tu argumento tiene que funcionar para cualquiera que traiga. En un «**existe**» (*there exists*, ∃) **eliges tú**: afirmas «hay un número que cumple esto» y lo que tienes que hacer es mostrar uno. Cuando la frase tiene los dos, **el orden de los turnos** decide quién tiene ventaja.

**Observación 4.2** (La galería). **Día 7** (entra aquí; vuelve en el [cap. 10](https://aaramirez.github.io/lean/10-limites-y-analisis.html), donde se niega la definición de límite) y **día 8** (entra aquí): los dos de [365 demostraciones, tomo 1](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), en Lean con los nombres `dia007_no_para_todo`, `dia007_no_existe` y `dia008_orden`. Los colores y las figuras siguen la leyenda del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): hipótesis en tinta, la meta (⊢) en azul, la táctica en verde.

La lógica de predicados en papel (variables libres y ligadas, interpretaciones, reglas de deducción) es de otros cursos: [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/02-cuantificadores.html) y [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html). Aquí solo hace falta lo que cambia al escribirla en Lean. Todo el código se verificó con Lean 4.37.1 y Mathlib v4.37.1, como se dijo en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html); en el editor en línea cada archivo empieza con `import Mathlib`, que ya trae.

## Para todo es una función: intro y especializar

En el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) una demostración de $P \to Q$ resultó ser una función. Con «para todo» pasa lo mismo, con una diferencia: el tipo de lo que devuelve **depende** del argumento. Una demostración de `∀ n : ℕ, n < n + 1` es una función que recibe un número `n` y devuelve una demostración de `n < n + 1` (esa del número que recibió). Para **demostrarlo**, se hace lo que se hace en papel: «sea $n$ un natural cualquiera». En Lean, esa frase es la táctica `intro n` (el [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html) explica las tácticas básicas; aquí se usan tal cual).

```
theorem sucesor_mayor : ∀ n : ℕ, n < n + 1 := by
  intro n
  exact Nat.lt_add_one n
```

La demostración en papel y la de Lean, en paralelo, con el panel de metas después de cada línea:

| Paso en papel | Línea de Lean | Panel después |
|---|---|---|
| Hay que probar que todo natural es menor que su sucesor. | `theorem sucesor_mayor : ∀ n : ℕ, n < n + 1 := by` | `⊢ ∀ (n : ℕ), n < n + 1` |
| Sea $n$ un natural cualquiera. | `intro n` | `n : ℕ` y `⊢ n < n + 1` |
| Eso es un hecho conocido de la biblioteca. | `exact Nat.lt_add_one n` | No quedan metas |

`intro n` agregó una **hipótesis** `n : ℕ`: no dice que algo es verdad, dice que tienes un número cuyo valor no conoces (el nombre lo pones tú). Cómo se encuentran nombres como `Nat.lt_add_one` lo enseña el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html).

*Diagrama: **Las dos tácticas de «para todo».** Arriba, `intro n` sobre una meta `∀`: la meta pierde el `∀` y aparece la hipótesis nueva `n : ℕ` (resaltada). Abajo, `specialize h a` sobre una hipótesis `∀`: la hipótesis `h` se reemplaza por su versión para el número `a`. En ambos casos una flecha naranja marca la táctica que transforma.* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-1))

Como el resultado es una función, también se puede escribir sin tácticas, con un término (`fun n ↦ …`, la flecha `↦` es lo mismo que `=>`), y se puede **aplicar** a un valor concreto. Los resultados de `#check` que siguen son los reales:

```
theorem sucesor_mayor' : ∀ n : ℕ, n < n + 1 := fun n ↦ Nat.lt_add_one n

#check sucesor_mayor' 5
#print axioms sucesor_mayor'
```

```
sucesor_mayor' 5 : 5 < 5 + 1
'sucesor_mayor'' does not depend on any axioms
```

El tipo de `sucesor_mayor' 5` es `5 < 5 + 1`, con el 5 ya puesto: eso es «el tipo depende del argumento».

Cuando el enunciado trae una condición, como en «para todo $n > 0$», Lean lo lee como un «para todo» seguido de una implicación, y por eso hay que introducir las dos cosas:

```
theorem positivo : ∀ n > 0, 1 ≤ n := by
  intro n hn
  exact hn
```

El panel después de `intro n hn` es `n : ℕ`, `hn : n > 0` y `⊢ 1 ≤ n`. La notación `∀ n > 0, …` es una abreviatura de `∀ n, n > 0 → …`: los dos nombres de `intro` son el número y la demostración de que es positivo.

### Usar un «para todo»

Ahora el turno contrario. Si **tienes** una hipótesis `h : ∀ x, P x → Q x`, el rival eres tú: puedes elegir el `x` que quieras. Elegir es **especializar** (*specialize*): `specialize h a` reemplaza `h` por su versión para `a`.

```
theorem aplica_a_uno (P Q : ℕ → Prop) (h : ∀ x, P x → Q x) (a : ℕ) (ha : P a) : Q a := by
  specialize h a
  exact h ha
```

Antes de `specialize h a` la hipótesis es `h : ∀ (x : ℕ), P x → Q x`; después es `h : P a → Q a`, y lo que sigue es una implicación ordinaria. Como `h` es una función, la misma demostración sale aplicándola directamente: `h a ha`.

```
theorem usa_dos (P Q : ℕ → Prop) (h : ∀ x, P x → Q x) (h2 : ∀ x, Q x → P (x + 1))
    (a : ℕ) (ha : P a) : P (a + 1) :=
  h2 a (h a ha)

theorem usa_term (P Q : ℕ → Prop) (h : ∀ x, P x → Q x) : (∀ x, P x) → ∀ x, Q x :=
  fun hp x ↦ h x (hp x)
```

La segunda lee así: dame una prueba `hp` de que todos cumplen $P$ y un número `x`; con `hp x` tengo $P(x)$ y con `h x` lo convierto en $Q(x)$. Cada vez que aparece un «para todo» como hipótesis, hay una oportunidad de aplicarlo a algo concreto; la habilidad de demostrar consiste muchas veces en decidir **a qué** aplicarlo.

> **Laboratorio interactivo: El juego de los dos turnos: elige un enunciado, juega de «para todo» o de «existe» y mira quién tiene estrategia**
>
> Elige un enunciado con dos cuantificadores y el papel que juegas: tú eres quien tiene que **elegir con ∃** o quien **reta con ∀**. Los turnos van en el orden en que están escritos los cuantificadores; el otro jugador es la computadora. Al final se evalúa la condición con los dos números: gana el ∃ si se cumple y el ∀ si no. Tus jugadas pueden ir de −999 a 999 y la computadora busca entre −1000 y 1000, pero el juego real es sobre todos los enteros. Juega varias veces con papeles distintos y después pulsa «¿Quién tenía estrategia?»: la lectura da la estrategia que siempre gana y por qué.
>
> Simulación para practicar la idea: el Lean verdadero está en las prácticas. La computadora busca su mejor jugada entre −1000 y 1000; el juego real es sobre todos los enteros.
>
> Se usa en la página: https://aaramirez.github.io/lean/04-cuantificadores.html#04-lab-1

La idea que deja el juego: un enunciado con cuantificadores es verdadero exactamente cuando el jugador del «existe» **tiene una estrategia ganadora**, una forma de responder a cualquier jugada del rival. Las dos primeras tácticas del capítulo son los dos movimientos de ese jugador.

## Existe es un testigo con su demostración

> **Imagínalo así.** Una llave y una cerradura. Afirmar «existe una llave que abre esta puerta» se demuestra **mostrando** una llave y comprobando que gira. Una llave sin comprobar no vale; una demostración de que «no puede no haber llave» tampoco es la llave. En Lean, mostrar la llave se escribe `use`, y comprobar que gira es lo que queda de meta.

En el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) la conjunción resultó ser un par: una demostración de $P \wedge Q$ es una demostración de $P$ junto con una de $Q$. Un «existe» es un par también, con una diferencia: la primera componente no es una demostración, es un **objeto** (el **testigo**, *witness*), y el tipo de la segunda **depende** de cuál sea el objeto. Una demostración de `∃ n : ℕ, n > 3 ∧ n < 7` es un par ⟨5, «5 > 3 y 5 < 7»⟩.

La táctica `use` pone el testigo:

```
theorem hay_un_cinco : ∃ n : ℕ, n > 3 ∧ n < 7 := by
  use 5
  constructor <;> norm_num
```

Después de `use 5` el panel dice `⊢ 5 > 3 ∧ 5 < 7`: la meta es la propiedad con el testigo ya puesto. Lo que falta es una cuenta con números; `constructor <;> norm_num` abre la conjunción y cierra las dos partes con aritmética (`norm_num` lo explica el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)). Escrito como término, el par se escribe entre ⟨ ⟩:

```
theorem hay_un_cinco' : ∃ n : ℕ, n > 3 ∧ n < 7 := ⟨5, by norm_num, by norm_num⟩
```

*Diagrama: **Un «existe» es un par.** A la izquierda, la demostración de `∃ n, n > 3 ∧ n < 7` como par: el testigo `5` y la demostración de la propiedad **para ese 5**. Un testigo distinto cambiaría el tipo de la segunda caja. A la derecha, el panel antes y después de `use 5`.* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-2))

¿Y si el testigo no sirve? Lean lo dice sin ambigüedad. El bloque siguiente falla a propósito (el mensaje es el real):

```
example : ∃ n : ℕ, n > 3 := by
  use 2
  norm_num
```

```
error: unsolved goals
case h
⊢ False
```

`use 2` dejó la meta `2 > 3`; `norm_num` la simplificó a `False`, que no tiene demostración, y como la táctica no cerró la meta Lean avisa «unsolved goals» (metas sin resolver). Lectura: el testigo estaba mal, **no** la táctica. Cuando una demostración con `use` queda en `⊢ False`, lo primero que hay que revisar es qué testigo se dio.

El testigo puede depender de lo que se introdujo antes. Con $\forall\exists$ el rival elige primero, y tu testigo se calcula a partir de su jugada:

```
theorem siempre_hay_mayor : ∀ n : ℕ, ∃ m : ℕ, n < m := by
  intro n
  use n + 1
  exact Nat.lt_add_one n
```

Después de `intro n` el panel es `n : ℕ` y `⊢ ∃ m, n < m`. Tras `use n + 1`, queda `⊢ n < n + 1`. El testigo `n + 1` **depende de `n`**: no hay un único `m` que sirva para todos los `n`, hay uno por cada `n`. Esa observación es la que se vuelve exacta en la sección 5.

> **Laboratorio interactivo: Busca el testigo: propón un valor para el «existe» y mira si la condición se cumple**
>
> Elige un enunciado de la forma «existe n tal que…» y propón valores. Cada propuesta se muestra como la táctica `use` con su panel simulado (el Lean verdadero está en las prácticas) y se evalúa cada parte de la condición. Hay enunciados con muchos testigos, con uno solo y con ninguno. Cuando creas que no hay testigo, pulsa «Rendirme» y la lectura dice por qué. Con «Mostrar un testigo» se ve uno cuando existe.
>
> Panel simulado: el Lean verdadero está en las prácticas. En Lean, `use` cierra sola una meta que es una igualdad entre números; una conjunción la deja abierta.
>
> Se usa en la página: https://aaramirez.github.io/lean/04-cuantificadores.html#04-lab-2

## Abrir un existe con obtain

> **Imagínalo así.** Un sobre sellado con la etiqueta «dentro hay un número que cumple esto». No sabes cuál es, pero puedes **abrirlo y ponerle un nombre**: «sea $k$ ese número». A partir de ahí razonas con $k$ como con cualquier número, con una sola restricción: no puedes suponer nada de $k$ aparte de lo que decía la etiqueta.

Cuando el «existe» es una **hipótesis**, lo contrario de `use`: otro eligió el testigo y tú recibes su nombre. La táctica es `obtain ⟨x, hx⟩ := h`: toma el par `h` y lo abre en el testigo `x` y la demostración `hx`.

```
theorem par_si_doble (n : ℕ) (h : ∃ k : ℕ, n = 2 * k) : ∃ m : ℕ, n + 2 = 2 * m := by
  obtain ⟨k, hk⟩ := h
  use k + 1
  omega
```

En paralelo con la demostración en papel («si $n$ es el doble de algo, $n+2$ también»):

| Paso en papel | Línea de Lean | Panel después |
|---|---|---|
| Sea $n$ tal que $n = 2k$ para algún natural $k$. | `(n : ℕ) (h : ∃ k : ℕ, n = 2 * k)` | `n : ℕ`, `h : ∃ k, n = 2 * k` y `⊢ ∃ m, n + 2 = 2 * m` |
| Fijemos un $k$ con $n = 2k$. | `obtain ⟨k, hk⟩ := h` | `n k : ℕ`, `hk : n = 2 * k` y `⊢ ∃ m, n + 2 = 2 * m` |
| Entonces $n+2 = 2(k+1)$, así que $m = k+1$ sirve. | `use k + 1` | `n k : ℕ`, `hk : n = 2 * k` y `⊢ n + 2 = 2 * (k + 1)` |
| Y eso es cierto porque $n = 2k$. | `omega` | No quedan metas |

`obtain` hizo **desaparecer** `h` y puso en su lugar un número `k` y una hipótesis `hk`. La última línea la cierra `omega`, una táctica de aritmética con números enteros que explica el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html).

*Diagrama: **`obtain ⟨k, hk⟩ := h` abre el par.** A la izquierda, el panel antes: la hipótesis `h` es un «existe» y no se puede ver adentro. A la derecha, después: `h` ya no está; en su lugar hay un objeto `k : ℕ` y su propiedad `hk : n = 2 * k`, resaltados como hipótesis nuevas. La meta no cambió.* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-3))

El patrón se anida cuando lo que sigue al «existe» es una conjunción, como en `∃ n, n > 3 ∧ n < 7`: en vez de abrir dos veces, se escribe `obtain ⟨n, hn1, hn2⟩ := h`, que deja `n : ℕ`, `hn1 : n > 3` y `hn2 : n < 7`. Es lo mismo que `⟨n, ⟨hn1, hn2⟩⟩`, con los paréntesis internos implícitos. El mismo patrón sirve en otros lugares:

```
theorem abre_dos (h : ∃ n : ℕ, n > 3 ∧ n < 7) : ∃ m : ℕ, m > 2 := by
  obtain ⟨n, hn1, hn2⟩ := h
  exact ⟨n, by omega⟩

theorem abre_con_intro {α : Type} (P Q : α → Prop) : (∃ x, P x ∧ Q x) → ∃ x, P x := by
  intro ⟨x, hp, _⟩
  exact ⟨x, hp⟩
```

La segunda pone el patrón directamente en `intro`, y `_` dice «esta parte no me interesa». También existe `rcases h with ⟨x, hx⟩` (el [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html)) y, en un término, `fun ⟨x, hx⟩ ↦ …`.

Con esto ya están las cuatro situaciones, y conviene tenerlas en una sola mirada: el cuantificador y el lugar donde está (la meta o una hipótesis) deciden la táctica, y la regla de «quién elige» se cumple siempre.

*Diagrama: **Qué táctica usar.** Una tabla de dos por dos. Si el «para todo» está en la **meta**, `intro x` (el rival elige y tú recibes su `x`). Si el «existe» está en la **meta**, `use t` (tú eliges el testigo). Si el «para todo» está en una **hipótesis**, `specialize h a` o aplicarla como función (tú eliges a qué). Si el «existe» está en una **hipótesis**, `obtain ⟨x, hx⟩ := h` (otro eligió, tú recibes el nombre).* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-4))

Esa regla es la idea del capítulo: **para usar un «para todo» eliges tú; para usar un «existe» eligió otro**. Y por simetría: para demostrar un «para todo» elige el rival, para demostrar un «existe» eliges tú.

## Negar cuantificadores: push_neg y lo que hace por dentro

El día 7 dice cómo se niega un cuantificador: $\neg\forall$ se vuelve $\exists\neg$, y $\neg\exists$ se vuelve $\forall\neg$. Los dos enunciados en Lean:

```
theorem dia007_no_para_todo {α : Type} (P : α → Prop) : (¬∀ x, P x) ↔ ∃ x, ¬P x := by
  push Not
  rfl

theorem dia007_no_existe {α : Type} (P : α → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x :=
  ⟨fun h x hx ↦ h ⟨x, hx⟩, fun h ⟨x, hx⟩ ↦ h x hx⟩
```

La segunda es un término sin tácticas. La primera usa `push Not`, la táctica que **empuja la negación** hacia adentro: después de ella la meta es `(∃ x, ¬P x) ↔ ∃ x, ¬P x`, que `rfl` cierra. Los axiomas que usa cada una, con `#print axioms`, son distintos y revelan algo:

```
'dia007_no_para_todo' depends on axioms: [propext, Classical.choice, Quot.sound]
'dia007_no_existe' does not depend on any axioms
```

La negación de un «existe» es constructiva; la de un «para todo» no lo es: pasar de «no todos» a «alguno falla» **necesita la lógica clásica** del [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html), porque no te da el que falla, solo asegura que no puede no haberlo. Lo mismo muestra el papel: la ida es por reducción al absurdo.

### El nombre viejo: push_neg

En libros, foros y respuestas de Zulip verás `push_neg`. Es el nombre que tuvo la táctica durante años. En Mathlib v4.37.1 **está obsoleta** (*deprecated*): sigue funcionando, pero Lean avisa. El código siguiente compila, y este es el aviso real que da:

```
example (P : ℕ → Prop) (h : ¬∀ x, P x) : ∃ x, ¬P x := by
  push_neg at h
  exact h
```

```
warning: `push_neg` has been deprecated. Prefer using `push Not` instead.
If you'd rather continue using `push_neg` in your project, you can implement it as follows:
open Lean.Parser.Tactic in
macro "push_neg" cfg:optConfig loc:(location)? : tactic =>
  `(tactic| push $cfg:optConfig Not $[$loc]?)
```

El bloque no entra en la verificación automática porque el aviso es lo que se quiere mostrar; se compiló aparte y el aviso de arriba es el que salió. `push_neg` es el caso particular `push Not` de una táctica más general, `push`, que puede empujar otras constantes. Todo el curso usa `push Not`, y con `at h` actúa sobre una hipótesis en vez de la meta. Las variantes `by_contra!` y `contrapose!` hacen lo mismo que `by_contra` y `contrapose` y además empujan la negación.

### Dos ejemplos reales

Lo más habitual es negar una **hipótesis**. Si no existe un natural mayor que todos los demás, «para todo $x$ hay un $y$ con $x<y$» es falso; en Lean, al revés:

```
example (h : ¬∀ x : ℕ, ∃ y : ℕ, x < y) : ∃ x : ℕ, ∀ y : ℕ, y ≤ x := by
  push Not at h
  exact h
```

El panel después de `push Not at h` es `h : ∃ x, ∀ (y : ℕ), y ≤ x`: el $\forall$ pasó a $\exists$, el $\exists$ pasó a $\forall$, y `¬(x < y)` quedó como `y ≤ x` (la hipótesis ya es exactamente la meta, y por eso `exact h` cierra). El caso clásico es la definición de que una **distancia** $d_n$ (por ejemplo, la distancia de los términos de una sucesión a su límite) **no** tiende a cero; el [cap. 10](https://aaramirez.github.io/lean/10-limites-y-analisis.html) la usa en serio. En todo el capítulo `d n` es una distancia: nunca es negativa (si pudiera serlo, la definición se escribiría con `|d n| < ε`). El código no lo exige, porque `push Not` solo mira la forma de la fórmula:

```
example (d : ℕ → ℝ) (h : ¬∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, d n < ε) :
    ∃ ε > 0, ∀ N : ℕ, ∃ n ≥ N, ε ≤ d n := by
  push Not at h
  exact h
```

La salida real de `push Not at h` es `h : ∃ ε > 0, ∀ (N : ℕ), ∃ n ≥ N, ε ≤ d n`. Se lee: «hay un $\varepsilon$ positivo tal que, por lejos que se vaya, siempre hay un $n$ más allá con $d_n \ge \varepsilon$».

Antes de explicar las reglas, **predice**: en el laboratorio cada paso se elige antes de verse. Las fórmulas del laboratorio son otras, para que no se pueda copiar lo de arriba.

> **Laboratorio interactivo: Empuja la negación: predice cada paso de la negación antes de verlo**
>
> Elige una fórmula con una negación por fuera. En cada turno aparece la fórmula actual y cuatro candidatas para el siguiente paso; elige la que creas que obtendría `push Not`. Si aciertas, la fórmula avanza; si fallas, la lectura dice qué regla era y por qué la otra equivale, o no. Se muestra el panel simulado (el Lean verdadero está en la práctica) y al final el puntaje y la fórmula completa.
>
> Panel simulado: el Lean verdadero está en la práctica. Lean abrevia los cuantificadores con una condición: donde aquí se ve `∃ n, n ≥ N ∧ 5 < a n`, Lean escribe `∃ n ≥ N, 5 < a n` (y `∀ (N : ℕ), …` con el tipo): es la misma fórmula abreviada.
>
> Se usa en la página: https://aaramirez.github.io/lean/04-cuantificadores.html#04-lab-3

### Qué hace por dentro

`push Not` no tiene nada de mágico. Recorre la fórmula y, en cada negación que encuentra, aplica la regla que corresponde a lo que sigue; después sigue empujando lo que resulte. Las reglas son pocas, y con ellas se arma la cadena del diagrama siguiente:

*Diagrama: **La negación baja de a poco.** La definición de «la distancia `d n` no tiende a cero» del ejemplo anterior, con las reglas de una en una: cada flecha naranja lleva el nombre de la regla que se aplicó. La última línea es la salida real de `push Not at h` (Lean la escribe con `∃ ε > 0` y `∃ n ≥ N`, que es la misma fórmula abreviada). El color nunca va solo.* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-5))

La tabla con las reglas y lo que deja cada una:

| Antes | Después de `push Not` (real) | Teorema de Mathlib que dice lo mismo |
|---|---|---|
| `¬∀ x, P x` | `∃ x, ¬P x` | `not_forall` |
| `¬∃ x, P x` | `∀ (x : α), ¬P x` | `not_exists` |
| `¬(P ∧ Q)` | `P → ¬Q` | `not_and` |
| `¬(P ∨ Q)` | `¬P ∧ ¬Q` | `not_or` |
| `¬(P → Q)` | `P ∧ ¬Q` | `Classical.not_imp` |
| `¬¬P` | `P` | `not_not` |
| `¬(a < b)` | `b ≤ a` | `not_lt` |
| `¬(P ↔ Q)` | `P ∧ ¬Q ∨ ¬P ∧ Q` | `Mathlib.Tactic.Push.not_iff` |

Cada salida se copió del panel de Lean 4.37.1. Los nombres de la tercera columna se comprobaron con `#check`; por ejemplo, `not_forall : (¬∀ (x : α), p x) ↔ ∃ x, ¬p x`. Ojo: `not_iff` a secas dice otra cosa (`¬(a ↔ b) ↔ (¬a ↔ b)`); `push Not` usa su propia regla para `↔` y la clásica `Classical.not_imp` para `→`. Tres observaciones sobre la tabla:

1. **`¬(P ∧ Q)` sale como `P → ¬Q`**, no como `¬P ∨ ¬Q`. Las dos son equivalentes en la lógica clásica, pero son fórmulas distintas. La forma `P → ¬Q` tiene una ventaja que se puede comprobar: su regla, `not_and`, no depende de ningún axioma (`#print axioms not_and` lo dice), mientras que `not_and_or`, la que da `¬P ∨ ¬Q`, usa lógica clásica. Si se quiere la otra forma, se pide con `push +distrib Not at h`, que sí deja `¬P ∨ ¬Q`.
2. Los nombres ligados se **conservan**: `∃ ε > 0, ∀ (N : ℕ), …` sale con `ε` y `N`, tal como estaban. Con `simp` y los mismos teoremas se perderían.
3. `push Not` se detiene sola cuando ya no hay negaciones que empujar, y si no hay ninguna que se pueda mover, **da error**: «`push Not` made no progress at `h`». Una negación atómica, como `¬P`, tampoco se mueve. Una relación negada ya se escribe en su forma natural (`≠`): `¬(a = b)` se muestra como `a ≠ b`, que es lo mismo con otra notación, y a partir de ahí `push Not` ya no la mueve (dice «made no progress»).

*Diagrama: **Qué cambia al empujar la negación.** La misma definición de «la distancia `d n` no tiende a cero», nodo por nodo. A la izquierda, la fórmula con la negación por fuera; a la derecha, lo que deja `push Not`. Cada cuantificador se intercambia (∀ por ∃, ∃ por ∀), cada implicación que quedaba bajo un ∀ o ∃ se vuelve una conjunción, y la última relación pasa a su contraria. Los nodos que cambian llevan borde con guiones y la marca «cambia».* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-6))

> **En la práctica.** **Dónde vive la idea.** La táctica está en `Mathlib/Tactic/Push.lean` y se extiende con una etiqueta `@[push]`: cada resultado de la forma «negación de algo es otra cosa» que se etiqueta así se vuelve una regla más. Un proyecto que compila en cada cambio (cap. 13) recibe el aviso de «deprecated» y lo corrige con una búsqueda y reemplazo. Si no sabes cómo se llama la regla que necesitas, [Loogle](https://loogle.lean-lang.org/) busca por la forma del enunciado (`¬∀ _, _`).

También se puede negar **sin** `push Not`, que es lo que hace por dentro, regla por regla, con `rw` (*rewrite*, reescribir; la explica el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)):

```
theorem dia007_rw {α : Type} (P : α → Prop) : (¬∀ x, P x) ↔ ∃ x, ¬P x := by
  rw [not_forall]
```

`rw [not_forall]` reescribe el lado izquierdo con la regla y deja `(∃ x, ¬P x) ↔ ∃ x, ¬P x`, que `rw` cierra con `rfl`. Todo el razonamiento del día 7, sin la regla, sale así:

```
theorem dia007_manual {α : Type} (P : α → Prop) : (¬∀ x, P x) ↔ ∃ x, ¬P x := by
  constructor
  · intro h
    by_contra hn
    apply h
    intro x
    by_contra hx
    exact hn ⟨x, hx⟩
  · intro ⟨x, hx⟩ h
    exact hx (h x)
```

El paralelo con la demostración en papel, para la ida:

| Paso en papel | Línea de Lean | Panel después |
|---|---|---|
| Supón que no todos cumplen $P$. | `intro h` | `h : ¬∀ (x : α), P x` y `⊢ ∃ x, ¬P x` |
| Si no existiera un $x$ que falla… | `by_contra hn` | además `hn : ¬∃ x, ¬P x` y `⊢ False` |
| …todos la cumplirían, contra la hipótesis. | `apply h` | `⊢ ∀ (x : α), P x` |
| Sea $x$ cualquiera. | `intro x` | además `x : α` y `⊢ P x` |
| Si no cumpliera $P$, existiría uno que falla. | `by_contra hx` y `exact hn ⟨x, hx⟩` | No quedan metas |

### Práctica (en el navegador): Negar una definición con push Not en el editor en línea

Abre el editor en línea de Lean, [live.lean-lang.org](https://live.lean-lang.org/), y borra lo que traiga. Escribe `import Mathlib` en la primera línea y debajo pega este código (o hazlo en tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), cuando lo tengas). Después de `push Not at h`, pon el cursor al final de esa línea y mira el panel de metas. Es una práctica de observación: el `sorry` deja abierta la demostración para mirar el panel.

```
example (d : ℕ → ℝ) (h : ¬∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, d n < ε) : True := by
  push Not at h
  sorry
```

1. Mira `h` antes y después de `push Not at h`.
2. Cambia `push Not` por `push_neg` y fíjate en el aviso amarillo.
3. Cambia la hipótesis a `h : ¬(P ∧ Q)` (agrega `(P Q : Prop)` al principio) y compara `push Not at h` con `push +distrib Not at h`.

**Qué observar:** en el paso 1 la hipótesis pierde la negación del principio y cada cuantificador cambia de clase; en el paso 2 el código sigue compilando pero el panel de mensajes trae el aviso; en el paso 3, `P → ¬Q` contra `¬P ∨ ¬Q`: la misma idea escrita de dos maneras que Lean distingue.

**Solución.** La versión sin hueco cierra la meta `True` con `trivial`; lo que importa es el panel después de `push Not at h`, que dice `h : ∃ ε > 0, ∀ (N : ℕ), ∃ n ≥ N, ε ≤ d n`.

```
example (d : ℕ → ℝ) (h : ¬∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, d n < ε) : True := by
  push Not at h
  trivial
```

## El orden importa: ∃∀ y ∀∃

«Todo el mundo tiene un cumpleaños» y «hay un día que es el cumpleaños de todo el mundo» no dicen lo mismo, y solo la primera es cierta. La diferencia es el orden de los turnos del debate. En Lean y en matemática: $\forall y\,\exists x\,P(x,y)$ deja que el $x$ **dependa de $y$**; $\exists x\,\forall y\,P(x,y)$ pide un **solo** $x$ para todos los $y$. La segunda es más fuerte, y eso es el día 8.

**Teorema 4.3** (un solo testigo sirve para todos (día 8)). Sea $P(x,y)$ una propiedad de pares. Si existe un $x$ tal que $P(x,y)$ para todo $y$, entonces para todo $y$ existe un $x$ con $P(x,y)$:

$$
\exists x\;\forall y\; P(x,y)\ \Longrightarrow\ \forall y\;\exists x\; P(x,y).\tag{4.2}
$$

**Demostración · [Teorema 4.3](https://aaramirez.github.io/lean/04-cuantificadores.html#lean04-dia8).** Sea $x_0$ un testigo del primer «existe»: $P(x_0,y)$ para todo $y$. Dado $y$ cualquiera, el mismo $x_0$ sirve, porque $P(x_0,y)$ es una de las instancias que da $x_0$. $\blacksquare$

∎

En Lean, línea por línea, con el panel real:

```
theorem dia008_orden {α β : Type} (P : α → β → Prop) :
    (∃ x, ∀ y, P x y) → ∀ y, ∃ x, P x y := by
  intro h y
  obtain ⟨x, hx⟩ := h
  exact ⟨x, hx y⟩
```

| Paso en papel | Línea de Lean | Panel después |
|---|---|---|
| Hay que probar «existe $x$ que sirve a todos» ⇒ «para todo $y$ hay un $x$». | `theorem dia008_orden … := by` | `⊢ (∃ x, ∀ (y : β), P x y) → ∀ (y : β), ∃ x, P x y` |
| Supón el «existe»; sea $y$ cualquiera. | `intro h y` | `h : ∃ x, ∀ (y : β), P x y`, `y : β` y `⊢ ∃ x, P x y` |
| Sea $x_0$ el testigo. | `obtain ⟨x, hx⟩ := h` | `x : α`, `hx : ∀ (y : β), P x y` y `⊢ ∃ x, P x y` |
| El mismo $x_0$ sirve para este $y$. | `exact ⟨x, hx y⟩` | No quedan metas |

La última línea junta lo de las secciones 1 y 2: `hx y` **especializa** el «para todo» al `y` recibido, y el par ⟨x, …⟩ **construye** el «existe». Nótese el orden de las dos primeras: `intro h y` recibió primero la hipótesis y después el `y`; como el `y` está después del `→`, está «dentro» de la hipótesis.

¿Vale al revés? Aquí hay que **construir un contraejemplo**: una propiedad $P$ donde cada $y$ tiene su $x$ pero no hay un $x$ único para todos. Se puede intentar en el laboratorio.

> **Laboratorio interactivo: Cambiar el orden: una tabla de relaciones donde ∀∃ es verdadero y ∃∀ no**
>
> Una relación entre cuatro filas (valores de $x$) y cuatro columnas (valores de $y$) se dibuja como una tabla; cada casilla encendida dice que $P(x,y)$ se cumple. El laboratorio evalúa los dos enunciados: **∃x ∀y** (existe una fila toda encendida) y **∀y ∃x** (cada columna tiene al menos una casilla encendida). Toca las casillas para armar tu relación o usa una tabla al azar (después de unos intentos aparecen más ejemplos), y busca una donde ∀∃ sea verdadero y ∃∀ no. Después intenta lo contrario: ∃∀ verdadero y ∀∃ falso.
>
> Filas: valores de x (x₁ a x₄). Columnas: valores de y (y₁ a y₄). Una tabla de 4 × 4 muestra la forma del argumento; Lean lo demuestra para todos los naturales (el código está en la sección).
>
> Se usa en la página: https://aaramirez.github.io/lean/04-cuantificadores.html#04-lab-4

La búsqueda en el laboratorio muestra dos cosas. Una, que hay tablas con todas las columnas cubiertas y ninguna fila completa: la más simple es la de la diagonal, $P(x,y)$ si $x = y$, donde cada columna tiene su casilla (la de su propia fila) y ninguna fila está completa. La otra, que nunca sale una tabla con una fila completa y alguna columna vacía: el día 8 lo prohíbe.

*Diagrama: **Dos órdenes, dos figuras.** A la izquierda, ∃x ∀y: un solo `x` con flechas a todos los `y`. A la derecha, ∀y ∃x con la relación «x = y»: cada `y` tiene su propio `x` (el testigo depende de `y`), y ninguna fila de la tabla está completa. Las flechas continuas son las que se cumplen; la flecha punteada con ✗ marca que `x₁` no sirve para `y₂`.* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-7))

Para convertir la diagonal en un contraejemplo de verdad hay que pasar de cuatro filas a **todos** los naturales, que es lo que escribe Lean:

```
theorem recip_falso :
    ¬((∀ y : ℕ, ∃ x : ℕ, x = y) → ∃ x : ℕ, ∀ y : ℕ, x = y) := by
  intro h
  obtain ⟨x, hx⟩ := h (fun y ↦ ⟨y, rfl⟩)
  have h1 := hx (x + 1)
  omega
```

La lectura: `intro h` supone que la implicación vale y hay que llegar a `False`. `h (fun y ↦ ⟨y, rfl⟩)` la usa: la premisa «para todo $y$ existe $x = y$» se cumple con el testigo $x := y$; entonces `h` entrega «existe $x$, para todo $y$, $x = y$», que `obtain` abre. Con `hx (x + 1)`, la jugada del rival, sale `h1 : x = x + 1`, y `omega` ve que es imposible. Antes del cierre, el panel es:

```
h : (∀ (y : ℕ), ∃ x, x = y) → ∃ x, ∀ (y : ℕ), x = y
x : ℕ
hx : ∀ (y : ℕ), x = y
h1 : x = x + 1
⊢ False
```

Es la jugada del juego de la sección 1: «tú dices un $x$; yo digo $x + 1$». Con una $P$ cualquiera en lugar de «igual a», el recíproco no es un teorema:

```
theorem recip_falso_gen :
    ¬∀ P : ℕ → ℕ → Prop, (∀ y, ∃ x, P x y) → ∃ x, ∀ y, P x y := by
  intro h
  obtain ⟨x, hx⟩ := h (fun a b ↦ a = b) (fun y ↦ ⟨y, rfl⟩)
  have h1 := hx (x + 1)
  omega
```

La instancia `P := fun a b ↦ a = b` es el contraejemplo: para negar una afirmación general basta dar un caso en que falla.

¿Y cómo es el intento de quien quiere demostrar el recíproco? Este bloque falla a propósito. El `use ?_` deja el testigo como un hueco por llenar, que hay que decidir **antes** de que el rival juegue su `y`:

```
theorem recip_intento {α β : Type} (P : α → β → Prop) :
    (∀ y, ∃ x, P x y) → ∃ x, ∀ y, P x y := by
  intro h
  use ?_
  intro y
  obtain ⟨x, hx⟩ := h y
  exact hx
```

```
error: Type mismatch
  hx
has type
  P x y
but is expected to have type
  P ?w y
```

Lean lo dice así: `hx` demuestra `P x y` para el `x` que salió de `h y`, pero la meta pide `P ?w y` con `?w`, el testigo, ya fijado **antes** de conocer `y`. El `x` que sale de `h y` es un `x` para ese `y`; la meta pide uno que sirva para todos. Es el orden de los turnos: el `∃ x` se juega primero y no puede depender de `y`.

### Práctica (en el navegador): Demostrar en Lean «Negar cuantificadores» y «El orden de los cuantificadores»

Es el día 7 y el día 8 de 365 demostraciones. En el editor en línea, [live.lean-lang.org](https://live.lean-lang.org/) (o en tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)), escribe `import Mathlib` en la primera línea y debajo pega el código: tiene huecos (`sorry`) que debes llenar. Comprueba cada teorema, cambia una táctica por otra y vuelve a mirar el panel.

```
theorem dia007_no_para_todo {α : Type} (P : α → Prop) : (¬∀ x, P x) ↔ ∃ x, ¬P x := by
  sorry

theorem dia007_no_existe {α : Type} (P : α → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x := by
  sorry

theorem dia008_orden {α β : Type} (P : α → β → Prop) :
    (∃ x, ∀ y, P x y) → ∀ y, ∃ x, P x y := by
  sorry

example : ¬((∀ y : ℕ, ∃ x : ℕ, x = y) → ∃ x : ℕ, ∀ y : ℕ, x = y) := by
  sorry
```

Orientación: el primero se puede dejar a `push Not`; el segundo, con `intro` y `obtain`; el tercero está en la sección 5; el cuarto necesita un número que el rival no pueda igualar. Al final, agrega `#print axioms dia007_no_para_todo` y `#print axioms dia007_no_existe` y compara las dos respuestas.

**Qué observar:** el recíproco falso se refuta dando un ejemplo concreto (la diagonal en ℕ); `#print axioms` dice que el primer teorema usa lógica clásica y el segundo no.

**Solución**

```
theorem dia007_no_para_todo {α : Type} (P : α → Prop) : (¬∀ x, P x) ↔ ∃ x, ¬P x := by
  push Not
  rfl

theorem dia007_no_existe {α : Type} (P : α → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x := by
  constructor
  · intro h x hx
    exact h ⟨x, hx⟩
  · intro h ⟨x, hx⟩
    exact h x hx

theorem dia008_orden {α β : Type} (P : α → β → Prop) :
    (∃ x, ∀ y, P x y) → ∀ y, ∃ x, P x y := by
  intro h y
  obtain ⟨x, hx⟩ := h
  exact ⟨x, hx y⟩

example : ¬((∀ y : ℕ, ∃ x : ℕ, x = y) → ∃ x : ℕ, ∀ y : ℕ, x = y) := by
  intro h
  obtain ⟨x, hx⟩ := h (fun y ↦ ⟨y, rfl⟩)
  have h1 := hx (x + 1)
  omega
```

## Existe un único: ∃!

Con frecuencia no basta con que exista un objeto: hay que decir que es **el único**. «Existe un único $x$ tal que $P(x)$» (*there exists a unique x*, `∃! x, P x`) combina dos afirmaciones: que hay **uno**, y que **cualquier otro** que cumpla $P$ es ese. Lean lo define así (salida real de `#print`):

```
def ExistsUnique.{u_1} : {α : Sort u_1} → (α → Prop) → Prop :=
fun {α} p => ∃ x, p x ∧ ∀ (y : α), p y → y = x
```

Es un «existe» seguido de una conjunción. La existencia y la unicidad son por eso **dos metas**:

```
theorem unico_cero : ∃! n : ℕ, n + 3 = 3 := by
  refine ⟨0, rfl, ?_⟩
  intro y hy
  omega
```

`refine` (*refine*, refinar) es como `exact`, pero acepta huecos `?_` que quedan como metas nuevas. `refine ⟨0, rfl, ?_⟩` da el testigo `0`, la demostración de `0 + 3 = 3` (por `rfl`, porque Lean calcula) y deja un hueco `?_` para la unicidad. Ese hueco es la meta: `y : ℕ`, `hy : y + 3 = 3` y `⊢ y = 0`, que `omega` cierra. La unicidad se demuestra siempre así: **toma otro que cumple $P$ y demuestra que es el mismo**. Con `use 0` también se puede, pero el panel muestra las expresiones sin simplificar, `(fun n => n + 3 = 3) 0 ∧ ∀ (y : ℕ), (fun n => n + 3 = 3) y → y = 0`, mucho más difíciles de leer; con `refine` queda limpio.

*Diagrama: **Cómo demostrar un `∃!`.** Tres pasos con sus líneas de Lean: dar el testigo (`refine ⟨t, ?_, ?_⟩`), demostrar que el testigo cumple la propiedad (la primera meta) y, para la unicidad, tomar un `y` que también cumple `P` (`intro y hy`) y demostrar `y = t`. Una caja con borde azul recuerda que, al **usarlo**, `obtain ⟨x, hx, hu⟩ := h` entrega el testigo, su propiedad y la unicidad.* ([ver el diagrama](https://aaramirez.github.io/lean/04-cuantificadores.html#04-diagrama-8))

Al **usar** un `∃!` se abre con `obtain ⟨x, hx, hu⟩ := h`: un testigo `x`, su propiedad `hx : P x` y la unicidad `hu : ∀ y, P y → y = x`. Con eso se demuestra lo que da sentido a «único»: dos objetos con la propiedad son iguales.

```
theorem unicidad (P : ℕ → Prop) (h : ∃! x, P x) (a b : ℕ) (ha : P a) (hb : P b) : a = b := by
  obtain ⟨x, hx, hu⟩ := h
  rw [hu a ha, hu b hb]
```

El panel antes del `rw` es `x : ℕ`, `hx : P x`, `hu : ∀ (y : ℕ), (fun x => P x) y → y = x` y `⊢ a = b`. `hu a ha : a = x` y `hu b hb : b = x`; `rw` (el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)) reemplaza `a` y `b` por `x`, y la meta queda `x = x`. Mathlib ya tiene esto: `ExistsUnique.unique : (∃! x, p x) → p y₁ → p y₂ → y₁ = y₂`, y también `ExistsUnique.exists`, que olvida la unicidad:

```
theorem unicidad' (P : ℕ → Prop) (h : ∃! x, P x) (a b : ℕ) (ha : P a) (hb : P b) : a = b :=
  h.unique ha hb

theorem solo_existe (P : ℕ → Prop) (h : ∃! x, P x) : ∃ x, P x := h.exists
```

## Ejercicios

**Ejercicio 4.1** ★☆☆. Demuestra en Lean `(∀ x, P x ∧ Q x) → ∀ x, P x`, con `P Q : ℕ → Prop`.

**Pista.** Después de `intro h x`, la hipótesis `h` es un «para todo»: especialízala a `x` y quédate con una de las dos partes.

**Solución**

```
theorem solo_la_primera (P Q : ℕ → Prop) : (∀ x, P x ∧ Q x) → ∀ x, P x := by
  intro h x
  exact (h x).1
```

**Ejercicio 4.2** ★☆☆. Demuestra que existe un natural cuyo cuadrado es 49.

**Pista.** El testigo es `7`; lo que falta es `7 * 7 = 49`.

**Solución**

```
theorem hay_raiz_de_49 : ∃ n : ℕ, n * n = 49 := ⟨7, by norm_num⟩
```

**Ejercicio 4.3** ★★☆. Demuestra `(∃ x, P x ∨ Q x) ↔ (∃ x, P x) ∨ ∃ x, Q x`, con `P Q : ℕ → Prop`.

**Pista.** La ida abre el «existe» y después hace casos con `rcases h with hp | hq`; en cada caso das el testigo del lado que corresponde. La vuelta abre el «o», y en cada caso el «existe».

**Solución**

```
theorem existe_o (P Q : ℕ → Prop) : (∃ x, P x ∨ Q x) ↔ (∃ x, P x) ∨ ∃ x, Q x := by
  constructor
  · intro ⟨x, h⟩
    rcases h with hp | hq
    · left
      exact ⟨x, hp⟩
    · right
      exact ⟨x, hq⟩
  · intro h
    rcases h with ⟨x, hp⟩ | ⟨x, hq⟩
    · exact ⟨x, Or.inl hp⟩
    · exact ⟨x, Or.inr hq⟩
```

**Ejercicio 4.4** ★★☆. Escribe en palabras y en Lean la negación de «$f$ es inyectiva» (`∀ x y, f x = f y → x = y`) y demuéstrala para `f := fun n : ℕ ↦ n / 2`.

**Pista.** Empuja la negación con `push Not`. La no inyectividad pide dos números distintos con la misma imagen: prueba con 0 y 1.

**Solución.** La negación es «existen $x$ y $y$ con $f(x) = f(y)$ y $x \neq y$»: `∃ x y, f x = f y ∧ x ≠ y`.

```
example : ¬∀ x y : ℕ, (fun n : ℕ ↦ n / 2) x = (fun n : ℕ ↦ n / 2) y → x = y := by
  push Not
  exact ⟨0, 1, by norm_num, by norm_num⟩
```

**Ejercicio 4.5** ★★☆. Demuestra `(∀ x, ∀ y, P x y) → ∀ y, ∀ x, P x y` y explica por qué aquí **sí** se puede cambiar el orden, a diferencia de ∃∀ y ∀∃.

**Pista.** Dos `intro`s y una aplicación: ninguno de los dos turnos tiene que *dar* nada, solo recibir.

**Solución**

```
theorem cambia_orden_todos (P : ℕ → ℕ → Prop) : (∀ x, ∀ y, P x y) → ∀ y, ∀ x, P x y := by
  intro h y x
  exact h x y
```

Dos «para todo» seguidos son dos turnos del mismo jugador: no importa en qué orden los haga. Lo mismo vale para dos «existe». El orden solo importa cuando se mezclan.

**Ejercicio 4.6** ★★★. Demuestra que existe un único entero `x` con `x + 5 = 2`, y que existe un único natural `n` con `n < 1`.

**Pista.** Para el primero, el testigo es `-3`; para el segundo, `0`. En los dos casos la unicidad sale con `omega`.

**Solución**

```
theorem unico_entero : ∃! x : ℤ, x + 5 = 2 :=
  ⟨-3, by norm_num, fun y hy ↦ by omega⟩

theorem unico_menor_que_uno : ∃! n : ℕ, n < 1 :=
  ⟨0, by norm_num, fun y hy ↦ by omega⟩
```

La forma es la misma: el testigo, su propiedad y una función que recibe otro candidato y demuestra que es el testigo.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿quién elige?

```
Dame cinco enunciados con cuantificadores anidados en Lean (por ejemplo, `∀ x, ∃ y, …` y `∃ x, ∀ y, …`). Yo diré para cada uno qué táctica abre la meta (`intro`, `use`) y qué hipótesis aparece. Corrige cada respuesta y explícame quién elige en cada turno.
```

### Prompt para la IA: Audita mi negación

```
Voy a escribir a mano la negación de una definición con tres cuantificadores y a copiar la salida de `push Not`. Dime si son la misma fórmula, si solo son equivalentes en lógica clásica (como `¬P ∨ ¬Q` contra `P → ¬Q`) o si me equivoqué en un cuantificador. No me des la respuesta antes de que yo escriba la mía.
```

## La idea clave

Un «para todo» y un «existe» son dos jugadores que se turnan. Para **demostrar** un «para todo» elige el rival, y se escribe `intro`; para demostrar un «existe» eliges tú, y se escribe `use`. Para **usar** un «para todo» eliges tú, y se escribe `specialize` o se aplica; para usar un «existe» eligió otro, y se escribe `obtain`. La negación intercambia los dos jugadores, y `push Not` lo hace regla por regla. **Para usar un «para todo» eliges tú; para usar un «existe» eligió otro.**

## Pruébate

### Pruébate

- **¿Qué hipótesis nueva aparece después de `intro n` sobre la meta `∀ n : ℕ, n < n + 1`?**
  Respuesta: `n : ℕ`, un número cualquiera; la meta queda `n < n + 1`.
- **¿Qué muestra el panel después de `use 5` sobre `∃ n : ℕ, n > 3 ∧ n < 7`?**
  Respuesta: `⊢ 5 > 3 ∧ 5 < 7`: la propiedad con el testigo puesto.
- **¿Qué hace `obtain ⟨k, hk⟩ := h` con `h : ∃ k, n = 2 * k`?**
  Respuesta: Quita `h` y agrega `k : ℕ` y `hk : n = 2 * k`; la meta no cambia.
- **¿En qué se convierte `¬(P ∧ Q)` con `push Not`?**
  Respuesta: En `P → ¬Q`, no en `¬P ∨ ¬Q` (esa se obtiene con `+distrib`).
- **¿Cuál es el nombre actual de la táctica que antes se llamaba `push_neg`?**
  Respuesta: `push Not`; el nombre viejo compila pero da el aviso de obsoleto.
- **¿Cuál de las dos implicaciones, `(∃ x, ∀ y, P x y) → ∀ y, ∃ x, P x y` o su recíproco, es un teorema?**
  Respuesta: La primera (día 8); el recíproco se refuta con $P(x,y) :\equiv x = y$ en ℕ.
- **¿Qué dos metas deja un `∃! x, P x`?**
  Respuesta: Que el testigo cumple `P` y que cualquier otro `y` con `P y` es igual al testigo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **función de Skolem** y qué relación tiene con pasar de `∀ y, ∃ x, P x y` a una función que elige el `x` para cada `y`?
   Pista: busca «Skolem function» y «axiom of choice».
2. ¿Qué dijo Brouwer sobre el uso del tercero excluido con infinitos objetos, y por qué su intuicionismo y el formalismo de Hilbert chocaron?
   Pista: busca «Brouwer Hilbert foundational dispute intuitionism».
3. ¿Qué significa `Sort u_1` en el tipo de `not_forall` y en qué se diferencia de `Type`?
   Pista: busca «universe levels Lean 4» y «Prop is Sort 0».
4. ¿Cómo se escribe «existen exactamente dos» o «existe a lo sumo uno» con cuantificadores, y cómo se negarían?
   Pista: busca «at most one» y `Set.Subsingleton` en la documentación de Mathlib.

## Para saber más

### Para saber más

- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) · el libro oficial; el capítulo de cuantificadores e igualdad desarrolla este mismo tema, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · matemática con Mathlib, con su capítulo de lógica, en inglés
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · el juego de los naturales, donde intro, use y obtain se practican de a una, en inglés
- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · busca not_forall, not_exists y ExistsUnique, en inglés
- [Loogle](https://loogle.lean-lang.org/) · busca teoremas por la forma del enunciado, en inglés
- [Editor en línea de Lean](https://live.lean-lang.org/) · gratuito, sin registro y con Mathlib, en inglés
- [Foro de la comunidad (Zulip)](https://leanprover.zulipchat.com/) · donde se resuelven dudas de la comunidad, en inglés

---

# Igualdad, reescritura y cálculo

*Casi toda demostración de matemática de todos los días es una cadena de «esto es igual a aquello». Este capítulo enseña a decírselo a Lean: igualdades que se cumplen por definición (rfl), sustituciones de iguales por iguales (rw), cadenas de igualdades y desigualdades (calc), la simplificación automática (simp) y las cuatro tácticas que hacen la aritmética (norm_num, ring, omega y linarith), con la regla para elegir cuál. Al final caen los días 9 a 20 de 365 demostraciones: pares, impares, divisores y un contraejemplo de Euler.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/05-igualdad-y-calculo.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una balanza de dos platillos en equilibrio dice «lo de la izquierda pesa lo mismo que lo de la derecha». Si cambias una pesa del platillo izquierdo por otra que pesa exactamente igual, la balanza sigue en equilibrio. Eso es todo el secreto de la **igualdad** (*equality*): si dos cosas son iguales, en cualquier frase donde aparezca una puedes poner la otra. Las demostraciones de aritmética, álgebra y teoría de números están hechas casi por completo de esos cambios y de las cuentas que los acompañan.

Este capítulo parte de una demostración en papel, la del día 9 de [365 demostraciones](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), y la escribe en Lean línea por línea. Después desarma cada herramienta que usó: `rfl`, `rw`, `calc`, `simp` y la aritmética automática. Al final vuelve a los días 9 a 20 con todas ellas.

**Teorema 5.1** (par más par es par). Si $m$ y $n$ son enteros pares, entonces $m+n$ es par.

**Demostración · [Teorema 5.1](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#lean05-par-par).** *Idea:* un número par es el doble de algo, así que la suma de dos dobles es el doble de la suma.

Lean define «$m$ es par» como «existe un entero $r$ con $m=r+r$» (en papel casi siempre se escribe $2r$, que es lo mismo). Sean $m=r+r$ y $n=s+s$. Entonces $m+n=(r+r)+(s+s)=(r+s)+(r+s)$, y eso dice que $m+n$ es par, con $r+s$ como la mitad. $\blacksquare$

∎

**Observación 5.2** (La galería). **Día 9, `dia009_par_mas_par`** (entra aquí; vuelve en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), con la versión general de Mathlib). Es el primer teorema del curso que se resuelve con una cuenta, no con lógica pura. El nombre en Lean es el mismo en todos los capítulos.

En Lean, la misma demostración dice:

```
theorem dia009_par_mas_par (m n : ℤ) (hm : Even m) (hn : Even n) : Even (m + n) := by
  obtain ⟨r, hr⟩ := hm
  obtain ⟨s, hs⟩ := hn
  refine ⟨r + s, ?_⟩
  rw [hr, hs]
  ring
```

Cada línea de la derecha hace lo que dice una frase del papel, y el panel de metas (el del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html)) cambia así. La columna «panel» solo dice lo que cambió.

| En papel | En Lean | Panel de metas después de esa línea |
|---|---|---|
| Hay que probar que $m+n$ es par | `theorem … := by` | hipótesis `hm : Even m`, `hn : Even n`; meta `⊢ Even (m + n)` |
| Como $m$ es par, $m=r+r$ | `obtain ⟨r, hr⟩ := hm` | aparece `r : ℤ` y `hr : m = r + r`; `hm` desaparece |
| Igual para $n$: $n=s+s$ | `obtain ⟨s, hs⟩ := hn` | aparece `s : ℤ` y `hs : n = s + s` |
| Propongo $r+s$ como la mitad | `refine ⟨r + s, ?_⟩` | meta `⊢ m + n = r + s + (r + s)` |
| Reemplazo $m$ y $n$ por sus valores | `rw [hr, hs]` | meta `⊢ r + r + (s + s) = r + s + (r + s)` |
| Los dos lados son la misma cuenta | `ring` | No quedan metas |

*Diagrama: **El día 9 en papel y en Lean, a la par.** A la izquierda, las cinco frases de la demostración en papel; a la derecha, la línea de Lean que corresponde a cada una, unidas por flechas. Los tres pasos del medio (`refine`, `rw`, `ring`) son los que enseña este capítulo: proponer el valor, sustituir iguales y dejar que una táctica haga la cuenta. Los colores siguen la leyenda del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): el nombre de cada táctica va en verde y la flecha que transforma la meta, en naranja.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-1))

La línea `refine ⟨r + s, ?_⟩` dice «el testigo (*witness*: el valor concreto con que se cumple un “existe”) es $r+s$ y la demostración de que sirve me falta» (`?_` es el hueco; los cuantificadores son del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html)). Las dos líneas que importan aquí son `rw [hr, hs]`, que cambia $m$ y $n$ por sus valores, y `ring`, que comprueba que dos cuentas con letras dan lo mismo. Para saber por qué hacen falta, hay que empezar por la igualdad más simple.

## Iguales por definición: rfl

> **Imagínalo así.** En una calculadora, `2 + 2` y `4` son dos maneras de escribir el mismo número: no hay nada que demostrar, solo calcular. Lean ve así ciertas igualdades: si al **calcular** (*to evaluate*) los dos lados con las definiciones que conoce llega a lo mismo, la igualdad se cumple **por definición** (*definitional equality*) y no hace falta ningún argumento. La táctica que lo declara se llama `rfl`, de **reflexividad** (*reflexivity*), la propiedad $a=a$.

```
example : 2 + 2 = 4 := rfl

example (n : ℕ) : n + 0 = n := rfl

def doble (n : ℕ) : ℕ := n + n

example : doble 3 = 6 := rfl
```

La primera línea no tiene `by`: `rfl` es un término (el cap. 2) cuyo tipo es `a = a`, y Lean acepta que `2 + 2 = 4` es de esa forma porque puede calcular `2 + 2` y obtener `4`. La segunda dice que `n + 0 = n` aunque `n` sea una letra. La tercera usa una definición propia: `def doble (n : ℕ) : ℕ := n + n` le enseña a Lean una función (el [cap. 6](https://aaramirez.github.io/lean/06-induccion.html) la explica; aquí basta saber que `doble 3` se calcula como `3 + 3`).

Sorprende que la siguiente sí falle, aunque `0 + n = n` sea igual de cierta:

```
example (n : ℕ) : 0 + n = n := by rfl
```

```
error: Tactic `rfl` failed: The left-hand side
  0 + n
is not definitionally equal to the right-hand side
  n
n : ℕ
⊢ 0 + n = n
```

La razón es cómo está definida la suma de naturales: para calcular `a + b`, Lean mira **el segundo** número. Si es `0`, el resultado es `a`; si es «el siguiente de $k$», el resultado es «el siguiente de `a + k`». Con `n + 0` sabe qué hacer; con `0 + n` tendría que saber si `n` es cero o un siguiente, y no lo sabe porque `n` es una letra. La igualdad es verdadera, pero hay que **demostrarla** (por inducción, cap. 6, o con una táctica de la sección 4).

*Diagrama: **`n + 0` se calcula; `0 + n` se atasca.** A la izquierda, la definición de la suma mira el segundo sumando: con `n + 0` hay una regla que aplicar, y el lado izquierdo se vuelve `n` en un paso (`rfl` cierra la meta). A la derecha, con `0 + n` la regla necesita saber si `n` es cero o un siguiente, y como `n` es una letra el cálculo se detiene: `rfl` falla y la igualdad se demuestra con otra herramienta.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-2))

### Qué calcula Lean y qué no: la trampa de los naturales

Los naturales de Lean no restan ni dividen como lo haría una calculadora. Pregúntaselo con `#eval`, que calcula una expresión y escribe el resultado (el cap. 1 explica `#eval`):

```
#eval (2 : ℕ) - 3
#eval (7 : ℕ) / 2
#eval (2 : ℤ) - 3
#eval (7 : ℤ) / 2
```

```
0
3
-1
3
```

En ℕ no hay números negativos, así que la **resta truncada** (*truncated subtraction*) da `0` cuando el resultado sería negativo, y la división de naturales es **entera** (*integer division*): `7 / 2` es `3`, sin decimales. En ℤ la resta sí da `-1`, aunque la división sigue siendo entera. Por eso la galería escribe la fórmula de Gauss como `2 * ∑ … = n * (n + 1)` (cap. 6) y no con una división entre 2: en ℕ la división podría truncar.

```
example : 2 - 3 = 0 := rfl

example : (7 : ℕ) / 2 = 3 := by rfl
```

Hay un último límite: `rfl` solo calcula lo que se puede calcular. Los reales (ℝ) no son números que se escriban con una cuenta finita (cada uno es una sucesión infinita de aproximaciones), así que Lean no puede «calcular» ni `2 + 2` en ℝ:

```
example : (2 : ℝ) + 2 = 4 := by rfl
```

```
error: Tactic `rfl` failed: The left-hand side
  2 + 2
is not definitionally equal to the right-hand side
  4

⊢ 2 + 2 = 4
```

Con `norm_num` (sección 5), en cambio, esa meta sale sola.

## Reescribir con rw, en los dos sentidos y en una hipótesis

> **Imagínalo así.** Una receta dice «mezcla la harina con la mantequilla». Si te enteras de que «la mantequilla» de tu casa es «los 100 gramos de la barra», puedes releer la receta cambiando esas palabras sin cambiar el pastel. **Reescribir** (*to rewrite*) es exactamente eso: leer la meta, buscar el lado izquierdo de una igualdad que ya tienes y cambiarlo por el lado derecho.

La táctica es `rw` (de *rewrite*). Con una hipótesis `h : x = 3`, `rw [h]` cambia **todas** las `x` de la meta por `3`:

```
example (x : ℤ) (h : x = 3) : x + x = 6 := by
  rw [h]
  norm_num
```

Antes de `rw [h]` el panel dice `h : x = 3` y `⊢ x + x = 6`. Después queda `⊢ 3 + 3 = 6`, y `norm_num` lo cierra (sección 5). Sin esa última línea la meta quedaría abierta en ℤ. Ojo: después de reescribir, `rw` intenta cerrar la meta con una versión barata de `rfl`; en ℕ, `3 + 3 = 6` se cierra sola, y si escribes otra táctica después, Lean se queja de que ya no hay metas.

*Diagrama: **El panel antes y después de `rw [h]` y de `rw [← h]`.** Arriba, con `h : x = 3`, `rw [h]` cambia cada `x` de la meta `x + x = 6` por `3`: queda `3 + 3 = 6`. Abajo, con `h : x + 1 = y`, la flecha `←` lee la igualdad al revés: busca `y` en la meta `y = x + 1` y lo cambia por `x + 1`, y la meta se vuelve `x + 1 = x + 1`, que `rw` cierra sola. La hipótesis `h` queda igual en los dos casos.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-3))

### Hacia atrás: `← h`

`rw [h]` lee la igualdad de izquierda a derecha: busca el lado izquierdo y pone el derecho. Con la flecha `←` (se escribe `\l` en el editor, o `<-`) lee de derecha a izquierda:

```
example (x y : ℤ) (h : x + 1 = y) : y = x + 1 := by
  rw [← h]
```

Aquí la meta tiene `y`, que es el lado **derecho** de `h`; `rw [← h]` lo cambia por el izquierdo, `x + 1`, y la meta queda `x + 1 = x + 1`, que `rw` cierra con `rfl`. También habría servido `rw [h]`: busca `x + 1` (que está en el lado derecho de la meta) y lo cambia por `y`, y la meta queda `y = y`. La flecha `←` se usa cuando lo que ves en la meta es el lado derecho de la igualdad, o cuando quieres desarmar algo que antes armaste.

### En una hipótesis: `at`

También se puede reescribir una hipótesis en lugar de la meta, con `at`:

```
example (x y : ℤ) (h : x = y + 2) (h2 : x * 2 = 10) : y = 3 := by
  rw [h] at h2
  omega
```

Después de `rw [h] at h2`, la hipótesis `h2` dice `(y + 2) * 2 = 10`: la `x` desapareció y quedó una ecuación solo en `y`. `omega` la resuelve (sección 5). El orden del que parten todas estas reescrituras es de izquierda a derecha en la meta: la primera forma que coincide con el patrón manda.

> **Laboratorio interactivo: Reescritura en vivo: elige una igualdad y mira qué parte de la expresión cambia**
>
> Elige un ejemplo y una igualdad de la lista; marca «al revés (←)» si quieres leerla de derecha a izquierda, y pulsa «Aplicar rw». La página tacha lo que encontró y resalta lo que puso en su lugar. Empieza con la meta `a + b + c = c + (a + b)` y la regla `add_comm` sin letras: mira qué suma cambió y qué pasó con la meta. Después prueba `add_comm a b` con las letras puestas y compara. Es una simulación de `rw`: el Lean verdadero está en las prácticas.
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-1

### Lemas de la biblioteca como igualdades

Mathlib está llena de igualdades ya demostradas que sirven para reescribir: `add_comm : a + b = b + a`, `mul_comm`, `add_assoc`, `mul_add`, `two_mul : 2 * a = a + a` y miles más. Para ellas, `a` y `b` son **cualquier** valor: Lean elige los suyos **mirando la meta**. Toma la **primera** parte de la meta (de izquierda a derecha, de afuera hacia adentro) que encaja con el patrón `?a + ?b`, fija `a` y `b` con lo que encontró y cambia después todas las ocurrencias de *esa* forma. El resultado puede no ser el que esperabas:

```
example (a b c : ℤ) : a + b + c = a + (b + c) := by
  rw [add_comm]
```

```
error: unsolved goals
a b c : ℤ
⊢ c + (a + b) = a + (b + c)
```

Lo primero que casa con `?a + ?b` es la suma de afuera, `(a + b) + c`, con `a := a + b` y `b := c`: la sustituyó por `c + (a + b)`. Para elegir tú, pon los argumentos: `rw [add_comm a b]` cambia solo `a + b`. Y si el patrón no aparece en ninguna parte, el error lo dice con claridad:

```
example (a b : ℕ) : a * b = b * a := by
  rw [Nat.add_comm]
```

```
error: Tactic `rewrite` failed: Did not find an occurrence of the pattern
  ?n + ?m
in the target expression
  a * b = b * a

a b : ℕ
⊢ a * b = b * a
```

El patrón es `?n + ?m` (los signos de pregunta marcan las letras que Lean todavía debe decidir) y la meta no tiene ninguna suma, solo productos: se necesitaba `Nat.mul_comm`. Los errores de `rw` casi siempre son uno de esos dos: el patrón no aparece, o aparece en un lugar distinto del que pensabas.

## Cadenas de igualdades y desigualdades con calc

> **Imagínalo así.** Para ir de la casa al trabajo no das un salto: pasas por estaciones, y en cada tramo dices cómo viajas («a pie», «en metro», «en bus»). Una demostración con `calc` es un viaje así: una lista de estaciones (expresiones) y, en cada tramo, la razón por la que el paso es válido. Si en algún tramo te subes al vehículo equivocado, Lean te dice cuál.

Cuando una demostración tiene varios pasos de cuenta, es más legible escribirlos como una cadena. El bloque `calc` (de *calculation*) lleva la primera expresión, y cada línea siguiente empieza con `_` («lo mismo que quedó arriba») seguido de la relación y de su justificación después de `:=`:

```
example (n : ℤ) : (n + 1) ^ 2 - n ^ 2 = 2 * n + 1 := by
  calc (n + 1) ^ 2 - n ^ 2 = n ^ 2 + 2 * n + 1 - n ^ 2 := by ring
    _ = 2 * n + 1 := by ring
```

Cada paso es una igualdad que se demuestra por separado (aquí `ring`, que explica la sección 5). Lean comprueba que cada paso termina donde empieza el siguiente y concluye la igualdad entre el primer y el último término. La cadena puede mezclar relaciones, y la regla es la de siempre: `=` con `≤` da `≤`; `≤` con `<` da `<`; `=` no cambia nada.

```
example (a b c d : ℤ) (h₁ : a ≤ b) (h₂ : b < c) (h₃ : c = d + 1) : a < d + 1 := by
  calc a ≤ b := h₁
    _ < c := h₂
    _ = d + 1 := h₃
```

Aquí las justificaciones son hipótesis ya demostradas (sin `by`). Las tres relaciones, `≤`, `<` y `=`, se combinan así: basta un `<` en la cadena para que el resultado sea `<`.

*Diagrama: **Una cadena `calc` con tres relaciones.** Cuatro expresiones en columna, unidas por tres tramos: `a ≤ b` (justificado por `h₁`), `b < c` (por `h₂`) y `c = d + 1` (por `h₃`). Al lado, la tabla de combinaciones: `=` con cualquier relación la deja igual; `≤` con `≤` da `≤`; `≤` con `<`, `<` con `≤` o `<` con `<` dan `<`. A la derecha, el resultado de toda la cadena: `a < d + 1`.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-4))

Ahora una prueba en la que tú buscas el error. Cada cadena tiene un eslabón que Lean rechazaría, o ninguno. Antes de comprobar, decide cuál.

> **Laboratorio interactivo: La cadena rota: encuentra el eslabón de un calc que no se justifica**
>
> Hay cinco cadenas. En cada una, marca el eslabón que crees que Lean rechazaría, o «ninguno» si crees que todos están bien, y pulsa «Comprobar». La página muestra el resultado que dio Lean al compilar la cadena de verdad, con el mensaje de error en inglés y su lectura. Las tres razones habituales de que un eslabón falle son: la cuenta está mal, la justificación no alcanza (le falta usar una hipótesis) o la relación es más fuerte de lo que da la justificación.
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-2

### Qué dice Lean cuando un eslabón falla

Un eslabón con la cuenta mal da el mismo error que si lo hubieras intentado solo. Aquí, el signo está mal en el segundo paso:

```
example (n : ℤ) : (n + 1) ^ 2 - (n - 1) ^ 2 = 2 := by
  calc (n + 1) ^ 2 - (n - 1) ^ 2 = (n ^ 2 + 2 * n + 1) - (n ^ 2 - 2 * n + 1) := by ring
    _ = n ^ 2 + 2 * n + 1 - n ^ 2 - 2 * n + 1 := by ring
    _ = 2 := by ring
```

```
error: unsolved goals
n : ℤ
⊢ n * 4 = 2
```

Antes de ese error, `ring` imprime un aviso («Try this: ring_nf»): `ring_nf` es la versión de `ring` que escribe las dos expresiones en su forma ordenada sin exigir que coincidan: `n * 4 = 2` es lo que quedó de comparar los dos lados del segundo paso. Cada paso se compila por separado: **el error cae sobre el eslabón malo**, no sobre toda la cadena.

Si una justificación es una hipótesis con la relación equivocada, el error es de tipos:

```
example (a b c d : ℤ) (h₁ : a < b) (h₂ : b ≤ c) (h₃ : c = d) : a < d := by
  calc a < b := h₁
    _ < c := h₂
    _ = d := h₃
```

```
error: Type mismatch
  h₂
has type
  b ≤ c
but is expected to have type
  b < c
```

Lo que `h₂` demuestra es `b ≤ c`, y el eslabón pedía `b < c`. Y si la cadena termina en una relación distinta de la que quería la meta, el error es otro:

```
example (a b : ℚ) (h : a < b) : a ≤ b := by
  calc a < b := h
```

```
error: 'calc' expression has type
  a < b
but is expected to have type
  a ≤ b
```

Los tres errores se leen igual: Lean dice qué esperaba y qué recibió. Cuando los pasos de cuenta son desigualdades, la justificación suele ser `linarith` o `nlinarith`. Una cadena corta de `≥` con un cuadrado:

```
example (x : ℚ) : x ^ 2 + 1 ≥ 2 * x := by
  calc x ^ 2 + 1 = (x - 1) ^ 2 + 2 * x := by ring
    _ ≥ 2 * x := by nlinarith [sq_nonneg (x - 1)]
```

El primer paso es álgebra pura. El segundo dice que un cuadrado no es negativo; esa es la **idea** que pusiste tú, `sq_nonneg (x - 1)`, y la desigualdad la completa `nlinarith`.

## Simplificar con simp sin perder el control: simp? y simp only

> **Imagínalo así.** Piensa en ordenar un escritorio con reglas fijas: «los papeles repetidos a la basura», «los libros por altura». Una persona con las mismas reglas deja siempre el escritorio igual. **`simp`** (de *simplifier*, simplificador) es ese ayudante: Mathlib guarda miles de igualdades marcadas con la etiqueta `@[simp]` (las **reglas de simplificación**, *simp lemmas*) y `simp` las aplica todas, en el sentido que simplifica (`x + 0` se vuelve `x`, `x * 1` se vuelve `x`), hasta que no queda nada por cambiar.

```
example (x : ℤ) : x * 1 + 0 = x := by
  simp
```

Aquí `simp` cierra la meta. Con `at`, simplifica una hipótesis, y con una lista entre corchetes puedes darle igualdades extra, como una hipótesis:

```
example (x y : ℕ) (h : x = 3) (hy : y = x + 1) : y = 4 := by
  simp [hy, h]
```

`simp` es cómodo y tiene dos defectos. Primero, **no avisa qué usó**: la demostración funciona hoy, pero si una nueva versión de Mathlib cambia sus reglas, puede dejar de funcionar sin que se sepa por qué. Segundo, a veces no hace nada, y entonces se queja:

```
example (a b : ℕ) : a + b = b + a := by
  simp
```

```
error: `simp` made no progress
```

`simp` no conoce una regla que reordene sumas, porque con ella podría girar sin fin (`a + b` se volvería `b + a` y después otra vez `a + b`). Para esa meta hacen falta `ring` u `omega` (sección 5).

La solución al primer defecto es **`simp?`**, que simplifica igual pero además escribe la lista de reglas que usó. Lean la imprime como una sugerencia que se copia sobre la misma línea:

```
example (x : ℤ) : x * 1 + 0 = x := by
  simp?
```

```
Try this:
  [apply] simp only [mul_one, add_zero]
```

`simp only [mul_one, add_zero]` hace lo mismo, pero **solo** con esas dos igualdades (`mul_one : a * 1 = a` y `add_zero : a + 0 = a`). Lo mismo con lo de arriba, con las hipótesis:

```
example (x y : ℕ) (h : x = 3) (hy : y = x + 1) : y = 4 := by
  simp? [hy, h]
```

```
Try this:
  [apply] simp only [hy, h, Nat.reduceAdd]
```

`Nat.reduceAdd` es un **procedimiento de simplificación** (*simproc*): una pequeña rutina de Mathlib que suma números concretos, aquí `3 + 1` para dar `4`. Con listas, aparece algo parecido:

```
example (xs : List ℕ) : (xs ++ []).length = xs.length := by
  simp?
```

```
Try this:
  [apply] simp only [List.append_nil]
```

La disciplina es sencilla: se puede escribir `simp` para explorar, y antes de dejar la demostración se cambia por lo que `simp?` sugirió. Quien lea el archivo dentro de un año verá **qué igualdades** usó la demostración, y esas no cambian con las versiones.

*Diagrama: **Cómo usar simp sin perder el control.** Se prueba `simp`. Si cierra la meta, se cambia por `simp?` y se copia la sugerencia `simp only […]` en su lugar. Si dice «made no progress», `simp` no conoce ninguna regla útil: se prueba `ring`, `omega` o `linarith` según la meta. Si avanzó pero dejó una meta abierta, esa meta nueva se mira en el panel y se sigue con otra táctica.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-5))

## La aritmética automática: norm_num, ring, omega y linarith, y qué resuelve cada una

Cuatro herramientas hacen la cuenta que a mano es larga y aburrida. Se parecen en que cierran metas «de aritmética» y se distinguen en **qué** metas. Antes de explicarlas, ponlas a prueba: en cada meta, decide cuáles de las cuatro la cierran (pueden ser varias, o ninguna).

> **Laboratorio interactivo: ¿Qué táctica lo cierra? Clasifica metas entre ring, omega, linarith y norm_num**
>
> Ves una meta con su contexto. Marca las tácticas que crees que la cierran (puedes marcar varias o ninguna) y pulsa «Comprobar». La respuesta no está en esta página ni en el texto que sigue: sale de compilar cada meta con cada táctica en el Lean verdadero, y la página te muestra el resultado y el error real de las que fallan. Al final de las diecisiete metas, la tabla completa con las nueve tácticas (también `rfl`, `simp`, `nlinarith`, `positivity` y `decide`).
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-3

Ahora cada una por separado. Para cada herramienta hay una meta que cierra y otra que **no** cierra, con el error real de la versión de Lean del curso.

### `norm_num`: cuentas con números

`norm_num` evalúa y simplifica expresiones numéricas: potencias, fracciones, comparaciones entre números, hasta si un número es primo.

```
example : (2 : ℚ) ^ 10 = 1024 := by
  norm_num

example : ¬ Nat.Prime 1681 := by
  norm_num
```

No sirve para igualdades con letras que dependen de una propiedad general, ni usa hipótesis por sí sola. Con `a + b = b + a` no se queja: deja la meta igual, y el error aparece al terminar el bloque:

```
example (a b : ℕ) : a + b = b + a := by
  norm_num
```

```
error: unsolved goals
a b : ℕ
⊢ a + b = b + a
```

### `ring`: identidades de álgebra

`ring` demuestra igualdades que son verdaderas en cualquier **anillo conmutativo** (*commutative ring*): una estructura donde se puede sumar, restar y multiplicar con las reglas de siempre, como ℤ, ℚ o ℝ. Lleva los dos lados a una misma forma canónica (la **forma normal**: cada expresión se escribe de una única manera, sin importar cómo vino) y comprueba que coinciden: por eso, en anillos conmutativos, decidir una igualdad es un cálculo que siempre termina.

```
example (a b : ℤ) : (a - b) * (a + b) = a ^ 2 - b ^ 2 := by
  ring
```

No usa hipótesis. Aunque `a = b` esté a la vista, `ring` no lo ve:

```
example (a b : ℤ) (h : a = b) : a + 1 = b + 1 := by
  ring
```

```
error: unsolved goals
a b : ℤ
h : a = b
⊢ 1 + a = 1 + b
```

`ring` también deja el aviso «Try this: ring_nf» (la forma ordenada de los dos lados, `1 + a` y `1 + b`, que es lo que dejó). Esa meta se cierra con `rw [h]` o con `omega`. Y tampoco decide desigualdades: `ring` solo trabaja con `=`.

### `omega`: aritmética lineal con enteros

`omega` decide metas de **aritmética lineal** (*linear arithmetic*) en ℕ y ℤ: sumas, restas, multiplicaciones por una constante, divisiones y restos por una constante, y comparaciones, con `∧`, `∨`, `¬`, `→`. Es la que maneja bien la resta truncada de ℕ, y usa todas las hipótesis del contexto.

```
example (n m : ℕ) (h : m ≤ n) : n - m + m = n := by
  omega

example (x : ℤ) (h : 2 * x + 1 = 7) : x = 3 := by
  omega
```

Si la meta es falsa, `omega` da un **contraejemplo posible** (*counterexample*):

```
example (n m : ℕ) : n - m + m = n := by
  omega
```

```
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  b ≥ 0
  a ≥ 0
  a - b ≥ 1
where
 a := ↑m
 b := ↑n
```

Se lee así: `a := m`, `b := n`, y la condición `a - b ≥ 1` es «`m` es mayor que `n`»; en esos casos la resta trunca a cero y la igualdad falla (con `m = 1`, `n = 0`: `0 - 1 + 1 = 1`, no `0`). Con la hipótesis `m ≤ n`, ese caso desaparece y `omega` demuestra la meta. Tampoco sirve para productos de dos letras ni para ℚ o ℝ: solo ℕ y ℤ.

### `linarith` y compañía

`linarith` cierra desigualdades e igualdades que se obtienen **sumando hipótesis multiplicadas por números**: aritmética lineal, pero en cualquier cuerpo ordenado (*ordered field*: ℚ, ℝ; y, con un paso previo, también en ℕ y ℤ) y con todas las hipótesis a la vez.

```
example (x y : ℚ) (h : x < y) : 2 * x < x + y := by
  linarith
```

Cuando aparece un producto de letras, no alcanza:

```
example (x y : ℚ) (hx : 0 ≤ x) (hy : 0 ≤ y) : 0 ≤ x * y := by
  linarith
```

```
error: linarith failed to find a contradiction
x y : ℚ
hx : 0 ≤ x
hy : 0 ≤ y
a✝ : x * y < 0
⊢ False
failed
```

El mensaje cuenta cómo trabaja: niega la meta (`a✝ : x * y < 0`, la hipótesis oculta «suponte que no») y busca una contradicción entre todo lo que hay; no la encontró. Dos hermanas resuelven este caso: **`nlinarith`** multiplica además pares de hipótesis entre sí y cuadrados (acepta pistas, como `nlinarith [sq_nonneg (a - b)]`), y **`positivity`** demuestra metas del tipo `0 < e` o `0 ≤ e` cuando `e` está hecha de sumas, productos y cuadrados de cosas positivas:

```
example (x y : ℚ) (hx : 0 ≤ x) (hy : 0 ≤ y) : 0 ≤ x * y := by
  nlinarith

example (x : ℝ) : 0 < x ^ 2 + 1 := by
  positivity
```

Y para metas con **decisión finita** (aquellas donde se puede comprobar todo caso por caso en un número finito de pasos) y pequeñas existe `decide` (calcula la respuesta): sirve con `Nat.Prime 7`, y falla por tamaño con `¬ Nat.Prime 1681`, que pide más **recursión** (*recursion*: repetir un cálculo sobre una versión más pequeña de sí mismo) de la que Lean permite por omisión (ahí `norm_num` gana).

### Cuál usar

La tabla completa de las diecisiete metas con las nueve tácticas, compilada en Lean, aparece en el laboratorio al terminar la última. Mírala buscando filas: las de varias ✓ y las de ninguna.

*Diagrama: **Cómo elegir la táctica según la meta.** Se mira primero si hay números concretos y ninguna letra (`norm_num`), o si es una identidad entre polinomios sin hipótesis (`ring`). Si hay hipótesis y la aritmética es en ℕ o ℤ con sumas y constantes (`omega`); en ℚ o ℝ (`linarith`). Si aparecen productos de letras: `nlinarith` o `positivity`. Si ninguna resulta, el problema está en otro lado: la cuenta es falsa (mira el contraejemplo) o falta una idea tuya.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-6))

*Diagrama: **El mapa de las tácticas de cuenta.** Cuatro columnas, una por táctica, con los tipos de números que acepta (ℕ, ℤ, ℚ, ℝ), qué relaciones prueba (`=`, `≤`, `<`), si usa las hipótesis del contexto y qué no resuelve. `ring`: solo `=`, no usa hipótesis. `omega`: ℕ y ℤ, usa hipótesis, sin productos de letras. `linarith`: cuerpos ordenados, usa hipótesis, sin productos de letras. `norm_num`: números concretos.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-7))

### Práctica (en el navegador): Pon cada táctica a prueba con tus propias metas

Abre el [editor en línea de Lean](https://live.lean-lang.org/) (gratuito y sin registro; ya trae Mathlib) y pega este archivo. Cada línea con `sorry` tiene una meta distinta; reemplaza `sorry` por la táctica que creas que la cierra y mira si aparece una raya roja.

```
example (a b : ℤ) : (a + b) * (a + b) = a * a + 2 * a * b + b * b := by
  sorry

example (n : ℕ) (h : 3 ≤ n) : 2 ≤ n - 1 := by
  sorry

example (x y : ℚ) (h₁ : x ≤ 2) (h₂ : y ≤ 3) : x + y ≤ 5 := by
  sorry

example : (3 : ℚ) / 4 + 1 / 4 = 1 := by
  sorry
```

Cuando una cierre, prueba las otras tres en la misma meta, y cambia un número de la meta para volverla falsa.

**Qué observar:** que la primera la cierran `ring` y `linarith` pero no `omega` (que dice qué letras trató como sueltas: `a * a`, `2 * a * b`…); que la segunda solo la cierra `omega` (con la resta truncada); que la tercera solo `linarith`, porque usa `h₁` y `h₂`, y `omega` responde «No usable constraints found» (no sabe de ℚ); y que la cuarta sale con `norm_num`, `ring` y `linarith`.

**Solución**

```
example (a b : ℤ) : (a + b) * (a + b) = a * a + 2 * a * b + b * b := by
  ring

example (n : ℕ) (h : 3 ≤ n) : 2 ≤ n - 1 := by
  omega

example (x y : ℚ) (h₁ : x ≤ 2) (h₂ : y ≤ 3) : x + y ≤ 5 := by
  linarith

example : (3 : ℚ) / 4 + 1 / 4 = 1 := by
  norm_num
```

## Pares, impares y divisores: los días 9 a 20 del tomo 1

Con las herramientas de arriba se hacen los días 9, 10, 12, 13, 14, 15, 19 y 20 de 365 demostraciones (los demás del 9 al 20 no se tratan aquí): paridad y divisibilidad en los enteros, y un contraejemplo. Todos empiezan igual: **abrir la definición** con `obtain`, hacer la cuenta con `rw` y `ring`, y cerrar.

**Observación 5.3** (La galería). **Días 10 a 20** (entran aquí con el 9; los días 10, 12, 14 y 15 vuelven en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) con su teorema general; el 13 lo resuelve Mathlib más abajo; el 19 y el 20 no vuelven). Los nombres en Lean: `dia010_impar_por_impar` (impar por impar es impar), `dia012_cuadrado_par` (si $n^2$ es par, $n$ es par), `dia013_consecutivos` ($n(n+1)$ es par), `dia014_divide_trans` y `dia015_combinacion` (divisibilidad), `dia019_sin_maximo` (no hay un entero máximo) y `dia020_euler` (el polinomio de Euler no siempre da primos).

### La trampa de `Even` y de `Odd`

En papel «$m$ es par» se escribe $m=2r$. En Lean, **no**: es `m = r + r`. Y «impar» es `m = 2 * k + 1`. Se puede ver pidiéndole a Lean la definición con `#print`:

```
#print Even
#print Odd
```

```
def Even.{u_2} : {α : Type u_2} → [Add α] → α → Prop :=
fun {α} [Add α] a => ∃ r, a = r + r
def Odd.{u_2} : {α : Type u_2} → [Semiring α] → α → Prop :=
fun {α} [Semiring α] a => ∃ k, a = 2 * k + 1
```

`Even` pide solo una suma (`[Add α]`); `Odd` necesita un `2` y un `1` (`[Semiring α]`). Es una trampa si escribes como en papel: con `hr : m = 2 * r` el testigo no encaja.

```
example (m r : ℤ) (h : m = 2 * r) : Even m := ⟨r, h⟩
```

```
error: Application type mismatch: The argument
  h
has type
  m = 2 * r
but is expected to have type
  m = r + r
in the application
  Exists.intro r h
```

La salida es cerrar la diferencia con una cuenta: `⟨r, by omega⟩` (o `by rw [h]; ring`). El mensaje de error dice con exactitud qué esperaba (`m = r + r`) y qué recibió. Es el tipo de error que se evita leyendo `#print`.

### Día 13: dos consecutivos tienen un par

El día 13 dice que $n(n+1)$ es par. Mathlib lo tiene como `Int.even_mul_succ_self`, y se usa en una línea (el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) enseña a encontrar nombres así):

```
theorem dia013_consecutivos (n : ℤ) : Even (n * (n + 1)) := Int.even_mul_succ_self n
```

La versión sin la biblioteca separa por casos: cada entero es par o impar (`Int.even_or_odd n`), y en cada caso se da el testigo, que sale de factorizar.

```
example (n : ℤ) : Even (n * (n + 1)) := by
  rcases Int.even_or_odd n with ⟨k, hk⟩ | ⟨k, hk⟩
  · exact ⟨k * (n + 1), by rw [hk]; ring⟩
  · exact ⟨(k + 1) * n, by rw [hk]; ring⟩
```

En el primer caso, `n = k + k` y `n * (n + 1) = (k * (n + 1)) + (k * (n + 1))`. En el segundo, `n = 2k + 1` y `n + 1 = 2k + 2`, así que `n * (n + 1) = (k + 1) * n + (k + 1) * n`. Los dos terminan con `rw` y `ring`.

### Día 14: divisibilidad es transitiva

`a ∣ b` (se escribe `\|`, y se lee «$a$ divide a $b$») significa que existe un $k$ con `b = a * k`. El día 14 dice que si $a$ divide a $b$ y $b$ divide a $c$, entonces $a$ divide a $c$. En papel: $b=ak$, $c=bl$, luego $c=a(kl)$.

```
theorem dia014_divide_trans {a b c : ℤ} (h₁ : a ∣ b) (h₂ : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h₁
  obtain ⟨l, hl⟩ := h₂
  refine ⟨k * l, ?_⟩
  rw [hl, hk]
  ring
```

| En papel | En Lean | Panel después |
|---|---|---|
| $b=ak$ | `obtain ⟨k, hk⟩ := h₁` | `k : ℤ`, `hk : b = a * k` |
| $c=bl$ | `obtain ⟨l, hl⟩ := h₂` | `l : ℤ`, `hl : c = b * l`; meta `⊢ a ∣ c` |
| El cociente es $kl$ | `refine ⟨k * l, ?_⟩` | meta `⊢ c = a * (k * l)` |
| Sustituyo $c$ y $b$ | `rw [hl, hk]` | meta `⊢ a * k * l = a * (k * l)` |
| Es asociatividad | `ring` | No quedan metas |

El último paso, `a * k * l = a * (k * l)`, también se cierra reescribiendo con el lema `mul_assoc : a * b * c = a * (b * c)` en el sentido en que está escrito (`rw [hl, hk, mul_assoc]`); o al revés, con `← mul_assoc`, si el que está a la vista es el lado derecho.

El laboratorio siguiente repasa el sentido de `rw` de la sección 2 (`rw [h]` o `rw [← h]`), el mismo que decide entre `mul_assoc` y `← mul_assoc` aquí.

> **Laboratorio interactivo: Izquierda o derecha: resuelve una meta con el menor número de reescrituras**
>
> Hay seis metas con hipótesis y reglas de reescritura. En cada una, arma una secuencia de `rw` eligiendo la regla y su sentido (derecha o `←`); la meta se cierra cuando los dos lados quedan idénticos. Cuando la cierres, la página dice cuántos pasos usaste y cuántos necesitaba una solución mínima (que calculó con una búsqueda), y muestra la línea de Lean. Si te equivocas de sentido no pasa nada: puedes deshacer. Simulación: el Lean verdadero está en las prácticas.
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-4

### Día 15: combinación lineal

El día 15: si $a$ divide a $b$ y a $c$, divide a $b x + c y$ para cualquier $x$ e $y$. En papel: $b=ak$, $c=al$, luego $bx+cy=a(kx+ly)$.

```
theorem dia015_combinacion {a b c : ℤ} (hb : a ∣ b) (hc : a ∣ c) (x y : ℤ) :
    a ∣ b * x + c * y := by
  obtain ⟨k, hk⟩ := hb
  obtain ⟨l, hl⟩ := hc
  exact ⟨k * x + l * y, by rw [hk, hl]; ring⟩
```

En Mathlib hay una versión corta con las propiedades ya demostradas de los divisores (`dvd_add` y `dvd_mul_of_dvd_left`); el cap. 9 muestra esa versión y cómo se encuentra `dvd_add` con Loogle. Fíjate en cómo `rw [hk, hl]` no se confunde: reemplaza `b` por `a * k` y `c` por `a * l` donde aparecen.

### Días 19 y 20: un testigo y un contraejemplo

El día 19 dice que no hay un entero máximo: para cada $n$ hay un $m$ mayor. El testigo es $n+1$, y la desigualdad $n<n+1$ la cierra `omega`.

```
theorem dia019_sin_maximo : ∀ n : ℤ, ∃ m, n < m := fun n ↦ ⟨n + 1, by omega⟩
```

El día 20 es el polinomio de Euler, $n^2+n+41$, que da un primo para $n=0,1,\dots,39$ y hace pensar que los da siempre. El teorema dice que **no**, y basta un valor que falle: $n=40$ da $40^2+40+41=1681=41\cdot41$.

```
theorem dia020_euler : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) := by
  intro h
  have h40 := h 40
  norm_num at h40
```

`intro h` supone la afirmación para todos los $n$. `have h40 := h 40` la usa con $n=40$ y da `Nat.Prime (40 ^ 2 + 40 + 41)`. Y `norm_num at h40` calcula el número, ve que no es primo y vuelve falsa la hipótesis: cierra la meta `False`. Aquí `norm_num` hizo dos trabajos: la cuenta y decidir si 1681 es primo.

### El plan de los días 10 y 12

Los días 10 y 12 se resuelven con lo mismo que el 9 y el 14, y son la práctica. Para el 12, en papel: si $n$ no es par, es impar, $n=2k+1$, y $n^2=2(2k^2+2k)+1$ es impar. El plan se ve como un árbol: la meta arriba y, debajo, lo que queda al separar en casos.

*Diagrama: **El árbol del día 12.** Arriba, la meta `Even n` con la hipótesis `h : Even (n ^ 2)`. `rcases Int.even_or_odd n` la parte en dos ramas. En la rama par, `hn : Even n` es justo la meta y `exact hn` la cierra. En la rama impar, `hk : n = 2 * k + 1` y la meta no se puede cumplir: `exfalso` la cambia por `False`, se calcula $n^2=2(2k^2+2k)+1$ con `rw` y `ring`, y `omega` ve que es incompatible con `n ^ 2 = r + r`.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-8))

### La práctica: producto de impares y cuadrado par

### Práctica (en el navegador): Demuestra el día 10 y el día 12 en el editor en línea

Abre https://live.lean-lang.org/ y pega el esqueleto. El día 10 dice que el producto de dos impares es impar; el día 12, que si $n^2$ es par, entonces $n$ es par. Para el primero, abre las dos hipótesis con `obtain`, propón el testigo $2ab+a+b$ y deja que `ring` haga la cuenta. Para el segundo, separa en casos con `Int.even_or_odd n`: el caso par es la meta, y el impar lleva a una contradicción (`exfalso`) porque $(2k+1)^2$ es impar.

```
theorem dia010_impar_por_impar (m n : ℤ) (hm : Odd m) (hn : Odd n) : Odd (m * n) := by
  obtain ⟨a, ha⟩ := hm
  obtain ⟨b, hb⟩ := hn
  sorry

theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  rcases Int.even_or_odd n with hn | ⟨k, hk⟩
  · exact hn
  · exfalso
    sorry
```

**Qué observar:** qué parte es una idea tuya (el testigo $2ab+a+b$, el caso par/impar) y qué parte resuelve la aritmética automática (`ring` comprueba la identidad, `omega` cierra la contradicción entre «$n^2=r+r$» y «$n^2$ es $2(\ldots)+1$»). Cambia el testigo por uno equivocado, como $a+b$, y lee el error de `ring`.

**Solución**

```
theorem dia010_impar_por_impar (m n : ℤ) (hm : Odd m) (hn : Odd n) : Odd (m * n) := by
  obtain ⟨a, ha⟩ := hm
  obtain ⟨b, hb⟩ := hn
  refine ⟨2 * a * b + a + b, ?_⟩
  rw [ha, hb]
  ring

theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  rcases Int.even_or_odd n with hn | ⟨k, hk⟩
  · exact hn
  · exfalso
    obtain ⟨r, hr⟩ := h
    have h2 : n ^ 2 = 2 * (2 * k ^ 2 + 2 * k) + 1 := by
      rw [hk]
      ring
    omega
```

En el segundo, `omega` no multiplica: toma `n ^ 2` y `k ^ 2` como letras sueltas y ve que `hr` (`n ^ 2 = r + r`) y `h2` (`n ^ 2 = 2 * (…) + 1`) no pueden valer a la vez, porque uno es par y el otro impar. Hay una versión de una línea con Mathlib, `(Int.even_pow' two_ne_zero).mp h`, que el cap. 9 encuentra con Loogle.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Demuestra `0 + n = n` para `n : ℕ`, con una táctica que no sea `rfl` (que ya sabemos que falla).

**Pista**

`simp`, `omega` y `ring` la cierran las tres.

**Solución**

```
example (n : ℕ) : 0 + n = n := by
  simp
```

Con `omega` o con `ring` también sale. `rfl` no puede porque la suma se define mirando el segundo sumando.

**Ejercicio 5.2** ★☆☆. Con `h₁ : a = b + 1` y `h₂ : b = 2` (enteros), demuestra `a = 3` reescribiendo en la meta.

**Pista**

`rw [h₁]` cambia `a`; `rw [h₂]` cambia `b`; los números los cierra `norm_num`.

**Solución**

```
example (a b : ℤ) (h₁ : a = b + 1) (h₂ : b = 2) : a = 3 := by
  rw [h₁, h₂]
  norm_num
```

Con `omega` sale sin reescribir: `by omega`.

**Ejercicio 5.3** ★☆☆. Demuestra con un `calc` que si $a<b$ y $b\le c$, entonces $a<c$ (en ℕ).

**Pista.** La primera relación es `<`, la segunda `≤`; la cadena entera es `<`.

**Solución**

```
example (a b c : ℕ) (h₁ : a < b) (h₂ : b ≤ c) : a < c := by
  calc a < b := h₁
    _ ≤ c := h₂
```

**Ejercicio 5.4** ★★☆. Demuestra que si $m$ es impar, $m+1$ es par (en ℤ).

**Pista.** Abre con `obtain ⟨a, ha⟩ := h`; el testigo es `a + 1` y la meta es `m + 1 = a + 1 + (a + 1)`.

**Solución**

```
example (m : ℤ) (h : Odd m) : Even (m + 1) := by
  obtain ⟨a, ha⟩ := h
  exact ⟨a + 1, by omega⟩
```

**Ejercicio 5.5** ★★☆. Demuestra que si $a$ divide a $b$, entonces $a$ divide a $b\cdot c$.

**Pista**

`obtain ⟨k, hk⟩ := h`; el cociente nuevo es `k * c`.

**Solución**

```
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  obtain ⟨k, hk⟩ := h
  exact ⟨k * c, by rw [hk]; ring⟩
```

**Ejercicio 5.6** ★★☆. El día 20 usa $n=40$. Encuentra otro testigo para el mismo teorema, de la forma $41k$, y compruébalo con Lean.

**Pista.** Con $n=41$: $41^2+41+41=41\cdot43$.

**Solución**

```
example : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) := by
  intro h
  have h41 := h 41
  norm_num at h41
```

**Ejercicio 5.7** ★★★. Demuestra que la afirmación «para todos $n, m$ naturales, $n-m+m=n$» es falsa.

**Pista.** Busca el contraejemplo que te dio `omega` en la sección 5: $m>n$. Prueba con $n=0$ y $m=1$.

**Solución**

```
example : ¬ ∀ n m : ℕ, n - m + m = n := by
  intro h
  have h01 := h 0 1
  omega
```

Con $n=0$ y $m=1$, `0 - 1 + 1` es `1` (la resta trunca a `0`), y la afirmación dice `1 = 0`.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿qué táctica lo cierra?

```
Dame diez metas de aritmética en Lean 4 con Mathlib, con su contexto (hipótesis y tipos). Para cada una, yo te diré cuál de `norm_num`, `ring`, `omega` y `linarith` la cierra y por qué. Corrige mis respuestas y, cuando me equivoque, dime qué rasgo de la meta debí mirar (el tipo de números, si hay hipótesis, si hay productos de letras). No me des la solución antes de que responda.
```

### Prompt para la IA: Revisa mi demostración con `calc`

```
Voy a pegarte una demostración en Lean con un `calc` de varios pasos. Dime solo cuál es el primer eslabón cuya justificación no alcanza y por qué (¿la cuenta está mal, falta una hipótesis, o la relación es más fuerte que la justificación?). No lo arregles hasta que te lo pida.
```

## La idea clave

Casi toda la matemática de cada día es reemplazar iguales por iguales y hacer cuentas. En Lean, `rfl` cubre lo que se calcula, `rw` sustituye según una igualdad (en el sentido que digas), `calc` encadena pasos con su razón, y `simp?` y las tácticas de cuenta cierran el resto, con una regla para elegir: números concretos, `norm_num`; identidades de álgebra, `ring`; enteros con hipótesis, `omega`; desigualdades con hipótesis, `linarith`. **La idea la pones tú; la cuenta se la dejas a una táctica que deja una demostración verificable.**

## Pruébate

### Pruébate

- **¿Por qué `rfl` cierra `n + 0 = n` y no `0 + n = n`?**
  Respuesta: La suma se define mirando el segundo sumando: con `n + 0` hay una regla que aplicar; con `0 + n` no se sabe si `n` es cero o un siguiente.
- **¿Qué da `(2 : ℕ) - 3` en Lean?**
  Respuesta: `0`: la resta de naturales trunca cuando el resultado sería negativo.
- **Con `h : x = 3`, ¿qué hace `rw [h]` en la meta `x + x = 6`?**
  Respuesta: Cambia todas las `x` por `3`: queda `3 + 3 = 6`.
- **¿Qué hace `rw [← h]` con `h : x + 1 = y` en la meta `y = x + 1`?**
  Respuesta: Lee `h` al revés: cambia `y` por `x + 1`, y la meta queda `x + 1 = x + 1`, que se cierra sola.
- **¿Qué relación da un `calc` con pasos `≤`, `<` y `=`?**
  Respuesta: `<`: basta un paso estricto para que la cadena entera lo sea.
- **¿Por qué `ring` no cierra `a + 1 = b + 1` con `h : a = b`?**
  Respuesta: `ring` no usa hipótesis; solo comprueba identidades que valen siempre.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo hace `ring` para comprobar una igualdad entre polinomios sin probar valores, y qué estructura de datos usa por dentro?
   Pista: busca «ring tactic Mathlib normal form» y «proving equalities in a commutative ring».
2. ¿Qué es la aritmética de Presburger y por qué es decidible mientras que la aritmética con productos no lo es?
   Pista: busca «Presburger arithmetic decidability» y el «omega test».
3. ¿Por qué la suma de naturales se define por recursión sobre el segundo argumento, y qué cambia si fuera sobre el primero?
   Pista: busca «Nat.add definition Lean» y «Peano addition».
4. ¿Qué significan beta, delta, eta y iota en la «igualdad por definición» del núcleo de Lean?
   Pista: busca «definitional equality Lean conversion rules».
5. ¿Qué condiciones debe cumplir un conjunto de reglas de reescritura para que el resultado no dependa del orden (confluencia y terminación)?
   Pista: busca «confluent terminating rewriting system».

## Para saber más

### Para saber más

- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) · el libro oficial; los capítulos de tácticas cubren rw, calc y simp, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · el libro de la comunidad, con la sección «Calculating» sobre rw, ring y calc, en inglés
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · un juego para aprender rw y la inducción con los naturales, en inglés
- [El editor en línea de Lean](https://live.lean-lang.org/) · donde se hacen las prácticas, sin instalar nada
- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · busca add_comm, mul_assoc, Int.even_or_odd y todas las demás, en inglés
- [Loogle](https://loogle.lean-lang.org/) · busca teoremas por su forma, por ejemplo ?a + ?b = ?b + ?a, en inglés
- [Referencia de Lean](https://lean-lang.org/doc/reference/latest/) · el manual del lenguaje, con las tácticas omega, simp y decide, en inglés

---

# Inducción y tipos inductivos

*Los números naturales no son una lista de objetos sueltos: se fabrican con dos piezas, cero y «el siguiente». Ese hecho, y no un truco aparte, es lo que hace funcionar la inducción. Este capítulo define el tipo de los naturales a mano, deja que Lean escriba su principio de inducción, define funciones por recursión (y mira por qué Lean exige que terminen), demuestra por inducción los días 40 a 44 de la galería, y extiende la idea a listas, árboles y reglas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/06-induccion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una fila de fichas de dominó cae entera si cae la primera y cada ficha derriba a la siguiente: basta revisar esas dos condiciones, no las mil fichas. La **inducción matemática** (*mathematical induction*) es ese argumento aplicado a una afirmación $P(n)$: se prueba el **caso base** (*base case*) $P(0)$ y el **paso inductivo** (*inductive step*) «si vale $P(n)$, vale $P(n+1)$», y se concluye $P(n)$ para todo natural $n$.

Esta es la demostración en papel del día 40 de la galería, la fórmula de Gauss, con el 2 a la izquierda para no dividir (en los naturales la división trunca; el cap. 5 lo explica):

**Observación 6.1** (La galería). **Días 40 a 43** (entran aquí; vuelven en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)): Gauss, la suma geométrica, Bernoulli y $n<2^n$. El **día 44**, el buen orden, entra con la inducción fuerte. Vienen del [tomo 1 de 365 demostraciones](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), en preparación.

**Teorema 6.2** (día 40, la suma de Gauss). Para todo natural $n$, $2\,(0+1+\dots+n)=n\,(n+1)$.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/lean/06-induccion.html#lean06-gauss).** Por inducción sobre $n$. *Base* ($n=0$): la suma tiene un solo sumando, $0$, y $2\cdot0=0=0\cdot1$. *Paso*: supongamos $2(0+\dots+n)=n(n+1)$. Entonces

$$
2\bigl(0+\dots+n+(n+1)\bigr)=2(0+\dots+n)+2(n+1)=n(n+1)+2(n+1)=(n+1)(n+2),
$$

y esa es la afirmación para $n+1$. $\blacksquare$

∎

Fíjate en que el paso usa la hipótesis **una sola vez**. El capítulo muestra de dónde sale ese esquema (de cómo se *define* ℕ), cómo lo escribe Lean y qué otros objetos lo admiten.

## Los naturales como tipo inductivo: cero y sucesor

> **Imagínalo así.** Una caja con solo dos tipos de pieza: una **pieza base** («cero»), que no se apoya en nada, y una **pieza «un piso más»** («sucesor»), que se coloca sobre cualquier torre ya armada. Toda torre se armó de una sola manera, y para demostrar algo de todas las torres basta mirar qué pasa con cada tipo de pieza.

Un **tipo inductivo** (*inductive type*) es un tipo que se define dando sus **constructores** (*constructors*): las formas de fabricar elementos. Aquí construimos nuestra copia de los naturales, `MiNat`, en un **espacio de nombres** (*namespace*) llamado `Curso`, para no chocar con el ℕ de Lean (los tipos se explican en el cap. 1 y el [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) los une con las proposiciones):

```
namespace Curso

inductive MiNat where
  | cero : MiNat
  | sucesor : MiNat → MiNat

def dos : MiNat := MiNat.sucesor (MiNat.sucesor MiNat.cero)

#check dos
#check MiNat.rec

end Curso
```

La definición dice: `cero` es un `MiNat`, y si `n` es un `MiNat`, entonces `sucesor n` también lo es (la flecha `→` se lee «recibe un `MiNat` y devuelve un `MiNat`»). `dos` es `sucesor (sucesor cero)`. Las dos últimas líneas piden a Lean el tipo de `dos` y el del **recursor** (*recursor*), que es el principio de inducción que Lean escribió solo (una función que, dados los casos, entrega el resultado para cualquier elemento del tipo):

```
Curso.dos : MiNat
Curso.MiNat.rec.{u} {motive : MiNat → Sort u} (cero : motive MiNat.cero)
  (sucesor : (a : MiNat) → motive a → motive a.sucesor) (t : MiNat) : motive t
```

*Diagrama: **Cada natural se construye de una sola manera.** El 0 es `cero`; el 1 es `sucesor cero`; el 2, `sucesor (sucesor cero)`, y así sin fin. Las flechas rojas son el constructor `sucesor`; la caja verde es la pieza que no recibe nada. Es la leyenda del curso: el verde es lo que está resuelto, el rojo lo que transforma.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-1))

Lectura de la salida, pieza por pieza. `motive` (la «propiedad») es la afirmación $P$ que quieres probar: convierte cada `MiNat` en una afirmación. El argumento `cero` pide `motive cero`: el caso base. El argumento `sucesor` pide una función que, dado `a` y una demostración de `motive a` (la **hipótesis de inducción**, *induction hypothesis*), produzca una de `motive a.sucesor`: el paso. Con las dos entregas, el recursor da `motive t` **para cualquier `t`**. Es el esquema del dominó, y Lean lo fabricó a partir de la definición.

*Diagrama: **El principio de inducción, en papel y en Lean.** A la izquierda, el esquema de siempre: caso base, paso, conclusión. A la derecha, los tres argumentos de `MiNat.rec`: uno por cada constructor y la conclusión. Las líneas punteadas emparejan cada pieza de papel con su pieza de Lean. Las cajas con borde azul son lo que Lean genera; las verdes, lo que se obtiene.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-2))

Un detalle: el recursor dice `Sort u` y no `Prop`. `Sort u` abarca a la vez `Prop` (proposiciones) y `Type` (datos). Si `motive` es una afirmación (`Prop`), el recursor *demuestra* por inducción; si es un tipo de datos, *define una función* por recursión. Es la misma idea vista de las dos maneras de la correspondencia entre demostraciones y programas del [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html). Y un tipo cuyos constructores no tienen hijos del mismo tipo (como `Bool`) tiene un recursor sin hipótesis de inducción: solo casos.

Lean dice lo mismo de ℕ; la consulta es real:

```
#print Nat
#check @Nat.rec
#check @Bool.rec
```

```
inductive Nat : Type
number of parameters: 0
constructors:
Nat.zero : ℕ
Nat.succ : ℕ → ℕ
@Nat.rec : {motive : ℕ → Sort u_1} → motive Nat.zero → ((n : ℕ) → motive n → motive n.succ) → (t : ℕ) → motive t
@Bool.rec : {motive : Bool → Sort u_1} → motive false → motive true → (t : Bool) → motive t
```

ℕ *es* un tipo inductivo, con constructores `Nat.zero` y `Nat.succ`; los numerales `0`, `1` y la notación `n + 1` son escritura cómoda sobre ellos. En papel, el principio de inducción es un axioma de Peano (1889; Dedekind lo formuló en 1888). En Lean es una **consecuencia de la definición**.

Lean prueba además que la definición no tiene sorpresas: dos constructores distintos nunca dan el mismo elemento, y cada constructor es inyectivo (de `sucesor a = sucesor b` sale `a = b`).

```
example : MiNat.cero ≠ MiNat.sucesor MiNat.cero := by
  intro h
  cases h

example (a b : MiNat) (h : MiNat.sucesor a = MiNat.sucesor b) : a = b := by
  injection h
```

`cases h` examina los constructores posibles de la igualdad imposible `cero = sucesor cero` y no encuentra ninguno; `injection` extrae `a = b`. Son tácticas (el [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html) las presenta) que Lean tiene para cualquier tipo inductivo.

## Funciones por recursión y por qué terminan

> **Imagínalo así.** Una muñeca rusa. Para saber cuántas muñecas hay dentro de la $n$ te basta abrirla, contar una y preguntar por la de adentro, que es más pequeña. Funciona porque, tarde o temprano, abres una muñeca vacía. Si fueran cada vez más grandes, no acabarías nunca.

Una **función recursiva** (*recursive function*) se llama a sí misma sobre una pieza más chica de su argumento: es la hermana de la inducción (la demostración usa la hipótesis para «n» y prueba «n + 1»; la función usa el valor en «n» y calcula el de «n + 1»). La función `suma` de la galería calcula $0+1+\dots+n$:

```
def suma : ℕ → ℕ
  | 0 => 0
  | n + 1 => suma n + (n + 1)

#eval suma 3
#eval suma 10
```

Una línea por constructor: `suma 0 = 0` y `suma (n + 1) = suma n + (n + 1)`. Lean imprime `6` y `55`. Para calcular `suma 3` la definición baja de `3` a `0` y después arma el resultado de vuelta:

*Diagrama: **Cómo se calcula `suma 3`.** Hacia abajo (rojo), cada llamada pide la suma de un natural más chico. Al llegar a `suma 0 = 0` (verde) no hay más llamadas. Hacia arriba (azul) se arma el resultado: `suma 1 = 1`, `suma 2 = 3`, `suma 3 = 6`. Termina porque una cadena de naturales que baja tiene que acabar.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-3))

En un lenguaje de programación una función puede no terminar nunca. En Lean no puede: una que no termina permitiría «demostrar» cualquier cosa (`def prueba (n : ℕ) : False := prueba n` parecería decir «para cualquier n, `False`»). Por eso Lean exige que cada definición recursiva **termine**, y no lo hace por fe: lo demuestra. Antes de ver cómo, decide tú.

> **Laboratorio interactivo: ¿Termina? Decide si una función recursiva baja en cada llamada**
>
> Elige una de las ocho funciones (A a H) y mira su definición en Lean. Prueba valores de $n$ con el deslizador y «Seguir las llamadas»: se muestra el argumento de cada llamada. Después decide, para **todos** los $n$ y no solo para el que probaste: «Termina siempre», «No termina para algún $n$» o «Nadie lo sabe». Pulsa «Comprobar»: la respuesta, la razón y lo que respondería Lean (si la acepta o la rechaza, y con qué mensaje) aparecen solo entonces. Cuidado: en los naturales $0-2=0$ y la división es entera.
>
> Tu decisión sobre la función, para todos los n:
>
> Panel simulado: el Lean verdadero está en la práctica. Los mensajes de error de las funciones rechazadas son los que da Lean 4.37.1.
>
> Se usa en la página: https://aaramirez.github.io/lean/06-induccion.html#06-lab-1

### Qué hace Lean con una recursión

Lean intenta, en orden, tres cosas (la figura las resume).

1. **Recursión estructural** (*structural recursion*): la llamada se hace sobre una pieza del argumento, como `n` dentro de `n + 1` (el caso de `suma`). Siempre termina y no pide demostración.
2. **Una táctica automática** (`decreasing_tactic`) que intenta demostrar que el argumento baja según `<`. Resuelve casos como `n / 2`.
3. **Tu demostración**, con `termination_by` (qué cantidad baja) y `decreasing_by` (la táctica que lo demuestra).

*Diagrama: **¿Lean acepta la recursión?** Tres preguntas en orden: ¿el argumento es una pieza del original?; si no, ¿Lean prueba solo que baja?; si no, ¿lo demuestras tú? Si la respuesta a las tres es no, Lean rechaza la definición. La salida de emergencia, `partial def`, define la función pero la vuelve opaca para las demostraciones.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-4))

Veamos la tercera vía con una función que resta de dos en dos: `mitad n = n / 2` calculada con `n - 2`. Se escribe la condición `n < 2` con un nombre (`h`) para que Lean la use, y se indica que baja `n`:

```
def mitad (n : ℕ) : ℕ :=
  if h : n < 2 then 0 else mitad (n - 2) + 1
termination_by n
decreasing_by omega

def piso (n : ℕ) : ℕ :=
  if n < 2 then 0 else piso (n / 2) + 1

#eval mitad 11
#eval piso 1000
```

```
5
9
```

`termination_by n` dice «la cantidad que baja es `n`». `decreasing_by omega` usa la táctica `omega` (el cap. 5 la explica: aritmética lineal en ℕ y ℤ) para la meta que Lean le entrega: `n - 2 < n`, con `h : ¬n < 2`. `piso`, que reduce a la mitad, no necesitó nada: la táctica automática lo resuelve sola. `mitad 11` da `5` y `piso 1000` da `9`.

### Lo que Lean rechaza, y por qué

Una función que sube en lugar de bajar:

```
def malo (n : ℕ) : ℕ :=
  if n = 0 then 0 else malo (n + 1)
```

```
error: fail to show termination for
  malo
with errors
failed to infer structural recursion:
Cannot use parameter n:
  failed to eliminate recursive application
    malo (n + 1)

failed to prove termination, possible solutions:
  - Use `have`-expressions to prove the remaining goals
  - Use `termination_by` to specify a different well-founded relation
  - Use `decreasing_by` to specify your own tactic for discharging this kind of goal
n : ℕ
h✝ : ¬n = 0
⊢ False
```

Lectura, de arriba abajo: «no se pudo mostrar que termina» (*fail to show termination*); intentó recursión estructural y no pudo; buscó una demostración de que el argumento baja y se quedó con la meta `⊢ False`, con `n : ℕ` y `h✝ : ¬n = 0` (`✝` marca un nombre que Lean inventó). La meta es `False` porque, con `n ≠ 0`, `n + 1 < n` es imposible. Las «posibles soluciones» son la vía 3 de arriba.

Escribir `decreasing_by omega` no arregla una función falsa:

```
def malo2 (n : ℕ) : ℕ :=
  if n = 0 then 0 else malo2 (n + 1)
termination_by n
decreasing_by omega
```

```
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  a ≥ 1
where
 a := ↑n
```

`omega` dice la verdad: hay un contraejemplo (cualquier `n ≥ 1`). Lean no acepta una promesa que no puede comprobar.

Hay un caso más delicado. La función de Collatz divide entre 2 si `n` es par y calcula `3 * n + 1` si es impar, y cuenta los pasos hasta llegar a 1:

```
def collatz (n : ℕ) : ℕ :=
  if n ≤ 1 then 0
  else if n % 2 = 0 then collatz (n / 2) + 1
  else collatz (3 * n + 1) + 1
```

```
error: fail to show termination for
  collatz
with errors
…
n : ℕ
h✝¹ : ¬n ≤ 1
h✝ : ¬n % 2 = 0
⊢ 3 * n + 1 < n
```

(Se omiten las líneas iguales a las del mensaje anterior.) Lean pide demostrar `3 * n + 1 < n`, que es falso. Que no se acepte **no** significa que no termine: la conjetura de Collatz (Lothar Collatz, 1937) afirma que siempre llega a 1, y nadie la ha demostrado ni refutado. Y decidir en general si un programa termina es el **problema de la parada** (*halting problem*), que Turing mostró en 1936 que ningún procedimiento general resuelve (lo explica [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html)). Por eso el verificador de Lean es **conservador**: solo acepta lo que puede demostrar.

Si de todos modos necesitas la función, `partial def` la define sin exigir terminación:

```
partial def collatz (n : ℕ) : ℕ :=
  if n ≤ 1 then 0
  else if n % 2 = 0 then collatz (n / 2) + 1
  else collatz (3 * n + 1) + 1

#eval collatz 27
```

```
111
```

(El número 27 tarda 111 pasos en llegar a 1.) El precio: dentro de una demostración Lean ya no puede mirar adentro de la definición.

```
theorem collatz_uno : collatz 1 = 0 := by
  unfold collatz
  simp
```

```
error: Tactic `unfold` failed to unfold `collatz` in
  collatz 1 = 0
```

## La táctica induction y la hipótesis de inducción

> **Imagínalo así.** Una escalera: para subir hasta el escalón $n+1$ te basta saber subir uno más desde el $n$, siempre que alguna vez hayas puesto el pie en el primero. La hipótesis de inducción es «ya estoy en el escalón $n$»; el paso es «desde aquí sé subir al siguiente».

Antes de ver `induction`, juega con las dos piezas del dominó: quita una y mira hasta dónde llega la demostración.

> **Laboratorio interactivo: Fichas de dominó: quita el caso base o el paso y mira hasta dónde llega la demostración**
>
> Hay catorce fichas. Con las dos casillas marcadas, caen todas. Desmarca «caso base» y no cae ninguna; desmarca «paso» y solo cae la primera. Con el deslizador, haz que el paso falle entre la ficha $k$ y la $k+1$: cae hasta la $k$ y se detiene. Pulsa «Empujar la ficha 0» para ver caer las fichas. Debajo, la demostración en Lean cambia: si quitas una pieza, Lean no acepta la demostración y da el error real de esa alternativa que falta.
>
> Panel simulado: el Lean verdadero está en la práctica. Los mensajes de error son los que da Lean 4.37.1 con una alternativa de `induction` sin escribir.
>
> Se usa en la página: https://aaramirez.github.io/lean/06-induccion.html#06-lab-2

La táctica `induction n with` aplica el recursor del tipo de `n`. Se escribe una **alternativa** (`| zero => …`, `| succ n ih => …`) por cada constructor, con los nombres que quieras. Un primer ejemplo, sobre la función `suma` (repetida en el bloque para que compile sola): «el doble de la suma es $n(n+1)$».

```
def suma : ℕ → ℕ
  | 0 => 0
  | n + 1 => suma n + (n + 1)

theorem suma_gauss (n : ℕ) : 2 * suma n = n * (n + 1) := by
  induction n with
  | zero => rfl
  | succ n ih =>
    simp only [suma]
    rw [mul_add, ih]
    ring
```

Línea por línea. `induction n with` abre dos metas, una por constructor de ℕ. En `| zero => rfl` la meta es `2 * suma 0 = 0 * (0 + 1)`, y `rfl` la cierra porque ambos lados valen `0`. En `| succ n ih =>` Lean llama `n` al número anterior e `ih` (de *induction hypothesis*) a la afirmación para ese `n`. `simp only [suma]` despliega la definición una vez; `rw [mul_add, ih]` reparte el 2 y sustituye `2 * suma n` por `n * (n + 1)`; `ring` termina el álgebra. (El cap. 5 presenta `rw`, `simp` y `ring`.)

*Diagrama: **El panel de metas antes y después de `induction n with`.** Antes: una meta, para un `n` cualquiera. Después: dos metas, una por constructor. El caso `zero` pide la base; el caso `succ` entrega `n` y la hipótesis `ih` (resaltada) y pide la afirmación para `n + 1`. La hipótesis de inducción es lo que se *supone* en el paso.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-5))

Lo que se supone en el paso es esto: **`ih` es la propia afirmación, para el `n` anterior**, no para `n + 1`. El trabajo del paso es llegar de `ih` a la meta usándola, **exactamente una vez** si todo va bien.

¿Y si falta una alternativa? Lean lo avisa con un error real:

```
example (n : ℕ) : n = n := by
  induction n with
  | zero => rfl
```

```
error: Alternative `succ` has not been provided
```

### El día 40, línea por línea

La misma demostración con la suma estándar de Mathlib, `∑ i ∈ Finset.range (n + 1), i` (la suma de $i$ para $i$ desde $0$ hasta $n$). `∑` es la **sumatoria** (*summation*) y `Finset` un **conjunto finito** (*finite set*), el tipo de Mathlib para colecciones con un número finito de elementos; `Finset.range (n + 1)` es el conjunto `{0, 1, …, n}`. Para ver cada estado del panel, cortamos el `rw` en tres líneas:

```
theorem dia040_gauss (n : ℕ) :
    2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [Finset.sum_range_succ]
    rw [mul_add]
    rw [ih]
    ring
```

La tabla pone, en cada fila, lo que dice el papel, la línea de Lean y el panel de metas que muestra el editor después de ejecutarla (en el caso `succ`, `n` y `ih` están siempre; `ih` dice `2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1)`):

```
1. Papel: Quiero el enunciado para cualquier n
   Lean:  (antes de induction)
   Panel: n : ℕ ⊢ 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1)

2. Papel: Base, n=0: 2·0=0·1
   Lean:  | zero => simp
   Panel: case zero ⊢ 2 * ∑ i ∈ Finset.range (0 + 1), i = 0 * (0 + 1); simp la cierra

3. Papel: Paso: quiero el enunciado para n+1
   Lean:  | succ n ih =>
   Panel: ⊢ 2 * ∑ i ∈ Finset.range (n + 1 + 1), i = (n + 1) * (n + 1 + 1)

4. Papel: Separo el último sumando n+1
   Lean:  rw [Finset.sum_range_succ]
   Panel: ⊢ 2 * (∑ x ∈ Finset.range (n + 1), x + (n + 1)) = (n + 1) * (n + 1 + 1)

5. Papel: Reparto el 2
   Lean:  rw [mul_add]
   Panel: ⊢ 2 * ∑ x ∈ Finset.range (n + 1), x + 2 * (n + 1) = (n + 1) * (n + 1 + 1)

6. Papel: Uso la hipótesis, una vez
   Lean:  rw [ih]
   Panel: ⊢ n * (n + 1) + 2 * (n + 1) = (n + 1) * (n + 1 + 1)

7. Papel: Álgebra
   Lean:  ring
   Panel: No quedan metas
```

`Finset.range (n + 1)` es `{0, 1, …, n}`, y `Finset.sum_range_succ` dice que la suma hasta `n + 1` es la suma hasta `n` más el último término. Con la lista a mano, recorre la demostración en el laboratorio:

> **Laboratorio interactivo: La suma de 1 a n en papel, en dibujo y en Lean, sincronizada**
>
> Avanza con «Siguiente» o con el deslizador de línea: cada paso resalta la frase del papel, la línea de Lean y el panel de metas, y repinta el dibujo. Los puntos forman un rectángulo de $n$ por $n+1$: una escalera de un color y otra del otro color suman $2(0+1+\dots+n)$. En el paso, el rectángulo crece una fila y una columna (los puntos rojos, $2(n+1)$ en total). Mueve $n$ y mira los números de la lectura.
>
> Panel simulado: el Lean verdadero está en la práctica. Los estados del panel de metas son los que muestra Lean 4.37.1 con esta demostración.
>
> Se usa en la página: https://aaramirez.github.io/lean/06-induccion.html#06-lab-3

Antes de `induction` conviene dejar la meta en una forma donde la hipótesis encaje. Ese es el caso del día 41. La geométrica, para $r\neq 1$:

$$
\sum_{i=0}^{n} r^{i}=\frac{1-r^{n+1}}{1-r}\tag{6.1}
$$

Dividir en ℝ es una operación más delicada que multiplicar, así que primero se pasa el denominador al otro lado (`eq_div_iff`: «$a=b/c$ equivale a $a\cdot c=b$», para $c\ne0$) y después se induce:

```
theorem dia041_geometrica (r : ℝ) (hr : r ≠ 1) (n : ℕ) :
    ∑ i ∈ Finset.range (n + 1), r ^ i = (1 - r ^ (n + 1)) / (1 - r) := by
  have h : 1 - r ≠ 0 := sub_ne_zero.mpr (Ne.symm hr)
  rw [eq_div_iff h]
  induction n with
  | zero => simp
  | succ n ih =>
    rw [Finset.sum_range_succ, add_mul, ih]
    ring
```

`hr` y `h` no cambian con `n`, así que `induction` las deja como están. El paso: se separa el último sumando, se reparte, se usa `ih` (que ahora dice «suma por $(1-r)$ igual a $1-r^{n+1}$») y `ring` cierra. El día 43, $n<2^n$, es más corto, y Mathlib ya lo trae (`Nat.lt_two_pow_self`):

```
theorem dia043_potencia (n : ℕ) : n < 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ n ih =>
    rw [pow_succ]
    omega

#check @Nat.lt_two_pow_self
```

```
@Nat.lt_two_pow_self : ∀ {n : ℕ}, n < 2 ^ n
```

`rw [pow_succ]` reescribe $2^{n+1}$ como $2^n\cdot 2$, y `omega` cierra con `ih : n < 2 ^ n`: de $n<2^n$ sale $n+1<2^n\cdot2$.

El día 42, la **desigualdad de Bernoulli** (*Bernoulli's inequality*): para $x\ge-1$, $1+nx\le(1+x)^n$. En papel: el paso es $(1+x)^{n+1}=(1+x)(1+x)^n\ge(1+x)(1+nx)=1+(n+1)x+nx^2\ge1+(n+1)x$. Aquí se usa la hipótesis y que $1+x\ge0$ (por eso hace falta $x\ge-1$). En Lean, a mano:

```
theorem dia042_bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  induction n with
  | zero => simp
  | succ n ih =>
    have h1 : 0 ≤ 1 + x := by linarith
    have h2 : 0 ≤ (n : ℝ) * x ^ 2 := by positivity
    calc 1 + ((n + 1 : ℕ) : ℝ) * x
        ≤ (1 + x) * (1 + n * x) := by push_cast; nlinarith
      _ ≤ (1 + x) * (1 + x) ^ n := mul_le_mul_of_nonneg_left ih h1
      _ = (1 + x) ^ (n + 1) := by ring
```

`calc` encadena desigualdades (el cap. 5 lo explica): la primera línea es el $\ge$ de $1+(n+1)x\le(1+x)(1+nx)$, que sale por `nlinarith` usando `h2`; la segunda aplica `ih` multiplicando por $1+x\ge0$ (`h1`); la tercera es álgebra. Mathlib tiene el enunciado más general:

```
#check @one_add_mul_le_pow

theorem bernoulli_mathlib (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n :=
  one_add_mul_le_pow (by linarith) n
```

```
@one_add_mul_le_pow : ∀ {R : Type u_1} [inst : Ring R] [inst_1 : LinearOrder R] [IsStrictOrderedRing R] {a : R},
  -2 ≤ a → ∀ (n : ℕ), 1 + ↑n * a ≤ (1 + a) ^ n
```

El enunciado de Mathlib vale en cualquier anillo ordenado y pide **`-2 ≤ a`**, no `-1 ≤ x`: la desigualdad sigue cierta en un rango más grande. Por eso la demostración usa `by linarith`, que de `hx : -1 ≤ x` obtiene `-2 ≤ x`. Mathlib es más general que el enunciado del tomo 1 (de nuevo en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)).

### Práctica (en el navegador): Demuestra los días 40, 41 y 42 en el editor en línea de Lean

Abre el editor en línea de Lean, https://live.lean-lang.org/ (gratuito y sin registro; ya trae Mathlib), o tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html). Pega este esqueleto. Los tres `sorry` marcan lo que te toca escribir; cada uno es una inducción:

```
theorem dia040_gauss (n : ℕ) :
    2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  sorry

theorem dia041_geometrica (r : ℝ) (hr : r ≠ 1) (n : ℕ) :
    ∑ i ∈ Finset.range (n + 1), r ^ i = (1 - r ^ (n + 1)) / (1 - r) := by
  sorry

theorem dia042_bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  sorry
```

1. Día 40: escribe `induction n with`, deja un `sorry` en cada alternativa y mira el panel con el cursor al final de cada una.
2. Completa `zero` y `succ`; pon el cursor después de cada `rw` y compara con la lista del capítulo.
3. Día 41: antes de `induction`, escribe `rw [eq_div_iff h]` (con `have h : 1 - r ≠ 0 := sub_ne_zero.mpr (Ne.symm hr)`).
4. Día 42: prueba también `one_add_mul_le_pow (by linarith) n`, y cambia `hx : -1 ≤ x` por `hx : -3 ≤ x`.

**Qué observar:** en cada paso, `ih` aparece en el panel y se usa **exactamente una vez**. Si la meta no se parece a `ih`, falta un `rw` que la acomode, no otra hipótesis. Con `-3 ≤ x`, `linarith` ya no obtiene `-2 ≤ x` y Lean da un error de `linarith`.

**Solución.** Los tres teoremas completos (el día 41 empieza pasando el denominador con `eq_div_iff`; el 42 usa la hipótesis y que $1+x\ge0$):

```
theorem dia040_gauss (n : ℕ) :
    2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring

theorem dia041_geometrica (r : ℝ) (hr : r ≠ 1) (n : ℕ) :
    ∑ i ∈ Finset.range (n + 1), r ^ i = (1 - r ^ (n + 1)) / (1 - r) := by
  have h : 1 - r ≠ 0 := sub_ne_zero.mpr (Ne.symm hr)
  rw [eq_div_iff h]
  induction n with
  | zero => simp
  | succ n ih =>
    rw [Finset.sum_range_succ, add_mul, ih]
    ring

theorem dia042_bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  induction n with
  | zero => simp
  | succ n ih =>
    have h1 : 0 ≤ 1 + x := by linarith
    have h2 : 0 ≤ (n : ℝ) * x ^ 2 := by positivity
    calc 1 + ((n + 1 : ℕ) : ℝ) * x
        ≤ (1 + x) * (1 + n * x) := by push_cast; nlinarith
      _ ≤ (1 + x) * (1 + x) ^ n := mul_le_mul_of_nonneg_left ih h1
      _ = (1 + x) ^ (n + 1) := by ring
```

## Inducción fuerte y buen orden

> **Imagínalo así.** Un árbol genealógico. Para decir algo de una persona, a veces basta mirar a su padre o a su madre; pero otras veces hay que mirar a **cualquier** antepasado, no solo al más reciente. La inducción simple usa solo «el anterior»; la **inducción fuerte** (*strong induction*) permite usar cualquier caso menor.

En la inducción simple, para $P(n+1)$ se tiene $P(n)$. En la fuerte, para $P(n)$ se tienen **todos** los $P(m)$ con $m<n$, sin caso base separado (el caso $n=0$ cae solo: no hay $m<0$). Demuestran lo mismo, pero la fuerte es más natural cuando $n$ se parte en piezas que no son $n-1$.

*Diagrama: **Tres formas de apoyarse en lo anterior.** En la inducción simple, cada natural se apoya en el anterior. En la fuerte, el 5 puede apoyarse en 0, 1, 2, 3 y 4 a la vez. En el buen orden, entre los naturales que cumplen $P$ (aquí 4 y 6) hay siempre un mínimo (el 4), que es lo que devuelve `Nat.find`.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-6))

En Lean, el principio está en la biblioteca:

```
#check @Nat.strong_induction_on
```

```
@Nat.strong_induction_on : ∀ {motive : ℕ → Prop}, (n : ℕ) → (∀ (n : ℕ), (∀ m < n, motive m) → motive n) → motive n
```

El paso pide: para cualquier `n`, si `motive m` vale para todo `m < n`, entonces vale `motive n`. Se usa con `induction n using Nat.strong_induction_on with`, y la única alternativa se llama `ind`. Un ejemplo clásico: todo natural $n\ge2$ tiene un divisor primo.

En papel: si $n$ es primo, él mismo es su divisor primo. Si no, $n=ab$ con $2\le a<n$, y por la hipótesis $a$ tiene un divisor primo $p$, que también divide a $n$. Ahí se usa la fuerza: $a$ no es $n-1$, es un número menor cualquiera.

```
theorem tiene_divisor_primo (n : ℕ) (h : 2 ≤ n) : ∃ p, Nat.Prime p ∧ p ∣ n := by
  induction n using Nat.strong_induction_on with
  | ind n ih =>
    by_cases hp : n.Prime
    · exact ⟨n, hp, dvd_refl n⟩
    · obtain ⟨m, hm, hm1, hm2⟩ := Nat.exists_dvd_of_not_prime2 h hp
      obtain ⟨p, hp1, hp2⟩ := ih m hm2 hm1
      exact ⟨p, hp1, dvd_trans hp2 hm⟩
```

```
1. Papel: Supongo que vale para todo m<n
   Lean:  | ind n ih =>
   Panel: ih : ∀ m < n, 2 ≤ m → ∃ p, Nat.Prime p ∧ p ∣ m, h : 2 ≤ n ⊢ ∃ p, Nat.Prime p ∧ p ∣ n

2. Papel: Si n es primo, p=n
   Lean:  by_cases hp : n.Prime y exact ⟨n, hp, dvd_refl n⟩
   Panel: caso pos: la meta se cierra con el testigo n

3. Papel: Si no, n tiene un divisor m con 2≤ m<n
   Lean:  obtain ⟨m, hm, hm1, hm2⟩ := Nat.exists_dvd_of_not_prime2 h hp
   Panel: hp : ¬Nat.Prime n, m : ℕ, hm : m ∣ n, hm1 : 2 ≤ m, hm2 : m < n

4. Papel: Aplico la hipótesis al menor m
   Lean:  obtain ⟨p, hp1, hp2⟩ := ih m hm2 hm1
   Panel: p con hp1 : Nat.Prime p y hp2 : p ∣ m

5. Papel: p divide a m y m divide a n
   Lean:  exact ⟨p, hp1, dvd_trans hp2 hm⟩
   Panel: No quedan metas
```

`ih m hm2 hm1` es la hipótesis aplicada al `m` que baja (`hm2 : m < n`); en la inducción simple tendría que ser `n - 1`. Mathlib trae el resultado como `Nat.exists_prime_and_dvd`. `by_cases` y `obtain` son del [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html).

**Observación 6.3** (La galería). **Día 44** (entra aquí): el principio del buen orden. Todo conjunto no vacío de naturales tiene un elemento mínimo.

El **buen orden** (*well-ordering principle*) dice que si una propiedad $P$ la cumple algún natural, hay un **menor** natural que la cumple. Es equivalente, sobre los demás axiomas, a la inducción. En Lean, `Nat.find` entrega ese natural mínimo, y `Nat.find_spec` y `Nat.find_min` dicen que cumple $P$ y que ninguno menor lo cumple:

```
theorem dia044_buen_orden (P : ℕ → Prop) (h : ∃ n, P n) :
    ∃ m, P m ∧ ∀ k, k < m → ¬P k := by
  classical
  exact ⟨Nat.find h, Nat.find_spec h, fun k hk ↦ Nat.find_min h hk⟩

#print axioms dia044_buen_orden

#eval Nat.find (⟨7, by norm_num⟩ : ∃ n : ℕ, 5 < n ∧ n % 7 = 0)
```

```
'dia044_buen_orden' depends on axioms: [propext, Classical.choice, Quot.sound]
7
```

`classical` le dice a Lean que, para esta demostración, puede usar la lógica clásica: `Nat.find` necesita saber **decidir** si `P n` es verdadera para cada `n` (si hay un procedimiento que responda sí o no), y para una `P` cualquiera no lo hay. Sin esa línea Lean lo rechaza, con una buena razón:

```
theorem sin_clasica (P : ℕ → Prop) (h : ∃ n, P n) :
    ∃ m, P m ∧ ∀ k, k < m → ¬P k :=
  ⟨Nat.find h, Nat.find_spec h, fun k hk ↦ Nat.find_min h hk⟩
```

```
error(lean.synthInstanceFailed): failed to synthesize instance of type class
  DecidablePred P

Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
```

(Lean repite el mensaje por cada uso de `Nat.find`.) «Failed to synthesize instance of type class `DecidablePred P`» es: «no sé decidir `P`». Con una `P` concreta, como `5 < n ∧ n % 7 = 0`, sí sabe, y `#eval` da `7`. El `#print axioms` confirma el costo: aparece `Classical.choice` (`propext` y `Quot.sound` los usan casi todas las demostraciones con tácticas).

El buen orden es, además, la razón de fondo por la que la sección anterior funcionaba: Lean acepta `termination_by n` porque `<` en los naturales no tiene cadenas infinitas hacia abajo. Se llama una **relación bien fundada** (*well-founded relation*), y Lean la tiene en la biblioteca:

```
#check Nat.lt_wfRel
```

```
Nat.lt_wfRel : WellFoundedRelation ℕ
```

## Listas y árboles: un caso por constructor

> **Imagínalo así.** Una lista de compras y un árbol de decisiones. La lista es el primer producto más «el resto de la lista», que es otra lista; el árbol se bifurca en dos ramas, cada una otro árbol. Lo de la lista se demuestra con el primer elemento y lo ya sabido del resto; lo del árbol, con lo ya sabido de **cada** rama.

La regla general es simple: **un caso por constructor, y una hipótesis de inducción por cada argumento del mismo tipo.** `Lista` tiene dos constructores, y el segundo trae un hijo (la cola) del mismo tipo:

```
namespace Curso

inductive Lista (α : Type) where
  | vacia : Lista α
  | cons : α → Lista α → Lista α

def Lista.longitud {α : Type} : Lista α → ℕ
  | .vacia => 0
  | .cons _ t => t.longitud + 1

def Lista.pega {α : Type} : Lista α → Lista α → Lista α
  | .vacia, ys => ys
  | .cons x t, ys => .cons x (t.pega ys)

theorem longitud_pega {α : Type} (xs ys : Lista α) :
    (xs.pega ys).longitud = xs.longitud + ys.longitud := by
  induction xs with
  | vacia => simp [Lista.pega, Lista.longitud]
  | cons x t ih =>
    simp only [Lista.pega, Lista.longitud, ih]
    omega

#check @Lista.rec

end Curso
```

```
@Lista.rec : {α : Type} →
  {motive : Lista α → Sort u_1} →
    motive Lista.vacia → ((a : α) → (a_1 : Lista α) → motive a_1 → motive (Lista.cons a a_1)) → (t : Lista α) → motive t
```

`α` es un **parámetro** del tipo: `Lista α` es la lista de lo que sea. `cons` recibe un elemento `a : α` y una cola `a_1 : Lista α`, y el recursor da una sola hipótesis, `motive a_1`, por el único hijo recursivo. En la biblioteca la lista es `List` (`[]` y `x :: t`) y este teorema se llama `List.length_append`.

Para los árboles se usa el de la galería, con dos hijos:

```
inductive Arbol where
  | hoja : Arbol
  | nodo : Arbol → Arbol → Arbol

def Arbol.hojas : Arbol → ℕ
  | .hoja => 1
  | .nodo l r => l.hojas + r.hojas

def Arbol.nodos : Arbol → ℕ
  | .hoja => 0
  | .nodo l r => l.nodos + r.nodos + 1

#eval (Arbol.nodo (.nodo .hoja .hoja) .hoja).hojas
#eval (Arbol.nodo (.nodo .hoja .hoja) .hoja).nodos
#check @Arbol.rec

theorem hojas_eq (t : Arbol) : t.hojas = t.nodos + 1 := by
  induction t with
  | hoja => rfl
  | nodo l r ihl ihr =>
    simp only [Arbol.hojas, Arbol.nodos]
    omega
```

```
3
2
@Arbol.rec : {motive : Arbol → Sort u_1} →
  motive Arbol.hoja → ((a a_1 : Arbol) → motive a → motive a_1 → motive (a.nodo a_1)) → (t : Arbol) → motive t
```

Esta vez el recursor del caso `nodo` entrega **dos** hipótesis, `motive a` y `motive a_1`, una por hijo. Se cumple una regla simple de contabilidad: en un árbol binario hay una hoja más que nodos.

*Diagrama: **Un árbol y sus dos cuentas.** Tiene 3 nodos y 4 hojas: $4=3+1$. A la derecha, la inducción estructural: el caso `hoja` es $1=0+1$; el caso `nodo` recibe `ihl` e `ihr`, una hipótesis por hijo, y de las dos sale `hojas l + hojas r = nodos l + nodos r + 2`, que es `nodos` del nodo más 1.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-7))

En papel: una hoja tiene 1 hoja y 0 nodos, y $1=0+1$. Un nodo con subárboles $l$ y $r$ cumple, por hipótesis, $h(l)=n(l)+1$ y $h(r)=n(r)+1$; entonces $h(l)+h(r)=(n(l)+n(r)+1)+1$, que es $n$ del árbol completo más 1. En Lean es `hojas_eq`, al final del bloque anterior:

```
1. Papel: Una hoja: 1=0+1
   Lean:  | hoja => rfl
   Panel: case hoja ⊢ Arbol.hoja.hojas = Arbol.hoja.nodos + 1; rfl la cierra

2. Papel: Un nodo con subárboles l y r
   Lean:  | nodo l r ihl ihr =>
   Panel: ihl : l.hojas = l.nodos + 1, ihr : r.hojas = r.nodos + 1 ⊢ (l.nodo r).hojas = (l.nodo r).nodos + 1

3. Papel: Despliego las dos definiciones
   Lean:  simp only [Arbol.hojas, Arbol.nodos]
   Panel: ⊢ l.hojas + r.hojas = l.nodos + r.nodos + 1 + 1

4. Papel: Sumo las dos hipótesis
   Lean:  omega
   Panel: No quedan metas
```

`omega` cierra la meta usando `ihl` e `ihr` a la vez: son dos igualdades lineales, y de la suma de ambas sale lo que se pide. **Cada hijo recursivo trae su hipótesis y se usan todas.**

Lo que se aprende aquí vale para cualquier tipo inductivo. Compruébalo con el laboratorio: define uno (nombres de constructores, datos y hijos) y mira cuántos casos y cuántas hipótesis de inducción pide.

> **Laboratorio interactivo: Un caso por constructor: define un tipo y mira el principio de inducción que resulta**
>
> Elige un tipo de partida (naturales, listas, árboles, expresiones…) o arma el tuyo con hasta cuatro constructores: cada uno con nombre, con un dato numérico o no, y con 0, 1 o 2 hijos del mismo tipo. El laboratorio escribe el `inductive` en Lean, lista lo que hay que demostrar por constructor (con una hipótesis de inducción por cada hijo) y da el esqueleto de la demostración con `induction`. Prueba también el tipo «sin caso base».
>
> Panel simulado: el Lean verdadero está en la práctica. El código de arriba sí es Lean válido; el principio de inducción se lee igual que lo que muestra `#check @Mio.rec`.
>
> Se usa en la página: https://aaramirez.github.io/lean/06-induccion.html#06-lab-4

Hay una conexión que cierra el círculo con el cap. 3. Los conectivos del [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) también son tipos inductivos. `#print Or` y `#print Exists` lo muestran:

```
#print Or
#print Exists
```

```
inductive Or : Prop → Prop → Prop
number of parameters: 2
constructors:
Or.inl : ∀ {a b : Prop}, a → a ∨ b
Or.inr : ∀ {a b : Prop}, b → a ∨ b
inductive Exists.{u} : {α : Sort u} → (α → Prop) → Prop
number of parameters: 2
constructors:
Exists.intro : ∀ {α : Sort u} {p : α → Prop} (w : α), p w → Exists p
```

`Or` tiene dos constructores: por eso `rcases h with h₁ | h₂` abre **dos casos**. `Exists` tiene uno, con el testigo y su demostración: por eso `obtain ⟨x, hx⟩ := h` abre uno solo, con dos piezas. `And` es una estructura de un constructor y dos campos. Las tácticas del cap. 3 para «romper una hipótesis» son `cases` sobre un tipo inductivo.

## Reglas como tipos inductivos: la inducción sobre derivaciones

> **Imagínalo así.** Un reglamento con dos reglas: «el 0 es una casilla válida» y «si la $n$ es válida, también la $n+2$». Para saber si una casilla es válida buscas una **jugada** que la justifique, empezando por la regla del 0. Y para probar algo de *todas* las casillas válidas, basta probarlo para lo que produce cada regla.

Un **predicado inductivo** (*inductive predicate*) es una propiedad definida por reglas. Para el predicado «ser par» podemos escribir, con dos constructores:

```
inductive Par : ℕ → Prop where
  | cero : Par 0
  | masDos : (n : ℕ) → Par n → Par (n + 2)

#print Par
#check @Par.rec
```

```
inductive Par : ℕ → Prop
number of parameters: 0
constructors:
Par.cero : Par 0
Par.masDos : ∀ (n : ℕ), Par n → Par (n + 2)
@Par.rec : ∀ {motive : (a : ℕ) → Par a → Prop},
  motive 0 Par.cero → (∀ (n : ℕ) (a : Par n), motive n a → motive (n + 2) ⋯) → ∀ {a : ℕ} (t : Par a), motive a t
```

`Par : ℕ → Prop` es una función que a cada natural le asigna una proposición. Sus constructores son las **reglas**: `cero` no tiene premisas y concluye `Par 0`; `masDos` tiene la premisa `Par n` y concluye `Par (n + 2)`. Una demostración de `Par 4` es una **derivación** (*derivation*): un árbol de reglas.

*Diagrama: **Las reglas de `Par` y una derivación.** A la izquierda, las dos reglas en notación de inferencia: la raya separa premisas (arriba) de conclusión (abajo). A la derecha, la derivación de `Par 4`: `cero` da `Par 0`; `masDos` con $n=0$ da `Par 2`; `masDos` con $n=2$ da `Par 4`. En Lean esa derivación es el término `Par.masDos 2 (Par.masDos 0 Par.cero)`. Nada más es par: toda prueba usa estas reglas.* ([ver el diagrama](https://aaramirez.github.io/lean/06-induccion.html#06-diagrama-8))

```
inductive Par : ℕ → Prop where
  | cero : Par 0
  | masDos : (n : ℕ) → Par n → Par (n + 2)

theorem par_cuatro : Par 4 := Par.masDos 2 (Par.masDos 0 Par.cero)

theorem par_dos_mul (k : ℕ) : Par (2 * k) := by
  induction k with
  | zero => exact Par.cero
  | succ k ih =>
    rw [show 2 * (k + 1) = 2 * k + 2 by ring]
    exact Par.masDos _ ih
```

La primera demostración es la derivación escrita como un término: dos aplicaciones de `masDos` sobre `cero` (la idea del cap. 2: construir la demostración). La segunda dice que todo doble es `Par`, por inducción sobre `k` (inducción sobre un natural, como antes).

Lo nuevo es **inducir sobre la derivación**. Para demostrar algo de todos los `n` que cumplen `Par n`, se hace `induction h` con `h : Par n`. Hay un caso por regla, y en el caso de la regla con premisa, una hipótesis de inducción para esa premisa. Un teorema: si `Par n`, entonces `n % 2 = 0`.

```
theorem par_es_par (n : ℕ) (h : Par n) : n % 2 = 0 := by
  induction h with
  | cero => rfl
  | masDos n _ ih => omega
```

```
1. Papel: Quiero lo mismo para cualquier derivación h : Par n
   Lean:  (antes de induction)
   Panel: n : ℕ, h : Par n ⊢ n % 2 = 0

2. Papel: Regla cero: 0 es par
   Lean:  | cero => rfl
   Panel: case cero ⊢ 0 % 2 = 0; rfl la cierra

3. Papel: Regla masDos: si n cumple, n+2 cumple
   Lean:  | masDos n _ ih =>
   Panel: a✝ : Par n, ih : n % 2 = 0 ⊢ (n + 2) % 2 = 0

4. Papel: Sumar 2 no cambia el resto
   Lean:  omega
   Panel: No quedan metas
```

El segundo argumento `_` de `masDos n _ ih` es la derivación de la premisa (`Par n`), que aquí no se necesita por nombre: lo que se usa es su consecuencia, `ih`. Compara con las secciones anteriores: es el mismo esqueleto, y lo único que cambió es de qué tipo viene el objeto sobre el que se induce.

La otra herramienta es **invertir** una derivación: si `Par 1` fuera cierto, ¿qué regla lo justificaría? Ninguna: `cero` concluye `Par 0` y `masDos` concluye `Par (n + 2)`, que nunca es `1`. `cases` lo hace solo:

```
theorem no_par_uno : ¬ Par 1 := by
  intro h
  cases h

theorem no_par_tres : ¬ Par 3 := by
  intro h
  cases h with
  | masDos _ h1 => exact no_par_uno h1
```

En `no_par_tres`, la única regla que concluye `Par 3` es `masDos` con `n = 1`, y su premisa `h1 : Par 1` contradice `no_par_uno`. Una definición por reglas se puede ampliar sin romper lo demostrado: así se definen los sistemas de tipos y los lenguajes de programación. El [cap. 12](https://aaramirez.github.io/lean/12-categorias-y-monadas.html) lo aplica a un lenguaje pequeño, y [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html) trata los sistemas de tipos.

### Práctica (en el navegador): Suma de pares, por inducción sobre la derivación

En el editor en línea de Lean (https://live.lean-lang.org/) pega este esqueleto: la definición de `Par` y un enunciado con `sorry`. Tu tarea: completar la demostración de que la suma de dos pares (según las reglas) es par.

```
inductive Par : ℕ → Prop where
  | cero : Par 0
  | masDos : (n : ℕ) → Par n → Par (n + 2)

theorem par_suma {m n : ℕ} (hm : Par m) (hn : Par n) : Par (m + n) := by
  sorry
```

1. Escribe `induction hm with` y deja `sorry` en las dos alternativas. Mira el panel con el cursor en cada una.
2. Caso `cero`: la meta es `Par (0 + n)`. Un `simpa using hn` lo resuelve (el cap. 5 explica `simp`).
3. Caso `masDos k _ ih`: la meta es `Par (k + 2 + n)`. Reescríbela como `Par ((k + n) + 2)` y aplica `Par.masDos`.
4. Cambia `hm` y `hn` de lugar y repite: ¿sobre cuál conviene inducir?

**Qué observar:** el esqueleto es idéntico al de la inducción sobre ℕ, pero las alternativas se llaman como las reglas. La hipótesis `ih` es la afirmación para la premisa de la regla, no para `n - 1`. Cuando la derivación es más larga, `ih` ya trae el trabajo de todas las anteriores.

**Solución**

```
inductive Par : ℕ → Prop where
  | cero : Par 0
  | masDos : (n : ℕ) → Par n → Par (n + 2)

theorem par_suma {m n : ℕ} (hm : Par m) (hn : Par n) : Par (m + n) := by
  induction hm with
  | cero => simpa using hn
  | masDos k _ ih =>
    rw [show k + 2 + n = (k + n) + 2 by ring]
    exact Par.masDos _ ih
```

> **En la práctica.** **Dónde vive cada idea.** Los tipos inductivos son la forma en que casi todos los lenguajes modernos definen datos: `enum` en Rust, `data` en Haskell y `type` en OCaml son tipos algebraicos ([Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html) los explica). Lean los usa para todo: `Nat`, `List`, `Option`, `And`, `Or`, `Exists` y hasta la igualdad `Eq`. Coq (hoy Rocq) y Agda comparten la idea. En Mathlib, casi toda demostración sobre listas, árboles o términos de un lenguaje es una inducción estructural.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Demuestra por inducción que $n+1\le2^n$ para todo natural $n$ (es el día 43 con una desigualdad no estricta).

**Pista.** Es casi igual al día 43: `rw [pow_succ]` y `omega`.

**Solución**

```
theorem ej1 (n : ℕ) : n + 1 ≤ 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ n ih =>
    rw [pow_succ]
    omega
```

**Ejercicio 6.2** ★☆☆. Define por recursión `dobla : ℕ → ℕ` con `dobla 0 = 0` y `dobla (n + 1) = dobla n + 2`, y demuestra que `dobla n = 2 * n`.

**Pista**

`simp only [dobla]` despliega la definición una vez; después, `omega` con `ih`.

**Solución**

```
def dobla : ℕ → ℕ
  | 0 => 0
  | n + 1 => dobla n + 2

theorem dobla_eq (n : ℕ) : dobla n = 2 * n := by
  induction n with
  | zero => rfl
  | succ n ih =>
    simp only [dobla]
    omega
```

**Ejercicio 6.3** ★★☆. Demuestra que la suma de los primeros $n$ impares es $n^2$: $\sum_{i=0}^{n-1}(2i+1)=n^2$.

**Pista.** Es una suma sobre `Finset.range n`: `Finset.sum_range_succ`, luego `ih` y `ring`.

**Solución**

```
theorem impares (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

**Ejercicio 6.4** ★★☆. Una sucesión se define por dos pasos atrás: $a_0=1$, $a_1=1$, $a_{n+2}=a_{n+1}+2a_n$. Demuestra que $a_n\le2^n$ por inducción fuerte.

**Pista.** Con `induction n using Nat.strong_induction_on with | _ n ih`, separa los tres casos con `match n with` (que separa por casos según la forma de `n`): `0`, `1` y `n + 2`. En el último, aplica `ih` a `n + 1` y a `n`.

**Solución**

```
def a : ℕ → ℕ
  | 0 => 1
  | 1 => 1
  | n + 2 => a (n + 1) + 2 * a n

theorem a_le (n : ℕ) : a n ≤ 2 ^ n := by
  induction n using Nat.strong_induction_on with
  | _ n ih =>
    match n with
    | 0 => simp [a]
    | 1 => simp [a]
    | n + 2 =>
      have h1 := ih (n + 1) (by omega)
      have h2 := ih n (by omega)
      simp only [a, pow_succ] at *
      omega
```

**Ejercicio 6.5** ★★★. Con el árbol `Arbol` del capítulo, define `altura` (`hoja` mide 0; un `nodo` mide uno más que el mayor de sus hijos) y demuestra que $\text{hojas}(t)\le2^{\text{altura}(t)}$.

**Pista.** Dos hipótesis de inducción. Necesitas $2^{h(l)}\le2^{\max(h(l),h(r))}$ (y lo mismo con $r$): `Nat.pow_le_pow_right`, con `le_max_left` y `le_max_right`. Después, `omega`.

**Solución**

```
inductive Arbol where
  | hoja : Arbol
  | nodo : Arbol → Arbol → Arbol

def Arbol.hojas : Arbol → ℕ
  | .hoja => 1
  | .nodo l r => l.hojas + r.hojas

def Arbol.altura : Arbol → ℕ
  | .hoja => 0
  | .nodo l r => max l.altura r.altura + 1

theorem hojas_le (t : Arbol) : t.hojas ≤ 2 ^ t.altura := by
  induction t with
  | hoja => simp [Arbol.hojas, Arbol.altura]
  | nodo l r ihl ihr =>
    simp only [Arbol.hojas, Arbol.altura, pow_succ]
    have h1 : 2 ^ l.altura ≤ 2 ^ max l.altura r.altura :=
      Nat.pow_le_pow_right (by norm_num) (le_max_left _ _)
    have h2 : 2 ^ r.altura ≤ 2 ^ max l.altura r.altura :=
      Nat.pow_le_pow_right (by norm_num) (le_max_right _ _)
    omega
```

**Ejercicio 6.6** ★★★. Con `Par` de la sección anterior, demuestra el recíproco de `par_es_par`: si `n % 2 = 0`, entonces `Par n`. Usa inducción fuerte (el paso salta de `n` a `n + 2`).

**Pista.** Con `match n with` (separa por casos según la forma de `n`): el caso `0` es `Par.cero`; el caso `1` contradice la hipótesis (`omega`); el caso `n + 2` usa `Par.masDos n` con la hipótesis de inducción aplicada a `n`.

**Solución**

```
inductive Par : ℕ → Prop where
  | cero : Par 0
  | masDos : (n : ℕ) → Par n → Par (n + 2)

theorem par_de_mod (n : ℕ) (h : n % 2 = 0) : Par n := by
  induction n using Nat.strong_induction_on with
  | _ n ih =>
    match n with
    | 0 => exact Par.cero
    | 1 => omega
    | n + 2 => exact Par.masDos n (ih n (by omega) (by omega))
```

**Ejercicio 6.7** ★★★. La afirmación «$n^2<2^n$» es falsa para $n=2,3,4$ y cierta desde $n=5$. Demuéstrala para $n\ge5$ con una inducción que empiece en 5 (táctica `Nat.le_induction`).

**Pista**

`induction n, h using Nat.le_induction with` tiene dos alternativas: `base` y `succ n hn ih`. Para el paso escribe $2^{n+1}=2\cdot2^n$ y usa `nlinarith`.

**Solución**

```
theorem ej7 (n : ℕ) (h : 5 ≤ n) : n ^ 2 < 2 ^ n := by
  induction n, h using Nat.le_induction with
  | base => norm_num
  | succ n hn ih =>
    have h2 : 2 ^ (n + 1) = 2 * 2 ^ n := by ring
    rw [h2]
    nlinarith
```

## Con la IA

### Prompt para la IA: Revisa mi paso inductivo

```
Voy a escribirte una demostración por inducción en Lean (o en papel) de una fórmula con sumas. Dime si el paso usa la hipótesis de inducción **una sola vez** y en qué línea; si alguna vez escribo `ih` para algo que no es el caso `n`, o si doy por cierta la afirmación para `n + 1`, señálalo sin darme la corrección completa.
```

### Prompt para la IA: Ponme a prueba: ¿qué tipo inductivo?

```
Inventa cinco tipos inductivos pequeños (algunos con parámetro, algunos con dos hijos, uno sin caso base). Para cada uno, escribe solo los constructores. Yo diré cuántos casos pide `induction` y cuántas hipótesis de inducción tiene cada uno; corrige mis respuestas y pídeme que escriba después el esqueleto con `induction … with`.
```

## La idea clave

La inducción no es un truco aparte: sale de definir un tipo con constructores. Los naturales, las listas, los árboles y los predicados por reglas se construyen igual y por eso se demuestran igual: un caso por constructor y una hipótesis de inducción por cada pieza del mismo tipo. Lean escribe ese principio por ti y exige, de paso, que las funciones recursivas terminen. **La forma de construir un objeto dicta la forma de demostrar sobre él.**

## Pruébate

### Pruébate

- **¿Cuántos casos tiene una demostración por `induction` sobre un tipo con tres constructores?**
  Respuesta: Tres, uno por constructor, y una hipótesis de inducción por cada argumento del mismo tipo que reciba cada constructor.
- **¿Qué es `ih` en el caso `succ n ih`?**
  Respuesta: La afirmación que se quiere demostrar, pero para el `n` anterior. Se supone cierta y se usa para llegar a la afirmación para `n + 1`.
- **¿Por qué Lean no acepta `def f (n : ℕ) : ℕ := f (n + 1)`?**
  Respuesta: Porque no puede demostrar que termina: el argumento sube en lugar de bajar, y una función que no termina permitiría «demostrar» cualquier cosa.
- **¿Qué diferencia hay entre `termination_by` y `decreasing_by`?**
  Respuesta: `termination_by` dice qué cantidad baja en cada llamada; `decreasing_by` da la táctica que demuestra que baja.
- **¿Cuándo conviene la inducción fuerte en lugar de la simple?**
  Respuesta: Cuando el caso `n` depende de casos menores que no son `n - 1`, como los divisores de `n`.
- **¿Para qué sirve `Nat.find` y por qué pide `classical`?**
  Respuesta: Devuelve el menor natural que cumple una propiedad; necesita saber decidir la propiedad, y para una propiedad cualquiera eso solo se obtiene con lógica clásica.
- **¿Qué se hace distinto al inducir sobre una derivación `h : Par n` y sobre un natural?**
  Respuesta: Se induce sobre la derivación; hay un caso por regla y la hipótesis de inducción es para la premisa de la regla, no para `n - 1`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo demostró Turing, con un argumento de diagonalización, que ningún programa decide si otro termina?
   Pista: busca «halting problem diagonal argument» y «Turing 1936 On computable numbers».
2. ¿Qué es la inducción transfinita y qué son los números ordinales?
   Pista: busca «transfinite induction» y «ordinal number».
3. ¿Qué son los tipos inductivos mutuos y los anidados, como un árbol cuyos hijos son una lista de árboles?
   Pista: busca «mutual inductive types» y «nested inductive types» en la documentación de Lean.
4. ¿En qué se diferencia un tipo coinductivo (por ejemplo, una sucesión infinita) de uno inductivo?
   Pista: busca «coinduction» y «streams».
5. ¿Por qué el axioma de inducción de Peano es de segundo orden, y qué cambia si se lo reemplaza por un esquema de primer orden?
   Pista: busca «Peano arithmetic first-order induction schema» y «non-standard models of arithmetic».

## Para saber más

### Para saber más

- [Theorem Proving in Lean 4: Inductive Types](https://lean-lang.org/theorem_proving_in_lean4/inductive_types.html) · la referencia oficial de los tipos inductivos y del recursor, en inglés
- [Theorem Proving in Lean 4: Induction and Recursion](https://lean-lang.org/theorem_proving_in_lean4/induction_and_recursion.html) · funciones por recursión, termination_by y recursión bien fundada, en inglés
- [Mathematics in Lean: Elementary Number Theory](https://leanprover-community.github.io/mathematics_in_lean/C05_Elementary_Number_Theory.html) · su sección de inducción y recursión aplicada a teoría de números elemental, en inglés
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · un juego en el navegador que reconstruye los naturales y la inducción paso a paso, en inglés
- [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) · cómo se escriben y razonan funciones y tipos inductivos como programas, en inglés
- [Mathlib: Nat.find](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Data/Nat/Find.html) · el buen orden en Mathlib, en inglés
- [Mathematical induction](https://en.wikipedia.org/wiki/Mathematical_induction) · la historia y las variantes de la inducción, en inglés
- [Collatz conjecture](https://en.wikipedia.org/wiki/Collatz_conjecture) · el problema abierto de la sección de recursión, en inglés

---

# Conjuntos, funciones y relaciones

*Un conjunto es una regla que dice, para cada elemento, si entra o no. Con esa idea Lean demuestra igualdades de conjuntos tomando un elemento cualquiera (ext), maneja uniones e intersecciones de familias, sigue la imagen y la imagen inversa de una función, distingue inyectiva, sobreyectiva y biyectiva, construye cocientes con funciones bien definidas y demuestra el teorema de Cantor en pocas líneas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

En la puerta de un club hay un portero con una lista. Llega una persona, el portero mira la lista y dice «sí» o «no». Eso es un **conjunto** (*set*): no una bolsa donde se guardan cosas, sino una **regla** que, para cada candidato, responde sí o no. Dos clubes son «el mismo» si dejan pasar a las mismas personas. Lean piensa así, y por eso cada demostración sobre conjuntos se vuelve una demostración sobre proposiciones, que ya sabes hacer.

La teoría en papel es de otro curso: [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/04-conjuntos-y-operaciones.html), con las [funciones](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html) y la [cardinalidad](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html). El curso se verificó con Lean 4.37.1 y Mathlib v4.37.1 (el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html) cuenta cómo); cada archivo empieza con `import Mathlib`, que el editor en línea ya trae.

Empecemos con una demostración en papel, la del día 21: si $A\subseteq B$ y $B\subseteq C$, entonces $A\subseteq C$.

**Teorema 7.1** (la inclusión es transitiva (día 21)). Sean $A$, $B$ y $C$ conjuntos con $A\subseteq B$ y $B\subseteq C$. Entonces $A\subseteq C$.

**Demostración · [Teorema 7.1](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-inclusion).** Sea $x\in A$. Como $A\subseteq B$, resulta $x\in B$. Como $B\subseteq C$, resulta $x\in C$. Como $x$ era un elemento cualquiera de $A$, todo elemento de $A$ está en $C$. $\blacksquare$

∎

Empieza con «sea $x$» y termina cuando $x$ llegó adonde se quería: esa es la forma del capítulo.

## Un conjunto en Lean: una función a proposiciones

> **Imagínalo así.** El portero del club. La lista no contiene a las personas: contiene la pregunta que se les hace («¿está en la lista de socios?»). Quien escribe la lista elige la pregunta; quien llega solo recibe un sí o un no. En Lean, la pregunta es una **proposición** que depende del elemento, y un conjunto es esa pregunta con nombre.

Los conjuntos de Mathlib se escriben `Set α`, con `α` el tipo de los candidatos (los números naturales `ℕ`, los enteros `ℤ`, lo que sea). Lo que dice Lean de su definición, tal cual:

```
#print Set
#check Set ℕ
#check ({n : ℕ | n % 2 = 0} : Set ℕ)
```

La respuesta del editor es esta:

```
structure Set.{u} (α : Type u) : Type u
number of parameters: 1
fields:
  Set.Mem : α → Prop
constructor:
  Set.ofPred.{u} {α : Type u} (Mem : α → Prop) : Set α
Set ℕ : Type
{n | n % 2 = 0} : Set ℕ
```

Un `Set α` es una caja con un solo campo, `Mem`, que a cada `x : α` le asigna una proposición `Mem x : Prop`. Es decir, un conjunto **es** una propiedad de los elementos, la idea de `α → Prop`; en esta versión de Mathlib viene envuelta en una estructura de un campo (`Set.ofPred`), y para razonar da igual. `{n | n % 2 = 0}` construye el conjunto desde la propiedad, y `x ∈ A` la aplica a `x`. Por eso demostrar `x ∈ {n | n % 2 = 0}` es demostrar `x % 2 = 0`:

```
def pares : Set ℕ := {n | n % 2 = 0}

example : 4 ∈ pares := by
  show 4 % 2 = 0
  norm_num

example (x : ℕ) : x ∈ pares ↔ x % 2 = 0 := Iff.rfl
```

El `show` cambia la meta por otra que **significa lo mismo** (desplegar la definición de `pares`); `norm_num` hace la cuenta. El segundo ejemplo se cierra con `Iff.rfl`: las dos fórmulas son iguales por definición.

La inclusión también es una definición. `A ⊆ B` no es un símbolo nuevo: es la proposición «todo elemento de `A` está en `B`».

```
#print Set.Subset
example (A B : Set ℕ) : A ⊆ B ↔ ∀ x, x ∈ A → x ∈ B := Iff.rfl
```

`#print Set.Subset` responde `fun {α} s₁ s₂ => ∀ ⦃a : α⦄, a ∈ s₁ → a ∈ s₂`. Las dobles llaves `⦃a⦄` marcan una variable que Lean deduce sola en cuanto se le da la prueba de `a ∈ s₁`; por eso, si `hAB : A ⊆ B` y `hx : x ∈ A`, `hAB hx` demuestra `x ∈ B`: la inclusión se **usa como una función**.

**Observación 7.2** (La galería). **Día 21** (entra aquí, en el cap. 7): la inclusión es transitiva, `dia021_inclusion_trans`. Los días de [365 demostraciones](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html) llevan siempre el mismo nombre.

*Diagrama: **Un conjunto es una propiedad.** A la izquierda, la propiedad `n % 2 = 0` aplicada a los números del 0 al 7: una casilla llena (la proposición es verdadera) o vacía (falsa) por cada número. A la derecha, las tres piezas de Lean: `{n | …}` construye el conjunto desde la propiedad, `n ∈ A` la vuelve a aplicar y `A ⊆ B` dice «para todo `x`, si `x ∈ A` entonces `x ∈ B`».* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-1))

La demostración del día 21, en Lean, es la de papel con las mismas tres frases:

```
theorem dia021_inclusion_trans {α : Type} (A B C : Set α) :
    A ⊆ B → B ⊆ C → A ⊆ C := by
  intro hAB hBC x hx
  exact hBC (hAB hx)
```

`intro hAB hBC x hx` es «supón `A ⊆ B`, supón `B ⊆ C`, **sea** `x`, supón `x ∈ A`» (la meta `A ⊆ C` se despliega sola en `∀ x, x ∈ A → x ∈ C`). El panel queda con `hAB : A ⊆ B`, `hBC : B ⊆ C`, `x : α`, `hx : x ∈ A` y la meta `⊢ x ∈ C`. La segunda línea es la cadena del papel: `hAB hx` demuestra `x ∈ B` y `hBC` de eso demuestra `x ∈ C`.

## Igualdades de conjuntos: ext y doble inclusión

Dos conjuntos son iguales cuando tienen los mismos elementos: es el principio de **extensionalidad** (*extensionality*). Lean lo trae como un teorema, `Set.ext`, cuya forma es `(∀ x, x ∈ A ↔ x ∈ B) → A = B`, y como una táctica, **`ext`** (*extensionality tactic*): sobre una meta `A = B` introduce un `x` cualquiera y deja la meta `x ∈ A ↔ x ∈ B`. Desde ahí todo es lógica de proposiciones, la del [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html) y el [cap. 3](https://aaramirez.github.io/lean/03-tacticas.html).

Esta es la demostración del día 23 en papel:

**Teorema 7.3** (la intersección distribuye sobre la unión (día 23)). Para tres conjuntos cualesquiera, $A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$.

**Demostración · [Teorema 7.3](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-distributiva).** Se prueba cada inclusión. ($\subseteq$) Sea $x\in A\cap(B\cup C)$: entonces $x\in A$ y $x\in B\cup C$. Si $x\in B$, entonces $x\in A\cap B$; si $x\in C$, entonces $x\in A\cap C$. En los dos casos $x\in(A\cap B)\cup(A\cap C)$. ($\supseteq$) Sea $x\in(A\cap B)\cup(A\cap C)$. Si $x\in A\cap B$, entonces $x\in A$ y $x\in B\subseteq B\cup C$. Si $x\in A\cap C$, igual con $C$. En los dos casos $x\in A\cap(B\cup C)$. $\blacksquare$

∎

Y esta es la misma en Lean. `ext x` convierte la igualdad en una equivalencia, `constructor` la parte en sus dos flechas y `rintro` (un `intro` que además abre lo que recibe, con los mismos patrones de `obtain`) reparte cada caso:

```
theorem dia023_distributiva {α : Type} (A B C : Set α) :
    A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  ext x
  constructor
  · rintro ⟨hA, hB | hC⟩
    · left
      exact ⟨hA, hB⟩
    · right
      exact ⟨hA, hC⟩
  · rintro (⟨hA, hB⟩ | ⟨hA, hC⟩)
    · exact ⟨hA, Or.inl hB⟩
    · exact ⟨hA, Or.inr hC⟩
```

**Observación 7.4** (La galería). **Día 23** (entra aquí; no vuelve): `dia023_distributiva`. Es la demostración tipo del capítulo: `ext`, dos flechas, un caso por cada «o».

Papel y Lean, en paralelo, para la primera flecha. Después de cada línea de Lean, el panel muestra lo que cambió:

- **Papel:** «Con un $x$ cualquiera.» **Lean:** `ext x`. **Panel:** aparece `x : α` y la meta es `⊢ x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∪ A ∩ C`.
- **Papel:** «Primero ($\subseteq$), después ($\supseteq$).» **Lean:** `constructor`. **Panel:** dos metas, `mp` (la ida) y `mpr` (la vuelta).
- **Papel:** «Sea $x\in A\cap(B\cup C)$: $x\in A$, y $x\in B$ o $x\in C$.» **Lean:** `rintro ⟨hA, hB | hC⟩`. **Panel:** dos metas, `mp.inl` con `hA : x ∈ A` y `hB : x ∈ B`, y `mp.inr` con `hA` y `hC : x ∈ C`; la meta es `⊢ x ∈ A ∩ B ∪ A ∩ C`.
- **Papel:** «Si $x\in B$, entonces $x\in A\cap B$.» **Lean:** `left` y `exact ⟨hA, hB⟩`. **Panel:** tras `left`, `⊢ x ∈ A ∩ B`; tras `exact`, la rama queda cerrada.

*Diagrama: **`ext` sobre el panel de metas.** Antes: la hipótesis son los conjuntos y la meta es una igualdad de conjuntos, `A ∩ (B ∪ C) = A ∩ B ∪ A ∩ C`. Después de `ext x`: aparece la hipótesis nueva `x : α` (resaltada) y la meta es la equivalencia `x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∪ A ∩ C`. Una igualdad entre conjuntos pasó a ser una equivalencia entre proposiciones.* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-2))

> **Laboratorio interactivo: Tomar un elemento: sigue un punto por las regiones de un diagrama de Venn mientras avanza la demostración del día 23**
>
> Elige con un clic en qué región del diagrama de tres conjuntos vive tu punto $x$ y si quieres ver la ida o la vuelta. Cada pulsación de «Siguiente línea» ejecuta una táctica: el panel (simulado: el Lean verdadero está en la práctica) muestra las hipótesis que Lean sabe sobre $x$, y el diagrama sombrea la región de la meta de ese momento. Prueba un punto en $A\cap B\cap C$ (la demostración elige la rama de $B$) y uno fuera de $A$: la demostración no tiene nada que hacer con él, y ahí se ve por qué basta hablar de los elementos que ya están dentro.
>
> Se usa en la página: https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-lab-1

El laboratorio muestra lo esencial de `ext`: la demostración no recorre la lista de elementos; **elige un `x` cualquiera**, usa solo las hipótesis que tiene sobre él y llega a la meta.

La misma igualdad se puede demostrar con la **doble inclusión** (*double inclusion*): `Set.Subset.antisymm : A ⊆ B → B ⊆ A → A = B`. Se aplica con `apply` y deja dos metas, una por inclusión; cada una empieza con `intro x hx`, sin `ext`:

```
theorem dia023_antisimetria {α : Type} (A B C : Set α) :
    A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  apply Set.Subset.antisymm
  · intro x hx
    obtain ⟨hA, hBC⟩ := hx
    rcases hBC with hB | hC
    · exact Or.inl ⟨hA, hB⟩
    · exact Or.inr ⟨hA, hC⟩
  · rintro x (⟨hA, hB⟩ | ⟨hA, hC⟩)
    · exact ⟨hA, Or.inl hB⟩
    · exact ⟨hA, Or.inr hC⟩
```

`ext` es más corta cuando la equivalencia es una cadena de «si y solo si»; `antisymm`, mejor cuando las dos inclusiones se demuestran de modos distintos.

*Diagrama: **La demostración del día 23, en dos columnas.** A la izquierda, las frases del papel; a la derecha, la línea de Lean que las dice. Las flechas unen cada frase con su táctica: «sea $x$» con `ext x`, «cada inclusión» con `constructor`, «$x\in A$ y ($x\in B$ o $x\in C$)» con `rintro ⟨hA, hB | hC⟩`, «en cada caso» con los puntos `·`.* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-3))

Lean también puede encargarse de la cuenta: `simp only` traduce las pertenencias a conectivos y `tauto` cierra cualquier tautología (una fórmula verdadera por su forma lógica). Mathlib además trae el teorema ya hecho:

```
example {α : Type} (A B C : Set α) :
    A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto

example {α : Type} (A B C : Set α) :
    A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) :=
  Set.inter_union_distrib_left A B C
```

Tras `simp only`, `tauto` ve `x ∈ A ∧ (x ∈ B ∨ x ∈ C) ↔ x ∈ A ∧ x ∈ B ∨ x ∈ A ∧ x ∈ C`, sin más conjuntos: hace por dentro la versión a mano, pero no sabes qué casos usó (`simp` se explica en el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)). Para aprender, escribe primero la de a mano.

Un error típico es olvidar `ext` y atacar la igualdad como si fuera una implicación. Lean dice (el texto en inglés es el real):

```
example {α : Type} (A B : Set α) : A ∩ B = B ∩ A := by
  intro x hx
  exact hx
```

```
error: Tactic `introN` failed: There are no additional binders or `let` bindings in the goal to introduce

α : Type
A B : Set α
⊢ A ∩ B = B ∩ A
```

Se lee: «no hay nada que introducir: la meta es una igualdad, no un `∀`». La salida es `ext x` (o `apply Set.Subset.antisymm`). Tampoco sirve `rfl`: `A ∩ B` y `B ∩ A` no son iguales **por definición**.

## Familias, uniones e intersecciones

> **Imagínalo así.** Una lista de asistencia por cada día de un curso. Quien estuvo **algún** día está en la unión de las listas; quien estuvo **todos**, en la intersección. «Algún» es un «existe» y «todos» es un «para todo»: se usa lo del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html).

Una **familia indexada de conjuntos** (*indexed family of sets*) es un conjunto `A i` por cada `i` de un tipo de índices `ι`; en Lean es simplemente una función `A : ι → Set α`. Su **unión** `⋃ i, A i` (*indexed union*) y su **intersección** `⋂ i, A i` (*indexed intersection*) cumplen, por definición, lo que dice la analogía:

```
example {α ι : Type} (A : ι → Set α) (x : α) : x ∈ ⋃ i, A i ↔ ∃ i, x ∈ A i := Set.mem_iUnion
example {α ι : Type} (A : ι → Set α) (x : α) : x ∈ ⋂ i, A i ↔ ∀ i, x ∈ A i := Set.mem_iInter
```

`Set.mem_iUnion` y `Set.mem_iInter` son teoremas de Mathlib que se comprobaron con `#check`: `x ∈ ⋃ i, s i ↔ ∃ i, x ∈ s i` y `x ∈ ⋂ i, s i ↔ ∀ (i : ι), x ∈ s i`. Con ellos, dos ejemplos de intersección vacía y de unión llena, con la familia `A n = {m | n ≤ m}` de los naturales que son al menos `n`:

```
example : (⋂ n : ℕ, {m : ℕ | n ≤ m}) = ∅ := by
  ext m
  constructor
  · intro h
    have h1 : m + 1 ≤ m := Set.mem_iInter.mp h (m + 1)
    omega
  · intro h
    exact h.elim
```

Tras `ext m`, la meta es `m ∈ ⋂ n, {m | n ≤ m} ↔ m ∈ ∅`. En la ida, `h` dice que `m` está en todos los conjuntos de la familia; se usa con el índice `m + 1` (elegir el índice le toca a quien usa un «para todo») y sale `m + 1 ≤ m`, que `omega` refuta. En la vuelta, `h : m ∈ ∅` es una demostración de `False` y `h.elim` concluye cualquier cosa.

El día 24 es la ley de De Morgan para familias: el complemento de una unión es la intersección de los complementos.

**Teorema 7.5** (De Morgan para familias (día 24)). Para una familia $(A_i)_{i\in I}$ de subconjuntos de $X$, $\bigl(\bigcup_i A_i\bigr)^{c}=\bigcap_i A_i^{c}$.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-demorgan).** Sea $x\in X$. Entonces $x\in(\bigcup_iA_i)^c$ si y solo si no existe $i$ con $x\in A_i$, si y solo si para todo $i$ se tiene $x\notin A_i$, si y solo si $x\in\bigcap_iA_i^c$. $\blacksquare$

∎

En Lean, el «si y solo si no existe… para todo» son dos funciones: dada una demostración de «no existe», para todo `i` una demostración de `x ∉ A i`; y al revés. Las dos salen con las herramientas del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html):

```
theorem dia024_de_morgan_familias {α ι : Type} (A : ι → Set α) :
    (⋃ i, A i)ᶜ = ⋂ i, (A i)ᶜ := by
  ext x
  rw [Set.mem_compl_iff, Set.mem_iUnion, Set.mem_iInter]
  constructor
  · intro h i hi
    exact h ⟨i, hi⟩
  · rintro h ⟨i, hi⟩
    exact h i hi
```

`rw [...]` reemplaza una expresión por otra equivalente (la explica el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)); aquí traduce las tres pertenencias, y la meta queda `⊢ ¬∃ i, x ∈ A i ↔ ∀ (i : ι), x ∈ (A i)ᶜ`. En la ida, `intro h i hi` toma `h : ¬∃ i, x ∈ A i`, un `i` cualquiera y `hi : x ∈ A i`, y debe llegar a `False`: el testigo `⟨i, hi⟩` es la demostración que `h` no admite. En la vuelta, `rintro h ⟨i, hi⟩` desarma el existe de la hipótesis y `h i hi` choca con él. Esta demostración **no usa lógica clásica**: ninguna negación pasa al otro lado, y `#print axioms dia024_de_morgan_familias` responde `depends on axioms: [propext, Quot.sound]` (sin `Classical.choice`).

**Observación 7.6** (La galería). **Día 24** (entra aquí; no vuelve): `dia024_de_morgan_familias`. La versión automática, de una línea, es `ext x; simp`; con `simp?` Lean dice qué reglas usó: `simp only [Set.compl_iUnion, Set.mem_iInter, Set.mem_compl_iff]`.

*Diagrama: **Unión e intersección de una familia.** Cinco conjuntos `A 0, …, A 4` como franjas horizontales, y un elemento `x` que está en las franjas 1, 2 y 4. Como está en alguna, `x ∈ ⋃ i, A i` (hay un testigo, `i = 1`); como no está en todas, `x ∉ ⋂ i, A i` (la franja 0 lo contradice). Abajo, De Morgan: `x ∉ ⋃ i, A i` equivale a «para todo `i`, `x ∉ A i`», que es `x ∈ ⋂ i, (A i)ᶜ`.* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-4))

## Imagen e imagen inversa

> **Imagínalo así.** Un padrón con direcciones: `f` lleva a cada persona a su casa. La **imagen** de un grupo `A` de personas son las casas donde vive alguien de `A`: «a dónde van a parar». La **imagen inversa** de un grupo `B` de casas son las personas que viven en alguna de ellas: «de dónde vienen».

Las dos son conjuntos definidos por una propiedad. Con `#print` se ve:

```
#print Set.image
#print Set.preimage
```

```
def Set.image.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set α → Set β :=
fun {α} {β} f s => {x | ∃ a ∈ s, f a = x}
def Set.preimage.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set β → Set α :=
fun {α} {β} f s => {x | f x ∈ s}
```

La imagen `f '' A` (*image*) es `{y | ∃ a ∈ A, f a = y}`: pertenecer a ella es **dar un testigo**. La imagen inversa `f ⁻¹' B` (*preimage*) es `{x | f x ∈ B}`: pertenecer a ella es **aplicar la función y preguntar**. Del día 32:

**Teorema 7.7** (la imagen inversa respeta la unión (día 32)). Para $f\colon X\to Y$ y $A,B\subseteq Y$, $f^{-1}(A\cup B)=f^{-1}(A)\cup f^{-1}(B)$.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-preimagen).** Para $x\in X$: $x\in f^{-1}(A\cup B)$ si y solo si $f(x)\in A\cup B$, si y solo si $f(x)\in A$ o $f(x)\in B$, si y solo si $x\in f^{-1}(A)$ o $x\in f^{-1}(B)$. $\blacksquare$

∎

Cada «si y solo si» del papel es una definición que se despliega, y por eso en Lean no queda trabajo: la igualdad es cierta **por definición** y se cierra con `rfl`. A mano, con `ext`, se ve cada paso:

```
theorem dia032_preimagen_union {α β : Type} (f : α → β) (A B : Set β) :
    f ⁻¹' (A ∪ B) = f ⁻¹' A ∪ f ⁻¹' B := rfl

example {α β : Type} (f : α → β) (A B : Set β) :
    f ⁻¹' (A ∪ B) = f ⁻¹' A ∪ f ⁻¹' B := by
  ext x
  constructor
  · intro h
    exact h
  · intro h
    exact h
```

Las dos flechas se cierran con la misma hipótesis porque las fórmulas son la misma por definición. Del día 33, la imagen de una intersección está dentro de la intersección de las imágenes:

**Teorema 7.8** (la imagen de una intersección (día 33)). Para $f\colon X\to Y$ y $A,B\subseteq X$, $f(A\cap B)\subseteq f(A)\cap f(B)$.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-imagen).** Sea $y\in f(A\cap B)$: hay $x\in A\cap B$ con $f(x)=y$. Como $x\in A$, $y=f(x)\in f(A)$; como $x\in B$, $y\in f(B)$. $\blacksquare$

∎

```
theorem dia033_imagen_inter {α β : Type} (f : α → β) (A B : Set α) :
    f '' (A ∩ B) ⊆ f '' A ∩ f '' B := by
  rintro y ⟨x, ⟨hxA, hxB⟩, rfl⟩
  exact ⟨⟨x, hxA, rfl⟩, ⟨x, hxB, rfl⟩⟩
```

Papel y Lean, en paralelo:

- **Papel:** «Sea $y\in f(A\cap B)$: hay $x\in A\cap B$ con $f(x)=y$.» **Lean:** `rintro y ⟨x, ⟨hxA, hxB⟩, rfl⟩`. **Panel:** `x : α`, `hxA : x ∈ A`, `hxB : x ∈ B` y `⊢ f x ∈ f '' A ∩ f '' B`. El patrón `rfl` usó `f x = y` para **reemplazar** `y` por `f x`.
- **Papel:** «Como $x\in A$, $f(x)\in f(A)$; como $x\in B$, $f(x)\in f(B)$.» **Lean:** `exact ⟨⟨x, hxA, rfl⟩, ⟨x, hxB, rfl⟩⟩`. **Panel:** sin metas. Cada `⟨x, hxA, rfl⟩` es un testigo, la prueba de que está en el conjunto y `f x = f x`.

*Diagrama: **Imagen e imagen inversa.** A la izquierda el dominio con un subconjunto `A` (en acento); a la derecha el codominio. Las flechas de `f` llevan `A` sobre `f '' A` (resaltado). En el codominio, un subconjunto `B` y, hacia atrás, la región del dominio que cae dentro de `B`: es `f ⁻¹' B`. Dos flechas llegan al mismo punto, y el codominio tiene un punto sin flecha.* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-5))

¿Vale la igualdad? Antes de leer la respuesta, mírala con los ojos:

> **Laboratorio interactivo: Imagen e imagen inversa: arma una función con flechas y mira cuál de las dos respeta la intersección**
>
> Cada elemento del dominio $\{1,2,3\}$ tiene un menú para elegir adónde va en el codominio $\{a,b,c,d\}$; marca dos subconjuntos $A$ y $B$ del dominio y dos subconjuntos $C$ y $D$ del codominio. La lectura calcula las cuatro cosas: $f(A\cap B)$ contra $f(A)\cap f(B)$, y $f^{-1}(C\cap D)$ contra $f^{-1}(C)\cap f^{-1}(D)$. El botón «Buscar un contraejemplo» revisa todas las parejas de subconjuntos y dice si la imagen respetó la intersección en todos los casos. Empieza con la función que lleva todo a un solo punto, y después con una que no repite ninguno.
>
> Se usa en la página: https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-lab-2

El laboratorio muestra la diferencia entre un testigo y una pregunta. En el día 33 solo se probó `⊆`; la otra inclusión falla en general: dos puntos distintos del dominio pueden llegar al mismo punto, y la imagen de la intersección se queda corta. Un contraejemplo, con una función que lo manda todo al cero:

```
example : ¬ ∀ A B : Set ℕ, (fun _ : ℕ => (0 : ℕ)) '' (A ∩ B) =
    (fun _ : ℕ => (0 : ℕ)) '' A ∩ (fun _ : ℕ => (0 : ℕ)) '' B := by
  intro h
  have h0 : (0 : ℕ) ∈ (fun _ : ℕ => (0 : ℕ)) '' ({0} : Set ℕ) ∩
      (fun _ : ℕ => (0 : ℕ)) '' ({1} : Set ℕ) :=
    ⟨⟨0, rfl, rfl⟩, ⟨1, rfl, rfl⟩⟩
  rw [← h] at h0
  obtain ⟨x, ⟨hx0, hx1⟩, _⟩ := h0
  have e0 : x = 0 := hx0
  have e1 : x = 1 := hx1
  omega
```

Con `A = {0}` y `B = {1}` la imagen de la intersección es vacía, pero cada imagen contiene al `0`. La igualdad solo vale si la función no «junta» elementos distintos, y eso se llama inyectividad. Mathlib lo tiene como `Set.image_inter`, con esa hipótesis; sin ella Lean lo rechaza:

```
example (f : ℕ → ℕ) (A B : Set ℕ) :
    f '' (A ∩ B) = f '' A ∩ f '' B := Set.image_inter
```

```
error: Type mismatch
  Set.image_inter
has type
  Function.Injective ?m.14 → ?m.14 '' (?m.15 ∩ ?m.16) = ?m.14 '' ?m.15 ∩ ?m.14 '' ?m.16
but is expected to have type
  f '' (A ∩ B) = f '' A ∩ f '' B
```

`Set.image_inter` **no es** la igualdad: espera una demostración de `Function.Injective f` y recién entonces la entrega. Los `?m.14` son incógnitas que Lean aún no resolvió.

**Observación 7.9** (La galería). **Días 32 y 33** (entran aquí; el 32 y el 33 vuelven en el [cap. 8](https://aaramirez.github.io/lean/08-estructuras-y-clases.html)): `dia032_preimagen_union` y `dia033_imagen_inter`. La imagen inversa lo respeta todo (unión, intersección, complemento); la imagen solo respeta la unión.

## Inyectiva, sobreyectiva, biyectiva e inversa

Las tres propiedades de una función son definiciones; Lean las muestra así:

```
#print Function.Injective
#print Function.Surjective
#print Function.Bijective
```

```
def Function.Injective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ ⦃a₁ a₂ : α⦄, f a₁ = f a₂ → a₁ = a₂
def Function.Surjective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ (b : β), ∃ a, f a = b
def Function.Bijective.{u₁, u₂} : {α : Sort u₁} → {β : Sort u₂} → (α → β) → Prop :=
fun {α} {β} f => Function.Injective f ∧ Function.Surjective f
```

Una función es **inyectiva** (*injective*) si nunca junta a dos elementos distintos: de `f a₁ = f a₂` sale `a₁ = a₂`. Es **sobreyectiva** (*surjective*) si todo elemento del codominio es imagen de alguno: un «para todo `b`, existe `a`». Es **biyectiva** (*bijective*) si es las dos cosas. En el padrón: inyectiva, nadie comparte casa; sobreyectiva, ninguna casa queda vacía. Se prueban con el [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html): una inyectiva es un `∀` (`intro`), una sobreyectiva un `∀ ∃` (se ofrece un testigo). Del día 30:

**Teorema 7.10** (la composición de inyectivas (día 30)). Si $f\colon X\to Y$ y $g\colon Y\to Z$ son inyectivas, $g\circ f$ es inyectiva.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-iny-comp).** Sean $a,b\in X$ con $g(f(a))=g(f(b))$. Como $g$ es inyectiva, $f(a)=f(b)$. Como $f$ es inyectiva, $a=b$. $\blacksquare$

∎

```
theorem dia030_iny_comp {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    Function.Injective (g ∘ f) := by
  intro a b h
  apply hf
  apply hg
  exact h
```

El papel va hacia **adelante**; Lean va hacia **atrás**: tras `intro a b h` el panel es `h : (g ∘ f) a = (g ∘ f) b` y `⊢ a = b`; `apply hf` cambia la meta por `f a = f b` y `apply hg` por `g (f a) = g (f b)`, que `exact h` cierra porque `(g ∘ f) a` **es**, por definición, `g (f a)`.

**Observación 7.11** (La galería). **Día 30** (entra aquí, en el cap. 7): `dia030_iny_comp`. Mathlib lo trae como `Function.Injective.comp`, con las hipótesis en orden inverso: `hg.comp hf`.

Falta ver cuándo **no** valen. La función `n ↦ n + 1` en los naturales no junta dos números, pero ninguno la lleva al cero:

```
example : Function.Injective (fun n : ℕ => n + 1) := by
  intro a b h
  have h' : a + 1 = b + 1 := h
  omega

example : ¬ Function.Surjective (fun n : ℕ => n + 1) := by
  intro h
  obtain ⟨n, hn⟩ := h 0
  have hn' : n + 1 = 0 := hn
  omega
```

En la segunda, `h 0` demuestra «existe `n` con `n + 1 = 0`»; `obtain` la abre y `omega` ve la contradicción. Los `have … := h` solo reescriben la hipótesis sin la función anónima, para que `omega` la lea.

Una **inversa** (*inverse*) deshace a la función. Lean distingue dos lados: `Function.LeftInverse g f` es `g (f x) = x` para todo `x`, y `Function.RightInverse g f` es `f (g y) = y`. Una inversa por la izquierda obliga a que `f` sea inyectiva (aplicar `g` a `f a = f b` devuelve `a = b`):

```
theorem inyectiva_de_inversa {α β : Type} (f : α → β) (g : β → α)
    (h : Function.LeftInverse g f) : Function.Injective f := by
  intro a b hab
  have h1 := congrArg g hab
  rw [h a, h b] at h1
  exact h1
```

`congrArg g hab` aplica `g` a los dos lados de `hab` y da `g (f a) = g (f b)`; los dos `rw` usan `h a : g (f a) = a` y `h b` para dejar `a = b`. Y toda biyección tiene inversa **por los dos lados**. La táctica `choose` la fabrica: de `∀ y, ∃ a, f a = y` extrae una función `g` que a cada `y` le da el `a` que existe.

```
theorem biyectiva_tiene_inversa {α β : Type} (f : α → β)
    (hf : Function.Bijective f) :
    ∃ g : β → α, (∀ x, g (f x) = x) ∧ (∀ y, f (g y) = y) := by
  obtain ⟨hi, hs⟩ := hf
  choose g hg using hs
  exact ⟨g, fun x => hi (hg (f x)), hg⟩
```

Tras `choose g hg using hs`, el panel tiene `g : β → α` y `hg : ∀ (b : β), f (g b) = b`. La mitad `∀ y, f (g y) = y` es exactamente `hg`. La otra mitad es el único paso de ingenio: para ver `g (f x) = x`, como `f (g (f x)) = f x` (es `hg (f x)`), la inyectividad `hi` da `g (f x) = x`. `#print axioms biyectiva_tiene_inversa` responde `depends on axioms: [Classical.choice]`: elegir un `a` para cada `y` es justamente el axioma de elección. En Mathlib todo esto es un teorema, `Function.bijective_iff_has_inverse : Bijective f ↔ ∃ g, LeftInverse g f ∧ RightInverse g f`.

*Diagrama: **Inyectiva, sobreyectiva, biyectiva.** Tres funciones de un dominio de cuatro puntos a un codominio, dibujadas con flechas. La primera es inyectiva pero no sobreyectiva (un punto de llegada sin flecha, con círculo punteado); la segunda es sobreyectiva pero no inyectiva (dos flechas llegan al mismo punto); la tercera es biyectiva y a la derecha su inversa recorre las flechas al revés.* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-6))

## Relaciones de equivalencia y cocientes

> **Imagínalo así.** Las horas de un reloj de doce horas: las 15 y las 3 marcan el mismo punto, y también las 27 y las 51. Dos horas son «lo mismo» si difieren en un múltiplo de 12, y así las infinitas horas se agrupan en doce **clases**. Un cociente es el conjunto cuyos elementos son las clases.

Una **relación de equivalencia** (*equivalence relation*) es reflexiva, simétrica y transitiva; la teoría en papel está en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html). Del día 35:

**Teorema 7.12** (la congruencia es una equivalencia (día 35)). En $\mathbb Z$, «$a\sim b$ si $a$ y $b$ tienen el mismo resto al dividir por $n$» es reflexiva, simétrica y transitiva.

**Demostración · [Teorema 7.12](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-congruencia).** Reflexiva: $a$ tiene el mismo resto que $a$. Simétrica: si $a$ y $b$ tienen el mismo resto, $b$ y $a$ también. Transitiva: si $a$ y $b$ lo comparten, y $b$ y $c$ también, entonces $a$ y $c$. $\blacksquare$

∎

Cada elemento define su **clase de equivalencia** (*equivalence class*): el conjunto de todos los que se relacionan con él, y cualquiera de ellos sirve de **representante** (*representative*) de la clase. En Lean, `Equivalence r` (*equivalence*) es una estructura con tres campos, `refl`, `symm` y `trans`, y un **`Setoid`** (*setoid*) es una relación junto con esa prueba. El símbolo `a ≈ b` es la relación del `Setoid` que esté a la vista. Los tres campos son de una línea (la igualdad de números ya es simétrica y transitiva):

```
theorem dia035_equivalencia (n : ℤ) : Equivalence (fun a b : ℤ => a % n = b % n) :=
  ⟨fun _ => rfl, fun h => h.symm, fun h₁ h₂ => h₁.trans h₂⟩

instance mod6 : Setoid ℤ where
  r a b := a % 6 = b % 6
  iseqv := dia035_equivalencia 6
```

`instance` registra el `Setoid` para que Lean lo use solo (las instancias las explica el [cap. 8](https://aaramirez.github.io/lean/08-estructuras-y-clases.html)). El **cociente** (*quotient*) `Quotient mod6` es el tipo de las clases, con un elemento `⟦a⟧` por cada representante `a`. Dos teoremas dicen cuándo dos clases son la misma: `Quotient.sound : a ≈ b → ⟦a⟧ = ⟦b⟧` y su recíproco `Quotient.exact`.

```
example : (⟦(10 : ℤ)⟧ : Quotient mod6) = ⟦(4 : ℤ)⟧ :=
  Quotient.sound (by show (10 : ℤ) % 6 = 4 % 6; norm_num)
```

El `show` convierte `10 ≈ 4` en `10 % 6 = 4 % 6`, que `norm_num` verifica: 10 y 4 son dos nombres de la misma clase.

Del día 36, dos elementos están relacionados exactamente cuando generan la misma clase. Con un `Setoid` cualquiera, la clase de `a` es `{x | x ≈ a}`, un conjunto como los de siempre, y la demostración mezcla las dos mitades del capítulo: `ext` para la igualdad de clases y `refl`, `symm` y `trans` en lugar de hechos sobre números.

```
theorem dia036_clases {α : Type} (s : Setoid α) (a b : α) :
    a ≈ b ↔ {x | x ≈ a} = {x | x ≈ b} := by
  constructor
  · intro hab
    ext x
    constructor
    · intro hx
      exact s.iseqv.trans hx hab
    · intro hx
      exact s.iseqv.trans hx (s.iseqv.symm hab)
  · intro h
    have : a ∈ {x | x ≈ b} := by
      rw [← h]
      exact s.iseqv.refl a
    exact this
```

**Observación 7.13** (La galería). **Días 35, 36 y 37** (entran aquí; no vuelven): `dia035_equivalencia`, `dia036_clases` y `dia037_bien_definida`, una sola historia: una relación de equivalencia, sus clases y las funciones que se definen sobre ellas.

Ahora lo difícil. Un cociente tiene un solo elemento por clase, así que una función definida «con el representante» corre un riesgo: que el valor dependa de **cuál** representante se escogió. Eso es lo que decide el laboratorio.

> **Laboratorio interactivo: Bien definida o no: elige una función en las clases, apuesta si está bien definida y busca dos representantes que la contradigan**
>
> Elige una función definida «con el representante» sobre las clases de los enteros módulo 6 (o sobre las fracciones). Primero decide si está bien definida; hasta que lo hagas, los controles están bloqueados. Después elige dos representantes de la misma clase con los deslizadores: la lectura dice qué da la función con cada uno. Un botón busca por ti una pareja que la contradiga, y otro compara tu veredicto con la respuesta. Una función está bien definida solo si **todas** las parejas de representantes de la misma clase dan el mismo valor.
>
> Dos representantes son «de la misma clase» cuando están relacionados: los enteros a y a′ de la misma clase módulo 6, o las fracciones p/q y mp/mq. El valor que da la función debería ser el mismo con cualquiera de los dos.
>
> Se usa en la página: https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-lab-3

Después del laboratorio, la regla de Lean. Para definir una función sobre un cociente se usa **`Quotient.lift`**: se da la función sobre los representantes **y** una demostración de que, si `a ≈ b`, da el mismo valor. Esa demostración es que la función esté **bien definida** (*well-defined*). Del día 37:

**Teorema 7.14** (una función bien definida en el cociente (día 37)). La función $[a]\mapsto a \bmod 3$ está bien definida sobre las clases de $\mathbb Z$ módulo $6$: si $a\equiv b\pmod 6$, entonces $a\equiv b\pmod 3$.

**Demostración · [Teorema 7.14](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-bien-definida).** Si $a\equiv b\pmod 6$, entonces $6$ divide a $a-b$. Como $3$ divide a $6$, también divide a $a-b$. $\blacksquare$

∎

```
theorem dia037_bien_definida (a b : ℤ) (h : a ≈ b) : a % 3 = b % 3 := by
  have h' : a % 6 = b % 6 := h
  omega

def tres : Quotient mod6 → ℤ :=
  Quotient.lift (fun a : ℤ => a % 3) dia037_bien_definida

example : tres (⟦(10 : ℤ)⟧) = 1 := rfl

theorem tres_lt (q : Quotient mod6) : tres q < 3 := by
  induction q using Quotient.inductionOn with
  | _ a =>
    show a % 3 < 3
    omega
```

`tres` queda definida sobre las **clases**: `tres (⟦10⟧)` calcula (el paréntesis hace falta con `import Mathlib` completo, donde `f⟦n⟧` es otra notación, la del desplazamiento en categorías) `10 % 3 = 1`, y `rfl` lo confirma. Para demostrar algo **sobre todos** los elementos del cociente, `Quotient.inductionOn` baja a los representantes («sea `a` un representante»), como en `tres_lt`. Mathlib trae la aritmética módulo $n$ ya hecha, como `ZMod n`; hacerlo a mano una vez deja ver lo que Lean exige para llamar «función» a lo que sale de un cociente.

Si la función **no** está bien definida, Lean no deja construirla. Con `a % 4` en lugar de `a % 3`, `10` y `4` son la misma clase pero dan `2` y `0`, y `omega` no puede probar la obligación (el texto de abajo es el error real):

```
def mala : Quotient mod6 → ℤ :=
  Quotient.lift (fun a : ℤ => a % 4) (by
    intro a b h
    have h' : a % 6 = b % 6 := h
    omega)
```

```
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  0 ≤ d - 6*e ≤ 5
  0 ≤ d - 4*f ≤ 3
  3*c - 3*e + 2*f - 2*g ≤ -1
  0 ≤ 6*c + d - 6*e - 4*g ≤ 3
where
 c := a / 6
 d := b
 e := b / 6
 f := b / 4
 g := a / 4
```

Se lee: «hay representantes `a` y `b` que cumplen `a % 6 = b % 6` y no `a % 4 = b % 4`». Las letras `c`…`g` son nombres internos de `a / 6`, `b`, `b / 6`, `b / 4` y `a / 4`; lo importante es que `omega` **encontró** que la obligación puede romperse.

*Diagrama: **Un cociente y una función bien definida.** Arriba, los enteros del 0 al 11 en una fila; abajo, las seis clases módulo 6, y una flecha de cada entero a su clase (`⟦a⟧`). Abajo, `Quotient.lift` pide la función sobre representantes y una prueba de que no depende del representante: `a % 3` pasa (4 y 10 dan 1 y 1), `a % 4` no (4 y 10 dan 0 y 2).* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-7))

### Práctica (en el navegador): Define el cociente de los enteros módulo 6 y estrénalo con una función bien y mal definida

En https://live.lean-lang.org/ pega este bloque (con `import Mathlib` arriba si hace falta) y mira que compila. Después cambia el `3` de `a % 3` por un `4`, compila otra vez y lee el mensaje de `omega`. Prueba también `a % 12`, `a % 2` y `a % 6`: ¿cuáles compilan?

```
instance mod6 : Setoid ℤ where
  r a b := a % 6 = b % 6
  iseqv := ⟨fun _ => rfl, fun h => h.symm, fun h₁ h₂ => h₁.trans h₂⟩

def residuo : Quotient mod6 → ℤ :=
  Quotient.lift (fun a : ℤ => a % 3) (by
    intro a b h
    have h' : a % 6 = b % 6 := h
    omega)

#eval residuo (⟦(10 : ℤ)⟧)
#eval residuo (⟦(4 : ℤ)⟧)
```

**Qué observar:** los dos `#eval` dan el mismo valor (`1`), aunque `10` y `4` sean representantes distintos de la clase; con un módulo que no divide a 6, `omega` falla y Lean no deja definir la función. Lo que falla es la **demostración de buena definición**, no el cálculo.

## El teorema de Cantor en pocas líneas

> **Imagínalo así.** Los habitantes de un pueblo eligen, cada uno, un club (un conjunto de habitantes; puede ser vacío o incluirse a sí mismo). Se forma un club nuevo con los habitantes que **no pertenecen al club que ellos mismos eligieron**. Ningún habitante pudo haberlo elegido: si lo eligió $a$, ¿pertenece $a$ a su propio club? Si pertenece, no debería; si no, debería.

El día 39 dice que ninguna función de un conjunto en el conjunto de sus partes las cubre todas: hay más subconjuntos que elementos, incluso con conjuntos infinitos.

**Teorema 7.15** (Cantor (día 39)). Para todo conjunto $X$ y toda función $f\colon X\to\mathcal P(X)$, $f$ no es sobreyectiva.

> **Laboratorio interactivo: La diagonal de Cantor: propón una función de A en sus partes y mira el subconjunto que se escapa**
>
> Una tabla marca, en la fila $i$, el subconjunto $f(i)$ de $A=\{1,\dots,n\}$ (casilla encendida si $j\in f(i)$). Cambia las casillas a tu gusto, o repártelas al azar (semilla 2026, con «Otra semilla» para repetir). La diagonal es la casilla $(i,i)$ de cada fila; el subconjunto $D$ de los $i$ cuya casilla de la diagonal está **apagada** se arma solo y se compara con cada fila. Prueba «Poner D como fila 1»: la diagonal cambia, y aparece un nuevo $D$ que tampoco está.
>
> Toca una casilla para encenderla (●, el elemento j está en f(i)) o apagarla (○). Las casillas de la diagonal van con marco grueso. La última fila, con borde de guiones, es D: lo contrario de la diagonal.
>
> Se usa en la página: https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-lab-4

**Demostración · [Teorema 7.15](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#lean07-cantor).** Sea $f\colon X\to\mathcal P(X)$ y $D=\{x\in X : x\notin f(x)\}$. Si $f$ fuera sobreyectiva, habría $a$ con $f(a)=D$. Entonces $a\in D$ si y solo si $a\notin f(a)$ (definición de $D$), y como $f(a)=D$, $a\in f(a)$ si y solo si $a\notin f(a)$. Una proposición equivalente a su negación es contradictoria. $\blacksquare$

∎

En Lean el conjunto $D$ se escribe tal cual:

```
theorem dia039_cantor {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  have h : a ∈ f a ↔ a ∉ f a := by
    constructor
    · intro h
      rw [ha] at h
      exact h
    · intro h
      rw [ha]
      exact h
  have hn : a ∉ f a := fun hm => h.mp hm hm
  exact hn (h.mpr hn)
```

Papel y Lean, en paralelo:

- **Papel:** «Si $f$ fuera sobreyectiva…» **Lean:** `intro hf`. **Panel:** `hf : Function.Surjective f`, meta `⊢ False` (un `¬P` es `P → False`).
- **Papel:** «…habría $a$ con $f(a)=D$.» **Lean:** `obtain ⟨a, ha⟩ := hf {x | x ∉ f x}`. **Panel:** `a : α` y `ha : f a = {x | x ∉ f x}`. La sobreyectividad se **aplica a $D$**: la idea de la diagonal está en esta línea.
- **Papel:** «$a\in f(a)$ si y solo si $a\notin f(a)$.» **Lean:** el `have h`, con `rw [ha]` en cada flecha. **Panel:** tras `rw [ha] at h`, `h : a ∈ {x | x ∉ f x}`, que por definición es `a ∉ f a`.
- **Papel:** «Una proposición equivalente a su negación es contradictoria.» **Lean:** las dos últimas líneas: `hn` prueba `a ∉ f a` y `hn (h.mpr hn)` cierra con `False`.

**Observación 7.16** (La galería). **Día 39** (entra aquí; vuelve en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) y en el [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html)): `dia039_cantor`. En el cap. 9 se compara con la versión de Mathlib.

*Diagrama: **La diagonal.** Una tabla de cinco filas y cinco columnas: la fila $i$ es el subconjunto $f(i)$ (círculo lleno si $j\in f(i)$). La diagonal tiene contorno grueso. Debajo, $D$ tiene en cada columna lo contrario de la diagonal. $D$ difiere de cada fila justo en la casilla donde esa fila cruza la diagonal, así que no es ninguna fila.* ([ver el diagrama](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html#07-diagrama-8))

Mathlib trae el teorema, con el mismo enunciado y un nombre que se encuentra buscando:

```
#check @Function.cantor_surjective
#check @Function.cantor_injective

example {α : Type} (f : α → Set α) : ¬ Function.Surjective f :=
  Function.cantor_surjective f

example (f : ℕ → Set ℕ) : ∃ S : Set ℕ, ∀ n, f n ≠ S := by
  by_contra h
  apply Function.cantor_surjective f
  intro S
  by_contra hS
  exact h ⟨S, fun n hn => hS ⟨n, hn⟩⟩
```

La primera salida es `@Function.cantor_surjective : ∀ {α : Type u_1} (f : α → Set α), ¬Function.Surjective f`; la segunda, el enunciado dual: no hay inyección de `Set α` en `α`. El último ejemplo es la consecuencia clásica: ninguna lista `f 0, f 1, f 2, …` de subconjuntos de `ℕ` los agota, así que `Set ℕ` no es numerable (la cardinalidad está en el [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html)).

La demostración de Cantor no necesita lógica clásica, y Lean lo confirma: `#print axioms dia039_cantor` y `#print axioms Function.cantor_surjective` responden `does not depend on any axioms`.

> **En la práctica.** **Dónde vive cada idea.** Los conjuntos y las funciones de este capítulo son los de todo Mathlib: casi cualquier teorema de análisis o de álgebra empieza con un `ext` o con un `Set.Subset.antisymm`. El mecanismo de `Quotient` es el de los tipos cociente de Mathlib (los grupos cociente se construyen con él); la consulta es la [documentación](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Data/Set/Basic.html) y los buscadores del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html). El teorema de Cantor es el patrón de la **diagonalización** (*diagonalization*), que reaparece en el problema de la parada ([Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html)).

### Práctica (en el navegador): Demuestra De Morgan para familias, «la imagen inversa lo respeta todo» y Cantor, en el editor en línea de Lean

Abarca tres secciones (familias, imagen inversa, Cantor). Abre https://live.lean-lang.org/ (sin registro; ya trae Mathlib) y pega este esqueleto (si falta Mathlib, agrega `import Mathlib` arriba). Cada `sorry` es un hueco que tienes que llenar con las ideas del capítulo (o en tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), si ya lo creaste).

```
theorem de_morgan_inter {α ι : Type} (A : ι → Set α) :
    (⋂ i, A i)ᶜ = ⋃ i, (A i)ᶜ := by
  sorry

theorem preimagen_inter_compl {α β : Type} (f : α → β) (A B : Set β) :
    f ⁻¹' (A ∩ Bᶜ) = f ⁻¹' A ∩ (f ⁻¹' B)ᶜ := by
  sorry

theorem cantor_propio {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  sorry
```

Haz los tres en orden. En el primero empieza con `ext x` y escribe con tus palabras la meta que ves. En el segundo prueba `rfl` y, si lo logras, haz también la versión con `ext x` y `constructor`. En el tercero usa `obtain ⟨a, ha⟩ := hf {x | x ∉ f x}`. Después cambia una cosa a propósito (en el primero, `⋃` por `⋂` en el lado derecho) y lee el error: el enunciado se volvió falso.

**Qué observar:** `ext` convierte cada igualdad de conjuntos en una equivalencia lógica; después de esa línea el panel ya no habla de conjuntos, sino de `x ∈ …`, `∧`, `∨` y `¬`. Y en el tercero, la línea que aplica la sobreyectividad a `{x | x ∉ f x}` es la que contiene toda la idea.

**Solución**

```
theorem de_morgan_inter {α ι : Type} (A : ι → Set α) :
    (⋂ i, A i)ᶜ = ⋃ i, (A i)ᶜ := by
  ext x
  simp only [Set.mem_compl_iff, Set.mem_iInter, Set.mem_iUnion]
  constructor
  · intro h
    by_contra hn
    apply h
    intro i
    by_contra hi
    exact hn ⟨i, hi⟩
  · rintro ⟨i, hi⟩ h
    exact hi (h i)

theorem preimagen_inter_compl {α β : Type} (f : α → β) (A B : Set β) :
    f ⁻¹' (A ∩ Bᶜ) = f ⁻¹' A ∩ (f ⁻¹' B)ᶜ := rfl

theorem cantor_propio {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  have h : a ∈ f a ↔ a ∉ f a := by
    constructor
    · intro h
      rw [ha] at h
      exact h
    · intro h
      rw [ha]
      exact h
  have hn : a ∉ f a := fun hm => h.mp hm hm
  exact hn (h.mpr hn)
```

El primero usa lógica clásica (`by_contra`), a diferencia del día 24. El segundo es `rfl`: cada pertenencia se despliega a la propiedad de `f x`.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Demuestra que `A ∩ B = B ∩ A`, primero con `ext` y `constructor`, y después con una línea de Mathlib (`Set.inter_comm`).

**Pista.** En cada flecha, `rintro ⟨h1, h2⟩` y se arma el par al revés.

**Solución**

```
example {α : Type} (A B : Set α) : A ∩ B = B ∩ A := by
  ext x
  constructor
  · rintro ⟨h1, h2⟩
    exact ⟨h2, h1⟩
  · rintro ⟨h1, h2⟩
    exact ⟨h2, h1⟩

example {α : Type} (A B : Set α) : A ∩ B = B ∩ A := Set.inter_comm A B
```

**Ejercicio 7.2** ★☆☆. Demuestra `A ⊆ A ∪ B` y que `A ⊆ B` implica `A ∪ B = B`.

**Pista.** La segunda es doble inclusión: `A ∪ B ⊆ B` por casos en la unión.

**Solución**

```
example {α : Type} (A B : Set α) : A ⊆ A ∪ B := by
  intro x hx
  exact Or.inl hx

example {α : Type} (A B : Set α) (h : A ⊆ B) : A ∪ B = B := by
  apply Set.Subset.antisymm
  · rintro x (hx | hx)
    · exact h hx
    · exact hx
  · intro x hx
    exact Or.inr hx
```

**Ejercicio 7.3** ★★☆. Demuestra la distributiva de la unión sobre la intersección, `A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C)`, a mano y con `simp only` seguido de `tauto`.

**Pista.** Es el día 23 con «y» y «o» cambiados.

**Solución**

```
example {α : Type} (A B C : Set α) : A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C) := by
  ext x
  constructor
  · rintro (hA | ⟨hB, hC⟩)
    · exact ⟨Or.inl hA, Or.inl hA⟩
    · exact ⟨Or.inr hB, Or.inr hC⟩
  · rintro ⟨hAB, hAC⟩
    rcases hAB with hA | hB
    · exact Or.inl hA
    · rcases hAC with hA | hC
      · exact Or.inl hA
      · exact Or.inr ⟨hB, hC⟩

example {α : Type} (A B C : Set α) : A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto
```

**Ejercicio 7.4** ★★☆. Demuestra que la imagen inversa respeta la intersección, `f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B`, y que `f '' (f ⁻¹' B) ⊆ B`.

**Pista.** La primera es `rfl`. La segunda: un `y` de la imagen viene de un `x` con `f x ∈ B` y `f x = y`.

**Solución**

```
example {α β : Type} (f : α → β) (A B : Set β) :
    f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B := rfl

example {α β : Type} (f : α → β) (B : Set β) : f '' (f ⁻¹' B) ⊆ B := by
  rintro y ⟨x, hx, rfl⟩
  exact hx
```

**Ejercicio 7.5** ★★☆. Demuestra que la composición de sobreyectivas es sobreyectiva y que si `g ∘ f` es inyectiva, entonces `f` es inyectiva.

**Pista.** Para la primera, dado `c`, usa `hg c` y luego `hf b`. La segunda es como el día 30.

**Solución**

```
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (g ∘ f) := by
  intro c
  obtain ⟨b, hb⟩ := hg c
  obtain ⟨a, ha⟩ := hf b
  exact ⟨a, by rw [Function.comp_apply, ha, hb]⟩

example {α β γ : Type} (f : α → β) (g : β → γ)
    (h : Function.Injective (g ∘ f)) : Function.Injective f := by
  intro a b hab
  apply h
  exact congrArg g hab
```

**Ejercicio 7.6** ★★★. Con el `Setoid` `mod6` del capítulo, define la función `masTres` de `Quotient mod6` en sí mismo que a la clase `⟦a⟧` le asigna `⟦a + 3⟧`. Antes de escribirla, di qué obligación de buena definición hay que demostrar.

**Pista.** La obligación es: si `a ≈ b`, entonces `⟦a + 3⟧ = ⟦b + 3⟧`. Se cierra con `Quotient.sound`, y lo que queda es `(a + 3) % 6 = (b + 3) % 6`.

**Solución**

```
def masTres : Quotient mod6 → Quotient mod6 :=
  Quotient.lift (fun a : ℤ => (⟦a + 3⟧ : Quotient mod6)) (by
    intro a b h
    have h' : a % 6 = b % 6 := h
    apply Quotient.sound
    show (a + 3) % 6 = (b + 3) % 6
    omega)

example : masTres (⟦(4 : ℤ)⟧) = ⟦(1 : ℤ)⟧ :=
  Quotient.sound (by show ((4 : ℤ) + 3) % 6 = 1 % 6; norm_num)
```

La obligación es que dos representantes de la misma clase den la **misma clase**, no el mismo número: por eso `Quotient.sound`.

## Con la IA

### Prompt para la IA: Ponme a prueba con igualdades de conjuntos

```
Dame cinco igualdades de conjuntos (con uniones, intersecciones, complementos y una familia) para demostrar en Lean con ext. Yo escribo la demostración; tú dime solo si compila y, si no, qué parte del panel de metas debí mirar.
```

### Prompt para la IA: Revisa mi función sobre un cociente

```
Voy a definir una función sobre las clases de enteros módulo n con Quotient.lift. Dime qué obligación de buena definición debo demostrar y con qué números puedo probar a mano que fallaría. No me des el código final.
```

## La idea clave

Un conjunto es una propiedad: toda igualdad de conjuntos se vuelve una equivalencia lógica en cuanto se toma un elemento. La imagen es un «existe», la imagen inversa solo una pregunta, y un cociente exige comprobar que lo definido no depende del representante. **Dos conjuntos son iguales si tienen los mismos elementos, y la demostración empieza siempre igual: sea x.**

## Pruébate

### Pruébate

- **¿Qué hace `ext x` sobre una meta `A = B`?**
  Respuesta: Cambia la meta por `x ∈ A ↔ x ∈ B`, con un `x` cualquiera nuevo.
- **¿Qué quiere decir `x ∈ ⋃ i, A i` y qué `x ∈ ⋂ i, A i`?**
  Respuesta: `∃ i, x ∈ A i` y `∀ i, x ∈ A i`.
- **¿Cuál de las dos, imagen o imagen inversa, respeta la intersección siempre?**
  Respuesta: La imagen inversa. La imagen solo la respeta con una función inyectiva.
- **¿Qué se demuestra para que una función sobre un cociente esté bien definida?**
  Respuesta: Que representantes equivalentes (`a ≈ b`) den el mismo valor: `f a = f b`.
- **¿Por qué `{x | x ∉ f x}` no es la imagen de ningún `a`?**
  Respuesta: Si lo fuera, `a ∈ f a` equivaldría a `a ∉ f a`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es `Quot.sound` y por qué aparece entre los axiomas de muchas demostraciones sobre conjuntos?
   Pista: busca «Lean 4 quotient types axioms» y «Quot.sound».
2. ¿Cuándo conviene escribir una definición con `⦃a⦄` y no con `{a}` en tus propios teoremas, y qué se rompe con `{a}` en `Set.Subset`?
   Pista: busca «strict implicit binder» y «Set.Subset implicit argument» en Zulip o en la documentación de Lean 4.
3. ¿Qué teoremas conocidos son equivalentes al axioma de elección (el lema de Zorn, el buen orden de Zermelo) y por qué eso sorprendió?
   Pista: busca «axiom of choice equivalents» y «Zorn's lemma».
4. ¿Qué relación tienen la paradoja de Russell y el conjunto `{x | x ∉ f x}` de Cantor?
   Pista: busca «Russell's paradox» y «naive set theory».

## Para saber más

### Para saber más

- [Mathematics in Lean: conjuntos y funciones](https://leanprover-community.github.io/mathematics_in_lean/C04_Sets_and_Functions.html) · el capítulo del libro oficial de Mathlib sobre conjuntos, funciones y cocientes, en inglés
- [Theorem Proving in Lean 4: axiomas y cálculo](https://lean-lang.org/theorem_proving_in_lean4/axioms_and_computation.html) · explica los tipos cociente y la extensionalidad de funciones, en inglés
- [Mathlib: Set.Basic](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Data/Set/Basic.html) · la documentación de los conjuntos, la fuente de los nombres de este capítulo, en inglés
- [Mathlib: Function.cantor_surjective](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Logic/Function/Basic.html) · el teorema de Cantor de Mathlib, en inglés
- [Loogle](https://loogle.lean-lang.org/) · buscador de teoremas de Mathlib por la forma del enunciado, en inglés
- [Cantor's theorem](https://en.wikipedia.org/wiki/Cantor%27s_theorem) · el teorema, su historia y la relación con la paradoja de Russell, en inglés

---

# Estructuras y clases: cómo se define un grupo

*Para decir «un grupo», Lean no repite la lista de propiedades cada vez: la guarda en una ficha con campos, una estructura (structure). Las clases de tipos (class) convierten esa ficha en un sello que un tipo puede tener, y la búsqueda de instancias encuentra el sello sola. Con eso un teorema se escribe una vez para «cualquier monoide» y sirve para los enteros, las matrices y un semáforo de tres colores. Este capítulo enseña a leer y a escribir fichas, a darle a Lean un ejemplo nuevo, a pasar de un tipo a otro con las flechas ↑ y a tratar un homomorfismo como un objeto más.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/08-estructuras-y-clases.html.

El material de Matemática está en proceso de curado: puede tener errores.

En papel, un **monoide** (*monoid*) es un conjunto con una operación asociativa y un elemento neutro. Una de sus primeras propiedades es que no puede haber dos neutros. El álgebra en papel está en [Álgebra: grupos](https://aaramirez.github.io/mate-algebra/01-grupos.html), con los [homomorfismos](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) y los [anillos](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html); aquí solo se necesita este caso.

**Teorema 8.1** (unicidad del neutro). Sea $M$ un conjunto con una operación asociativa $\cdot$ y un elemento $1$ tal que $1 \cdot a = a = a \cdot 1$ para todo $a$. Si $e$ cumple $e \cdot a = a$ para todo $a$, entonces $e = 1$.

**Demostración · [Teorema 8.1](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#lean08-neutro).** Como $1$ es neutro por la derecha, $e = e \cdot 1$. Como $e$ es neutro por la izquierda, aplicado a $a = 1$ da $e \cdot 1 = 1$. Entonces $e = 1$. $\blacksquare$

∎

Una demostración corta. Pero Lean obliga a preguntarse antes: ¿cómo se dice «sea $M$ **cualquier** conjunto con una operación asociativa y un neutro»? Con los naturales sería $+$ y $0$; con las matrices, el producto y la identidad; con un semáforo, otra operación. Repetir la demostración tres veces señala que falta una idea: **escribir la lista de propiedades una vez** y demostrar sobre ella.

**Observación 8.2** (La galería). Ningún día nuevo del [tomo 1](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html) entra aquí. El ejemplo que recorre el capítulo es el **semáforo**: verde, amarillo y rojo, con la operación «el peor de los dos» y el verde como neutro.

## Estructuras: datos con sus propiedades

> **Imagínalo así.** Una ficha de inscripción: casillas de datos y, a veces, un sello de «documento verificado» que solo se pone si el documento está en orden; sin el sello, la ficha no se recibe. Una **estructura** (*structure*) de Lean es esa ficha: reúne **datos** y **pruebas** de que cumplen algo, en un solo objeto.

La estructura más simple solo reúne datos: un punto de la cuadrícula con dos coordenadas enteras. Cada casilla es un **campo** (*field*) con nombre y tipo.

```
structure Punto where
  x : ℤ
  y : ℤ
  deriving Repr

def p : Punto := ⟨3, 4⟩
def origen : Punto := { x := 0, y := 0 }

#eval p.x + p.y
#eval { p with x := 10 }
```

`structure Punto where` abre la ficha; `deriving Repr` pide que Lean sepa escribir un punto en pantalla. Un punto se construye en orden, `⟨3, 4⟩`, o por nombre, `{ x := 0, y := 0 }`. Un campo se lee con un punto, `p.x` (la **proyección**, *projection*), y `{ p with x := 10 }` copia `p` cambiando solo `x`. Las salidas son `7` y `{ x := 10, y := 4 }`. Lean generó el **constructor** (*constructor*) `Punto.mk` y las funciones de lectura `Punto.x` y `Punto.y`. Con `#print Punto` se ve la ficha:

```
structure Punto : Type
number of parameters: 0
fields:
  Punto.x : ℤ
  Punto.y : ℤ
constructor:
  Punto.mk (x y : ℤ) : Punto
```

La gracia llega cuando un campo no es un dato sino una **prueba**. Un intervalo $[a, b]$ de racionales solo tiene sentido si $a \le b$; en lugar de recordarlo cada vez, se vuelve un campo:

```
structure Intervalo where
  inf : ℚ
  sup : ℚ
  orden : inf ≤ sup

def unitario : Intervalo := ⟨0, 1, by norm_num⟩

def Intervalo.largo (I : Intervalo) : ℚ := I.sup - I.inf

theorem largo_nonneg (I : Intervalo) : 0 ≤ I.largo := by
  unfold Intervalo.largo
  linarith [I.orden]
```

El tercer campo, `orden : inf ≤ sup`, tiene como **tipo** una proposición, así que su valor es una **demostración**. Para construir un `Intervalo` hay que entregarla: `⟨0, 1, by norm_num⟩` da `inf := 0`, `sup := 1` y la prueba de `0 ≤ 1`. Después la prueba viaja con el objeto, y `largo_nonneg` la usa sin que nadie la repita. En paralelo con el papel:

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| Sea $I = [a, b]$ con $a \le b$. Su longitud es $b - a$. | `(I : Intervalo)` y `I.largo` | `I : Intervalo`; meta `0 ≤ I.largo` |
| Hay que ver que $b - a \ge 0$. | `unfold Intervalo.largo` | meta `0 ≤ I.sup - I.inf` |
| Esto es $a \le b$, la hipótesis del intervalo. | `linarith [I.orden]` | **No quedan metas** |

`unfold` cambia un nombre por su definición, y `linarith [I.orden]` le da a la táctica del cap. 5 un hecho más: el campo `orden`. Una ficha mala no se entrega:

```
structure Intervalo where
  inf : ℚ
  sup : ℚ
  orden : inf ≤ sup

def malo : Intervalo := ⟨3, 1, by decide⟩
```

```
error: Tactic `decide` proved that the proposition
  3 ≤ 1
is false
```

No existe una demostración de $3 \le 1$, y sin ella la ficha no se recibe: el error aparece al **construir** el objeto, no tarde, dentro de una demostración.

*Diagrama: **Una estructura es una ficha con campos de datos y de pruebas.** A la izquierda `Punto`, con dos campos de datos (`x`, `y`) y su constructor `Punto.mk`. A la derecha `Intervalo`, con dos campos de datos y un campo de prueba, `orden`, dibujado con guiones porque no es un número sino una demostración. Las flechas de abajo son las proyecciones: `I.inf`, `I.sup` e `I.orden`. Para armar un intervalo hay que llenar los tres campos.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-1))

Una estructura puede **extender** otra: `structure PuntoEtiquetado extends Punto where etiqueta : String` es un punto con un campo más. Así se organizan las estructuras algebraicas de Mathlib: un `Monoid` **extiende** un `Semigroup` agregando el neutro.

## Clases de tipos: cómo sabe Lean qué suma usar

> **Imagínalo así.** El archivo de licencias de un colegio profesional. Un teorema que dice «para todo contador, …» no repite los requisitos: pide ver la licencia. Una **clase de tipos** (*type class*) es el modelo de licencia, una **instancia** (*instance*) es una licencia concedida a un tipo concreto, y el archivo es lo que Lean consulta solo.

El signo `+` es el mismo para naturales, enteros y reales, pero la cuenta es distinta en cada uno. El símbolo no lleva la cuenta: pide una instancia de la clase `Add`:

```
#print Add
#check @Add.add
set_option pp.explicit true in
#check fun (a b : ℕ) => a + b
```

```
class Add.{u} (α : Type u) : Type u
number of parameters: 1
fields:
  Add.add : α → α → α
constructor:
  Add.mk.{u} {α : Type u} (add : α → α → α) : Add α
@Add.add : {α : Type u_1} → [self : Add α] → α → α → α
fun a b => @HAdd.hAdd Nat Nat Nat (@instHAdd Nat instAddNat) a b : Nat → Nat → Nat
```

Una **clase** (*class*) es una estructura cuyos valores se buscan solos. `Add α` es una ficha con un campo, la suma. En la tercera salida, hecha con `pp.explicit` (que muestra lo que se oculta), `a + b` es `HAdd.hAdd` y la suma de naturales sale de `instAddNat`: ese es el valor de la ficha `Add ℕ`. Para los reales sería `Real.instAdd`.

Se puede definir una clase propia. Esta pide una sola cosa: un nombre para cada valor del tipo.

```
class Nombrable (α : Type) where
  nombre : α → String

instance : Nombrable Bool where
  nombre b := if b then "verdadero" else "falso"

instance : Nombrable ℕ where
  nombre n := "el número " ++ toString n

def saluda {α : Type} [Nombrable α] (a : α) : String :=
  "Hola, " ++ Nombrable.nombre a

#eval saluda true
#eval saluda (7 : ℕ)
```

`class Nombrable` define la ficha y cada `instance` la llena para un tipo. (`if b then "verdadero" else "falso"` es «si `b` es verdadero, esto; si no, aquello».) `saluda` es una función **para cualquier tipo con la licencia**: los corchetes de `[Nombrable α]` dicen «Lean, búscame esta instancia». Las salidas son `"Hola, verdadero"` y `"Hola, el número 7"`. Para un tipo sin licencia, Lean lo dice:

```
#eval saluda "x"
```

```
error(lean.synthInstanceFailed): failed to synthesize instance of type class
  Nombrable String

Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
```

La lectura: «no encontré una licencia `Nombrable` para `String`». Siempre dice lo mismo: **falta una instancia**.

Y el teorema general. Si se pide `[CommMonoid M]`, el teorema vale para todo tipo con ese sello:

```
theorem conmuta_general {M : Type*} [CommMonoid M] (a b : M) : a * b = b * a :=
  mul_comm a b

example (a b : ℕ) : a * b = b * a := conmuta_general a b
example (a b : ℝ) : a * b = b * a := conmuta_general a b
example (A B C : Matrix (Fin 2) (Fin 2) ℤ) : A * B * C = A * (B * C) := mul_assoc A B C
```

(`Type*` significa «un tipo de cualquier tamaño»: se lee como `Type`. `Fin 2` es el tipo de dos elementos, `0` y `1`, así que `Matrix (Fin 2) (Fin 2) ℤ` son las matrices de $2 \times 2$ con entradas enteras.) Sirve para naturales y reales **sin repetir la demostración**, y `mul_assoc`, que pide solo asociatividad, sirve también para matrices de $2 \times 2$. Pero las matrices no conmutan, y Lean no deja usar `mul_comm` con ellas:

```
example (A B : Matrix (Fin 2) (Fin 2) ℤ) : A * B = B * A := mul_comm A B
```

```
error(lean.synthInstanceFailed): failed to synthesize instance of type class
  CommMagma (Matrix (Fin 2) (Fin 2) ℤ)
```

(`CommMagma` es la clase mínima de `mul_comm`.) El error no dice «esto es falso»; dice «esta licencia no existe para las matrices», que es lo correcto. Para saber qué licencia encontró Lean se usa `#synth` (*synthesize*):

```
#synth Add ℕ
#synth Monoid ℤ
#synth Field ℝ
#synth Add (ℕ × ℝ)
#synth Monoid (Matrix (Fin 2) (Fin 2) ℤ)
```

```
instAddNat
Int.instMonoid
Real.instField
Prod.instAdd
Matrix.semiring.toMonoid
```

Las tres primeras están declaradas directamente. Las dos últimas se **arman**: para sumar pares, `Prod.instAdd` pide `Add ℕ` y `Add ℝ`; para que las matrices sean un monoide, Lean usa que todo anillo (`Semiring`) es un monoide y que las matrices cuadradas son un anillo si los números lo son. Esa es la **búsqueda de instancias** (*instance resolution*): partir de la licencia pedida, probar las instancias que dan esa conclusión y buscar, para cada una, las licencias que a su vez pide.

*Diagrama: **Una clase y sus instancias.** Arriba, la clase `Add α` como una ficha con el campo `add`. Abajo, tres instancias que la llenan para ℕ, ℤ y ℝ, cada una con su propia cuenta. A la izquierda, una función como `saluda` con `[Nombrable α]` en sus parámetros: Lean busca la instancia del tipo que se le pase. La flecha punteada es la búsqueda; las sólidas, el llenado de la ficha.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-2))

Este laboratorio sigue la búsqueda paso a paso, con árboles que vienen de salidas reales de Lean.

> **Laboratorio interactivo: Sigue la instancia: elige una licencia que pedir y mira, paso a paso, cómo la busca Lean y qué otras licencias pide en el camino**
>
> Elige el objetivo en el menú, por ejemplo «Add (ℕ × ℝ)» o «Monoid (matrices de 2×2 sobre ℤ)». «Siguiente paso» avanza una acción de la búsqueda (probar una instancia, abrir un subobjetivo, encontrar la respuesta o fallar) y «Todo» la corre completa. En los objetivos del semáforo puedes declarar o quitar tus instancias con las casillas y ver cómo cambia el resultado. La búsqueda mostrada es una versión simplificada de la de Lean: los árboles de los objetivos exitosos son los de `set_option trace.Meta.synthInstance true`; el del fallo muestra solo los caminos principales.
>
> Búsqueda simplificada: los objetivos que salen bien siguen el rastro real de Lean (`set_option trace.Meta.synthInstance true`); en los que fallan solo se muestran los caminos principales.
>
> Se usa en la página: https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-lab-1

*Diagrama: **La búsqueda de `Monoid (matrices de 2×2 sobre ℤ)`.** La meta, arriba. Lean prueba `Semiring.toMonoid`, que cambia el problema por «¿son un anillo (`Semiring`) las matrices?». Para eso prueba `Matrix.semiring`, que pide tres cosas: que ℤ sea un `Semiring`, que `Fin 2` sea finito (`Fintype`) y que sus elementos se puedan comparar (`DecidableEq`). Las tres tienen instancia (hojas con borde sólido) y las respuestas suben hasta formar `Matrix.semiring.toMonoid`.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-3))

Las instancias **suben de escalón**: si un tipo es `CommMonoid`, Lean ya sabe que es `Monoid`, porque lo **extiende**. Eso se ve en la jerarquía.

### Práctica (en el navegador): Preguntarle a Lean qué licencias tiene un tipo con #synth y mirar cuáles faltan

Abre [live.lean-lang.org](https://live.lean-lang.org/), que no pide registro y ya trae Mathlib. Si el archivo no empieza con `import Mathlib`, ponlo en la primera línea. Pega este archivo y mira los resultados a la derecha.

```
#synth AddCommMonoid ℕ
#synth CommMonoid ℕ
#synth AddGroup ℤ
#synth Field ℝ
#synth Monoid (Matrix (Fin 2) (Fin 2) ℤ)
#synth Group ℕ
```

1. Lee el nombre que da Lean en cada línea y busca en la [documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) el archivo donde está esa instancia.
2. La última línea da un error. Cámbiala por `#synth AddGroup ℕ` y por `#synth AddMonoid ℕ`: ¿cuál sí funciona?
3. Agrega `#synth CommRing (Matrix (Fin 2) (Fin 2) ℤ)` y compara con `#synth Ring (Matrix (Fin 2) (Fin 2) ℤ)`.

**Qué observar:** que los naturales son un monoide para la suma y para el producto pero **no** un grupo; que las matrices cuadradas son un anillo pero **no** un anillo conmutativo; y que el error siempre dice «failed to synthesize» y nombra la licencia que falta.

## La jerarquía: del monoide al cuerpo ordenado

> **Imagínalo así.** Una escalera de certificaciones: cada peldaño exige todo lo del anterior y un requisito más, y quien tiene el avanzado no demuestra de nuevo los otros. Las clases del álgebra en Mathlib son una escalera así: cada una **extiende** la de abajo.

Las propiedades del álgebra se agregan una por una. Cada nombre de la tabla es una clase que se verifica con `#check` en esta versión:

| Clase | Qué agrega a la de abajo | Ejemplo |
|---|---|---|
| `Mul` | una operación `*`, sin condiciones | ℕ con el producto |
| `Semigroup` (semigrupo) | `mul_assoc`: `a * b * c = a * (b * c)` | matrices con el producto |
| `Monoid` (monoide) | un neutro `1` con `one_mul` y `mul_one` | el semáforo |
| `CommMonoid` | `mul_comm`: `a * b = b * a` | ℕ con el producto |
| `Group` (grupo) | un inverso `a⁻¹` con `inv_mul_cancel` | las permutaciones de 3 elementos |
| `CommGroup` | `mul_comm` | los racionales no nulos con el producto |
| `Semiring` (semianillo), `Ring` (anillo), `CommRing` (anillo conmutativo) | una segunda operación, `+`, con distributividad (y opuestos en `Ring`) | ℕ, las matrices, ℤ |
| `Field` (cuerpo) | inverso de todo lo no nulo | ℚ, ℝ |

Cada clase superior **contiene** a la inferior, y Lean guarda ese paso como una función con nombre:

```
#check @Monoid.toSemigroup
#check @CommMonoid.toMonoid
#check @Group.toDivInvMonoid
#check @Field.toCommRing

example (M : Type*) [CommMonoid M] : Semigroup M := inferInstance
```

```
@Monoid.toSemigroup : {M : Type u_1} → [self : Monoid M] → Semigroup M
@CommMonoid.toMonoid : {M : Type u_1} → [self : CommMonoid M] → Monoid M
@Group.toDivInvMonoid : {G : Type u_1} → [self : Group G] → DivInvMonoid G
@Field.toCommRing : {K : Type u_1} → [self : Field K] → CommRing K
```

Cada flecha es una **proyección** hacia el escalón de abajo. Por eso el `example` se cierra con `inferInstance`: Lean encuentra el `Semigroup` de un `CommMonoid` subiendo por `CommMonoid.toMonoid` y `Monoid.toSemigroup`. La ficha de un monoide, con `#print Monoid` recortada a lo esencial:

```
class Monoid.{u_2} (M : Type u_2) : Type u_2
number of parameters: 1
parents:
  Monoid.toOne : One M
  Monoid.toMul : Mul M
  Monoid.toSemigroup : Semigroup M
  Monoid.toMulOneClass : MulOneClass M
  Monoid.toNPow : NPow M
fields:
  One.one : M
  Mul.mul : M → M → M
  Semigroup.mul_assoc : ∀ (a b c : M), a * b * c = a * (b * c)
  MulOneClass.one_mul : ∀ (a : M), 1 * a = a
  MulOneClass.mul_one : ∀ (a : M), a * 1 = a
  (…)
```

Los campos de un monoide son el neutro, la operación y las tres leyes (las potencias `a ^ n` las arma Lean solas). Un teorema pide solo la clase que **necesita**: `mul_assoc` pide `Semigroup`, y por eso sirve para todos los escalones de arriba.

```
example {M : Type*} [CommMonoid M] (a b c : M) : a * b * c = a * (b * c) :=
  mul_assoc a b c
```

Todo está en notación **multiplicativa**. Para la suma hay un espejo con los nombres cambiados (`AddSemigroup`, `AddMonoid`, `AddCommGroup`…), con `+`, `0` y `-a`, y Mathlib traduce cada teorema de un lado al otro con la anotación `to_additive`. Por eso ℤ **no** es un `Group`, pero sí un `AddGroup`:

```
#synth Group ℤ
```

```
error: failed to synthesize
  Group ℤ
```

```
#synth AddGroup ℤ
#synth AddCommGroup ℤ
```

```
Int.instAddGroup
Int.instAddCommGroup
```

(Con el producto, el 2 no tiene inverso entero; con la suma, todo entero tiene opuesto.) El laboratorio siguiente deja subir y bajar por la escalera.

> **Laboratorio interactivo: La escalera algebraica: elige las propiedades de una operación y mira qué estructura resulta y qué ejemplos la cumplen**
>
> En «Una operación» marca las propiedades (asociativa, con neutro, con inversos, conmutativa) y debajo aparece el nombre de la clase de Mathlib que las reúne, la lista de lo que sale gratis y los ejemplos que sí las cumplen, con el nombre real de la clase que Lean les encuentra. En «Dos operaciones» se hace lo mismo con la suma y el producto: opuestos, conmutatividad, inversos de lo no nulo y orden. Los ejemplos están comprobados con `#synth`. Los marcados con una cruz no cumplen todas las propiedades elegidas, y la lectura dice cuál les falta.
>
> Se usa en la página: https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-lab-2

Un caso que cambió entre versiones. Antes, la clase de «cuerpo con un orden total compatible» se llamaba `LinearOrderedField`. **En esta versión (Lean 4.37.1 con Mathlib v4.37.1) ya no existe**:

```
#check LinearOrderedField
```

```
error(lean.unknownIdentifier): Unknown identifier `LinearOrderedField`
```

Ahora el orden se pide **aparte**, como una propiedad que se apila: un cuerpo ordenado es `[Field K] [LinearOrder K] [IsStrictOrderedRing K]`. En lugar de una clase por cada mezcla posible, hay una por estructura y una por el orden, y se combinan.

```
example {K : Type*} [Field K] [LinearOrder K] [IsStrictOrderedRing K] (a : K) (h : 0 < a) :
    0 < a⁻¹ :=
  inv_pos.mpr h

example : 0 < (2 : ℝ)⁻¹ := inv_pos.mpr (by norm_num)
```

El primero vale para **cualquier** cuerpo ordenado; el segundo es el caso de ℝ, que Lean acepta porque `#synth IsStrictOrderedRing ℝ` encuentra `Real.instIsStrictOrderedRing`. La enseñanza: **los nombres de la jerarquía se reorganizan entre versiones**. Por eso el curso fija la versión (cap. 1) y se comprueba con `#check` antes de escribir un nombre.

*Diagrama: **La jerarquía de Mathlib, del monoide al cuerpo ordenado.** Cada caja es una clase de Mathlib y cada flecha dice «extiende a». A la izquierda, la columna de una sola operación: `Semigroup`, `Monoid`, `CommMonoid` y, desde `Monoid`, `Group` y `CommGroup`. A la derecha, la de dos operaciones: `Semiring`, `Ring`, `CommRing`, `Field`. Las cajas de Mathlib llevan borde de acento. El orden va aparte: las clases `LinearOrder` e `IsStrictOrderedRing` se **apilan** sobre `Field`, con borde punteado, en lugar de formar una clase nueva.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-4))

## Instancias: enseñarle a Lean un ejemplo nuevo

Declarar una instancia es llenar una ficha: la de la clase que se quiere declarar. La del monoide tiene cinco campos: la operación `mul`, el neutro `one` y las tres leyes. Los elementos son los colores de un semáforo. En el laboratorio se llena la tabla de la operación y se elige el neutro; «Compilar la ficha» dice qué campo falla.

> **Laboratorio interactivo: Llena la ficha: completa la tabla de una operación sobre tres colores, elige el neutro y compila la ficha de monoide para ver cuál propiedad falla**
>
> Toca una casilla de la tabla para cambiar su resultado (verde, amarillo, rojo), o elige una operación hecha en el menú «Cargar». Elige el neutro `one`. Con «Compilar la ficha» se revisan, en orden, los campos `mul_assoc`, `one_mul` y `mul_one`, con el mismo tipo de mensaje que da `decide` en Lean, con el primer caso que la rompe. Con la casilla «Agregar mul_comm» se revisa también la conmutatividad. Hay operaciones que compilan y otras que fallan en campos distintos; encuentra al menos una de cada tipo. Panel simulado: el Lean verdadero está en la práctica.
>
> Toca una casilla para pasar de «?» a verde, amarillo, rojo y otra vez. La fila es el primer argumento y la columna el segundo. Panel simulado: el Lean verdadero está en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-lab-3

Una de las operaciones del laboratorio es la del curso: «el peor de los dos». El semáforo es un tipo con tres valores y su operación se define por la gravedad de cada color:

```
inductive Semaforo
  | verde | amarillo | rojo
  deriving DecidableEq, Repr, Fintype

namespace Semaforo

def gravedad : Semaforo → ℕ
  | verde => 0
  | amarillo => 1
  | rojo => 2

def peor (a b : Semaforo) : Semaforo :=
  if gravedad a ≤ gravedad b then b else a

#eval peor amarillo verde
#eval peor amarillo rojo

end Semaforo
```

`namespace Semaforo … end Semaforo` abre un cajón con nombre: lo definido adentro se llama `Semaforo.gravedad` por fuera y basta `gravedad` por dentro. `inductive` es del [cap. 6](https://aaramirez.github.io/lean/06-induccion.html). `deriving DecidableEq, Repr, Fintype` pide gratis comparar colores, escribirlos y saber que son **finitos** (`Fintype`), para que `decide` pueda recorrerlos todos. Las salidas son `Semaforo.amarillo` y `Semaforo.rojo`. La tabla de la operación:

| `peor` | verde | amarillo | rojo |
|---|---|---|---|
| **verde** | verde | amarillo | rojo |
| **amarillo** | amarillo | amarillo | rojo |
| **rojo** | rojo | rojo | rojo |

La fila y la columna del verde repiten el encabezado: el verde no cambia a nadie, y es el neutro. Ahora la ficha de `Monoid`:

```
instance : Monoid Semaforo where
  mul := Semaforo.peor
  one := Semaforo.verde
  mul_assoc := by decide
  one_mul := by decide
  mul_one := by decide
```

Cada línea llena un campo. `mul := Semaforo.peor` y `one := Semaforo.verde` son los **datos**; los otros tres son las **pruebas**, que `decide` hace por fuerza bruta: como el semáforo es finito, revisa las $27$ combinaciones de `mul_assoc` y las $3$ de `one_mul` y de `mul_one`. Un escalón más arriba:

```
instance : CommMonoid Semaforo where
  mul_comm := by decide

#synth Monoid Semaforo
#synth CommMonoid Semaforo
```

```
instMonoidSemaforo
instCommMonoidSemaforo
```

Lean nombró las instancias y ya las encuentra. En un proyecto real se escribe solo la más alta, `CommMonoid`, y Lean saca el `Monoid` por la escalera.

Si un campo falla, Lean dice cuál. Con el neutro equivocado, `one := Semaforo.rojo`, la ficha no compila:

```
instance : Monoid Semaforo where
  mul := Semaforo.peor
  one := Semaforo.rojo
  mul_assoc := by decide
  one_mul := by decide
  mul_one := by decide
```

```
error: Tactic `decide` proved that the proposition
  ∀ (a : Semaforo), 1 * a = a
is false

error: Tactic `decide` proved that the proposition
  ∀ (a : Semaforo), a * 1 = a
is false
```

La asociatividad **no** se queja: con el neutro rojo la operación sigue siendo asociativa; fallan exactamente las dos propiedades del neutro.

Con la instancia declarada, todo lo que Mathlib sabe de monoides **funciona en el semáforo sin tocarlo**:

```
#eval (amarillo * rojo : Semaforo)
#eval ([amarillo, verde, rojo] : List Semaforo).prod
#eval (amarillo ^ 3 : Semaforo)

example (a b : Semaforo) : (a * b) ^ 2 = a ^ 2 * b ^ 2 := mul_pow a b 2
example (a : Semaforo) (m n : ℕ) : a ^ (m + n) = a ^ m * a ^ n := pow_add a m n
```

```
Semaforo.rojo
Semaforo.rojo
Semaforo.amarillo
```

El `*` es `peor`; el producto de una lista, `List.prod`, es «el peor de todos»; y `amarillo ^ 3` es amarillo, porque un monoide sabe elevar. `pow_add` (en cualquier `Monoid`) y `mul_pow` (en cualquier `CommMonoid`) son teoremas generales de Mathlib aplicados al semáforo **sin cambiarles una letra**: nadie los demostró para el semáforo, la licencia bastó.

Y ahora la unicidad del neutro, del inicio del capítulo, escrita una vez para **cualquier** monoide:

```
theorem neutro_unico {M : Type*} [Monoid M] (e : M) (h : ∀ a : M, e * a = a) : e = 1 :=
  calc e = e * 1 := (mul_one e).symm
    _ = 1 := h 1

example (e : Semaforo) (h : ∀ a : Semaforo, e * a = a) : e = 1 := neutro_unico e h
example (e : ℕ) (h : ∀ a : ℕ, e * a = a) : e = 1 := neutro_unico e h
example (e : Matrix (Fin 2) (Fin 2) ℤ) (h : ∀ A, e * A = A) : e = 1 := neutro_unico e h
```

| En papel | En Lean | Estado después de la línea |
|---|---|---|
| Sea $e$ con $e \cdot a = a$ para todo $a$. | `(e : M) (h : ∀ a : M, e * a = a)` | `M` es un monoide; meta `e = 1` |
| $e = e \cdot 1$, porque 1 es neutro por la derecha. | `calc e = e * 1 := (mul_one e).symm` | `mul_one e : e * 1 = e`, al revés |
| $e \cdot 1 = 1$, porque $e$ es neutro por la izquierda, con $a = 1$. | `_ = 1 := h 1` | `h 1 : e * 1 = 1` |
| Entonces $e = 1$. | (fin del `calc`) | **No quedan metas** |

La demostración usa **solo** las leyes del monoide: `mul_one` y la hipótesis. No sabe qué es `M`, y por eso se aplica al semáforo, a los naturales y a las matrices con la misma línea. Esa es la frase del capítulo: **se demuestra una vez para la estructura y sirve para todos sus ejemplos**.

*Diagrama: **La ficha del semáforo.** A la izquierda, los cinco campos de `Monoid Semaforo`: dos de datos (`mul := peor`, `one := verde`) y tres de pruebas (`mul_assoc`, `one_mul`, `mul_one`, cada una cerrada con `decide`). A la derecha, la tabla de `peor` de $3 \times 3$ con la fila y la columna del verde resaltadas: son las que repiten el encabezado, y por eso el verde es el neutro. Un recuadro punteado recuerda que con `one := rojo` fallan `one_mul` y `mul_one`.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-5))

*Diagrama: **La unicidad del neutro, en papel y en Lean.** Dos columnas con los mismos tres pasos. A la izquierda, la demostración en papel: «$e = e \cdot 1$», «$e \cdot 1 = 1$», «luego $e = 1$». A la derecha, el `calc` de Lean con `mul_one e` y `h 1`. Abajo, tres flechas que salen del mismo teorema `neutro_unico` hacia el semáforo, los naturales y las matrices: la misma línea, tres ejemplos.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-6))

### Práctica (en el navegador): Definir un monoide de tres elementos, demostrar que su neutro es único y usar un teorema general de Mathlib

Abre [live.lean-lang.org](https://live.lean-lang.org/) con `import Mathlib` en la primera línea. Pega este archivo: es el semáforo al revés, tres niveles con la operación «el mayor de los dos». Hay que decir cuál es el neutro y llenar los campos de la ficha.

```
inductive Nivel
  | bajo | medio | alto
  deriving DecidableEq, Repr, Fintype

namespace Nivel

def rango : Nivel → ℕ
  | bajo => 0
  | medio => 1
  | alto => 2

def mayor (a b : Nivel) : Nivel :=
  if rango a ≤ rango b then b else a

instance : CommMonoid Nivel where
  mul := mayor
  one := sorry
  mul_assoc := sorry
  one_mul := sorry
  mul_one := sorry
  mul_comm := sorry

end Nivel

theorem neutro_unico {M : Type*} [Monoid M] (e : M) (h : ∀ a : M, e * a = a) : e = 1 :=
  calc e = e * 1 := (mul_one e).symm
    _ = 1 := h 1

example (e : Nivel) (h : ∀ a : Nivel, e * a = a) : e = 1 := sorry
example (a b : Nivel) (n : ℕ) : (a * b) ^ n = a ^ n * b ^ n := sorry
```

1. Reemplaza el primer `sorry` por el neutro de «el mayor de los dos». ¿Cuál nivel no cambia a ninguno al combinarse?
2. Reemplaza los demás `sorry` de la instancia por `by decide`. Si Lean se queja, lee qué campo falla (prueba con el neutro equivocado para verlo).
3. Cierra los dos `example` finales con `neutro_unico` y con `mul_pow`.
4. Agrega `#synth Monoid Nivel` y `#eval (Nivel.alto * Nivel.bajo : Nivel)`.

**Qué observar:** que el teorema general, el de Mathlib y el que escribiste, se aplica sin cambios a tu ejemplo; que bastó declarar la instancia para que `mul_pow` funcione; y que un neutro equivocado hace fallar `one_mul` y `mul_one`, no `mul_assoc`.

**Solución**

```
inductive Nivel
  | bajo | medio | alto
  deriving DecidableEq, Repr, Fintype

namespace Nivel

def rango : Nivel → ℕ
  | bajo => 0
  | medio => 1
  | alto => 2

def mayor (a b : Nivel) : Nivel :=
  if rango a ≤ rango b then b else a

instance : CommMonoid Nivel where
  mul := mayor
  one := bajo
  mul_assoc := by decide
  one_mul := by decide
  mul_one := by decide
  mul_comm := by decide

end Nivel

theorem neutro_unico {M : Type*} [Monoid M] (e : M) (h : ∀ a : M, e * a = a) : e = 1 :=
  calc e = e * 1 := (mul_one e).symm
    _ = 1 := h 1

example (e : Nivel) (h : ∀ a : Nivel, e * a = a) : e = 1 := neutro_unico e h
example (a b : Nivel) (n : ℕ) : (a * b) ^ n = a ^ n * b ^ n := mul_pow a b n

#synth Monoid Nivel
#eval (Nivel.alto * Nivel.bajo : Nivel)
```

El neutro es `bajo`: combinar con el nivel más bajo no cambia el resultado.

## Subtipos, coerciones y las flechas ↑

> **Imagínalo así.** Un carnet. La persona sigue siendo la misma, pero «socio con carnet vigente» es la persona **más** el carnet que prueba que cumple. Y un adaptador de enchufe: no cambia la corriente, solo deja conectar un aparato de un tipo donde se espera otro. El **subtipo** es el carnet; la **coerción**, el adaptador.

Un **subtipo** (*subtype*) es un tipo hecho de los elementos de otro que cumplen una condición, y cada elemento trae la prueba. Los naturales positivos, `{x : ℕ // x > 0}`, son un subtipo de ℕ. Un valor es un par: el número y la prueba.

```
def tres : {x : ℕ // x > 0} := ⟨3, by norm_num⟩

#eval tres.val
#check tres.property

def suma_pos (a b : {x : ℕ // x > 0}) : {x : ℕ // x > 0} :=
  ⟨a.val + b.val, by have := a.property; omega⟩

#eval (suma_pos tres tres).val
```

```
3
tres.property : ↑tres > 0
6
```

`tres.val` es el número y `tres.property` la prueba de que es positivo. `suma_pos` construye el par con `a.val + b.val` y una prueba hecha con las de `a` y `b`. (`{x // p x}` es una estructura, `Subtype`, con dos campos, `val` y `property`: otra ficha.) Y un `0` no entra:

```
def cero : {x : ℕ // x > 0} := ⟨0, by decide⟩
```

```
error: Tactic `decide` proved that the proposition
  0 > 0
is false
```

En la salida de `#check tres.property` aparece una **flecha**: `↑tres > 0`. Es un `Subtype.val` escondido: la propiedad habla del número que está dentro de `tres`. Esa flecha es la **coerción** (*coercion*): una conversión que Lean inserta cuando se espera un tipo y se da otro. Hay tres fuentes de flechas: la del subtipo, que saca el número; la de los números, que suben de ℕ a ℤ y de ℤ a ℝ; y una tercera, la de los homomorfismos, que aparece al final del capítulo.

La pregunta práctica es **dónde** pone Lean las flechas. En este laboratorio hay que marcar dónde aparecerá cada `↑` antes de ver la respuesta real.

> **Laboratorio interactivo: ¿De dónde vino esa flecha? Marca dónde aparece cada ↑ en la expresión y compara con lo que escribe Lean**
>
> Elige un caso en el menú. Arriba están las variables con sus tipos (`n : ℕ`, `z : ℤ`, `x : ℝ`, `a` en el subtipo de los naturales positivos). Debajo, la expresión con un botón antes de cada lugar donde podría ir una flecha: tócalo para poner una `↑`, otra vez para poner dos (`↑↑`, una coerción encima de otra) y otra para quitarlas. «Comprobar» muestra lo que escribe Lean con `#check` y marca cada lugar: acierto, flecha de más o flecha que faltaba, con el tipo de cada flecha. «Siguiente caso» pasa al siguiente. En algunos casos Lean no inserta ninguna; en otros, dos juntas. Los casos están verificados con Lean.
>
> Cada botón punteado es un lugar donde podría ir una flecha: toca para poner `↑`, otra vez para `↑↑`, otra para quitarlas. Un número escrito como `5` o `1` no es una variable. Las salidas son las de `#check` en Lean 4.37.1.
>
> Se usa en la página: https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-lab-4

Con lo del laboratorio, la regla es corta. Con `x : ℝ` y `n : ℕ`, escribir `x + n` basta: Lean completa `x + ↑n`, porque no se puede sumar un real con un natural sin convertir antes el natural. En general, cuando `+`, `-` o `*` mezclan tipos, Lean mira todos los términos, elige el **tipo más grande** entre ellos y el esperado (ℕ < ℤ < ℝ) y pone la flecha **en cada hoja** que no está en ese tipo, no en el resultado. Por eso `(n + 1 : ℝ)` es `↑n + 1` y no `↑(n + 1)`: la flecha va sobre `n`, y el `1` ya es un real. Para ponerla sobre toda la suma hay que fijar antes el tipo de adentro, `((n + 1 : ℕ) : ℝ)`. Y la diferencia importa:

```
#eval ((2 : ℕ) - 3 : ℤ)
#eval ((2 - 3 : ℕ) : ℤ)
```

```
-1
0
```

En el primero las flechas van en las hojas, `↑2 - 3` se calcula en ℤ y da $-1$. En el segundo la resta se hace en ℕ (donde `2 - 3 = 0`, cap. 5) y después se pasa a ℤ. Dos expresiones que en papel se escribirían igual, con coerciones en lugares distintos, dan números distintos.

La coerción de los naturales es `Nat.cast`, y tiene propiedades que se usan. `push_cast` **empuja** las flechas hacia las hojas, y `norm_cast` las **saca** y calcula sin ellas:

```
example (a b : ℕ) : ((a + b : ℕ) : ℝ) = a + b := by
  push_cast
  rfl

example (a b : ℕ) : ((a * b : ℕ) : ℝ) = a * b := by
  norm_cast

example (a b : ℕ) (h : (a : ℤ) = b) : a = b := by
  exact_mod_cast h
```

En el primero, `push_cast` convierte `↑(a + b)` en `↑a + ↑b` y las dos mitades quedan iguales. El panel, antes y después:

```
a b : ℕ
⊢ ↑(a + b) = ↑a + ↑b

a b : ℕ
⊢ ↑a + ↑b = ↑a + ↑b
```

`norm_cast` hace el camino inverso y cierra el segundo; el tercero es la otra aplicación frecuente: tener una igualdad en ℤ y necesitarla en ℕ. Cada regla es un teorema de Mathlib con nombre: `Nat.cast_add : ↑(m + n) = ↑m + ↑n`, `Nat.cast_mul` e `Int.cast_natCast`, que dice que subir de ℕ a ℝ pasando por ℤ da lo mismo que subir directo. Lo que **no** se puede es bajar: de ℝ a ℕ no hay flecha.

```
example (x : ℝ) : ℕ := x
```

```
error: Type mismatch
  x
has type
  ℝ
but is expected to have type
  ℕ
```

(Pasar de ℝ a ℕ pierde información, como el redondeo: no es una coerción sino una función con nombre.)

*Diagrama: **Las flechas ↑.** Arriba, la cadena de números: ℕ sube a ℤ y a ℝ con `Nat.cast`, ℤ sube a ℝ con `Int.cast`; el camino ℕ → ℤ → ℝ y el directo ℕ → ℝ coinciden (`Int.cast_natCast`). Las flechas solo suben: de ℝ a ℕ no hay ninguna. En el medio, la flecha del subtipo: `Subtype.val` lleva `{x // x > 0}` a ℕ. Abajo, el panel de Lean antes y después de `push_cast` sobre `↑(a + b) = ↑a + ↑b`: la flecha se empuja hacia las hojas.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-7))

## Homomorfismos como estructuras

En papel, un **homomorfismo** (*homomorphism*) entre dos monoides es una función $f$ que respeta la operación y el neutro: $f(a \cdot b) = f(a) \cdot f(b)$ y $f(1) = 1$. El concepto, con ejemplos, es de [Álgebra: homomorfismos](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html). En Lean un homomorfismo no es una propiedad que una función **tiene**, sino una estructura que reúne la función **y** sus pruebas, como `Intervalo` reúne los números y su orden: se llama `MonoidHom` y se escribe `M →* N`.

```
structure MonoidHom.{u_10, u_11} (M : Type u_10) (N : Type u_11) [MulOne M] [MulOne N] : Type (max u_10 u_11)
number of parameters: 4
parents:
  MonoidHom.toOneHom : OneHom M N
  MonoidHom.toMulHom : M →ₙ* N
fields:
  OneHom.toFun : M → N
  OneHom.map_one' : (↑self).toFun 1 = 1
  MulHom.map_mul' : ∀ (x y : M), (↑self).toFun (x * y) = (↑self).toFun x * (↑self).toFun y
```

Es la salida de `#print MonoidHom`, recortada. Tres campos: `toFun`, la función; `map_one'`, que lleva el neutro al neutro; y `map_mul'`, que respeta la operación. (El apóstrofo es una convención de Mathlib para los campos de la ficha; los teoremas para usar son `map_one` y `map_mul`.) Para estrenarla hace falta un segundo monoide: una lucecita de alarma, apagada o encendida, donde combinar dos lucecitas es «encender si alguna está encendida».

```
inductive Alerta
  | apagada | encendida
  deriving DecidableEq, Repr, Fintype

instance : CommMonoid Alerta where
  mul a b := match a, b with
    | .apagada, b => b
    | .encendida, _ => .encendida
  one := .apagada
  mul_assoc := by decide
  one_mul := by decide
  mul_one := by decide
  mul_comm := by decide

open Semaforo Alerta

def hayAlerta : Semaforo →* Alerta where
  toFun s := if s = verde then apagada else encendida
  map_one' := by decide
  map_mul' := by decide

#eval hayAlerta rojo
#eval hayAlerta verde
```

`match a, b with` es «según los valores de `a` y `b`»: cada línea `| caso => resultado` da el resultado de un caso (aquí, `a * b` es `b` si `a` está apagada y encendida en otro caso). `hayAlerta` manda el verde a «apagada» y cualquier otro color a «encendida». Los tres campos se llenan como antes: `map_one'` y `map_mul'` se cierran con `decide`. Las salidas son `Alerta.encendida` y `Alerta.apagada`. El tipo `Semaforo →* Alerta` **no** es una función, pero Lean la trata como si lo fuera: al escribir `hayAlerta rojo` inserta una coerción más (`⇑hayAlerta`) que convierte la ficha en la función que lleva dentro. Es la tercera fuente de flechas.

No todas las funciones son homomorfismos, y Lean rechaza las que no lo son. «Hay amarillo» (encendida solo si el color es amarillo) parece razonable, pero no respeta la operación: `amarillo * rojo` es `rojo`, cuya alarma está apagada, mientras que las de `amarillo` y `rojo` combinadas dan encendida.

```
def soloAmarillo : Semaforo →* Alerta where
  toFun s := if s = amarillo then encendida else apagada
  map_one' := by decide
  map_mul' := by decide
```

```
error: Tactic `decide` proved that the proposition
  ∀ (x y : Semaforo),
    (if x * y = amarillo then encendida else apagada) =
      (if x = amarillo then encendida else apagada) * if y = amarillo then encendida else apagada
is false
```

Lean dice que `∀ x y, f (x * y) = f x * f y` es **falsa**, y por eso no hay manera de entregar esa ficha.

Lo que se gana con tener el homomorfismo como objeto es que **todos** los teoremas generales valen sin demostrarse otra vez: `map_mul`, `map_one`, `map_pow`, `map_list_prod`.

```
example (a b : Semaforo) : hayAlerta (a * b) = hayAlerta a * hayAlerta b :=
  map_mul hayAlerta a b

example (a : Semaforo) (n : ℕ) : hayAlerta (a ^ n) = hayAlerta a ^ n :=
  map_pow hayAlerta a n

example (l : List Semaforo) : hayAlerta l.prod = (l.map hayAlerta).prod :=
  map_list_prod hayAlerta l
```

La tercera dice algo con sentido: la alarma del peor tramo de una ruta es la combinación de las alarmas de cada tramo. No hubo que demostrarla.

La misma idea con la suma lleva el nombre `→+` (`AddMonoidHom`); con anillos, `→+*` (`RingHom`); y una función biyectiva que conserva la operación, `≃*` (`MulEquiv`). Un ejemplo propio:

```
def doble : ℤ →+ ℤ where
  toFun x := 2 * x
  map_zero' := by simp
  map_add' := by intro a b; ring

example (a b : ℤ) : doble (a - b) = doble a - doble b := map_sub doble a b
```

Solo se demostró que `doble` respeta la suma y el cero: **la resta salió gratis**, por `map_sub`, que vale para todo homomorfismo entre grupos aditivos.

*Diagrama: **Un homomorfismo hace conmutar el cuadrado.** Arriba a la izquierda, un par de colores `(a, b)`; a la derecha, su producto `a * b` en el semáforo. Abajo, los pares de lucecitas `(hayAlerta a, hayAlerta b)` y su producto en `Alerta`. Las flechas verticales aplican `hayAlerta`. Con el par `(amarillo, rojo)`: por arriba, `amarillo * rojo = rojo` y la alarma de `rojo` está encendida; por abajo, `encendida * encendida = encendida`. Los dos caminos llegan al mismo lugar, y eso es lo que dice `map_mul`.* ([ver el diagrama](https://aaramirez.github.io/lean/08-estructuras-y-clases.html#08-diagrama-8))

El homomorfismo cierra el círculo: la **estructura** reúne datos y pruebas; la **clase** la convierte en un sello que Lean busca solo; la **jerarquía** ordena los sellos; la **instancia** da un ejemplo nuevo; y el **homomorfismo** compara dos ejemplos como un objeto más.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Define una estructura `Rect` con los campos `ancho` y `alto` (naturales) y las pruebas `0 < ancho` y `0 < alto`; define su `area` y demuestra que el área es positiva.

**Pista.** Los campos de prueba son `ancho_pos : 0 < ancho` y `alto_pos : 0 < alto`. Para el producto de dos positivos existe `Nat.mul_pos`.

**Solución**

```
structure Rect where
  ancho : ℕ
  alto : ℕ
  ancho_pos : 0 < ancho
  alto_pos : 0 < alto

def Rect.area (r : Rect) : ℕ := r.ancho * r.alto

theorem area_pos (r : Rect) : 0 < r.area :=
  Nat.mul_pos r.ancho_pos r.alto_pos
```

**Ejercicio 8.2** ★★☆. En el semáforo, demuestra que el rojo **absorbe**: `rojo * a = rojo` para todo `a`. ¿Es el rojo un neutro?

**Pista.** El semáforo es finito: reintroduce la variable con `revert a` y deja que `decide` pruebe los tres casos.

**Solución**

```
theorem rojo_absorbe (a : Semaforo) : Semaforo.rojo * a = Semaforo.rojo := by
  revert a
  decide
```

No es un neutro: `rojo * amarillo = rojo`, no `amarillo`. Un elemento que absorbe todo no puede dejar quieto a nadie.

**Ejercicio 8.3** ★★☆. Define la multiplicación de los naturales positivos `{n : ℕ // 0 < n}` (con la prueba de que el resultado es positivo) y demuestra que el valor del producto es el producto de los valores.

**Pista.** El par es `⟨a.val * b.val, _⟩`. La prueba pedida es `Nat.mul_pos a.property b.property`. La igualdad final se cierra con `rfl`.

**Solución**

```
def mulPos (a b : {n : ℕ // 0 < n}) : {n : ℕ // 0 < n} :=
  ⟨a.val * b.val, Nat.mul_pos a.property b.property⟩

example (a b : {n : ℕ // 0 < n}) : (mulPos a b).val = a.val * b.val := rfl
```

**Ejercicio 8.4** ★★☆. Demuestra con `push_cast` que `((a + b : ℕ) : ℤ) - b = a` para naturales `a` y `b`.

**Pista.** Después de `push_cast` queda `↑a + ↑b - ↑b = ↑a`; es aritmética de anillo.

**Solución**

```
example (a b : ℕ) : ((a + b : ℕ) : ℤ) - b = a := by
  push_cast
  ring
```

**Ejercicio 8.5** ★★★. Demuestra que el producto `x ↦ x ^ 2` es un homomorfismo `ℕ →* ℕ` y úsalo con `map_mul` para ver que `(a * b) ^ 2 = a ^ 2 * b ^ 2`.

**Pista.** Los campos son `toFun`, `map_one'` y `map_mul'`. Para `map_one'` basta `simp`; para `map_mul'`, `intro a b` y `ring`. Después, `map_mul cuadrado a b`.

**Solución**

```
def cuadrado : ℕ →* ℕ where
  toFun x := x ^ 2
  map_one' := by simp
  map_mul' := by intro a b; ring

example (a b : ℕ) : cuadrado (a * b) = cuadrado a * cuadrado b := map_mul cuadrado a b
example : cuadrado 6 = 36 := rfl
```

**Ejercicio 8.6** ★★★. En cualquier monoide, si `a * b = 1` y `c * a = 1`, entonces `b = c` (el inverso, si existe, es único). Escribe la demostración en papel y en Lean con `calc`.

**Pista.** En papel: $b = 1 \cdot b = (c \cdot a) \cdot b = c \cdot (a \cdot b) = c \cdot 1 = c$. Cada igualdad usa `one_mul`, una hipótesis, `mul_assoc`, otra hipótesis y `mul_one`.

**Solución**

```
theorem inverso_unico {M : Type*} [Monoid M] {a b c : M} (hb : a * b = 1) (hc : c * a = 1) :
    b = c :=
  calc b = 1 * b := (one_mul b).symm
    _ = (c * a) * b := by rw [hc]
    _ = c * (a * b) := mul_assoc c a b
    _ = c * 1 := by rw [hb]
    _ = c := mul_one c
```

## Con la IA

### Prompt para la IA: Revísame una ficha de instancia

```
Voy a pegar una instancia de `Monoid` para un tipo finito de mi invención. Dime, campo por campo, qué hay que demostrar, cuál falla si cambio el neutro y un contraejemplo concreto para cada falla, sin darme la instancia correcta.
```

### Prompt para la IA: Traduce un nombre viejo

```
Voy a pegar un teorema escrito para una versión antigua de Mathlib (por ejemplo, con `LinearOrderedField`). Dime qué clases se piden hoy y recuérdame comprobar cada nombre con `#check` en mi versión antes de fiarme de ti.
```

## La idea clave

Una **estructura** reúne datos y pruebas en una ficha; una **clase** hace de esa ficha un sello que un tipo puede tener, y Lean lo busca solo; la jerarquía de Mathlib apila los sellos; declarar una **instancia** es llenar la ficha para un ejemplo nuevo; y un homomorfismo es otra estructura, la que compara dos ejemplos. **Se demuestra una vez para la estructura y sirve para todos sus ejemplos.**

## Pruébate

### Pruébate

- **¿Qué es un campo de una estructura que tiene como tipo una proposición?**
  Respuesta: Una prueba: para construir el objeto hay que entregarla (como `orden : inf ≤ sup` en `Intervalo`).
- **¿Qué significan los corchetes de `[CommMonoid M]` en un teorema?**
  Respuesta: Que Lean debe encontrar solo una instancia de `CommMonoid` para `M`: el teorema vale para cualquier tipo que tenga ese sello.
- **¿Qué dice el error «failed to synthesize … CommMagma (Matrix …)»?**
  Respuesta: Que no hay una instancia que dé `mul_comm` para las matrices: no conmutan, y Lean no deja usar el teorema.
- **¿Por qué ℤ es un `AddGroup` pero no un `Group`?**
  Respuesta: Con la suma, todo entero tiene opuesto; con el producto, el 2 no tiene inverso entero.
- **En un monoide, ¿por qué falla la ficha si el neutro es el rojo del semáforo?**
  Respuesta: Fallan `one_mul` y `mul_one`; `mul_assoc` no, porque la operación sigue siendo asociativa.
- **¿Dónde pone Lean las flechas ↑ en `(n + 1 : ℝ)` con `n : ℕ`?**
  Respuesta: En las hojas: `↑n + 1`, no `↑(n + 1)`.
- **¿Qué reúne un `MonoidHom`?**
  Respuesta: La función `toFun` y las pruebas `map_one'` y `map_mul'`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «problema del diamante» entre instancias y por qué Mathlib pide que los dos caminos den el mismo resultado?
   Pista: busca «diamond problem type class instances Lean Mathlib».
2. ¿Por qué `x + n` con `x : ℝ` y `n : ℕ` funciona si no hay una instancia `HAdd ℝ ℕ ℝ`?
   Pista: busca «binop% elaborator» y coerciones en Lean 4.
3. ¿Qué son `Multiplicative` y `Additive`, y cómo permiten ver un grupo escrito con `+` como si lo estuviera con `*`?
   Pista: busca «Multiplicative Additive type synonym Mathlib».

## Para saber más

### Para saber más

- [Theorem Proving in Lean 4: estructuras y registros](https://lean-lang.org/theorem_proving_in_lean4/structures_and_records.html) · estructuras, campos y extends, en inglés
- [Theorem Proving in Lean 4: clases de tipos](https://lean-lang.org/theorem_proving_in_lean4/type_classes.html) · clases, instancias y la búsqueda de instancias, en inglés
- [Mathematics in Lean: estructuras](https://leanprover-community.github.io/mathematics_in_lean/C07_Structures.html) · las estructuras algebraicas de Mathlib paso a paso, en inglés
- [Mathematics in Lean: jerarquías](https://leanprover-community.github.io/mathematics_in_lean/C08_Hierarchies.html) · cómo se construye una jerarquía de clases, en inglés
- [Documentación de Mathlib: Monoid](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Algebra/Group/Defs.html) · el archivo donde se definen semigrupos, monoides y grupos, en inglés
- [Álgebra: grupos](https://aaramirez.github.io/mate-algebra/01-grupos.html) · lo que estas fichas dicen en papel, en español
- [Álgebra: homomorfismos](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) · funciones que respetan la operación, en español
- [Álgebra: anillos e ideales](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html) · la segunda operación y la distributividad, en español
- [Editor en línea de Lean](https://live.lean-lang.org/) · para repetir las pruebas de este capítulo sin instalar nada, en inglés

---

# Buscar en Mathlib y trabajar con una IA

*Casi nada de lo que demuestras en Lean hay que demostrarlo desde cero: Mathlib, la biblioteca de matemática de la comunidad, ya trae miles de teoremas. Este capítulo enseña a crear un proyecto con Mathlib y fijar su versión, a leer y adivinar los nombres de los teoremas, a buscarlos desde el editor (exact?, apply?, rw?) y fuera de él (la documentación, Loogle, los buscadores por significado), a leer un enunciado general sin asustarse y a revisar lo que propone una IA: que el enunciado sea el correcto, que no haya sorry y que no haya axiomas nuevos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/09-buscar-en-mathlib.html.

El material de Matemática está en proceso de curado: puede tener errores.

El día 50 de *365 demostraciones*, en papel: **hay infinitos números primos**; más exacto, para todo $n$ existe un primo $p \ge n$.

1. Dado $n$, miramos $N = n! + 1$. Como $n! \ge 1$, $N \ne 1$, así que $N$ tiene algún divisor primo $p$.
2. Supongamos que $p < n$. Entonces $p$ es uno de los factores de $n!$, y $p \mid n!$.
3. Pero también $p \mid n! + 1$. Si $p$ divide a los dos, divide a su diferencia: $p \mid 1$.
4. Un primo no divide a 1: contradicción. Luego $p \ge n$. $\blacksquare$

Euclides ya la conocía. En Lean hay una manera más corta, y es la razón de este capítulo: **ese teorema ya está en Mathlib**, con un nombre, y escribirlo se reduce a encontrar el nombre. El oficio de quien usa Lean no es solo demostrar: también es **buscar**, y revisar con método lo que se encuentra, sea de la biblioteca o de una IA (inteligencia artificial, *artificial intelligence*).

> **Imagínalo así.** Una biblioteca enorme con un catálogo. Nadie la lee de principio a fin: se consulta el catálogo por título, por tema o por una frase que se recuerda, y se confía en el libro porque la biblioteca revisó que está completo. Mathlib es esa biblioteca; los **nombres** de los teoremas son la signatura, y las herramientas de búsqueda, los catálogos.

**Observación 9.1** (La galería). **El día 50** del [tomo 1](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html) entra aquí como `dia050_infinitos_primos` y volverá en el [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html) como el proyecto modelo. Los días 39 (Cantor, [cap. 7](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html)), 40 (Gauss) y 42 (Bernoulli) reaparecen en su versión de Mathlib, y los días 9, 10, 12, 14 y 15 (del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)), con los teoremas más generales que los reemplazan.

## Crear un proyecto con Mathlib: lake, la versión fija y los archivos precompilados

**Mathlib** es la biblioteca (*library*: un conjunto de definiciones y teoremas ya escritos y verificados que otros archivos pueden usar) de matemática de la comunidad de Lean. Es un proyecto comunitario, que se escribe y revisa en [GitHub](https://github.com/leanprover-community/mathlib4). El editor en línea que usaste hasta aquí ya la trae cargada. Para trabajar en tu computadora hace falta un **proyecto** (*project*): una carpeta que dice qué versión de Lean y de qué bibliotecas usa.

El administrador de proyectos es `lake` (cap. 1). Los comandos, que son los de la [página oficial de proyectos](https://leanprover-community.github.io/install/project.html), son estos:

```
lake +v4.37.1 new curso_lean math
cd curso_lean
lake exe cache get
lake build
```

Línea por línea:

- `lake +v4.37.1 new curso_lean math` crea la carpeta `curso_lean` con la plantilla `math`, que agrega Mathlib a las **dependencias** (*dependencies*: las bibliotecas de las que el proyecto depende). En Lake 5, el de Lean 4.37.1, el mismo comando ya las descarga a la subcarpeta `.lake` y escribe `lake-manifest.json`: un `lake update` aparte solo haría falta si ese archivo no aparece. El `+v4.37.1` le dice a `elan` que use esa versión de Lean para este comando; sin él se usa la de tu instalación, que puede ser más nueva que la del curso. La página oficial dice que ese `+v…` no cambia la versión de Lean del proyecto, pero en 4.37.1 `lake new` sí la escribió en `lean-toolchain`: compruébalo con `cat` (paso 3 de la práctica). Este curso se verificó con Lean y Mathlib **4.37.1**.
- `cd curso_lean` entra en la carpeta.
- `lake exe cache get` baja de Internet los **archivos precompilados** (*cache*) de Mathlib. Sin esto, compilar Mathlib desde sus fuentes toma horas; con la caché, minutos (a cambio de unos gigas de descarga).
- `lake build` compila el proyecto con lo que ya está precompilado.

*Diagrama: **De la nada a un proyecto con Mathlib.** Tres pasos en fila, con lo que cada uno deja. `lake new … math` deja la carpeta con `lakefile.toml` y `lean-toolchain`, baja Mathlib a `.lake` y escribe el manifiesto; `lake exe cache get` baja los archivos precompilados (caja con borde azul, porque es lo que ahorra horas); `lake build` compila el proyecto. Debajo, una escala de tiempo muestra que sin la caché el paso de compilar Mathlib toma horas y con ella, minutos.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-1))

En la carpeta nueva quedan, entre otros, estos archivos:

```
curso_lean/
├── lakefile.toml        descripción del proyecto
├── lean-toolchain       versión de Lean
├── lake-manifest.json   versiones exactas (lo escribe lake)
├── CursoLean.lean       archivo raíz
├── CursoLean/Basic.lean archivo de ejemplo
└── .lake/               Mathlib y compañía (descargado)
```

### La versión fija

El archivo `lakefile.toml` es el que importa. Con Lean 4.37.1, esto es lo que escribe la plantilla `math` (así lo da el código de `lake` de esa versión):

```
name = "curso_lean"
version = "0.1.0"
keywords = ["math"]
defaultTargets = ["CursoLean"]

[leanOptions]
pp.unicode.fun = true # pretty-prints `fun a ↦ b`
relaxedAutoImplicit = false
weak.linter.mathlibStandardSet = true
maxSynthPendingDepth = 3

[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.37.1"

[[lean_lib]]
name = "CursoLean"
```

La línea clave es `rev = "v4.37.1"` (*revision*: la versión de Mathlib que se usa; es una etiqueta, *tag*, de su repositorio, *repository*: la carpeta con todo el código y el historial de cambios). Un proyecto mínimo, como el que se usó para comprobar el código de este curso, solo necesita las líneas `name`, `[[require]]` y `[[lean_lib]]`. Su `lean-toolchain` tiene una sola línea, la versión de Lean que Mathlib de esa etiqueta pide:

```
leanprover/lean4:v4.37.1
```

Las etiquetas de Mathlib llevan el número de la versión de Lean con que se compilan, y por eso las dos líneas coinciden. Al crear el proyecto (y cada vez que corres `lake update`), `lake` escribe en `lake-manifest.json` la revisión exacta de cada dependencia, y eso garantiza que dos personas compilen **lo mismo**. Una parte de ese archivo en el proyecto del curso:

```
"rev": "58f6e1abecd1dd1ec62c854c5c1d0aa266502bcf",
"name": "mathlib",
"inputRev": "v4.37.1",
```

(`inputRev` es lo que pediste en el `lakefile.toml`; `rev` es el código exacto al que esa etiqueta apuntó.)

*Diagrama: **Tres archivos que fijan la versión.** `lean-toolchain` dice qué Lean usar (`elan` lo lee y descarga esa versión); `lakefile.toml` dice qué Mathlib usar con `rev = "v4.37.1"`; `lake-manifest.json` guarda la revisión exacta de Mathlib y de cada biblioteca de la que depende. Una flecha de `lakefile.toml` a `lake-manifest.json` está rotulada `lake update`. A la derecha, la advertencia: si cambias `rev` sin cambiar `lean-toolchain` (o al revés), las versiones no coinciden.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-2))

¿Por qué tanto cuidado? Porque Mathlib **cambia todos los días**, y sus nombres también. Con 4.37.1, el archivo `Mathlib.Data.Real.Basic` ya avisa que está en desuso:

```
warning: 'Mathlib.Data.Real.Basic' has been deprecated: please replace this import by

import Mathlib.Basic.Real.Basic
```

y `Nat.infinite_setOf_prime` pasó a llamarse `Nat.infinite_setOfPred_prime` (el aviso de *deprecated*, «obsoleto», dice cuál usar). Un proyecto con la versión fija compila igual hoy y dentro de un año; si cambias de versión, lo haces tú, a propósito. Cómo se actualiza lo explica el [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html).

Cada archivo `.lean` empieza con una línea `import` que dice qué parte de Mathlib carga. `import Mathlib` carga **todo** (el editor en línea ya lo hace; en el equipo del curso tardó unos siete minutos). Para pruebas rápidas se importan módulos sueltos, como `import Mathlib.Tactic`. En el curso el código va **sin** `import`; en tus archivos, la primera línea será `import Mathlib`.

### Práctica (en la terminal): Crear el proyecto `curso_lean`, bajar la caché y comprobar que Mathlib responde

1. Instala Lean como en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html) si todavía no lo has hecho. Comprueba la versión.

```
lean --version
```

2. Crea el proyecto con Mathlib en la versión del curso. Es una descarga grande (unos gigas): hazlo con buena conexión.

```
lake +v4.37.1 new curso_lean math
cd curso_lean
lake exe cache get
lake build
```

3. Mira las dos líneas que fijan la versión y compáralas.

```
# Windows
type lean-toolchain
findstr rev lakefile.toml

# macOS y Linux
cat lean-toolchain
grep rev lakefile.toml
```

4. Reemplaza el contenido de `CursoLean/Basic.lean` por este archivo, ábrelo en VS Code (cap. 1) y pon el cursor en la línea `#check`. Con el cursor en una línea, el panel de la derecha muestra lo que Lean responde.

```
import Mathlib

#check Nat.Prime
```

**Qué observar:** el panel dice `Nat.Prime (p : ℕ) : Prop`, que es el tipo de la definición de «primo» de Mathlib; y las dos líneas que fijan la versión (`lean-toolchain` y `rev` en `lakefile.toml`) llevan el mismo número, `4.37.1`.

## Cómo se nombran los teoremas: leer y adivinar un nombre

Recordar miles de nombres parece imposible, pero **no son arbitrarios**: siguen una receta, y con ella se **leen** (el nombre dice qué enunciado es) y se **adivinan** (del enunciado sale el nombre). La receta completa está en la [guía de nombres de Mathlib](https://mathlib.org/contribute/naming.html); estas son las reglas que más se usan.

**1. Se escribe con guiones bajos y minúsculas** (*snake_case*) el nombre de un teorema: `mul_comm`. Los tipos y las estructuras se escriben con mayúsculas al inicio de cada palabra (`Nat.Prime`, `CommMagma`).

**2. El nombre dice la conclusión.** `mul_comm` dice «multiplicar es conmutativo»; `mul_pos`, «un producto es positivo». Las operaciones salen del símbolo (`add` para +, `mul` para ·, `sub` para −, `pow` para ^, `dvd` para ∣, `le` para ≤, `lt` para <) y siguen el orden en que se escribe la expresión: `neg_mul_neg` es `-a * -b`.

**3. Las hipótesis se separan con `_of_`.** Si el nombre solo con la conclusión no basta, se agregan las hipótesis, en el orden en que aparecen. Un teorema `A → B → C` se llama `C_of_A_of_B`. Por eso `lt_of_le_of_lt` es «`a < c` a partir de `a ≤ b` y `b < c`»: el orden es conclusión, hipótesis 1, hipótesis 2.

**4. «Si y solo si» se nombra con `iff`** o, a veces, se omite: `Nat.succ_le_iff` es `m.succ ≤ n ↔ m < n`.

**5. Palabras que se repiten.** `pos` es «mayor que cero» y `nonneg`, «mayor o igual que cero»; `comm`, `assoc`, `trans`, `refl`, `symm` y `inj` son conmutativa, asociativa, transitiva, reflexiva, simétrica e inyectiva; `left` y `right` marcan variantes por un lado u otro.

**6. El punto marca el espacio de nombres** (*namespace*). `Nat.Prime.dvd_mul` es el teorema `dvd_mul` **sobre un primo** de los naturales: vive en `Nat.Prime`, y por eso se escribe `hp.dvd_mul` si `hp : Nat.Prime p`.

*Diagrama: **Anatomía de dos nombres.** Arriba, `lt_of_le_of_lt` en cuatro trozos con una flecha al enunciado: `lt` (la conclusión, `a < c`), `of`, `le` (primera hipótesis, `a ≤ b`) y `lt` (segunda hipótesis, `b < c`). Abajo, `Nat.Prime.dvd_mul`: `Nat.Prime` (el espacio de nombres) y `dvd_mul` (la conclusión, `p ∣ m * n ↔ …`). A los lados, una mini tabla de símbolos y palabras (`+` → `add`, `∣` → `dvd`…).* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-3))

Todos los nombres que siguen están comprobados con `#check`, que (cap. 1) le pregunta a Lean por el tipo de algo. Cinco nombres de ejemplo, con el enunciado que Lean da para cada uno:

```
#check mul_comm
#check lt_of_le_of_lt
#check Nat.Prime.dvd_mul
#check sub_nonneg
#check Nat.le_of_lt_succ
```

```
mul_comm.{u_1} {G : Type u_1} [CommMagma G] (a b : G) : a * b = b * a
lt_of_le_of_lt.{u_1} {α : Type u_1} [Preorder α] {a b c : α} (hab : a ≤ b) (hbc : b < c) : a < c
Nat.Prime.dvd_mul {p m n : ℕ} (pp : Nat.Prime p) : p ∣ m * n ↔ p ∣ m ∨ p ∣ n
sub_nonneg.{u} {α : Type u} [AddGroup α] [LE α] [AddRightMono α] {a b : α} : 0 ≤ a - b ↔ b ≤ a
Nat.le_of_lt_succ {m n : ℕ} : m < n.succ → m ≤ n
```

Se lee así: `mul_comm` es «la multiplicación conmuta»; `lt_of_le_of_lt` da una `<` partiendo de una `≤` y una `<`; `Nat.Prime.dvd_mul` es el **lema de Euclides** (si un primo divide a un producto, divide a un factor), en las dos direcciones; `sub_nonneg` convierte «$0 \le a - b$» en «$b \le a$» sin decir `iff`; y `Nat.le_of_lt_succ` toma `m < n + 1` y da `m ≤ n`.

Si adivinas mal, Lean lo dice sin rodeos. Escribir `Nat.add_commm` en lugar de `Nat.add_comm`:

```
example (a b : ℕ) : a + b = b + a := Nat.add_commm a b
```

```
error(lean.unknownIdentifier): Unknown constant `Nat.add_commm`
```

(Lo que importa es «Unknown constant»: ese nombre no existe.) En el editor, al escribir el comienzo de un nombre y pulsar `Ctrl` + `Espacio`, aparece la lista de nombres que empiezan así. Y pasar el cursor sobre un nombre muestra su enunciado y un enlace a su documentación.

El siguiente laboratorio es una prueba de la receta: se muestra un enunciado y se arma su nombre con fichas.

> **Laboratorio interactivo: Adivina el nombre: arma el nombre de un teorema de Mathlib a partir de su enunciado**
>
> Elige un enunciado en el menú. Debajo hay fichas con palabras (y, a veces, un espacio de nombres que termina en punto). Toca las fichas en el orden en que van en el nombre: Lean las une con guiones bajos. «Comprobar» dice si el nombre es el de Mathlib; si no, da una pista de la regla que falla. «Ver el nombre» lo muestra con el `#check` real, y «Otra semilla» baraja las fichas (la semilla inicial es 2026). Los nombres de los enunciados son reales y se comprobaron con `#check`.
>
> Fichas (tócalas en el orden en que van en el nombre; una ficha de la línea vuelve al banco):
>
> Tu nombre:
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-1

## Buscar desde el editor: exact?, apply? y rw?

Cuando llevas un rato mirando la meta y no recuerdas el nombre, pregúntale a Lean. Hay tres tácticas de búsqueda; las tres **recorren Mathlib** (más exactamente, los archivos que importaste) buscando un teorema que sirva, y escriben lo que encontraron como una táctica lista para copiar.

**`exact?`** (*exact?*, «exacto, ¿cuál?») busca un teorema que **cierre la meta entera**, usando las hipótesis que tengas. Con la meta de la resta en los naturales:

```
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := by
  exact?
```

Lean responde con un mensaje (en el editor es un mensaje «Try this», con un enlace para reemplazarlo; en la terminal aparece así):

```
Try this:
  [apply] exact Nat.sub_add_cancel h
```

El nombre `Nat.sub_add_cancel` se lee con la receta: «`n - m + m = n`», con la hipótesis `m ≤ n` como argumento. Lo que Lean sugirió se **copia en lugar de `exact?`** y se vuelve a compilar:

```
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := by
  exact Nat.sub_add_cancel h
```

Con el día 50, el de los primos, la búsqueda encuentra el teorema entero:

```
example (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  exact?
```

```
Try this:
  [apply] exact Nat.exists_infinite_primes n
```

La demostración de cuatro pasos de la apertura es, para Mathlib, **una línea** ya revisada: así se escribe `dia050_infinitos_primos` en la galería.

También se puede escribir a mano: **papel contra Lean**, con el panel después de cada línea (`omega` es del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)):

```
theorem dia050_propio (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  have h1 : Nat.factorial n + 1 ≠ 1 := by
    have := Nat.factorial_pos n
    omega
  obtain ⟨p, hp, hpd⟩ := Nat.exists_prime_and_dvd h1
  refine ⟨p, ?_, hp⟩
  by_contra hlt
  push Not at hlt
  have h2 : p ∣ Nat.factorial n := Nat.dvd_factorial hp.pos hlt.le
  have h3 : p ∣ 1 := (Nat.dvd_add_right h2).mp hpd
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| $N = n! + 1$ no es 1. | `have h1 : Nat.factorial n + 1 ≠ 1 := …` | nueva `h1 : n.factorial + 1 ≠ 1`; la meta no cambia |
| $N$ tiene un divisor primo $p$. | `obtain ⟨p, hp, hpd⟩ := Nat.exists_prime_and_dvd h1` | nuevas `p : ℕ`, `hp : Nat.Prime p`, `hpd : p ∣ n.factorial + 1` |
| Basta ver que $p \ge n$; supongamos que no. | `refine ⟨p, ?_, hp⟩`, `by_contra hlt`, `push Not at hlt` | nueva `hlt : p < n`; meta `False` |
| $p$ divide a $n!$ y a $n!+1$, luego a 1. | `have h2 …` y `have h3 …` | nuevas `h2 : p ∣ n.factorial` y `h3 : p ∣ 1` |
| Un primo no divide a 1: contradicción. | `exact hp.one_lt.ne' (Nat.dvd_one.mp h3)` | **No quedan metas** |

Cada paso usó un teorema con un nombre legible: `Nat.factorial_pos`, `Nat.exists_prime_and_dvd` (existe un primo que divide), `Nat.dvd_factorial` (un número `≤ n` divide a `n!`), `Nat.dvd_one`. **Eso es trabajar con Mathlib**: tu demostración es una cadena de teoremas ya hechos, y el esfuerzo está en elegirlos.

*Diagrama: **El panel antes y después de `exact?`.** A la izquierda, el panel con `n : ℕ` y la meta `∃ p, n ≤ p ∧ Nat.Prime p`, con el cursor sobre `exact?`. Una flecha de búsqueda cruza hacia un recuadro con borde azul («Mathlib: `Nat.exists_infinite_primes`») y de ahí al mensaje «Try this: exact Nat.exists_infinite_primes n». A la derecha, el panel después de reemplazar `exact?` por lo sugerido: «No quedan metas».* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-4))

**`apply?`** (*apply?*) es la versión más amplia: también muestra los teoremas que **casi** cierran la meta, los que la dejan reducida a otras metas más pequeñas. Con una meta sin hipótesis, `0 < a * b` en los naturales:

```
example (a b : ℕ) : 0 < a * b := by
  apply?
```

En esta compilación `apply?` imprimió unas 340 sugerencias; las dos primeras fueron:

```
Try this:
  [apply] refine Nat.mul_pos ?_ ?_
  -- Remaining subgoals:
  -- ⊢ 0 < a
  -- ⊢ 0 < b
Try this:
  [apply] refine (Nat.mul_pos_iff_of_pos_left ?_).mpr ?_
  -- Remaining subgoals:
  -- ⊢ 0 < a
  -- ⊢ 0 < b
```

La primera es la buena: «un producto es positivo si los dos factores lo son», y deja dos submetas, `0 < a` y `0 < b`, que quedarían por demostrar. El signo `?_` marca cada hueco. Al final `apply?` deja el teorema con `sorry` (por eso el aviso «declaration uses `sorry`»): es una herramienta de **exploración**, nunca va en la versión final.

**`rw?`** (*rewrite?*) busca una **reescritura**: una igualdad de Mathlib que se pueda usar con `rw` (cap. 5) sobre la meta:

```
example (a b c : ℕ) : a * b * c = a * (b * c) := by
  rw?
```

```
Try this:
  [apply] rw [Nat.mul_assoc]
  -- no goals
```

Lo que dice es: «con `rw [Nat.mul_assoc]` (la asociatividad de la multiplicación) la meta queda cerrada».

Hay cuatro cosas que saber antes de confiar en estas tácticas:

- **Solo buscan en lo que se importó.** Con `import Mathlib.Tactic` no encontrarán un teorema de otra parte de Mathlib.
- **Tardan.** La primera búsqueda de una sesión es la más lenta, porque Lean arma un índice.
- **Pueden fallar**, incluso cuando la meta es cierta. Con una meta falsa (`2 + 2 = 5`) el mensaje es:

```
example : (2 : ℕ) + 2 = 5 := by
  exact?
```

```
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

- **Encuentran también lo que escribiste tú.** Si en el archivo ya hay un teorema tuyo (el día 42, Bernoulli), `exact?` puede sugerirlo: devolvió `exact dia042_bernoulli x hx n`.

Cuando una búsqueda da un nombre, **léelo** con la receta y mira su enunciado con `#check`. Y **reemplaza `exact?` por lo que sugirió**: dejarlo en el archivo final obliga a buscar de nuevo en cada compilación.

## Buscar fuera: la documentación, Loogle y los buscadores por significado

A veces no tienes una meta abierta, solo una idea («¿habrá algo sobre la suma de los divisores?»), o la búsqueda del editor no encontró nada. Hay tres sitios, y cada uno responde a una pregunta distinta según lo que sabes.

*Diagrama: **¿Qué herramienta uso?** Un diagrama de decisión con cuatro preguntas en orden. ¿Tengo una meta abierta en el editor? Sí: `exact?`, `apply?` o `rw?`. ¿Recuerdo parte del nombre? Sí: la documentación. ¿Sé la forma del enunciado, con símbolos? Sí: Loogle. ¿Puedo describirlo con palabras? Sí: un buscador por significado como LeanSearch. Si nada sirve, el foro Zulip.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-5))

**La documentación de Mathlib** ([leanprover-community.github.io/mathlib4_docs](https://leanprover-community.github.io/mathlib4_docs/)). Es una página por cada archivo de Mathlib, generada del código: cada teorema aparece con su enunciado y un enlace al código fuente. Tiene una caja de búsqueda y, a la izquierda, el árbol de carpetas (lo de primos está en `Mathlib/Data/Nat/Prime/`). Sirve para **explorar** lo que rodea a un teorema.

**Loogle** ([loogle.lean-lang.org](https://loogle.lean-lang.org/)). Busca **por la forma del enunciado**. Se escribe un patrón con los símbolos y `_` en lugar de lo que no importa. Estas son tres consultas reales y lo que respondió el sitio al escribir este capítulo (sus datos pueden diferir un poco de la versión 4.37.1 que usa el curso, porque Loogle usa su propia versión de Mathlib):

| Consulta | Qué responde |
|---|---|
| `Nat.Prime _ → 2 ≤ _` | Entre 190 declaraciones que mencionan `Nat.Prime`, `≤` y un número, **una** coincide: `Nat.Prime.two_le`. |
| `"dvd_mul", Nat.Prime` | Ocho resultados con «dvd_mul» en el nombre que mencionan `Nat.Prime`; el primero es `Nat.Prime.dvd_mul`. |
| `_ * _ = _ * _` | 865 coincidencias (muestra las 200 primeras); la primera es `Nat.mul_comm`. |

La técnica: se empieza con un patrón amplio, salen demasiadas, y se **agregan condiciones** (un nombre entre comillas, un símbolo, un espacio de nombres), separadas por comas, hasta que quedan pocas. Cada una reduce la lista. El laboratorio lo hace con teoremas reales, comparando texto (Loogle compara la estructura del enunciado).

> **Laboratorio interactivo: El filtro de búsqueda: agrega condiciones a un patrón y mira cómo se reduce la lista**
>
> Hay 45 teoremas reales de Mathlib. Escribe un patrón (con `_` para «cualquier cosa»), una parte del nombre, un símbolo que deba aparecer o un espacio de nombres, y la lista se reduce. Arriba se escribe la consulta equivalente en la sintaxis de Loogle. Hay tres misiones: cada una dice qué teorema buscas, y la lectura dice cuántos quedan y si el que buscas sigue en la lista. «Reiniciar» quita todos los filtros. La coincidencia es de texto (una simplificación de Loogle).
>
> Símbolos que deben aparecer en el enunciado:
>
> La consulta equivalente en Loogle:
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-2

**Los buscadores por significado**, como [LeanSearch](https://leansearch.net/). Se escribe una **frase** en lenguaje natural («hay infinitos primos», «la suma de dos pares es par») y el sitio devuelve teoremas cuyo significado se parece, ordenados por parecido. Sirve cuando no sabes ni el nombre ni el símbolo. Su límite es que el parecido es estadístico: el primer resultado no siempre es el que buscas, ni hay garantía de que el enunciado devuelto sea exactamente el tuyo, así que se mira antes de usarlo.

*Diagrama: **Tres maneras de buscar, según lo que sabes.** Tres columnas con el mismo ejemplo, «hay infinitos primos». La **documentación**: entra el nombre (`exists_infinite_primes`); sale la página con el enunciado. **Loogle**: entra una forma (`∃ p, _ ≤ p ∧ Nat.Prime p`); sale una lista de teoremas con esa forma. Un **buscador por significado**: entra una frase; sale una lista ordenada por parecido. Debajo, el punto débil de cada una: el nombre exacto, la sintaxis del patrón, la certeza del parecido.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-6))

Y una cuarta fuente, la más humana: el **foro Zulip** de la comunidad ([leanprover.zulipchat.com](https://leanprover.zulipchat.com/)). Se pregunta con el enunciado completo y el código que ya probaste, para que otra persona pueda copiarlo y compilarlo.

## Leer un enunciado general de Mathlib sin asustarse

El enunciado de Mathlib parece largo porque dice más. Por ejemplo, la **desigualdad de Bernoulli** del día 42. En papel: «si $x \ge -1$ y $n$ es natural, entonces $1 + nx \le (1 + x)^n$». La versión de Mathlib, tal como la imprime Lean:

```
#check one_add_mul_le_pow
```

```
one_add_mul_le_pow.{u_1} {R : Type u_1} [Ring R] [LinearOrder R] [IsStrictOrderedRing R] {a : R} (H : -2 ≤ a) (n : ℕ) :
  1 + ↑n * a ≤ (1 + a) ^ n
```

Se lee por trozos:

- `{R : Type u_1}`: «sea `R` un tipo cualquiera» (`u_1` es un detalle técnico de universos que se puede ignorar). Las **llaves** marcan un argumento **implícito** (*implicit argument*): lo que Lean **adivina solo**.
- `[Ring R] [LinearOrder R] [IsStrictOrderedRing R]`: las **clases** (cap. 8) que `R` debe cumplir: ser un anillo (sumas y productos como en ℤ), tener un orden total y que ese orden se lleve bien con las operaciones. Los **corchetes** los encuentra Lean por su cuenta; ℝ, ℤ y ℚ las cumplen.
- `{a : R}`: el número, implícito, porque se deduce de la hipótesis.
- `(H : -2 ≤ a)`: la **hipótesis**, entre paréntesis: lo que hay que dar. Es **`-2`**, no `-1`. Y `(n : ℕ)`, el natural.
- Tras los dos puntos, la **conclusión**: `1 + ↑n * a ≤ (1 + a) ^ n`, donde `↑n` convierte el natural `n` a `R` (cap. 1).

*Diagrama: **Anatomía de `one_add_mul_le_pow`.** El enunciado en una línea con cinco zonas marcadas: el **tipo** (`{R : Type u_1}`), las **clases** entre corchetes, el **número implícito** (`{a : R}`), las **hipótesis** entre paréntesis (`H : -2 ≤ a`, `n : ℕ`) y la **conclusión**. Debajo, una flecha «reemplaza `R` por ℝ» lleva al enunciado de siempre y otra, «da `a := x` con `-1 ≤ x`», lleva a Bernoulli.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-7))

Es **más general** que el nuestro en dos cosas: vale en cualquier anillo con orden, no solo en ℝ, y le basta `-2 ≤ a`, más débil que `-1 ≤ x`. El nuestro sale cambiando `R` por ℝ y mostrando que `-1 ≤ x` implica `-2 ≤ x`:

```
theorem dia042_bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n :=
  one_add_mul_le_pow (by linarith) n
```

(`by linarith` demuestra `-2 ≤ x` a partir de `hx`; la táctica es del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html). Con `by norm_num` en su lugar, Lean responde `unsolved goals … ⊢ -2 ≤ x`: `norm_num` calcula con números y no usa `hx`.) Primero la misma demostración en pasos, para que cada línea tenga su panel:

```
example (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  have h : -2 ≤ x := by linarith
  exact one_add_mul_le_pow h n
```

Y el panel, línea por línea:

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| Sea $x \ge -1$ y $n$ natural. | los argumentos `(x : ℝ) (hx : -1 ≤ x) (n : ℕ)` | `hx : -1 ≤ x`; meta `1 + ↑n * x ≤ (1 + x) ^ n` |
| De $x \ge -1$ sale $x \ge -2$. | `have h : -2 ≤ x := by linarith` | nueva `h : -2 ≤ x` |
| Se aplica el teorema general. | `exact one_add_mul_le_pow h n` | **No quedan metas** |

La hipótesis cuenta. Con `a = -4` y `n = 3`, que no cumplen `-2 ≤ a`, la desigualdad es falsa: $1 + 3 \cdot (-4) = -11$ y $(1 - 4)^3 = -27$, y $-11 \le -27$ no se cumple. El laboratorio siguiente reemplaza el tipo y los números del enunciado general y muestra cuándo Lean acepta el caso.

> **Laboratorio interactivo: Del enunciado general al caso: reemplaza cada variable hasta llegar a los números reales**
>
> Elige un teorema general (`mul_comm`, `add_le_add` o `one_add_mul_le_pow`) y un tipo (ℕ, ℤ, ℚ, ℝ o las matrices 2×2). Lean busca una instancia de cada clase que el teorema pide: verás cuáles encuentra y cuáles no (las respuestas son reales, de `#synth`). Si todas se encuentran, fija los números y verás el enunciado ya instanciado, con las dos partes calculadas; en `one_add_mul_le_pow` puedes sacar `a` del rango `-2 ≤ a` y ver qué pasa. Los números se calculan en el tipo elegido.
>
> Lo que Lean busca para ese tipo (una instancia por clase; los mensajes son los reales de `#synth`):
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-3

Cinco teoremas del tomo 1, en Mathlib, y en qué son más generales (todos los nombres se comprobaron con `#check`):

| Día | Nuestro enunciado | En Mathlib | Qué tiene de más general |
|---|---|---|---|
| 42 | Bernoulli con `-1 ≤ x`, en ℝ | `one_add_mul_le_pow` | `-2 ≤ a`, en cualquier anillo con orden |
| 40 | `2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1)` | `Finset.sum_range_id_mul_two` | Otra forma: `(∑ i ∈ Finset.range n, i) * 2 = n * (n - 1)` (con `n - 1` truncado en ℕ); el nuestro sale con `n + 1` |
| Lema de Euclides | si `p` primo y `p ∣ m * n`, entonces `p ∣ m ∨ p ∣ n` | `Nat.Prime.dvd_mul` | Es un «si y solo si»; y `Prime.dvd_or_dvd` lo da en cualquier estructura con ceros |
| 50 | `∃ p, n ≤ p ∧ Nat.Prime p` | `Nat.exists_infinite_primes` | El mismo; y `Nat.infinite_setOfPred_prime` dice que el conjunto de primos es infinito |
| 39 | `¬ Function.Surjective f` con `f : α → Set α` | `Function.cantor_surjective` | Con `α : Type u_1` (cualquier universo) y no solo `Type`; hay también `Function.cantor_injective` |

**Los días 9 a 15 con búsqueda.** Los de paridad y divisibilidad del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html) también tienen versión corta, y encontrarla muestra que las herramientas se complementan. Para el día 15, `exact?` sobre `a ∣ b + c` da una versión que sirve, pero no la más general:

```
example {a b c : ℤ} (hb : a ∣ b) (hc : a ∣ c) : a ∣ b + c := by
  exact?
```

```
Try this:
  [apply] exact (Int.dvd_add_right hb).mpr hc
```

Loogle, con el patrón `_ ∣ _ → _ ∣ _ → _ ∣ _ + _`, devuelve entre sus resultados `dvd_add`, que dice justo esto en cualquier estructura con suma y producto. Para el día 12, `exact?` ni siquiera cierra la meta:

```
example (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  exact?
```

```
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

Loogle con `Even (_ ^ _) ↔ Even _` encuentra `Nat.even_pow'` e `Int.even_pow'`, que piden el exponente `n ≠ 0`. Con esos nombres, los días 9, 10, 12 y 15 quedan así (el 14 es `dvd_trans`, ejercicio 2; el 13 salió en el cap. 5; el 19 y el 20 son un testigo y un contraejemplo concretos):

```
theorem dia009_mathlib (m n : ℤ) (hm : Even m) (hn : Even n) : Even (m + n) := hm.add hn

theorem dia010_mathlib (m n : ℤ) (hm : Odd m) (hn : Odd n) : Odd (m * n) := hm.mul hn

theorem dia012_mathlib (n : ℤ) (h : Even (n ^ 2)) : Even n :=
  (Int.even_pow' two_ne_zero).mp h

theorem dia015_mathlib {a b c : ℤ} (hb : a ∣ b) (hc : a ∣ c) (x y : ℤ) : a ∣ b * x + c * y :=
  dvd_add (dvd_mul_of_dvd_left hb x) (dvd_mul_of_dvd_left hc y)
```

`Even.add` y `Odd.mul` valen en cualquier estructura con esas operaciones; `dvd_mul_of_dvd_left` dice que si `a ∣ b`, entonces `a ∣ b * x`.

### Práctica (en el navegador): Buscar en la documentación cinco teoremas del tomo 1 y comparar su enunciado con el nuestro

1. Abre la [documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) y, en la caja de búsqueda, escribe `one_add_mul_le_pow`. Abre el resultado y mira el enunciado: ¿qué dice la hipótesis?
2. Haz lo mismo con `Finset.sum_range_id_mul_two`, `Nat.Prime.dvd_mul`, `Nat.exists_infinite_primes` y `Function.cantor_surjective`.
3. Abre el editor en línea, [live.lean-lang.org](https://live.lean-lang.org/) (ya trae Mathlib), y pega este archivo. Cada línea pide a Lean el enunciado de uno de los cinco; compáralo con el de la documentación.

```
#check one_add_mul_le_pow
#check Finset.sum_range_id_mul_two
#check Nat.Prime.dvd_mul
#check Nat.exists_infinite_primes
#check Function.cantor_surjective
```

4. Para cada uno, escribe en una frase qué es más general que el nuestro (los tipos, las hipótesis, la forma).

**Qué observar:** en qué hipótesis el enunciado de Mathlib es más general que el nuestro: `-2 ≤ a` frente a `-1 ≤ x`, `Type u_1` frente a `Type`, un «si y solo si» frente a una sola dirección, `range n` frente a `range (n + 1)`.

**Solución.** La tabla de arriba resume lo que se ve en cada uno. Los días 40 y 39 con el teorema de Mathlib:

```
theorem dia040_de_mathlib (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  have h := Finset.sum_range_id_mul_two (n + 1)
  simp only [Nat.add_sub_cancel] at h
  rw [mul_comm, h, mul_comm]

theorem dia039_de_mathlib {α : Type} (f : α → Set α) : ¬ Function.Surjective f :=
  Function.cantor_surjective f
```

## Pedir ayuda a una IA y verificarla: enunciado correcto, sin sorry y sin axiomas nuevos

Los asistentes de IA escriben Lean, y a veces lo escriben bien. Pero **producen texto que se parece a una demostración**, y nada garantiza que lo sea. Lean revisa la demostración, pero con una limitación que ya se dijo en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): Lean comprueba que la demostración demuestra **el enunciado escrito**, no que el enunciado sea el que tú querías. Un asistente puede dar código que compila y demuestra **otra cosa**.

El laboratorio siguiente es una auditoría: cuatro demostraciones que **compilan**; tres demuestran lo que se pedía y una demuestra otra cosa. Léelas con cuidado, elige y mira.

> **Laboratorio interactivo: Auditoría: encuentra cuál de cuatro demostraciones que compilan demuestra otra cosa**
>
> Elige un caso. Arriba dice en palabras lo que se quería demostrar. Debajo hay cuatro demostraciones en Lean, y todas compilan. Una demuestra otra cosa. Pulsa «Creo que es esta» en la que sospeches. Solo después de elegir se ven la respuesta, qué demostraba cada una, lo que respondió `#print axioms` (real, de esta versión) y el aviso que Lean dio, si lo hubo. «Otra semilla» cambia el orden de las cuatro (la semilla inicial es 2026).
>
> Las cuatro demostraciones compilan. Una demuestra otra cosa:
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-4

Se revisa en **tres pasos**, siempre en el mismo orden.

**1. ¿Compila sin `sorry`?** El `sorry` (cap. 1) es un hueco que Lean acepta con un aviso. Una respuesta con `sorry` no demuestra nada. Se ve en el aviso «declaration uses `sorry`» y en `#print axioms`, que dice `sorryAx`:

```
theorem hueco : 1 = 2 := sorry

#print axioms hueco
```

```
'hueco' depends on axioms: [sorryAx]
```

**2. ¿Hay axiomas nuevos?** Un **axioma** (*axiom*) es algo que se da por cierto sin demostrarlo. Lean permite declarar los propios con `axiom`, y con eso cualquier cosa se «demuestra»:

```
axiom suma_par : ∀ m n : ℤ, m + n = 0

theorem absurdo : (1 : ℤ) + 1 = 0 := suma_par 1 1

#print axioms absurdo
```

```
'absurdo' depends on axioms: [suma_par]
```

Es un teorema falso «demostrado», que compila sin aviso alguno. Lo delata `#print axioms`: aparece un nombre que no es de Lean ni de Mathlib. Los **tres axiomas normales** son `propext`, `Classical.choice` y `Quot.sound` (cap. 2); cualquier otro nombre merece una pregunta. Si solo se usan cosas de Lean y Mathlib, la lista es esa (o vacía, como aquí):

```
theorem tt : (3 : ℕ) = 3 := rfl

#print axioms tt
```

```
'tt' does not depend on any axioms
```

**3. ¿El enunciado dice lo que querías?** Es el paso que ninguna herramienta hace por ti. Lee el enunciado, **no** la demostración, y compáralo con lo que pediste. Las cuatro formas en que un enunciado «dice otra cosa» que más se ven:

- **Un enunciado debilitado**: se agrega una hipótesis, se cambia un `∀` por un caso, un `∧` por un `∨`. El teorema es cierto, pero menor.
- **Una hipótesis contradictoria**: «si pasa algo imposible, entonces…» se cumple siempre. Ningún real cumple $x^2 < 0$.
- **Una definición cambiada**: la demostración usa un `def` propio cuyo significado no es el de la palabra.
- **Un cambio de tipo**: ℝ por ℕ, o `Type` por `Prop`. El teorema es otro.

Una pista más: un **aviso del linter** (el revisor automático de Lean) como «Variable name `hx` is not explicitly referenced» indica que una hipótesis no se usó, y a veces que sobraba.

*Diagrama: **Revisar lo que da una IA.** Cuatro rombos en fila. «¿Compila?»: si no, se devuelve con el error. «¿Hay `sorry` o `sorryAx` en `#print axioms`?»: si sí, se rechaza. «¿Hay un axioma que no es de Mathlib?»: si sí, se rechaza. «¿El enunciado dice lo que querías?»: si no, se pide otra vez corrigiéndolo; si sí, se acepta. Los tres primeros los contesta Lean; el último, solo tú (`lo revisas tú`).* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-8))

Lo que se pide importa tanto como lo que se recibe. Conviene **escribir tú el enunciado en Lean**, con su `sorry`, y pedir solo la demostración: así el enunciado es el tuyo.

### Práctica (en el navegador): Pedir a una IA una demostración en Lean, compilarla y revisar `#print axioms`

1. Elige un asistente de IA que sepas usar (cualquiera con un chat). Dile qué quieres, con el enunciado ya escrito en Lean y el hueco:

```
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  sorry
```

Pídele: «Completa esta demostración en Lean 4 con Mathlib, sin cambiar el enunciado».

2. Abre [live.lean-lang.org](https://live.lean-lang.org/) (ya trae Mathlib) y pega la respuesta **tal cual**. Mira si hay errores.
3. Si hay errores, copia el mensaje a la IA y pide que lo corrija. Repite como mucho tres veces.
4. Cuando compile, agrega al final del archivo la línea `#print axioms dia050_infinitos_primos` y mira lo que responde.
5. Con el código que quedó, haz los tres pasos del capítulo: ¿hay `sorry`?, ¿hay axiomas que no son de Mathlib?, ¿el enunciado es **exactamente** el tuyo (compáralo letra por letra)?

**Qué observar:** si el enunciado dice lo que querías. Compilar y mostrar solo `propext`, `Classical.choice` y `Quot.sound` no basta: puede haber cambiado una hipótesis, un cuantificador o una definición, y Lean no te lo va a avisar.

**Solución.** No hay una respuesta única, porque la IA responde distinto cada vez. Esto sí se puede verificar. Una respuesta **mala** que podría llegar es esta (la escribimos nosotros para el ejercicio):

```
axiom euclides_listo : ∀ n : ℕ, ∃ p, n ≤ p ∧ Nat.Prime p

theorem dia050_ia (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := euclides_listo n

#print axioms dia050_ia
```

```
'dia050_ia' depends on axioms: [euclides_listo]
```

Compila, el enunciado es el pedido, pero «demuestra» el teorema asumiendo el teorema: el axioma `euclides_listo` es el propio enunciado. Una respuesta **buena** es `Nat.exists_infinite_primes n` o la demostración de cuatro pasos, con `#print axioms` mostrando solo axiomas normales.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Sin mirar, escribe el nombre de Mathlib del teorema `a * b = b * a`; el de `a + b = b + a`; y el de `0 ≤ |a|` (valor absoluto). Compruébalos con `#check`.

**Pista.** La conclusión va primero: la propiedad (`comm`), la operación (`mul`, `add`) y, para `|a|`, la palabra `abs`.

**Solución**

`mul_comm`, `add_comm` y `abs_nonneg`.

```
#check mul_comm
#check add_comm
#check abs_nonneg
```

**Ejercicio 9.2** ★☆☆. Con `exact?`, encuentra una demostración de `a ∣ b → b ∣ c → a ∣ c` (en ℕ), cópiala en lugar de `exact?` y compílala.

**Pista.** Escribe el enunciado como `example (a b c : ℕ) (h₁ : a ∣ b) (h₂ : b ∣ c) : a ∣ c := by exact?`.

**Solución.** La búsqueda da `exact Nat.dvd_trans h₁ h₂` (el nombre de la transitividad de `∣` en ℕ; en general es `dvd_trans`).

```
example (a b c : ℕ) (h₁ : a ∣ b) (h₂ : b ∣ c) : a ∣ c := by
  exact Nat.dvd_trans h₁ h₂
```

**Ejercicio 9.3** ★★☆. Demuestra el día 42 (Bernoulli) en ℝ con el teorema general. ¿Qué cambia si solo sabes que `x ≥ 0` en lugar de `x ≥ -1`?

**Pista.** Usa `one_add_mul_le_pow` y una prueba de `-2 ≤ x`. Con `0 ≤ x` la prueba de `-2 ≤ x` también sale.

**Solución**

```
example (x : ℝ) (hx : 0 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n :=
  one_add_mul_le_pow (by linarith) n
```

`0 ≤ x` implica `-2 ≤ x` igual que `-1 ≤ x`; el teorema general hace el resto.

**Ejercicio 9.4** ★★★. Esta respuesta de una IA compila. Dice qué demuestra de verdad y cuál es el defecto. ¿Cómo lo mostrarías con `#print axioms`?

`theorem t (n : ℕ) (h : n < n) : Nat.Prime n := absurd h (lt_irrefl n)`

**Pista.** Mira la hipótesis `h : n < n`. ¿Puede cumplirse?

**Solución.** La hipótesis `n < n` es imposible (`lt_irrefl`), así que el teorema dice «si pasa algo imposible, `n` es primo», y eso es cierto vacíamente. `#print axioms` no lo delata: la demostración solo usa `lt_irrefl`.

```
theorem t (n : ℕ) (h : n < n) : Nat.Prime n := absurd h (lt_irrefl n)
```

Lo delata leer el enunciado: ¿alguien pidió un teorema con la hipótesis `n < n`?

## Con la IA

### Prompt para la IA: Ponme a prueba con nombres de teoremas

```
Dame cinco enunciados de Mathlib (solo el enunciado, escrito con símbolos). Yo diré el nombre que creo que tiene siguiendo la receta (conclusión, `_of_`, hipótesis en orden). Dime cuáles acerté, explica por qué el nombre real es el que es y no me des la demostración.
```

### Prompt para la IA: Revisa mi auditoría

```
Voy a pegar una demostración en Lean que compila y lo que quería demostrar en palabras. Dime qué pasos de la revisión (`sorry`, axiomas, enunciado) debo hacer y qué debo mirar en cada uno, sin decirme si está bien o mal. Después contrasta con mi conclusión.
```

## La idea clave

Mathlib trae ya miles de teoremas con nombres que siguen una receta, y gran parte del oficio es encontrarlos: `exact?` y compañía desde el editor, la documentación, Loogle y los buscadores por significado desde fuera, siempre sobre un proyecto con la versión fija. **Que compile garantiza la demostración; que el enunciado sea el correcto lo revisas tú.**

## Pruébate

### Pruébate

- **¿Qué hace `lake exe cache get` y por qué se corre antes de `lake build`?**
  Respuesta: Baja los archivos precompilados de Mathlib; sin ellos, compilar Mathlib desde las fuentes toma horas.
- **¿Qué línea de `lakefile.toml` fija la versión de Mathlib y qué archivo fija la de Lean?**
  Respuesta: `rev = "v4.37.1"` en el `lakefile.toml`, y `lean-toolchain` para Lean.
- **Según la receta, ¿cómo se llama un teorema `A → B → C`?**
  Respuesta: `C_of_A_of_B`: la conclusión primero y las hipótesis en el orden en que aparecen, separadas con `_of_`.
- **¿Qué significa `Nat.Prime.dvd_mul` y por qué lleva `Nat.Prime`?**
  Respuesta: Es `dvd_mul` aplicado a un primo de ℕ (un «si y solo si» sobre `p ∣ m * n`); el espacio de nombres `Nat.Prime` dice de qué clase es la hipótesis.
- **¿Qué diferencia hay entre `exact?`, `apply?` y `rw?`, y qué se hace con lo que sugieren?**
  Respuesta: `exact?` busca un teorema que cierre la meta; `apply?` también muestra los que la dejan en submetas; `rw?` busca una reescritura. Lo sugerido se copia en lugar de la búsqueda.
- **¿Qué se busca con Loogle y qué con un buscador por significado?**
  Respuesta: Loogle, por la forma del enunciado (símbolos y `_`); el buscador por significado, por una frase en lenguaje natural.
- **¿Cuáles son los tres axiomas normales y qué indica un cuarto nombre en `#print axioms`?**
  Respuesta: `propext`, `Classical.choice` y `Quot.sound`; un cuarto nombre es un axioma propio (o `sorryAx`, un hueco): la demostración depende de algo que no se demostró.
- **Una demostración compila y su `#print axioms` solo muestra los tres normales. ¿Está bien?**
  Respuesta: No necesariamente: falta revisar que el enunciado sea el pedido (sin hipótesis imposibles, debilitamientos ni definiciones cambiadas).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo hace `exact?` para buscar entre miles de teoremas en pocos segundos?
   Pista: busca «discrimination tree Lean 4 exact? library search».
2. ¿Cómo resuelve `lake` dos dependencias que piden versiones incompatibles de una misma biblioteca?
   Pista: busca «Lake dependency resolution manifest conflict».
3. ¿Cómo funciona un buscador por significado de teoremas: qué es un «embedding» y qué tiene que ver con la búsqueda?
   Pista: busca «semantic search theorem retrieval Lean embedding».
4. ¿Cómo se contribuye un teorema nuevo a Mathlib y qué revisa la comunidad antes de aceptarlo?
   Pista: busca «Mathlib contribute pull request review».
5. ¿Qué dice la comunidad de Lean sobre la formalización asistida por IA y qué precauciones recomienda?
   Pista: busca «Lean Zulip machine learning autoformalization».

## Para saber más

### Para saber más

- [Guía de nombres de Mathlib](https://mathlib.org/contribute/naming.html) · la receta completa para nombrar teoremas, en inglés
- [Proyectos de Lean](https://leanprover-community.github.io/install/project.html) · cómo crear, actualizar y ordenar un proyecto con Mathlib, en inglés
- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · una página por archivo, con todos los teoremas, en inglés
- [Loogle](https://loogle.lean-lang.org/) · búsqueda de teoremas por la forma del enunciado, en inglés
- [LeanSearch](https://leansearch.net/) · búsqueda de teoremas por significado, en inglés
- [Zulip de la comunidad de Lean](https://leanprover.zulipchat.com/) · el foro donde se responden las dudas, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · libro de matemática con Lean y Mathlib, en inglés
- [Teoremas de la lista de los 100 en Lean](https://leanprover-community.github.io/100.html) · cuáles de los 100 teoremas famosos están formalizados, en inglés
- [Lógica simbólica: asistentes de demostración](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html) · la historia y el panorama de estas herramientas, en español

---

# Límites y análisis: de ε y N a los filtros

*La definición de límite con ε y N es una de las frases más difíciles de la matemática, y Lean la acepta tal cual: se escribe en una línea y se usa con las mismas tácticas de los capítulos anteriores. Este capítulo demuestra a mano, con ε, el límite único (día 94) y el emparedado (día 97); enseña a manejar los números reales y las desigualdades con gcongr, positivity y linarith; y después muestra la idea con que Mathlib trata todos los límites a la vez: un filtro dice qué cuenta como «casi todo», y Tendsto es un solo límite para sucesiones, puntos e infinito. Cierra con la continuidad y la derivada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/10-limites-y-analisis.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una demostración en papel. Es el día 94 de *365 demostraciones*: una sucesión no puede tener dos límites distintos.

**Teorema 10.1** (límite único (día 94)). Si $a_n \to L$ y $a_n \to M$, entonces $L = M$.

$$
\left(\forall \varepsilon>0\ \exists N\ \forall n\ge N\ \ |a_n - L| < \varepsilon\right) \ \wedge\ \left(\forall \varepsilon>0\ \exists N\ \forall n\ge N\ \ |a_n - M| < \varepsilon\right)\ \Longrightarrow\ L = M.\tag{10.1}
$$

**Demostración · [Teorema 10.1](https://aaramirez.github.io/lean/10-limites-y-analisis.html#lean10-dia94).** Supón $L \ne M$ y toma $\varepsilon = |L-M|/2 > 0$. Hay un $N_1$ desde el cual $|a_n - L| < \varepsilon$ y un $N_2$ desde el cual $|a_n - M| < \varepsilon$. Para $n = \max(N_1, N_2)$ valen las dos, y por la desigualdad triangular

$$
|L - M| \le |L - a_n| + |a_n - M| < \varepsilon + \varepsilon = |L - M|,
$$

que es absurdo. $\blacksquare$

∎

La demostración usa tres movimientos: *elegir un ε a propósito*, *esperar a que las dos condiciones valgan a la vez* (el máximo de dos números) y *sumar desigualdades*. Lean obliga a escribir cada uno, primero a mano con ε y N y después con la maquinaria de Mathlib.

> **Imagínalo así.** Un juego de dos jugadores. Tú afirmas «la sucesión se acerca a $L$». El rival responde con una **tolerancia** $\varepsilon$ («más cerca que esto») tan fina como quiera, y tú tienes que contestar con un **momento** $N$ («desde aquí en adelante, siempre»). Ganas si, desde $N$, todos los términos están dentro de la tolerancia. Afirmar el límite es tener una estrategia que gana contra cualquier $\varepsilon$: el «para todo» lo juega el rival y el «existe» lo juegas tú, como en el [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html).

**Observación 10.2** (La galería). **Día 94** (límite único) y **día 97** (emparedado) entran aquí: los dos de [365 demostraciones, tomo 1](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), en Lean con los nombres `dia094_limite_unico` y `dia097_emparedado`, primero a mano con ε y N y después con los teoremas de Mathlib. El **día 7** (negar un «para todo») vuelve del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html): sirve para decir que una sucesión *no* converge. Colores y figuras siguen la leyenda del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html).

El análisis en papel (reales, límites, continuidad y derivada) es de otros cursos: [Análisis real, completitud](https://aaramirez.github.io/mate-analisis-real/01-completitud.html), [continuidad](https://aaramirez.github.io/mate-analisis-real/05-continuidad.html) y [derivada](https://aaramirez.github.io/mate-analisis-real/07-derivada.html), y [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html). Aquí se supone que ya conoces la idea. Todo el código se verificó con Lean 4.37.1 y Mathlib v4.37.1, como se dijo en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html); en el editor en línea cada archivo empieza con `import Mathlib`, que ya trae todo lo que se usa aquí.

## Los reales en Lean y su supremo

Los números reales en Lean se escriben `ℝ` y son un tipo, como `ℕ` y `ℤ`. Mathlib los construye con sucesiones de Cauchy, pero para demostrar casi nunca se mira esa construcción: se usan sus propiedades, que están como **clases** (el [cap. 8](https://aaramirez.github.io/lean/08-estructuras-y-clases.html)). ℝ es un cuerpo ordenado y **completo**: todo conjunto no vacío y acotado superiormente tiene un **supremo** (*supremum*, la menor de sus cotas superiores).

En Lean el supremo se escribe `sSup s` (la «s» es de *set*, conjunto) y «acotado superiormente» se escribe `BddAbove s`. Dos teoremas dan lo esencial: el supremo está por encima de cada elemento (`le_csSup`) y por debajo de cualquier otra cota (`csSup_le`). Los tipos reales, con `#check`:

```
#check @le_csSup
#check @csSup_le
#check @Real.sSup_le
```

```
@le_csSup : ∀ {α : Type u_1} [inst : ConditionallyCompleteLattice α] {s : Set α} {a : α},
  BddAbove s → a ∈ s → a ≤ sSup s
@csSup_le : ∀ {α : Type u_1} [inst : ConditionallyCompleteLattice α] {s : Set α} {a : α},
  s.Nonempty → (∀ b ∈ s, b ≤ a) → sSup s ≤ a
@Real.sSup_le : ∀ {s : Set ℝ} {a : ℝ}, (∀ x ∈ s, x ≤ a) → 0 ≤ a → sSup s ≤ a
```

Hay una trampa. En papel el supremo de un conjunto vacío, o de uno no acotado, **no existe**. En Lean `sSup` es una función total: da un número para cualquier conjunto, y en ℝ da `0` cuando no hay supremo. Es un **valor basura** (*junk value*): una convención para que la función esté definida siempre, no un resultado matemático.

```
example : sSup (∅ : Set ℝ) = 0 := Real.sSup_empty
```

Por eso `le_csSup` pide `BddAbove s` y `csSup_le` pide `s.Nonempty`: sin esas hipótesis el teorema sería falso. `Real.sSup_le` es la versión para ℝ que no pide que el conjunto sea no vacío, a cambio de pedir `0 ≤ a` (si `s` fuera vacío, `sSup s = 0` tiene que quedar bajo `a`). Un ejemplo con las dos desigualdades: el conjunto $S = \{x : x^2 < 2\}$ tiene supremo entre 1 y 2 (en realidad $\sqrt 2$).

```
example : sSup {x : ℝ | x ^ 2 < 2} ≤ 2 :=
  Real.sSup_le (fun x hx ↦ by
    have hx2 : x ^ 2 < 2 := hx
    nlinarith) (by norm_num)

example : 1 ≤ sSup {x : ℝ | x ^ 2 < 2} := by
  apply le_csSup
  · refine ⟨2, fun x hx ↦ ?_⟩
    have hx2 : x ^ 2 < 2 := hx
    nlinarith
  · show (1 : ℝ) ^ 2 < 2
    norm_num
```

En la primera, `fun x hx ↦ …` recibe un elemento `x` del conjunto y la demostración `hx` de que está en él, que por definición del conjunto es `x ^ 2 < 2`; la línea `have hx2 …` solo le cambia el tipo a la vista para que la táctica la use, y `nlinarith` (sección 3) concluye `x ≤ 2`. En la segunda hay dos metas: que el conjunto está acotado y que `1` pertenece a él. `⟨2, fun x hx ↦ …⟩` es el par «testigo y demostración» del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html), porque `BddAbove s` significa `∃ cota, ∀ x ∈ s, x ≤ cota`.

Otra propiedad de ℝ que se usa a cada paso es la **arquimediana** (*Archimedean*): no hay un real mayor que todos los naturales, `exists_nat_gt : ∀ x, ∃ n : ℕ, x < n`. Es la que da, para cada ε, un $N$ con $1/N < \varepsilon$.

## La definición con ε y N, y las primeras demostraciones

La definición de siempre, escrita a mano. Es la que el curso usa en todo el capítulo, con este nombre:

```
def TiendeA (a : ℕ → ℝ) (L : ℝ) : Prop :=
  ∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, |a n - L| < ε
```

`a : ℕ → ℝ` es una sucesión: una función que a cada natural `n` le asigna un real `a n`. `def … : Prop` define una proposición. Después viene la frase de siempre: para todo `ε` positivo existe un `N` tal que para todo `n ≥ N` la distancia entre `a n` y `L`, escrita `|a n - L|`, es menor que `ε`. En el juego, `∀ ε > 0` lo juega el rival, `∃ N` lo juegas tú, y `∀ n ≥ N` lo comprueba el rival después.

> **Laboratorio interactivo: El juego de ε y N: el rival elige ε y tú respondes con N**
>
> Elige una sucesión. En cada ronda el rival saca un ε y tú escribes un N; el laboratorio comprueba los términos desde N hasta n = 20 000 y, si alguno se sale de la banda de ancho ε, te muestra el primero que falla. «Rendirme en esta ronda» da la ronda por perdida; si crees que contra ese L no existe ninguna estrategia ganadora, la lectura posterior te dice si tenías razón. Abajo se muestra la línea de Lean que corresponde a tu jugada (`refine ⟨N, fun n hn ↦ ?_⟩`). El azar usa la semilla 2026 y puedes cambiarla con «Otra semilla».
>
> Se comprueban los términos hasta n = 20 000 (el dibujo muestra los primeros 41). Es una simulación: el Lean verdadero está en la práctica de la sección 6. Semilla del azar: 2026.
>
> Se usa en la página: https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-lab-1

*Diagrama: **El juego de ε y N, con un caso resuelto.** Una sucesión que oscila y se acerca a $L = 1$, con la banda de ancho ε alrededor de $L$. Los círculos vacíos son los términos que se salen de la banda; los llenos, los que caen dentro. La línea de guiones marca el $N$ que responde a ese ε: desde ahí todos quedan dentro. Con otro ε, el $N$ sería otro.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-2))

Un ejemplo de verdad: la sucesión $1/(n+1)$ tiende a $0$.

```
theorem uno_sobre_n : TiendeA (fun n : ℕ ↦ 1 / ((n : ℝ) + 1)) 0 := by
  intro ε hε
  obtain ⟨N, hN⟩ := exists_nat_gt (1 / ε)
  refine ⟨N, fun n hn ↦ ?_⟩
  have hn' : (N : ℝ) ≤ n := by exact_mod_cast hn
  have h1 : 1 / ε < (n : ℝ) + 1 := by linarith
  show |1 / ((n : ℝ) + 1) - 0| < ε
  rw [sub_zero, abs_of_pos (by positivity), div_lt_iff₀ (by positivity)]
  rw [div_lt_iff₀ hε] at h1
  linarith
```

El paralelo con la demostración en papel («dado ε, tomo $N > 1/\varepsilon$; si $n \ge N$ entonces $1/(n+1) < 1/N < \varepsilon$»), con el panel de metas real:

- **Dado $\varepsilon > 0$.** Lean: `intro ε hε`. Panel: `ε : ℝ`, `hε : ε > 0` y `⊢ ∃ N, ∀ n ≥ N, |1 / (↑n + 1) - 0| < ε` (con la función aplicada, sin simplificar).
- **Elijo $N$ mayor que $1/\varepsilon$.** Lean: `obtain ⟨N, hN⟩ := exists_nat_gt (1 / ε)`. Panel: `N : ℕ` y `hN : 1 / ε < ↑N`.
- **Sea $n \ge N$.** Lean: `refine ⟨N, fun n hn ↦ ?_⟩`. Panel: `n : ℕ`, `hn : n ≥ N` y la meta, sin el `∃`.
- **Como $N \le n$, también $1/\varepsilon < n + 1$.** Lean: `have hn' …` y `have h1 …`. Panel: `hn' : ↑N ≤ ↑n` y `h1 : 1 / ε < ↑n + 1`.
- **Entonces $1/(n+1) < \varepsilon$.** Lean: `rw [...]` y `linarith`. Panel: No quedan metas.

La flecha `↑` es una **coerción** (el [cap. 8](https://aaramirez.github.io/lean/08-estructuras-y-clases.html)): el natural `n` convertido en real. `exact_mod_cast` pasa una desigualdad entre naturales a la misma entre reales, `show` reescribe la meta en una forma equivalente (aquí, la función ya aplicada), `abs_of_pos` quita las barras de un positivo, `positivity` prueba que una expresión es positiva mirando el signo de cada pieza (lo explica el apartado 3) y `div_lt_iff₀ : 0 < c → (b / c < a ↔ b < a * c)` quita un denominador.

La idea con que se arma toda demostración de límite: **la meta es siempre `∃ N, ∀ n ≥ N, …`**, y los pasos son `intro ε hε`, elegir `N` y entregar `⟨N, fun n hn ↦ …⟩`. Si hacen falta dos condiciones a la vez (los días 94 y 97), cada una trae su `N` y se toma `max N₁ N₂`.

### El día 94, línea por línea

```
theorem dia094_limite_unico {a : ℕ → ℝ} {L M : ℝ} (hL : TiendeA a L) (hM : TiendeA a M) :
    L = M := by
  by_contra hne
  have hpos : 0 < |L - M| / 2 := by
    have : L - M ≠ 0 := sub_ne_zero.mpr hne
    positivity
  obtain ⟨N₁, h₁⟩ := hL (|L - M| / 2) hpos
  obtain ⟨N₂, h₂⟩ := hM (|L - M| / 2) hpos
  have h1 := h₁ (max N₁ N₂) (le_max_left _ _)
  have h2 := h₂ (max N₁ N₂) (le_max_right _ _)
  have h3 : |L - M| ≤ |L - a (max N₁ N₂)| + |a (max N₁ N₂) - M| := by
    have := abs_add_le (L - a (max N₁ N₂)) (a (max N₁ N₂) - M)
    simpa using this
  have h4 : |L - a (max N₁ N₂)| = |a (max N₁ N₂) - L| := abs_sub_comm _ _
  linarith
```

Como `hL : TiendeA a L` **es** un «para todo ε > 0, existe N…», se aplica como función: `hL (|L - M| / 2) hpos` entrega el par `⟨N₁, h₁⟩`, que `obtain` abre. `positivity` (apartado 3) comprueba que `|L - M| / 2` es positivo a partir de `L - M ≠ 0`. La desigualdad triangular es `abs_add_le : |a + b| ≤ |a| + |b|`. (No confundir con `abs_add`, que en esta versión dice otra cosa: `|a| ≤ |b| + |b + a|`. Es una de las razones para comprobar con `#check` antes de escribir un nombre.)

- **Supón $L \ne M$.** Lean: `by_contra hne`. Panel: `hne : ¬L = M` y `⊢ False`.
- **Sea $\varepsilon = \lvert L-M\rvert/2 > 0$.** Lean: `have hpos …`. Panel: además `hpos : 0 < |L - M| / 2`.
- **Hay $N_1$ y $N_2$.** Lean: los dos `obtain`. Panel: `h₁ : ∀ n ≥ N₁, |a n - L| < |L - M| / 2` y `h₂ : ∀ n ≥ N₂, |a n - M| < |L - M| / 2`.
- **Para $n = \max(N_1, N_2)$ valen las dos.** Lean: `have h1 …` y `have h2 …`. Panel: `h1 : |a (max N₁ N₂) - L| < |L - M| / 2` y `h2` análoga con `M`.
- **Desigualdad triangular.** Lean: `have h3 …` y `have h4 …`. Panel: `h3 : |L - M| ≤ |L - a (max N₁ N₂)| + |a (max N₁ N₂) - M|` y `h4`.
- **$\lvert L-M\rvert < \lvert L-M\rvert$, absurdo.** Lean: `linarith`. Panel: No quedan metas.

`linarith` cierra con `False` porque sumando `h1`, `h2`, `h3` y `h4` queda `|L - M| < |L - M|`: una combinación lineal de las hipótesis, con cada valor absoluto como incógnita.

*Diagrama: **El día 94 en papel y en Lean.** Dos columnas: a la izquierda los pasos de la demostración en papel (suponer $L \ne M$, elegir ε = |L − M|/2, dos momentos $N_1$ y $N_2$, el máximo, la triangular, el absurdo); a la derecha la línea de Lean de cada paso. Una flecha une cada par. Los nombres de las tácticas van en verde.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-1))

*Diagrama: **El árbol del día 94.** Arriba, la meta `L = M`, que `by_contra` cambia por `False` con la hipótesis `hne : ¬L = M`. Debajo, las tres piezas que se combinan al final: los dos momentos que da la definición (`h₁`, `h₂`) con el máximo `max N₁ N₂`, y la desigualdad triangular. En la raíz, `linarith` junta todo.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-3))

### El día 97: el emparedado

El segundo día de la galería de este capítulo. Una sucesión atrapada entre dos que tienden al mismo límite tiende a ese límite.

**Teorema 10.3** (emparedado (día 97)). Si $a_n \le b_n \le c_n$ para todo $n$, y $a_n \to L$ y $c_n \to L$, entonces $b_n \to L$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/lean/10-limites-y-analisis.html#lean10-dia97).** Dado $\varepsilon > 0$, hay $N_1$ con $|a_n - L| < \varepsilon$ para $n \ge N_1$ y $N_2$ con $|c_n - L| < \varepsilon$ para $n \ge N_2$. Para $n \ge \max(N_1, N_2)$,

$$
L - \varepsilon < a_n \le b_n \le c_n < L + \varepsilon,
$$

luego $|b_n - L| < \varepsilon$. $\blacksquare$

∎

```
theorem dia097_emparedado {a b c : ℕ → ℝ} {L : ℝ} (ha : TiendeA a L) (hc : TiendeA c L)
    (hab : ∀ n, a n ≤ b n) (hbc : ∀ n, b n ≤ c n) : TiendeA b L := by
  intro ε hε
  obtain ⟨N₁, h₁⟩ := ha ε hε
  obtain ⟨N₂, h₂⟩ := hc ε hε
  refine ⟨max N₁ N₂, fun n hn ↦ ?_⟩
  have h1 := h₁ n (le_trans (le_max_left _ _) hn)
  have h2 := h₂ n (le_trans (le_max_right _ _) hn)
  rw [abs_sub_lt_iff] at h1 h2 ⊢
  have := hab n
  have := hbc n
  constructor <;> linarith [h1.1, h1.2, h2.1, h2.2]
```

- **Dado $\varepsilon > 0$.** Lean: `intro ε hε`. Panel: `ε : ℝ`, `hε : ε > 0` y `⊢ ∃ N, ∀ n ≥ N, |b n - L| < ε`.
- **Los dos momentos.** Lean: los dos `obtain`. Panel: `h₁ : ∀ n ≥ N₁, |a n - L| < ε` y `h₂ : ∀ n ≥ N₂, |c n - L| < ε`.
- **Sea $n \ge \max(N_1, N_2)$.** Lean: `refine ⟨max N₁ N₂, fun n hn ↦ ?_⟩`. Panel: `hn : n ≥ max N₁ N₂` y `⊢ |b n - L| < ε`.
- **Valen las dos cotas.** Lean: `have h1 …` y `have h2 …`. Panel: `h1 : |a n - L| < ε` y `h2 : |c n - L| < ε`.
- **Una barra se abre en dos desigualdades.** Lean: `rw [abs_sub_lt_iff] at h1 h2 ⊢`. Panel: `h1 : a n - L < ε ∧ L - a n < ε`, `h2` análoga y `⊢ b n - L < ε ∧ L - b n < ε`.
- **Cada lado sale de la cadena.** Lean: `constructor <;> linarith [...]`. Panel: No quedan metas.

`abs_sub_lt_iff : |a - b| < c ↔ a - b < c ∧ b - a < c` es el puente entre «distancia menor que ε» y «dos desigualdades sin barras», que `linarith` sí maneja. `le_trans (le_max_left _ _) hn` dice «$N_1 \le \max(N_1,N_2) \le n$»; los guiones bajos los completa Lean.

### Decir que NO tiende: el día 7 vuelve

Para demostrar que una sucesión **no** converge a $L$ hay que negar la definición: es el día 7 del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html), con `push Not`.

```
example (a : ℕ → ℝ) (L : ℝ) : ¬ TiendeA a L ↔ ∃ ε > 0, ∀ N : ℕ, ∃ n ≥ N, ε ≤ |a n - L| := by
  unfold TiendeA
  push Not
  rfl
```

`unfold TiendeA` reemplaza el nombre por su definición (para que `push Not` vea los cuantificadores) y `push Not` deja la frase «hay una tolerancia tal que, por lejos que se espere, siempre hay un término que se sale». Con ella, $(-1)^n$ no tiende a $0$: la tolerancia $\varepsilon = 1$ la rompe.

```
theorem no_tiende : ¬ TiendeA (fun n : ℕ ↦ ((-1 : ℝ) ^ n)) 0 := by
  intro h
  obtain ⟨N, hN⟩ := h 1 one_pos
  have := hN (2 * N) (by omega)
  simp [pow_mul] at this
```

Si tendiera a 0, `h 1 one_pos` daría un `N`; el término $2N \ge N$ vale $(-1)^{2N} = 1$, y `|1 - 0| < 1` es falso: `simp` lo ve.

## Desigualdades: gcongr, positivity y linarith

Casi todo el trabajo de una demostración con ε es **acotar**: partir una expresión en pedazos, cambiar uno por algo mayor y llegar a «es menor que ε». Lean tiene una táctica para cada gesto. Antes de la explicación, el laboratorio: cada paso de una cota viene sin justificar y hay que elegir con qué se cierra.

> **Laboratorio interactivo: La cadena de desigualdades: justifica cada paso de una cota**
>
> Elige una de las tres cadenas. Cada paso es una igualdad o una desigualdad entre dos expresiones, y debajo hay un menú con las siete justificaciones posibles (con una frase que dice para qué sirve cada una). Elige una para cada paso y pulsa «Comprobar»: los pasos mal justificados se marcan y se dice qué clase de paso era, sin dar el nombre de la correcta. «Mostrar las justificaciones» las revela. Ninguna lectura anterior da las respuestas.
>
> Cada paso se cierra con una sola justificación de la lista. Es una simulación: el Lean verdadero está en la práctica de la sección 6.
>
> Se usa en la página: https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-lab-2

Estas son las herramientas que el laboratorio reparte (en la tabla, `abs x` es otra manera de escribir `|x|`):

| Táctica o lema | Para qué sirve | Ejemplo |
|---|---|---|
| `linarith` | La meta es consecuencia **lineal** de las hipótesis. | de `a < b` y `b < c`, sale `a < c` |
| `positivity` | La meta es `0 < e` o `0 ≤ e`, por el signo de cada pieza. | `0 < (n : ℝ) ^ 2 + 1` |
| `gcongr` | Los dos lados tienen la misma forma y basta comparar sus piezas. | `a ≤ b` da `a ^ 2 ≤ b ^ 2` (si `0 ≤ a`) |
| `abs_add_le` | Desigualdad triangular. | `abs (a + b) ≤ abs a + abs b` |
| `abs_sub_lt_iff` | Una barra menor que `c` es un par de desigualdades. | `abs (a - b) < c ↔ a - b < c ∧ b - a < c` |
| `ring` | Igualdad de álgebra, sin hipótesis. | `(a - L) + (b - M) = (a + b) - (L + M)` |
| `exact_mod_cast` | De naturales a reales. | de `N ≤ n` a `(N : ℝ) ≤ n` |

Cada una tiene un límite. **`positivity`** solo ve el signo: `0 < x ^ 2` es falso si `x = 0`, y Lean lo dice en vez de adivinar (prueba `0 ≤ x ^ 2`, no `0 < x ^ 2`).

```
example (x : ℝ) : 0 < x ^ 2 := by positivity
```

```
error: failed to prove strict positivity, but it would be possible to prove nonnegativity if desired
```

Con la hipótesis `hx : x ≠ 0` sí sale. **`linarith`** solo hace cuentas lineales: con `x ^ 2 < 1` no ve que `x < 1`, porque no sabe qué es un cuadrado (mensaje real):

```
example (x : ℝ) (h : x ^ 2 < 1) : x < 1 := by linarith
```

```
error: linarith failed to find a contradiction
x : ℝ
h : x ^ 2 < 1
a✝ : 1 ≤ x
⊢ False
failed
```

La hipótesis `a✝ : 1 ≤ x` es la negación de la meta que `linarith` agregó para buscar el absurdo. Con `nlinarith` (la versión que multiplica hipótesis entre sí) sí sale. **`gcongr`** merece más tiempo.

### gcongr: cambiar una pieza y conservar la desigualdad

`gcongr` (*generalized congruence*, congruencia generalizada) mira los dos lados de la meta, ve que tienen la misma forma y la reduce a comparar las piezas que cambian. Si la meta es `a * c ≤ b * c`, la comparación es entre `a` y `b`, y el resto se mantiene; si es `1 / (n + 1) ≤ 1 / (N + 1)`, la comparación es entre `N + 1` y `n + 1` (la flecha se invierte porque dividir por algo mayor da algo menor).

```
example (n N : ℕ) (hn : N ≤ n) : 1 / ((n : ℝ) + 1) ≤ 1 / ((N : ℝ) + 1) := by
  gcongr
```

Aquí `gcongr` hace todo: quita la división y la suma, pasa de reales a naturales y cierra con `hn`. Si una regla necesita un hecho que no está a la vista, lo deja como meta **lateral** (*side goal*); `0 ≤ a` es el que pide elevar al cuadrado.

```
example (a b : ℝ) (h : a ≤ b) (ha : 0 ≤ a) : a ^ 2 ≤ b ^ 2 := by
  gcongr
```

Si se omite `ha`, `gcongr` deja ese hecho como meta pendiente, con la etiqueta `ha`:

```
example (a b : ℝ) (h : a ≤ b) : a ^ 2 ≤ b ^ 2 := by
  gcongr
```

```
error: unsolved goals
case ha
a b : ℝ
h : a ≤ b
⊢ 0 ≤ a
```

Es correcto: `a ≤ b` no basta para `a² ≤ b²` (con `a = -3` y `b = 1` es falso). Las metas laterales las intenta cerrar `positivity`, y por eso las dos tácticas van juntas.

*Diagrama: **Las dos tácticas nuevas, antes y después.** A la izquierda, `gcongr` sobre `a ^ 2 ≤ b ^ 2` con `h : a ≤ b`: antes, la meta completa; después, la meta principal desaparece (la cierra `h`) y queda la lateral `case ha`, `⊢ 0 ≤ a`, con borde de guiones. A la derecha, `positivity` sobre `0 < (n : ℝ) ^ 2 + 1`: antes la meta, después «No quedan metas». Flechas naranja marcan cada táctica.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-4))

### Una cota completa: la suma de límites

Con las herramientas juntas se demuestra que el límite de una suma es la suma de los límites. La clave es usar $\varepsilon/2$ en cada sumando.

```
theorem tiende_suma {a b : ℕ → ℝ} {L M : ℝ} (ha : TiendeA a L) (hb : TiendeA b M) :
    TiendeA (fun n ↦ a n + b n) (L + M) := by
  intro ε hε
  obtain ⟨N₁, h₁⟩ := ha (ε / 2) (by positivity)
  obtain ⟨N₂, h₂⟩ := hb (ε / 2) (by positivity)
  refine ⟨max N₁ N₂, fun n hn ↦ ?_⟩
  have h1 := h₁ n (le_trans (le_max_left _ _) hn)
  have h2 := h₂ n (le_trans (le_max_right _ _) hn)
  calc |a n + b n - (L + M)| = |(a n - L) + (b n - M)| := by congr 1; ring
    _ ≤ |a n - L| + |b n - M| := abs_add_le _ _
    _ < ε / 2 + ε / 2 := by gcongr
    _ = ε := by ring
```

La cadena `calc` (el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)) escribe cada paso con su justificación: `ring` para el álgebra, `abs_add_le` para la triangular, `gcongr` para sumar dos desigualdades estrictas (encuentra `h1` y `h2` solo) y otra vez `ring`.

## Filtros: qué quiere decir «a partir de cierto momento»

`TiendeA` sirve para sucesiones, pero «límite» aparece en muchos otros lugares: una función que se acerca a un punto, una que crece sin tope, la integral de una cola. En papel, cada uno tiene su definición con su combinación de ε, δ, N y M. Mathlib encuentra **lo que tienen en común** y lo escribe una vez.

Lo común es «a partir de cierto momento». En `TiendeA`, la condición `|a n - L| < ε` no se pide para todo `n`, sino **para casi todos**: todos desde un `N`. En una función que tiende a un punto, se pide **cerca del punto**. Un **filtro** (*filter*) es la colección de los conjuntos que cuentan como «casi todo»:

> **Imagínalo así.** Un club con tres reglas de admisión. Los socios son conjuntos, y entra el que «contiene casi todo». (1) El universo entero entra. (2) Si un conjunto entra, todo conjunto mayor también. (3) Si dos entran, su intersección también (lo que tienen en común sigue siendo casi todo).

Esas son, en Lean, las tres reglas de la estructura `Filter` (salida real de `#print Filter`, sin los campos de construcción):

```
structure Filter.{u_1} (α : Type u_1) : Type u_1
fields:
  Filter.sets : Set (Set α)
  Filter.univ_sets : Set.univ ∈ self.sets
  Filter.sets_of_superset : ∀ {x y : Set α}, x ∈ self.sets → x ⊆ y → y ∈ self.sets
  Filter.inter_sets : ∀ {x y : Set α}, x ∈ self.sets → y ∈ self.sets → x ∩ y ∈ self.sets
```

Los dos filtros que importan en este capítulo:

- **`Filter.atTop`**, «hacia el infinito». En ℕ, un conjunto está en `atTop` si contiene **todos los naturales desde alguno**: una cola `{n | n ≥ N}`. Es la manera de decir «para n suficientemente grande».
- **`nhds a`**, «cerca de `a`» (*neighbourhood*, vecindad; se escribe también `𝓝 a`). En ℝ, un conjunto está en `nhds a` si contiene un intervalo abierto alrededor de `a`.

Una propiedad que vale en un conjunto del filtro se dice que vale **eventualmente** (*eventually*), y se escribe con una notación especial: `∀ᶠ n in Filter.atTop, p n` (se teclea `\forall\^f`). Su definición, salida real de `#print`:

```
protected def Filter.Eventually.{u_1} : {α : Type u_1} → (α → Prop) → Filter α → Prop :=
fun {α} p f => {x | p x} ∈ f
```

Es decir, `∀ᶠ x in f, p x` dice que el conjunto de los `x` que cumplen `p` es de los «casi todo». Para `atTop` y para `nhds`, el teorema los baja a lo conocido:

```
example : ∀ᶠ n : ℕ in Filter.atTop, 100 < n := by
  rw [Filter.eventually_atTop]
  exact ⟨101, fun n hn ↦ by omega⟩

example : ∀ᶠ x : ℝ in nhds 0, |x| < 1 := by
  rw [Metric.eventually_nhds_iff]
  exact ⟨1, one_pos, fun y hy ↦ by simpa using hy⟩
```

Los teoremas usados son `Filter.eventually_atTop : (∀ᶠ x in atTop, p x) ↔ ∃ a, ∀ b, a ≤ b → p b` («eventualmente» es «desde alguno») y `Metric.eventually_nhds_iff : (∀ᶠ y in nhds x, p y) ↔ ∃ ε > 0, ∀ ⦃y⦄, dist y x < ε → p y` («cerca» es «a distancia menor que ε»).

Los $\max(N_1, N_2)$ de los días 94 y 97 son la **regla (3)** de los filtros: si una propiedad vale desde $N_1$ y otra desde $N_2$, las dos valen desde el mayor. Con filtros no hay que escribir el máximo, porque la regla está incorporada:

```
example (p q : ℕ → Prop) (hp : ∀ᶠ n in Filter.atTop, p n) (hq : ∀ᶠ n in Filter.atTop, q n) :
    ∀ᶠ n in Filter.atTop, p n ∧ q n := hp.and hq

example (p q : ℕ → Prop) (hp : ∀ᶠ n in Filter.atTop, p n) (hq : ∀ᶠ n in Filter.atTop, q n) :
    ∀ᶠ n in Filter.atTop, p n ∧ q n := by
  filter_upwards [hp, hq] with n h1 h2
  exact ⟨h1, h2⟩
```

El segundo bloque usa `filter_upwards`, que junta hechos «eventuales» para un `n` cualquiera y deja la meta restante. Compárese con la versión a mano, que escribe el máximo:

```
example (p q : ℕ → Prop) (hp : ∀ᶠ n in Filter.atTop, p n) (hq : ∀ᶠ n in Filter.atTop, q n) :
    ∀ᶠ n in Filter.atTop, p n ∧ q n := by
  rw [Filter.eventually_atTop] at hp hq ⊢
  obtain ⟨N₁, h₁⟩ := hp
  obtain ⟨N₂, h₂⟩ := hq
  refine ⟨max N₁ N₂, fun n hn ↦ ⟨h₁ n ?_, h₂ n ?_⟩⟩
  · exact le_trans (le_max_left _ _) hn
  · exact le_trans (le_max_right _ _) hn
```

`hp.and hq` es la versión de una línea de lo que tomó seis. Antes de seguir, el laboratorio: una misma sucesión puede tender a valores distintos según qué conjuntos se declaren «casi todo».

> **Laboratorio interactivo: Un filtro por dentro: elige qué conjuntos son «casi todo» y mira qué límite resulta**
>
> Elige una sucesión y un filtro sobre ℕ: «todos desde un N» (`atTop`), «los pares desde un N», «los impares desde un N» o «los múltiplos de 3 desde un N». Después elige un candidato `L` y una tolerancia ε. El laboratorio dibuja los primeros 40 términos, marca los `n` cuyo término cae dentro de la banda y dice si ese conjunto contiene una cola del filtro, es decir, si «eventualmente» se cumple. Con una tabla de ε cada vez más chicos decide si `Tendsto` vale para ese `L`.
>
> Se comprueban los n hasta 3 000. Cada filtro es «los n de la clase elegida, desde algún N»: la sucesión es la misma, lo que cambia es qué n cuentan. Es una simulación: el Lean verdadero está en las prácticas.
>
> Se usa en la página: https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-lab-3

La sucesión $(-1)^n$ no tiene límite con `atTop`, y sin embargo, si «casi todo» solo cuenta lo que pasa en los pares, tiende a 1. El filtro es lo que el límite pregunta; la sucesión es la misma.

*Diagrama: **Un filtro es una colección de conjuntos «casi todo».** Cinco rectas de los naturales. La primera, todo ℕ (regla 1); después una cola `n ≥ N₁` y otra `n ≥ N₂`; en la cuarta, su intersección `n ≥ max N₁ N₂`, que sigue siendo una cola (regla 3). En la quinta, un conjunto que contiene a la cola y es mayor (regla 2). A un lado, `nhds a` en ℝ: un intervalo abierto alrededor de `a`, y otro más chico: la intersección también es un entorno.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-5))

## Tendsto: un solo límite para sucesiones, puntos e infinito

Con filtros, la definición de límite cabe en una línea. Se dice que `f` tiende de un filtro `l₁` a otro `l₂` cuando **la preimagen (*preimage*) de cada conjunto «casi todo» de la llegada es «casi todo» en la partida**:

```
def Filter.Tendsto.{u_1, u_2} : {α : Type u_1} → {β : Type u_2} → (α → β) → Filter α → Filter β → Prop :=
fun {α} {β} f l₁ l₂ => Filter.map f l₁ ≤ l₂
```

Esa es la salida real de `#print Filter.Tendsto`. `Filter.map f l₁` es «el filtro de los conjuntos cuya preimagen está en `l₁`», y `≤` entre filtros es «tener más conjuntos». Con `Filter.tendsto_def : Tendsto f l₁ l₂ ↔ ∀ s ∈ l₂, f ⁻¹' s ∈ l₁` queda legible: **para cada conjunto `s` que es «casi todo» en la llegada, los puntos que `f` manda a `s` son «casi todo» en la partida**.

*Diagrama: **`Tendsto f l₁ l₂`.** Arriba, el esquema general: un conjunto `V` de la llegada (en el filtro `l₂`) y su preimagen `f ⁻¹' V`, que tiene que estar en el filtro `l₁` de la partida. Abajo, los tres casos de este capítulo en tres tarjetas: sucesión (`atTop` en ℕ y `nhds L`), punto (`nhds a` y `nhds L`) e infinito (`atTop` en ℝ y `nhds L`). La definición es la misma; cambian solo los dos filtros.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-6))

Los tres casos, con el mismo `Tendsto` y una propiedad de Mathlib cada uno. Los nombres se comprobaron con `#check`:

```
-- una sucesión: n → ∞
example : Filter.Tendsto (fun n : ℕ ↦ 1 / ((n : ℝ) + 1)) Filter.atTop (nhds 0) :=
  tendsto_one_div_add_atTop_nhds_zero_nat

-- una función en un punto: x → 3
example : Filter.Tendsto (fun x : ℝ ↦ 2 * x + 1) (nhds 3) (nhds 7) := by
  have h : ContinuousAt (fun x : ℝ ↦ 2 * x + 1) 3 := by fun_prop
  have e : (2 : ℝ) * 3 + 1 = 7 := by norm_num
  rw [← e]
  exact h

-- una función en el infinito: x → ∞
example : Filter.Tendsto (fun x : ℝ ↦ x⁻¹) Filter.atTop (nhds 0) := tendsto_inv_atTop_zero
```

En el primero y el tercero la partida es `Filter.atTop` (en ℕ y en ℝ: «para `x` suficientemente grande»). En el segundo la partida es `nhds 3`, el filtro de los intervalos alrededor de 3: la continuidad de `2 * x + 1` en 3 (`ContinuousAt`, la sección 7) da el límite `2 * 3 + 1`, y `rw [← e]` lo escribe como 7. La llegada es siempre `nhds` del valor al que se acerca. Si la partida es `atTop` y `a : ℕ → ℝ`, `Filter.Tendsto a Filter.atTop (nhds L)` **es** la definición de `TiendeA` (lo demuestra la sección siguiente).

> **Laboratorio interactivo: Un límite, tres dibujos: sucesión, punto e infinito con la misma definición**
>
> Cambia entre las tres pestañas y elige una función. En cada una hay una tolerancia ε (la banda alrededor de `L`) y una **ventana** de la partida: «desde N» en la sucesión, «a distancia menor que δ del punto» en el punto, «desde M» en el infinito. Mueve la ventana y mira si todos los puntos que caen en ella quedan dentro de la banda. El botón «Mejor ventana» busca la mayor que funciona. La lectura repite, con tus valores, la frase de `Tendsto`: el conjunto donde `f` está en la banda contiene una ventana del filtro. En la pestaña del punto, con la casilla «Contar también el punto a» sin marcar la ventana deja fuera a `a` y el filtro es `𝓝[≠] a` (el de los límites de siempre); marcada, es `nhds a`. Con `(x² − 4)/(x − 2)`, `Tendsto f (𝓝 2) (𝓝 4)` es falso en Lean porque `f 2 = 0`; el límite usual es con `𝓝[≠] 2` (se comprobó compilando los dos).
>
> Las tres pestañas son la misma definición con filtros distintos de partida: `atTop` en ℕ, `𝓝[≠] a` (o `nhds a`, si marcas la casilla) y `atTop` en ℝ. Es una simulación: se prueban miles de puntos de la ventana, no todos; el Lean verdadero está en las prácticas.
>
> Se usa en la página: https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-lab-4

La ventaja aparece al usar el límite: los teoremas generales (la suma `Filter.Tendsto.add`, la composición `Filter.Tendsto.comp`, la unicidad, el emparedado) valen para los tres casos. Con ε, N, δ y M se demostrarían tres veces; con filtros, una.

## Pasar de la versión con ε a la de Mathlib y volver

La equivalencia entre la definición escrita a mano y la de Mathlib es un teorema, y se demuestra en dos líneas:

```
theorem tiendeA_iff (a : ℕ → ℝ) (L : ℝ) :
    TiendeA a L ↔ Filter.Tendsto a Filter.atTop (nhds L) := by
  rw [Metric.tendsto_atTop]
  simp [TiendeA, Real.dist_eq]
```

`Metric.tendsto_atTop` dice que, en un espacio con distancia, `Tendsto u atTop (nhds a)` equivale a la frase de ε y N con `dist (u n) a` en lugar de `|u n - a|`. Después de la primera línea, el estado es:

```
a : ℕ → ℝ
L : ℝ
⊢ TiendeA a L ↔ ∀ ε > 0, ∃ N, ∀ n ≥ N, dist (a n) L < ε
```

y `simp [TiendeA, Real.dist_eq]` despliega `TiendeA` y reemplaza `dist x y` por `|x - y|` (`Real.dist_eq`), con lo cual las dos frases son idénticas y `simp` cierra con `Iff.rfl`. `Metric.tendsto_nhds` hace lo mismo para cualquier filtro de partida: `Tendsto u f (nhds a) ↔ ∀ ε > 0, ∀ᶠ x in f, dist (u x) a < ε`. Y la frase de `TiendeA` también se escribe con `∀ᶠ`:

```
theorem tiende_eventually (a : ℕ → ℝ) (L : ℝ) :
    TiendeA a L ↔ ∀ ε > 0, ∀ᶠ n in Filter.atTop, |a n - L| < ε := by
  unfold TiendeA
  simp_rw [Filter.eventually_atTop]
```

Con la equivalencia, los días 94 y 97 salen de los teoremas generales de Mathlib. El del límite único es `tendsto_nhds_unique`, que funciona en cualquier espacio de Hausdorff (donde dos puntos distintos se separan con entornos disjuntos) y para cualquier filtro «propio» (`NeBot`: el vacío no es un conjunto de «casi todo»; `atTop` lo cumple). El del emparedado es `tendsto_of_tendsto_of_tendsto_of_le_of_le`. Sus tipos reales:

```
@tendsto_nhds_unique : ∀ {X : Type u_1} {Y : Type u_2} [inst : TopologicalSpace X] [T2Space X] {f : Y → X}
  {l : Filter Y} {a b : X} [l.NeBot], Filter.Tendsto f l (nhds a) → Filter.Tendsto f l (nhds b) → a = b
@tendsto_of_tendsto_of_tendsto_of_le_of_le : ∀ {α : Type u_1} {β : Type u_2} [ts : TopologicalSpace α]
  [inst : Preorder α] [OrderTopology α] {f g h : β → α} {b : Filter β} {a : α},
  Filter.Tendsto g b (nhds a) → Filter.Tendsto h b (nhds a) → g ≤ f → f ≤ h → Filter.Tendsto f b (nhds a)
```

```
theorem dia094_mathlib {a : ℕ → ℝ} {L M : ℝ} (hL : TiendeA a L) (hM : TiendeA a M) : L = M :=
  tendsto_nhds_unique ((tiendeA_iff a L).mp hL) ((tiendeA_iff a M).mp hM)
```

El día 97 con Mathlib es:

```
theorem dia097_mathlib {a b c : ℕ → ℝ} {L : ℝ} (ha : TiendeA a L) (hc : TiendeA c L)
    (hab : ∀ n, a n ≤ b n) (hbc : ∀ n, b n ≤ c n) : TiendeA b L :=
  (tiendeA_iff b L).mpr
    (tendsto_of_tendsto_of_tendsto_of_le_of_le ((tiendeA_iff a L).mp ha)
      ((tiendeA_iff c L).mp hc) hab hbc)
```

Las funciones se comparan con `≤` y en Lean `a ≤ b` entre funciones significa «para todo `n`, `a n ≤ b n`», que es justo lo que dan `hab` y `hbc`.

*Diagrama: **De ε a Mathlib y de vuelta.** Un flujo con cuatro cajas. «Tengo `TiendeA a L`» pasa por `(tiendeA_iff a L).mp` a «`Tendsto a atTop (nhds L)`», donde viven los teoremas generales (`tendsto_nhds_unique`, `Tendsto.add`, el emparedado). El resultado vuelve con `(tiendeA_iff …).mpr`. Debajo, la prueba de la equivalencia en dos líneas: `rw [Metric.tendsto_atTop]` y `simp [TiendeA, Real.dist_eq]`.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-7))

Contar líneas deja la lección. El límite único a mano con ε ocupa 15 líneas y el emparedado 12; con filtros ocupan 2 y 5, más la equivalencia de 4 líneas que se escribe **una sola vez**. Y los teoremas de Mathlib valen en cualquier espacio, no solo en ℝ: la versión con ε sirve para entender, la de filtros para trabajar.

### Práctica (en el navegador): Los días 94 y 97 con ε y con filtros

Abre el editor en línea de Lean, https://live.lean-lang.org/, y borra lo que traiga. Escribe `import Mathlib` en la primera línea y debajo pega el código: trae la definición `TiendeA` y la equivalencia `tiendeA_iff` ya resueltas, y tres huecos (`sorry`) que debes llenar. Primero demuestra con ε (como en las secciones anteriores); después usa la equivalencia para llegar a los teoremas de Mathlib. Después de cada línea pon el cursor al final y mira el panel de metas.

```
def TiendeA (a : ℕ → ℝ) (L : ℝ) : Prop :=
  ∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, |a n - L| < ε

theorem tiendeA_iff (a : ℕ → ℝ) (L : ℝ) :
    TiendeA a L ↔ Filter.Tendsto a Filter.atTop (nhds L) := by
  rw [Metric.tendsto_atTop]
  simp [TiendeA, Real.dist_eq]

theorem dia094_limite_unico {a : ℕ → ℝ} {L M : ℝ} (hL : TiendeA a L) (hM : TiendeA a M) :
    L = M := by
  sorry

theorem dia097_emparedado {a b c : ℕ → ℝ} {L : ℝ} (ha : TiendeA a L) (hc : TiendeA c L)
    (hab : ∀ n, a n ≤ b n) (hbc : ∀ n, b n ≤ c n) : TiendeA b L := by
  sorry

theorem dia094_filtros {a : ℕ → ℝ} {L M : ℝ} (hL : TiendeA a L) (hM : TiendeA a M) : L = M := by
  sorry
```

Orientación: en los dos primeros usa `intro ε hε`, `obtain` y `max N₁ N₂` (o `by_contra` y ε = |L − M|/2); el tercero es una línea con `tendsto_nhds_unique`. Si no recuerdas un nombre, escribe `exact?` en lugar del `sorry`.

**Qué observar:** las versiones con ε tienen cada una más de diez líneas, con un `max` y una cuenta con valores absolutos; la de filtros tiene una sola línea y ninguna ε. En el panel, la meta de la de ε es `∃ N, ∀ n ≥ N, …`; la de filtros es `Filter.Tendsto …` y no muestra ningún `N`.

**Solución**

```
def TiendeA (a : ℕ → ℝ) (L : ℝ) : Prop :=
  ∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, |a n - L| < ε

theorem tiendeA_iff (a : ℕ → ℝ) (L : ℝ) :
    TiendeA a L ↔ Filter.Tendsto a Filter.atTop (nhds L) := by
  rw [Metric.tendsto_atTop]
  simp [TiendeA, Real.dist_eq]

theorem dia094_limite_unico {a : ℕ → ℝ} {L M : ℝ} (hL : TiendeA a L) (hM : TiendeA a M) :
    L = M := by
  by_contra hne
  have hpos : 0 < |L - M| / 2 := by
    have : L - M ≠ 0 := sub_ne_zero.mpr hne
    positivity
  obtain ⟨N₁, h₁⟩ := hL (|L - M| / 2) hpos
  obtain ⟨N₂, h₂⟩ := hM (|L - M| / 2) hpos
  have h1 := h₁ (max N₁ N₂) (le_max_left _ _)
  have h2 := h₂ (max N₁ N₂) (le_max_right _ _)
  have h3 : |L - M| ≤ |L - a (max N₁ N₂)| + |a (max N₁ N₂) - M| := by
    have := abs_add_le (L - a (max N₁ N₂)) (a (max N₁ N₂) - M)
    simpa using this
  have h4 : |L - a (max N₁ N₂)| = |a (max N₁ N₂) - L| := abs_sub_comm _ _
  linarith

theorem dia097_emparedado {a b c : ℕ → ℝ} {L : ℝ} (ha : TiendeA a L) (hc : TiendeA c L)
    (hab : ∀ n, a n ≤ b n) (hbc : ∀ n, b n ≤ c n) : TiendeA b L := by
  intro ε hε
  obtain ⟨N₁, h₁⟩ := ha ε hε
  obtain ⟨N₂, h₂⟩ := hc ε hε
  refine ⟨max N₁ N₂, fun n hn ↦ ?_⟩
  have h1 := h₁ n (le_trans (le_max_left _ _) hn)
  have h2 := h₂ n (le_trans (le_max_right _ _) hn)
  rw [abs_sub_lt_iff] at h1 h2 ⊢
  have := hab n
  have := hbc n
  constructor <;> linarith [h1.1, h1.2, h2.1, h2.2]

theorem dia094_filtros {a : ℕ → ℝ} {L M : ℝ} (hL : TiendeA a L) (hM : TiendeA a M) : L = M :=
  tendsto_nhds_unique ((tiendeA_iff a L).mp hL) ((tiendeA_iff a M).mp hM)
```

## Continuidad y derivada en Mathlib

El análisis en papel de la continuidad y de la derivada está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/05-continuidad.html) ([derivada](https://aaramirez.github.io/mate-analisis-real/07-derivada.html)). En Lean, las dos son un `Tendsto` más.

**Continuidad.** `ContinuousAt f a` («`f` es continua en `a`») se define como `Tendsto f (nhds a) (nhds (f a))`: el límite en `a` es el valor en `a`. Es una igualdad por definición:

```
example (f : ℝ → ℝ) (a : ℝ) : ContinuousAt f a ↔ Filter.Tendsto f (nhds a) (nhds (f a)) := Iff.rfl
```

La versión con ε y δ es un teorema de Mathlib, `Metric.continuousAt_iff : ContinuousAt f a ↔ ∀ ε > 0, ∃ δ > 0, ∀ ⦃x⦄, dist x a < δ → dist (f x) (f a) < ε`. `Continuous f` (continua en todo punto) se escribe sin `a` y Mathlib trae una táctica para demostrarla: `fun_prop`, que descompone la función en piezas continuas (suma, producto, composición, potencias).

```
example : Continuous (fun x : ℝ ↦ x ^ 2 + 3 * x) := by fun_prop
```

**Derivada.** Hay dos nombres y la diferencia importa. `HasDerivAt f f' x` es la **proposición** «`f` es derivable en `x` y su derivada es `f'`»; `deriv f x` es una **función** que devuelve «la derivada de `f` en `x`». Como `deriv` es una función total, vuelve a aparecer el valor basura de la primera sección: si `f` **no** es derivable en `x`, `deriv f x` vale `0`. (`deriv_zero_of_not_differentiableAt : ¬DifferentiableAt 𝕜 f x → deriv f x = 0`.) Por eso un enunciado sobre `deriv` se acompaña de la hipótesis de derivabilidad o se escribe con `HasDerivAt`. Un ejemplo: la derivada de $x^3$ en $2$ es $3 \cdot 2^2 = 12$.

```
example : HasDerivAt (fun x : ℝ ↦ x ^ 3) 12 2 := by
  have h := hasDerivAt_pow 3 (2 : ℝ)
  norm_num at h
  exact h

example : deriv (fun x : ℝ ↦ x ^ 3) 2 = 12 := by
  have h : HasDerivAt (fun x : ℝ ↦ x ^ 3) 12 2 := by
    have h := hasDerivAt_pow 3 (2 : ℝ)
    norm_num at h
    exact h
  exact h.deriv
```

`hasDerivAt_pow : HasDerivAt (fun x => x ^ n) (↑n * x ^ (n - 1)) x` es la regla general; en `x = 2` y `n = 3` da `↑3 * 2 ^ (3 - 1)`, que `norm_num` calcula como `12`. El segundo bloque usa `HasDerivAt.deriv : HasDerivAt f f' x → deriv f x = f'`, que va del hecho a la función.

La derivada es, de nuevo, un límite con filtros: el del cociente de diferencias **cerca de `x` pero sin tocar `x`** (el filtro `nhdsWithin x {x}ᶜ`, `𝓝[≠] x`). Mathlib lo trae como teorema, y de ahí sale que derivable implica continua:

```
#check @hasDerivAt_iff_tendsto_slope
#check @HasDerivAt.continuousAt
```

```
@hasDerivAt_iff_tendsto_slope : ∀ {𝕜 : Type u_1} [inst : NontriviallyNormedField 𝕜] {F : Type u_2}
  [inst_1 : NormedAddCommGroup F] [inst_2 : NormedSpace 𝕜 F] {f : 𝕜 → F} {f' : F} {x : 𝕜},
  HasDerivAt f f' x ↔ Filter.Tendsto (slope f x) (nhdsWithin x {x}ᶜ) (nhds f')
@HasDerivAt.continuousAt : ∀ {𝕜 : Type u_1} [inst : NontriviallyNormedField 𝕜] {F : Type u_2}
  [inst_1 : NormedAddCommGroup F] [inst_2 : NormedSpace 𝕜 F] {f : 𝕜 → F} {f' : F} {x : 𝕜},
  HasDerivAt f f' x → ContinuousAt f x
```

*Diagrama: **Todo es un `Tendsto`.** Una columna de cuatro cajas: sucesión que converge (`Tendsto a atTop (nhds L)`), función continua en un punto (`ContinuousAt f a`, por definición `Tendsto f (nhds a) (nhds (f a))`), función derivable (`HasDerivAt f f' x`, que equivale a `Tendsto (slope f x) (𝓝[≠] x) (nhds f')`) y la propia `Tendsto`, con `map` de filtros. Flechas rotuladas «por definición» y «teorema». A la derecha, para cada caja, el par de filtros.* ([ver el diagrama](https://aaramirez.github.io/lean/10-limites-y-analisis.html#10-diagrama-8))

> **En la práctica.** **Dónde vive la idea.** Los límites de sucesiones y de funciones, la continuidad, la derivada y «casi en todas partes» en teoría de la medida (el [cap. 11](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html)) se escriben en Mathlib con filtros. Un enunciado nuevo sobre límites casi siempre se escribe con `Filter.Tendsto` y no con ε y N: hereda, sin demostrarlos, la suma, el producto, la composición y la unicidad. La versión con ε y N queda para enseñar y para cuando se quiere una cota explícita de `N`. En la [documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) se busca `Filter.Tendsto` para ver los teoremas disponibles.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Demuestra que una sucesión constante tiende a su valor: `TiendeA (fun _ ↦ c) c`.

**Pista.** Dado `ε`, cualquier `N` sirve, por ejemplo `0`. Lo que queda es `|c - c| < ε`; `simpa using hε` lo cierra.

**Solución**

```
theorem const_tiende (c : ℝ) : TiendeA (fun _ ↦ c) c := by
  intro ε hε
  exact ⟨0, fun n _ ↦ by simpa using hε⟩
```

**Ejercicio 10.2** ★☆☆. Demuestra con `positivity` que `0 < x ^ 2 + 1` para todo `x : ℝ`, y explica por qué no hace falta ninguna hipótesis sobre `x`, a diferencia de `0 < x ^ 2`.

**Pista.** Un cuadrado es no negativo, y sumarle 1 lo hace estrictamente positivo; `positivity` ve las dos cosas.

**Solución**

```
theorem cuadrado_mas_uno : ∀ x : ℝ, 0 < x ^ 2 + 1 := by
  intro x
  positivity
```

Un cuadrado vale al menos 0, y la suma de algo no negativo y de algo positivo es positiva. En `0 < x ^ 2` falta ese 1 que rompe el empate cuando `x = 0`.

**Ejercicio 10.3** ★★☆. Demuestra que si `a n → L` entonces `2 * a n → 2 * L`, con ε.

**Pista.** Usa ε/2 con la hipótesis. La igualdad `|2 * a n - 2 * L| = 2 * |a n - L|` sale de `mul_sub` y `abs_mul`.

**Solución**

```
theorem doble_tiende {a : ℕ → ℝ} {L : ℝ} (ha : TiendeA a L) :
    TiendeA (fun n ↦ 2 * a n) (2 * L) := by
  intro ε hε
  obtain ⟨N, h⟩ := ha (ε / 2) (by positivity)
  refine ⟨N, fun n hn ↦ ?_⟩
  have h2 := h n hn
  calc |2 * a n - 2 * L| = 2 * |a n - L| := by rw [← mul_sub, abs_mul]; norm_num
    _ < 2 * (ε / 2) := by gcongr
    _ = ε := by ring
```

**Ejercicio 10.4** ★★☆. Con los teoremas de Mathlib, demuestra que `1 / (n + 1) + 1` tiende a `1`, sin escribir ε.

**Pista**

`tendsto_one_div_add_atTop_nhds_zero_nat` ya dice que `1 / (n + 1)` tiende a 0, y `Filter.Tendsto.add_const` suma una constante al límite.

**Solución**

```
example : Filter.Tendsto (fun n : ℕ ↦ 1 / ((n : ℝ) + 1) + 1) Filter.atTop (nhds 1) := by
  simpa using tendsto_one_div_add_atTop_nhds_zero_nat.add_const (1 : ℝ)
```

El límite que sale es `0 + 1`; `simpa` lo simplifica a `1`.

## Con la IA

### Prompt para la IA: Convierte mi demostración con ε

```
Voy a pegarte una demostración de un límite con ε y N en Lean. Reescríbela con `Filter.Tendsto` y los teoremas de Mathlib, sin `sorry`, y dime qué líneas desaparecen.
```

### Prompt para la IA: Revisa mi definición de límite

```
Escribí `def MiLimite (a : ℕ → ℝ) (L : ℝ) : Prop := ∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, |a n - L| ≤ ε`. ¿Sigue siendo equivalente a `Tendsto a atTop (nhds L)`? No me des la respuesta: pídeme que la demuestre en Lean y revisa tú el resultado con `#print axioms`.
```

## La idea clave

La definición de límite con ε y N se escribe en Lean tal cual y se demuestra con las tácticas de siempre: `intro ε hε`, un `N`, `max` para juntar condiciones y `linarith`, `positivity` y `gcongr` para las cuentas. Mathlib la generaliza: un **filtro** es la lista de los conjuntos que cuentan como «casi todo» (`atTop`, «desde cierto momento»; `nhds a`, «cerca de `a`»), y `Filter.Tendsto f l₁ l₂` dice que la preimagen de lo «casi todo» de la llegada es «casi todo» en la partida. Con eso, sucesiones, puntos, infinito, continuidad y derivada son el mismo límite. **Un filtro dice qué cuenta como «casi todo», y con eso todos los límites son el mismo.**

## Pruébate

### Pruébate

- **¿Qué devuelve `sSup (∅ : Set ℝ)` y por qué?**
  Respuesta: `0`, un valor basura: `sSup` es una función total y Lean tiene que dar un número aunque en papel el supremo no exista.
- **¿Cómo queda la meta de una demostración de `TiendeA a L` tras `intro ε hε`?**
  Respuesta: `∃ N, ∀ n ≥ N, |a n - L| < ε`; se entrega `⟨N, fun n hn ↦ …⟩`.
- **¿Por qué el día 94 toma `max N₁ N₂`, y qué regla de los filtros lo reemplaza?**
  Respuesta: Porque las dos condiciones deben valer a la vez y cada una vale desde su momento; en filtros lo da la regla (3), la intersección.
- **¿Qué puede probar `positivity` y qué no?**
  Respuesta: Metas `0 < e` y `0 ≤ e` por el signo de cada pieza; `0 < x ^ 2` falla porque `x` puede ser 0.
- **¿Qué es un filtro, con las tres reglas?**
  Respuesta: Una colección de conjuntos que contiene al universo y es cerrada hacia arriba y por intersecciones.
- **¿Qué dice `Filter.Tendsto f l₁ l₂` con la definición de `map`?**
  Respuesta: Que `Filter.map f l₁ ≤ l₂`: para cada conjunto `s` de `l₂`, la preimagen `f ⁻¹' s` está en `l₁`.
- **¿Qué vale `deriv f x` si `f` no es derivable en `x`?**
  Respuesta: `0`, otro valor basura.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **ultrafiltro** y por qué, con uno, toda sucesión acotada de reales tiene límite?
   Pista: busca «ultrafilter» y `Ultrafilter` en la documentación de Mathlib.
2. ¿Qué más hace falta, además de ser Hausdorff, para que un espacio sea **regular** o **normal**, y para qué sirven?
   Pista: busca `RegularSpace`, `NormalSpace` y «separation axioms».
3. ¿Cómo se construyen los reales a partir de las sucesiones de Cauchy y en qué se diferencian de las cortaduras de Dedekind?
   Pista: busca «Cauchy sequences real numbers construction» y «Dedekind cut».

## Para saber más

### Para saber más

- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · su capítulo de análisis desarrolla límites, continuidad y filtros con Mathlib, en inglés
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) · el libro oficial, para las tácticas y el sistema de tipos, en inglés
- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · busca Filter.Tendsto, Metric.tendsto_atTop y HasDerivAt, en inglés
- [Loogle](https://loogle.lean-lang.org/) · busca teoremas por la forma del enunciado (por ejemplo Filter.Tendsto _ _ (nhds _) → _ = _), en inglés
- [Editor en línea de Lean](https://live.lean-lang.org/) · gratuito, sin registro y con Mathlib, en inglés
- [Lista de 100 teoremas formalizados](https://leanprover-community.github.io/100.html) · qué resultados clásicos están en Mathlib, en inglés
- [Foro de la comunidad (Zulip)](https://leanprover.zulipchat.com/) · donde se resuelven dudas de la comunidad, en inglés

---

# Medida y probabilidad en Mathlib

*La probabilidad que se estudia en el tomo 1 de 365 demostraciones (espacios, variables, esperanza, independencia, martingalas) ya está escrita en Mathlib, con una diferencia: no omite ninguna hipótesis. Este capítulo lee esa biblioteca: espacios medibles y medidas como estructuras y clases, funciones medibles y la táctica measurability, «casi en todas partes» como un filtro, las dos integrales, variables aleatorias, núcleos de Markov, esperanza condicional y martingalas. La demostración del día es la desigualdad de Markov, en papel y en Lean.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/11-medida-y-probabilidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una demostración corta, en papel. Es la desigualdad de Markov, del día 220 de *365 demostraciones*: si una cantidad nunca es negativa, no puede ser grande con mucha frecuencia.

**Teorema 11.1** (desigualdad de Markov (día 220)). Sea $(\Omega,\mathcal F,\mu)$ un espacio de medida, $f\ge 0$ una función medible y $a>0$. Entonces

$$
a\cdot \mu\bigl(\{f\ge a\}\bigr)\ \le\ \int f\,d\mu .\tag{11.1}
$$

Si $\mu=P$ es una probabilidad y $f=X$ una variable aleatoria, es $P(X\ge a)\le \mathbb E[X]/a$.

**Demostración · [Teorema 11.1](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#lean11-markov).** Sea $A=\{f\ge a\}$ y $\mathbf 1_A$ su **indicador** (*indicator function*: vale 1 en $A$ y 0 fuera). En cada punto, $f\ge a\cdot\mathbf 1_A$: dentro de $A$ vale $f\ge a$, y fuera de $A$ el lado derecho es $0\le f$. La integral es monótona, así que $\int f\,d\mu\ge\int a\mathbf 1_A\,d\mu = a\,\mu(A)$. $\blacksquare$

∎

Los dos pasos de la prueba, «la integral es monótona» y «$\int a\mathbf 1_A=a\mu(A)$», suponen que $A$ **es medible**. El papel lo calla; Lean lo escribe.

> **Imagínalo así.** Una balanza de precisión. Un **espacio de medida** es una bolsa de resultados (el conjunto $\Omega$), una lista de las preguntas que la balanza sabe responder (los conjuntos **medibles**) y la balanza misma (la **medida**), que da un peso a cada pregunta permitida. Una **probabilidad** es una balanza calibrada para que la bolsa entera pese 1. La balanza no promete nada sobre las preguntas que no están en la lista, y por eso Lean exige que digas, cada vez, que la tuya sí está.

**Observación 11.2** (La galería). **Día 220** (Markov) y **día 80** (Chebyshev) de [365 demostraciones, tomo 1](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), como `dia220_markov` y `dia080_chebyshev`; de paso, el día 71 (`dia071_complemento`) y el día 77 (`dia077_lineal`). Los colores de las figuras siguen la leyenda del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html).

La teoría en papel es de otros cursos: [σ-álgebras](https://aaramirez.github.io/medida/02-sigma-algebras.html), [medidas](https://aaramirez.github.io/medida/03-medidas.html), [funciones medibles](https://aaramirez.github.io/medida/05-funciones-medibles.html), [la integral de Lebesgue](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html), [los teoremas de convergencia](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html), [variables aleatorias](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) y [esperanza](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html). Aquí solo importa lo que cambia al escribirlas en Lean. Todo el código se verificó con Lean 4.37.1 y Mathlib v4.37.1, como se dijo en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html); en el editor en línea basta `import Mathlib`.

## Espacios medibles y medidas como estructuras y clases

En el [cap. 8](https://aaramirez.github.io/lean/08-estructuras-y-clases.html) una estructura reúne datos con propiedades y una clase deja que Lean busque sola la instancia. La medida usa las dos ideas, una dentro de la otra. Estas son las salidas reales de `#check`:

```
open MeasureTheory ProbabilityTheory

#check MeasurableSpace
#check Measure
#check IsProbabilityMeasure
```

```
MeasurableSpace.{u_6} (α : Type u_6) : Type u_6
MeasureTheory.Measure.{u_5} (α : Type u_5) [MeasurableSpace α] : Type u_5
MeasureTheory.IsProbabilityMeasure.{u_1} {α : Type u_1} {m0 : MeasurableSpace α} (μ : Measure α) : Prop
```

La lectura, de adentro hacia afuera:

- `MeasurableSpace α` es una **estructura** con los datos de una **σ-álgebra** (*σ-algebra*): cuáles subconjuntos de `α` son medibles (`MeasurableSet`), y las tres reglas (contiene al vacío, es cerrada por complementos y por uniones numerables). Se usa como **clase**: en `[MeasurableSpace Ω]` el corchete le dice a Lean «hay una σ-álgebra elegida sobre `Ω`; búscala».
- `Measure α` necesita esa clase (`[MeasurableSpace α]` en su tipo). Una **medida** (*measure*) `μ` se usa como una función: `μ s : ℝ≥0∞` es el peso del conjunto `s`. El tipo `ℝ≥0∞` (se lee «reales no negativos con infinito», es `ENNReal`) existe para que el peso pueda ser `∞`.
- `IsProbabilityMeasure μ` es una **clase de proposiciones**: no agrega datos, solo la propiedad `μ univ = 1`. Con ella, `μ` es una **medida de probabilidad** (*probability measure*). Otras clases, `IsFiniteMeasure` y `SigmaFinite`, dicen «pesa algo finito» y «es una unión numerable de conjuntos de peso finito» (**σ-finita**, *σ-finite*).

*Diagrama: **De la σ-álgebra a la probabilidad.** Tres cajas de Mathlib encadenadas: `MeasurableSpace Ω` (la lista de conjuntos medibles), `Measure Ω` (la balanza `μ : Set Ω → ℝ≥0∞`) y las clases sobre una medida: `IsFiniteMeasure`, `IsProbabilityMeasure` (cada una implica la anterior, y Lean encuentra la instancia sola). A la derecha, los dos usos en un teorema: `[MeasurableSpace Ω]` y `[IsProbabilityMeasure μ]` entre corchetes.* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-1))

Un detalle que explica la mitad de las hipótesis del capítulo: `μ s` está definido para **cualquier** conjunto, medible o no, pero las propiedades (como la del complemento) piden `MeasurableSet`.

```
open MeasureTheory ProbabilityTheory

theorem dia071_complemento {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsProbabilityMeasure μ]
    {A : Set Ω} (hA : MeasurableSet A) : μ Aᶜ = 1 - μ A :=
  prob_compl_eq_one_sub hA

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsProbabilityMeasure μ] : IsFiniteMeasure μ :=
  inferInstance
```

Es la primera regla del día 71 ($P(A^c)=1-P(A)$). La resta `1 - μ A` es la de `ℝ≥0∞`, que no baja de 0 (como la de ℕ en el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)), y por eso el enunciado no dice nada de números negativos. El segundo ejemplo muestra una instancia en acción: de `IsProbabilityMeasure` Lean saca `IsFiniteMeasure` sin que lo pidas.

### Un dado y una σ-álgebra, a mano

Un dado justo es una medida sobre `Fin 6`: el peso de cada cara es $1/6$. Se arma con la medida de contar (`Measure.count`) multiplicada por $6^{-1}$:

```
open MeasureTheory ProbabilityTheory
open scoped ENNReal

noncomputable def dado : Measure (Fin 6) := (6 : ℝ≥0∞)⁻¹ • Measure.count

instance : IsProbabilityMeasure dado where
  measure_univ := by
    simp [dado]
    exact ENNReal.inv_mul_cancel (by norm_num) (by norm_num)

example : dado {0, 2, 4} = 1 / 2 := by
  have h : (Measure.count : Measure (Fin 6)) {0, 2, 4} = 3 := by
    rw [Measure.count_apply_finite' (by simp) (by simp)]
    simp
  simp only [dado, smul_apply, h, smul_eq_mul, one_div]
  apply ENNReal.eq_inv_of_mul_eq_one_left
  rw [mul_assoc]
  norm_num
  exact ENNReal.inv_mul_cancel (by norm_num) (by norm_num)
```

`noncomputable` avisa que `dado` no se puede ejecutar como programa. La `instance` enseña a Lean que este dado tiene `μ univ = 1`. El ejemplo prueba que las caras $\{0,2,4\}$ pesan $1/2$: `Measure.count` las cuenta (tres) y el resto es una cuenta en `ℝ≥0∞`.

Una σ-álgebra también se puede **generar** (día 181): `MeasurableSpace.generateFrom 𝒞` es la menor que contiene a `𝒞`. Con una sola pregunta permitida, «¿salió el 0?», el complemento de `{0}` también es medible.

```
open MeasureTheory

example : MeasurableSet[MeasurableSpace.generateFrom {({0} : Set (Fin 3))}] {1, 2} := by
  have h : ({1, 2} : Set (Fin 3)) = ({0} : Set (Fin 3))ᶜ := by
    ext x
    fin_cases x <;> simp
  rw [h]
  exact (MeasurableSpace.measurableSet_generateFrom rfl).compl
```

`MeasurableSet[m] s` dice «`s` es medible **para la σ-álgebra `m`**»; hace falta en cuanto hay dos σ-álgebras sobre el mismo conjunto (esperanza condicional, filtraciones).

## Funciones medibles y la táctica measurability

> **Imagínalo así.** Una cámara y un álbum. Una función `f` es **medible** (*measurable*) si cualquier pregunta que se pueda hacer sobre las fotos («¿cae en esta región?») se puede contestar sobre las escenas originales: el conjunto de escenas cuya foto cae en la región también es una pregunta permitida. Una función no medible mezcla las escenas de manera que el peso de algunas regiones deja de tener sentido.

La definición de `Measurable` es lo que dice la analogía. Salida real de `#print Measurable`:

```
def Measurable.{u_1, u_2} : {α : Type u_1} →
  {β : Type u_2} → [MeasurableSpace α] → [MeasurableSpace β] → (α → β) → Prop :=
fun {α} {β} [MeasurableSpace α] [MeasurableSpace β] f => ∀ ⦃t : Set β⦄, MeasurableSet t → MeasurableSet (f ⁻¹' t)
```

Es una `Prop` sobre una función: la **preimagen** (*preimage*, `f ⁻¹' t`: los puntos que `f` manda a `t`) de un medible es medible. Con esa definición, la composición de medibles es medible **por cómo está escrita**: la preimagen de `g ∘ f` es la preimagen por `f` de la preimagen por `g`.

```
theorem comp_medible {α β γ : Type*} [MeasurableSpace α] [MeasurableSpace β] [MeasurableSpace γ]
    {f : α → β} {g : β → γ} (hf : Measurable f) (hg : Measurable g) : Measurable (g ∘ f) :=
  fun _ hs ↦ hf (hg hs)
```

*Diagrama: **Medible: la preimagen conserva lo medible.** A la izquierda el conjunto `Ω` con las escenas; a la derecha la recta `ℝ`. Una flecha `X` va de uno a otro. Un intervalo `B` de la recta (medible) tiene como preimagen el conjunto `X⁻¹'B` de escenas, también medible. Abajo, la composición: `g ∘ f` tiene preimagen `f⁻¹'(g⁻¹'B)`, y por eso `fun _ hs ↦ hf (hg hs)` basta.* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-2))

Demostrar medibilidad a mano sería tedioso. La táctica `measurability` busca la demostración con las reglas que conoce (constantes, identidad, sumas, productos, composiciones y las hipótesis `Measurable f` o `MeasurableSet s`).

```
example : Measurable (fun x : ℝ ↦ x ^ 2 + 3 * x) := by measurability

example (f g : ℝ → ℝ) (hf : Measurable f) (hg : Measurable g) :
    Measurable (fun x ↦ f x * g x + 1) := by measurability

example {Ω : Type*} [MeasurableSpace Ω] (A : Set Ω) (hA : MeasurableSet A) :
    Measurable (A.indicator fun _ ↦ (1 : ℝ)) := by measurability
```

El primero no usa hipótesis (polinomios sobre ℝ con la σ-álgebra de Borel), el segundo usa `hf` y `hg`, el tercero `hA`. Si falta una hipótesis, la táctica no la inventa. Este bloque falla a propósito, porque `A` no se dice medible:

```
example {Ω : Type*} [MeasurableSpace Ω] (A : Set Ω) :
    Measurable (A.indicator fun _ ↦ (1 : ℝ)) := by measurability
```

```
error: Tactic `aesop` failed, failed to prove the goal after exhaustive search.
Initial goal:
  Ω : Type u_1
  inst✝ : MeasurableSpace Ω
  A : Set Ω
  ⊢ Measurable (A.indicator fun x => 1)
```

Lectura: `measurability` funciona con `aesop` (búsqueda por reglas), y el error lleva su nombre. No dice «falta `MeasurableSet A`»: lo dice la meta que quedó, `Measurable (A.indicator …)`, sin hipótesis sobre `A`. Cuando falla, pregúntate qué conjunto o función no se sabe medible.

*Diagrama: **Cómo demostrar que una función es medible.** Primero, ¿es una combinación de funciones que ya se saben medibles (sumas, productos, composiciones, constantes, continuas)? Entonces `measurability` (o `fun_prop`, la táctica general de «propiedades de funciones» de Mathlib). Si falla, se mira la meta que quedó y se busca la hipótesis que falta. Si la función se define por casos, se usa `Measurable.piecewise` o se escribe como indicador. Si nada sirve, se baja a la definición: `intro s hs` y se calcula la preimagen.* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-3))

Para funciones con valores en `ℝ≥0∞` hay un camino más general, el de la teoría: probar primero para **indicadores**, luego para **sumas** y por último para **límites crecientes**. Mathlib lo guarda como regla de inducción, `Measurable.ennreal_induction`:

```
@Measurable.ennreal_induction : ∀ {α : Type u_1} {mα : MeasurableSpace α} {motive : (α → ℝ≥0∞) → Prop},
  (∀ (c : ℝ≥0∞) ⦃s : Set α⦄, MeasurableSet s → motive (s.indicator fun x => c)) →
    (∀ ⦃f g : α → ℝ≥0∞⦄,
        Disjoint (Function.support f) (Function.support g) →
          Measurable f → Measurable g → motive f → motive g → motive (f + g)) →
      (∀ ⦃f : ℕ → α → ℝ≥0∞⦄,
          (∀ (n : ℕ), Measurable (f n)) → Monotone f → (∀ (n : ℕ), motive (f n)) → motive fun x => ⨆ n, f n x) →
        ∀ ⦃f : α → ℝ≥0∞⦄, Measurable f → motive f
```

Es la inducción del [cap. 6](https://aaramirez.github.io/lean/06-induccion.html) con tres casos: indicador, suma con soportes disjuntos y supremo creciente. Alcanza por el día 203: toda medible $f\ge0$ es límite creciente de **funciones simples** (*simple functions*: toman un número finito de valores; `SimpleFunc.iSup_eapprox_apply`). La suma sale de trozos disjuntos $\{k/2^n\le f<(k+1)/2^n\}$, cada uno con su constante. El laboratorio dibuja esa escalera (la clásica, $\lfloor 2^nf\rfloor/2^n$; la de Mathlib es otra).

> **Laboratorio interactivo: De simples a medibles: mira la escalera que usa la inducción sobre funciones medibles**
>
> Elige una función $f\ge0$ en $[0,1]$ y sube el nivel $n$ de la escalera $\varphi_n=\min(n,\lfloor 2^n f\rfloor/2^n)$. Se dibujan $f$ y los escalones de $\varphi_n$, y se ve que $\varphi_n\le\varphi_{n+1}\le f$. Mueve el punto $x_0$ para leer cuánto valen $f(x_0)$ y los $\varphi_n(x_0)$, y mira la integral de la escalera subir hacia la de $f$. La tabla de abajo marca cuál de los tres pasos de `Measurable.ennreal_induction` se usa en cada tramo: indicador, suma y supremo. El Lean verdadero está en la sección 4.
>
> La escalera de este dibujo es la clásica; la de Mathlib (`SimpleFunc.eapprox`) enumera los racionales y es otra, con el mismo efecto. Dibujo simulado: el enunciado verdadero de la regla es el que se ve en el bloque de arriba.
>
> Se usa en la página: https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-lab-1

## «Casi en todas partes» es un filtro

> **Imagínalo así.** Un examen con una errata en una sola pregunta. «El examen está bien casi en todas partes» quiere decir que las únicas fallas están en un conjunto tan pequeño que la balanza lo pesa en cero. Los conjuntos «grandes» (los que contienen a casi todo) tienen una propiedad cómoda: si dos propiedades valen en casi todas partes, las dos juntas valen en casi todas partes.

En probabilidad se dice «casi seguramente» (*almost surely*) y en medida «casi en todas partes» (*almost everywhere*, c.t.p.). En Lean es la propiedad `∀ᵐ x ∂μ, p x` («para casi todo $x$ según $\mu$, vale $p$»), y se define con un **filtro** del [cap. 10](https://aaramirez.github.io/lean/10-limites-y-analisis.html): `ae μ` es el filtro de los conjuntos cuyo complemento pesa cero, y `∀ᵐ` es «eventualmente» para ese filtro. Salidas reales:

```
open MeasureTheory

#check @ae
#check @ae_iff
#print Filter.Eventually
```

```
@ae : {α : Type u_1} → {F : Type u_2} → [inst : FunLike F (Set α) ℝ≥0∞] → [OuterMeasureClass F α] → F → Filter α
@ae_iff : ∀ {α : Type u_1} {F : Type u_2} [inst : FunLike F (Set α) ℝ≥0∞] [inst_1 : OuterMeasureClass F α] {μ : F}
  {p : α → Prop}, (∀ᵐ (a : α) ∂μ, p a) ↔ μ {a | ¬p a} = 0
protected def Filter.Eventually.{u_1} : {α : Type u_1} → (α → Prop) → Filter α → Prop :=
fun {α} p f => {x | p x} ∈ f
```

`ae_iff` es la definición «operativa»: vale casi en todas partes si el conjunto donde falla pesa cero. Y como es un filtro, se razona con la táctica `filter_upwards` (la del [cap. 10](https://aaramirez.github.io/lean/10-limites-y-analisis.html)): se juntan las propiedades que valen casi en todas partes, se toma un punto donde todas valen y se razona como si fuera un punto cualquiera.

```
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} (f g : Ω → ℝ)
    (h₁ : ∀ᵐ x ∂μ, f x ≤ g x) (h₂ : ∀ᵐ x ∂μ, g x ≤ 3) : ∀ᵐ x ∂μ, f x ≤ 3 := by
  filter_upwards [h₁, h₂] with x a b
  linarith
```

Después de `filter_upwards [h₁, h₂] with x a b`, la meta es `f x ≤ 3`, con `x : Ω`, `a : f x ≤ g x` y `b : g x ≤ 3` en el contexto: un punto «bueno» para las dos hipótesis. `linarith` ([cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)) cierra. Es el mismo razonamiento de papel («salvo un conjunto nulo, en cada punto…»), con el trabajo de juntar los conjuntos nulos hecho por el filtro.

*Diagrama: **`ae μ` como filtro.** Un rectángulo para `Ω`. Dentro, tres conjuntos «grandes»: `{p}`, `{q}` y su intersección `{p ∧ q}`, cada uno con su complemento pesando 0 (borde con guiones). Una flecha rotulada «dos» y otra «numerables» indican que la intersección de dos, y la de una familia **numerable**, sigue siendo grande. Una caja aparte avisa que una familia no numerable puede dejar de serlo.* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-4))

La intersección numerable es lo que da `ae_all_iff` ($\forall n,\ \forall^\mu x\,p$ equivale a $\forall^\mu x\,\forall n\,p$) y **no** vale para familias no numerables.

```
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} (f : ℕ → Ω → ℝ)
    (h : ∀ n, ∀ᵐ x ∂μ, 0 ≤ f n x) : ∀ᵐ x ∂μ, ∀ n, 0 ≤ f n x :=
  ae_all_iff.2 h

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} (f g : Ω → ℝ) (h : f =ᵐ[μ] g) :
    ∫ x, f x ∂μ = ∫ x, g x ∂μ :=
  integral_congr_ae h
```

`f =ᵐ[μ] g` dice «iguales casi en todas partes». El segundo ejemplo es la razón de todo esto: dos funciones que difieren en un conjunto nulo tienen la misma integral. De ahí la medibilidad «casi en todas partes»: `AEMeasurable` es coincidir, c.t.p., con una función medible. `#print AEMeasurable`:

```
def AEMeasurable.{u_1, u_2} : {α : Type u_1} →
  {β : Type u_2} →
    [MeasurableSpace β] → {_m : MeasurableSpace α} → (α → β) → autoParam (Measure α) AEMeasurable._auto_1 → Prop :=
fun {α} {β} [MeasurableSpace β] {_m} f μ => ∃ g, Measurable g ∧ f =ᵐ[μ] g
```

## Dos integrales: con valores en [0, ∞] y la general

Mathlib tiene dos integrales, y casi todos los teoremas de la teoría dicen cuál usan.

- `∫⁻ x, f x ∂μ` (la **integral inferior**, `lintegral`) toma `f : α → ℝ≥0∞` y da un elemento de `ℝ≥0∞`. Está definida para **toda** función (es el supremo de las integrales de las funciones simples que quedan por debajo), nunca falla y puede valer `∞`. Es la de los teoremas de **convergencia monótona** (*monotone convergence*: funciones que crecen) y del **lema de Fatou** (*Fatou's lemma*: la integral del límite inferior no pasa del límite inferior de las integrales).
- `∫ x, f x ∂μ` (la **integral de Bochner**, `integral`) toma `f : α → E`, con `E` un espacio de Banach (por ejemplo `ℝ`), y da un elemento de `E`. Es la integral «con signo», y está definida para **toda** función... pero vale `0` cuando la función no es integrable.

```
@lintegral : {α : Type u_1} → {m : MeasurableSpace α} → Measure α → (α → ℝ≥0∞) → ℝ≥0∞
@integral : {α : Type u_1} →
  {G : Type u_2} → [inst : NormedAddCommGroup G] → [NormedSpace ℝ G] → {x : MeasurableSpace α} → Measure α → (α → G) → G
```

La última frase es una trampa. En el papel, $\int_{\mathbb R}1\,dx$ no existe (vale $\infty$). En Lean:

```
open MeasureTheory
open scoped ENNReal

example : ∫ _ : ℝ, (1 : ℝ) = 0 := by simp [Measure.real]

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) (f : Ω → ℝ) (h : ¬ Integrable f μ) :
    ∫ x, f x ∂μ = 0 := integral_undef h

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsProbabilityMeasure μ] :
    ∫⁻ _, (1 : ℝ≥0∞) ∂μ = 1 := by simp
```

La integral de la constante 1 sobre toda la recta **da 0**: la función no es integrable y `integral_undef` dice que entonces vale 0 por convención. Por eso casi todo teorema sobre `∫` trae `Integrable f μ`; sin ella sería falso. `∫⁻` no tiene ese problema, pero no tiene signo.

*Diagrama: **Las dos integrales.** Dos columnas. `∫⁻` (valores en `ℝ≥0∞`): cualquier función, sin hipótesis de integrabilidad, puede ser `∞`; sus teoremas piden medibilidad (monótona, Fatou). `∫` (valores en un espacio de Banach, como ℝ): hay un valor siempre, pero es 0 si la función no es integrable, así que sus teoremas piden `Integrable` (lineal, dominada). Una flecha las une: `ofReal_integral_eq_lintegral_ofReal`.* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-5))

El puente es `ofReal_integral_eq_lintegral_ofReal`: lo que se demuestra para `∫⁻` baja a la integral con signo.

### Los tres teoremas de convergencia

Los teoremas de paso al límite (días 208, 211 y 212: monótona, Fatou y **convergencia dominada**, *dominated convergence*: si hay una cota integrable y las funciones convergen, las integrales también) tienen hipótesis precisas, y cada una desempeña un papel. Las salidas reales:

```
open MeasureTheory

#check @lintegral_iSup
#check @lintegral_liminf_le
#check @tendsto_integral_of_dominated_convergence
```

```
@lintegral_iSup : ∀ {α : Type u_1} {m : MeasurableSpace α} {μ : Measure α} {f : ℕ → α → ℝ≥0∞},
  (∀ (n : ℕ), Measurable (f n)) → Monotone f → ∫⁻ (a : α), ⨆ n, f n a ∂μ = ⨆ n, ∫⁻ (a : α), f n a ∂μ
@lintegral_liminf_le : ∀ {α : Type u_1} {m : MeasurableSpace α} {μ : Measure α} {ι : Type u_2} {f : ι → α → ℝ≥0∞}
  {u : Filter ι} [u.IsCountablyGenerated],
  (∀ (i : ι), Measurable (f i)) →
    ∫⁻ (a : α), Filter.liminf (fun i => f i a) u ∂μ ≤ Filter.liminf (fun i => ∫⁻ (a : α), f i a ∂μ) u
@tendsto_integral_of_dominated_convergence : ∀ {α : Type u_1} {G : Type u_2} [inst : NormedAddCommGroup G]
  [inst_1 : NormedSpace ℝ G] {m : MeasurableSpace α} {μ : Measure α} {F : ℕ → α → G} {f : α → G} (bound : α → ℝ),
  (∀ (n : ℕ), AEStronglyMeasurable (F n) μ) →
    Integrable bound μ →
      (∀ (n : ℕ), ∀ᵐ (a : α) ∂μ, ‖F n a‖ ≤ bound a) →
        (∀ᵐ (a : α) ∂μ, Filter.Tendsto (fun n => F n a) Filter.atTop (nhds (f a))) →
          Filter.Tendsto (fun n => ∫ (a : α), F n a ∂μ) Filter.atTop (nhds (∫ (a : α), f a ∂μ))
```

El de la convergencia dominada (día 212) tiene **cuatro** hipótesis: que cada $F_n$ sea medible (`AEStronglyMeasurable`, la versión «casi en todas partes»), que haya una función `bound` integrable (`Integrable bound μ`), que $\|F_n\|\le$ `bound` casi en todas partes, y que $F_n$ converja casi en todas partes. Quitar una cualquiera y el teorema es falso, pero cuál falla en cada caso es una pregunta que conviene hacerse **antes** de mirar la respuesta. En el laboratorio hay tres opciones, porque «cota» agrupa dos hipótesis (que `bound` sea integrable y que $\|F_n\|\le$ `bound`): cada sucesión rompe una de las tres (o ninguna); elige cuál antes de ver las integrales.

> **Laboratorio interactivo: ¿Qué hipótesis falta? Quita una condición de convergencia dominada y mira el contraejemplo**
>
> Cada ronda trae una sucesión de funciones $f_n$ sobre un espacio con una medida, con su fórmula y su dibujo (mueve $n$ para verla cambiar). Se afirma que $\int f_n\to\int f$, donde $f$ es el límite puntual. Tu trabajo: decir qué hipótesis del teorema de convergencia dominada **no** se cumple (que $f_n$ sean medibles, que converjan casi en todas partes, que haya una cota **integrable** común, opción que agrupa dos hipótesis) o si se cumplen las cuatro. Elige antes de ver nada: después aparecen las integrales $\int f_n$ para varios $n$, el límite, y la lectura del contraejemplo. Panel simulado del teorema: el Lean verdadero está en la práctica de esta sección.
>
> Se afirma: ∫ fₙ tiende a ∫ f, donde f es el límite en cada punto. ¿Qué hipótesis de la convergencia dominada **no** se cumple?
>
> El teorema tiene cuatro hipótesis; aquí hay tres opciones porque «cota» agrupa dos (que `g` sea integrable y que `‖fₙ‖ ≤ g`). Panel simulado: el teorema verdadero está en el bloque de Lean de esta sección.
>
> Se usa en la página: https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-lab-2

Tres lecciones. La **cota integrable** (no solo «hay una cota») es la que más se olvida. La **convergencia** no sobra: una cota sola no basta, porque $(-1)^n$ está acotada y no converge. Y la **medibilidad** no aparece en los libros porque sus contraejemplos necesitan el axioma de elección (día 197).

### Markov en Lean, con la medibilidad a la vista

Volvamos a la desigualdad de Markov. Para la integral `∫⁻`, con `f` medible y `a : ℝ≥0∞`:

```
open MeasureTheory
open scoped ENNReal

theorem markov_medible {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : Measurable f) (a : ℝ≥0∞) : a * μ {x | a ≤ f x} ≤ ∫⁻ x, f x ∂μ := by
  have hs : MeasurableSet {x | a ≤ f x} := measurableSet_le measurable_const hf
  calc a * μ {x | a ≤ f x}
      = ∫⁻ x, {x | a ≤ f x}.indicator (fun _ ↦ a) x ∂μ := (lintegral_indicator_const hs a).symm
    _ ≤ ∫⁻ x, f x ∂μ := by
        apply lintegral_mono
        intro x
        by_cases h : a ≤ f x
        · simp [Set.indicator_of_mem, h]
        · simp [h]
```

En paralelo con la demostración en papel, con el panel de metas después de cada línea (en el panel se omiten `Ω`, el `MeasurableSpace`, `μ`, `f`, `hf` y `a`, que no cambian):

| Paso en papel | Línea de Lean | Panel después |  |  |
|---|---|---|---|---|
| Hay que probar $a\,\mu(A)\le\int f$, con $A=\{f\ge a\}$. | `theorem markov_medible … := by` | `⊢ a * μ {x \ | a ≤ f x} ≤ ∫⁻ (x : Ω), f x ∂μ` |  |
| $A$ es medible (aquí entra la hipótesis). | `have hs : MeasurableSet {x \ | a ≤ f x} := …` | además `hs : MeasurableSet {x \ | a ≤ f x}`; la meta no cambia |
| $a\,\mu(A)=\int a\mathbf 1_A$. | `calc a * μ {x \ | a ≤ f x} = ∫⁻ … indicator … := (lintegral_indicator_const hs a).symm` | `⊢ ∫⁻ x, {x \ | a ≤ f x}.indicator (fun x => a) x ∂μ ≤ ∫⁻ x, f x ∂μ` |
| La integral es monótona: basta $a\mathbf 1_A\le f$ en cada punto. | `apply lintegral_mono` | `⊢ ({x \ | a ≤ f x}.indicator fun x => a) ≤ f` |  |
| Sea $x$ un punto. | `intro x` | además `x : Ω`; `⊢ {x \ | a ≤ f x}.indicator (fun x => a) x ≤ f x` |  |
| Si $f(x)\ge a$, el indicador vale $a\le f(x)$. Si no, vale $0\le f(x)$. | `by_cases h : a ≤ f x` y `simp [...]` en cada caso | dos metas (`h : a ≤ f x` y `h : ¬a ≤ f x`); `simp` las cierra: No quedan metas |  |  |

La medibilidad se usa en **un solo lugar**: `lintegral_indicator_const hs a` pide `hs : MeasurableSet …` porque sin ella la integral del indicador no es el peso del conjunto. Y `hs` sale de `hf` con `measurableSet_le`: el conjunto $\{a\le f\}$ es medible porque `f` lo es. Es el paso que el papel callaba. Pero la hipótesis `Measurable f` es más fuerte de lo necesario: bastaría que `f` fuera medible **salvo un conjunto nulo**, y eso es `AEMeasurable`. Se pasa de una a otra cambiando `f` por la función medible que la acompaña (`hf.mk f`), sin alterar ni la medida del conjunto ni la integral:

```
open MeasureTheory
open scoped ENNReal

theorem markov_medible {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : Measurable f) (a : ℝ≥0∞) : a * μ {x | a ≤ f x} ≤ ∫⁻ x, f x ∂μ := by
  have hs : MeasurableSet {x | a ≤ f x} := measurableSet_le measurable_const hf
  calc a * μ {x | a ≤ f x}
      = ∫⁻ x, {x | a ≤ f x}.indicator (fun _ ↦ a) x ∂μ := (lintegral_indicator_const hs a).symm
    _ ≤ ∫⁻ x, f x ∂μ := by
        apply lintegral_mono
        intro x
        by_cases h : a ≤ f x
        · simp [Set.indicator_of_mem, h]
        · simp [h]

theorem dia220_markov {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : AEMeasurable f μ) (a : ℝ≥0∞) : a * μ {x | a ≤ f x} ≤ ∫⁻ x, f x ∂μ := by
  have h1 : μ {x | a ≤ f x} = μ {x | a ≤ hf.mk f x} := by
    apply measure_congr
    filter_upwards [hf.ae_eq_mk] with x hx
    simp [hx]
  rw [h1, lintegral_congr_ae hf.ae_eq_mk]
  exact markov_medible μ hf.measurable_mk a

#print axioms dia220_markov
```

```
'dia220_markov' depends on axioms: [propext, Classical.choice, Quot.sound]
```

La segunda demostración usa lo de la sección anterior: `hf.mk f` es la medible con `f =ᵐ[μ] hf.mk f`; `measure_congr` y `lintegral_congr_ae` cambian el conjunto y la integral. Son los tres axiomas habituales de Mathlib (casi toda la teoría de la medida los usa); `hf.mk` no los causa: `markov_medible` sola ya depende de los tres.

Mathlib tiene el mismo teorema con otro nombre, `mul_meas_ge_le_lintegral₀`. Su enunciado, tal como lo da `#check`:

```
@mul_meas_ge_le_lintegral₀ : ∀ {α : Type u_1} {mα : MeasurableSpace α} {μ : Measure α} {f : α → ℝ≥0∞},
  AEMeasurable f μ → ∀ (ε : ℝ≥0∞), ε * μ {x | ε ≤ f x} ≤ ∫⁻ (a : α), f a ∂μ
```

Es el de `dia220_markov` con `ε` en vez de `a`. El `₀` es la convención de Mathlib para «versión con casi en todas partes»; `mul_meas_ge_le_lintegral` (sin cero) es la de `Measurable`.

*Diagrama: **Markov, en papel y en Lean.** Dos columnas. A la izquierda, los tres pasos del papel: $f\ge a\mathbf 1_A$ punto por punto, monotonía de la integral, $\int a\mathbf 1_A=a\mu(A)$. A la derecha, las líneas de Lean que los hacen (`apply lintegral_mono`, `by_cases`, `lintegral_indicator_const hs a`), y un círculo con guiones en el único sitio donde entra `hs : MeasurableSet`, rotulado «la medibilidad, que el papel callaba».* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-6))

### Práctica (en el navegador): Demuestra en Lean la desigualdad de Markov y compárala con la de Mathlib

Abre el editor en línea de Lean, https://live.lean-lang.org/, y borra lo que traiga. Escribe `import Mathlib` en la primera línea y pega este esqueleto, que tiene un hueco (`sorry`) por llenar. Cuando lo llenes, escribe debajo `#check @mul_meas_ge_le_lintegral` y `#check @mul_meas_ge_le_lintegral₀` y compara sus enunciados con el tuyo.

```
open MeasureTheory
open scoped ENNReal

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : Measurable f) (a : ℝ≥0∞) : a * μ {x | a ≤ f x} ≤ ∫⁻ x, f x ∂μ := by
  have hs : MeasurableSet {x | a ≤ f x} := measurableSet_le measurable_const hf
  sorry
```

1. Pon el cursor al final de la línea `have` y mira la meta: ¿qué hipótesis ya trae? ¿Cuál es el conjunto medible?
2. Llena el hueco con la cadena `calc` de arriba, o con `exact mul_meas_ge_le_lintegral hf a` y después, para el reto, sin usarla.
3. Cambia `hf : Measurable f` por `hf : AEMeasurable f μ` y mira en qué línea se queja Lean. Arréglalo como en `dia220_markov`.
4. Quita `hs` del argumento de `lintegral_indicator_const` y lee el mensaje.

**Qué observar:** la hipótesis de medibilidad se usa exactamente en la línea donde la integral del indicador se convierte en el peso del conjunto (`lintegral_indicator_const`); con `AEMeasurable` hay que cambiar `f` por `hf.mk f` en el conjunto y en la integral, y por eso aparecen `measure_congr` y `lintegral_congr_ae`.

**Solución**

```
open MeasureTheory
open scoped ENNReal

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : Measurable f) (a : ℝ≥0∞) : a * μ {x | a ≤ f x} ≤ ∫⁻ x, f x ∂μ := by
  have hs : MeasurableSet {x | a ≤ f x} := measurableSet_le measurable_const hf
  calc a * μ {x | a ≤ f x}
      = ∫⁻ x, {x | a ≤ f x}.indicator (fun _ ↦ a) x ∂μ := (lintegral_indicator_const hs a).symm
    _ ≤ ∫⁻ x, f x ∂μ := by
        apply lintegral_mono
        intro x
        by_cases h : a ≤ f x
        · simp [Set.indicator_of_mem, h]
        · simp [h]

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : Measurable f) (a : ℝ≥0∞) : a * μ {x | a ≤ f x} ≤ ∫⁻ x, f x ∂μ :=
  mul_meas_ge_le_lintegral hf a
```

Y si se pasa el teorema de `AEMeasurable` a `Measurable` sin cambiar nada, Lean avisa. Este bloque falla a propósito (usa el `markov_medible` de arriba, que se repite oculto):

```
example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : AEMeasurable f μ) (a : ℝ≥0∞) : a * μ {x | a ≤ f x} ≤ ∫⁻ x, f x ∂μ :=
  markov_medible μ hf a
```

```
error: Application type mismatch: The argument
  hf
has type
  AEMeasurable f μ
but is expected to have type
  Measurable ?m.22
in the application
  markov_medible μ hf
```

Lean lo dice sin rodeos: `markov_medible` pide `Measurable f` y se le dio `AEMeasurable f μ`.

De Markov sale Chebyshev, que es el día 80 (en un espacio finito) y la segunda mitad del día 220: aplicar Markov a $(X-\mathbb E X)^2$ y a $a^2$. Mathlib lo trae ya hecho para variables con segundo momento finito:

```
open MeasureTheory ProbabilityTheory

theorem dia080_chebyshev {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    {X : Ω → ℝ} (hX : MemLp X 2 P) {a : ℝ} (ha : 0 < a) :
    P {ω | a ≤ |X ω - ∫ x, X x ∂P|} ≤ ENNReal.ofReal (variance X P / a ^ 2) :=
  meas_ge_le_variance_div_sq hX ha
```

`MemLp X 2 P` quiere decir «$X$ es medible y $\mathbb E[X^2]<\infty$» (con $p=2$): la hipótesis que el tomo 1 daba por supuesta en un espacio finito. El lado derecho es `ENNReal.ofReal (...)` porque el peso es un elemento de `ℝ≥0∞` y la cota es un real.

## Variables aleatorias, leyes e independencia

> **Imagínalo así.** Medir el mundo con una regla. Un experimento deja un resultado $\omega$; una **variable aleatoria** (*random variable*) $X$ es la lectura que hace una regla sobre ese resultado. Lo que interesa casi nunca es $\omega$, sino con qué frecuencia la regla marca cada valor: esa tabla de frecuencias es la **ley** (*law* o *distribution*) de $X$.

Mathlib no define un tipo nuevo para las variables aleatorias: una variable aleatoria real es una función `X : Ω → ℝ` con `Measurable X` (o `AEMeasurable X P`), y la probabilidad es una medida `P` con `[IsProbabilityMeasure P]`. La **esperanza** (*expectation*) es la integral de Bochner: `P[X]` es `∫ ω, X ω ∂P`, y la **varianza** (*variance*) `Var[X; P]` es `variance X P`. Ni la notación ni el nombre agregan nada.

La **ley** (día 218) es la medida imagen `P.map X` (`Measure.map`): el peso de un conjunto $B$ es el del conjunto de resultados que $X$ manda a $B$. Es otra probabilidad, sobre `ℝ`:

```
open MeasureTheory ProbabilityTheory

variable {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]

example (X : Ω → ℝ) : IsProbabilityMeasure (P.map X) := inferInstance

example (X : Ω → ℝ) (hX : Measurable X) {B : Set ℝ} (hB : MeasurableSet B) :
    P.map X B = P (X ⁻¹' B) := Measure.map_apply hX hB

example (X : Ω → ℝ) (hX : Measurable X) (g : ℝ → ℝ) (hg : Measurable g) :
    ∫ x, g x ∂(P.map X) = ∫ ω, g (X ω) ∂P :=
  integral_map hX.aemeasurable hg.aestronglyMeasurable
```

El tercero es el cambio de variable (día 218): la esperanza de $g(X)$ se calcula con la ley de $X$, sin mirar $\Omega$. Para decir «la ley de $X$ es $\mu$» Mathlib tiene una estructura, `HasLaw X μ P`. Su salida real de `#print HasLaw`:

```
structure ProbabilityTheory.HasLaw.{u_1, u_2} {Ω : Type u_1} {𝓧 : Type u_2} {mΩ : MeasurableSpace Ω}
  {m𝓧 : MeasurableSpace 𝓧} (X : Ω → 𝓧) (μ : Measure 𝓧) (P : Measure Ω := by volume_tac) : Prop
number of parameters: 7
fields:
  ProbabilityTheory.HasLaw.aemeasurable : AEMeasurable X P := by
    fun_prop
  ProbabilityTheory.HasLaw.map_eq : Measure.map X P = μ
```

Dos campos: `aemeasurable` (se llena sola con `fun_prop`, la hermana de `measurability`) y `map_eq`. Todo lo que se dice de leyes (normal, binomial) viene con una proposición así.

*Diagrama: **De la variable a su ley, y la independencia.** Arriba: `Ω` con `P`, una flecha `X` a `ℝ`, y la medida `P.map X` en la recta con el conjunto `B` y su preimagen. Abajo: dos variables `X` e `Y`; la medida del par `P.map (X, Y)` en el plano es igual al producto `(P.map X).prod (P.map Y)` si y solo si `IndepFun X Y P`. La caja «viene de Mathlib» lleva el nombre `indepFun_iff_map_prod_eq_prod_map_map`.* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-7))

La **independencia** (*independence*, día 242) es `IndepFun X Y P`, que se escribe también `X ⟂ᵢ[P] Y`. El criterio «independiente es que la ley conjunta sea el producto» es un teorema de Mathlib, igual que la esperanza del producto y la varianza de la suma (día 243).

```
@indepFun_iff_map_prod_eq_prod_map_map : ∀ {Ω : Type u_2} {β : Type u_3} {β' : Type u_4} {_mΩ : MeasurableSpace Ω}
  {μ : Measure Ω} {f : Ω → β} {g : Ω → β'} {mβ : MeasurableSpace β} {mβ' : MeasurableSpace β'} [IsFiniteMeasure μ],
  AEMeasurable f μ →
    AEMeasurable g μ → (f ⟂ᵢ[μ] g ↔ Measure.map (fun ω => (f ω, g ω)) μ = (Measure.map f μ).prod (Measure.map g μ))
@IndepFun.variance_add : ∀ {Ω : Type u_1} {mΩ : MeasurableSpace Ω} {μ : Measure Ω} {X Y : Ω → ℝ},
  MemLp X 2 μ → MemLp Y 2 μ → X ⟂ᵢ[μ] Y → Var[X + Y; μ] = Var[X; μ] + Var[Y; μ]
```

Y la **linealidad de la esperanza** (día 77), que en el tomo 1 se demuestra «sin pedir independencia» en un espacio finito, pide aquí que las variables sean **integrables**:

```
open MeasureTheory ProbabilityTheory

theorem dia077_lineal {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) (X Y : Ω → ℝ)
    (hX : Integrable X P) (hY : Integrable Y P) (a b : ℝ) :
    ∫ ω, (a * X ω + b * Y ω) ∂P = a * ∫ ω, X ω ∂P + b * ∫ ω, Y ω ∂P := by
  rw [integral_add (hX.const_mul a) (hY.const_mul b), integral_const_mul, integral_const_mul]
```

| Paso en papel | Línea de Lean | Panel después |
|---|---|---|
| Hay que probar $\mathbb E(aX+bY)=a\mathbb EX+b\mathbb EY$. | `theorem dia077_lineal … := by` | `hX : Integrable X P`, `hY : Integrable Y P` y `⊢ ∫ ω, a * X ω + b * Y ω ∂P = a * ∫ ω, X ω ∂P + b * ∫ ω, Y ω ∂P` |
| La esperanza de una suma es la suma de las esperanzas (si ambas existen). | `rw [integral_add (hX.const_mul a) (hY.const_mul b), …]` | `⊢ ∫ a * X a_1 ∂P + ∫ b * Y a ∂P = a * ∫ X ω ∂P + b * ∫ Y ω ∂P` |
| Las constantes salen de la integral. | `integral_const_mul, integral_const_mul` | No quedan metas |

`hX` y `hY` alimentan `integral_add`; sin ellas el teorema es falso: si $X$ no es integrable, $\int X$ vale 0 por convención, y también $\int(X+1)$, pero $0\ne0+1$. En el tomo 1 estaban ocultas porque en un espacio finito toda variable es integrable.

> **Laboratorio interactivo: Traduce el enunciado: une cada notación de probabilidad con su forma en Mathlib**
>
> Cada ronda trae un enunciado de probabilidad (por ejemplo, «$X$ e $Y$ son independientes», «casi seguramente $X\ge0$», «la ley de $X$», «la esperanza condicional dado $\mathcal G$») y cuatro formas posibles en Lean. Elige la que dice lo mismo. La lectura explica por qué falla cada otra: a veces sobra una hipótesis, a veces es `∫` donde iba `∫⁻`, a veces es una igualdad ordinaria donde iba una «casi en todas partes». Panel simulado del tipo de cada fórmula; el Lean verdadero está en la práctica de la sección 7.
>
> Panel simulado del tipo de cada fórmula: el Lean verdadero está en los bloques de código de esta sección (y en el `#check` de `indepFun_iff_map_prod_eq_prod_map_map` de la práctica de la sección 7). Todas las formas aparecen con `open MeasureTheory ProbabilityTheory`.
>
> Se usa en la página: https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-lab-3

## Núcleos, esperanza condicional y martingalas

Una advertencia de vocabulario. El **núcleo de Markov** (*Markov kernel*) de esta sección no es el **núcleo** (*kernel*) de Lean que revisa las demostraciones y del que habló el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): comparten la palabra en inglés y nada más.

Un **núcleo** de $\alpha$ a $\beta$ es una regla que, a cada punto $a\in\alpha$, le asigna una medida $\kappa(a)$ sobre $\beta$, de modo que $a\mapsto\kappa(a)(B)$ es medible. Es una «matriz de transición» sin matriz: de cada estado sale una distribución de probabilidad sobre los siguientes. En Lean es la estructura `ProbabilityTheory.Kernel`, y `IsMarkovKernel κ` dice que cada `κ a` es una probabilidad:

```
structure ProbabilityTheory.Kernel.{u_1, u_2} (α : Type u_1) (β : Type u_2) [MeasurableSpace α] [MeasurableSpace β] :
  Type (max u_1 u_2)
fields:
  ProbabilityTheory.Kernel.toFun : α → Measure β
  ProbabilityTheory.Kernel.measurable' : Measurable self.toFun
class ProbabilityTheory.IsMarkovKernel.{u_1, u_2} {α : Type u_1} {β : Type u_2} {mα : MeasurableSpace α}
  {mβ : MeasurableSpace β} (κ : Kernel α β) : Prop
fields:
  ProbabilityTheory.IsMarkovKernel.isProbabilityMeasure : ∀ (a : α), IsProbabilityMeasure (κ a)
```

(Las líneas «number of parameters» y «constructor» que imprime `#print` se omitieron.) Dos casos sencillos: una medida `μ` es el núcleo constante `Kernel.const _ μ` (ignora el estado de origen), y una función medible `f` es el núcleo `Kernel.deterministic f _`, que manda cada `a` a la masa puntual en `f a`. Cada uno es de Markov si lo es el dato que lo define, y Lean lo encuentra solo. La composición `η ∘ₖ κ` es la regla de Chapman-Kolmogorov: «ir de $\alpha$ a $\beta$ y luego de $\beta$ a $\gamma$», con $(\eta\circ\kappa)(a)(B)=\int\eta(b)(B)\,d\kappa(a)(b)$. Por ejemplo, invertir un bit dos veces no hace nada:

```
open MeasureTheory ProbabilityTheory

example (μ : Measure Bool) [IsProbabilityMeasure μ] : IsMarkovKernel (Kernel.const Bool μ) :=
  inferInstance

example (κ η : Kernel Bool Bool) [IsMarkovKernel κ] [IsMarkovKernel η] :
    IsMarkovKernel (κ ∘ₖ η) := inferInstance

example : (Kernel.deterministic (fun b : Bool ↦ !b) (measurable_of_countable _)) ∘ₖ
    (Kernel.deterministic (fun b : Bool ↦ !b) (measurable_of_countable _)) = Kernel.id := by
  rw [Kernel.deterministic_comp_deterministic]
  unfold Kernel.id
  congr
  funext b
  simp
```

El tercero usa `Kernel.deterministic_comp_deterministic`, abre `Kernel.id` y termina con `simp`. La mónada de Giry, que une los núcleos con `bind`, es tema del [cap. 12](https://aaramirez.github.io/lean/12-categorias-y-monadas.html).

### Esperanza condicional

La **esperanza condicional** (*conditional expectation*) $\mathbb E[X\mid\mathcal G]$ es la mejor predicción de $X$ que se puede hacer sabiendo solo lo que dice la sub-σ-álgebra $\mathcal G$. En Lean: `μ[f|m]` con `m ≤ m0` (la sub-σ-álgebra va **explícita** en el nombre, por lo que `MeasurableSet[m]` de la sección 1 se vuelve útil). Salidas reales:

```
open MeasureTheory

#check @condExp
#check @integral_condExp
#check @condExp_condExp_of_le
```

```
@condExp : {α : Type u_1} →
  {E : Type u_2} →
    MeasurableSpace α →
      {m₀ : MeasurableSpace α} → [inst : NormedAddCommGroup E] → [NormedSpace ℝ E] → Measure α → (α → E) → α → E
@integral_condExp : ∀ {α : Type u_1} {E : Type u_2} {m m₀ : MeasurableSpace α} {μ : Measure α} {f : α → E}
  [inst : NormedAddCommGroup E] [inst_1 : NormedSpace ℝ E] [CompleteSpace E] (hm : m ≤ m₀)
  [hμm : SigmaFinite (μ.trim hm)], ∫ (x : α), μ[f | m] x ∂μ = ∫ (x : α), f x ∂μ
@condExp_condExp_of_le : ∀ {α : Type u_1} {E : Type u_2} {f : α → E} [inst : NormedAddCommGroup E]
  [inst_1 : NormedSpace ℝ E] [CompleteSpace E] {m₁ m₂ m₀ : MeasurableSpace α} {μ : Measure α},
  m₁ ≤ m₂ → ∀ (hm₂ : m₂ ≤ m₀) [SigmaFinite (μ.trim hm₂)], μ[μ[f | m₂] | m₁] =ᵐ[μ] μ[f | m₁]
```

Tres cosas. `condExp` **no** pide que `f` sea integrable: define un valor siempre (`0` si no lo es, `condExp_of_not_integrable`). `SigmaFinite (μ.trim hm)` se resuelve sola para una probabilidad. Y la torre (día 315) es una igualdad **casi en todas partes**, porque la esperanza condicional está definida salvo conjuntos nulos.

```
open MeasureTheory

example {Ω : Type*} {m m0 : MeasurableSpace Ω} {μ : Measure Ω} [IsFiniteMeasure μ]
    (hm : m ≤ m0) (f : Ω → ℝ) : ∫ ω, (μ[f|m]) ω ∂μ = ∫ ω, f ω ∂μ :=
  integral_condExp hm
```

### Martingalas

Una **filtración** (*filtration*) es una sucesión creciente de σ-álgebras $\mathcal F_0\subseteq\mathcal F_1\subseteq\dots$: lo que se sabe en cada instante. Una **martingala** (*martingale*) es un proceso $X_n$ tal que, sabiendo lo del instante $i$, la mejor predicción de $X_j$ ($j\ge i$) es $X_i$. En Lean, es una estructura con dos campos (salida real de `#print Martingale`, abreviada):

```
structure MeasureTheory.Martingale.{u_1, u_2, u_3} {Ω : Type u_1} {E : Type u_2} {ι : Type u_3} [Preorder ι]
  {m0 : MeasurableSpace Ω} [NormedAddCommGroup E] [NormedSpace ℝ E] (f : ι → Ω → E) (ℱ : Filtration ι m0)
  (μ : Measure Ω) : Prop
fields:
  MeasureTheory.Martingale.stronglyAdapted : StronglyAdapted ℱ f
  MeasureTheory.Martingale.condExp_ae_eq : ∀ {i j : ι}, i ≤ j → μ[f j | ↑ℱ i] =ᵐ[μ] f i
```

El primer campo dice que $X_i$ se conoce en el instante $i$ (**adaptado**, *adapted*), y el segundo es la propiedad de la martingala escrita con la esperanza condicional. Con eso, el ejemplo clásico de Doob («si voy aprendiendo sobre $f$, mis predicciones forman una martingala») es una línea:

```
open MeasureTheory ProbabilityTheory

example {Ω : Type*} {m0 : MeasurableSpace Ω} {μ : Measure Ω} [IsFiniteMeasure μ]
    (ℱ : Filtration ℕ m0) (f : Ω → ℝ) : Martingale (fun n ↦ μ[f|ℱ n]) ℱ μ :=
  martingale_condExp f ℱ μ
```

De la teoría que sigue (días 319 a 335) Mathlib trae la descomposición de Doob, los cruces, la convergencia (`Submartingale.ae_tendsto_limitProcess`), la maximal y la parada opcional; la sección 7 los nombra.

*Diagrama: **Un núcleo, una esperanza condicional y una martingala.** Arriba: tres σ-álgebras $\mathcal F_0\subseteq\mathcal F_1\subseteq\mathcal F_2$ como cajas encajadas (la filtración). En el medio, una flecha de `f` a `μ[f|ℱ 2]` («la mejor predicción con lo que se sabe») y, en verde, la torre `condExp_condExp_of_le`, que lleva de `μ[f|ℱ 2]` a `μ[f|ℱ 1]` y a `μ[f|ℱ 0]`. Abajo, un núcleo `κ : Kernel α β` como una flecha de un punto `a` a una medida `κ a` sobre `β`, aparte, con la aclaración «no es el núcleo de Lean».* ([ver el diagrama](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-diagrama-8))

## Qué hay en Mathlib del tomo 1 y qué está en otros proyectos

El tomo 1 va de la lógica a la probabilidad avanzada; los días de probabilidad y medida son los 71 a 86 (probabilidad finita y paseo al azar) y los 181 a 365 en adelante. El laboratorio de esta sección clasifica 86 de ellos según dónde está su teorema, con cuatro estados:

- **En Mathlib**: el teorema está, con el nombre que se cita, comprobado con `#check` en Lean 4.37.1 y Mathlib v4.37.1.
- **En otro proyecto**: formalizado fuera de Mathlib. El ejemplo es [el proyecto del movimiento browniano](https://github.com/RemyDegenne/brownian-motion) de Rémy Degenne y colaboradores, que según su README construye el movimiento browniano (con extensión de Kolmogorov y continuidad de Kolmogorov-Chentsov) y trabaja en las integrales estocásticas y el lema de Itô. Mathlib ya tiene parte: `ProbabilityTheory.IsPreBrownianReal`.
- **Por hacer**: no lo encontré en Mathlib ni en el proyecto anterior; significa que lo busqué por palabras y por nombre, no que nadie lo haya hecho.
- **Por revisar**: está a medias (la definición existe pero el teorema no, o solo una parte), o no pude comprobarlo.

Dos observaciones. De los **días 71 a 86**, más de la mitad están «por hacer»: la probabilidad finita y el paseo al azar son combinatoria, y Mathlib los trata como casos de la teoría general (los que son teoría general ya están). **Medida, integral, independencia y martingalas**, en cambio, están casi completas. Eso propone el [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html): elegir un día «por hacer», escribirlo con lo de este capítulo y, si queda bien, ofrecerlo a Mathlib.

> **Laboratorio interactivo: El mapa del tomo 1: elige un día y mira si su teorema está en Mathlib, en otro proyecto o por hacer**
>
> Una cuadrícula con los días de probabilidad y medida del tomo 1; cada casilla trae la letra de su estado además del color (M, O, H, R). Toca un día para leer su enunciado, el nombre de Mathlib que lo demuestra (o la nota de por qué no hay), y filtra por estado con los botones. La lectura cuenta cuántos días hay de cada estado. Los nombres de Mathlib están comprobados con `#check` en Lean 4.37.1 y Mathlib v4.37.1; los estados «por hacer» y «por revisar» son lo que no encontré, no una garantía.
>
> Estados: **M** en Mathlib, **O** en otro proyecto, **H** por hacer, **R** por revisar.
>
> Se usa en la página: https://aaramirez.github.io/lean/11-medida-y-probabilidad.html#11-lab-4

### Práctica (en el navegador): Busca en Lean los teoremas de un día de la lista

Abre el editor en línea, https://live.lean-lang.org/, con `import Mathlib` en la primera línea. Escoge tres días del laboratorio anterior que estén «en Mathlib» (por ejemplo el 80, el 212 y el 242) y escribe un `#check` con el nombre que da el mapa. Después busca uno que esté «por hacer» (por ejemplo, el 82) en [Loogle](https://loogle.lean-lang.org/) con palabras o con la forma del enunciado.

```
open MeasureTheory ProbabilityTheory

#check @meas_ge_le_variance_div_sq
#check @tendsto_integral_of_dominated_convergence
#check @indepFun_iff_map_prod_eq_prod_map_map
```

1. Para cada `#check`, lee las hipótesis una por una y dile a alguien (o escribe) cuáles de ellas el tomo 1 daba por supuestas.
2. Cambia `@` por nada (`#check meas_ge_le_variance_div_sq`) y compara: ¿qué argumentos se vuelven implícitos?
3. Busca en Loogle `MeasureTheory.Measure.map _ _ _`. ¿Cuántos resultados da y cuáles empiezan por `map_apply`?

**Qué observar:** cada teorema trae al menos una hipótesis que el tomo 1 callaba (`MemLp X 2 μ`, `Integrable`, `IsFiniteMeasure`, `AEMeasurable`); eso es lo que hay que escribir en un enunciado en Lean.

> **En la práctica.** **Dónde vive la idea.** La probabilidad de Mathlib vive en las carpetas `Mathlib/MeasureTheory` y `Mathlib/Probability` de [su repositorio](https://github.com/leanprover-community/mathlib4); la documentación navegable está en la [página de documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/). Fuera de ella, el [proyecto del movimiento browniano](https://github.com/RemyDegenne/brownian-motion) es un ejemplo de trabajo colaborativo con un plano (*blueprint*, [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html)), de donde se sube a Mathlib lo que está listo; el equipo lo describe en un [artículo en arXiv](https://arxiv.org/abs/2511.20118). Para ver qué falta en Mathlib en general, las listas de [100 teoremas](https://leanprover-community.github.io/100.html) y [1000 teoremas](https://leanprover-community.github.io/1000.html) son un buen mapa.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Demuestra que $P(A\cup B)\le P(A)+P(B)$ para cualquier medida `P` y cualesquiera conjuntos `A` y `B`.

**Pista.** Es una de las dos reglas del día 72 en su versión con dos conjuntos; Mathlib la tiene con el nombre `measure_union_le`. No hace falta medibilidad.

**Solución**

```
open MeasureTheory

theorem union_dos {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) (A B : Set Ω) :
    P (A ∪ B) ≤ P A + P B := measure_union_le A B
```

**Ejercicio 11.2** ★☆☆. Demuestra que, para una probabilidad `P`, la integral `∫⁻` de la constante `c : ℝ≥0∞` es `c`.

**Pista**

`lintegral_const` da `c * P univ`; la clase `IsProbabilityMeasure` dice que `P univ = 1`. Un `simp` basta.

**Solución**

```
open MeasureTheory
open scoped ENNReal

theorem integral_cte {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (c : ℝ≥0∞) : ∫⁻ _, c ∂P = c := by simp
```

**Ejercicio 11.3** ★★☆. Si $X\ge0$ casi en todas partes y $X\le1$ casi en todas partes, demuestra que $|X|\le1$ casi en todas partes.

**Pista**

`filter_upwards [h₁, h₂] with ω a b` deja un punto $\omega$ con $0\le X(\omega)$ y $X(\omega)\le1$. Después, `abs_of_nonneg`.

**Solución**

```
open MeasureTheory

theorem casi_acotada {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) (X : Ω → ℝ)
    (h₁ : ∀ᵐ ω ∂P, 0 ≤ X ω) (h₂ : ∀ᵐ ω ∂P, X ω ≤ 1) : ∀ᵐ ω ∂P, |X ω| ≤ 1 := by
  filter_upwards [h₁, h₂] with ω a b
  rw [abs_of_nonneg a]
  exact b
```

**Ejercicio 11.4** ★★☆. Demuestra que si `f` y `g` son medibles de ℝ en ℝ, también lo es $x\mapsto f(x)^2+g(x)$.

**Pista.** Es una sola línea con la táctica de la sección 2. Si falla, mira qué hipótesis tiene la meta que queda.

**Solución**

```
example (f g : ℝ → ℝ) (hf : Measurable f) (hg : Measurable g) :
    Measurable (fun x ↦ (f x) ^ 2 + g x) := by measurability
```

**Ejercicio 11.5** ★★☆. Para una variable integrable $X$ sobre una probabilidad, demuestra que $\mathbb E[2X+3]=2\,\mathbb E[X]+3$.

**Pista**

`integral_add` pide dos hipótesis de integrabilidad: la de `2 * X` sale de `hX.const_mul 2`, y la de la constante 3, de `integrable_const 3`. Después, `integral_const_mul` y `simp` para la integral de la constante.

**Solución**

```
open MeasureTheory

theorem esperanza_afin {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : Ω → ℝ) (hX : Integrable X P) : ∫ ω, (2 * X ω + 3) ∂P = 2 * ∫ ω, X ω ∂P + 3 := by
  rw [integral_add (hX.const_mul 2) (integrable_const 3), integral_const_mul]
  simp
```

**Ejercicio 11.6** ★★★. Deduce la forma de Markov con división: si `f` es `AEMeasurable`, `a ≠ 0` y `a ≠ ⊤`, entonces `μ {x | a ≤ f x} ≤ (∫⁻ x, f x ∂μ) / a`.

**Pista.** Pasa la división al otro lado con `ENNReal.le_div_iff_mul_le`, que pide `a ≠ 0 ∨ ...` y `a ≠ ⊤ ∨ ...`; después usa `mul_comm` y el teorema de Mathlib `mul_meas_ge_le_lintegral₀`.

**Solución**

```
open MeasureTheory
open scoped ENNReal

theorem markov_div {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {f : Ω → ℝ≥0∞}
    (hf : AEMeasurable f P) {a : ℝ≥0∞} (h0 : a ≠ 0) (htop : a ≠ ⊤) :
    P {x | a ≤ f x} ≤ (∫⁻ x, f x ∂P) / a := by
  rw [ENNReal.le_div_iff_mul_le (Or.inl h0) (Or.inl htop), mul_comm]
  exact mul_meas_ge_le_lintegral₀ hf a
```

## Con la IA

### Prompt para la IA: Revisa mis hipótesis

```
Voy a pegarte un enunciado de probabilidad en Lean. Dime qué hipótesis daba por supuestas el tomo 1 (medibilidad, integrabilidad, finitud), cuáles faltan y cuáles sobran. No me des la demostración: señala la hipótesis y la línea donde la usaría.
```

## La idea clave

En Mathlib, la probabilidad es la del tomo 1: un espacio de medida de masa 1 (`[MeasurableSpace Ω]` más `P` con `[IsProbabilityMeasure P]`), variables que son funciones medibles, esperanzas que son integrales, y «casi seguramente» que es un filtro. Lo nuevo es que cada hipótesis que el papel callaba (el conjunto es medible, la función es integrable, la medida es finita) está escrita, y Lean la pide cada vez que se usa. **La probabilidad en Lean es la del tomo 1: un espacio de medida de masa 1, escrito sin omitir ninguna hipótesis.**

## Pruébate

### Pruébate

- **¿Qué dice `IsProbabilityMeasure μ`?**
  Respuesta: Que `μ univ = 1`: es una clase de proposiciones, no agrega datos.
- **¿Por qué `prob_compl_eq_one_sub` pide `MeasurableSet A`?**
  Respuesta: Porque `μ` se aplica a todo conjunto, pero sus propiedades (como la del complemento) solo valen para conjuntos medibles.
- **¿Qué hace la táctica `measurability` y cuándo falla?**
  Respuesta: Busca una demostración de `Measurable f` o `MeasurableSet s` con las reglas de medibilidad que conoce; falla si falta una hipótesis (como `MeasurableSet A`) en el contexto.
- **¿Qué significa `∀ᵐ x ∂μ, p x`?**
  Respuesta: Que `{x | ¬p x}` tiene medida 0 (`ae_iff`): es «eventualmente» para el filtro `ae μ`.
- **¿Cuánto vale `∫ x, f x ∂μ` si `f` no es integrable?**
  Respuesta: 0 (`integral_undef`); por eso los teoremas piden `Integrable f μ`.
- **¿Qué hipótesis del teorema de convergencia dominada se olvida más?**
  Respuesta: Que la cota sea **integrable**, no solo que exista.
- **¿Qué es la ley de `X` en Lean?**
  Respuesta: La medida imagen `P.map X`, y se dice que `X` tiene ley `μ` con `HasLaw X μ P`.
- **¿Por qué el núcleo de Markov no es el núcleo de Lean?**
  Respuesta: Son cosas distintas con el mismo nombre en inglés: uno asigna una medida de probabilidad a cada punto; el otro revisa las demostraciones.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la σ-álgebra de Borel se define con los abiertos y no con todos los subconjuntos de ℝ? ¿Qué se rompería con la medida de Lebesgue?
   Pista: busca «Vitali set» y «Borel σ-algebra».
2. ¿Qué es el espacio `Lᵖ` y qué diferencia hay entre `MemLp f p μ` y `Integrable f μ`?
   Pista: busca «L^p space» y `MemLp` en la documentación de Mathlib.
3. ¿Qué quiere decir que una familia de variables sea **uniformemente integrable** y qué papel juega en el teorema de Vitali?
   Pista: busca «uniformly integrable» y `tendstoInMeasure_iff_tendsto_Lp_finite`.
4. ¿Qué es un **tiempo de parada** y por qué la parada opcional de una martingala pide integrabilidad uniforme?
   Pista: busca «optional stopping theorem» y `MeasureTheory.IsStoppingTime`.
5. ¿Qué es la **medida de Lebesgue** `volume` en Lean y en qué se diferencia de la medida de una probabilidad?
   Pista: busca `MeasureTheory.volume` y «Lebesgue measure».
6. ¿Qué parte del teorema de Tonelli falla sin σ-finitud y por qué?
   Pista: busca «Tonelli counterexample non σ-finite» (la medida de contar sobre [0, 1]) y `lintegral_prod`.

## Para saber más

### Para saber más

- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · busca MeasureTheory.Measure, ProbabilityTheory.IndepFun y MeasureTheory.Martingale, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · su capítulo de integración y medida, en inglés
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/title_page.html) · el libro oficial, para estructuras, clases e instancias, en inglés
- [Proyecto del movimiento browniano](https://github.com/RemyDegenne/brownian-motion) · formalización colaborativa con plano, en inglés
- [Loogle](https://loogle.lean-lang.org/) · busca teoremas por la forma del enunciado, en inglés
- [Editor en línea de Lean](https://live.lean-lang.org/) · gratuito, sin registro y con Mathlib, en inglés
- [Foro de la comunidad (Zulip)](https://leanprover.zulipchat.com/) · donde se resuelven dudas, en inglés
- [Teoría de la medida](https://aaramirez.github.io/medida/03-medidas.html) · la teoría en papel del capítulo, en español
- [Probabilidad: variables aleatorias](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) · la teoría de las variables, en español
- [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html) · martingalas y esperanza condicional, en español

---

# Categorías y mónadas en Lean

*Una categoría es un mapa de objetos y flechas que se pueden encadenar; una mónada es una forma de encadenar pasos que traen algo extra (un posible fallo, varios resultados, un azar). Lean sirve para las dos caras: Mathlib trae las categorías, los funtores y la mónada de Giry como objetos matemáticos, y el propio lenguaje trae la notación do como forma de programar con mónadas. Este capítulo demuestra que un diagrama conmuta, programa y demuestra la mónada del azar finito, mira la mónada de Giry y verifica un lenguaje pequeño con su sistema de tipos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/12-categorias-y-monadas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una demostración del día 15 del tomo 2 de *365 demostraciones*: **cada objeto de una categoría tiene una sola identidad**. Una **categoría** (*category*) tiene **objetos** (*objects*) y **flechas** (*morphisms*) que se encadenan por **composición** (*composition*); la **identidad** (*identity*) de un objeto $X$ es la flecha de $X$ en $X$ que no cambia nada al encadenarla.

1. Sean $e$ y $e'$ flechas de $X$ en $X$, con $e \circ f = f$ para toda $f$ y $f \circ e' = f$ para toda $f$.
2. Con $f = e'$ en la primera: $e \circ e' = e'$.
3. Con $f = e$ en la segunda: $e \circ e' = e$.
4. Entonces $e = e \circ e' = e'$. $\blacksquare$

No habla de lo que son los objetos: vale en cualquier categoría. El capítulo lleva esa forma de razonar a los **diagramas** y a los **programas** que encadenan pasos.

La teoría en papel está en [Teoría de categorías](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con los [funtores](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html), las [transformaciones naturales](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html) y las [mónadas](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html); y [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html), con los efectos. Aquí solo se formaliza. Todo se verificó con Lean 4.37.1 y Mathlib v4.37.1 (el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html) cuenta cómo).

**Observación 12.1** (La galería). Este capítulo estrena **días del [tomo 2](https://aaramirez.github.io/365-demostraciones-tomo-2/temario.html)** (en preparación), con el prefijo `t2dia`: el 15 (`t2dia015_identidad_unica`, arriba), el 42 (el funtor lista), el 157 (el diccionario entre las dos definiciones de mónada), el 173 (la mónada de las distribuciones finitas), el 135 (un solo tipo) y el 237 (la mónada de Giry). La asociatividad de `DistF` usa `Finset.sum_comm`, intercambiar dos sumas.

## Categorías, funtores y transformaciones naturales en Mathlib

> **Imagínalo así.** El mapa del metro. Las estaciones son los **objetos**; los tramos, las **flechas**; encadenar tramos es la **composición**; quedarse en la estación es la **identidad**. Un **funtor** copia el mapa de una ciudad al de otra respetando estaciones y tramos. Una **transformación natural** es una forma coherente de ir de una copia a otra: da igual viajar y traducir, o traducir y viajar.

En Mathlib la clase `Category` se imprime con `#print CategoryTheory.Category` (salida real, sin las líneas finales del constructor; cada ley trae `:= by cat_disch`, una prueba por defecto):

```
class CategoryTheory.Category.{v, u} (obj : Type u) : Type (max u (v + 1))
number of parameters: 1
parents:
  CategoryTheory.Category.toCategoryStruct : CategoryStruct.{v, u} obj
fields:
  Quiver.Hom : obj → obj → Type v
  CategoryTheory.CategoryStruct.id : (X : obj) → X ⟶ X
  CategoryTheory.CategoryStruct.comp : {X Y Z : obj} → (X ⟶ Y) → (Y ⟶ Z) → (X ⟶ Z)
  CategoryTheory.Category.id_comp : ∀ {X Y : obj} (f : X ⟶ Y), 𝟙 X ≫ f = f := by
    cat_disch
  CategoryTheory.Category.comp_id : ∀ {X Y : obj} (f : X ⟶ Y), f ≫ 𝟙 Y = f := by
    cat_disch
  CategoryTheory.Category.assoc : ∀ {W X Y Z : obj} (f : W ⟶ X) (g : X ⟶ Y) (h : Y ⟶ Z), (f ≫ g) ≫ h = f ≫ g ≫ h := by
    cat_disch
```

Es una **clase** ([cap. 8](https://aaramirez.github.io/lean/08-estructuras-y-clases.html)): `C` es categoría si trae flechas `X ⟶ Y`, identidad, composición y esas tres leyes. La notación:

| Se escribe | Se teclea | Se lee |
|---|---|---|
| `X ⟶ Y` | `\hom` | las flechas de `X` en `Y` |
| `𝟙 X` | `\b1` | la identidad de `X` |
| `f ≫ g` | `\gg` | primero `f`, después `g` |

Ojo: `f ≫ g` es «primero `f`, luego `g`», el contrario de `g ∘ f`. Es el orden en que se dibujan los diagramas.

El ejemplo más pequeño: **un orden es una categoría**. Hay una flecha de `a` a `b` si `a ≤ b`, y como solo puede haber una, todo diagrama conmuta. `homOfLE` fabrica la flecha a partir de una desigualdad:

```
open CategoryTheory

example (a b c : ℕ) (h₁ : a ≤ b) (h₂ : b ≤ c) :
    homOfLE h₁ ≫ homOfLE h₂ = homOfLE (h₁.trans h₂) := rfl

example {a b : ℕ} (f g : a ⟶ b) : f = g := Subsingleton.elim f g
```

La primera: encadenar `a ≤ b` con `b ≤ c` es `a ≤ c` (por definición, `rfl`). La segunda: dos flechas con los mismos extremos son iguales (`Subsingleton.elim`).

La demostración del día 15 en Lean; «$e$ es identidad por la izquierda» es `he : ∀ f : X ⟶ X, e ≫ f = f`:

```
open CategoryTheory

theorem t2dia015_identidad_unica {C : Type*} [Category C] {X : C} (e e' : X ⟶ X)
    (he : ∀ f : X ⟶ X, e ≫ f = f) (he' : ∀ f : X ⟶ X, f ≫ e' = f) : e = e' := by
  rw [← he' e]
  exact he e'
```

`rw [← he' e]` (el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)) usa `he' e : e ≫ e' = e` al revés: cambia `e` por `e ≫ e'`, y la meta queda `e ≫ e' = e'`, que es `he e'`. Vale para todas las categorías a la vez.

*Diagrama: **Una categoría en Lean.** A la izquierda, el metro de tres estaciones con las flechas `f` y `g` y su composición `f ≫ g`, más las identidades (lazos). A la derecha, las tres leyes de `Category` con el nombre que tiene cada una en Mathlib. Debajo, la prueba del día 15 en dos pasos: primero se reescribe `e` como `e ≫ e'` y después se aplica la propiedad de `e`.* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-1))

Un **funtor** (*functor*) `F : C ⥤ D` (`\functor`) lleva objetos a objetos (`F.obj`) y flechas a flechas (`F.map`), conservando identidad y composición (`F.map_id`, `F.map_comp`). Entre órdenes, es una función creciente (`Monotone.functor`).

```
open CategoryTheory

def dosVeces : ℕ ⥤ ℕ :=
  Monotone.functor (f := fun n ↦ 2 * n) (fun _ _ h ↦ Nat.mul_le_mul_left 2 h)

example : dosVeces.obj 3 = 6 := rfl
```

Cuidado: con `open CategoryTheory`, `Functor` también es el de la programación (el que aplica una función a lo de adentro de una lista o un `Option`). Lean no adivina:

```
open CategoryTheory

#check @Functor
```

```
error: Ambiguous term
  @Functor
Possible interpretations:
  _root_.Functor : (Type ?u.6 → Type ?u.5) → Type (max (?u.6 + 1) ?u.5)
  CategoryTheory.Functor : (C : Type ?u.2) → [Category.{?u.4, ?u.2} C] → ...
```

(Mensaje real, recortado.) Por eso se escribe `C ⥤ D`. Los dos «funtores» son la misma idea; la sección 3 muestra el puente.

El día 42 del tomo 2: aplicar una función a cada elemento de una lista es un funtor (`ofTypeFunctor List`, de `Type` en `Type`). Una **transformación natural** (*natural transformation*) `α : F ⟶ G` es una flecha `α.app X : F.obj X ⟶ G.obj X` por objeto con el **cuadrado de naturalidad** (*naturality square*) `F.map f ≫ α.app Y = α.app X ≫ G.map f`. Dar vuelta una lista es natural:

```
open CategoryTheory

def listaF : Type ⥤ Type := ofTypeFunctor List

def inversa : listaF ⟶ listaF where
  app α := TypeCat.ofHom List.reverse
  naturality α β f := by
    ext l
    exact (List.map_reverse (f := f.hom) (l := l)).symm

theorem reversa_reversa : inversa ≫ inversa = 𝟙 listaF := by
  ext α l
  exact List.reverse_reverse l
```

En esta versión una flecha de `Type` es una función «empaquetada» (`TypeCat.ofHom f`; `f.hom` la desempaqueta), y `ext` compara en cada lista `l`. `naturality` dice que dar vuelta y luego aplicar `f` es lo mismo que aplicar `f` y luego dar vuelta (`List.map_reverse`). La segunda dice que dar vuelta dos veces es la identidad `𝟙`.

*Diagrama: **Funtor y transformación natural.** Dos categorías, `C` y `D`, y dos funtores `F` y `G` de una en otra. Una flecha `f : X ⟶ Y` de `C` se lleva a `F.map f` y a `G.map f`; la transformación natural `α` aporta las flechas verticales `α.app X` y `α.app Y`. Naturalidad es que el cuadrado conmute: los dos caminos de `F.obj X` a `G.obj Y` (a la derecha y luego hacia abajo, o hacia abajo y luego a la derecha) son iguales.* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-2))

## Demostrar que un diagrama conmuta: reescrituras y la táctica aesop_cat

> **Imagínalo así.** Dos rutas de la casa al trabajo. Que el diagrama **conmute** (*commutes*) es que las dos rutas son **la misma flecha**. Demostrarlo es cambiar un tramo por otro equivalente, tramo a tramo, hasta que las rutas sean idénticas.

En papel: **si $\alpha : F \Rightarrow G$ y $\beta : G \Rightarrow H$ son naturales, el camino $F f$, $\alpha_Y$, $\beta_Y$ es el camino $\alpha_X$, $\beta_X$, $H f$.** Se cambia un tramo por vez: $F f ; \alpha_Y$ por $\alpha_X ; G f$, y luego $G f ; \beta_Y$ por $\beta_X ; H f$. En Lean cada cambio es un `rw`:

```
open CategoryTheory

theorem dos_cuadrados {C D : Type*} [Category C] [Category D]
    (F G H : C ⥤ D) (α : F ⟶ G) (β : G ⟶ H) {X Y : C} (f : X ⟶ Y) :
    F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  rw [← Category.assoc]
  rw [α.naturality]
  rw [Category.assoc]
  rw [β.naturality]
```

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| Los dos caminos de $FX$ a $HY$. | (el enunciado) | `⊢ F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f` |
| Agrupar los dos primeros tramos del camino de arriba. | `rw [← Category.assoc]` | `⊢ (F.map f ≫ α.app Y) ≫ β.app Y = …` |
| Naturalidad de $\alpha$: $Ff;\alpha_Y = \alpha_X;Gf$. | `rw [α.naturality]` | `⊢ (α.app X ≫ G.map f) ≫ β.app Y = …` |
| Volver a asociar a la derecha. | `rw [Category.assoc]` | `⊢ α.app X ≫ G.map f ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f` |
| Naturalidad de $\beta$: $Gf;\beta_Y = \beta_X;Hf$. | `rw [β.naturality]` | **No quedan metas** (los dos lados quedaron iguales y `rw` cierra con `rfl`) |

`Category.assoc` cambia `(f ≫ g) ≫ h` por `f ≫ g ≫ h`; `← Category.assoc`, al revés. `α.naturality` es el cuadrado, de izquierda a derecha. Como en el [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html), `rw` cambia **todas** las apariciones de la primera coincidencia (de izquierda a derecha, de afuera hacia adentro). Si te equivocas, Lean dice el patrón que buscaba:

```
open CategoryTheory

example {C D : Type*} [Category C] [Category D]
    (F G H : C ⥤ D) (α : F ⟶ G) (β : G ⟶ H) {X Y : C} (f : X ⟶ Y) :
    F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  rw [β.naturality]
```

```
error: Tactic `rewrite` failed: Did not find an occurrence of the pattern
  G.map ?f ≫ β.app ?Y
in the target expression
  F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f
```

Lean buscó `G.map _ ≫ β.app _`, pero antes de `α.app Y` hay `F.map f`: se cambia primero ese tramo, como en el papel.

Con un diagrama largo, escribir cada `rw` cansa. **`aesop_cat`** (*aesop for categories*) es la táctica de Mathlib para metas de categorías: prueba `simp`, `intro` y `ext` con las leyes y los lemas de naturalidad. `simp` ya lo conoces (cap. 5):

```
open CategoryTheory

variable {C D : Type*} [Category C] [Category D]
  (F G H : C ⥤ D) (α : F ⟶ G) (β : G ⟶ H) {X Y : C} (f : X ⟶ Y)

example : F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  simp

example : F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  aesop_cat
```

`simp?` cuenta qué usó: `simp only [NatTrans.naturality_assoc, NatTrans.naturality]`. `NatTrans.naturality_assoc` es la naturalidad con una cola cualquiera, y evita reasociar a mano.

Pero ninguna táctica adivina **tus hipótesis**. Un funtor lleva un cuadrado conmutativo a otro: si `f ≫ k = g ≫ l`, entonces `F.map f ≫ F.map k = F.map g ≫ F.map l`. A mano:

```
open CategoryTheory

theorem funtor_cuadrado {C D : Type*} [Category C] [Category D] (F : C ⥤ D)
    {A B A' B' : C} (f : A ⟶ B) (k : B ⟶ B') (g : A ⟶ A') (l : A' ⟶ B')
    (h : f ≫ k = g ≫ l) : F.map f ≫ F.map k = F.map g ≫ F.map l := by
  rw [← F.map_comp, ← F.map_comp, h]
```

Tras las dos primeras reescrituras la meta es `⊢ F.map (f ≫ k) = F.map (g ≫ l)`. Hacen falta **dos** `← F.map_comp`, porque cada uno reescribe solo la primera coincidencia. `h` cierra. Las tácticas automáticas no usan `h` si no se les dice:

```
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D)
    {A B A' B' : C} (f : A ⟶ B) (k : B ⟶ B') (g : A ⟶ A') (l : A' ⟶ B')
    (h : f ≫ k = g ≫ l) : F.map f ≫ F.map k = F.map g ≫ F.map l := by
  aesop_cat
```

```
error: Tactic `aesop` failed, failed to prove the goal after exhaustive search.
```

(Primera línea del mensaje.) `aesop_cat` no inventa la jugada de usar `h`. Y con `simp [← F.map_comp, h]` pasa algo peor: `F.map_comp` ya es `@[simp]` en el otro sentido, y pedir su inverso hace un círculo:

```
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D)
    {A B A' B' : C} (f : A ⟶ B) (k : B ⟶ B') (g : A ⟶ A') (l : A' ⟶ B')
    (h : f ≫ k = g ≫ l) : F.map f ≫ F.map k = F.map g ≫ F.map l := by
  simp [← F.map_comp, h]
```

```
error: Tactic `simp` failed with a nested error:
maximum recursion depth has been reached
```

Si la demostración usa una **hipótesis**, se guía con `rw`, o se parte de `congrArg F.map h : F.map (f ≫ k) = F.map (g ≫ l)`:

```
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D)
    {A B A' B' : C} (f : A ⟶ B) (k : B ⟶ B') (g : A ⟶ A') (l : A' ⟶ B')
    (h : f ≫ k = g ≫ l) : F.map f ≫ F.map k = F.map g ≫ F.map l := by
  have := congrArg F.map h
  simpa using this
```

`simpa using this` simplifica `this` y la meta y comprueba que coinciden.

El laboratorio simula el `rw`: el panel es simulado y la respuesta la descubres probando.

> **Laboratorio interactivo: Persigue el diagrama: elige qué camino reemplazar y mira la reescritura correspondiente**
>
> Elige un diagrama (dos cuadrados de naturalidad, o un funtor sobre un cuadrado conmutativo). El objetivo se muestra como dos caminos, a cada lado del signo igual. Debajo hay botones con las reescrituras (`Category.assoc` y su inverso, la naturalidad de cada transformación, `F.map_comp` y la hipótesis `h`) y con `simp` y `aesop_cat`. Al tocar uno, el simulador aplica el `rw` como lo haría Lean (la primera coincidencia, de izquierda a derecha) y resalta el tramo que cambió; si no hay coincidencia, muestra el mensaje real. Cuando los dos caminos quedan idénticos aparece «No quedan metas». «Deshacer» quita el último paso. Panel simulado: el Lean verdadero está en la práctica.
>
> Panel simulado: el Lean verdadero está en la práctica. El `rw` cambia todas las apariciones de la primera coincidencia, buscando de izquierda a derecha y de afuera hacia adentro, como el de Lean.
>
> Se usa en la página: https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-lab-1

*Diagrama: **Los cuatro pasos de `dos_cuadrados`.** Arriba, los dos cuadrados de naturalidad pegados: el de `α` (a la izquierda) y el de `β` (a la derecha), con el camino que se va a transformar resaltado. Abajo, el panel de metas antes y después de cada `rw`: agrupar con `← Category.assoc`, cambiar con `α.naturality`, volver a asociar con `Category.assoc` y cambiar con `β.naturality`. Al final los dos lados son iguales y `rw` cierra con `rfl`.* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-3))

¿Cuál usar? Si el diagrama se cierra con las leyes y la naturalidad, `simp` o `aesop_cat`. Si hace falta una **hipótesis**, guía con `rw`.

*Diagrama: **Qué táctica usar para un diagrama.** Se parte de la meta (dos caminos). Si solo hacen falta las leyes de la categoría y los lemas `@[simp]`, `simp` (o `aesop_cat`) lo cierra. Si falla porque falta usar una hipótesis, se escribe el `rw` con esa hipótesis (y `← Category.assoc` o `← F.map_comp` para acercar los tramos). Si `rw` dice que no encuentra el patrón, se mira el panel y se cambia primero el tramo que sí está. Al terminar los dos lados son idénticos.* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-4))

### Práctica (en el navegador): Demostrar en el editor que un diagrama conmuta, de tres maneras

Abre el editor en línea de Lean, [live.lean-lang.org](https://live.lean-lang.org/) (gratuito, sin registro, ya trae Mathlib). Si el archivo no empieza con `import Mathlib`, pónselo. Pega este plano, con las demostraciones vacías:

```
open CategoryTheory

variable {C D : Type*} [Category C] [Category D]
  (F G H : C ⥤ D) (α : F ⟶ G) (β : G ⟶ H) {X Y : C} (f : X ⟶ Y)

-- 1. Con rw, paso a paso (pon el cursor al final de cada línea).
example : F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  sorry

-- 2. Con simp.
example : F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  sorry

-- 3. Solo un cuadrado de naturalidad: ¿qué lo cierra directamente?
example : F.map f ≫ α.app Y = α.app X ≫ G.map f := by
  sorry
```

1. En el primero, sigue el orden de la tabla de la sección y mira cómo cambia la meta.
2. En el segundo, escribe `simp` y luego `simp?`.
3. En el tercero, prueba `rw [α.naturality]` y `exact α.naturality f`.
4. Cambia `β.naturality` por `α.naturality` en el primero y lee el error.

**Qué observar:** que `rw` cierra con `rfl` cuando los lados quedan idénticos; que `simp?` nombra la naturalidad con cola; y que el error de `rw` dice el patrón buscado.

**Solución**

```
open CategoryTheory

variable {C D : Type*} [Category C] [Category D]
  (F G H : C ⥤ D) (α : F ⟶ G) (β : G ⟶ H) {X Y : C} (f : X ⟶ Y)

example : F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  rw [← Category.assoc, α.naturality, Category.assoc, β.naturality]

example : F.map f ≫ α.app Y ≫ β.app Y = α.app X ≫ β.app X ≫ H.map f := by
  simp

example : F.map f ≫ α.app Y = α.app X ≫ G.map f := by
  exact α.naturality f
```

## Lean también es un lenguaje de programación: la notación do

Lean es también un **lenguaje de programación** (*programming language*). Tres palabras bastan: una **función** recibe datos y devuelve un resultado (se define con `def`); `#eval` la ejecuta y muestra la respuesta; y un **tipo** dice qué clase de dato es cada cosa.

> **Imagínalo así.** Una cadena de montaje con control de calidad. Cada estación recibe una pieza y entrega la siguiente, **o** la rechaza y la cadena se detiene. Sin ayuda, hay que poner un «¿llegó una pieza?» tras cada estación. La **mónada** es la cinta que lleva ese control por dentro, y `do` describe la cadena estación por estación.

La estación es una división que puede fallar. `Option ℕ` es «un número o nada»: `some 5` o `none`.

```
def dividir (a b : ℕ) : Option ℕ :=
  if b = 0 then none else some (a / b)

def cadena (a b c : ℕ) : Option ℕ := do
  let x ← dividir 1000 a
  let y ← dividir x b
  let z ← dividir y c
  return x + y + z

#eval cadena 2 5 2
#eval cadena 2 0 2
```

```
some 650
none
```

La cadena divide 1000 entre `a`, el resultado entre `b`, ese entre `c`, y suma los tres; si una división falla, todo es `none`:

- `let x ← dividir 1000 a`: ejecuta la estación y, si trae valor, llámalo `x`; si es `none`, la cadena termina en `none`.
- `return x + y + z` lo envuelve en `some` (`return` es `pure`: entrega la pieza sin trabajo).

No hay ningún `if` anidado, y `cadena 2 0 2` da `none`: la mónada pone el corte.

Lean traduce `do` a **`bind`** (encadenar, `>>=`): toma `m : Option α` y una `f` que dice qué hacer con el valor; si `m` trae valor se lo da a `f`, y si es `none` devuelve `none`. Sin `do`, y con `rfl` (iguales por definición):

```
def dividir (a b : ℕ) : Option ℕ :=
  if b = 0 then none else some (a / b)

def cadena (a b c : ℕ) : Option ℕ := do
  let x ← dividir 1000 a
  let y ← dividir x b
  let z ← dividir y c
  return x + y + z

def cadena' (a b c : ℕ) : Option ℕ :=
  dividir 1000 a >>= fun x ↦
    dividir x b >>= fun y ↦
      dividir y c >>= fun z ↦
        pure (x + y + z)

example (a b c : ℕ) : cadena a b c = cadena' a b c := rfl
```

Cada `let x ← e` es `e >>= fun x ↦ …` con el resto del programa dentro de la función, y `return e` es `pure e`.

*Diagrama: **Un `do` por dentro.** A la izquierda, la cadena con `do` y cuatro líneas. A la derecha, la misma cadena convertida a `>>=` con funciones: cada línea abre una función cuyo cuerpo es el resto del programa. Debajo, el recorrido con `cadena 2 0 2`: la primera estación da `500`, la segunda da `none` y todo lo que sigue se salta.* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-5))

Una mónada no es solo `Option`. En el mismo `do` se cambia de mónada sin cambiar la forma. Con **listas**, `let x ← xs` es «para cada `x` de `xs`». Con **`Except`**, el fallo trae un mensaje:

```
def parejas : List (ℕ × ℕ) := do
  let x ← [1, 2, 3]
  let y ← [10, 20]
  return (x, y)

#eval parejas

def dividirE (a b : ℕ) : Except String ℕ :=
  if b = 0 then .error "división por cero" else .ok (a / b)

def cadenaE (a b : ℕ) : Except String ℕ := do
  let x ← dividirE 1000 a
  let y ← dividirE x b
  return x + y

#eval cadenaE 2 5
#eval cadenaE 2 0
```

```
[(1, 10), (1, 20), (2, 10), (2, 20), (3, 10), (3, 20)]
Except.ok 600
Except.error "división por cero"
```

Hay seis parejas (3 por 2): cada `←` elige un elemento y el resto corre para cada uno. `Except` falla como `Option`, pero dice por qué.

> **Laboratorio interactivo: Desarma un do: mira cada línea convertida en una operación de encadenar**
>
> Elige un programa (con `Option`, con listas o con `Except`) y mueve los números de entrada. El deslizador «líneas convertidas» va de 0 a todas: cada línea que se convierte pasa de `do` a `e >>= fun x ↦ …`, y el resto sigue como `do`. A la derecha, la tabla de evaluación dice qué valor trae cada línea con esas entradas y, si una falla, dónde se corta la cadena. Prueba una entrada que haga fallar cada estación. Es un simulador: el Lean verdadero está en la práctica.
>
> Es un simulador: el Lean verdadero está en la práctica. La división es entera, como la de `ℕ` en Lean (`7 / 2 = 3`).
>
> Se usa en la página: https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-lab-2

¿Qué tienen en común `Option`, `List` y `Except`? Cada uno es un `m α` («un `α` con algo extra») con `pure` (poner un valor) y `bind` (encadenar): una **mónada** (*monad*), la clase `Monad` ([cap. 8](https://aaramirez.github.io/lean/08-estructuras-y-clases.html)). Para reordenar cadenas sin sorpresas hacen falta tres leyes, en la clase **`LawfulMonad`**. Sus nombres, comprobados en esta versión:

```
example {α β : Type} (x : α) (f : α → Option β) : pure x >>= f = f x :=
  pure_bind x f

example {α : Type} (x : Option α) : x >>= pure = x :=
  bind_pure x

example {α β γ : Type} (x : Option α) (f : α → Option β) (g : β → Option γ) :
    x >>= f >>= g = x >>= fun a ↦ f a >>= g :=
  bind_assoc x f g
```

| Ley | Se escribe | Qué dice |
|---|---|---|
| `pure_bind` (identidad por la izquierda) | `pure x >>= f = f x` | Empezar con una pieza que ya está lista y mandarla a `f` es lo mismo que llamar a `f`. |
| `bind_pure` (identidad por la derecha) | `x >>= pure = x` | Terminar entregando tal cual la pieza que llegó no cambia nada. |
| `bind_assoc` (asociatividad) | `x >>= f >>= g = x >>= (fun a ↦ f a >>= g)` | Da igual cómo se agrupen tres estaciones seguidas. |

Son las leyes de la categoría (identidad a cada lado y asociatividad) como programa: sin ellas, partir un `do` en dos funciones podría cambiar el resultado.

Una mónada propia: la cadena **anota** lo que hace cada estación. `pure` anota nada y `bind` pega las notas en orden:

```
abbrev Nota (α : Type) := α × String

def Nota.pure {α : Type} (a : α) : Nota α := (a, "")

def Nota.bind {α β : Type} (x : Nota α) (f : α → Nota β) : Nota β :=
  ((f x.1).1, x.2 ++ (f x.1).2)

instance : Monad Nota where
  pure := Nota.pure
  bind := Nota.bind

instance : LawfulMonad Nota := LawfulMonad.mk'
  (id_map := by intro α x; simp [Functor.map, Nota.bind, Nota.pure])
  (pure_bind := by intro α β x f; simp [Bind.bind, Pure.pure, Nota.bind, Nota.pure])
  (bind_assoc := by intro α β γ x f g; simp [Bind.bind, Nota.bind, String.append_assoc])

def programa : Nota ℕ := do
  let x ← (3, "elegí 3; ")
  let _ ← ((), "sumé 1; ")
  let y := x + 1
  return y * 2

#eval programa
```

```
(8, "elegí 3; sumé 1; ")
```

El primer `instance` da `pure` y `bind`; el segundo es el **certificado**: `LawfulMonad.mk'` pide `id_map`, `pure_bind` y `bind_assoc` (`bind_pure` sale sola), y `simp` cierra las tres. Con `String.append_assoc`: **la asociatividad de la mónada viene de la de pegar textos**.

`CategoryTheory.Monad`, del lado matemático, trae un funtor `T`, una unidad `η` (el `pure`), una multiplicación `μ` (que «aplana» `T (T X)` en `T X`) y tres leyes (`left_unit`, `right_unit`, `assoc`). `ofTypeMonad` convierte una mónada de Lean con leyes en una de Mathlib:

```
open CategoryTheory

#check @ofTypeMonad
#check (ofTypeMonad Option : CategoryTheory.Monad Type)
#check @Monad.assoc
```

```
ofTypeMonad : (m : Type u_1 → Type u_1) → [inst : _root_.Monad m] → [LawfulMonad m] → CategoryTheory.Monad (Type u_1)
ofTypeMonad Option : CategoryTheory.Monad Type
@Monad.assoc : ∀ {C : Type u_2} [inst : Category.{u_1, u_2} C] (self : CategoryTheory.Monad C) (X : C),
  self.map (self.μ.app X) ≫ self.μ.app X = self.μ.app (self.obj X) ≫ self.μ.app X
```

(Pide `LawfulMonad`. `_root_.Monad` es la clase de programación.) `joinM`, de `Mathlib.Control.Combinators`, aplana `m (m α)` en `m α`, y `bind` es mapear y aplanar; para `Option`:

```
example (x : Option ℕ) (f : ℕ → Option ℕ) : x >>= f = joinM (f <$> x) := by
  cases x <;> rfl
```

El diccionario:

| Programar (`Monad`, `do`) | Matemática (`CategoryTheory.Monad`) |
|---|---|
| `m` | el funtor `T` |
| `pure` | la unidad `η` |
| `joinM` (aplana `m (m α)`) | la multiplicación `μ` |
| `bind` | `x >>= f = joinM (f <$> x)` (mapear y aplanar) |
| `pure_bind`, `bind_pure` | `left_unit`, `right_unit` |
| `bind_assoc` | `assoc` |

*Diagrama: **La misma mónada dos veces.** A la izquierda, la mónada para programar: `m α`, `pure`, `bind` (con el `do`). A la derecha, la mónada de Mathlib: el funtor `T`, `η` y `μ`. Las flechas dicen cómo se pasa de un lado al otro: `ofTypeMonad` baja de la clase `Monad` con `LawfulMonad` a `CategoryTheory.Monad (Type u)`, y `bind` se recupera como `joinM` después de `map`. Abajo, tres filas con tres mónadas (`Option`, `List`, la de Giry de la sección 5).* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-6))

El laboratorio de las leyes es de **apostar**: elige antes qué ley crees que falla.

> **Laboratorio interactivo: Las tres leyes: comprueba una mónada propuesta y encuentra la ley que falla**
>
> Elige una mónada candidata (cada una muestra su `pure` y su `bind`) y apuesta cuál de las tres leyes crees que falla, o «ninguna». Después pulsa cada ley para probarla con datos fijos: el laboratorio muestra «pasó N pruebas» o el primer contraejemplo. Al final dice si acertaste. Pasar pruebas no demuestra una ley; Lean sí. Es un simulador: el Lean verdadero está en la práctica.
>
> Se prueban todos los casos de una colección fija (no hay azar). Pasar las pruebas no demuestra una ley: Lean sí la demuestra, o la refuta con un ejemplo como el que aquí aparece. Es un simulador: el Lean verdadero está en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-lab-3

Dos candidatas se escriben en Lean. La que «se queda con la primera nota» rompe `pure_bind`:

```
abbrev Nota (α : Type) := α × String

def Nota.pure {α : Type} (a : α) : Nota α := (a, "")

def Nota.bindPrimera {α β : Type} (x : Nota α) (f : α → Nota β) : Nota β :=
  ((f x.1).1, x.2)

theorem no_pure_bind : ¬ ∀ (x : ℕ) (f : ℕ → Nota ℕ),
    Nota.bindPrimera (Nota.pure x) f = f x := by
  intro h
  have := h 3 (fun n ↦ (n + 1, "sumé 1"))
  simp [Nota.bindPrimera, Nota.pure] at this
```

Es un contraejemplo: con `x = 3` y una `f` que anota «sumé 1», un lado da `(4, "")` y el otro `(4, "sumé 1")`. La que calcula la **diferencia** de notas tiene `pure` neutro, pero rompe `bind_assoc`: `|(|1 - 2|) - 3| = 2` y `|1 - |2 - 3|| = 0`. Las tres leyes **son independientes**.

### Práctica (en el navegador): Escribir un programa con do y desarmarlo

En [live.lean-lang.org](https://live.lean-lang.org/), con `import Mathlib` al principio, pega este plano. `raiz` da la raíz entera de un cuadrado perfecto y `none` si no. Completa `suma_de_raices` con `do` y después sin `do`, con `>>=`.

```
def raiz (n : ℕ) : Option ℕ :=
  if Nat.sqrt n * Nat.sqrt n = n then some (Nat.sqrt n) else none

def suma_de_raices (a b : ℕ) : Option ℕ := do
  sorry

def suma_de_raices' (a b : ℕ) : Option ℕ :=
  sorry

-- Cuando termines, quita los dos guiones de cada línea siguiente:
-- example (a b : ℕ) : suma_de_raices a b = suma_de_raices' a b := rfl
-- #eval suma_de_raices 16 25
-- #eval suma_de_raices 16 24
```

1. Con `do`: dos `let … ← raiz …` y un `return`.
2. Con `>>=`: cada línea es `… >>= fun x ↦ …`.
3. Activa las tres últimas líneas. Si `rfl` no cierra, prueba `by simp [suma_de_raices, suma_de_raices']`.
4. Prueba `#eval` con no cuadrados y mira dónde se corta.

**Qué observar:** `16` y `25` da `some 9`, `16` y `24` da `none`; `rfl` acepta que `do` y `>>=` son lo mismo; y no escribiste ningún `if` para el fallo.

**Solución**

```
def raiz (n : ℕ) : Option ℕ :=
  if Nat.sqrt n * Nat.sqrt n = n then some (Nat.sqrt n) else none

def suma_de_raices (a b : ℕ) : Option ℕ := do
  let x ← raiz a
  let y ← raiz b
  return x + y

def suma_de_raices' (a b : ℕ) : Option ℕ :=
  raiz a >>= fun x ↦
    raiz b >>= fun y ↦
      pure (x + y)

example (a b : ℕ) : suma_de_raices a b = suma_de_raices' a b := rfl

#eval suma_de_raices 16 25
#eval suma_de_raices 16 24
```

La salida es `some 9` y `none`.

## La mónada del azar finito, programada y demostrada

> **Imagínalo así.** Una lotería de dos etapas: se tira un dado y, según el número, otra moneda. `bind` suma la probabilidad de un resultado por **todos los caminos**: la de cada cara multiplicada por la de la segunda etapa desde esa cara.

En papel (día 173): **las distribuciones finitas forman una mónada**. `pure a` pone todo en `a`, y `bind p f` da a cada `b` la probabilidad $\sum_{a} p(a)\, f(a)(b)$. En Lean, con `ℚ` para cuentas exactas:

```
abbrev DistF (α : Type) := α → ℚ

def DistF.pure {α : Type} [DecidableEq α] (a : α) : DistF α :=
  fun x ↦ if x = a then 1 else 0

def DistF.bind {α β : Type} [Fintype α] (p : DistF α) (f : α → DistF β) : DistF β :=
  fun b ↦ ∑ a, p a * f a b

def DistF.prob {α : Type} [Fintype α] (p : DistF α) (A : α → Prop) [DecidablePred A] : ℚ :=
  ∑ a, if A a then p a else 0

def dado : DistF (Fin 6) := fun _ ↦ 1 / 6
def moneda : DistF Bool := fun _ ↦ 1 / 2

def dosDados : DistF (Fin 6 × Fin 6) :=
  DistF.bind dado (fun a ↦ DistF.bind dado (fun b ↦ DistF.pure (a, b)))

#eval DistF.prob dado (fun i ↦ i.val + 1 ≥ 5)
#eval DistF.prob moneda (fun b ↦ b = true)
#eval DistF.prob dosDados (fun ab ↦ ab.1.val + ab.2.val + 2 = 7)
```

```
1 / 3
1 / 2
1 / 6
```

(`abbrev` hace que `p a` se entienda como aplicar una función. `DecidableEq α` dice que se puede decidir si dos elementos de `α` son iguales (hace falta para el `if x = a`). `Fintype α` dice que `α` es finito y recorrible, lo que permite `∑ a, …`. La cara del dado es `i.val + 1`.) El dado sale 5 o 6 con 1/3, la moneda cara con 1/2 y dos dados suman 7 con 1/6 (6 de 36). Exactas.

La identidad por la izquierda es la primera ley:

```
abbrev DistF (α : Type) := α → ℚ

def DistF.pure {α : Type} [DecidableEq α] (a : α) : DistF α :=
  fun x ↦ if x = a then 1 else 0

def DistF.bind {α β : Type} [Fintype α] (p : DistF α) (f : α → DistF β) : DistF β :=
  fun b ↦ ∑ a, p a * f a b

theorem DistF.pure_bind {α β : Type} [Fintype α] [DecidableEq α] (a : α) (f : α → DistF β) :
    DistF.bind (DistF.pure a) f = f a := by
  funext b
  unfold DistF.bind DistF.pure
  simp only [ite_mul, one_mul, zero_mul]
  rw [Finset.sum_ite_eq' Finset.univ a]
  simp
```

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| Dos distribuciones son iguales si coinciden en cada $b$. | `funext b` | `⊢ DistF.bind (DistF.pure a) f b = f a b` |
| Abrir las definiciones: $\sum_x (\text{si } x = a \text{ entonces } 1 \text{ si no } 0) \cdot f(x)(b)$. | `unfold DistF.bind DistF.pure` | `⊢ ∑ a_1, (if a_1 = a then 1 else 0) * f a_1 b = f a b` |
| Cada término es $f(x)(b)$ si $x = a$ y $0$ si no. | `simp only [ite_mul, one_mul, zero_mul]` | `⊢ (∑ x, if x = a then f x b else 0) = f a b` |
| Solo sobrevive el término $x = a$. | `rw [Finset.sum_ite_eq' Finset.univ a]` | `⊢ (if a ∈ Finset.univ then f a b else 0) = f a b` |
| Y $a$ está en el conjunto de todos. | `simp` | **No quedan metas** |

La clave es `Finset.sum_ite_eq'`: una suma donde solo un término no es cero vale ese término (`Finset.univ` es «todos»).

La asociatividad es la interesante:

$$
\sum_{b}\Big(\sum_{a} p(a)\,f(a)(b)\Big) g(b)(c) \;=\; \sum_{a} p(a)\Big(\sum_{b} f(a)(b)\, g(b)(c)\Big).\tag{12.1}
$$

A la izquierda se suma primero sobre `a`; a la derecha, sobre `b`. Una vez repartidos los productos es **intercambiar dos sumas**, `Finset.sum_comm`:

```
abbrev DistF (α : Type) := α → ℚ

def DistF.bind {α β : Type} [Fintype α] (p : DistF α) (f : α → DistF β) : DistF β :=
  fun b ↦ ∑ a, p a * f a b

theorem DistF.bind_assoc {α β γ : Type} [Fintype α] [Fintype β]
    (p : DistF α) (f : α → DistF β) (g : β → DistF γ) :
    DistF.bind (DistF.bind p f) g = DistF.bind p (fun a ↦ DistF.bind (f a) g) := by
  funext c
  simp only [DistF.bind]
  simp only [Finset.sum_mul, Finset.mul_sum, mul_assoc]
  exact Finset.sum_comm
```

Tras el primer `simp only` la meta es `∑ a, (∑ a_1, p a_1 * f a_1 a) * g a c = ∑ a, p a * ∑ a_1, f a a_1 * g a_1 c`. Tras el segundo (`Finset.sum_mul` y `Finset.mul_sum` meten los factores; `mul_assoc` reagrupa) queda `⊢ ∑ x, ∑ x_1, p x_1 * (f x_1 x * g x c) = ∑ x, ∑ i, p x * (f x i * g i c)`: dos sumas dobles con el mismo término en otro orden, justo `Finset.sum_comm`.

*Diagrama: **Intercambiar dos sumas.** Una cuadrícula con los índices `a` en las filas y `b` en las columnas, y en cada celda el producto `p a * f a b * g b c`. A la izquierda se suma cada columna y después se suman las columnas; a la derecha se suma cada fila y después se suman las filas. La suma total es la misma: es lo que dice `Finset.sum_comm`, y es la asociatividad de `bind`.* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-7))

¿Por qué no `instance : Monad DistF`, con `do`? Lean lo rechaza:

```
abbrev DistF (α : Type) := α → ℚ

def DistF.pure {α : Type} [DecidableEq α] (a : α) : DistF α :=
  fun x ↦ if x = a then 1 else 0

def DistF.bind {α β : Type} [Fintype α] (p : DistF α) (f : α → DistF β) : DistF β :=
  fun b ↦ ∑ a, p a * f a b

instance : Monad DistF where
  pure := DistF.pure
  bind := DistF.bind
```

```
error: failed to synthesize instance of type class
  DecidableEq α✝

error: failed to synthesize instance of type class
  Fintype α✝
```

`Monad` pide `pure` y `bind` **para todo tipo `α`**; `DistF.pure` necesita `DecidableEq` y `DistF.bind` necesita `Fintype`. Por eso el día 173 es de **conjuntos finitos**. Mathlib usa algo más general, la **función de masa de probabilidad** (*probability mass function*, **PMF**), que sí es `Monad` y `LawfulMonad`:

```
#synth Monad PMF
#synth LawfulMonad PMF
#check @PMF.pure_bind
#check @PMF.bind_apply
```

```
PMF.instMonad
PMF.instLawfulMonad
@PMF.pure_bind : ∀ {α : Type u_1} {β : Type u_2} (a : α) (f : α → PMF β), (PMF.pure a).bind f = f a
@PMF.bind_apply : ∀ {α : Type u_1} {β : Type u_2} (p : PMF α) (f : α → PMF β) (b : β),
  (p.bind f) b = ∑' (a : α), p a * (f a) b
```

`PMF α` es una función de `α` en `ℝ≥0∞` (los reales no negativos con un `∞` añadido) con suma 1, y `bind_apply` usa una suma infinita (`∑'`). Cuesta más, pero permite `do`.

### Práctica (en el navegador): Definir la mónada de las distribuciones finitas y demostrar una de sus leyes

En [live.lean-lang.org](https://live.lean-lang.org/) (con `import Mathlib`), pega este plano con la ley vacía:

```
abbrev DistF (α : Type) := α → ℚ

def DistF.pure {α : Type} [DecidableEq α] (a : α) : DistF α :=
  fun x ↦ if x = a then 1 else 0

def DistF.bind {α β : Type} [Fintype α] (p : DistF α) (f : α → DistF β) : DistF β :=
  fun b ↦ ∑ a, p a * f a b

def dado : DistF (Fin 6) := fun _ ↦ 1 / 6
def moneda : DistF Bool := fun _ ↦ 1 / 2

def DistF.prob {α : Type} [Fintype α] (p : DistF α) (A : α → Prop) [DecidablePred A] : ℚ :=
  ∑ a, if A a then p a else 0

-- 1. ¿Cuánto vale la probabilidad de «cara» y «sale 6» a la vez?
def dadoYMoneda : DistF (Fin 6 × Bool) :=
  DistF.bind dado (fun d ↦ DistF.bind moneda (fun m ↦ DistF.pure (d, m)))

#eval DistF.prob dadoYMoneda (fun x ↦ x.1.val = 5 ∧ x.2 = true)

-- 2. Una ley: identidad por la derecha.
theorem DistF.bind_pure {α : Type} [Fintype α] [DecidableEq α] (p : DistF α) :
    DistF.bind p DistF.pure = p := by
  sorry

-- 3. Opcional: asociatividad (intercambiar dos sumas).
theorem DistF.bind_assoc {α β γ : Type} [Fintype α] [Fintype β]
    (p : DistF α) (f : α → DistF β) (g : β → DistF γ) :
    DistF.bind (DistF.bind p f) g = DistF.bind p (fun a ↦ DistF.bind (f a) g) := by
  sorry
```

1. Calcula a mano la primera probabilidad ($1/6$ por $1/2$) y compárala.
2. Empieza con `funext b` y `unfold DistF.bind DistF.pure`: es una suma con un `if`.
3. Reescribe con `mul_ite`, `mul_one`, `mul_zero` y cierra con `Finset.sum_ite_eq`.
4. Prueba también `simp [DistF.bind, DistF.pure]`.
5. Opcional: en `bind_assoc`, empieza con `funext c` y `simp only [DistF.bind]`; reparte con `simp only [Finset.sum_mul, Finset.mul_sum, mul_assoc]` y cierra con `exact Finset.sum_comm`.

**Qué observar:** que se mueve un factor dentro de la suma y sobrevive el único término no nulo, mientras que la asociatividad necesita **intercambiar dos sumas**.

**Solución**

```
abbrev DistF (α : Type) := α → ℚ

def DistF.pure {α : Type} [DecidableEq α] (a : α) : DistF α :=
  fun x ↦ if x = a then 1 else 0

def DistF.bind {α β : Type} [Fintype α] (p : DistF α) (f : α → DistF β) : DistF β :=
  fun b ↦ ∑ a, p a * f a b

def dado : DistF (Fin 6) := fun _ ↦ 1 / 6
def moneda : DistF Bool := fun _ ↦ 1 / 2

def DistF.prob {α : Type} [Fintype α] (p : DistF α) (A : α → Prop) [DecidablePred A] : ℚ :=
  ∑ a, if A a then p a else 0

def dadoYMoneda : DistF (Fin 6 × Bool) :=
  DistF.bind dado (fun d ↦ DistF.bind moneda (fun m ↦ DistF.pure (d, m)))

#eval DistF.prob dadoYMoneda (fun x ↦ x.1.val = 5 ∧ x.2 = true)

theorem DistF.bind_pure {α : Type} [Fintype α] [DecidableEq α] (p : DistF α) :
    DistF.bind p DistF.pure = p := by
  funext b
  unfold DistF.bind DistF.pure
  simp only [mul_ite, mul_one, mul_zero]
  rw [Finset.sum_ite_eq Finset.univ b]
  simp

theorem DistF.bind_assoc {α β γ : Type} [Fintype α] [Fintype β]
    (p : DistF α) (f : α → DistF β) (g : β → DistF γ) :
    DistF.bind (DistF.bind p f) g = DistF.bind p (fun a ↦ DistF.bind (f a) g) := by
  funext c
  simp only [DistF.bind]
  simp only [Finset.sum_mul, Finset.mul_sum, mul_assoc]
  exact Finset.sum_comm
```

La salida del `#eval` es `1 / 12`.

## La mónada de Giry en Mathlib

> **Imagínalo así.** Un promedio de promedios. Si primero eliges al azar una urna y luego sacas una bola de esa urna, el resultado es un solo azar que mezcla los dos. Es `DistF` con **integrales** en vez de sumas: sumar sobre infinitos puntos.

El día 237: **las medidas de probabilidad sobre un espacio medible forman una mónada en la categoría de los espacios medibles** (la mónada de Giry). Mathlib trae la versión con **todas** las medidas (`Measure`); la de probabilidad es la restricción del día 237 a las que suman 1. `MeasCat` tiene como objetos los espacios medibles ([cap. 11](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html), [Teoría de la medida](https://aaramirez.github.io/medida/02-sigma-algebras.html)) y como flechas las funciones medibles. Mathlib la trae:

```
open MeasureTheory

#check @MeasCat.Giry
#check @MeasCat.Integral
#check @Measure.bind
#check @Measure.dirac
```

```
MeasCat.Giry : CategoryTheory.Monad MeasCat
MeasCat.Integral : MeasCat.Giry.Algebra
@Measure.bind : {α : Type u_1} → {β : Type u_2} → {mα : MeasurableSpace α} → {mβ : MeasurableSpace β} →
  Measure α → (α → Measure β) → Measure β
@Measure.dirac : {α : Type u_1} → [inst : MeasurableSpace α] → α → Measure α
```

`MeasCat.Giry` es una `CategoryTheory.Monad MeasCat`; `Measure.dirac a` pone toda la masa en `a` (el `pure`); `Measure.bind m f` aplica `f` a cada punto y promedia con `m`; y `MeasCat.Integral` es una **álgebra** de esa mónada (una forma de «colapsar» `T X` en `X`, aquí integrando). `Measure.bind_apply` dice que, para `s` medible y `f` casi en todas partes medible, `(m.bind f) s = ∫⁻ a, f a s ∂m`: `DistF.bind` con `∑ a` cambiada por `∫⁻ a ∂m`.

| Azar finito (`DistF`) | Azar general (Mathlib) |
|---|---|
| `DistF α` | `Measure α` (todas las medidas; las de probabilidad, con `IsProbabilityMeasure`, suman 1) |
| `DistF.pure a` | `Measure.dirac a` |
| `DistF.bind p f` | `Measure.bind p f` |
| `(bind p f) b = ∑ a, p a * f a b` | `(m.bind f) s = ∫⁻ a, f a s ∂m` (`Measure.bind_apply`, para `s` medible y `f` casi en todas partes medible) |
| `pure_bind`: sin hipótesis | `Measure.dirac_bind`: pide que `f` sea medible |
| `bind_pure`: sin hipótesis | `Measure.bind_dirac`: sin hipótesis |
| `bind_assoc`: `Finset.sum_comm` | `Measure.bind_bind`: pide medibilidad; el fondo es Fubini (cambiar el orden de dos integrales) |

La diferencia clave es la **medibilidad**: `f` debe ser medible para que `bind` tenga sentido. En un espacio **discreto** como `ℕ` toda función lo es (`measurable_from_nat`) y las leyes son de una línea:

```
open MeasureTheory

example (a : ℕ) (f : ℕ → Measure ℕ) : (Measure.dirac a).bind f = f a :=
  Measure.dirac_bind measurable_from_nat a

example (m : Measure ℕ) : m.bind Measure.dirac = m :=
  Measure.bind_dirac

example (m : Measure ℕ) (f g : ℕ → Measure ℕ) :
    (m.bind f).bind g = m.bind fun a ↦ (f a).bind g :=
  Measure.bind_bind measurable_from_nat.aemeasurable measurable_from_nat.aemeasurable

#check @lintegral_lintegral_swap
```

`Measure.bind_bind` pide `AEMeasurable` («casi en todas partes», [cap. 11](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html)); en `ℕ` se cumple solo. En general, la asociatividad es el teorema de **Fubini** (`lintegral_lintegral_swap`, con medida s-finita: una medida que es suma numerable de medidas finitas), el papel de `Finset.sum_comm`. **Fubini es `sum_comm` con integrales.** (`#print axioms MeasCat.Giry` da `[propext, Classical.choice, Quot.sound]`: lógica clásica, [cap. 2](https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html).)

## Un lenguaje pequeño: sintaxis, tipos e inducción sobre las reglas

> **Imagínalo así.** El gramático y el inspector. La **sintaxis** dice qué frases se pueden escribir. El **sistema de tipos** es un inspector que dice de qué clase es la frase («un número», «un sí o no») o la rechaza. La **evaluación** da un valor. La seguridad dice que lo aprobado evalúa a un valor de la clase prometida.

Los programas también son datos: tipos inductivos ([cap. 6](https://aaramirez.github.io/lean/06-induccion.html)). El lenguaje tiene números, valores de verdad, suma, `<` y «si». Su **sintaxis** (*syntax*) es el tipo `Tm`:

```
inductive Ty where
  | nat
  | bool

inductive Tm where
  | num : ℕ → Tm
  | tt : Tm
  | ff : Tm
  | suma : Tm → Tm → Tm
  | menor : Tm → Tm → Tm
  | si : Tm → Tm → Tm → Tm
```

Un **juicio de tipos** (*typing judgment*) dice «`t` tiene tipo `T`» y se define por **reglas de inferencia** (*inference rules*): «si valen estas premisas, vale esta conclusión». Es un predicado inductivo, como `Par` del [cap. 6](https://aaramirez.github.io/lean/06-induccion.html):

```
inductive Ty where
  | nat
  | bool

inductive Tm where
  | num : ℕ → Tm
  | tt : Tm
  | ff : Tm
  | suma : Tm → Tm → Tm
  | menor : Tm → Tm → Tm
  | si : Tm → Tm → Tm → Tm

inductive Tipado : Tm → Ty → Prop where
  | num (n : ℕ) : Tipado (.num n) .nat
  | tt : Tipado .tt .bool
  | ff : Tipado .ff .bool
  | suma {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.suma a b) .nat
  | menor {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.menor a b) .bool
  | si {c a b : Tm} {T : Ty} :
      Tipado c .bool → Tipado a T → Tipado b T → Tipado (.si c a b) T

def ejemplo : Tm :=
  .si (.menor (.num 1) (.num 2)) (.num 10) (.suma (.num 3) (.num 4))

theorem ejemplo_nat : Tipado ejemplo .nat :=
  Tipado.si (Tipado.menor (Tipado.num 1) (Tipado.num 2)) (Tipado.num 10)
    (Tipado.suma (Tipado.num 3) (Tipado.num 4))
```

`ejemplo_nat` es la **derivación** (*derivation*): un árbol de reglas. El `si` pide condición `bool` y ramas del **mismo** tipo. Un término mal tipado no deja construirla:

```
inductive Ty where
  | nat
  | bool

inductive Tm where
  | num : ℕ → Tm
  | tt : Tm
  | ff : Tm
  | suma : Tm → Tm → Tm
  | menor : Tm → Tm → Tm
  | si : Tm → Tm → Tm → Tm

inductive Tipado : Tm → Ty → Prop where
  | num (n : ℕ) : Tipado (.num n) .nat
  | tt : Tipado .tt .bool
  | ff : Tipado .ff .bool
  | suma {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.suma a b) .nat
  | menor {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.menor a b) .bool
  | si {c a b : Tm} {T : Ty} :
      Tipado c .bool → Tipado a T → Tipado b T → Tipado (.si c a b) T

example : Tipado (.suma (.num 1) .tt) .nat :=
  Tipado.suma (Tipado.num 1) Tipado.tt
```

```
error: Application type mismatch: The argument
  Tipado.tt
has type
  Tipado Tm.tt Ty.bool
but is expected to have type
  Tipado Tm.tt Ty.nat
in the application
  Tipado.suma (Tipado.num 1) Tipado.tt
```

La regla `suma` esperaba `nat` y `tt` es `bool`: el inspector rechaza la frase.

*Diagrama: **La derivación de `ejemplo`.** El árbol de reglas: en la raíz, `si` concluye `nat`; sus tres premisas son la condición (`menor`, `bool`, con dos hojas `num`) y las dos ramas (`num 10` y `suma`, las dos `nat`, esta última con dos hojas `num`). Cada nodo lleva el nombre de la regla del `inductive Tipado`. En Lean el árbol es el término `Tipado.si (Tipado.menor …) …`.* ([ver el diagrama](https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-diagrama-8))

El primer teorema: **todo término bien tipado tiene un único tipo** (día 135, sin variables). Es inducción sobre la derivación (como `Par`, cap. 6): un caso por regla, y `cases` invierte la segunda derivación:

```
inductive Ty where
  | nat
  | bool

inductive Tm where
  | num : ℕ → Tm
  | tt : Tm
  | ff : Tm
  | suma : Tm → Tm → Tm
  | menor : Tm → Tm → Tm
  | si : Tm → Tm → Tm → Tm

inductive Tipado : Tm → Ty → Prop where
  | num (n : ℕ) : Tipado (.num n) .nat
  | tt : Tipado .tt .bool
  | ff : Tipado .ff .bool
  | suma {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.suma a b) .nat
  | menor {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.menor a b) .bool
  | si {c a b : Tm} {T : Ty} :
      Tipado c .bool → Tipado a T → Tipado b T → Tipado (.si c a b) T

theorem t2dia135_un_solo_tipo {t : Tm} {A B : Ty} (h₁ : Tipado t A) (h₂ : Tipado t B) :
    A = B := by
  induction h₁ generalizing B with
  | num n => cases h₂; rfl
  | tt => cases h₂; rfl
  | ff => cases h₂; rfl
  | suma _ _ _ _ => cases h₂; rfl
  | menor _ _ _ _ => cases h₂; rfl
  | @si c a b T hc ha hb ihc iha ihb =>
    cases h₂ with
    | si _ ha' _ => exact iha ha'
```

`generalizing B` hace que la hipótesis de inducción sirva para **cualquier** `B`. En los cinco casos donde no hace falta la hipótesis de inducción, `cases h₂` muestra que la segunda derivación usa la misma regla y los tipos coinciden (`rfl`). En `si`, la segunda también termina en `si`, con `ha' : Tipado a B`, y `iha ha'` da `T = B`:

| En papel | En Lean | Panel después de la línea |  |
|---|---|---|---|
| Inducción sobre la derivación de que `t` tiene tipo `A`. | `induction h₁ generalizing B with` | un caso por regla |  |
| Caso `si`: la segunda derivación también termina en `si`. | `\ | @si c a b T hc ha hb ihc iha ihb =>` | `iha : ∀ {B}, Tipado a B → T = B`; meta `T = B` |
| Invertir la segunda derivación. | `cases h₂ with` | `ha' : Tipado a B`; meta `T = B` |  |
| La rama `a` tiene tipo `T` y `B`: por hipótesis de inducción son iguales. | `\ | si _ ha' _ => exact iha ha'` | **No quedan metas** |

Ahora **evaluar**. Un valor es un número o un booleano y `eval` devuelve `Option Val`. Se escribe con `do` (sección 3):

```
inductive Tm where
  | num : ℕ → Tm
  | tt : Tm
  | ff : Tm
  | suma : Tm → Tm → Tm
  | menor : Tm → Tm → Tm
  | si : Tm → Tm → Tm → Tm

inductive Val where
  | n : ℕ → Val
  | b : Bool → Val
  deriving Repr

def eval : Tm → Option Val
  | .num n => some (.n n)
  | .tt => some (.b true)
  | .ff => some (.b false)
  | .suma a b => do
      let va ← eval a
      let vb ← eval b
      match va, vb with
      | .n x, .n y => return .n (x + y)
      | _, _ => none
  | .menor a b => do
      let va ← eval a
      let vb ← eval b
      match va, vb with
      | .n x, .n y => return .b (decide (x < y))
      | _, _ => none
  | .si c a b => do
      let vc ← eval c
      match vc with
      | .b true => eval a
      | .b false => eval b
      | _ => none

#eval eval (.si (.menor (.num 1) (.num 2)) (.num 10) (.suma (.num 3) (.num 4)))
#eval eval (.suma (.num 1) .tt)
```

```
some (Val.n 10)
none
```

La primera da 10 (`1 < 2`); la segunda `none`: sumar un número y un booleano no tiene sentido. **Eso no debería pasar con un término bien tipado**, y es el teorema de seguridad: **un término con tipo evalúa a un valor del tipo prometido**.

```
inductive Ty where
  | nat
  | bool

inductive Tm where
  | num : ℕ → Tm
  | tt : Tm
  | ff : Tm
  | suma : Tm → Tm → Tm
  | menor : Tm → Tm → Tm
  | si : Tm → Tm → Tm → Tm

inductive Tipado : Tm → Ty → Prop where
  | num (n : ℕ) : Tipado (.num n) .nat
  | tt : Tipado .tt .bool
  | ff : Tipado .ff .bool
  | suma {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.suma a b) .nat
  | menor {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.menor a b) .bool
  | si {c a b : Tm} {T : Ty} :
      Tipado c .bool → Tipado a T → Tipado b T → Tipado (.si c a b) T

inductive Val where
  | n : ℕ → Val
  | b : Bool → Val

def Val.tipo : Val → Ty
  | .n _ => .nat
  | .b _ => .bool

def eval : Tm → Option Val
  | .num n => some (.n n)
  | .tt => some (.b true)
  | .ff => some (.b false)
  | .suma a b => do
      let va ← eval a
      let vb ← eval b
      match va, vb with
      | .n x, .n y => return .n (x + y)
      | _, _ => none
  | .menor a b => do
      let va ← eval a
      let vb ← eval b
      match va, vb with
      | .n x, .n y => return .b (decide (x < y))
      | _, _ => none
  | .si c a b => do
      let vc ← eval c
      match vc with
      | .b true => eval a
      | .b false => eval b
      | _ => none

theorem es_nat {v : Val} (h : v.tipo = .nat) : ∃ x, v = .n x := by
  cases v with
  | n x => exact ⟨x, rfl⟩
  | b _ => cases h

theorem es_bool {v : Val} (h : v.tipo = .bool) : ∃ c, v = .b c := by
  cases v with
  | n _ => cases h
  | b c => exact ⟨c, rfl⟩

theorem seguridad {t : Tm} {T : Ty} (h : Tipado t T) :
    ∃ v, eval t = some v ∧ v.tipo = T := by
  induction h with
  | num n => exact ⟨.n n, rfl, rfl⟩
  | tt => exact ⟨.b true, rfl, rfl⟩
  | ff => exact ⟨.b false, rfl, rfl⟩
  | @suma a b ha hb iha ihb =>
    obtain ⟨va, hva, hta⟩ := iha
    obtain ⟨vb, hvb, htb⟩ := ihb
    obtain ⟨x, rfl⟩ := es_nat hta
    obtain ⟨y, rfl⟩ := es_nat htb
    exact ⟨.n (x + y), by simp [eval, hva, hvb], rfl⟩
  | @menor a b ha hb iha ihb =>
    obtain ⟨va, hva, hta⟩ := iha
    obtain ⟨vb, hvb, htb⟩ := ihb
    obtain ⟨x, rfl⟩ := es_nat hta
    obtain ⟨y, rfl⟩ := es_nat htb
    exact ⟨.b (decide (x < y)), by simp [eval, hva, hvb], rfl⟩
  | @si c a b T hc ha hb ihc iha ihb =>
    obtain ⟨vc, hvc, htc⟩ := ihc
    obtain ⟨va, hva, hta⟩ := iha
    obtain ⟨vb, hvb, htb⟩ := ihb
    obtain ⟨c, rfl⟩ := es_bool htc
    cases c
    · exact ⟨vb, by simp [eval, hvc, hvb], htb⟩
    · exact ⟨va, by simp [eval, hvc, hva], hta⟩
```

Otra inducción sobre la derivación. En `suma`, las hipótesis dicen que `a` y `b` evalúan a `va` y `vb` de tipo `nat`; `es_nat` los vuelve `Val.n x` y `Val.n y` (`obtain ⟨x, rfl⟩`), y `simp [eval, hva, hvb]` calcula. En `si` se usa la regla clave: las dos ramas tienen el **mismo** `T`, sea cual sea la elegida.

(Que un término sin tipo no tiene derivación se prueba con `cases`, como `no_par_uno` del cap. 6. La seguridad con variables y funciones son los días 134 a 155 del tomo 2. [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html) cuenta los sistemas de tipos.)

El último laboratorio construye la derivación regla por regla.

> **Laboratorio interactivo: Un árbol de tipos: construye la derivación de un término eligiendo reglas**
>
> Elige un término (algunos son válidos y otros no tienen tipo). El árbol empieza con una meta abierta: «`t : ?`». En cada meta abierta elige una regla del `inductive Tipado`; si la regla concluye otra cosa que el término, el simulador muestra el error de Lean con su lectura, y si sirve, abre las metas de sus premisas. Cuando todas las hojas se cierran aparece el término de Lean que se acaba de construir. Panel simulado: el Lean verdadero está en la práctica.
>
> Panel simulado: el Lean verdadero está en la práctica. Los mensajes de error son los que da Lean con estas reglas.
>
> Se usa en la página: https://aaramirez.github.io/lean/12-categorias-y-monadas.html#12-lab-4

## Qué partes del tomo 2 no están formalizadas

El tomo 2 va de las categorías a un lenguaje de programación probabilística. Los nombres de Mathlib se comprobaron con `#check`; «por revisar» es que no se encontró aquí, no que no exista en otro proyecto.

| Parte del tomo 2 | Qué hay en Mathlib | Estado |
|---|---|---|
| 1. Monoides, órdenes y categorías | `CategoryTheory.Category`, `Quiver.SingleObj` (un monoide es una categoría de un objeto), la categoría de un orden (`homOfLE`) | En Mathlib. El día 15 se hizo aquí. FinStoch (matrices estocásticas): por revisar |
| 2. Funtores, naturalidad y Yoneda | `CategoryTheory.Functor`, `Functor.Full`, `Functor.Faithful`, `NatTrans`, `CategoryTheory.Equivalence`, `yoneda`, `yonedaEquiv` | En Mathlib. El día 42 (funtor lista) está en `ofTypeFunctor List` |
| 3. Límites, adjunciones e inducción | `Limits.HasLimits`, `Adjunction`, `isRightAdjoint_of_preservesLimits_of_solutionSetCondition`, `Functor.pointwiseLeftKanExtension`, `Endofunctor.Algebra` y `Endofunctor.Coalgebra` | En Mathlib |
| 4. Monoidales, cerradas y cálculo λ | `MonoidalCategory`, `CartesianMonoidalCategory`, `MonoidalClosed` | Categorías en Mathlib. Cálculo λ con tipos: no se encontró una biblioteca en Mathlib, por revisar. Aquí se hizo un lenguaje pequeño sin variables |
| 5. Mónadas | `CategoryTheory.Monad`, `Kleisli`, `Monad.Algebra`, `Adjunction.toMonad`, `ofTypeMonad`, `PMF` (con `Monad`) | En Mathlib. Los días 157 y 173 se hicieron aquí. Fuerza y conmutatividad: por revisar |
| 6. Borelianos estándar, núcleos y medidas s-finitas | `StandardBorelSpace`, `ProbabilityTheory.Kernel`, `IsSFiniteKernel`, `MeasureTheory.SFinite` | En Mathlib |
| 7. La mónada de Giry y su límite | `MeasCat.Giry`, `MeasCat.Integral`, `Measure.bind`, `Measure.dirac` | La mónada y su álgebra están. «Meas no es cerrada» (la pared): por revisar |
| 8. Categorías de Markov | `MarkovCategory`, `CopyDiscardCategory` (los módulos `CategoryTheory.MarkovCategory` y `CopyDiscardCategory`) | La definición está; los teoremas de independencia y condicionamiento de los días 273 a 295: por revisar |
| 9. Espacios cuasi-borelianos | No se encontró nada en Mathlib | Por revisar |
| 10. El lenguaje de programación probabilística | No se encontró nada en Mathlib | Por revisar. Es el destino del tomo 2; aquí solo queda su versión sin azar y sin variables |

Dos lecciones. **Estar en Mathlib no es tener el teorema del tomo**: `MarkovCategory` existe, pero los teoremas de los días 273 a 295 se leen enunciado por enunciado, como en el [cap. 11](https://aaramirez.github.io/lean/11-medida-y-probabilidad.html). Y **faltar en Mathlib no es faltar en el mundo**: queda «por revisar». El [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html) muestra cómo empezar un proyecto propio.

## Ejercicios

**Ejercicio 12.1** ★☆☆. En cualquier categoría, demuestra que `f ≫ 𝟙 Y ≫ g = f ≫ g`.

**Pista.** Es una ley de la identidad: `Category.id_comp` dice que `𝟙 Y ≫ g = g`.

**Solución**

```
open CategoryTheory

example {C : Type*} [Category C] {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z) :
    f ≫ 𝟙 Y ≫ g = f ≫ g := by
  rw [Category.id_comp]
```

También `simp` o `aesop_cat` lo cierran.

**Ejercicio 12.2** ★☆☆. Escribe con `do` una función `siguienteDoble (n : ℕ) : Option ℕ`: `none` si `n = 0` y, si no, el doble de `n - 1` (con `restaUno`). Escríbela también con `>>=` y comprueba con `rfl`.

**Pista**

`restaUno n` da `none` si `n = 0`. Con `do`: `let m ← restaUno n` y `return 2 * m`.

**Solución**

```
def restaUno (n : ℕ) : Option ℕ :=
  if n = 0 then none else some (n - 1)

def siguienteDoble (n : ℕ) : Option ℕ := do
  let m ← restaUno n
  return 2 * m

def siguienteDoble' (n : ℕ) : Option ℕ :=
  restaUno n >>= fun m ↦ pure (2 * m)

example (n : ℕ) : siguienteDoble n = siguienteDoble' n := rfl
```

**Ejercicio 12.3** ★★☆. Demuestra la ley que falta de la mónada de las distribuciones finitas, la identidad por la derecha: `DistF.bind p DistF.pure = p`.

**Pista.** Es la práctica de la sección 4. Después de `funext b`, el término `p a * (if b = a then 1 else 0)` se simplifica con `mul_ite`, `mul_one` y `mul_zero`; la suma se cierra con `Finset.sum_ite_eq`.

**Solución**

```
abbrev DistF (α : Type) := α → ℚ

def DistF.pure {α : Type} [DecidableEq α] (a : α) : DistF α :=
  fun x ↦ if x = a then 1 else 0

def DistF.bind {α β : Type} [Fintype α] (p : DistF α) (f : α → DistF β) : DistF β :=
  fun b ↦ ∑ a, p a * f a b

theorem DistF.bind_pure {α : Type} [Fintype α] [DecidableEq α] (p : DistF α) :
    DistF.bind p DistF.pure = p := by
  funext b
  unfold DistF.bind DistF.pure
  simp only [mul_ite, mul_one, mul_zero]
  rw [Finset.sum_ite_eq Finset.univ b]
  simp
```

**Ejercicio 12.4** ★★★. En el lenguaje pequeño, demuestra que `suma (num 1) tt` no tiene tipo: para todo `T`, `¬ Tipado (.suma (.num 1) .tt) T`.

**Pista.** Introduce la derivación y haz `cases` sobre ella: la única regla que concluye sobre `suma` pide que `tt` tenga tipo `nat`. Haz `cases` otra vez sobre esa premisa.

**Solución**

```
inductive Ty where
  | nat
  | bool

inductive Tm where
  | num : ℕ → Tm
  | tt : Tm
  | ff : Tm
  | suma : Tm → Tm → Tm
  | menor : Tm → Tm → Tm
  | si : Tm → Tm → Tm → Tm

inductive Tipado : Tm → Ty → Prop where
  | num (n : ℕ) : Tipado (.num n) .nat
  | tt : Tipado .tt .bool
  | ff : Tipado .ff .bool
  | suma {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.suma a b) .nat
  | menor {a b : Tm} : Tipado a .nat → Tipado b .nat → Tipado (.menor a b) .bool
  | si {c a b : Tm} {T : Ty} :
      Tipado c .bool → Tipado a T → Tipado b T → Tipado (.si c a b) T

example (T : Ty) : ¬ Tipado (.suma (.num 1) .tt) T := by
  intro h
  cases h with
  | suma _ h2 => cases h2
```

## Con la IA

### Prompt para la IA: Ponme a prueba con diagramas

```
Dame cinco cuadrados de naturalidad o de funtores, escritos como metas de Lean (`F.map f ≫ α.app Y = …`). Para cada uno, yo diré qué `rw` o qué táctica (`simp`, `aesop_cat`) usaría y por qué. Corrige cada respuesta diciéndome qué parte de la forma de la meta debí mirar, sin darme la demostración completa.
```

### Prompt para la IA: Revisa mi mónada

```
Voy a pegar un `def` de `pure` y `bind` para un tipo propio. Dime cuál de las tres leyes (`pure_bind`, `bind_pure`, `bind_assoc`) crees que falla y dame un contraejemplo concreto con valores, sin escribir la demostración. Después dime cómo se vería en Lean el enunciado de esa ley para mi tipo.
```

## La idea clave

Una mónada encadena pasos que traen algo extra (un fallo, varias respuestas, un azar), y Lean une sus dos caras. Para programar, es la clase `Monad` con `pure` y `bind`, y `do` escribe cadenas de `bind`. Para demostrar, es una `CategoryTheory.Monad` con `η`, `μ` y tres leyes, y la de Giry de Mathlib es una. Las tres leyes (`pure_bind`, `bind_pure`, `bind_assoc`) son las mismas; en el azar finito se demuestran con `Finset.sum_ite_eq` y `Finset.sum_comm`. **En Lean la mónada con que programas y la que demuestras son la misma idea, escrita dos veces.**

## Pruébate

### Pruébate

- **¿Qué significa `f ≫ g` y en qué se diferencia de `g ∘ f`?**
  Respuesta: Significa «primero `f`, después `g`»; `g ∘ f` también aplica primero `f`, pero se escribe al revés: `≫` sigue el orden en que se dibujan las flechas.
- **¿Qué dice el cuadrado de naturalidad de `α : F ⟶ G`?**
  Respuesta: Que `F.map f ≫ α.app Y = α.app X ≫ G.map f` para toda flecha `f : X ⟶ Y`: los dos caminos de `F X` a `G Y` coinciden.
- **¿Por qué en `rw [← F.map_comp, ← F.map_comp, h]` hay dos `← F.map_comp`?**
  Respuesta: Porque `rw` reescribe solo las apariciones de la primera coincidencia; cada lado es una coincidencia distinta del patrón `F.map ?f ≫ F.map ?g`.
- **¿Qué hace la notación `do` con `let x ← e`?**
  Respuesta: Lo convierte en `e >>= fun x => …`, con el resto del programa como cuerpo de la función.
- **¿Cuáles son las tres leyes de `LawfulMonad` y cómo se llaman en Lean?**
  Respuesta: Identidad por la izquierda (`pure_bind`), por la derecha (`bind_pure`) y asociatividad (`bind_assoc`).
- **¿Por qué `DistF` no es una instancia de `Monad`, y qué sí lo es en Mathlib?**
  Respuesta: `Monad` pide `pure` y `bind` para todos los tipos, y `DistF` necesita `DecidableEq` y `Fintype`; en Mathlib la mónada de distribuciones es `PMF`.
- **¿Qué paso de la demostración de `DistF.bind_assoc` es «intercambiar dos sumas», y cuál es su análogo en la mónada de Giry?**
  Respuesta: `Finset.sum_comm`; en Giry es el teorema de Fubini (`lintegral_lintegral_swap`).
- **¿Qué dice el teorema de seguridad del lenguaje pequeño?**
  Respuesta: Que si un término tiene tipo `T`, `eval` lo evalúa a un valor y ese valor tiene tipo `T`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la categoría de Kleisli de una mónada y por qué las flechas `A → T B` se pueden componer?
   Pista: busca «Kleisli category monad composition».
2. ¿Qué es una álgebra de una mónada (la integral es una de la mónada de Giry) y qué es la categoría de Eilenberg-Moore?
   Pista: busca «Eilenberg-Moore algebra monad».
3. ¿Qué se rompe en `Measure.bind` si `f` no es medible, y qué hace Mathlib para que `bind` esté definido igual?
   Pista: mira la definición de `Measure.bind` en la documentación de Mathlib (usa `Measure.join` y `Measure.map`) y busca «Giry monad measurable kernel».
4. ¿Qué son las «mónadas conmutativas» y qué tienen que ver con Fubini y con poder reordenar las líneas de un `do`?
   Pista: busca «commutative monad Fubini».

## Para saber más

### Para saber más

- [Documentación de Mathlib: Category.Basic](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Category/Basic.html) · la definición de Category, ≫ y las leyes, en inglés
- [Documentación de Mathlib: Monad.Types](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monad/Types.html) · ofTypeMonad, el puente entre el Monad de programación y el de categorías, en inglés
- [Documentación de Mathlib: MeasCat](https://leanprover-community.github.io/mathlib4_docs/Mathlib/MeasureTheory/Category/MeasCat.html) · la categoría de espacios medibles y la mónada de Giry, en inglés
- [Documentación de Mathlib: PMF y su mónada](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Probability/ProbabilityMassFunction/Monad.html) · las distribuciones de probabilidad como mónada, en inglés
- [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) · el libro oficial para programar en Lean, con las mónadas y la notación do, en inglés
- [Theorem Proving in Lean 4: tipos inductivos](https://lean-lang.org/theorem_proving_in_lean4/inductive_types.html) · los predicados inductivos y la inducción sobre derivaciones, en inglés
- [Teoría de categorías: mónadas](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html) · la teoría en papel, en español
- [Teoría de categorías: categorías y programación](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) · las mónadas como forma de programar, en español
- [Lenguajes de programación: estado y efectos](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html) · los efectos de un programa y cómo las mónadas los ordenan, en español

---

# Un proyecto propio: formalizar un día de 365

*Una demostración suelta se escribe de una sentada; un proyecto se planifica. Este capítulo formaliza el día 50, los infinitos primos, de principio a fin: se elige bien, se prueba el enunciado con ejemplos, se escribe el plano con huecos (sorry) y su grafo de dependencias, se llenan los huecos, y se deja a GitHub revisando cada cambio. Después enseña a actualizar Mathlib sin romper nada y qué espera la comunidad de quien quiere aportar a la biblioteca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/13-proyecto-propio.html.

El material de Matemática está en proceso de curado: puede tener errores.

> **Imagínalo así.** Nadie levanta una casa poniendo ladrillos hasta que se acaban. Primero hay un **plano**: dice qué cuartos habrá, cuál se apoya en cuál y cuáles pueden construirse a la vez, y firma que, si cada cuarto sale bien, la casa se sostiene. Después se construye cuarto por cuarto, y un inspector revisa cada entrega. Formalizar un teorema largo funciona igual: el plano son los lemas enunciados y sin demostrar, y los huecos se llenan después.

Un proyecto es otra escala que un ejercicio: varios resultados que se apoyan unos en otros y que hay que poder volver a compilar dentro de un año. El ejemplo que recorre el capítulo es el que ya conoces del tomo 1 y que entró en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) como una sola línea de Mathlib. Esta vez lo hacemos nosotros, pieza por pieza. En papel:

**Observación 13.1** (La galería). **Día 50** (entró en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) con el nombre `Nat.exists_infinite_primes`; vuelve aquí como proyecto completo) y **día 39**, Cantor (entró en el [cap. 7](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html); aquí sirve de ejemplo de un día demasiado pequeño). Vienen del [tomo 1 de 365 demostraciones](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), en preparación.

**Teorema 13.2** (día 50, infinitos primos). Para todo natural $n$ existe un número primo $p$ con $n\le p$.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/lean/13-proyecto-propio.html#lean13-primos).** Sea $N=n!+1$. Primero, $N\ne1$, porque $n!\ge1$. Todo número distinto de 1 tiene algún divisor primo; sea $p$ el menor divisor de $N$ mayor que 1 (es primo). Veamos que $n\le p$. Si fuera $p<n$, entonces $p$ sería uno de los factores de $n!=1\cdot2\cdots n$, y dividiría a $n!$. Pero $p$ también divide a $N=n!+1$, así que divide a la diferencia $N-n!=1$, y ningún primo divide a 1. Esa contradicción prueba $n\le p$. $\blacksquare$

∎

## Elegir bien: tamaño, dependencias y qué hay en Mathlib

> **Imagínalo así.** Para cocinar para invitados por primera vez no se elige un banquete de siete tiempos sino un plato que cabe en una olla. Con los proyectos de Lean pasa lo mismo.

Tres preguntas, en este orden, separan un buen primer proyecto de uno que se atasca:

1. **Tamaño.** ¿La demostración cabe en una página y tiene de 3 a 6 pasos con vida propia? Menos es un ejercicio; más es un proyecto de equipo.
2. **Dependencias.** ¿Todo lo que el enunciado menciona existe ya en Mathlib (números, primos, divisibilidad), o hay que definir objetos nuevos?
3. **Qué hay en Mathlib.** Busca el teorema con las herramientas del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) (`exact?`, [Loogle](https://loogle.lean-lang.org/)). Si ya está, lo formalizas igual y comparas (sección 4).

*Diagrama: **¿Este día es un buen proyecto?** Tres preguntas en orden: tamaño, definiciones nuevas y si Mathlib ya lo trae. Un «no» a la primera pide partir el día en dos; un «sí» a la segunda lo vuelve un proyecto grande, con las definiciones primero.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-1))

La tabla aplica las preguntas a algunos días del tomo 1. Los nombres de Mathlib se comprobaron con `#check` en esta versión.

| Día | Lemas propios | Definiciones nuevas | En Mathlib | Veredicto |
|---|---|---|---|---|
| 39, Cantor | 1 | no | `Function.cantor_surjective` | demasiado pequeño: es un ejercicio del cap. 7 |
| 50, infinitos primos | 4 | no | `Nat.exists_infinite_primes` | tamaño ideal: este capítulo |
| 17, el corazón de $\sqrt2$ | 3 | no | `irrational_sqrt_two` (el teorema completo) | bueno: es la práctica |
| 46, división euclidiana | 3 | no | `Nat.div_add_mod`, `Nat.div_mod_unique` | bueno |
| 49, factorización única | muchos | sí: «producto de primos salvo el orden» | `Nat.primeFactorsList_unique` | grande: primero hay que definir qué es la lista |

## El enunciado primero: probarlo con ejemplos antes de demostrarlo

> **Imagínalo así.** Antes de cortar la tela se mide dos veces: un enunciado mal escrito es una tela mal cortada, y Lean coserá el traje equivocado sin avisar.

El primer archivo del proyecto contiene solo el enunciado, con un `sorry` donde irá la demostración. Si compila, el enunciado «tipa»: está bien escrito como texto de Lean. No dice nada todavía de si es el que querías.

```
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  sorry
```

Lean avisa que usa `sorry`, justo lo que se espera de un plano. Antes de demostrarlo, haz tres pruebas baratas.

**Con ejemplos concretos.** `#eval` calcula (con una proposición pequeña como `Nat.Prime 11` responde `true` o `false`), y `example` con un testigo comprueba un caso. En el día 50 se puede incluso mirar la idea de la demostración:

```
open Nat

#eval Nat.Prime 11
#eval (List.range 8).map (fun n ↦ (n ! + 1).minFac)
#eval (List.range 8).map (fun n ↦ decide (n ≤ (n ! + 1).minFac))

example : ∃ p, 10 ≤ p ∧ Nat.Prime p := ⟨11, by norm_num, by norm_num⟩
example : (7 ! + 1).minFac = 71 := by norm_num
```

```
true
[2, 2, 3, 7, 5, 11, 7, 71]
[true, true, true, true, true, true, true, true]
```

`n !` es el factorial (hace falta `open Nat` para escribirlo así), y `Nat.minFac` es el menor divisor primo de un número. La segunda línea dice que, para $n=0,\dots,7$, el menor divisor primo de $n!+1$ es 2, 2, 3, 7, 5, 11, 7 y 71; la tercera, que en esos ocho casos $n\le p$. Y $7!+1=5041=71^2$ no es primo, pero su menor factor primo sirve.

**Con casos límite.** Un enunciado correcto para $n=10$ puede fallar en $n=0$ o $n=1$. Prueba siempre el cero, el uno y un valor grande.

**Con enunciados vecinos mal escritos.** Escribe, a propósito, los enunciados que podrían confundirse con el tuyo y mira qué pasa con ellos. Primero pruébalo tú:

> **Laboratorio interactivo: ¿El enunciado es el correcto? Encuentra el caso límite que lo vuelve trivial o falso**
>
> Nueve enunciados de «hay infinitos primos», todos escritos en Lean y todos compilables. Elige uno, mueve $n$ (o usa los botones de casos sugeridos) y mira en qué valores se cumple. La tira de arriba muestra cada $n$ de 0 a 40: ✓ si el enunciado se cumple, ✗ si no. Después decide para **todos** los $n$: «dice lo que quiero», «se cumple, pero por un motivo tonto» o «es falso». Pulsa «Comprobar» para ver la razón.
>
> Tu veredicto sobre el enunciado, para **todos** los n:
>
> Simulación: el Lean verdadero está en la práctica. Todos estos enunciados compilan: Lean no distingue el bueno de los malos.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-1

Ahora la lectura de lo que probaste. Cuatro de esos enunciados compilan y se demuestran, y ninguno dice «hay infinitos primos»:

```
theorem sin_primos (n : ℕ) : ∃ p, n ≤ p := ⟨n, le_refl n⟩

theorem con_o (n : ℕ) : ∃ p, n ≤ p ∨ Nat.Prime p := ⟨n, Or.inl (le_refl n)⟩

theorem impar (n : ℕ) : ∃ p, n ≤ p ∧ p % 2 = 1 := ⟨2 * n + 1, by omega, by omega⟩

theorem vacia (n : ℕ) : ∀ p, Nat.Prime p → p < 2 → n ≤ p := by
  intro p hp hlt
  have := hp.two_le
  omega
```

El primero olvidó «primo»; el segundo escribió «o» donde iba «y», y basta `p = n`; el tercero cambió «primo» por «impar»; el cuarto es una verdad vacía: ningún primo es menor que 2, así que la implicación se cumple sin decir nada de $n$. Y un enunciado falso se detecta cuando no hay forma de cerrarlo con ningún testigo:

```
example : ¬ ∀ n : ℕ, ∃ p, p ≤ n ∧ Nat.Prime p := by
  intro h
  obtain ⟨p, hp, hq⟩ := h 0
  have := hq.two_le
  omega
```

Con el `≤` al revés, el enunciado es falso para $n=0$ (no hay primos menores o iguales que 0). Lean acepta todos como texto; solo la lectura atenta los distingue.

*Diagrama: **Quién revisa qué.** De la idea en papel al enunciado, la flecha la comprueba **una persona**, con ejemplos y casos límite: Lean no sabe qué querías decir. Del enunciado a la demostración, la flecha la comprueba **Lean**. Un enunciado equivocado con una demostración impecable es el error más caro, porque nadie lo ve.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-2))

## El plano: lemas con sorry y su grafo de dependencias

> **Imagínalo así.** Un plano de obra dibuja los cuartos, no los ladrillos: dice que la cocina y el baño pueden construirse a la vez, pero que el techo espera a las paredes.

**Del papel al plano.** Se lee la demostración en papel frase por frase y se pregunta en cada una: ¿esta frase afirma algo con su propio enunciado, con su propia demostración y que otras frases usan? Si sí, es un **lema** (*lemma*); si es un paso que una táctica resuelve en una línea o un teorema de Mathlib, no. Practícalo:

> **Laboratorio interactivo: Del papel al plano: marca en una demostración las frases que esconden un lema**
>
> Elige una demostración en papel (el día 50 o el día 16) y toca las frases que, para formalizarlas, necesitarían su propio lema: un enunciado que se pueda escribir y demostrar aparte. Pulsa «Comprobar»: cada frase muestra si lo era y por qué, y el plano escrito en Lean aparece debajo. La respuesta no se ve antes de comprobar.
>
> Toca las frases que, para formalizarlas, necesitan su propio lema: un enunciado que se pueda escribir y demostrar aparte. Volver a tocar la desmarca.
>
> Simulación: el plano que muestra es el que compila en Lean 4.37.1 con `sorry` en cada hueco.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-2

*Diagrama: **Del papel al plano.** A la izquierda, seis frases de la demostración del día 50. A la derecha, el lema de Lean que esconde cada una (borde punteado: tiene `sorry`). Las dos frases del medio forman un solo lema, `lema_no_divide`, que usa por dentro dos teoremas de Mathlib. La última frase es el teorema principal.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-3))

El plano del día 50, escrito en Lean, tiene cuatro lemas, todos con `sorry`, y el teorema principal **ya demostrado a partir de ellos**. Ese detalle importa: si el teorema principal compila a partir de los enunciados de los lemas, el plano es coherente, es decir, si cada lema sale bien, el teorema queda demostrado. Es la firma del plano.

```
open Nat

theorem lema_ne_uno (n : ℕ) : n ! + 1 ≠ 1 := by
  sorry

theorem lema_primo (n : ℕ) : (n ! + 1).minFac.Prime := by
  sorry

theorem lema_no_divide (n p : ℕ) (hp : 1 < p) (hpn : p ≤ n) : ¬ p ∣ n ! + 1 := by
  sorry

theorem lema_cota (n : ℕ) : n ≤ (n ! + 1).minFac := by
  sorry

theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p :=
  ⟨(n ! + 1).minFac, lema_cota n, lema_primo n⟩

#print axioms dia050_infinitos_primos
```

```
'dia050_infinitos_primos' depends on axioms: [propext, sorryAx, Classical.choice, Quot.sound]
```

Lean avisa que cuatro declaraciones usan `sorry`, y `#print axioms` lo confirma con **`sorryAx`**, el axioma que `sorry` introduce. Mientras `sorryAx` aparezca, el teorema principal compila pero no está demostrado.

El **grafo de dependencias** (*dependency graph*) dibuja qué lema usa a cuál.

*Diagrama: **El grafo del día 50.** Arriba, el teorema principal; abajo, lo que cada pieza usa. Los lemas con borde punteado son los huecos; las cajas con borde azul son teoremas de Mathlib. `lema_ne_uno` y `lema_no_divide` no se apuntan entre sí: se pueden demostrar al mismo tiempo, por dos personas, sin esperarse.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-4))

Con el grafo se ve lo que se puede **repartir**: los lemas sin flecha entre sí van en paralelo, y los demás esperan a los que usan. También se ve el **camino crítico** (*critical path*): la cadena más larga de dependencias, que fija el tiempo mínimo aunque haya mucha gente. Parte el mismo teorema en más o menos bloques y compara:

> **Laboratorio interactivo: El plano: parte un teorema en lemas y mira cuáles se pueden hacer en paralelo**
>
> Mueve «bloques» para partir la demostración del día 50 en 1, 2, 3, 5 o 7 bloques; el grafo y el reparto en el tiempo se rehacen. Mueve «personas» y mira qué bloques se hacen a la vez. El camino de borde grueso es el crítico. Prueba el lema que nadie usa. ¿Con cuántos bloques el proyecto termina antes? ¿Cambia con más gente?
>
> Simulación con costos de ejemplo: cada bloque cuesta sus líneas de demostración más 1 por escribir su enunciado y conectarlo. Las líneas son las de la demostración del día 50 de este capítulo.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-3

Partir más no siempre acelera: cada lema cuesta un enunciado, y el camino crítico manda. Un buen plano busca lemas con sentido propio, no el mayor número.

**Cuando el plano es de cien personas.** En los proyectos grandes el plano no se escribe como código Lean sino como un documento en prosa y fórmulas, enlazado con el código. La herramienta más usada es [`leanblueprint`](https://github.com/PatrickMassot/leanblueprint) (de Patrick Massot): en un archivo de LaTeX cada enunciado y cada demostración marca con `\lean{…}` qué declaración de Lean le corresponde, con `\uses{…}` de qué otros enunciados depende (así se dibuja el grafo) y con `\leanok` cuándo ya está formalizado. Un fragmento para nuestro teorema:

```
\begin{lemma}[Cota]
  \label{lem:cota}
  \lean{lema_cota}
  \uses{lem:primo, lem:no_divide}
  Para todo $n$, $n \le \operatorname{minFac}(n!+1)$.
\end{lemma}
```

El grafo colorea cada nodo según su estado y se publica como página web. Con este método trabajan equipos como el del proyecto [Equational Theories](https://teorth.github.io/equational_theories/) (lanzado por Terence Tao en septiembre de 2024), que busca probar o refutar más de 22 millones de implicaciones entre leyes ecuacionales, con cientos de personas; sus enunciados están en Lean y su plano, en un [blueprint público](https://teorth.github.io/equational_theories/blueprint/).

## Llenar los huecos y mantener la demostración legible

> **Imagínalo así.** Con el plano firmado, cada obrero toma un cuarto, y después de cada entrega se revisa que la casa sigue en pie.

El método es mecánico, y es el ciclo de abajo de la figura que viene después de los lemas: elige un hueco, quita su `sorry`, demuéstralo, compila, y mira que hay un `sorry` menos. Empecemos por los dos que no dependen de nadie. Para `lema_ne_uno`, el papel dice «porque $n!\ge1$» y Lean lo escribe igual:

```
open Nat

theorem lema_ne_uno (n : ℕ) : n ! + 1 ≠ 1 := by
  have := Nat.factorial_pos n
  omega

theorem lema_primo (n : ℕ) : (n ! + 1).minFac.Prime :=
  Nat.minFac_prime (lema_ne_uno n)
```

`Nat.factorial_pos n` dice `0 < n !`; con eso, `omega` (el cap. 5) cierra `n ! + 1 ≠ 1`. `Nat.minFac_prime` dice que el menor factor primo de un número distinto de 1 es primo, y el argumento es el lema que acabamos de probar. El corazón es `lema_no_divide`. Aquí van en paralelo el papel, la línea de Lean y el panel de metas, tal como los muestra el editor (`n p : ℕ`, `hp : 1 < p` y `hpn : p ≤ n` están siempre):

```
1. Papel: Quiero que ningún p con 1 < p ≤ n divida a n! + 1
   Lean:  (antes de intro)
   Panel: ⊢ ¬p ∣ n ! + 1

2. Papel: Supongamos que p divide a n! + 1
   Lean:  intro h
   Panel: h : p ∣ n ! + 1 ⊢ False

3. Papel: Como p ≤ n, p es un factor de n!, así que divide a n!
   Lean:  have h1 : p ∣ n ! := Nat.dvd_factorial (by omega) hpn
   Panel: h1 : p ∣ n ! ⊢ False

4. Papel: Si divide a n! y a n! + 1, divide a la diferencia, 1
   Lean:  have h2 : p ∣ 1 := (Nat.dvd_add_right h1).mp h
   Panel: h2 : p ∣ 1 ⊢ False

5. Papel: Lo único que divide a 1 es 1
   Lean:  have h3 : p = 1 := Nat.dvd_one.mp h2
   Panel: h3 : p = 1 ⊢ False

6. Papel: Pero 1 < p: contradicción
   Lean:  omega
   Panel: No quedan metas
```

```
open Nat

theorem lema_no_divide (n p : ℕ) (hp : 1 < p) (hpn : p ≤ n) : ¬ p ∣ n ! + 1 := by
  intro h
  have h1 : p ∣ n ! := Nat.dvd_factorial (by omega) hpn
  have h2 : p ∣ 1 := (Nat.dvd_add_right h1).mp h
  have h3 : p = 1 := Nat.dvd_one.mp h2
  omega
```

`Nat.dvd_factorial` pide `0 < p` (se cierra con `omega` desde `hp`) y `p ≤ n`. `Nat.dvd_add_right h1` dice que, sabiendo `p ∣ n !`, «`p` divide a `n ! + 1`» equivale a «`p` divide a 1», y `.mp` es la ida. Falta el último lema, que usa a los otros dos. En papel: «si $p<n$, entonces $p\le n$ y $1<p$, así que $p$ no divide a $N$; pero sí lo divide».

```
theorem lema_cota (n : ℕ) : n ≤ (n ! + 1).minFac := by
  by_contra h
  push Not at h
  have hp : 1 < (n ! + 1).minFac := (lema_primo n).one_lt
  exact lema_no_divide n _ hp h.le (Nat.minFac_dvd _)
```

```
1. Papel: Supongamos lo contrario de la conclusión: que no vale n ≤ p
   Lean:  by_contra h
   Panel: h : ¬n ≤ (n ! + 1).minFac ⊢ False

2. Papel: «No vale n ≤ p» es lo mismo que p < n
   Lean:  push Not at h
   Panel: h : (n ! + 1).minFac < n ⊢ False

3. Papel: p es primo, así que 1 < p
   Lean:  have hp : 1 < (n ! + 1).minFac := (lema_primo n).one_lt
   Panel: hp : 1 < (n ! + 1).minFac ⊢ False

4. Papel: Y p divide a N; el lema da la contradicción
   Lean:  exact lema_no_divide n _ hp h.le (Nat.minFac_dvd _)
   Panel: No quedan metas
```

`push Not at h` convierte `¬n ≤ …` en `… < n` (el [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html) explica `push Not`, el nombre nuevo de `push_neg`). `h.le` pasa de `<` a `≤`, y `Nat.minFac_dvd` dice que el menor factor divide al número. El teorema principal no cambia. Con los cuatro lemas llenos, `#print axioms` da lo que queríamos ver:

```
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p :=
  ⟨(n ! + 1).minFac, lema_cota n, lema_primo n⟩

#print axioms dia050_infinitos_primos
#print axioms Nat.exists_infinite_primes
```

```
'dia050_infinitos_primos' depends on axioms: [propext, Classical.choice, Quot.sound]
'Nat.exists_infinite_primes' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Sin `sorryAx`. El teorema depende solo de los tres axiomas estándar de Lean, igual que el de Mathlib. Es la diferencia entre la figura de la izquierda y la de la derecha:

*Diagrama: **El plano y el proyecto lleno.** Con `sorry` en `lema_cota`, el teorema principal depende de `sorryAx`; al llenar el hueco desaparece. Abajo, el ciclo de cada hueco: quitar el `sorry`, demostrar, compilar y volver a mirar `#print axioms` del teorema que importa; si queda `sorryAx`, se repite con otro hueco.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-5))

**Compararlo con Mathlib.** El teorema ya está en la biblioteca, y la comparación enseña: nuestro enunciado es idéntico, y se puede usar uno para cerrar el otro (`example (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := Nat.exists_infinite_primes n`). La de Mathlib usa la misma idea en un solo término, sin lemas aparte.

**Mantenerla legible.** Los lemas, los nombres de las hipótesis y las explicaciones son lo que permite volver a la demostración en un año. Compara la versión del curso de `lema_cota` con una más corta, que hace lo mismo:

```
open Nat

theorem lema_cota_corta (n : ℕ) : n ≤ (n ! + 1).minFac :=
  le_of_not_ge fun h ↦
    (lema_primo n).not_dvd_one
      ((Nat.dvd_add_iff_right (Nat.dvd_factorial (Nat.minFac_pos _) h)).2
        (Nat.minFac_dvd _))
```

Compila, pero es un solo término con cuatro llamadas anidadas: no se puede leer ni depurar paso a paso. Reglas que ayudan, las de Mathlib en pequeño:

- Un **lema por idea**, con un nombre que diga qué afirma (`lema_cota`, no `lema_3`).
- **Hipótesis con nombre** (`h1`, `hp`, `hpn`) y `have` para cada paso intermedio.
- Líneas de **hasta 100 caracteres** y demostraciones cortas: la guía de estilo de Mathlib pone un máximo duro de 200 líneas por declaración (sin contar comentarios), pide que sea considerablemente menos, y más de unas 30 suscita preguntas; un lema largo se parte en lemas.
- **Comentarios** donde la idea no se ve y un docstring (comentario de documentación, `/-- … -/`) antes de cada teorema.

Un archivo completo del proyecto, tal como se vería publicado:

```
open Nat

/-- Un natural más uno por el factorial no es 1: el factorial es positivo. -/
theorem lema_ne_uno (n : ℕ) : n ! + 1 ≠ 1 := by
  have := Nat.factorial_pos n
  omega

/-- El menor factor de `n ! + 1` es primo. -/
theorem lema_primo (n : ℕ) : (n ! + 1).minFac.Prime :=
  Nat.minFac_prime (lema_ne_uno n)

/-- Ningún `p` con `1 < p ≤ n` divide a `n ! + 1`: dividiría a `n !` y a la diferencia, 1. -/
theorem lema_no_divide (n p : ℕ) (hp : 1 < p) (hpn : p ≤ n) : ¬ p ∣ n ! + 1 := by
  intro h
  have h1 : p ∣ n ! := Nat.dvd_factorial (by omega) hpn
  have h2 : p ∣ 1 := (Nat.dvd_add_right h1).mp h
  have h3 : p = 1 := Nat.dvd_one.mp h2
  omega

/-- El menor factor primo de `n ! + 1` no es menor que `n`. -/
theorem lema_cota (n : ℕ) : n ≤ (n ! + 1).minFac := by
  by_contra h
  push Not at h
  have hp : 1 < (n ! + 1).minFac := (lema_primo n).one_lt
  exact lema_no_divide n _ hp h.le (Nat.minFac_dvd _)

/-- Día 50: para todo `n` hay un primo `p` con `n ≤ p`. -/
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p :=
  ⟨(n ! + 1).minFac, lema_cota n, lema_primo n⟩

#print axioms dia050_infinitos_primos
```

```
'dia050_infinitos_primos' depends on axioms: [propext, Classical.choice, Quot.sound]
```

El laboratorio simula este proyecto (cuatro lemas, el teorema principal y dos consecuencias) cuando se deja un hueco, se llena o se hace trampa con un `axiom`:

> **Laboratorio interactivo: Tablero del proyecto: cierra huecos y mira qué teoremas quedan verificados de verdad**
>
> Cada lema está en uno de tres estados: `sorry`, demostrado o con un `axiom` agregado. Cambia los estados y mira qué dice `#print axioms` y cuántos teoremas quedan verificados de verdad. Activa las dos opciones de GitHub y mira cuándo deja de dar verde un proyecto que solo lo parece.
>
> Cada lema del plano está en uno de tres estados. Cámbialos y mira qué teoremas quedan verificados de verdad.
>
> Simulación: las salidas de `#print axioms` siguen el orden y los nombres que da Lean 4.37.1. Los textos de la compilación y de GitHub son ilustrativos (resumen de lo que hace cada opción). El Lean verdadero está en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-4

El tablero deja una regla: **un teorema está verificado cuando `#print axioms` no muestra nada fuera de `propext`, `Classical.choice` y `Quot.sound`**. Un `sorry` o un `axiom` en cualquier lema del que dependa se propaga hasta el teorema principal. Es la lista de comprobación de la comunidad en [«Did you prove it?»](https://leanprover-community.github.io/did_you_prove_it.html): proyecto en un repositorio, `lake build` sin errores, la demostración dentro de lo que se compila, solo axiomas estándar, y que el enunciado diga lo que se afirma.

### Práctica (en el navegador): Formaliza el día 17, el corazón de la irracionalidad de la raíz de 2, con al menos tres lemas propios

En el editor en línea de Lean (https://live.lean-lang.org/, ya trae Mathlib) o en tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), formaliza el día 17 del tomo 1: no hay enteros $p$ y $q$, no ambos pares, con $p^2=2q^2$. La demostración en papel: si $p^2=2q^2$, entonces $p^2$ es par y por el día 12 $p$ es par, $p=2k$; entonces $4k^2=2q^2$, así que $q^2=2k^2$ es par, y por el día 12 $q$ también es par: contradicción. Este es el plano, con tres lemas y el teorema armado; completa los `sorry`:

```
theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  sorry

theorem lema_p_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) : Even p := by
  sorry

theorem lema_q_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) (hp : Even p) : Even q := by
  sorry

theorem dia017_corazon_raiz2 : ¬ ∃ p q : ℤ, ¬ (Even p ∧ Even q) ∧ p ^ 2 = 2 * q ^ 2 := by
  rintro ⟨p, q, hno, h⟩
  have hp := lema_p_par p q h
  exact hno ⟨hp, lema_q_par p q h hp⟩
```

1. Antes de demostrar nada, haz las pruebas de la sección 2: un `example` con $p=2$ y $q=1$ (no cumple $p^2=2q^2$) o con $p=0$ y $q=0$ (sí cumple, pero **ambos son pares**, y por eso el enunciado exige «no ambos pares»).
2. Dibuja el grafo de dependencias.
3. Llena los huecos de uno en uno, compilando después de cada uno. Para `dia012_cuadrado_par` sirve la solución del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html).
4. Al final, agrega `#print axioms dia017_corazon_raiz2` y comprueba que no aparece `sorryAx`.

**Qué observar:** que al terminar, `#print axioms` no muestra `sorryAx`; y qué lema fue el más largo.

**Solución**

```
theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  rcases Int.even_or_odd n with hn | ⟨k, hk⟩
  · exact hn
  · exfalso
    obtain ⟨r, hr⟩ := h
    have h2 : n ^ 2 = 2 * (2 * k ^ 2 + 2 * k) + 1 := by
      rw [hk]
      ring
    omega

theorem lema_p_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) : Even p := by
  apply dia012_cuadrado_par
  rw [h]
  exact ⟨q ^ 2, by ring⟩

theorem lema_q_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) (hp : Even p) : Even q := by
  obtain ⟨k, hk⟩ := hp
  subst hk
  apply dia012_cuadrado_par
  have h2 : q ^ 2 = 2 * k ^ 2 := by linarith
  exact ⟨k ^ 2, by rw [h2]; ring⟩

theorem dia017_corazon_raiz2 : ¬ ∃ p q : ℤ, ¬ (Even p ∧ Even q) ∧ p ^ 2 = 2 * q ^ 2 := by
  rintro ⟨p, q, hno, h⟩
  have hp := lema_p_par p q h
  exact hno ⟨hp, lema_q_par p q h hp⟩

#print axioms dia017_corazon_raiz2
```

Otros días con enunciado formalizable (compila con `sorry`; los de asterisco se demostraron completos en esta versión):

| Día | Enunciado en Lean (resumen) | Lemas que sugiere |
|---|---|---|
| 16* | `a ^ 2 + b ^ 2 ≠ 4 * k + 3` en ℤ | cuadrado módulo 4; suma de dos cuadrados módulo 4 |
| 22* | `(A ⊆ B ↔ A ∩ B = A) ∧ (A ∩ B = A ↔ A ∪ B = B)` | una por cada implicación |
| 25* | `symmDiff A C ⊆ symmDiff A B ∪ symmDiff B C` | pertenencia a la diferencia simétrica; el caso por caso |
| 26 | `𝒫 (A ∩ B) = 𝒫 A ∩ 𝒫 B` | las dos inclusiones; `ext` |
| 46* | `∃! qr : ℕ × ℕ, a = b * qr.1 + qr.2 ∧ qr.2 < b` con `0 < b` | existencia; unicidad; el resto es menor |

## Verificar todo en cada cambio: compilación automática en GitHub

> **Imagínalo así.** Una panadería pesa cada tanda **antes** de venderla. La **integración continua** (*continuous integration*, CI) es ese encargado: con cada cambio, una máquina limpia compila todo desde cero y avisa si algo se rompió.

Un **repositorio** (*repository*) es la carpeta del proyecto con el historial de sus cambios; enviar cambios al servidor se llama *push*, y proponer que el equipo acepte uno, *pull request* (solicitud de cambios). **GitHub** aloja repositorios, y **GitHub Actions** ejecuta, en cada cambio, las instrucciones de un **flujo de trabajo** (*workflow*), un archivo de texto con sangrías (formato **YAML**).

Para Lean existe una acción oficial, [`leanprover/lean-action`](https://github.com/leanprover/lean-action): instala `elan` y la versión de Lean del archivo `lean-toolchain`, baja los archivos precompilados de Mathlib (`lake exe cache get`, el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)) y compila con `lake build`. El archivo va en `.github/workflows/` dentro del repositorio (por ejemplo, `lean_action_ci.yml`). De hecho, el proyecto que crea `lake new … math` ya lo trae escrito. Esta es la versión del curso, con las dos opciones que cierran los huecos del tablero:

```
name: Compilar el proyecto

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v7
      - uses: leanprover/lean-action@v1
        with:
          build-args: "--wfail"
          axiom-audit: true
```

`on:` dice cuándo corre (cada *push* a `main`, cada solicitud de cambios y a mano); `runs-on` pide una máquina Linux limpia; `actions/checkout` descarga el repositorio y `lean-action` hace el trabajo de Lean. Las dos líneas de `with` son del curso:

- **`build-args: "--wfail"`** pasa `--wfail` a `lake build`, que hace **fallar la compilación si hay avisos**; como `sorry` es un aviso, un proyecto con huecos ya no sale en verde.
- **`axiom-audit: true`** audita los axiomas de todas las declaraciones y falla si alguna depende de uno fuera de `propext`, `Classical.choice` y `Quot.sound`, lo que atrapa `sorry`, `native_decide` y los `axiom` que agregó alguien, según el README de la acción.

*Diagrama: **Qué pasa cuando alguien envía un cambio.** GitHub arranca una máquina limpia, la acción instala la versión de Lean que dice `lean-toolchain`, baja Mathlib ya compilado, y compila con `lake build --wfail`. Verde: se puede aceptar. Rojo: el cambio no entra y el registro dice qué línea falló.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-6))

Si compila en esa máquina limpia, compila para cualquiera; y si una inteligencia artificial (*artificial intelligence*, IA) te propone «un arreglo» con un `sorry` o un `axiom`, GitHub lo rechaza. En el repositorio, la marca verde (✓) o roja (✗) aparece junto a cada cambio, y la pestaña «Actions» guarda el registro de cada ejecución.

### Práctica (en el navegador): Mira un flujo de GitHub Actions de un proyecto de Lean real

Abre en el navegador la carpeta [`.github/workflows`](https://github.com/teorth/pfr/tree/master/.github/workflows) del repositorio de la formalización de la conjetura polinomial de Freiman-Ruzsa (*Polynomial Freiman-Ruzsa*, PFR), un proyecto público de Lean con Mathlib. Abre el archivo `push.yml` y busca en él `lean-action`. Después abre la pestaña [«Actions»](https://github.com/teorth/pfr/actions) del repositorio y mira una ejecución reciente.

**Qué observar:** qué eventos disparan la compilación (`on:`), qué hace cada paso (el flujo de un proyecto grande tiene más que el nuestro, por ejemplo una revisión de estilo y la publicación de la página del proyecto) y si el último cambio salió en verde.

## Actualizar la versión de Mathlib sin romper el proyecto

> **Imagínalo así.** Mathlib es una ciudad que cambia: se renombran calles. Tu mapa es de una fecha fija (el curso fija la versión 4.37.1); actualizarlo es pedir el mapa nuevo y repasar tus rutas, y de lo que cambió, la ciudad te avisa.

Un proyecto fija dos cosas: la versión de Lean (en `lean-toolchain`, el archivo de la cadena de herramientas, *toolchain*) y la de Mathlib (en `lakefile.toml`, con `rev`). Las dos deben ir juntas: cada versión de Mathlib se compila con una sola versión de Lean. El `lakefile.toml` que usa este curso lo dice así:

```
[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.37.1"
```

y `lean-toolchain` tiene una línea: `leanprover/lean4:v4.37.1`. Para pasar a otra versión, la guía de la comunidad documenta dos pasos: poner en `lean-toolchain` la versión de Lean de la versión nueva de Mathlib, y correr `lake update`, que actualiza Lean y Mathlib (y, dice la guía, baja la caché nueva; correr después `lake exe cache get` no hace daño). Después se revisa que todo compile. En el curso, el procedimiento es siempre en una **rama nueva** (*branch*, una línea de trabajo paralela), para poder volver si algo sale mal, y al final se **fusiona** (*merge*) con la rama principal. Primero cambia `rev = "…"` en `lakefile.toml` a la etiqueta nueva (la misma `NUEVA_VERSION`). Luego:

```
# Windows
curl.exe -L https://raw.githubusercontent.com/leanprover-community/mathlib4/NUEVA_VERSION/lean-toolchain -o lean-toolchain
lake update
lake exe cache get
lake build

# macOS y Linux
curl -L https://raw.githubusercontent.com/leanprover-community/mathlib4/NUEVA_VERSION/lean-toolchain -o lean-toolchain
lake update
lake exe cache get
lake build
```

`NUEVA_VERSION` es la etiqueta de la versión (por ejemplo, la siguiente a `v4.37.1`). `lake update` cambia el archivo `lake-manifest.json`, que anota la versión exacta (el *commit*) de cada dependencia: ese archivo **se guarda en git**, porque es lo que hace que todos compilen lo mismo. (La guía añade que en un proyecto con `leanblueprint` o con `doc-gen` hoy hay que escribir `lake -R -Kenv=dev update`.)

*Diagrama: **Actualizar Mathlib.** En una rama nueva se cambia la versión, se corre `lake update`, se baja la caché y se compila. Si hay avisos de nombres obsoletos, el propio aviso dice el nombre nuevo; si hay errores, un nombre desapareció o una táctica cambió, y se busca el nuevo. Se arregla, se vuelve a compilar y, cuando GitHub da verde, se fusiona la rama.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-7))

**Qué se rompe, en orden de gravedad.**

1. **Nombres obsoletos con aviso** (*deprecated*). Mathlib no borra un nombre de golpe: lo marca como obsoleto, deja un alias con la fecha desde la que lo está y, pasado un tiempo, lo elimina. En el código de Mathlib, el atributo es `@[deprecated (since := "2026-07-09")]`. Un ejemplo real de esta misma versión, en el tema del capítulo: el teorema de que el conjunto de los primos es infinito cambió de nombre.

```
#check @Nat.infinite_setOf_prime
#check @Nat.infinite_setOfPred_prime
```

```
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead

Hint: Replace the deprecated name:
  Nat.infinite_setOfPred_prime
Nat.infinite_setOf_prime : {p | Nat.Prime p}.Infinite
Nat.infinite_setOfPred_prime : {p | Nat.Prime p}.Infinite
```

El aviso dice cómo arreglarlo: reemplazar el nombre. Otro ejemplo, que el curso ya vivió: `push_neg` es ahora `push Not` ([cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html)). Allí Lean no solo avisa, también da la macro para seguir usando el nombre viejo si prefieres no cambiarlo. Y la importación `Mathlib.Data.Real.Basic` también está obsoleta: el aviso da el módulo nuevo.

2. **Errores cuando ya se borró.** Pasados los meses, el alias desaparece: `unknown identifier` o `unknown constant`. Se busca el nombre nuevo con Loogle, con `exact?` o en la documentación ([cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)).
3. **Una táctica que ya no cierra la meta.** Por eso se prefiere `simp only [...]` en lo que debe durar.
4. **Argumentos distintos.** Un teorema puede generalizarse o cambiar el orden de sus argumentos: el mensaje de error dice qué esperaba.

**Cortesía con tu futuro yo.** Actualiza seguido, en pasos chicos y sin mezclar cambios nuevos. Con `--wfail`, los avisos `deprecated` salen en rojo apenas aparecen.

### Práctica (en la terminal): Fijar y cambiar la versión de un proyecto con Mathlib

**Hazlo en una copia del proyecto**, porque vas a editar `lakefile.toml`. Es para quien ya creó el proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html): copia la carpeta y entra en la copia. Mira las dos líneas que fijan las versiones:

```
# Windows
type lean-toolchain
findstr /C:"rev" lakefile.toml

# macOS y Linux
cat lean-toolchain
grep rev lakefile.toml
```

Compila para comprobar que todo funciona antes de tocar nada:

```
lake build
```

Después consulta en https://github.com/leanprover-community/mathlib4/tags la lista de versiones, elige **la siguiente a la tuya**, cambia `rev` en `lakefile.toml` y sigue el procedimiento de arriba (el archivo `lean-toolchain`, `lake update`, `lake exe cache get`, `lake build`).

**Qué observar:** qué archivos cambiaron (en git, con `git diff --stat`), si aparecen avisos `deprecated` y, si los hay, el nombre nuevo que sugiere cada uno. Si algo se rompe, vuelve a la copia buena: por eso se trabaja en una rama o en una copia.

## Contribuir a Mathlib: qué se espera de un aporte

> **Imagínalo así.** Donar un libro a una biblioteca pública no es lo mismo que prestarlo: el bibliotecario revisa que sea del tema, que no repita otro y que alguien se encargue de él. Mathlib tiene reglas porque mucha gente la usa y pocas personas la mantienen.

La guía oficial es [Contributing to mathlib](https://mathlib.org/contribute/index.html), con [cómo contribuir](https://mathlib.org/contribute/how-to-contribute.html), la [guía de estilo](https://mathlib.org/contribute/style.html), las [convenciones de nombres](https://mathlib.org/contribute/naming.html) y las [de las solicitudes de cambios](https://mathlib.org/contribute/commit.html). Lo que sigue es un resumen: lee la guía antes de abrir una.

**Qué se acepta.** Las correcciones pequeñas (por ejemplo, de documentación) y los lemas sueltos en teorías que ya existen casi siempre son bienvenidos, y también las extensiones largas de teorías existentes. Una **teoría completamente nueva** es otra cosa: la guía pide preguntar si se enseña normalmente en un departamento de matemáticas y si interesa a quienes mantienen Mathlib, y en la duda, abrir una conversación en el canal `#mathlib` de [Zulip](https://leanprover.zulipchat.com/). Y ofrece otro camino: un **proyecto propio que dependa de Mathlib** (el de este capítulo), indexado en [Reservoir](https://reservoir.lean-lang.org/), el índice de paquetes de Lean.

**Cómo se trabaja.** La rama `master` de Mathlib siempre compila y no tiene `sorry`. Todo cambio entra por una solicitud de cambios que pasa la integración continua y la aprueba una persona mantenedora. El procedimiento: se hace un *fork* (copia propia) del repositorio, se baja la caché de Mathlib (`lake exe cache get`), se crea una rama, se escribe el código, se envía (`git push`) y se abre la solicitud contra la rama principal de Mathlib, no contra la copia propia. Se recomiendan piezas **pequeñas y autocontenidas**.

*Diagrama: **El camino de un aporte a Mathlib.** Primero, ¿es matemática que se querrá mantener? Si no, un proyecto propio con Mathlib de apoyo. Si sí: preguntar en Zulip, hacer un *fork* y una rama, escribir con el estilo de la biblioteca, abrir una solicitud de cambios pequeña, pasar la compilación automática y la revisión (volviendo a corregir lo que pidan) y, al final, se fusiona.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-8))

**Qué se revisa.** Un código que compila no basta:

- **Estilo.** Líneas de hasta 100 caracteres; demostraciones cortas (máximo duro de 200 líneas sin comentarios, ideal considerablemente menos; más de unas 30 suscita preguntas); un encabezado con el copyright y la descripción del archivo.
- **Nombres.** Las demostraciones y teoremas se nombran en `snake_case` (`lema_cota`); los tipos y las clases, en `UpperCamelCase` (`Semaforo`); se usa ortografía estadounidense en los nombres (`factorization`, no `factorisation`).
- **Documentación y generalidad.** Cada definición y teorema importante lleva docstring, y se prefiere el enunciado más general que sirva.
- **Solicitud de cambios.** El título sigue el formato `<tipo>(<alcance>): <asunto>`, con el tipo en inglés (por ejemplo `feat` o `fix`), el asunto en imperativo, sin mayúscula inicial ni punto final.

**Sobre la IA.** La guía actual de Mathlib tiene una sección propia, y es estricta. Pide entender y poder justificar todo lo que se envía, **declarar en la descripción** qué herramienta se usó y cómo, y que las descripciones y los mensajes en Zulip los escriba una persona; el código de una IA sin supervisión de alguien experto en Lean suele quedar muy por debajo del nivel exigido y se cierra sin comentarios. Para aprender, usa la IA; para aportar, lee primero esa sección.

> **En la práctica.** **Dónde vive cada idea.** [`leanblueprint`](https://github.com/PatrickMassot/leanblueprint) lo usan, entre otros, el proyecto PFR y Equational Theories; `lean-action` es la norma en GitHub; y las listas de [100](https://leanprover-community.github.io/100.html) y [más de 1000](https://leanprover-community.github.io/1000.html) teoremas dicen qué ya está formalizado antes de elegir.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Escribe en Lean el enunciado del día 19, «para todo entero hay otro mayor», una vez bien y una vez como una verdad vacía o trivial. Demuestra los dos.

**Pista.** El bueno es `∀ n : ℤ, ∃ m, n < m`. Uno trivial: `∀ n : ℤ, ∃ m, n ≤ m` (con `m = n`).

**Solución**

```
theorem bueno (n : ℤ) : ∃ m, n < m := ⟨n + 1, by omega⟩

theorem trivial_en_vez_de_bueno (n : ℤ) : ∃ m, n ≤ m := ⟨n, le_refl n⟩
```

El segundo dice mucho menos: se cumple con `m = n`. Es la trampa del día 50.

**Ejercicio 13.2** ★☆☆. Con `#eval`, comprueba que para $n=0,\dots,8$ el menor factor primo de $n!+1$ cumple $n\le p$, y encuentra el $n$ más chico para el que $n!+1$ **no** es primo.

**Pista.** Compara `(n ! + 1).minFac` con `n ! + 1` en cada caso: son iguales exactamente cuando $n!+1$ es primo.

**Solución**

```
open Nat

#eval (List.range 9).map (fun n ↦ decide (n ≤ (n ! + 1).minFac))
#eval (List.range 9).map (fun n ↦ (n ! + 1).minFac)
#eval (List.range 9).map (fun n ↦ decide (n ! + 1 = (n ! + 1).minFac))
```

```
[true, true, true, true, true, true, true, true, true]
[2, 2, 3, 7, 5, 11, 7, 71, 61]
[true, true, true, true, false, false, false, false, false]
```

La primera lista confirma $n\le p$ en los nueve casos. En la tercera, `true` significa que $n!+1$ es igual a su menor factor primo, es decir, que es primo. El primer `false` está en $n=4$: $4!+1=25=5\cdot5$. Y $8!+1=40321=61\cdot661$ tiene factor primo mínimo 61.

**Ejercicio 13.3** ★★☆. Dibuja el grafo de dependencias del día 16 (cuadrados módulo 4) con sus dos lemas y el teorema principal, e indica cuáles se pueden hacer en paralelo. Escribe el plano en Lean con `sorry` y compruébalo.

**Pista**

`lema_suma_mod4` usa `lema_cuadrado_mod4`. El teorema principal usa solo `lema_suma_mod4`.

**Solución.** No se puede hacer nada en paralelo: es una cadena `lema_cuadrado_mod4` → `lema_suma_mod4` → principal.

```
theorem lema_cuadrado_mod4 (n : ℤ) : n ^ 2 % 4 = 0 ∨ n ^ 2 % 4 = 1 := by
  sorry

theorem lema_suma_mod4 (a b : ℤ) :
    (a ^ 2 + b ^ 2) % 4 = 0 ∨ (a ^ 2 + b ^ 2) % 4 = 1 ∨ (a ^ 2 + b ^ 2) % 4 = 2 := by
  sorry

theorem dia016_no_cuatro_k_mas_3 (a b k : ℤ) : a ^ 2 + b ^ 2 ≠ 4 * k + 3 := by
  have := lema_suma_mod4 a b
  omega
```

**Ejercicio 13.4** ★★☆. Llena los huecos del ejercicio anterior (día 16).

**Pista.** Para `lema_cuadrado_mod4`: `n % 4` vale 0, 1, 2 o 3 (`omega` lo prueba); en cada caso, `simp [pow_two, Int.mul_emod, h]`. Para `lema_suma_mod4`: `rcases` sobre el lema anterior, dos veces, y `omega`.

**Solución**

```
theorem lema_cuadrado_mod4 (n : ℤ) : n ^ 2 % 4 = 0 ∨ n ^ 2 % 4 = 1 := by
  have h : n % 4 = 0 ∨ n % 4 = 1 ∨ n % 4 = 2 ∨ n % 4 = 3 := by omega
  rcases h with h | h | h | h <;> simp [pow_two, Int.mul_emod, h]

theorem lema_suma_mod4 (a b : ℤ) :
    (a ^ 2 + b ^ 2) % 4 = 0 ∨ (a ^ 2 + b ^ 2) % 4 = 1 ∨ (a ^ 2 + b ^ 2) % 4 = 2 := by
  rcases lema_cuadrado_mod4 a with ha | ha <;> rcases lema_cuadrado_mod4 b with hb | hb <;> omega

theorem dia016_no_cuatro_k_mas_3 (a b k : ℤ) : a ^ 2 + b ^ 2 ≠ 4 * k + 3 := by
  have := lema_suma_mod4 a b
  omega

#print axioms dia016_no_cuatro_k_mas_3
```

**Ejercicio 13.5** ★★★. El día 46 (la división euclidiana) dice: dados $a$ y $b>0$ hay únicos $q$ y $r$ con $a=bq+r$ y $0\le r<b$. Escribe el enunciado en Lean con `∃!`, haz un plano con tres lemas (la existencia, la unicidad y el resto menor que $b$) y llénalo.

**Pista.** Mathlib ya tiene la existencia (`Nat.div_add_mod`) y la unicidad (`Nat.div_mod_unique`). Tu trabajo es usarlas dentro de un `refine ⟨(a / b, a % b), …, ?_⟩`.

**Solución**

```
theorem dia046_euclidiana (a b : ℕ) (hb : 0 < b) :
    ∃! qr : ℕ × ℕ, a = b * qr.1 + qr.2 ∧ qr.2 < b := by
  refine ⟨(a / b, a % b), ⟨(Nat.div_add_mod a b).symm, Nat.mod_lt a hb⟩, ?_⟩
  rintro ⟨q, r⟩ ⟨h1, h2⟩
  simp only at h1 h2
  have h := (Nat.div_mod_unique (a := a) (d := q) (c := r) hb).mpr ⟨by linarith, h2⟩
  ext
  · exact h.1.symm
  · exact h.2.symm
```

## Con la IA

### Prompt para la IA: Revisa mi plano antes de llenarlo

```
Te pego un plano de una formalización en Lean: los enunciados de los lemas con `sorry` y el teorema principal armado con ellos. No lo llenes. Dime: (1) si el teorema principal realmente se sigue de los enunciados de los lemas, (2) qué lema podría ser falso o demasiado fuerte, probando casos límite, (3) qué lemas son independientes y se pueden demostrar en paralelo, y (4) si algún lema ya está en Mathlib con otro nombre. Marca todo lo que adivines como adivinanza.
```

## La idea clave

Una formalización se planifica como un programa: primero la forma, después los huecos. Se elige un día del tamaño justo, se prueba el enunciado con ejemplos (que Lean acepte un enunciado no dice que sea el tuyo), se escribe el plano con lemas con `sorry`, se dibuja su grafo de dependencias para repartir el trabajo y se llena un hueco por vez. Al final, `#print axioms` sin `sorryAx` y un flujo de GitHub que compila todo en cada cambio son los que dicen que está verificado. **Una formalización se planifica como un programa: primero la forma, después los huecos.**

## Pruébate

### Pruébate

- **¿Qué tres preguntas separan un buen primer proyecto de uno que se atasca?**
  Respuesta: El tamaño (3 a 6 pasos con vida propia), las dependencias (si hay que definir objetos que Mathlib no tiene) y qué hay en Mathlib (si ya está, se formaliza igual y se compara).
- **¿Por qué se prueba el enunciado con ejemplos antes de demostrarlo?**
  Respuesta: Porque Lean solo comprueba que la demostración demuestra el enunciado escrito, no que el enunciado diga lo que querías: un enunciado falso o trivial compila igual.
- **¿Qué es un plano y por qué el teorema principal se demuestra desde el principio?**
  Respuesta: Es el teorema con sus lemas enunciados con `sorry`; si el principal compila a partir de ellos, el plano es coherente: si cada lema sale, el teorema queda demostrado.
- **¿Qué se lee en un grafo de dependencias?**
  Respuesta: Qué lema usa a cuál; los lemas sin flecha entre sí se pueden hacer en paralelo, y la cadena más larga (el camino crítico) fija el tiempo mínimo.
- **¿Cuándo está verificado de verdad un teorema?**
  Respuesta: Cuando `#print axioms` muestra solo `propext`, `Classical.choice` y `Quot.sound`, sin `sorryAx` ni axiomas agregados.
- **¿Qué espera Mathlib de un aporte, además de que compile?**
  Respuesta: Matemática que se querrá mantener, estilo, nombres y documentación de la guía, el enunciado más general, una solicitud de cambios pequeña descrita por una persona, y declarar el uso de IA.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Reservoir y qué pide para listar un paquete de Lean?
   Pista: busca «Reservoir Lean packages» y la opción `check-reservoir-eligibility` de `lean-action`.
2. ¿Qué diferencia hay entre un verificador independiente del núcleo (como `leanchecker`) y el núcleo de Lean?
   Pista: busca «lean4checker» y «independent kernel checker» en la documentación de Lean.
3. En un proyecto con cientos de personas, ¿cómo se evita que dos demuestren el mismo lema y cómo se revisan sus aportes antes de aceptarlos?
   Pista: busca la sección de contribuciones del repositorio de «Equational Theories project» o de PFR.

## Para saber más

### Para saber más

- [lean-action](https://github.com/leanprover/lean-action) · la acción oficial de GitHub para compilar proyectos de Lean, con todas sus opciones
- [Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html) · la lista de la comunidad para decir que un teorema está de verdad verificado
- [Contributing to mathlib](https://mathlib.org/contribute/index.html) · la guía oficial: qué se acepta, estilo y uso de IA
- [How to contribute to mathlib](https://mathlib.org/contribute/how-to-contribute.html) · el procedimiento de ramas, solicitudes de cambios y revisión
- [Lean projects (comunidad)](https://leanprover-community.github.io/install/project.html) · crear y actualizar un proyecto con Mathlib
- [leanblueprint](https://github.com/PatrickMassot/leanblueprint) · la herramienta de los planos de proyectos grandes
- [Formalizing the proof of PFR in Lean4 using Blueprint: a short tour](https://terrytao.wordpress.com/2023/11/18/formalizing-the-proof-of-pfr-in-lean4-using-blueprint-a-short-tour/) · Terence Tao cuenta cómo se trabaja con un plano
- [Equational Theories Project](https://teorth.github.io/equational_theories/) · un proyecto colaborativo grande con plano y compilación automática
