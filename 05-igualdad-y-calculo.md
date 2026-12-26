---
titulo: "Igualdad, reescritura y cálculo"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Igualdad, reescritura y cálculo

*Casi toda demostración de matemática de todos los días es una cadena de «esto es igual a aquello». Este capítulo enseña a decírselo a Lean: igualdades que se cumplen por definición (rfl), sustituciones de iguales por iguales (rw), cadenas de igualdades y desigualdades (calc), la simplificación automática (simp) y las cuatro tácticas que hacen la aritmética (norm_num, ring, omega y linarith), con la regla para elegir cuál. Al final caen los días 9 a 20 de 365 demostraciones: pares, impares, divisores y un contraejemplo de Euler.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/05-igualdad-y-calculo.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una balanza de dos platillos en equilibrio dice «lo de la izquierda pesa lo mismo que lo de la derecha». Si cambias una pesa del platillo izquierdo por otra que pesa exactamente igual, la balanza sigue en equilibrio. Eso es todo el secreto de la **igualdad** (*equality*): si dos cosas son iguales, en cualquier frase donde aparezca una puedes poner la otra. Las demostraciones de aritmética, álgebra y teoría de números están hechas casi por completo de esos cambios y de las cuentas que los acompañan.

Este capítulo parte de una demostración en papel, la del día 9 de [365 demostraciones](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), y la escribe en Lean línea por línea. Después desarma cada herramienta que usó: `rfl`, `rw`, `calc`, `simp` y la aritmética automática. Al final vuelve a los días 9 a 20 con todas ellas.

**Teorema 5.1** (par más par es par). Si $m$ y $n$ son enteros pares, entonces $m+n$ es par.

**Demostración · [Teorema 5.1](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#lean05-par-par).** *Idea:* un número par es el doble de algo, así que la suma de dos dobles es el doble de la suma.

Lean define «$m$ es par» como «existe un entero $r$ con $m=r+r$» (en papel casi siempre se escribe $2r$, que es lo mismo). Sean $m=r+r$ y $n=s+s$. Entonces $m+n=(r+r)+(s+s)=(r+s)+(r+s)$, y eso dice que $m+n$ es par, con $r+s$ como la mitad. $\blacksquare$

∎

**Observación 5.2** (La galería). **Día 9, `dia009_par_mas_par`** (entra aquí; vuelve en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), con la versión general de Mathlib). Es el primer teorema del curso que se resuelve con una cuenta, no con lógica pura. El nombre en Lean es el mismo en todos los capítulos.

En Lean, la misma demostración dice:

```
theorem dia009_par_mas_par (m n : ℤ) (hm : Even m) (hn : Even n) : Even (m + n) := by
  obtain ⟨r, hr⟩ := hm
  obtain ⟨s, hs⟩ := hn
  refine ⟨r + s, ?_⟩
  rw [hr, hs]
  ring
```

Cada línea de la derecha hace lo que dice una frase del papel, y el panel de metas (el del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html)) cambia así. La columna «panel» solo dice lo que cambió.

| En papel | En Lean | Panel de metas después de esa línea |
|---|---|---|
| Hay que probar que $m+n$ es par | `theorem … := by` | hipótesis `hm : Even m`, `hn : Even n`; meta `⊢ Even (m + n)` |
| Como $m$ es par, $m=r+r$ | `obtain ⟨r, hr⟩ := hm` | aparece `r : ℤ` y `hr : m = r + r`; `hm` desaparece |
| Igual para $n$: $n=s+s$ | `obtain ⟨s, hs⟩ := hn` | aparece `s : ℤ` y `hs : n = s + s` |
| Propongo $r+s$ como la mitad | `refine ⟨r + s, ?_⟩` | meta `⊢ m + n = r + s + (r + s)` |
| Reemplazo $m$ y $n$ por sus valores | `rw [hr, hs]` | meta `⊢ r + r + (s + s) = r + s + (r + s)` |
| Los dos lados son la misma cuenta | `ring` | No quedan metas |

*Diagrama: **El día 9 en papel y en Lean, a la par.** A la izquierda, las cinco frases de la demostración en papel; a la derecha, la línea de Lean que corresponde a cada una, unidas por flechas. Los tres pasos del medio (`refine`, `rw`, `ring`) son los que enseña este capítulo: proponer el valor, sustituir iguales y dejar que una táctica haga la cuenta. Los colores siguen la leyenda del [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): el nombre de cada táctica va en verde y la flecha que transforma la meta, en naranja.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-1))

La línea `refine ⟨r + s, ?_⟩` dice «el testigo (*witness*: el valor concreto con que se cumple un “existe”) es $r+s$ y la demostración de que sirve me falta» (`?_` es el hueco; los cuantificadores son del [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html)). Las dos líneas que importan aquí son `rw [hr, hs]`, que cambia $m$ y $n$ por sus valores, y `ring`, que comprueba que dos cuentas con letras dan lo mismo. Para saber por qué hacen falta, hay que empezar por la igualdad más simple.

## Iguales por definición: rfl

> **Imagínalo así.** En una calculadora, `2 + 2` y `4` son dos maneras de escribir el mismo número: no hay nada que demostrar, solo calcular. Lean ve así ciertas igualdades: si al **calcular** (*to evaluate*) los dos lados con las definiciones que conoce llega a lo mismo, la igualdad se cumple **por definición** (*definitional equality*) y no hace falta ningún argumento. La táctica que lo declara se llama `rfl`, de **reflexividad** (*reflexivity*), la propiedad $a=a$.

```
example : 2 + 2 = 4 := rfl

example (n : ℕ) : n + 0 = n := rfl

def doble (n : ℕ) : ℕ := n + n

example : doble 3 = 6 := rfl
```

