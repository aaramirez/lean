---
titulo: "Buscar en Mathlib y trabajar con una IA"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Buscar en Mathlib y trabajar con una IA

*Casi nada de lo que demuestras en Lean hay que demostrarlo desde cero: Mathlib, la biblioteca de matemática de la comunidad, ya trae miles de teoremas. Este capítulo enseña a crear un proyecto con Mathlib y fijar su versión, a leer y adivinar los nombres de los teoremas, a buscarlos desde el editor (exact?, apply?, rw?) y fuera de él (la documentación, Loogle, los buscadores por significado), a leer un enunciado general sin asustarse y a revisar lo que propone una IA: que el enunciado sea el correcto, que no haya sorry y que no haya axiomas nuevos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/09-buscar-en-mathlib.html.

El material de Matemática está en proceso de curado: puede tener errores.

El día 50 de *365 demostraciones*, en papel: **hay infinitos números primos**; más exacto, para todo $n$ existe un primo $p \ge n$.

1. Dado $n$, miramos $N = n! + 1$. Como $n! \ge 1$, $N \ne 1$, así que $N$ tiene algún divisor primo $p$.
2. Supongamos que $p < n$. Entonces $p$ es uno de los factores de $n!$, y $p \mid n!$.
3. Pero también $p \mid n! + 1$. Si $p$ divide a los dos, divide a su diferencia: $p \mid 1$.
4. Un primo no divide a 1: contradicción. Luego $p \ge n$. $\blacksquare$

Euclides ya la conocía. En Lean hay una manera más corta, y es la razón de este capítulo: **ese teorema ya está en Mathlib**, con un nombre, y escribirlo se reduce a encontrar el nombre. El oficio de quien usa Lean no es solo demostrar: también es **buscar**, y revisar con método lo que se encuentra, sea de la biblioteca o de una IA (inteligencia artificial, *artificial intelligence*).

> **Imagínalo así.** Una biblioteca enorme con un catálogo. Nadie la lee de principio a fin: se consulta el catálogo por título, por tema o por una frase que se recuerda, y se confía en el libro porque la biblioteca revisó que está completo. Mathlib es esa biblioteca; los **nombres** de los teoremas son la signatura, y las herramientas de búsqueda, los catálogos.

**Observación 9.1** (La galería). **El día 50** del [tomo 1](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html) entra aquí como `dia050_infinitos_primos` y volverá en el [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html) como el proyecto modelo. Los días 39 (Cantor, [cap. 7](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html)), 40 (Gauss) y 42 (Bernoulli) reaparecen en su versión de Mathlib, y los días 9, 10, 12, 14 y 15 (del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)), con los teoremas más generales que los reemplazan.

## Crear un proyecto con Mathlib: lake, la versión fija y los archivos precompilados

**Mathlib** es la biblioteca (*library*: un conjunto de definiciones y teoremas ya escritos y verificados que otros archivos pueden usar) de matemática de la comunidad de Lean. Es un proyecto comunitario, que se escribe y revisa en [GitHub](https://github.com/leanprover-community/mathlib4). El editor en línea que usaste hasta aquí ya la trae cargada. Para trabajar en tu computadora hace falta un **proyecto** (*project*): una carpeta que dice qué versión de Lean y de qué bibliotecas usa.

El administrador de proyectos es `lake` (cap. 1). Los comandos, que son los de la [página oficial de proyectos](https://leanprover-community.github.io/install/project.html), son estos:

```
lake +v4.37.1 new curso_lean math
cd curso_lean
lake exe cache get
lake build
```

Línea por línea:

- `lake +v4.37.1 new curso_lean math` crea la carpeta `curso_lean` con la plantilla `math`, que agrega Mathlib a las **dependencias** (*dependencies*: las bibliotecas de las que el proyecto depende). En Lake 5, el de Lean 4.37.1, el mismo comando ya las descarga a la subcarpeta `.lake` y escribe `lake-manifest.json`: un `lake update` aparte solo haría falta si ese archivo no aparece. El `+v4.37.1` le dice a `elan` que use esa versión de Lean para este comando; sin él se usa la de tu instalación, que puede ser más nueva que la del curso. La página oficial dice que ese `+v…` no cambia la versión de Lean del proyecto, pero en 4.37.1 `lake new` sí la escribió en `lean-toolchain`: compruébalo con `cat` (paso 3 de la práctica). Este curso se verificó con Lean y Mathlib **4.37.1**.
- `cd curso_lean` entra en la carpeta.
- `lake exe cache get` baja de Internet los **archivos precompilados** (*cache*) de Mathlib. Sin esto, compilar Mathlib desde sus fuentes toma horas; con la caché, minutos (a cambio de unos gigas de descarga).
- `lake build` compila el proyecto con lo que ya está precompilado.

*Diagrama: **De la nada a un proyecto con Mathlib.** Tres pasos en fila, con lo que cada uno deja. `lake new … math` deja la carpeta con `lakefile.toml` y `lean-toolchain`, baja Mathlib a `.lake` y escribe el manifiesto; `lake exe cache get` baja los archivos precompilados (caja con borde azul, porque es lo que ahorra horas); `lake build` compila el proyecto. Debajo, una escala de tiempo muestra que sin la caché el paso de compilar Mathlib toma horas y con ella, minutos.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-1))

En la carpeta nueva quedan, entre otros, estos archivos:

```
curso_lean/
├── lakefile.toml        descripción del proyecto
├── lean-toolchain       versión de Lean
├── lake-manifest.json   versiones exactas (lo escribe lake)
├── CursoLean.lean       archivo raíz
├── CursoLean/Basic.lean archivo de ejemplo
└── .lake/               Mathlib y compañía (descargado)
```

### La versión fija

El archivo `lakefile.toml` es el que importa. Con Lean 4.37.1, esto es lo que escribe la plantilla `math` (así lo da el código de `lake` de esa versión):

```
name = "curso_lean"
version = "0.1.0"
keywords = ["math"]
defaultTargets = ["CursoLean"]

[leanOptions]
pp.unicode.fun = true # pretty-prints `fun a ↦ b`
relaxedAutoImplicit = false
weak.linter.mathlibStandardSet = true
maxSynthPendingDepth = 3

[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.37.1"

[[lean_lib]]
name = "CursoLean"
```

La línea clave es `rev = "v4.37.1"` (*revision*: la versión de Mathlib que se usa; es una etiqueta, *tag*, de su repositorio, *repository*: la carpeta con todo el código y el historial de cambios). Un proyecto mínimo, como el que se usó para comprobar el código de este curso, solo necesita las líneas `name`, `[[require]]` y `[[lean_lib]]`. Su `lean-toolchain` tiene una sola línea, la versión de Lean que Mathlib de esa etiqueta pide:

