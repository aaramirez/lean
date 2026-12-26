---
titulo: "Estructuras y clases: cómo se define un grupo"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/lean/08-estructuras-y-clases.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