La primera línea no tiene `by`: `rfl` es un término (el cap. 2) cuyo tipo es `a = a`, y Lean acepta que `2 + 2 = 4` es de esa forma porque puede calcular `2 + 2` y obtener `4`. La segunda dice que `n + 0 = n` aunque `n` sea una letra. La tercera usa una definición propia: `def doble (n : ℕ) : ℕ := n + n` le enseña a Lean una función (el [cap. 6](https://aaramirez.github.io/lean/06-induccion.html) la explica; aquí basta saber que `doble 3` se calcula como `3 + 3`).

Sorprende que la siguiente sí falle, aunque `0 + n = n` sea igual de cierta:

```
example (n : ℕ) : 0 + n = n := by rfl
```

```
error: Tactic `rfl` failed: The left-hand side
  0 + n
is not definitionally equal to the right-hand side
  n
n : ℕ
⊢ 0 + n = n
```

La razón es cómo está definida la suma de naturales: para calcular `a + b`, Lean mira **el segundo** número. Si es `0`, el resultado es `a`; si es «el siguiente de $k$», el resultado es «el siguiente de `a + k`». Con `n + 0` sabe qué hacer; con `0 + n` tendría que saber si `n` es cero o un siguiente, y no lo sabe porque `n` es una letra. La igualdad es verdadera, pero hay que **demostrarla** (por inducción, cap. 6, o con una táctica de la sección 4).

*Diagrama: **`n + 0` se calcula; `0 + n` se atasca.** A la izquierda, la definición de la suma mira el segundo sumando: con `n + 0` hay una regla que aplicar, y el lado izquierdo se vuelve `n` en un paso (`rfl` cierra la meta). A la derecha, con `0 + n` la regla necesita saber si `n` es cero o un siguiente, y como `n` es una letra el cálculo se detiene: `rfl` falla y la igualdad se demuestra con otra herramienta.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-2))

### Qué calcula Lean y qué no: la trampa de los naturales

Los naturales de Lean no restan ni dividen como lo haría una calculadora. Pregúntaselo con `#eval`, que calcula una expresión y escribe el resultado (el cap. 1 explica `#eval`):

```
#eval (2 : ℕ) - 3
#eval (7 : ℕ) / 2
#eval (2 : ℤ) - 3
#eval (7 : ℤ) / 2
```

```
0
3
-1
3
```

En ℕ no hay números negativos, así que la **resta truncada** (*truncated subtraction*) da `0` cuando el resultado sería negativo, y la división de naturales es **entera** (*integer division*): `7 / 2` es `3`, sin decimales. En ℤ la resta sí da `-1`, aunque la división sigue siendo entera. Por eso la galería escribe la fórmula de Gauss como `2 * ∑ … = n * (n + 1)` (cap. 6) y no con una división entre 2: en ℕ la división podría truncar.

```
example : 2 - 3 = 0 := rfl

example : (7 : ℕ) / 2 = 3 := by rfl
```

Hay un último límite: `rfl` solo calcula lo que se puede calcular. Los reales (ℝ) no son números que se escriban con una cuenta finita (cada uno es una sucesión infinita de aproximaciones), así que Lean no puede «calcular» ni `2 + 2` en ℝ:

```
example : (2 : ℝ) + 2 = 4 := by rfl
```

```
error: Tactic `rfl` failed: The left-hand side
  2 + 2
is not definitionally equal to the right-hand side
  4

⊢ 2 + 2 = 4
```

Con `norm_num` (sección 5), en cambio, esa meta sale sola.

## Reescribir con rw, en los dos sentidos y en una hipótesis

> **Imagínalo así.** Una receta dice «mezcla la harina con la mantequilla». Si te enteras de que «la mantequilla» de tu casa es «los 100 gramos de la barra», puedes releer la receta cambiando esas palabras sin cambiar el pastel. **Reescribir** (*to rewrite*) es exactamente eso: leer la meta, buscar el lado izquierdo de una igualdad que ya tienes y cambiarlo por el lado derecho.

La táctica es `rw` (de *rewrite*). Con una hipótesis `h : x = 3`, `rw [h]` cambia **todas** las `x` de la meta por `3`:

```
example (x : ℤ) (h : x = 3) : x + x = 6 := by
  rw [h]
  norm_num
```

Antes de `rw [h]` el panel dice `h : x = 3` y `⊢ x + x = 6`. Después queda `⊢ 3 + 3 = 6`, y `norm_num` lo cierra (sección 5). Sin esa última línea la meta quedaría abierta en ℤ. Ojo: después de reescribir, `rw` intenta cerrar la meta con una versión barata de `rfl`; en ℕ, `3 + 3 = 6` se cierra sola, y si escribes otra táctica después, Lean se queja de que ya no hay metas.

*Diagrama: **El panel antes y después de `rw [h]` y de `rw [← h]`.** Arriba, con `h : x = 3`, `rw [h]` cambia cada `x` de la meta `x + x = 6` por `3`: queda `3 + 3 = 6`. Abajo, con `h : x + 1 = y`, la flecha `←` lee la igualdad al revés: busca `y` en la meta `y = x + 1` y lo cambia por `x + 1`, y la meta se vuelve `x + 1 = x + 1`, que `rw` cierra sola. La hipótesis `h` queda igual en los dos casos.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-3))

### Hacia atrás: `← h`

`rw [h]` lee la igualdad de izquierda a derecha: busca el lado izquierdo y pone el derecho. Con la flecha `←` (se escribe `\l` en el editor, o `<-`) lee de derecha a izquierda:

```
example (x y : ℤ) (h : x + 1 = y) : y = x + 1 := by
  rw [← h]
```

Aquí la meta tiene `y`, que es el lado **derecho** de `h`; `rw [← h]` lo cambia por el izquierdo, `x + 1`, y la meta queda `x + 1 = x + 1`, que `rw` cierra con `rfl`. También habría servido `rw [h]`: busca `x + 1` (que está en el lado derecho de la meta) y lo cambia por `y`, y la meta queda `y = y`. La flecha `←` se usa cuando lo que ves en la meta es el lado derecho de la igualdad, o cuando quieres desarmar algo que antes armaste.

### En una hipótesis: `at`

También se puede reescribir una hipótesis en lugar de la meta, con `at`:

```
example (x y : ℤ) (h : x = y + 2) (h2 : x * 2 = 10) : y = 3 := by
  rw [h] at h2
  omega
```

Después de `rw [h] at h2`, la hipótesis `h2` dice `(y + 2) * 2 = 10`: la `x` desapareció y quedó una ecuación solo en `y`. `omega` la resuelve (sección 5). El orden del que parten todas estas reescrituras es de izquierda a derecha en la meta: la primera forma que coincide con el patrón manda.

> **Laboratorio interactivo: Reescritura en vivo: elige una igualdad y mira qué parte de la expresión cambia**
>
> Elige un ejemplo y una igualdad de la lista; marca «al revés (←)» si quieres leerla de derecha a izquierda, y pulsa «Aplicar rw». La página tacha lo que encontró y resalta lo que puso en su lugar. Empieza con la meta `a + b + c = c + (a + b)` y la regla `add_comm` sin letras: mira qué suma cambió y qué pasó con la meta. Después prueba `add_comm a b` con las letras puestas y compara. Es una simulación de `rw`: el Lean verdadero está en las prácticas.
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-1

### Lemas de la biblioteca como igualdades

