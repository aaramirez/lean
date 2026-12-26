---
titulo: "Conjuntos, funciones y relaciones"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