```
leanprover/lean4:v4.37.1
```

Las etiquetas de Mathlib llevan el número de la versión de Lean con que se compilan, y por eso las dos líneas coinciden. Al crear el proyecto (y cada vez que corres `lake update`), `lake` escribe en `lake-manifest.json` la revisión exacta de cada dependencia, y eso garantiza que dos personas compilen **lo mismo**. Una parte de ese archivo en el proyecto del curso:

```
"rev": "58f6e1abecd1dd1ec62c854c5c1d0aa266502bcf",
"name": "mathlib",
"inputRev": "v4.37.1",
```

(`inputRev` es lo que pediste en el `lakefile.toml`; `rev` es el código exacto al que esa etiqueta apuntó.)

*Diagrama: **Tres archivos que fijan la versión.** `lean-toolchain` dice qué Lean usar (`elan` lo lee y descarga esa versión); `lakefile.toml` dice qué Mathlib usar con `rev = "v4.37.1"`; `lake-manifest.json` guarda la revisión exacta de Mathlib y de cada biblioteca de la que depende. Una flecha de `lakefile.toml` a `lake-manifest.json` está rotulada `lake update`. A la derecha, la advertencia: si cambias `rev` sin cambiar `lean-toolchain` (o al revés), las versiones no coinciden.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-2))

¿Por qué tanto cuidado? Porque Mathlib **cambia todos los días**, y sus nombres también. Con 4.37.1, el archivo `Mathlib.Data.Real.Basic` ya avisa que está en desuso:

```
warning: 'Mathlib.Data.Real.Basic' has been deprecated: please replace this import by

import Mathlib.Basic.Real.Basic
```

y `Nat.infinite_setOf_prime` pasó a llamarse `Nat.infinite_setOfPred_prime` (el aviso de *deprecated*, «obsoleto», dice cuál usar). Un proyecto con la versión fija compila igual hoy y dentro de un año; si cambias de versión, lo haces tú, a propósito. Cómo se actualiza lo explica el [cap. 13](https://aaramirez.github.io/lean/13-proyecto-propio.html).

Cada archivo `.lean` empieza con una línea `import` que dice qué parte de Mathlib carga. `import Mathlib` carga **todo** (el editor en línea ya lo hace; en el equipo del curso tardó unos siete minutos). Para pruebas rápidas se importan módulos sueltos, como `import Mathlib.Tactic`. En el curso el código va **sin** `import`; en tus archivos, la primera línea será `import Mathlib`.

### Práctica (en la terminal): Crear el proyecto `curso_lean`, bajar la caché y comprobar que Mathlib responde

1. Instala Lean como en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html) si todavía no lo has hecho. Comprueba la versión.

```
lean --version
```

2. Crea el proyecto con Mathlib en la versión del curso. Es una descarga grande (unos gigas): hazlo con buena conexión.

```
lake +v4.37.1 new curso_lean math
cd curso_lean
lake exe cache get
lake build
```

3. Mira las dos líneas que fijan la versión y compáralas.

```
# Windows
type lean-toolchain
findstr rev lakefile.toml

# macOS y Linux
cat lean-toolchain
grep rev lakefile.toml
```

4. Reemplaza el contenido de `CursoLean/Basic.lean` por este archivo, ábrelo en VS Code (cap. 1) y pon el cursor en la línea `#check`. Con el cursor en una línea, el panel de la derecha muestra lo que Lean responde.

```
import Mathlib

#check Nat.Prime
```

**Qué observar:** el panel dice `Nat.Prime (p : ℕ) : Prop`, que es el tipo de la definición de «primo» de Mathlib; y las dos líneas que fijan la versión (`lean-toolchain` y `rev` en `lakefile.toml`) llevan el mismo número, `4.37.1`.

## Cómo se nombran los teoremas: leer y adivinar un nombre

Recordar miles de nombres parece imposible, pero **no son arbitrarios**: siguen una receta, y con ella se **leen** (el nombre dice qué enunciado es) y se **adivinan** (del enunciado sale el nombre). La receta completa está en la [guía de nombres de Mathlib](https://mathlib.org/contribute/naming.html); estas son las reglas que más se usan.

**1. Se escribe con guiones bajos y minúsculas** (*snake_case*) el nombre de un teorema: `mul_comm`. Los tipos y las estructuras se escriben con mayúsculas al inicio de cada palabra (`Nat.Prime`, `CommMagma`).

**2. El nombre dice la conclusión.** `mul_comm` dice «multiplicar es conmutativo»; `mul_pos`, «un producto es positivo». Las operaciones salen del símbolo (`add` para +, `mul` para ·, `sub` para −, `pow` para ^, `dvd` para ∣, `le` para ≤, `lt` para <) y siguen el orden en que se escribe la expresión: `neg_mul_neg` es `-a * -b`.

**3. Las hipótesis se separan con `_of_`.** Si el nombre solo con la conclusión no basta, se agregan las hipótesis, en el orden en que aparecen. Un teorema `A → B → C` se llama `C_of_A_of_B`. Por eso `lt_of_le_of_lt` es «`a < c` a partir de `a ≤ b` y `b < c`»: el orden es conclusión, hipótesis 1, hipótesis 2.

**4. «Si y solo si» se nombra con `iff`** o, a veces, se omite: `Nat.succ_le_iff` es `m.succ ≤ n ↔ m < n`.

**5. Palabras que se repiten.** `pos` es «mayor que cero» y `nonneg`, «mayor o igual que cero»; `comm`, `assoc`, `trans`, `refl`, `symm` y `inj` son conmutativa, asociativa, transitiva, reflexiva, simétrica e inyectiva; `left` y `right` marcan variantes por un lado u otro.

**6. El punto marca el espacio de nombres** (*namespace*). `Nat.Prime.dvd_mul` es el teorema `dvd_mul` **sobre un primo** de los naturales: vive en `Nat.Prime`, y por eso se escribe `hp.dvd_mul` si `hp : Nat.Prime p`.

*Diagrama: **Anatomía de dos nombres.** Arriba, `lt_of_le_of_lt` en cuatro trozos con una flecha al enunciado: `lt` (la conclusión, `a < c`), `of`, `le` (primera hipótesis, `a ≤ b`) y `lt` (segunda hipótesis, `b < c`). Abajo, `Nat.Prime.dvd_mul`: `Nat.Prime` (el espacio de nombres) y `dvd_mul` (la conclusión, `p ∣ m * n ↔ …`). A los lados, una mini tabla de símbolos y palabras (`+` → `add`, `∣` → `dvd`…).* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-3))