Mathlib está llena de igualdades ya demostradas que sirven para reescribir: `add_comm : a + b = b + a`, `mul_comm`, `add_assoc`, `mul_add`, `two_mul : 2 * a = a + a` y miles más. Para ellas, `a` y `b` son **cualquier** valor: Lean elige los suyos **mirando la meta**. Toma la **primera** parte de la meta (de izquierda a derecha, de afuera hacia adentro) que encaja con el patrón `?a + ?b`, fija `a` y `b` con lo que encontró y cambia después todas las ocurrencias de *esa* forma. El resultado puede no ser el que esperabas:

```
example (a b c : ℤ) : a + b + c = a + (b + c) := by
  rw [add_comm]
```

```
error: unsolved goals
a b c : ℤ
⊢ c + (a + b) = a + (b + c)
```

Lo primero que casa con `?a + ?b` es la suma de afuera, `(a + b) + c`, con `a := a + b` y `b := c`: la sustituyó por `c + (a + b)`. Para elegir tú, pon los argumentos: `rw [add_comm a b]` cambia solo `a + b`. Y si el patrón no aparece en ninguna parte, el error lo dice con claridad:

```
example (a b : ℕ) : a * b = b * a := by
  rw [Nat.add_comm]
```

```
error: Tactic `rewrite` failed: Did not find an occurrence of the pattern
  ?n + ?m
in the target expression
  a * b = b * a

a b : ℕ
⊢ a * b = b * a
```

El patrón es `?n + ?m` (los signos de pregunta marcan las letras que Lean todavía debe decidir) y la meta no tiene ninguna suma, solo productos: se necesitaba `Nat.mul_comm`. Los errores de `rw` casi siempre son uno de esos dos: el patrón no aparece, o aparece en un lugar distinto del que pensabas.

## Cadenas de igualdades y desigualdades con calc

> **Imagínalo así.** Para ir de la casa al trabajo no das un salto: pasas por estaciones, y en cada tramo dices cómo viajas («a pie», «en metro», «en bus»). Una demostración con `calc` es un viaje así: una lista de estaciones (expresiones) y, en cada tramo, la razón por la que el paso es válido. Si en algún tramo te subes al vehículo equivocado, Lean te dice cuál.

Cuando una demostración tiene varios pasos de cuenta, es más legible escribirlos como una cadena. El bloque `calc` (de *calculation*) lleva la primera expresión, y cada línea siguiente empieza con `_` («lo mismo que quedó arriba») seguido de la relación y de su justificación después de `:=`:

```
example (n : ℤ) : (n + 1) ^ 2 - n ^ 2 = 2 * n + 1 := by
  calc (n + 1) ^ 2 - n ^ 2 = n ^ 2 + 2 * n + 1 - n ^ 2 := by ring
    _ = 2 * n + 1 := by ring
```

Cada paso es una igualdad que se demuestra por separado (aquí `ring`, que explica la sección 5). Lean comprueba que cada paso termina donde empieza el siguiente y concluye la igualdad entre el primer y el último término. La cadena puede mezclar relaciones, y la regla es la de siempre: `=` con `≤` da `≤`; `≤` con `<` da `<`; `=` no cambia nada.

```
example (a b c d : ℤ) (h₁ : a ≤ b) (h₂ : b < c) (h₃ : c = d + 1) : a < d + 1 := by
  calc a ≤ b := h₁
    _ < c := h₂
    _ = d + 1 := h₃
```

Aquí las justificaciones son hipótesis ya demostradas (sin `by`). Las tres relaciones, `≤`, `<` y `=`, se combinan así: basta un `<` en la cadena para que el resultado sea `<`.

*Diagrama: **Una cadena `calc` con tres relaciones.** Cuatro expresiones en columna, unidas por tres tramos: `a ≤ b` (justificado por `h₁`), `b < c` (por `h₂`) y `c = d + 1` (por `h₃`). Al lado, la tabla de combinaciones: `=` con cualquier relación la deja igual; `≤` con `≤` da `≤`; `≤` con `<`, `<` con `≤` o `<` con `<` dan `<`. A la derecha, el resultado de toda la cadena: `a < d + 1`.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-4))

Ahora una prueba en la que tú buscas el error. Cada cadena tiene un eslabón que Lean rechazaría, o ninguno. Antes de comprobar, decide cuál.

> **Laboratorio interactivo: La cadena rota: encuentra el eslabón de un calc que no se justifica**
>
> Hay cinco cadenas. En cada una, marca el eslabón que crees que Lean rechazaría, o «ninguno» si crees que todos están bien, y pulsa «Comprobar». La página muestra el resultado que dio Lean al compilar la cadena de verdad, con el mensaje de error en inglés y su lectura. Las tres razones habituales de que un eslabón falle son: la cuenta está mal, la justificación no alcanza (le falta usar una hipótesis) o la relación es más fuerte de lo que da la justificación.
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-2

### Qué dice Lean cuando un eslabón falla

Un eslabón con la cuenta mal da el mismo error que si lo hubieras intentado solo. Aquí, el signo está mal en el segundo paso:

```
example (n : ℤ) : (n + 1) ^ 2 - (n - 1) ^ 2 = 2 := by
  calc (n + 1) ^ 2 - (n - 1) ^ 2 = (n ^ 2 + 2 * n + 1) - (n ^ 2 - 2 * n + 1) := by ring
    _ = n ^ 2 + 2 * n + 1 - n ^ 2 - 2 * n + 1 := by ring
    _ = 2 := by ring
```

```
error: unsolved goals
n : ℤ
⊢ n * 4 = 2
```

Antes de ese error, `ring` imprime un aviso («Try this: ring_nf»): `ring_nf` es la versión de `ring` que escribe las dos expresiones en su forma ordenada sin exigir que coincidan: `n * 4 = 2` es lo que quedó de comparar los dos lados del segundo paso. Cada paso se compila por separado: **el error cae sobre el eslabón malo**, no sobre toda la cadena.

Si una justificación es una hipótesis con la relación equivocada, el error es de tipos:

```
example (a b c d : ℤ) (h₁ : a < b) (h₂ : b ≤ c) (h₃ : c = d) : a < d := by
  calc a < b := h₁
    _ < c := h₂
    _ = d := h₃
```

```
error: Type mismatch
  h₂
has type
  b ≤ c
but is expected to have type
  b < c
```

Lo que `h₂` demuestra es `b ≤ c`, y el eslabón pedía `b < c`. Y si la cadena termina en una relación distinta de la que quería la meta, el error es otro:

```
example (a b : ℚ) (h : a < b) : a ≤ b := by
  calc a < b := h
```

```
error: 'calc' expression has type
  a < b
but is expected to have type
  a ≤ b
```

