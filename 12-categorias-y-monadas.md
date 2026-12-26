---
titulo: "Categorías y mónadas en Lean"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/lean/12-categorias-y-monadas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