Todos los nombres que siguen están comprobados con `#check`, que (cap. 1) le pregunta a Lean por el tipo de algo. Cinco nombres de ejemplo, con el enunciado que Lean da para cada uno:

```
#check mul_comm
#check lt_of_le_of_lt
#check Nat.Prime.dvd_mul
#check sub_nonneg
#check Nat.le_of_lt_succ
```

```
mul_comm.{u_1} {G : Type u_1} [CommMagma G] (a b : G) : a * b = b * a
lt_of_le_of_lt.{u_1} {α : Type u_1} [Preorder α] {a b c : α} (hab : a ≤ b) (hbc : b < c) : a < c
Nat.Prime.dvd_mul {p m n : ℕ} (pp : Nat.Prime p) : p ∣ m * n ↔ p ∣ m ∨ p ∣ n
sub_nonneg.{u} {α : Type u} [AddGroup α] [LE α] [AddRightMono α] {a b : α} : 0 ≤ a - b ↔ b ≤ a
Nat.le_of_lt_succ {m n : ℕ} : m < n.succ → m ≤ n
```

Se lee así: `mul_comm` es «la multiplicación conmuta»; `lt_of_le_of_lt` da una `<` partiendo de una `≤` y una `<`; `Nat.Prime.dvd_mul` es el **lema de Euclides** (si un primo divide a un producto, divide a un factor), en las dos direcciones; `sub_nonneg` convierte «$0 \le a - b$» en «$b \le a$» sin decir `iff`; y `Nat.le_of_lt_succ` toma `m < n + 1` y da `m ≤ n`.

Si adivinas mal, Lean lo dice sin rodeos. Escribir `Nat.add_commm` en lugar de `Nat.add_comm`:

```
example (a b : ℕ) : a + b = b + a := Nat.add_commm a b
```

```
error(lean.unknownIdentifier): Unknown constant `Nat.add_commm`
```

(Lo que importa es «Unknown constant»: ese nombre no existe.) En el editor, al escribir el comienzo de un nombre y pulsar `Ctrl` + `Espacio`, aparece la lista de nombres que empiezan así. Y pasar el cursor sobre un nombre muestra su enunciado y un enlace a su documentación.

El siguiente laboratorio es una prueba de la receta: se muestra un enunciado y se arma su nombre con fichas.

> **Laboratorio interactivo: Adivina el nombre: arma el nombre de un teorema de Mathlib a partir de su enunciado**
>
> Elige un enunciado en el menú. Debajo hay fichas con palabras (y, a veces, un espacio de nombres que termina en punto). Toca las fichas en el orden en que van en el nombre: Lean las une con guiones bajos. «Comprobar» dice si el nombre es el de Mathlib; si no, da una pista de la regla que falla. «Ver el nombre» lo muestra con el `#check` real, y «Otra semilla» baraja las fichas (la semilla inicial es 2026). Los nombres de los enunciados son reales y se comprobaron con `#check`.
>
> Fichas (tócalas en el orden en que van en el nombre; una ficha de la línea vuelve al banco):
>
> Tu nombre:
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-1

## Buscar desde el editor: exact?, apply? y rw?

Cuando llevas un rato mirando la meta y no recuerdas el nombre, pregúntale a Lean. Hay tres tácticas de búsqueda; las tres **recorren Mathlib** (más exactamente, los archivos que importaste) buscando un teorema que sirva, y escriben lo que encontraron como una táctica lista para copiar.

**`exact?`** (*exact?*, «exacto, ¿cuál?») busca un teorema que **cierre la meta entera**, usando las hipótesis que tengas. Con la meta de la resta en los naturales:

```
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := by
  exact?
```

Lean responde con un mensaje (en el editor es un mensaje «Try this», con un enlace para reemplazarlo; en la terminal aparece así):

```
Try this:
  [apply] exact Nat.sub_add_cancel h
```

El nombre `Nat.sub_add_cancel` se lee con la receta: «`n - m + m = n`», con la hipótesis `m ≤ n` como argumento. Lo que Lean sugirió se **copia en lugar de `exact?`** y se vuelve a compilar:

```
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := by
  exact Nat.sub_add_cancel h
```

Con el día 50, el de los primos, la búsqueda encuentra el teorema entero:

```
example (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  exact?
```

```
Try this:
  [apply] exact Nat.exists_infinite_primes n
```

La demostración de cuatro pasos de la apertura es, para Mathlib, **una línea** ya revisada: así se escribe `dia050_infinitos_primos` en la galería.

También se puede escribir a mano: **papel contra Lean**, con el panel después de cada línea (`omega` es del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html)):

```
theorem dia050_propio (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  have h1 : Nat.factorial n + 1 ≠ 1 := by
    have := Nat.factorial_pos n
    omega
  obtain ⟨p, hp, hpd⟩ := Nat.exists_prime_and_dvd h1
  refine ⟨p, ?_, hp⟩
  by_contra hlt
  push Not at hlt
  have h2 : p ∣ Nat.factorial n := Nat.dvd_factorial hp.pos hlt.le
  have h3 : p ∣ 1 := (Nat.dvd_add_right h2).mp hpd
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| $N = n! + 1$ no es 1. | `have h1 : Nat.factorial n + 1 ≠ 1 := …` | nueva `h1 : n.factorial + 1 ≠ 1`; la meta no cambia |
| $N$ tiene un divisor primo $p$. | `obtain ⟨p, hp, hpd⟩ := Nat.exists_prime_and_dvd h1` | nuevas `p : ℕ`, `hp : Nat.Prime p`, `hpd : p ∣ n.factorial + 1` |
| Basta ver que $p \ge n$; supongamos que no. | `refine ⟨p, ?_, hp⟩`, `by_contra hlt`, `push Not at hlt` | nueva `hlt : p < n`; meta `False` |
| $p$ divide a $n!$ y a $n!+1$, luego a 1. | `have h2 …` y `have h3 …` | nuevas `h2 : p ∣ n.factorial` y `h3 : p ∣ 1` |
| Un primo no divide a 1: contradicción. | `exact hp.one_lt.ne' (Nat.dvd_one.mp h3)` | **No quedan metas** |

Cada paso usó un teorema con un nombre legible: `Nat.factorial_pos`, `Nat.exists_prime_and_dvd` (existe un primo que divide), `Nat.dvd_factorial` (un número `≤ n` divide a `n!`), `Nat.dvd_one`. **Eso es trabajar con Mathlib**: tu demostración es una cadena de teoremas ya hechos, y el esfuerzo está en elegirlos.