Los tres errores se leen igual: Lean dice qué esperaba y qué recibió. Cuando los pasos de cuenta son desigualdades, la justificación suele ser `linarith` o `nlinarith`. Una cadena corta de `≥` con un cuadrado:

```
example (x : ℚ) : x ^ 2 + 1 ≥ 2 * x := by
  calc x ^ 2 + 1 = (x - 1) ^ 2 + 2 * x := by ring
    _ ≥ 2 * x := by nlinarith [sq_nonneg (x - 1)]
```

El primer paso es álgebra pura. El segundo dice que un cuadrado no es negativo; esa es la **idea** que pusiste tú, `sq_nonneg (x - 1)`, y la desigualdad la completa `nlinarith`.

## Simplificar con simp sin perder el control: simp? y simp only

> **Imagínalo así.** Piensa en ordenar un escritorio con reglas fijas: «los papeles repetidos a la basura», «los libros por altura». Una persona con las mismas reglas deja siempre el escritorio igual. **`simp`** (de *simplifier*, simplificador) es ese ayudante: Mathlib guarda miles de igualdades marcadas con la etiqueta `@[simp]` (las **reglas de simplificación**, *simp lemmas*) y `simp` las aplica todas, en el sentido que simplifica (`x + 0` se vuelve `x`, `x * 1` se vuelve `x`), hasta que no queda nada por cambiar.

```
example (x : ℤ) : x * 1 + 0 = x := by
  simp
```

Aquí `simp` cierra la meta. Con `at`, simplifica una hipótesis, y con una lista entre corchetes puedes darle igualdades extra, como una hipótesis:

```
example (x y : ℕ) (h : x = 3) (hy : y = x + 1) : y = 4 := by
  simp [hy, h]
```

`simp` es cómodo y tiene dos defectos. Primero, **no avisa qué usó**: la demostración funciona hoy, pero si una nueva versión de Mathlib cambia sus reglas, puede dejar de funcionar sin que se sepa por qué. Segundo, a veces no hace nada, y entonces se queja:

```
example (a b : ℕ) : a + b = b + a := by
  simp
```

```
error: `simp` made no progress
```

`simp` no conoce una regla que reordene sumas, porque con ella podría girar sin fin (`a + b` se volvería `b + a` y después otra vez `a + b`). Para esa meta hacen falta `ring` u `omega` (sección 5).

La solución al primer defecto es **`simp?`**, que simplifica igual pero además escribe la lista de reglas que usó. Lean la imprime como una sugerencia que se copia sobre la misma línea:

```
example (x : ℤ) : x * 1 + 0 = x := by
  simp?
```

```
Try this:
  [apply] simp only [mul_one, add_zero]
```

`simp only [mul_one, add_zero]` hace lo mismo, pero **solo** con esas dos igualdades (`mul_one : a * 1 = a` y `add_zero : a + 0 = a`). Lo mismo con lo de arriba, con las hipótesis:

```
example (x y : ℕ) (h : x = 3) (hy : y = x + 1) : y = 4 := by
  simp? [hy, h]
```

```
Try this:
  [apply] simp only [hy, h, Nat.reduceAdd]
```

`Nat.reduceAdd` es un **procedimiento de simplificación** (*simproc*): una pequeña rutina de Mathlib que suma números concretos, aquí `3 + 1` para dar `4`. Con listas, aparece algo parecido:

```
example (xs : List ℕ) : (xs ++ []).length = xs.length := by
  simp?
```

```
Try this:
  [apply] simp only [List.append_nil]
```

La disciplina es sencilla: se puede escribir `simp` para explorar, y antes de dejar la demostración se cambia por lo que `simp?` sugirió. Quien lea el archivo dentro de un año verá **qué igualdades** usó la demostración, y esas no cambian con las versiones.

*Diagrama: **Cómo usar simp sin perder el control.** Se prueba `simp`. Si cierra la meta, se cambia por `simp?` y se copia la sugerencia `simp only […]` en su lugar. Si dice «made no progress», `simp` no conoce ninguna regla útil: se prueba `ring`, `omega` o `linarith` según la meta. Si avanzó pero dejó una meta abierta, esa meta nueva se mira en el panel y se sigue con otra táctica.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-5))

## La aritmética automática: norm_num, ring, omega y linarith, y qué resuelve cada una

Cuatro herramientas hacen la cuenta que a mano es larga y aburrida. Se parecen en que cierran metas «de aritmética» y se distinguen en **qué** metas. Antes de explicarlas, ponlas a prueba: en cada meta, decide cuáles de las cuatro la cierran (pueden ser varias, o ninguna).

> **Laboratorio interactivo: ¿Qué táctica lo cierra? Clasifica metas entre ring, omega, linarith y norm_num**
>
> Ves una meta con su contexto. Marca las tácticas que crees que la cierran (puedes marcar varias o ninguna) y pulsa «Comprobar». La respuesta no está en esta página ni en el texto que sigue: sale de compilar cada meta con cada táctica en el Lean verdadero, y la página te muestra el resultado y el error real de las que fallan. Al final de las diecisiete metas, la tabla completa con las nueve tácticas (también `rfl`, `simp`, `nlinarith`, `positivity` y `decide`).
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-3

Ahora cada una por separado. Para cada herramienta hay una meta que cierra y otra que **no** cierra, con el error real de la versión de Lean del curso.

### `norm_num`: cuentas con números

`norm_num` evalúa y simplifica expresiones numéricas: potencias, fracciones, comparaciones entre números, hasta si un número es primo.

```
example : (2 : ℚ) ^ 10 = 1024 := by
  norm_num

example : ¬ Nat.Prime 1681 := by
  norm_num
```

No sirve para igualdades con letras que dependen de una propiedad general, ni usa hipótesis por sí sola. Con `a + b = b + a` no se queja: deja la meta igual, y el error aparece al terminar el bloque:

```
example (a b : ℕ) : a + b = b + a := by
  norm_num
```

```
error: unsolved goals
a b : ℕ
⊢ a + b = b + a
```

### `ring`: identidades de álgebra

`ring` demuestra igualdades que son verdaderas en cualquier **anillo conmutativo** (*commutative ring*): una estructura donde se puede sumar, restar y multiplicar con las reglas de siempre, como ℤ, ℚ o ℝ. Lleva los dos lados a una misma forma canónica (la **forma normal**: cada expresión se escribe de una única manera, sin importar cómo vino) y comprueba que coinciden: por eso, en anillos conmutativos, decidir una igualdad es un cálculo que siempre termina.

```
example (a b : ℤ) : (a - b) * (a + b) = a ^ 2 - b ^ 2 := by
  ring
```

