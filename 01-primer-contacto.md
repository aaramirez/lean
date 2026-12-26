---
titulo: "Primer contacto: el editor, el panel y la primera demostración"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/lean/01-primer-contacto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