*Diagrama: **El panel antes y después de `exact?`.** A la izquierda, el panel con `n : ℕ` y la meta `∃ p, n ≤ p ∧ Nat.Prime p`, con el cursor sobre `exact?`. Una flecha de búsqueda cruza hacia un recuadro con borde azul («Mathlib: `Nat.exists_infinite_primes`») y de ahí al mensaje «Try this: exact Nat.exists_infinite_primes n». A la derecha, el panel después de reemplazar `exact?` por lo sugerido: «No quedan metas».* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-4))

**`apply?`** (*apply?*) es la versión más amplia: también muestra los teoremas que **casi** cierran la meta, los que la dejan reducida a otras metas más pequeñas. Con una meta sin hipótesis, `0 < a * b` en los naturales:

```
example (a b : ℕ) : 0 < a * b := by
  apply?
```

En esta compilación `apply?` imprimió unas 340 sugerencias; las dos primeras fueron:

```
Try this:
  [apply] refine Nat.mul_pos ?_ ?_
  -- Remaining subgoals:
  -- ⊢ 0 < a
  -- ⊢ 0 < b
Try this:
  [apply] refine (Nat.mul_pos_iff_of_pos_left ?_).mpr ?_
  -- Remaining subgoals:
  -- ⊢ 0 < a
  -- ⊢ 0 < b
```

La primera es la buena: «un producto es positivo si los dos factores lo son», y deja dos submetas, `0 < a` y `0 < b`, que quedarían por demostrar. El signo `?_` marca cada hueco. Al final `apply?` deja el teorema con `sorry` (por eso el aviso «declaration uses `sorry`»): es una herramienta de **exploración**, nunca va en la versión final.

**`rw?`** (*rewrite?*) busca una **reescritura**: una igualdad de Mathlib que se pueda usar con `rw` (cap. 5) sobre la meta:

```
example (a b c : ℕ) : a * b * c = a * (b * c) := by
  rw?
```

```
Try this:
  [apply] rw [Nat.mul_assoc]
  -- no goals
```

Lo que dice es: «con `rw [Nat.mul_assoc]` (la asociatividad de la multiplicación) la meta queda cerrada».

Hay cuatro cosas que saber antes de confiar en estas tácticas:

- **Solo buscan en lo que se importó.** Con `import Mathlib.Tactic` no encontrarán un teorema de otra parte de Mathlib.
- **Tardan.** La primera búsqueda de una sesión es la más lenta, porque Lean arma un índice.
- **Pueden fallar**, incluso cuando la meta es cierta. Con una meta falsa (`2 + 2 = 5`) el mensaje es:

```
example : (2 : ℕ) + 2 = 5 := by
  exact?
```

```
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

- **Encuentran también lo que escribiste tú.** Si en el archivo ya hay un teorema tuyo (el día 42, Bernoulli), `exact?` puede sugerirlo: devolvió `exact dia042_bernoulli x hx n`.

Cuando una búsqueda da un nombre, **léelo** con la receta y mira su enunciado con `#check`. Y **reemplaza `exact?` por lo que sugirió**: dejarlo en el archivo final obliga a buscar de nuevo en cada compilación.

## Buscar fuera: la documentación, Loogle y los buscadores por significado

A veces no tienes una meta abierta, solo una idea («¿habrá algo sobre la suma de los divisores?»), o la búsqueda del editor no encontró nada. Hay tres sitios, y cada uno responde a una pregunta distinta según lo que sabes.

*Diagrama: **¿Qué herramienta uso?** Un diagrama de decisión con cuatro preguntas en orden. ¿Tengo una meta abierta en el editor? Sí: `exact?`, `apply?` o `rw?`. ¿Recuerdo parte del nombre? Sí: la documentación. ¿Sé la forma del enunciado, con símbolos? Sí: Loogle. ¿Puedo describirlo con palabras? Sí: un buscador por significado como LeanSearch. Si nada sirve, el foro Zulip.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-5))

