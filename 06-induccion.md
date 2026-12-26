---
titulo: "Inducción y tipos inductivos"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/lean/06-induccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