No usa hipótesis. Aunque `a = b` esté a la vista, `ring` no lo ve:

```
example (a b : ℤ) (h : a = b) : a + 1 = b + 1 := by
  ring
```

```
error: unsolved goals
a b : ℤ
h : a = b
⊢ 1 + a = 1 + b
```

`ring` también deja el aviso «Try this: ring_nf» (la forma ordenada de los dos lados, `1 + a` y `1 + b`, que es lo que dejó). Esa meta se cierra con `rw [h]` o con `omega`. Y tampoco decide desigualdades: `ring` solo trabaja con `=`.

### `omega`: aritmética lineal con enteros

`omega` decide metas de **aritmética lineal** (*linear arithmetic*) en ℕ y ℤ: sumas, restas, multiplicaciones por una constante, divisiones y restos por una constante, y comparaciones, con `∧`, `∨`, `¬`, `→`. Es la que maneja bien la resta truncada de ℕ, y usa todas las hipótesis del contexto.

```
example (n m : ℕ) (h : m ≤ n) : n - m + m = n := by
  omega

example (x : ℤ) (h : 2 * x + 1 = 7) : x = 3 := by
  omega
```

Si la meta es falsa, `omega` da un **contraejemplo posible** (*counterexample*):

```
example (n m : ℕ) : n - m + m = n := by
  omega
```

```
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  b ≥ 0
  a ≥ 0
  a - b ≥ 1
where
 a := ↑m
 b := ↑n
```

Se lee así: `a := m`, `b := n`, y la condición `a - b ≥ 1` es «`m` es mayor que `n`»; en esos casos la resta trunca a cero y la igualdad falla (con `m = 1`, `n = 0`: `0 - 1 + 1 = 1`, no `0`). Con la hipótesis `m ≤ n`, ese caso desaparece y `omega` demuestra la meta. Tampoco sirve para productos de dos letras ni para ℚ o ℝ: solo ℕ y ℤ.

### `linarith` y compañía

`linarith` cierra desigualdades e igualdades que se obtienen **sumando hipótesis multiplicadas por números**: aritmética lineal, pero en cualquier cuerpo ordenado (*ordered field*: ℚ, ℝ; y, con un paso previo, también en ℕ y ℤ) y con todas las hipótesis a la vez.

```
example (x y : ℚ) (h : x < y) : 2 * x < x + y := by
  linarith
```

Cuando aparece un producto de letras, no alcanza:

```
example (x y : ℚ) (hx : 0 ≤ x) (hy : 0 ≤ y) : 0 ≤ x * y := by
  linarith
```

```
error: linarith failed to find a contradiction
x y : ℚ
hx : 0 ≤ x
hy : 0 ≤ y
a✝ : x * y < 0
⊢ False
failed
```

El mensaje cuenta cómo trabaja: niega la meta (`a✝ : x * y < 0`, la hipótesis oculta «suponte que no») y busca una contradicción entre todo lo que hay; no la encontró. Dos hermanas resuelven este caso: **`nlinarith`** multiplica además pares de hipótesis entre sí y cuadrados (acepta pistas, como `nlinarith [sq_nonneg (a - b)]`), y **`positivity`** demuestra metas del tipo `0 < e` o `0 ≤ e` cuando `e` está hecha de sumas, productos y cuadrados de cosas positivas:

```
example (x y : ℚ) (hx : 0 ≤ x) (hy : 0 ≤ y) : 0 ≤ x * y := by
  nlinarith

example (x : ℝ) : 0 < x ^ 2 + 1 := by
  positivity
```

Y para metas con **decisión finita** (aquellas donde se puede comprobar todo caso por caso en un número finito de pasos) y pequeñas existe `decide` (calcula la respuesta): sirve con `Nat.Prime 7`, y falla por tamaño con `¬ Nat.Prime 1681`, que pide más **recursión** (*recursion*: repetir un cálculo sobre una versión más pequeña de sí mismo) de la que Lean permite por omisión (ahí `norm_num` gana).

### Cuál usar

La tabla completa de las diecisiete metas con las nueve tácticas, compilada en Lean, aparece en el laboratorio al terminar la última. Mírala buscando filas: las de varias ✓ y las de ninguna.

*Diagrama: **Cómo elegir la táctica según la meta.** Se mira primero si hay números concretos y ninguna letra (`norm_num`), o si es una identidad entre polinomios sin hipótesis (`ring`). Si hay hipótesis y la aritmética es en ℕ o ℤ con sumas y constantes (`omega`); en ℚ o ℝ (`linarith`). Si aparecen productos de letras: `nlinarith` o `positivity`. Si ninguna resulta, el problema está en otro lado: la cuenta es falsa (mira el contraejemplo) o falta una idea tuya.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-6))

*Diagrama: **El mapa de las tácticas de cuenta.** Cuatro columnas, una por táctica, con los tipos de números que acepta (ℕ, ℤ, ℚ, ℝ), qué relaciones prueba (`=`, `≤`, `<`), si usa las hipótesis del contexto y qué no resuelve. `ring`: solo `=`, no usa hipótesis. `omega`: ℕ y ℤ, usa hipótesis, sin productos de letras. `linarith`: cuerpos ordenados, usa hipótesis, sin productos de letras. `norm_num`: números concretos.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-7))

### Práctica (en el navegador): Pon cada táctica a prueba con tus propias metas

