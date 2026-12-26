---
titulo: "Para todo y existe"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/lean/04-cuantificadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
