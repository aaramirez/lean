---
titulo: "Medida y probabilidad en Mathlib"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/lean/11-medida-y-probabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