**La documentación de Mathlib** ([leanprover-community.github.io/mathlib4_docs](https://leanprover-community.github.io/mathlib4_docs/)). Es una página por cada archivo de Mathlib, generada del código: cada teorema aparece con su enunciado y un enlace al código fuente. Tiene una caja de búsqueda y, a la izquierda, el árbol de carpetas (lo de primos está en `Mathlib/Data/Nat/Prime/`). Sirve para **explorar** lo que rodea a un teorema.

**Loogle** ([loogle.lean-lang.org](https://loogle.lean-lang.org/)). Busca **por la forma del enunciado**. Se escribe un patrón con los símbolos y `_` en lugar de lo que no importa. Estas son tres consultas reales y lo que respondió el sitio al escribir este capítulo (sus datos pueden diferir un poco de la versión 4.37.1 que usa el curso, porque Loogle usa su propia versión de Mathlib):

| Consulta | Qué responde |
|---|---|
| `Nat.Prime _ → 2 ≤ _` | Entre 190 declaraciones que mencionan `Nat.Prime`, `≤` y un número, **una** coincide: `Nat.Prime.two_le`. |
| `"dvd_mul", Nat.Prime` | Ocho resultados con «dvd_mul» en el nombre que mencionan `Nat.Prime`; el primero es `Nat.Prime.dvd_mul`. |
| `_ * _ = _ * _` | 865 coincidencias (muestra las 200 primeras); la primera es `Nat.mul_comm`. |

La técnica: se empieza con un patrón amplio, salen demasiadas, y se **agregan condiciones** (un nombre entre comillas, un símbolo, un espacio de nombres), separadas por comas, hasta que quedan pocas. Cada una reduce la lista. El laboratorio lo hace con teoremas reales, comparando texto (Loogle compara la estructura del enunciado).

> **Laboratorio interactivo: El filtro de búsqueda: agrega condiciones a un patrón y mira cómo se reduce la lista**
>
> Hay 45 teoremas reales de Mathlib. Escribe un patrón (con `_` para «cualquier cosa»), una parte del nombre, un símbolo que deba aparecer o un espacio de nombres, y la lista se reduce. Arriba se escribe la consulta equivalente en la sintaxis de Loogle. Hay tres misiones: cada una dice qué teorema buscas, y la lectura dice cuántos quedan y si el que buscas sigue en la lista. «Reiniciar» quita todos los filtros. La coincidencia es de texto (una simplificación de Loogle).
>
> Símbolos que deben aparecer en el enunciado:
>
> La consulta equivalente en Loogle:
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-2

**Los buscadores por significado**, como [LeanSearch](https://leansearch.net/). Se escribe una **frase** en lenguaje natural («hay infinitos primos», «la suma de dos pares es par») y el sitio devuelve teoremas cuyo significado se parece, ordenados por parecido. Sirve cuando no sabes ni el nombre ni el símbolo. Su límite es que el parecido es estadístico: el primer resultado no siempre es el que buscas, ni hay garantía de que el enunciado devuelto sea exactamente el tuyo, así que se mira antes de usarlo.

*Diagrama: **Tres maneras de buscar, según lo que sabes.** Tres columnas con el mismo ejemplo, «hay infinitos primos». La **documentación**: entra el nombre (`exists_infinite_primes`); sale la página con el enunciado. **Loogle**: entra una forma (`∃ p, _ ≤ p ∧ Nat.Prime p`); sale una lista de teoremas con esa forma. Un **buscador por significado**: entra una frase; sale una lista ordenada por parecido. Debajo, el punto débil de cada una: el nombre exacto, la sintaxis del patrón, la certeza del parecido.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-6))

Y una cuarta fuente, la más humana: el **foro Zulip** de la comunidad ([leanprover.zulipchat.com](https://leanprover.zulipchat.com/)). Se pregunta con el enunciado completo y el código que ya probaste, para que otra persona pueda copiarlo y compilarlo.

## Leer un enunciado general de Mathlib sin asustarse

El enunciado de Mathlib parece largo porque dice más. Por ejemplo, la **desigualdad de Bernoulli** del día 42. En papel: «si $x \ge -1$ y $n$ es natural, entonces $1 + nx \le (1 + x)^n$». La versión de Mathlib, tal como la imprime Lean:

```
#check one_add_mul_le_pow
```

```
one_add_mul_le_pow.{u_1} {R : Type u_1} [Ring R] [LinearOrder R] [IsStrictOrderedRing R] {a : R} (H : -2 ≤ a) (n : ℕ) :
  1 + ↑n * a ≤ (1 + a) ^ n
```

Se lee por trozos:

- `{R : Type u_1}`: «sea `R` un tipo cualquiera» (`u_1` es un detalle técnico de universos que se puede ignorar). Las **llaves** marcan un argumento **implícito** (*implicit argument*): lo que Lean **adivina solo**.
- `[Ring R] [LinearOrder R] [IsStrictOrderedRing R]`: las **clases** (cap. 8) que `R` debe cumplir: ser un anillo (sumas y productos como en ℤ), tener un orden total y que ese orden se lleve bien con las operaciones. Los **corchetes** los encuentra Lean por su cuenta; ℝ, ℤ y ℚ las cumplen.
- `{a : R}`: el número, implícito, porque se deduce de la hipótesis.
- `(H : -2 ≤ a)`: la **hipótesis**, entre paréntesis: lo que hay que dar. Es **`-2`**, no `-1`. Y `(n : ℕ)`, el natural.
- Tras los dos puntos, la **conclusión**: `1 + ↑n * a ≤ (1 + a) ^ n`, donde `↑n` convierte el natural `n` a `R` (cap. 1).

*Diagrama: **Anatomía de `one_add_mul_le_pow`.** El enunciado en una línea con cinco zonas marcadas: el **tipo** (`{R : Type u_1}`), las **clases** entre corchetes, el **número implícito** (`{a : R}`), las **hipótesis** entre paréntesis (`H : -2 ≤ a`, `n : ℕ`) y la **conclusión**. Debajo, una flecha «reemplaza `R` por ℝ» lleva al enunciado de siempre y otra, «da `a := x` con `-1 ≤ x`», lleva a Bernoulli.* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-7))

Es **más general** que el nuestro en dos cosas: vale en cualquier anillo con orden, no solo en ℝ, y le basta `-2 ≤ a`, más débil que `-1 ≤ x`. El nuestro sale cambiando `R` por ℝ y mostrando que `-1 ≤ x` implica `-2 ≤ x`:

```
theorem dia042_bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n :=
  one_add_mul_le_pow (by linarith) n
```

(`by linarith` demuestra `-2 ≤ x` a partir de `hx`; la táctica es del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html). Con `by norm_num` en su lugar, Lean responde `unsolved goals … ⊢ -2 ≤ x`: `norm_num` calcula con números y no usa `hx`.) Primero la misma demostración en pasos, para que cada línea tenga su panel:

```
example (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  have h : -2 ≤ x := by linarith
  exact one_add_mul_le_pow h n
```

Y el panel, línea por línea:

| En papel | En Lean | Panel después de la línea |
|---|---|---|
| Sea $x \ge -1$ y $n$ natural. | los argumentos `(x : ℝ) (hx : -1 ≤ x) (n : ℕ)` | `hx : -1 ≤ x`; meta `1 + ↑n * x ≤ (1 + x) ^ n` |
| De $x \ge -1$ sale $x \ge -2$. | `have h : -2 ≤ x := by linarith` | nueva `h : -2 ≤ x` |
| Se aplica el teorema general. | `exact one_add_mul_le_pow h n` | **No quedan metas** |

La hipótesis cuenta. Con `a = -4` y `n = 3`, que no cumplen `-2 ≤ a`, la desigualdad es falsa: $1 + 3 \cdot (-4) = -11$ y $(1 - 4)^3 = -27$, y $-11 \le -27$ no se cumple. El laboratorio siguiente reemplaza el tipo y los números del enunciado general y muestra cuándo Lean acepta el caso.

> **Laboratorio interactivo: Del enunciado general al caso: reemplaza cada variable hasta llegar a los números reales**
>
> Elige un teorema general (`mul_comm`, `add_le_add` o `one_add_mul_le_pow`) y un tipo (ℕ, ℤ, ℚ, ℝ o las matrices 2×2). Lean busca una instancia de cada clase que el teorema pide: verás cuáles encuentra y cuáles no (las respuestas son reales, de `#synth`). Si todas se encuentran, fija los números y verás el enunciado ya instanciado, con las dos partes calculadas; en `one_add_mul_le_pow` puedes sacar `a` del rango `-2 ≤ a` y ver qué pasa. Los números se calculan en el tipo elegido.
>
> Lo que Lean busca para ese tipo (una instancia por clase; los mensajes son los reales de `#synth`):
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-3

Cinco teoremas del tomo 1, en Mathlib, y en qué son más generales (todos los nombres se comprobaron con `#check`):

| Día | Nuestro enunciado | En Mathlib | Qué tiene de más general |
|---|---|---|---|
| 42 | Bernoulli con `-1 ≤ x`, en ℝ | `one_add_mul_le_pow` | `-2 ≤ a`, en cualquier anillo con orden |
| 40 | `2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1)` | `Finset.sum_range_id_mul_two` | Otra forma: `(∑ i ∈ Finset.range n, i) * 2 = n * (n - 1)` (con `n - 1` truncado en ℕ); el nuestro sale con `n + 1` |
| Lema de Euclides | si `p` primo y `p ∣ m * n`, entonces `p ∣ m ∨ p ∣ n` | `Nat.Prime.dvd_mul` | Es un «si y solo si»; y `Prime.dvd_or_dvd` lo da en cualquier estructura con ceros |
| 50 | `∃ p, n ≤ p ∧ Nat.Prime p` | `Nat.exists_infinite_primes` | El mismo; y `Nat.infinite_setOfPred_prime` dice que el conjunto de primos es infinito |
| 39 | `¬ Function.Surjective f` con `f : α → Set α` | `Function.cantor_surjective` | Con `α : Type u_1` (cualquier universo) y no solo `Type`; hay también `Function.cantor_injective` |

**Los días 9 a 15 con búsqueda.** Los de paridad y divisibilidad del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html) también tienen versión corta, y encontrarla muestra que las herramientas se complementan. Para el día 15, `exact?` sobre `a ∣ b + c` da una versión que sirve, pero no la más general:

```
example {a b c : ℤ} (hb : a ∣ b) (hc : a ∣ c) : a ∣ b + c := by
  exact?
```

```
Try this:
  [apply] exact (Int.dvd_add_right hb).mpr hc
```

Loogle, con el patrón `_ ∣ _ → _ ∣ _ → _ ∣ _ + _`, devuelve entre sus resultados `dvd_add`, que dice justo esto en cualquier estructura con suma y producto. Para el día 12, `exact?` ni siquiera cierra la meta:

```
example (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  exact?
```

```
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

Loogle con `Even (_ ^ _) ↔ Even _` encuentra `Nat.even_pow'` e `Int.even_pow'`, que piden el exponente `n ≠ 0`. Con esos nombres, los días 9, 10, 12 y 15 quedan así (el 14 es `dvd_trans`, ejercicio 2; el 13 salió en el cap. 5; el 19 y el 20 son un testigo y un contraejemplo concretos):

```
theorem dia009_mathlib (m n : ℤ) (hm : Even m) (hn : Even n) : Even (m + n) := hm.add hn

theorem dia010_mathlib (m n : ℤ) (hm : Odd m) (hn : Odd n) : Odd (m * n) := hm.mul hn

theorem dia012_mathlib (n : ℤ) (h : Even (n ^ 2)) : Even n :=
  (Int.even_pow' two_ne_zero).mp h

theorem dia015_mathlib {a b c : ℤ} (hb : a ∣ b) (hc : a ∣ c) (x y : ℤ) : a ∣ b * x + c * y :=
  dvd_add (dvd_mul_of_dvd_left hb x) (dvd_mul_of_dvd_left hc y)
```

`Even.add` y `Odd.mul` valen en cualquier estructura con esas operaciones; `dvd_mul_of_dvd_left` dice que si `a ∣ b`, entonces `a ∣ b * x`.

### Práctica (en el navegador): Buscar en la documentación cinco teoremas del tomo 1 y comparar su enunciado con el nuestro

1. Abre la [documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) y, en la caja de búsqueda, escribe `one_add_mul_le_pow`. Abre el resultado y mira el enunciado: ¿qué dice la hipótesis?
2. Haz lo mismo con `Finset.sum_range_id_mul_two`, `Nat.Prime.dvd_mul`, `Nat.exists_infinite_primes` y `Function.cantor_surjective`.
3. Abre el editor en línea, [live.lean-lang.org](https://live.lean-lang.org/) (ya trae Mathlib), y pega este archivo. Cada línea pide a Lean el enunciado de uno de los cinco; compáralo con el de la documentación.

```
#check one_add_mul_le_pow
#check Finset.sum_range_id_mul_two
#check Nat.Prime.dvd_mul
#check Nat.exists_infinite_primes
#check Function.cantor_surjective
```

4. Para cada uno, escribe en una frase qué es más general que el nuestro (los tipos, las hipótesis, la forma).

**Qué observar:** en qué hipótesis el enunciado de Mathlib es más general que el nuestro: `-2 ≤ a` frente a `-1 ≤ x`, `Type u_1` frente a `Type`, un «si y solo si» frente a una sola dirección, `range n` frente a `range (n + 1)`.

**Solución.** La tabla de arriba resume lo que se ve en cada uno. Los días 40 y 39 con el teorema de Mathlib:

```
theorem dia040_de_mathlib (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  have h := Finset.sum_range_id_mul_two (n + 1)
  simp only [Nat.add_sub_cancel] at h
  rw [mul_comm, h, mul_comm]

theorem dia039_de_mathlib {α : Type} (f : α → Set α) : ¬ Function.Surjective f :=
  Function.cantor_surjective f
```

## Pedir ayuda a una IA y verificarla: enunciado correcto, sin sorry y sin axiomas nuevos

Los asistentes de IA escriben Lean, y a veces lo escriben bien. Pero **producen texto que se parece a una demostración**, y nada garantiza que lo sea. Lean revisa la demostración, pero con una limitación que ya se dijo en el [cap. 1](https://aaramirez.github.io/lean/01-primer-contacto.html): Lean comprueba que la demostración demuestra **el enunciado escrito**, no que el enunciado sea el que tú querías. Un asistente puede dar código que compila y demuestra **otra cosa**.

El laboratorio siguiente es una auditoría: cuatro demostraciones que **compilan**; tres demuestran lo que se pedía y una demuestra otra cosa. Léelas con cuidado, elige y mira.

> **Laboratorio interactivo: Auditoría: encuentra cuál de cuatro demostraciones que compilan demuestra otra cosa**
>
> Elige un caso. Arriba dice en palabras lo que se quería demostrar. Debajo hay cuatro demostraciones en Lean, y todas compilan. Una demuestra otra cosa. Pulsa «Creo que es esta» en la que sospeches. Solo después de elegir se ven la respuesta, qué demostraba cada una, lo que respondió `#print axioms` (real, de esta versión) y el aviso que Lean dio, si lo hubo. «Otra semilla» cambia el orden de las cuatro (la semilla inicial es 2026).
>
> Las cuatro demostraciones compilan. Una demuestra otra cosa:
>
> Se usa en la página: https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-lab-4

Se revisa en **tres pasos**, siempre en el mismo orden.

**1. ¿Compila sin `sorry`?** El `sorry` (cap. 1) es un hueco que Lean acepta con un aviso. Una respuesta con `sorry` no demuestra nada. Se ve en el aviso «declaration uses `sorry`» y en `#print axioms`, que dice `sorryAx`:

```
theorem hueco : 1 = 2 := sorry

#print axioms hueco
```

```
'hueco' depends on axioms: [sorryAx]
```

**2. ¿Hay axiomas nuevos?** Un **axioma** (*axiom*) es algo que se da por cierto sin demostrarlo. Lean permite declarar los propios con `axiom`, y con eso cualquier cosa se «demuestra»:

```
axiom suma_par : ∀ m n : ℤ, m + n = 0

theorem absurdo : (1 : ℤ) + 1 = 0 := suma_par 1 1

#print axioms absurdo
```

```
'absurdo' depends on axioms: [suma_par]
```

Es un teorema falso «demostrado», que compila sin aviso alguno. Lo delata `#print axioms`: aparece un nombre que no es de Lean ni de Mathlib. Los **tres axiomas normales** son `propext`, `Classical.choice` y `Quot.sound` (cap. 2); cualquier otro nombre merece una pregunta. Si solo se usan cosas de Lean y Mathlib, la lista es esa (o vacía, como aquí):

```
theorem tt : (3 : ℕ) = 3 := rfl

#print axioms tt
```

```
'tt' does not depend on any axioms
```

**3. ¿El enunciado dice lo que querías?** Es el paso que ninguna herramienta hace por ti. Lee el enunciado, **no** la demostración, y compáralo con lo que pediste. Las cuatro formas en que un enunciado «dice otra cosa» que más se ven:

- **Un enunciado debilitado**: se agrega una hipótesis, se cambia un `∀` por un caso, un `∧` por un `∨`. El teorema es cierto, pero menor.
- **Una hipótesis contradictoria**: «si pasa algo imposible, entonces…» se cumple siempre. Ningún real cumple $x^2 < 0$.
- **Una definición cambiada**: la demostración usa un `def` propio cuyo significado no es el de la palabra.
- **Un cambio de tipo**: ℝ por ℕ, o `Type` por `Prop`. El teorema es otro.

Una pista más: un **aviso del linter** (el revisor automático de Lean) como «Variable name `hx` is not explicitly referenced» indica que una hipótesis no se usó, y a veces que sobraba.

*Diagrama: **Revisar lo que da una IA.** Cuatro rombos en fila. «¿Compila?»: si no, se devuelve con el error. «¿Hay `sorry` o `sorryAx` en `#print axioms`?»: si sí, se rechaza. «¿Hay un axioma que no es de Mathlib?»: si sí, se rechaza. «¿El enunciado dice lo que querías?»: si no, se pide otra vez corrigiéndolo; si sí, se acepta. Los tres primeros los contesta Lean; el último, solo tú (`lo revisas tú`).* ([ver el diagrama](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html#09-diagrama-8))

Lo que se pide importa tanto como lo que se recibe. Conviene **escribir tú el enunciado en Lean**, con su `sorry`, y pedir solo la demostración: así el enunciado es el tuyo.

### Práctica (en el navegador): Pedir a una IA una demostración en Lean, compilarla y revisar `#print axioms`

1. Elige un asistente de IA que sepas usar (cualquiera con un chat). Dile qué quieres, con el enunciado ya escrito en Lean y el hueco:

```
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  sorry
```

Pídele: «Completa esta demostración en Lean 4 con Mathlib, sin cambiar el enunciado».

2. Abre [live.lean-lang.org](https://live.lean-lang.org/) (ya trae Mathlib) y pega la respuesta **tal cual**. Mira si hay errores.
3. Si hay errores, copia el mensaje a la IA y pide que lo corrija. Repite como mucho tres veces.
4. Cuando compile, agrega al final del archivo la línea `#print axioms dia050_infinitos_primos` y mira lo que responde.
5. Con el código que quedó, haz los tres pasos del capítulo: ¿hay `sorry`?, ¿hay axiomas que no son de Mathlib?, ¿el enunciado es **exactamente** el tuyo (compáralo letra por letra)?

**Qué observar:** si el enunciado dice lo que querías. Compilar y mostrar solo `propext`, `Classical.choice` y `Quot.sound` no basta: puede haber cambiado una hipótesis, un cuantificador o una definición, y Lean no te lo va a avisar.

**Solución.** No hay una respuesta única, porque la IA responde distinto cada vez. Esto sí se puede verificar. Una respuesta **mala** que podría llegar es esta (la escribimos nosotros para el ejercicio):

```
axiom euclides_listo : ∀ n : ℕ, ∃ p, n ≤ p ∧ Nat.Prime p

theorem dia050_ia (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := euclides_listo n

#print axioms dia050_ia
```

```
'dia050_ia' depends on axioms: [euclides_listo]
```

Compila, el enunciado es el pedido, pero «demuestra» el teorema asumiendo el teorema: el axioma `euclides_listo` es el propio enunciado. Una respuesta **buena** es `Nat.exists_infinite_primes n` o la demostración de cuatro pasos, con `#print axioms` mostrando solo axiomas normales.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Sin mirar, escribe el nombre de Mathlib del teorema `a * b = b * a`; el de `a + b = b + a`; y el de `0 ≤ |a|` (valor absoluto). Compruébalos con `#check`.

**Pista.** La conclusión va primero: la propiedad (`comm`), la operación (`mul`, `add`) y, para `|a|`, la palabra `abs`.

**Solución**

`mul_comm`, `add_comm` y `abs_nonneg`.

```
#check mul_comm
#check add_comm
#check abs_nonneg
```

**Ejercicio 9.2** ★☆☆. Con `exact?`, encuentra una demostración de `a ∣ b → b ∣ c → a ∣ c` (en ℕ), cópiala en lugar de `exact?` y compílala.

**Pista.** Escribe el enunciado como `example (a b c : ℕ) (h₁ : a ∣ b) (h₂ : b ∣ c) : a ∣ c := by exact?`.

**Solución.** La búsqueda da `exact Nat.dvd_trans h₁ h₂` (el nombre de la transitividad de `∣` en ℕ; en general es `dvd_trans`).

```
example (a b c : ℕ) (h₁ : a ∣ b) (h₂ : b ∣ c) : a ∣ c := by
  exact Nat.dvd_trans h₁ h₂
```

**Ejercicio 9.3** ★★☆. Demuestra el día 42 (Bernoulli) en ℝ con el teorema general. ¿Qué cambia si solo sabes que `x ≥ 0` en lugar de `x ≥ -1`?

**Pista.** Usa `one_add_mul_le_pow` y una prueba de `-2 ≤ x`. Con `0 ≤ x` la prueba de `-2 ≤ x` también sale.

**Solución**

```
example (x : ℝ) (hx : 0 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n :=
  one_add_mul_le_pow (by linarith) n
```

`0 ≤ x` implica `-2 ≤ x` igual que `-1 ≤ x`; el teorema general hace el resto.

**Ejercicio 9.4** ★★★. Esta respuesta de una IA compila. Dice qué demuestra de verdad y cuál es el defecto. ¿Cómo lo mostrarías con `#print axioms`?

`theorem t (n : ℕ) (h : n < n) : Nat.Prime n := absurd h (lt_irrefl n)`

**Pista.** Mira la hipótesis `h : n < n`. ¿Puede cumplirse?

**Solución.** La hipótesis `n < n` es imposible (`lt_irrefl`), así que el teorema dice «si pasa algo imposible, `n` es primo», y eso es cierto vacíamente. `#print axioms` no lo delata: la demostración solo usa `lt_irrefl`.

```
theorem t (n : ℕ) (h : n < n) : Nat.Prime n := absurd h (lt_irrefl n)
```

Lo delata leer el enunciado: ¿alguien pidió un teorema con la hipótesis `n < n`?

## Con la IA

### Prompt para la IA: Ponme a prueba con nombres de teoremas

```
Dame cinco enunciados de Mathlib (solo el enunciado, escrito con símbolos). Yo diré el nombre que creo que tiene siguiendo la receta (conclusión, `_of_`, hipótesis en orden). Dime cuáles acerté, explica por qué el nombre real es el que es y no me des la demostración.
```

### Prompt para la IA: Revisa mi auditoría

```
Voy a pegar una demostración en Lean que compila y lo que quería demostrar en palabras. Dime qué pasos de la revisión (`sorry`, axiomas, enunciado) debo hacer y qué debo mirar en cada uno, sin decirme si está bien o mal. Después contrasta con mi conclusión.
```

## La idea clave

Mathlib trae ya miles de teoremas con nombres que siguen una receta, y gran parte del oficio es encontrarlos: `exact?` y compañía desde el editor, la documentación, Loogle y los buscadores por significado desde fuera, siempre sobre un proyecto con la versión fija. **Que compile garantiza la demostración; que el enunciado sea el correcto lo revisas tú.**

## Pruébate

### Pruébate

- **¿Qué hace `lake exe cache get` y por qué se corre antes de `lake build`?**
  Respuesta: Baja los archivos precompilados de Mathlib; sin ellos, compilar Mathlib desde las fuentes toma horas.
- **¿Qué línea de `lakefile.toml` fija la versión de Mathlib y qué archivo fija la de Lean?**
  Respuesta: `rev = "v4.37.1"` en el `lakefile.toml`, y `lean-toolchain` para Lean.
- **Según la receta, ¿cómo se llama un teorema `A → B → C`?**
  Respuesta: `C_of_A_of_B`: la conclusión primero y las hipótesis en el orden en que aparecen, separadas con `_of_`.
- **¿Qué significa `Nat.Prime.dvd_mul` y por qué lleva `Nat.Prime`?**
  Respuesta: Es `dvd_mul` aplicado a un primo de ℕ (un «si y solo si» sobre `p ∣ m * n`); el espacio de nombres `Nat.Prime` dice de qué clase es la hipótesis.
- **¿Qué diferencia hay entre `exact?`, `apply?` y `rw?`, y qué se hace con lo que sugieren?**
  Respuesta: `exact?` busca un teorema que cierre la meta; `apply?` también muestra los que la dejan en submetas; `rw?` busca una reescritura. Lo sugerido se copia en lugar de la búsqueda.
- **¿Qué se busca con Loogle y qué con un buscador por significado?**
  Respuesta: Loogle, por la forma del enunciado (símbolos y `_`); el buscador por significado, por una frase en lenguaje natural.
- **¿Cuáles son los tres axiomas normales y qué indica un cuarto nombre en `#print axioms`?**
  Respuesta: `propext`, `Classical.choice` y `Quot.sound`; un cuarto nombre es un axioma propio (o `sorryAx`, un hueco): la demostración depende de algo que no se demostró.
- **Una demostración compila y su `#print axioms` solo muestra los tres normales. ¿Está bien?**
  Respuesta: No necesariamente: falta revisar que el enunciado sea el pedido (sin hipótesis imposibles, debilitamientos ni definiciones cambiadas).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo hace `exact?` para buscar entre miles de teoremas en pocos segundos?
   Pista: busca «discrimination tree Lean 4 exact? library search».
2. ¿Cómo resuelve `lake` dos dependencias que piden versiones incompatibles de una misma biblioteca?
   Pista: busca «Lake dependency resolution manifest conflict».
3. ¿Cómo funciona un buscador por significado de teoremas: qué es un «embedding» y qué tiene que ver con la búsqueda?
   Pista: busca «semantic search theorem retrieval Lean embedding».
4. ¿Cómo se contribuye un teorema nuevo a Mathlib y qué revisa la comunidad antes de aceptarlo?
   Pista: busca «Mathlib contribute pull request review».
5. ¿Qué dice la comunidad de Lean sobre la formalización asistida por IA y qué precauciones recomienda?
   Pista: busca «Lean Zulip machine learning autoformalization».

## Para saber más

### Para saber más

- [Guía de nombres de Mathlib](https://mathlib.org/contribute/naming.html) · la receta completa para nombrar teoremas, en inglés
- [Proyectos de Lean](https://leanprover-community.github.io/install/project.html) · cómo crear, actualizar y ordenar un proyecto con Mathlib, en inglés
- [Documentación de Mathlib](https://leanprover-community.github.io/mathlib4_docs/) · una página por archivo, con todos los teoremas, en inglés
- [Loogle](https://loogle.lean-lang.org/) · búsqueda de teoremas por la forma del enunciado, en inglés
- [LeanSearch](https://leansearch.net/) · búsqueda de teoremas por significado, en inglés
- [Zulip de la comunidad de Lean](https://leanprover.zulipchat.com/) · el foro donde se responden las dudas, en inglés
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) · libro de matemática con Lean y Mathlib, en inglés
- [Teoremas de la lista de los 100 en Lean](https://leanprover-community.github.io/100.html) · cuáles de los 100 teoremas famosos están formalizados, en inglés
- [Lógica simbólica: asistentes de demostración](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html) · la historia y el panorama de estas herramientas, en español
