---
titulo: "Límites y análisis: de ε y N a los filtros"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/lean/10-limites-y-analisis.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
