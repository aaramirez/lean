---
titulo: "Proposiciones como tipos: demostrar es construir"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/lean/02-proposiciones-como-tipos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
