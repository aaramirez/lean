---
titulo: "Tácticas: demostrar hablando con la meta"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/lean/03-tacticas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