Abre el [editor en línea de Lean](https://live.lean-lang.org/) (gratuito y sin registro; ya trae Mathlib) y pega este archivo. Cada línea con `sorry` tiene una meta distinta; reemplaza `sorry` por la táctica que creas que la cierra y mira si aparece una raya roja.

```
example (a b : ℤ) : (a + b) * (a + b) = a * a + 2 * a * b + b * b := by
  sorry

example (n : ℕ) (h : 3 ≤ n) : 2 ≤ n - 1 := by
  sorry

example (x y : ℚ) (h₁ : x ≤ 2) (h₂ : y ≤ 3) : x + y ≤ 5 := by
  sorry

example : (3 : ℚ) / 4 + 1 / 4 = 1 := by
  sorry
```

Cuando una cierre, prueba las otras tres en la misma meta, y cambia un número de la meta para volverla falsa.

**Qué observar:** que la primera la cierran `ring` y `linarith` pero no `omega` (que dice qué letras trató como sueltas: `a * a`, `2 * a * b`…); que la segunda solo la cierra `omega` (con la resta truncada); que la tercera solo `linarith`, porque usa `h₁` y `h₂`, y `omega` responde «No usable constraints found» (no sabe de ℚ); y que la cuarta sale con `norm_num`, `ring` y `linarith`.

**Solución**

```
example (a b : ℤ) : (a + b) * (a + b) = a * a + 2 * a * b + b * b := by
  ring

example (n : ℕ) (h : 3 ≤ n) : 2 ≤ n - 1 := by
  omega

example (x y : ℚ) (h₁ : x ≤ 2) (h₂ : y ≤ 3) : x + y ≤ 5 := by
  linarith

example : (3 : ℚ) / 4 + 1 / 4 = 1 := by
  norm_num
```

## Pares, impares y divisores: los días 9 a 20 del tomo 1

Con las herramientas de arriba se hacen los días 9, 10, 12, 13, 14, 15, 19 y 20 de 365 demostraciones (los demás del 9 al 20 no se tratan aquí): paridad y divisibilidad en los enteros, y un contraejemplo. Todos empiezan igual: **abrir la definición** con `obtain`, hacer la cuenta con `rw` y `ring`, y cerrar.

**Observación 5.3** (La galería). **Días 10 a 20** (entran aquí con el 9; los días 10, 12, 14 y 15 vuelven en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) con su teorema general; el 13 lo resuelve Mathlib más abajo; el 19 y el 20 no vuelven). Los nombres en Lean: `dia010_impar_por_impar` (impar por impar es impar), `dia012_cuadrado_par` (si $n^2$ es par, $n$ es par), `dia013_consecutivos` ($n(n+1)$ es par), `dia014_divide_trans` y `dia015_combinacion` (divisibilidad), `dia019_sin_maximo` (no hay un entero máximo) y `dia020_euler` (el polinomio de Euler no siempre da primos).

### La trampa de `Even` y de `Odd`

En papel «$m$ es par» se escribe $m=2r$. En Lean, **no**: es `m = r + r`. Y «impar» es `m = 2 * k + 1`. Se puede ver pidiéndole a Lean la definición con `#print`:

```
#print Even
#print Odd
```

```
def Even.{u_2} : {α : Type u_2} → [Add α] → α → Prop :=
fun {α} [Add α] a => ∃ r, a = r + r
def Odd.{u_2} : {α : Type u_2} → [Semiring α] → α → Prop :=
fun {α} [Semiring α] a => ∃ k, a = 2 * k + 1
```

`Even` pide solo una suma (`[Add α]`); `Odd` necesita un `2` y un `1` (`[Semiring α]`). Es una trampa si escribes como en papel: con `hr : m = 2 * r` el testigo no encaja.

```
example (m r : ℤ) (h : m = 2 * r) : Even m := ⟨r, h⟩
```

```
error: Application type mismatch: The argument
  h
has type
  m = 2 * r
but is expected to have type
  m = r + r
in the application
  Exists.intro r h
```

La salida es cerrar la diferencia con una cuenta: `⟨r, by omega⟩` (o `by rw [h]; ring`). El mensaje de error dice con exactitud qué esperaba (`m = r + r`) y qué recibió. Es el tipo de error que se evita leyendo `#print`.

### Día 13: dos consecutivos tienen un par

El día 13 dice que $n(n+1)$ es par. Mathlib lo tiene como `Int.even_mul_succ_self`, y se usa en una línea (el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) enseña a encontrar nombres así):

```
theorem dia013_consecutivos (n : ℤ) : Even (n * (n + 1)) := Int.even_mul_succ_self n
```

La versión sin la biblioteca separa por casos: cada entero es par o impar (`Int.even_or_odd n`), y en cada caso se da el testigo, que sale de factorizar.

```
example (n : ℤ) : Even (n * (n + 1)) := by
  rcases Int.even_or_odd n with ⟨k, hk⟩ | ⟨k, hk⟩
  · exact ⟨k * (n + 1), by rw [hk]; ring⟩
  · exact ⟨(k + 1) * n, by rw [hk]; ring⟩
```

En el primer caso, `n = k + k` y `n * (n + 1) = (k * (n + 1)) + (k * (n + 1))`. En el segundo, `n = 2k + 1` y `n + 1 = 2k + 2`, así que `n * (n + 1) = (k + 1) * n + (k + 1) * n`. Los dos terminan con `rw` y `ring`.

### Día 14: divisibilidad es transitiva

`a ∣ b` (se escribe `\|`, y se lee «$a$ divide a $b$») significa que existe un $k$ con `b = a * k`. El día 14 dice que si $a$ divide a $b$ y $b$ divide a $c$, entonces $a$ divide a $c$. En papel: $b=ak$, $c=bl$, luego $c=a(kl)$.

```
theorem dia014_divide_trans {a b c : ℤ} (h₁ : a ∣ b) (h₂ : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h₁
  obtain ⟨l, hl⟩ := h₂
  refine ⟨k * l, ?_⟩
  rw [hl, hk]
  ring
```

| En papel | En Lean | Panel después |
|---|---|---|
| $b=ak$ | `obtain ⟨k, hk⟩ := h₁` | `k : ℤ`, `hk : b = a * k` |
| $c=bl$ | `obtain ⟨l, hl⟩ := h₂` | `l : ℤ`, `hl : c = b * l`; meta `⊢ a ∣ c` |
| El cociente es $kl$ | `refine ⟨k * l, ?_⟩` | meta `⊢ c = a * (k * l)` |
| Sustituyo $c$ y $b$ | `rw [hl, hk]` | meta `⊢ a * k * l = a * (k * l)` |
| Es asociatividad | `ring` | No quedan metas |

El último paso, `a * k * l = a * (k * l)`, también se cierra reescribiendo con el lema `mul_assoc : a * b * c = a * (b * c)` en el sentido en que está escrito (`rw [hl, hk, mul_assoc]`); o al revés, con `← mul_assoc`, si el que está a la vista es el lado derecho.

El laboratorio siguiente repasa el sentido de `rw` de la sección 2 (`rw [h]` o `rw [← h]`), el mismo que decide entre `mul_assoc` y `← mul_assoc` aquí.

> **Laboratorio interactivo: Izquierda o derecha: resuelve una meta con el menor número de reescrituras**
>
> Hay seis metas con hipótesis y reglas de reescritura. En cada una, arma una secuencia de `rw` eligiendo la regla y su sentido (derecha o `←`); la meta se cierra cuando los dos lados quedan idénticos. Cuando la cierres, la página dice cuántos pasos usaste y cuántos necesitaba una solución mínima (que calculó con una búsqueda), y muestra la línea de Lean. Si te equivocas de sentido no pasa nada: puedes deshacer. Simulación: el Lean verdadero está en las prácticas.
>
> Se usa en la página: https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-lab-4

### Día 15: combinación lineal

