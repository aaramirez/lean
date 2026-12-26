---
titulo: "Un proyecto propio: formalizar un día de 365"
curso: "Lean: demostraciones que se compilan"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/lean/13-proyecto-propio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Un proyecto propio: formalizar un día de 365

*Una demostración suelta se escribe de una sentada; un proyecto se planifica. Este capítulo formaliza el día 50, los infinitos primos, de principio a fin: se elige bien, se prueba el enunciado con ejemplos, se escribe el plano con huecos (sorry) y su grafo de dependencias, se llenan los huecos, y se deja a GitHub revisando cada cambio. Después enseña a actualizar Mathlib sin romper nada y qué espera la comunidad de quien quiere aportar a la biblioteca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/13-proyecto-propio.html.

El material de Matemática está en proceso de curado: puede tener errores.

> **Imagínalo así.** Nadie levanta una casa poniendo ladrillos hasta que se acaban. Primero hay un **plano**: dice qué cuartos habrá, cuál se apoya en cuál y cuáles pueden construirse a la vez, y firma que, si cada cuarto sale bien, la casa se sostiene. Después se construye cuarto por cuarto, y un inspector revisa cada entrega. Formalizar un teorema largo funciona igual: el plano son los lemas enunciados y sin demostrar, y los huecos se llenan después.

Un proyecto es otra escala que un ejercicio: varios resultados que se apoyan unos en otros y que hay que poder volver a compilar dentro de un año. El ejemplo que recorre el capítulo es el que ya conoces del tomo 1 y que entró en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) como una sola línea de Mathlib. Esta vez lo hacemos nosotros, pieza por pieza. En papel:

**Observación 13.1** (La galería). **Día 50** (entró en el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) con el nombre `Nat.exists_infinite_primes`; vuelve aquí como proyecto completo) y **día 39**, Cantor (entró en el [cap. 7](https://aaramirez.github.io/lean/07-conjuntos-y-funciones.html); aquí sirve de ejemplo de un día demasiado pequeño). Vienen del [tomo 1 de 365 demostraciones](https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html), en preparación.

**Teorema 13.2** (día 50, infinitos primos). Para todo natural $n$ existe un número primo $p$ con $n\le p$.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/lean/13-proyecto-propio.html#lean13-primos).** Sea $N=n!+1$. Primero, $N\ne1$, porque $n!\ge1$. Todo número distinto de 1 tiene algún divisor primo; sea $p$ el menor divisor de $N$ mayor que 1 (es primo). Veamos que $n\le p$. Si fuera $p<n$, entonces $p$ sería uno de los factores de $n!=1\cdot2\cdots n$, y dividiría a $n!$. Pero $p$ también divide a $N=n!+1$, así que divide a la diferencia $N-n!=1$, y ningún primo divide a 1. Esa contradicción prueba $n\le p$. $\blacksquare$

∎

## Elegir bien: tamaño, dependencias y qué hay en Mathlib

> **Imagínalo así.** Para cocinar para invitados por primera vez no se elige un banquete de siete tiempos sino un plato que cabe en una olla. Con los proyectos de Lean pasa lo mismo.

Tres preguntas, en este orden, separan un buen primer proyecto de uno que se atasca:

1. **Tamaño.** ¿La demostración cabe en una página y tiene de 3 a 6 pasos con vida propia? Menos es un ejercicio; más es un proyecto de equipo.
2. **Dependencias.** ¿Todo lo que el enunciado menciona existe ya en Mathlib (números, primos, divisibilidad), o hay que definir objetos nuevos?
3. **Qué hay en Mathlib.** Busca el teorema con las herramientas del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html) (`exact?`, [Loogle](https://loogle.lean-lang.org/)). Si ya está, lo formalizas igual y comparas (sección 4).

*Diagrama: **¿Este día es un buen proyecto?** Tres preguntas en orden: tamaño, definiciones nuevas y si Mathlib ya lo trae. Un «no» a la primera pide partir el día en dos; un «sí» a la segunda lo vuelve un proyecto grande, con las definiciones primero.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-1))

La tabla aplica las preguntas a algunos días del tomo 1. Los nombres de Mathlib se comprobaron con `#check` en esta versión.

| Día | Lemas propios | Definiciones nuevas | En Mathlib | Veredicto |
|---|---|---|---|---|
| 39, Cantor | 1 | no | `Function.cantor_surjective` | demasiado pequeño: es un ejercicio del cap. 7 |
| 50, infinitos primos | 4 | no | `Nat.exists_infinite_primes` | tamaño ideal: este capítulo |
| 17, el corazón de $\sqrt2$ | 3 | no | `irrational_sqrt_two` (el teorema completo) | bueno: es la práctica |
| 46, división euclidiana | 3 | no | `Nat.div_add_mod`, `Nat.div_mod_unique` | bueno |
| 49, factorización única | muchos | sí: «producto de primos salvo el orden» | `Nat.primeFactorsList_unique` | grande: primero hay que definir qué es la lista |

## El enunciado primero: probarlo con ejemplos antes de demostrarlo

> **Imagínalo así.** Antes de cortar la tela se mide dos veces: un enunciado mal escrito es una tela mal cortada, y Lean coserá el traje equivocado sin avisar.

El primer archivo del proyecto contiene solo el enunciado, con un `sorry` donde irá la demostración. Si compila, el enunciado «tipa»: está bien escrito como texto de Lean. No dice nada todavía de si es el que querías.

```
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  sorry
```

Lean avisa que usa `sorry`, justo lo que se espera de un plano. Antes de demostrarlo, haz tres pruebas baratas.

**Con ejemplos concretos.** `#eval` calcula (con una proposición pequeña como `Nat.Prime 11` responde `true` o `false`), y `example` con un testigo comprueba un caso. En el día 50 se puede incluso mirar la idea de la demostración:

```
open Nat

#eval Nat.Prime 11
#eval (List.range 8).map (fun n ↦ (n ! + 1).minFac)
#eval (List.range 8).map (fun n ↦ decide (n ≤ (n ! + 1).minFac))

example : ∃ p, 10 ≤ p ∧ Nat.Prime p := ⟨11, by norm_num, by norm_num⟩
example : (7 ! + 1).minFac = 71 := by norm_num
```

```
true
[2, 2, 3, 7, 5, 11, 7, 71]
[true, true, true, true, true, true, true, true]
```

`n !` es el factorial (hace falta `open Nat` para escribirlo así), y `Nat.minFac` es el menor divisor primo de un número. La segunda línea dice que, para $n=0,\dots,7$, el menor divisor primo de $n!+1$ es 2, 2, 3, 7, 5, 11, 7 y 71; la tercera, que en esos ocho casos $n\le p$. Y $7!+1=5041=71^2$ no es primo, pero su menor factor primo sirve.

**Con casos límite.** Un enunciado correcto para $n=10$ puede fallar en $n=0$ o $n=1$. Prueba siempre el cero, el uno y un valor grande.

**Con enunciados vecinos mal escritos.** Escribe, a propósito, los enunciados que podrían confundirse con el tuyo y mira qué pasa con ellos. Primero pruébalo tú:

> **Laboratorio interactivo: ¿El enunciado es el correcto? Encuentra el caso límite que lo vuelve trivial o falso**
>
> Nueve enunciados de «hay infinitos primos», todos escritos en Lean y todos compilables. Elige uno, mueve $n$ (o usa los botones de casos sugeridos) y mira en qué valores se cumple. La tira de arriba muestra cada $n$ de 0 a 40: ✓ si el enunciado se cumple, ✗ si no. Después decide para **todos** los $n$: «dice lo que quiero», «se cumple, pero por un motivo tonto» o «es falso». Pulsa «Comprobar» para ver la razón.
>
> Tu veredicto sobre el enunciado, para **todos** los n:
>
> Simulación: el Lean verdadero está en la práctica. Todos estos enunciados compilan: Lean no distingue el bueno de los malos.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-1

Ahora la lectura de lo que probaste. Cuatro de esos enunciados compilan y se demuestran, y ninguno dice «hay infinitos primos»:

```
theorem sin_primos (n : ℕ) : ∃ p, n ≤ p := ⟨n, le_refl n⟩

theorem con_o (n : ℕ) : ∃ p, n ≤ p ∨ Nat.Prime p := ⟨n, Or.inl (le_refl n)⟩

theorem impar (n : ℕ) : ∃ p, n ≤ p ∧ p % 2 = 1 := ⟨2 * n + 1, by omega, by omega⟩

theorem vacia (n : ℕ) : ∀ p, Nat.Prime p → p < 2 → n ≤ p := by
  intro p hp hlt
  have := hp.two_le
  omega
```

El primero olvidó «primo»; el segundo escribió «o» donde iba «y», y basta `p = n`; el tercero cambió «primo» por «impar»; el cuarto es una verdad vacía: ningún primo es menor que 2, así que la implicación se cumple sin decir nada de $n$. Y un enunciado falso se detecta cuando no hay forma de cerrarlo con ningún testigo:

```
example : ¬ ∀ n : ℕ, ∃ p, p ≤ n ∧ Nat.Prime p := by
  intro h
  obtain ⟨p, hp, hq⟩ := h 0
  have := hq.two_le
  omega
```

Con el `≤` al revés, el enunciado es falso para $n=0$ (no hay primos menores o iguales que 0). Lean acepta todos como texto; solo la lectura atenta los distingue.

*Diagrama: **Quién revisa qué.** De la idea en papel al enunciado, la flecha la comprueba **una persona**, con ejemplos y casos límite: Lean no sabe qué querías decir. Del enunciado a la demostración, la flecha la comprueba **Lean**. Un enunciado equivocado con una demostración impecable es el error más caro, porque nadie lo ve.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-2))