El día 15: si $a$ divide a $b$ y a $c$, divide a $b x + c y$ para cualquier $x$ e $y$. En papel: $b=ak$, $c=al$, luego $bx+cy=a(kx+ly)$.

```
theorem dia015_combinacion {a b c : ℤ} (hb : a ∣ b) (hc : a ∣ c) (x y : ℤ) :
    a ∣ b * x + c * y := by
  obtain ⟨k, hk⟩ := hb
  obtain ⟨l, hl⟩ := hc
  exact ⟨k * x + l * y, by rw [hk, hl]; ring⟩
```

En Mathlib hay una versión corta con las propiedades ya demostradas de los divisores (`dvd_add` y `dvd_mul_of_dvd_left`); el cap. 9 muestra esa versión y cómo se encuentra `dvd_add` con Loogle. Fíjate en cómo `rw [hk, hl]` no se confunde: reemplaza `b` por `a * k` y `c` por `a * l` donde aparecen.

### Días 19 y 20: un testigo y un contraejemplo

El día 19 dice que no hay un entero máximo: para cada $n$ hay un $m$ mayor. El testigo es $n+1$, y la desigualdad $n<n+1$ la cierra `omega`.

```
theorem dia019_sin_maximo : ∀ n : ℤ, ∃ m, n < m := fun n ↦ ⟨n + 1, by omega⟩
```

El día 20 es el polinomio de Euler, $n^2+n+41$, que da un primo para $n=0,1,\dots,39$ y hace pensar que los da siempre. El teorema dice que **no**, y basta un valor que falle: $n=40$ da $40^2+40+41=1681=41\cdot41$.

```
theorem dia020_euler : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) := by
  intro h
  have h40 := h 40
  norm_num at h40
```

`intro h` supone la afirmación para todos los $n$. `have h40 := h 40` la usa con $n=40$ y da `Nat.Prime (40 ^ 2 + 40 + 41)`. Y `norm_num at h40` calcula el número, ve que no es primo y vuelve falsa la hipótesis: cierra la meta `False`. Aquí `norm_num` hizo dos trabajos: la cuenta y decidir si 1681 es primo.

### El plan de los días 10 y 12

Los días 10 y 12 se resuelven con lo mismo que el 9 y el 14, y son la práctica. Para el 12, en papel: si $n$ no es par, es impar, $n=2k+1$, y $n^2=2(2k^2+2k)+1$ es impar. El plan se ve como un árbol: la meta arriba y, debajo, lo que queda al separar en casos.

*Diagrama: **El árbol del día 12.** Arriba, la meta `Even n` con la hipótesis `h : Even (n ^ 2)`. `rcases Int.even_or_odd n` la parte en dos ramas. En la rama par, `hn : Even n` es justo la meta y `exact hn` la cierra. En la rama impar, `hk : n = 2 * k + 1` y la meta no se puede cumplir: `exfalso` la cambia por `False`, se calcula $n^2=2(2k^2+2k)+1$ con `rw` y `ring`, y `omega` ve que es incompatible con `n ^ 2 = r + r`.* ([ver el diagrama](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html#05-diagrama-8))

### La práctica: producto de impares y cuadrado par

### Práctica (en el navegador): Demuestra el día 10 y el día 12 en el editor en línea

Abre https://live.lean-lang.org/ y pega el esqueleto. El día 10 dice que el producto de dos impares es impar; el día 12, que si $n^2$ es par, entonces $n$ es par. Para el primero, abre las dos hipótesis con `obtain`, propón el testigo $2ab+a+b$ y deja que `ring` haga la cuenta. Para el segundo, separa en casos con `Int.even_or_odd n`: el caso par es la meta, y el impar lleva a una contradicción (`exfalso`) porque $(2k+1)^2$ es impar.

```
theorem dia010_impar_por_impar (m n : ℤ) (hm : Odd m) (hn : Odd n) : Odd (m * n) := by
  obtain ⟨a, ha⟩ := hm
  obtain ⟨b, hb⟩ := hn
  sorry

theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  rcases Int.even_or_odd n with hn | ⟨k, hk⟩
  · exact hn
  · exfalso
    sorry
```

**Qué observar:** qué parte es una idea tuya (el testigo $2ab+a+b$, el caso par/impar) y qué parte resuelve la aritmética automática (`ring` comprueba la identidad, `omega` cierra la contradicción entre «$n^2=r+r$» y «$n^2$ es $2(\ldots)+1$»). Cambia el testigo por uno equivocado, como $a+b$, y lee el error de `ring`.

**Solución**

```
theorem dia010_impar_por_impar (m n : ℤ) (hm : Odd m) (hn : Odd n) : Odd (m * n) := by
  obtain ⟨a, ha⟩ := hm
  obtain ⟨b, hb⟩ := hn
  refine ⟨2 * a * b + a + b, ?_⟩
  rw [ha, hb]
  ring

theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  rcases Int.even_or_odd n with hn | ⟨k, hk⟩
  · exact hn
  · exfalso
    obtain ⟨r, hr⟩ := h
    have h2 : n ^ 2 = 2 * (2 * k ^ 2 + 2 * k) + 1 := by
      rw [hk]
      ring
    omega
```

En el segundo, `omega` no multiplica: toma `n ^ 2` y `k ^ 2` como letras sueltas y ve que `hr` (`n ^ 2 = r + r`) y `h2` (`n ^ 2 = 2 * (…) + 1`) no pueden valer a la vez, porque uno es par y el otro impar. Hay una versión de una línea con Mathlib, `(Int.even_pow' two_ne_zero).mp h`, que el cap. 9 encuentra con Loogle.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Demuestra `0 + n = n` para `n : ℕ`, con una táctica que no sea `rfl` (que ya sabemos que falla).

**Pista**

`simp`, `omega` y `ring` la cierran las tres.

**Solución**

```
example (n : ℕ) : 0 + n = n := by
  simp
```

Con `omega` o con `ring` también sale. `rfl` no puede porque la suma se define mirando el segundo sumando.

**Ejercicio 5.2** ★☆☆. Con `h₁ : a = b + 1` y `h₂ : b = 2` (enteros), demuestra `a = 3` reescribiendo en la meta.

**Pista**

`rw [h₁]` cambia `a`; `rw [h₂]` cambia `b`; los números los cierra `norm_num`.

**Solución**

```
example (a b : ℤ) (h₁ : a = b + 1) (h₂ : b = 2) : a = 3 := by
  rw [h₁, h₂]
  norm_num
```

Con `omega` sale sin reescribir: `by omega`.

**Ejercicio 5.3** ★☆☆. Demuestra con un `calc` que si $a<b$ y $b\le c$, entonces $a<c$ (en ℕ).

**Pista.** La primera relación es `<`, la segunda `≤`; la cadena entera es `<`.

**Solución**

```
example (a b c : ℕ) (h₁ : a < b) (h₂ : b ≤ c) : a < c := by
  calc a < b := h₁
    _ ≤ c := h₂
```

**Ejercicio 5.4** ★★☆. Demuestra que si $m$ es impar, $m+1$ es par (en ℤ).

**Pista.** Abre con `obtain ⟨a, ha⟩ := h`; el testigo es `a + 1` y la meta es `m + 1 = a + 1 + (a + 1)`.

**Solución**

```
example (m : ℤ) (h : Odd m) : Even (m + 1) := by
  obtain ⟨a, ha⟩ := h
  exact ⟨a + 1, by omega⟩
```

**Ejercicio 5.5** ★★☆. Demuestra que si $a$ divide a $b$, entonces $a$ divide a $b\cdot c$.

**Pista**

`obtain ⟨k, hk⟩ := h`; el cociente nuevo es `k * c`.

**Solución**

```
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  obtain ⟨k, hk⟩ := h
  exact ⟨k * c, by rw [hk]; ring⟩
```

**Ejercicio 5.6** ★★☆. El día 20 usa $n=40$. Encuentra otro testigo para el mismo teorema, de la forma $41k$, y compruébalo con Lean.

**Pista.** Con $n=41$: $41^2+41+41=41\cdot43$.

**Solución**

```
example : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) := by
  intro h
  have h41 := h 41
  norm_num at h41
```

**Ejercicio 5.7** ★★★. Demuestra que la afirmación «para todos $n, m$ naturales, $n-m+m=n$» es falsa.

**Pista.** Busca el contraejemplo que te dio `omega` en la sección 5: $m>n$. Prueba con $n=0$ y $m=1$.

**Solución**

```
example : ¬ ∀ n m : ℕ, n - m + m = n := by
  intro h
  have h01 := h 0 1
  omega
```

Con $n=0$ y $m=1$, `0 - 1 + 1` es `1` (la resta trunca a `0`), y la afirmación dice `1 = 0`.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿qué táctica lo cierra?

```
Dame diez metas de aritmética en Lean 4 con Mathlib, con su contexto (hipótesis y tipos). Para cada una, yo te diré cuál de `norm_num`, `ring`, `omega` y `linarith` la cierra y por qué. Corrige mis respuestas y, cuando me equivoque, dime qué rasgo de la meta debí mirar (el tipo de números, si hay hipótesis, si hay productos de letras). No me des la solución antes de que responda.
```

### Prompt para la IA: Revisa mi demostración con `calc`

```
Voy a pegarte una demostración en Lean con un `calc` de varios pasos. Dime solo cuál es el primer eslabón cuya justificación no alcanza y por qué (¿la cuenta está mal, falta una hipótesis, o la relación es más fuerte que la justificación?). No lo arregles hasta que te lo pida.
```

## La idea clave

Casi toda la matemática de cada día es reemplazar iguales por iguales y hacer cuentas. En Lean, `rfl` cubre lo que se calcula, `rw` sustituye según una igualdad (en el sentido que digas), `calc` encadena pasos con su razón, y `simp?` y las tácticas de cuenta cierran el resto, con una regla para elegir: números concretos, `norm_num`; identidades de álgebra, `ring`; enteros con hipótesis, `omega`; desigualdades con hipótesis, `linarith`. **La idea la pones tú; la cuenta se la dejas a una táctica que deja una demostración verificable.**

## Pruébate

### Pruébate

- **¿Por qué `rfl` cierra `n + 0 = n` y no `0 + n = n`?**
  Respuesta: La suma se define mirando el segundo sumando: con `n + 0` hay una regla que aplicar; con `0 + n` no se sabe si `n` es cero o un siguiente.
- **¿Qué da `(2 : ℕ) - 3` en Lean?**
  Respuesta: `0`: la resta de naturales trunca cuando el resultado sería negativo.
- **Con `h : x = 3`, ¿qué hace `rw [h]` en la meta `x + x = 6`?**
  Respuesta: Cambia todas las `x` por `3`: queda `3 + 3 = 6`.
- **¿Qué hace `rw [← h]` con `h : x + 1 = y` en la meta `y = x + 1`?**
  Respuesta: Lee `h` al revés: cambia `y` por `x + 1`, y la meta queda `x + 1 = x + 1`, que se cierra sola.
- **¿Qué relación da un `calc` con pasos `≤`, `<` y `=`?**
  Respuesta: `<`: basta un paso estricto para que la cadena entera lo sea.
- **¿Por qué `ring` no cierra `a + 1 = b + 1` con `h : a = b`?**
  Respuesta: `ring` no usa hipótesis; solo comprueba identidades que valen siempre.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo hace `ring` para comprobar una igualdad entre polinomios sin probar valores, y qué estructura de datos usa por dentro?
   Pista: busca «ring tactic Mathlib normal form» y «proving equalities in a commutative ring».
2. ¿Qué es la aritmética de Presburger y por qué es decidible mientras que la aritmética con productos no lo es?
   Pista: busca «Presburger arithmetic decidability» y el «omega test».
3. ¿Por qué la suma de naturales se define por recursión sobre el segundo argumento, y qué cambia si fuera sobre el primero?
   Pista: busca «Nat.add definition Lean» y «Peano addition».
4. ¿Qué significan beta, delta, eta y iota en la «igualdad por definición» del núcleo de Lean?
   Pista: busca «definitional equality Lean conversion rules».
5. ¿Qué condiciones debe cumplir un conjunto de reglas de reescritura para que el resultado no dependa del orden (confluencia y terminación)?
   Pista: busca «confluent terminating rewriting system».

## Para saber más

### Para saber más

- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) · el libro oficial; los capítulos de tácticas cubren rw, calc y simp, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · el libro de la comunidad, con la sección «Calculating» sobre rw, ring y calc, en inglés
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · un juego para aprender rw y la inducción con los naturales, en inglés
- [El editor en línea de Lean](https://live.lean-lang.org/) · donde se hacen las prácticas, sin instalar nada
- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · busca add_comm, mul_assoc, Int.even_or_odd y todas las demás, en inglés
- [Loogle](https://loogle.lean-lang.org/) · busca teoremas por su forma, por ejemplo ?a + ?b = ?b + ?a, en inglés
- [Referencia de Lean](https://lean-lang.org/doc/reference/latest/) · el manual del lenguaje, con las tácticas omega, simp y decide, en inglés