## El plano: lemas con sorry y su grafo de dependencias

> **Imagínalo así.** Un plano de obra dibuja los cuartos, no los ladrillos: dice que la cocina y el baño pueden construirse a la vez, pero que el techo espera a las paredes.

**Del papel al plano.** Se lee la demostración en papel frase por frase y se pregunta en cada una: ¿esta frase afirma algo con su propio enunciado, con su propia demostración y que otras frases usan? Si sí, es un **lema** (*lemma*); si es un paso que una táctica resuelve en una línea o un teorema de Mathlib, no. Practícalo:

> **Laboratorio interactivo: Del papel al plano: marca en una demostración las frases que esconden un lema**
>
> Elige una demostración en papel (el día 50 o el día 16) y toca las frases que, para formalizarlas, necesitarían su propio lema: un enunciado que se pueda escribir y demostrar aparte. Pulsa «Comprobar»: cada frase muestra si lo era y por qué, y el plano escrito en Lean aparece debajo. La respuesta no se ve antes de comprobar.
>
> Toca las frases que, para formalizarlas, necesitan su propio lema: un enunciado que se pueda escribir y demostrar aparte. Volver a tocar la desmarca.
>
> Simulación: el plano que muestra es el que compila en Lean 4.37.1 con `sorry` en cada hueco.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-2

*Diagrama: **Del papel al plano.** A la izquierda, seis frases de la demostración del día 50. A la derecha, el lema de Lean que esconde cada una (borde punteado: tiene `sorry`). Las dos frases del medio forman un solo lema, `lema_no_divide`, que usa por dentro dos teoremas de Mathlib. La última frase es el teorema principal.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-3))

El plano del día 50, escrito en Lean, tiene cuatro lemas, todos con `sorry`, y el teorema principal **ya demostrado a partir de ellos**. Ese detalle importa: si el teorema principal compila a partir de los enunciados de los lemas, el plano es coherente, es decir, si cada lema sale bien, el teorema queda demostrado. Es la firma del plano.

```
open Nat

theorem lema_ne_uno (n : ℕ) : n ! + 1 ≠ 1 := by
  sorry

theorem lema_primo (n : ℕ) : (n ! + 1).minFac.Prime := by
  sorry

theorem lema_no_divide (n p : ℕ) (hp : 1 < p) (hpn : p ≤ n) : ¬ p ∣ n ! + 1 := by
  sorry

theorem lema_cota (n : ℕ) : n ≤ (n ! + 1).minFac := by
  sorry

theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p :=
  ⟨(n ! + 1).minFac, lema_cota n, lema_primo n⟩

#print axioms dia050_infinitos_primos
```

```
'dia050_infinitos_primos' depends on axioms: [propext, sorryAx, Classical.choice, Quot.sound]
```

Lean avisa que cuatro declaraciones usan `sorry`, y `#print axioms` lo confirma con **`sorryAx`**, el axioma que `sorry` introduce. Mientras `sorryAx` aparezca, el teorema principal compila pero no está demostrado.

El **grafo de dependencias** (*dependency graph*) dibuja qué lema usa a cuál.

*Diagrama: **El grafo del día 50.** Arriba, el teorema principal; abajo, lo que cada pieza usa. Los lemas con borde punteado son los huecos; las cajas con borde azul son teoremas de Mathlib. `lema_ne_uno` y `lema_no_divide` no se apuntan entre sí: se pueden demostrar al mismo tiempo, por dos personas, sin esperarse.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-4))

Con el grafo se ve lo que se puede **repartir**: los lemas sin flecha entre sí van en paralelo, y los demás esperan a los que usan. También se ve el **camino crítico** (*critical path*): la cadena más larga de dependencias, que fija el tiempo mínimo aunque haya mucha gente. Parte el mismo teorema en más o menos bloques y compara:

> **Laboratorio interactivo: El plano: parte un teorema en lemas y mira cuáles se pueden hacer en paralelo**
>
> Mueve «bloques» para partir la demostración del día 50 en 1, 2, 3, 5 o 7 bloques; el grafo y el reparto en el tiempo se rehacen. Mueve «personas» y mira qué bloques se hacen a la vez. El camino de borde grueso es el crítico. Prueba el lema que nadie usa. ¿Con cuántos bloques el proyecto termina antes? ¿Cambia con más gente?
>
> Simulación con costos de ejemplo: cada bloque cuesta sus líneas de demostración más 1 por escribir su enunciado y conectarlo. Las líneas son las de la demostración del día 50 de este capítulo.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-3

Partir más no siempre acelera: cada lema cuesta un enunciado, y el camino crítico manda. Un buen plano busca lemas con sentido propio, no el mayor número.

**Cuando el plano es de cien personas.** En los proyectos grandes el plano no se escribe como código Lean sino como un documento en prosa y fórmulas, enlazado con el código. La herramienta más usada es [`leanblueprint`](https://github.com/PatrickMassot/leanblueprint) (de Patrick Massot): en un archivo de LaTeX cada enunciado y cada demostración marca con `\lean{…}` qué declaración de Lean le corresponde, con `\uses{…}` de qué otros enunciados depende (así se dibuja el grafo) y con `\leanok` cuándo ya está formalizado. Un fragmento para nuestro teorema:

```
\begin{lemma}[Cota]
  \label{lem:cota}
  \lean{lema_cota}
  \uses{lem:primo, lem:no_divide}
  Para todo $n$, $n \le \operatorname{minFac}(n!+1)$.
\end{lemma}
```

El grafo colorea cada nodo según su estado y se publica como página web. Con este método trabajan equipos como el del proyecto [Equational Theories](https://teorth.github.io/equational_theories/) (lanzado por Terence Tao en septiembre de 2024), que busca probar o refutar más de 22 millones de implicaciones entre leyes ecuacionales, con cientos de personas; sus enunciados están en Lean y su plano, en un [blueprint público](https://teorth.github.io/equational_theories/blueprint/).

## Llenar los huecos y mantener la demostración legible

> **Imagínalo así.** Con el plano firmado, cada obrero toma un cuarto, y después de cada entrega se revisa que la casa sigue en pie.

El método es mecánico, y es el ciclo de abajo de la figura que viene después de los lemas: elige un hueco, quita su `sorry`, demuéstralo, compila, y mira que hay un `sorry` menos. Empecemos por los dos que no dependen de nadie. Para `lema_ne_uno`, el papel dice «porque $n!\ge1$» y Lean lo escribe igual:

```
open Nat

theorem lema_ne_uno (n : ℕ) : n ! + 1 ≠ 1 := by
  have := Nat.factorial_pos n
  omega

theorem lema_primo (n : ℕ) : (n ! + 1).minFac.Prime :=
  Nat.minFac_prime (lema_ne_uno n)
```

`Nat.factorial_pos n` dice `0 < n !`; con eso, `omega` (el cap. 5) cierra `n ! + 1 ≠ 1`. `Nat.minFac_prime` dice que el menor factor primo de un número distinto de 1 es primo, y el argumento es el lema que acabamos de probar. El corazón es `lema_no_divide`. Aquí van en paralelo el papel, la línea de Lean y el panel de metas, tal como los muestra el editor (`n p : ℕ`, `hp : 1 < p` y `hpn : p ≤ n` están siempre):

```
1. Papel: Quiero que ningún p con 1 < p ≤ n divida a n! + 1
   Lean:  (antes de intro)
   Panel: ⊢ ¬p ∣ n ! + 1

2. Papel: Supongamos que p divide a n! + 1
   Lean:  intro h
   Panel: h : p ∣ n ! + 1 ⊢ False

3. Papel: Como p ≤ n, p es un factor de n!, así que divide a n!
   Lean:  have h1 : p ∣ n ! := Nat.dvd_factorial (by omega) hpn
   Panel: h1 : p ∣ n ! ⊢ False

4. Papel: Si divide a n! y a n! + 1, divide a la diferencia, 1
   Lean:  have h2 : p ∣ 1 := (Nat.dvd_add_right h1).mp h
   Panel: h2 : p ∣ 1 ⊢ False

5. Papel: Lo único que divide a 1 es 1
   Lean:  have h3 : p = 1 := Nat.dvd_one.mp h2
   Panel: h3 : p = 1 ⊢ False

6. Papel: Pero 1 < p: contradicción
   Lean:  omega
   Panel: No quedan metas
```

```
open Nat

theorem lema_no_divide (n p : ℕ) (hp : 1 < p) (hpn : p ≤ n) : ¬ p ∣ n ! + 1 := by
  intro h
  have h1 : p ∣ n ! := Nat.dvd_factorial (by omega) hpn
  have h2 : p ∣ 1 := (Nat.dvd_add_right h1).mp h
  have h3 : p = 1 := Nat.dvd_one.mp h2
  omega
```

`Nat.dvd_factorial` pide `0 < p` (se cierra con `omega` desde `hp`) y `p ≤ n`. `Nat.dvd_add_right h1` dice que, sabiendo `p ∣ n !`, «`p` divide a `n ! + 1`» equivale a «`p` divide a 1», y `.mp` es la ida. Falta el último lema, que usa a los otros dos. En papel: «si $p<n$, entonces $p\le n$ y $1<p$, así que $p$ no divide a $N$; pero sí lo divide».

```
theorem lema_cota (n : ℕ) : n ≤ (n ! + 1).minFac := by
  by_contra h
  push Not at h
  have hp : 1 < (n ! + 1).minFac := (lema_primo n).one_lt
  exact lema_no_divide n _ hp h.le (Nat.minFac_dvd _)
```

```
1. Papel: Supongamos lo contrario de la conclusión: que no vale n ≤ p
   Lean:  by_contra h
   Panel: h : ¬n ≤ (n ! + 1).minFac ⊢ False

2. Papel: «No vale n ≤ p» es lo mismo que p < n
   Lean:  push Not at h
   Panel: h : (n ! + 1).minFac < n ⊢ False

3. Papel: p es primo, así que 1 < p
   Lean:  have hp : 1 < (n ! + 1).minFac := (lema_primo n).one_lt
   Panel: hp : 1 < (n ! + 1).minFac ⊢ False

4. Papel: Y p divide a N; el lema da la contradicción
   Lean:  exact lema_no_divide n _ hp h.le (Nat.minFac_dvd _)
   Panel: No quedan metas
```

`push Not at h` convierte `¬n ≤ …` en `… < n` (el [cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html) explica `push Not`, el nombre nuevo de `push_neg`). `h.le` pasa de `<` a `≤`, y `Nat.minFac_dvd` dice que el menor factor divide al número. El teorema principal no cambia. Con los cuatro lemas llenos, `#print axioms` da lo que queríamos ver:

```
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p :=
  ⟨(n ! + 1).minFac, lema_cota n, lema_primo n⟩

#print axioms dia050_infinitos_primos
#print axioms Nat.exists_infinite_primes
```

```
'dia050_infinitos_primos' depends on axioms: [propext, Classical.choice, Quot.sound]
'Nat.exists_infinite_primes' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Sin `sorryAx`. El teorema depende solo de los tres axiomas estándar de Lean, igual que el de Mathlib. Es la diferencia entre la figura de la izquierda y la de la derecha:

*Diagrama: **El plano y el proyecto lleno.** Con `sorry` en `lema_cota`, el teorema principal depende de `sorryAx`; al llenar el hueco desaparece. Abajo, el ciclo de cada hueco: quitar el `sorry`, demostrar, compilar y volver a mirar `#print axioms` del teorema que importa; si queda `sorryAx`, se repite con otro hueco.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-5))

**Compararlo con Mathlib.** El teorema ya está en la biblioteca, y la comparación enseña: nuestro enunciado es idéntico, y se puede usar uno para cerrar el otro (`example (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := Nat.exists_infinite_primes n`). La de Mathlib usa la misma idea en un solo término, sin lemas aparte.

**Mantenerla legible.** Los lemas, los nombres de las hipótesis y las explicaciones son lo que permite volver a la demostración en un año. Compara la versión del curso de `lema_cota` con una más corta, que hace lo mismo:

```
open Nat

theorem lema_cota_corta (n : ℕ) : n ≤ (n ! + 1).minFac :=
  le_of_not_ge fun h ↦
    (lema_primo n).not_dvd_one
      ((Nat.dvd_add_iff_right (Nat.dvd_factorial (Nat.minFac_pos _) h)).2
        (Nat.minFac_dvd _))
```

Compila, pero es un solo término con cuatro llamadas anidadas: no se puede leer ni depurar paso a paso. Reglas que ayudan, las de Mathlib en pequeño:

- Un **lema por idea**, con un nombre que diga qué afirma (`lema_cota`, no `lema_3`).
- **Hipótesis con nombre** (`h1`, `hp`, `hpn`) y `have` para cada paso intermedio.
- Líneas de **hasta 100 caracteres** y demostraciones cortas: la guía de estilo de Mathlib pone un máximo duro de 200 líneas por declaración (sin contar comentarios), pide que sea considerablemente menos, y más de unas 30 suscita preguntas; un lema largo se parte en lemas.
- **Comentarios** donde la idea no se ve y un docstring (comentario de documentación, `/-- … -/`) antes de cada teorema.

Un archivo completo del proyecto, tal como se vería publicado:

```
open Nat

/-- Un natural más uno por el factorial no es 1: el factorial es positivo. -/
theorem lema_ne_uno (n : ℕ) : n ! + 1 ≠ 1 := by
  have := Nat.factorial_pos n
  omega

/-- El menor factor de `n ! + 1` es primo. -/
theorem lema_primo (n : ℕ) : (n ! + 1).minFac.Prime :=
  Nat.minFac_prime (lema_ne_uno n)

/-- Ningún `p` con `1 < p ≤ n` divide a `n ! + 1`: dividiría a `n !` y a la diferencia, 1. -/
theorem lema_no_divide (n p : ℕ) (hp : 1 < p) (hpn : p ≤ n) : ¬ p ∣ n ! + 1 := by
  intro h
  have h1 : p ∣ n ! := Nat.dvd_factorial (by omega) hpn
  have h2 : p ∣ 1 := (Nat.dvd_add_right h1).mp h
  have h3 : p = 1 := Nat.dvd_one.mp h2
  omega

/-- El menor factor primo de `n ! + 1` no es menor que `n`. -/
theorem lema_cota (n : ℕ) : n ≤ (n ! + 1).minFac := by
  by_contra h
  push Not at h
  have hp : 1 < (n ! + 1).minFac := (lema_primo n).one_lt
  exact lema_no_divide n _ hp h.le (Nat.minFac_dvd _)

/-- Día 50: para todo `n` hay un primo `p` con `n ≤ p`. -/
theorem dia050_infinitos_primos (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p :=
  ⟨(n ! + 1).minFac, lema_cota n, lema_primo n⟩

#print axioms dia050_infinitos_primos
```

```
'dia050_infinitos_primos' depends on axioms: [propext, Classical.choice, Quot.sound]
```

El laboratorio simula este proyecto (cuatro lemas, el teorema principal y dos consecuencias) cuando se deja un hueco, se llena o se hace trampa con un `axiom`:

> **Laboratorio interactivo: Tablero del proyecto: cierra huecos y mira qué teoremas quedan verificados de verdad**
>
> Cada lema está en uno de tres estados: `sorry`, demostrado o con un `axiom` agregado. Cambia los estados y mira qué dice `#print axioms` y cuántos teoremas quedan verificados de verdad. Activa las dos opciones de GitHub y mira cuándo deja de dar verde un proyecto que solo lo parece.
>
> Cada lema del plano está en uno de tres estados. Cámbialos y mira qué teoremas quedan verificados de verdad.
>
> Simulación: las salidas de `#print axioms` siguen el orden y los nombres que da Lean 4.37.1. Los textos de la compilación y de GitHub son ilustrativos (resumen de lo que hace cada opción). El Lean verdadero está en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/lean/13-proyecto-propio.html#13-lab-4

El tablero deja una regla: **un teorema está verificado cuando `#print axioms` no muestra nada fuera de `propext`, `Classical.choice` y `Quot.sound`**. Un `sorry` o un `axiom` en cualquier lema del que dependa se propaga hasta el teorema principal. Es la lista de comprobación de la comunidad en [«Did you prove it?»](https://leanprover-community.github.io/did_you_prove_it.html): proyecto en un repositorio, `lake build` sin errores, la demostración dentro de lo que se compila, solo axiomas estándar, y que el enunciado diga lo que se afirma.

### Práctica (en el navegador): Formaliza el día 17, el corazón de la irracionalidad de la raíz de 2, con al menos tres lemas propios

En el editor en línea de Lean (https://live.lean-lang.org/, ya trae Mathlib) o en tu proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html), formaliza el día 17 del tomo 1: no hay enteros $p$ y $q$, no ambos pares, con $p^2=2q^2$. La demostración en papel: si $p^2=2q^2$, entonces $p^2$ es par y por el día 12 $p$ es par, $p=2k$; entonces $4k^2=2q^2$, así que $q^2=2k^2$ es par, y por el día 12 $q$ también es par: contradicción. Este es el plano, con tres lemas y el teorema armado; completa los `sorry`:

```
theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  sorry

theorem lema_p_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) : Even p := by
  sorry

theorem lema_q_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) (hp : Even p) : Even q := by
  sorry

theorem dia017_corazon_raiz2 : ¬ ∃ p q : ℤ, ¬ (Even p ∧ Even q) ∧ p ^ 2 = 2 * q ^ 2 := by
  rintro ⟨p, q, hno, h⟩
  have hp := lema_p_par p q h
  exact hno ⟨hp, lema_q_par p q h hp⟩
```

1. Antes de demostrar nada, haz las pruebas de la sección 2: un `example` con $p=2$ y $q=1$ (no cumple $p^2=2q^2$) o con $p=0$ y $q=0$ (sí cumple, pero **ambos son pares**, y por eso el enunciado exige «no ambos pares»).
2. Dibuja el grafo de dependencias.
3. Llena los huecos de uno en uno, compilando después de cada uno. Para `dia012_cuadrado_par` sirve la solución del [cap. 5](https://aaramirez.github.io/lean/05-igualdad-y-calculo.html).
4. Al final, agrega `#print axioms dia017_corazon_raiz2` y comprueba que no aparece `sorryAx`.

**Qué observar:** que al terminar, `#print axioms` no muestra `sorryAx`; y qué lema fue el más largo.

**Solución**

```
theorem dia012_cuadrado_par (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  rcases Int.even_or_odd n with hn | ⟨k, hk⟩
  · exact hn
  · exfalso
    obtain ⟨r, hr⟩ := h
    have h2 : n ^ 2 = 2 * (2 * k ^ 2 + 2 * k) + 1 := by
      rw [hk]
      ring
    omega

theorem lema_p_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) : Even p := by
  apply dia012_cuadrado_par
  rw [h]
  exact ⟨q ^ 2, by ring⟩

theorem lema_q_par (p q : ℤ) (h : p ^ 2 = 2 * q ^ 2) (hp : Even p) : Even q := by
  obtain ⟨k, hk⟩ := hp
  subst hk
  apply dia012_cuadrado_par
  have h2 : q ^ 2 = 2 * k ^ 2 := by linarith
  exact ⟨k ^ 2, by rw [h2]; ring⟩

theorem dia017_corazon_raiz2 : ¬ ∃ p q : ℤ, ¬ (Even p ∧ Even q) ∧ p ^ 2 = 2 * q ^ 2 := by
  rintro ⟨p, q, hno, h⟩
  have hp := lema_p_par p q h
  exact hno ⟨hp, lema_q_par p q h hp⟩

#print axioms dia017_corazon_raiz2
```

Otros días con enunciado formalizable (compila con `sorry`; los de asterisco se demostraron completos en esta versión):

| Día | Enunciado en Lean (resumen) | Lemas que sugiere |
|---|---|---|
| 16* | `a ^ 2 + b ^ 2 ≠ 4 * k + 3` en ℤ | cuadrado módulo 4; suma de dos cuadrados módulo 4 |
| 22* | `(A ⊆ B ↔ A ∩ B = A) ∧ (A ∩ B = A ↔ A ∪ B = B)` | una por cada implicación |
| 25* | `symmDiff A C ⊆ symmDiff A B ∪ symmDiff B C` | pertenencia a la diferencia simétrica; el caso por caso |
| 26 | `𝒫 (A ∩ B) = 𝒫 A ∩ 𝒫 B` | las dos inclusiones; `ext` |
| 46* | `∃! qr : ℕ × ℕ, a = b * qr.1 + qr.2 ∧ qr.2 < b` con `0 < b` | existencia; unicidad; el resto es menor |

## Verificar todo en cada cambio: compilación automática en GitHub

> **Imagínalo así.** Una panadería pesa cada tanda **antes** de venderla. La **integración continua** (*continuous integration*, CI) es ese encargado: con cada cambio, una máquina limpia compila todo desde cero y avisa si algo se rompió.

Un **repositorio** (*repository*) es la carpeta del proyecto con el historial de sus cambios; enviar cambios al servidor se llama *push*, y proponer que el equipo acepte uno, *pull request* (solicitud de cambios). **GitHub** aloja repositorios, y **GitHub Actions** ejecuta, en cada cambio, las instrucciones de un **flujo de trabajo** (*workflow*), un archivo de texto con sangrías (formato **YAML**).

Para Lean existe una acción oficial, [`leanprover/lean-action`](https://github.com/leanprover/lean-action): instala `elan` y la versión de Lean del archivo `lean-toolchain`, baja los archivos precompilados de Mathlib (`lake exe cache get`, el [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)) y compila con `lake build`. El archivo va en `.github/workflows/` dentro del repositorio (por ejemplo, `lean_action_ci.yml`). De hecho, el proyecto que crea `lake new … math` ya lo trae escrito. Esta es la versión del curso, con las dos opciones que cierran los huecos del tablero:

```
name: Compilar el proyecto

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v7
      - uses: leanprover/lean-action@v1
        with:
          build-args: "--wfail"
          axiom-audit: true
```

`on:` dice cuándo corre (cada *push* a `main`, cada solicitud de cambios y a mano); `runs-on` pide una máquina Linux limpia; `actions/checkout` descarga el repositorio y `lean-action` hace el trabajo de Lean. Las dos líneas de `with` son del curso:

- **`build-args: "--wfail"`** pasa `--wfail` a `lake build`, que hace **fallar la compilación si hay avisos**; como `sorry` es un aviso, un proyecto con huecos ya no sale en verde.
- **`axiom-audit: true`** audita los axiomas de todas las declaraciones y falla si alguna depende de uno fuera de `propext`, `Classical.choice` y `Quot.sound`, lo que atrapa `sorry`, `native_decide` y los `axiom` que agregó alguien, según el README de la acción.

*Diagrama: **Qué pasa cuando alguien envía un cambio.** GitHub arranca una máquina limpia, la acción instala la versión de Lean que dice `lean-toolchain`, baja Mathlib ya compilado, y compila con `lake build --wfail`. Verde: se puede aceptar. Rojo: el cambio no entra y el registro dice qué línea falló.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-6))

Si compila en esa máquina limpia, compila para cualquiera; y si una inteligencia artificial (*artificial intelligence*, IA) te propone «un arreglo» con un `sorry` o un `axiom`, GitHub lo rechaza. En el repositorio, la marca verde (✓) o roja (✗) aparece junto a cada cambio, y la pestaña «Actions» guarda el registro de cada ejecución.

### Práctica (en el navegador): Mira un flujo de GitHub Actions de un proyecto de Lean real

Abre en el navegador la carpeta [`.github/workflows`](https://github.com/teorth/pfr/tree/master/.github/workflows) del repositorio de la formalización de la conjetura polinomial de Freiman-Ruzsa (*Polynomial Freiman-Ruzsa*, PFR), un proyecto público de Lean con Mathlib. Abre el archivo `push.yml` y busca en él `lean-action`. Después abre la pestaña [«Actions»](https://github.com/teorth/pfr/actions) del repositorio y mira una ejecución reciente.

**Qué observar:** qué eventos disparan la compilación (`on:`), qué hace cada paso (el flujo de un proyecto grande tiene más que el nuestro, por ejemplo una revisión de estilo y la publicación de la página del proyecto) y si el último cambio salió en verde.

## Actualizar la versión de Mathlib sin romper el proyecto

> **Imagínalo así.** Mathlib es una ciudad que cambia: se renombran calles. Tu mapa es de una fecha fija (el curso fija la versión 4.37.1); actualizarlo es pedir el mapa nuevo y repasar tus rutas, y de lo que cambió, la ciudad te avisa.

Un proyecto fija dos cosas: la versión de Lean (en `lean-toolchain`, el archivo de la cadena de herramientas, *toolchain*) y la de Mathlib (en `lakefile.toml`, con `rev`). Las dos deben ir juntas: cada versión de Mathlib se compila con una sola versión de Lean. El `lakefile.toml` que usa este curso lo dice así:

```
[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.37.1"
```

y `lean-toolchain` tiene una línea: `leanprover/lean4:v4.37.1`. Para pasar a otra versión, la guía de la comunidad documenta dos pasos: poner en `lean-toolchain` la versión de Lean de la versión nueva de Mathlib, y correr `lake update`, que actualiza Lean y Mathlib (y, dice la guía, baja la caché nueva; correr después `lake exe cache get` no hace daño). Después se revisa que todo compile. En el curso, el procedimiento es siempre en una **rama nueva** (*branch*, una línea de trabajo paralela), para poder volver si algo sale mal, y al final se **fusiona** (*merge*) con la rama principal. Primero cambia `rev = "…"` en `lakefile.toml` a la etiqueta nueva (la misma `NUEVA_VERSION`). Luego:

```
# Windows
curl.exe -L https://raw.githubusercontent.com/leanprover-community/mathlib4/NUEVA_VERSION/lean-toolchain -o lean-toolchain
lake update
lake exe cache get
lake build

# macOS y Linux
curl -L https://raw.githubusercontent.com/leanprover-community/mathlib4/NUEVA_VERSION/lean-toolchain -o lean-toolchain
lake update
lake exe cache get
lake build
```

`NUEVA_VERSION` es la etiqueta de la versión (por ejemplo, la siguiente a `v4.37.1`). `lake update` cambia el archivo `lake-manifest.json`, que anota la versión exacta (el *commit*) de cada dependencia: ese archivo **se guarda en git**, porque es lo que hace que todos compilen lo mismo. (La guía añade que en un proyecto con `leanblueprint` o con `doc-gen` hoy hay que escribir `lake -R -Kenv=dev update`.)

*Diagrama: **Actualizar Mathlib.** En una rama nueva se cambia la versión, se corre `lake update`, se baja la caché y se compila. Si hay avisos de nombres obsoletos, el propio aviso dice el nombre nuevo; si hay errores, un nombre desapareció o una táctica cambió, y se busca el nuevo. Se arregla, se vuelve a compilar y, cuando GitHub da verde, se fusiona la rama.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-7))

**Qué se rompe, en orden de gravedad.**

1. **Nombres obsoletos con aviso** (*deprecated*). Mathlib no borra un nombre de golpe: lo marca como obsoleto, deja un alias con la fecha desde la que lo está y, pasado un tiempo, lo elimina. En el código de Mathlib, el atributo es `@[deprecated (since := "2026-07-09")]`. Un ejemplo real de esta misma versión, en el tema del capítulo: el teorema de que el conjunto de los primos es infinito cambió de nombre.

```
#check @Nat.infinite_setOf_prime
#check @Nat.infinite_setOfPred_prime
```

```
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead

Hint: Replace the deprecated name:
  Nat.infinite_setOfPred_prime
Nat.infinite_setOf_prime : {p | Nat.Prime p}.Infinite
Nat.infinite_setOfPred_prime : {p | Nat.Prime p}.Infinite
```

El aviso dice cómo arreglarlo: reemplazar el nombre. Otro ejemplo, que el curso ya vivió: `push_neg` es ahora `push Not` ([cap. 4](https://aaramirez.github.io/lean/04-cuantificadores.html)). Allí Lean no solo avisa, también da la macro para seguir usando el nombre viejo si prefieres no cambiarlo. Y la importación `Mathlib.Data.Real.Basic` también está obsoleta: el aviso da el módulo nuevo.

2. **Errores cuando ya se borró.** Pasados los meses, el alias desaparece: `unknown identifier` o `unknown constant`. Se busca el nombre nuevo con Loogle, con `exact?` o en la documentación ([cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html)).
3. **Una táctica que ya no cierra la meta.** Por eso se prefiere `simp only [...]` en lo que debe durar.
4. **Argumentos distintos.** Un teorema puede generalizarse o cambiar el orden de sus argumentos: el mensaje de error dice qué esperaba.

**Cortesía con tu futuro yo.** Actualiza seguido, en pasos chicos y sin mezclar cambios nuevos. Con `--wfail`, los avisos `deprecated` salen en rojo apenas aparecen.

### Práctica (en la terminal): Fijar y cambiar la versión de un proyecto con Mathlib

**Hazlo en una copia del proyecto**, porque vas a editar `lakefile.toml`. Es para quien ya creó el proyecto del [cap. 9](https://aaramirez.github.io/lean/09-buscar-en-mathlib.html): copia la carpeta y entra en la copia. Mira las dos líneas que fijan las versiones:

```
# Windows
type lean-toolchain
findstr /C:"rev" lakefile.toml

# macOS y Linux
cat lean-toolchain
grep rev lakefile.toml
```

Compila para comprobar que todo funciona antes de tocar nada:

```
lake build
```

Después consulta en https://github.com/leanprover-community/mathlib4/tags la lista de versiones, elige **la siguiente a la tuya**, cambia `rev` en `lakefile.toml` y sigue el procedimiento de arriba (el archivo `lean-toolchain`, `lake update`, `lake exe cache get`, `lake build`).

**Qué observar:** qué archivos cambiaron (en git, con `git diff --stat`), si aparecen avisos `deprecated` y, si los hay, el nombre nuevo que sugiere cada uno. Si algo se rompe, vuelve a la copia buena: por eso se trabaja en una rama o en una copia.

## Contribuir a Mathlib: qué se espera de un aporte

> **Imagínalo así.** Donar un libro a una biblioteca pública no es lo mismo que prestarlo: el bibliotecario revisa que sea del tema, que no repita otro y que alguien se encargue de él. Mathlib tiene reglas porque mucha gente la usa y pocas personas la mantienen.

La guía oficial es [Contributing to mathlib](https://mathlib.org/contribute/index.html), con [cómo contribuir](https://mathlib.org/contribute/how-to-contribute.html), la [guía de estilo](https://mathlib.org/contribute/style.html), las [convenciones de nombres](https://mathlib.org/contribute/naming.html) y las [de las solicitudes de cambios](https://mathlib.org/contribute/commit.html). Lo que sigue es un resumen: lee la guía antes de abrir una.

**Qué se acepta.** Las correcciones pequeñas (por ejemplo, de documentación) y los lemas sueltos en teorías que ya existen casi siempre son bienvenidos, y también las extensiones largas de teorías existentes. Una **teoría completamente nueva** es otra cosa: la guía pide preguntar si se enseña normalmente en un departamento de matemáticas y si interesa a quienes mantienen Mathlib, y en la duda, abrir una conversación en el canal `#mathlib` de [Zulip](https://leanprover.zulipchat.com/). Y ofrece otro camino: un **proyecto propio que dependa de Mathlib** (el de este capítulo), indexado en [Reservoir](https://reservoir.lean-lang.org/), el índice de paquetes de Lean.

**Cómo se trabaja.** La rama `master` de Mathlib siempre compila y no tiene `sorry`. Todo cambio entra por una solicitud de cambios que pasa la integración continua y la aprueba una persona mantenedora. El procedimiento: se hace un *fork* (copia propia) del repositorio, se baja la caché de Mathlib (`lake exe cache get`), se crea una rama, se escribe el código, se envía (`git push`) y se abre la solicitud contra la rama principal de Mathlib, no contra la copia propia. Se recomiendan piezas **pequeñas y autocontenidas**.

*Diagrama: **El camino de un aporte a Mathlib.** Primero, ¿es matemática que se querrá mantener? Si no, un proyecto propio con Mathlib de apoyo. Si sí: preguntar en Zulip, hacer un *fork* y una rama, escribir con el estilo de la biblioteca, abrir una solicitud de cambios pequeña, pasar la compilación automática y la revisión (volviendo a corregir lo que pidan) y, al final, se fusiona.* ([ver el diagrama](https://aaramirez.github.io/lean/13-proyecto-propio.html#13-diagrama-8))

**Qué se revisa.** Un código que compila no basta:

- **Estilo.** Líneas de hasta 100 caracteres; demostraciones cortas (máximo duro de 200 líneas sin comentarios, ideal considerablemente menos; más de unas 30 suscita preguntas); un encabezado con el copyright y la descripción del archivo.
- **Nombres.** Las demostraciones y teoremas se nombran en `snake_case` (`lema_cota`); los tipos y las clases, en `UpperCamelCase` (`Semaforo`); se usa ortografía estadounidense en los nombres (`factorization`, no `factorisation`).
- **Documentación y generalidad.** Cada definición y teorema importante lleva docstring, y se prefiere el enunciado más general que sirva.
- **Solicitud de cambios.** El título sigue el formato `<tipo>(<alcance>): <asunto>`, con el tipo en inglés (por ejemplo `feat` o `fix`), el asunto en imperativo, sin mayúscula inicial ni punto final.

**Sobre la IA.** La guía actual de Mathlib tiene una sección propia, y es estricta. Pide entender y poder justificar todo lo que se envía, **declarar en la descripción** qué herramienta se usó y cómo, y que las descripciones y los mensajes en Zulip los escriba una persona; el código de una IA sin supervisión de alguien experto en Lean suele quedar muy por debajo del nivel exigido y se cierra sin comentarios. Para aprender, usa la IA; para aportar, lee primero esa sección.

> **En la práctica.** **Dónde vive cada idea.** [`leanblueprint`](https://github.com/PatrickMassot/leanblueprint) lo usan, entre otros, el proyecto PFR y Equational Theories; `lean-action` es la norma en GitHub; y las listas de [100](https://leanprover-community.github.io/100.html) y [más de 1000](https://leanprover-community.github.io/1000.html) teoremas dicen qué ya está formalizado antes de elegir.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Escribe en Lean el enunciado del día 19, «para todo entero hay otro mayor», una vez bien y una vez como una verdad vacía o trivial. Demuestra los dos.

**Pista.** El bueno es `∀ n : ℤ, ∃ m, n < m`. Uno trivial: `∀ n : ℤ, ∃ m, n ≤ m` (con `m = n`).

**Solución**

```
theorem bueno (n : ℤ) : ∃ m, n < m := ⟨n + 1, by omega⟩

theorem trivial_en_vez_de_bueno (n : ℤ) : ∃ m, n ≤ m := ⟨n, le_refl n⟩
```

El segundo dice mucho menos: se cumple con `m = n`. Es la trampa del día 50.

**Ejercicio 13.2** ★☆☆. Con `#eval`, comprueba que para $n=0,\dots,8$ el menor factor primo de $n!+1$ cumple $n\le p$, y encuentra el $n$ más chico para el que $n!+1$ **no** es primo.

**Pista.** Compara `(n ! + 1).minFac` con `n ! + 1` en cada caso: son iguales exactamente cuando $n!+1$ es primo.

**Solución**

```
open Nat

#eval (List.range 9).map (fun n ↦ decide (n ≤ (n ! + 1).minFac))
#eval (List.range 9).map (fun n ↦ (n ! + 1).minFac)
#eval (List.range 9).map (fun n ↦ decide (n ! + 1 = (n ! + 1).minFac))
```

```
[true, true, true, true, true, true, true, true, true]
[2, 2, 3, 7, 5, 11, 7, 71, 61]
[true, true, true, true, false, false, false, false, false]
```

La primera lista confirma $n\le p$ en los nueve casos. En la tercera, `true` significa que $n!+1$ es igual a su menor factor primo, es decir, que es primo. El primer `false` está en $n=4$: $4!+1=25=5\cdot5$. Y $8!+1=40321=61\cdot661$ tiene factor primo mínimo 61.

**Ejercicio 13.3** ★★☆. Dibuja el grafo de dependencias del día 16 (cuadrados módulo 4) con sus dos lemas y el teorema principal, e indica cuáles se pueden hacer en paralelo. Escribe el plano en Lean con `sorry` y compruébalo.

**Pista**

`lema_suma_mod4` usa `lema_cuadrado_mod4`. El teorema principal usa solo `lema_suma_mod4`.

**Solución.** No se puede hacer nada en paralelo: es una cadena `lema_cuadrado_mod4` → `lema_suma_mod4` → principal.

```
theorem lema_cuadrado_mod4 (n : ℤ) : n ^ 2 % 4 = 0 ∨ n ^ 2 % 4 = 1 := by
  sorry

theorem lema_suma_mod4 (a b : ℤ) :
    (a ^ 2 + b ^ 2) % 4 = 0 ∨ (a ^ 2 + b ^ 2) % 4 = 1 ∨ (a ^ 2 + b ^ 2) % 4 = 2 := by
  sorry

theorem dia016_no_cuatro_k_mas_3 (a b k : ℤ) : a ^ 2 + b ^ 2 ≠ 4 * k + 3 := by
  have := lema_suma_mod4 a b
  omega
```

**Ejercicio 13.4** ★★☆. Llena los huecos del ejercicio anterior (día 16).

**Pista.** Para `lema_cuadrado_mod4`: `n % 4` vale 0, 1, 2 o 3 (`omega` lo prueba); en cada caso, `simp [pow_two, Int.mul_emod, h]`. Para `lema_suma_mod4`: `rcases` sobre el lema anterior, dos veces, y `omega`.

**Solución**

```
theorem lema_cuadrado_mod4 (n : ℤ) : n ^ 2 % 4 = 0 ∨ n ^ 2 % 4 = 1 := by
  have h : n % 4 = 0 ∨ n % 4 = 1 ∨ n % 4 = 2 ∨ n % 4 = 3 := by omega
  rcases h with h | h | h | h <;> simp [pow_two, Int.mul_emod, h]

theorem lema_suma_mod4 (a b : ℤ) :
    (a ^ 2 + b ^ 2) % 4 = 0 ∨ (a ^ 2 + b ^ 2) % 4 = 1 ∨ (a ^ 2 + b ^ 2) % 4 = 2 := by
  rcases lema_cuadrado_mod4 a with ha | ha <;> rcases lema_cuadrado_mod4 b with hb | hb <;> omega

theorem dia016_no_cuatro_k_mas_3 (a b k : ℤ) : a ^ 2 + b ^ 2 ≠ 4 * k + 3 := by
  have := lema_suma_mod4 a b
  omega

#print axioms dia016_no_cuatro_k_mas_3
```

**Ejercicio 13.5** ★★★. El día 46 (la división euclidiana) dice: dados $a$ y $b>0$ hay únicos $q$ y $r$ con $a=bq+r$ y $0\le r<b$. Escribe el enunciado en Lean con `∃!`, haz un plano con tres lemas (la existencia, la unicidad y el resto menor que $b$) y llénalo.

**Pista.** Mathlib ya tiene la existencia (`Nat.div_add_mod`) y la unicidad (`Nat.div_mod_unique`). Tu trabajo es usarlas dentro de un `refine ⟨(a / b, a % b), …, ?_⟩`.

**Solución**

```
theorem dia046_euclidiana (a b : ℕ) (hb : 0 < b) :
    ∃! qr : ℕ × ℕ, a = b * qr.1 + qr.2 ∧ qr.2 < b := by
  refine ⟨(a / b, a % b), ⟨(Nat.div_add_mod a b).symm, Nat.mod_lt a hb⟩, ?_⟩
  rintro ⟨q, r⟩ ⟨h1, h2⟩
  simp only at h1 h2
  have h := (Nat.div_mod_unique (a := a) (d := q) (c := r) hb).mpr ⟨by linarith, h2⟩
  ext
  · exact h.1.symm
  · exact h.2.symm
```

## Con la IA

### Prompt para la IA: Revisa mi plano antes de llenarlo

```
Te pego un plano de una formalización en Lean: los enunciados de los lemas con `sorry` y el teorema principal armado con ellos. No lo llenes. Dime: (1) si el teorema principal realmente se sigue de los enunciados de los lemas, (2) qué lema podría ser falso o demasiado fuerte, probando casos límite, (3) qué lemas son independientes y se pueden demostrar en paralelo, y (4) si algún lema ya está en Mathlib con otro nombre. Marca todo lo que adivines como adivinanza.
```

## La idea clave

Una formalización se planifica como un programa: primero la forma, después los huecos. Se elige un día del tamaño justo, se prueba el enunciado con ejemplos (que Lean acepte un enunciado no dice que sea el tuyo), se escribe el plano con lemas con `sorry`, se dibuja su grafo de dependencias para repartir el trabajo y se llena un hueco por vez. Al final, `#print axioms` sin `sorryAx` y un flujo de GitHub que compila todo en cada cambio son los que dicen que está verificado. **Una formalización se planifica como un programa: primero la forma, después los huecos.**

## Pruébate

### Pruébate

- **¿Qué tres preguntas separan un buen primer proyecto de uno que se atasca?**
  Respuesta: El tamaño (3 a 6 pasos con vida propia), las dependencias (si hay que definir objetos que Mathlib no tiene) y qué hay en Mathlib (si ya está, se formaliza igual y se compara).
- **¿Por qué se prueba el enunciado con ejemplos antes de demostrarlo?**
  Respuesta: Porque Lean solo comprueba que la demostración demuestra el enunciado escrito, no que el enunciado diga lo que querías: un enunciado falso o trivial compila igual.
- **¿Qué es un plano y por qué el teorema principal se demuestra desde el principio?**
  Respuesta: Es el teorema con sus lemas enunciados con `sorry`; si el principal compila a partir de ellos, el plano es coherente: si cada lema sale, el teorema queda demostrado.
- **¿Qué se lee en un grafo de dependencias?**
  Respuesta: Qué lema usa a cuál; los lemas sin flecha entre sí se pueden hacer en paralelo, y la cadena más larga (el camino crítico) fija el tiempo mínimo.
- **¿Cuándo está verificado de verdad un teorema?**
  Respuesta: Cuando `#print axioms` muestra solo `propext`, `Classical.choice` y `Quot.sound`, sin `sorryAx` ni axiomas agregados.
- **¿Qué espera Mathlib de un aporte, además de que compile?**
  Respuesta: Matemática que se querrá mantener, estilo, nombres y documentación de la guía, el enunciado más general, una solicitud de cambios pequeña descrita por una persona, y declarar el uso de IA.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Reservoir y qué pide para listar un paquete de Lean?
   Pista: busca «Reservoir Lean packages» y la opción `check-reservoir-eligibility` de `lean-action`.
2. ¿Qué diferencia hay entre un verificador independiente del núcleo (como `leanchecker`) y el núcleo de Lean?
   Pista: busca «lean4checker» y «independent kernel checker» en la documentación de Lean.
3. En un proyecto con cientos de personas, ¿cómo se evita que dos demuestren el mismo lema y cómo se revisan sus aportes antes de aceptarlos?
   Pista: busca la sección de contribuciones del repositorio de «Equational Theories project» o de PFR.

## Para saber más

### Para saber más

- [lean-action](https://github.com/leanprover/lean-action) · la acción oficial de GitHub para compilar proyectos de Lean, con todas sus opciones
- [Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html) · la lista de la comunidad para decir que un teorema está de verdad verificado
- [Contributing to mathlib](https://mathlib.org/contribute/index.html) · la guía oficial: qué se acepta, estilo y uso de IA
- [How to contribute to mathlib](https://mathlib.org/contribute/how-to-contribute.html) · el procedimiento de ramas, solicitudes de cambios y revisión
- [Lean projects (comunidad)](https://leanprover-community.github.io/install/project.html) · crear y actualizar un proyecto con Mathlib
- [leanblueprint](https://github.com/PatrickMassot/leanblueprint) · la herramienta de los planos de proyectos grandes
- [Formalizing the proof of PFR in Lean4 using Blueprint: a short tour](https://terrytao.wordpress.com/2023/11/18/formalizing-the-proof-of-pfr-in-lean4-using-blueprint-a-short-tour/) · Terence Tao cuenta cómo se trabaja con un plano
- [Equational Theories Project](https://teorth.github.io/equational_theories/) · un proyecto colaborativo grande con plano y compilación automática
