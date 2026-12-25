# Lean: demostraciones que se compilan

> Aprender a escribir demostraciones que una computadora verifica: proposiciones como tipos, tácticas, cuantificadores, reescritura, inducción, conjuntos y funciones, la biblioteca Mathlib, límites, medida y probabilidad, categorías y un proyecto propio.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/lean/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lean/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El lenguaje

Qué revisa Lean, cómo se escribe una proposición y las dos formas de demostrarla: con un término o con tácticas.

### 01. Primer contacto: el editor, el panel y la primera demostración

Qué es un asistente de demostración, cómo se abre Lean sin instalar nada y cómo se lee lo que responde.

- Qué revisa Lean y qué no: el núcleo, el enunciado y los axiomas (la historia está en Lógica simbólica)
- Todo tiene un tipo: números, funciones, proposiciones y demostraciones
- El editor y el panel de metas: hipótesis arriba, lo que falta demostrar después de ⊢
- Preguntarle a Lean: #check, #eval y #print
- Leer un mensaje de error: qué esperaba y qué recibió
- Instalarlo: elan, el editor VS Code y la versión de cada proyecto

**Laboratorios**

- Anatomía de un teorema: toca cada parte de una línea de Lean (nombre, hipótesis, enunciado, demostración) y mira su lectura en español
- ¿Qué tipo tiene? Apuesta el tipo de cada expresión antes de ver la respuesta de #check
- El traductor: elige un enunciado en español y arma su versión en Lean con fichas
- Detective de errores: lee el mensaje, señala la palabra que lo causa y comprueba

**Prácticas**

- En el editor en línea de Lean, escribe el contrarrecíproco, cambia una hipótesis y vuelve a compilar. Qué observar: el mensaje dice qué tipo esperaba y cuál recibió.
- Instala Lean y crea un archivo con tu primer teorema. Qué observar: la versión que muestra lean --version y el archivo que la fija en un proyecto.

**La idea clave:** Lean no opina sobre si algo es interesante: solo comprueba que cada paso está justificado.

### 02. Proposiciones como tipos: demostrar es construir

Una demostración de P → Q es una función; una de P ∧ Q es un par. Los conectivos, escritos como programas.

- Una implicación es una función que convierte demostraciones
- La conjunción es un par y la disyunción es una elección con etiqueta
- Lo falso, la negación como función hacia lo falso y el absurdo
- La doble implicación: dos funciones
- El contrarrecíproco, el silogismo y los casos, demostrados con un término
- Lo que no se puede construir: el tercero excluido y la lógica clásica

**Laboratorios**

- La máquina de funciones: conecta demostraciones como piezas y construye P → R a partir de P → Q y Q → R
- Pares y etiquetas: arma una demostración de P ∧ Q → Q ∧ P moviendo las componentes
- Rellena el hueco: cada hueco muestra el tipo que falta; elige la pieza que encaja
- ¿Constructiva o clásica? Predice qué leyes de De Morgan necesitan el tercero excluido y comprueba

**Prácticas**

- Demuestra con términos los días 1 a 7 del tomo 1 que no usan cuantificadores. Qué observar: #print axioms dice cuáles usan la lógica clásica.

**La idea clave:** Una proposición es un tipo y una demostración es un programa de ese tipo.

### 03. Tácticas: demostrar hablando con la meta

Las órdenes que transforman lo que falta demostrar: introducir, aplicar, separar, elegir y razonar por casos.

- Del término a la táctica: by y el estado de la demostración
- Introducir y cerrar: intro, exact y assumption
- Ir hacia atrás con apply y hacia adelante con have
- Separar y elegir: constructor, left, right y obtain
- Casos y absurdo: rcases, by_cases, by_contra y contradiction
- Estructurar: puntos, sangrías y nombres que se entienden

**Laboratorios**

- El panel de metas: aplica tácticas con botones y mira cambiar las hipótesis y la meta en cada paso
- Papel y Lean en paralelo: avanza línea por línea en las dos demostraciones a la vez
- Ordena las líneas: una demostración desarmada que solo compila en el orden correcto
- ¿Atrás o adelante? Resuelve el mismo teorema con apply y con have y compara los árboles

**Prácticas**

- Reescribe con tácticas tres demostraciones del capítulo anterior y pon el cursor al final de cada línea. Qué observar: qué hipótesis aparece y qué meta queda después de cada táctica.

**La idea clave:** Una táctica cambia la meta por otras más fáciles; la demostración termina cuando no quedan metas.

## Parte 2 · Las herramientas de todos los días

Cuantificadores, cálculos, inducción, conjuntos y funciones: lo que hace falta para las primeras 125 demostraciones.

### 04. Para todo y existe

Tomar un elemento arbitrario, dar un testigo y negar cuantificadores sin equivocarse.

- Para todo es una función: intro y especializar
- Existe es un testigo con su demostración
- Abrir un existe con obtain
- Negar cuantificadores: push_neg y lo que hace por dentro
- El orden importa: ∃∀ y ∀∃
- Existe un único: ∃!

**Laboratorios**

- El juego de los dos turnos: uno elige con ∀ y el otro responde con ∃; gana quien tiene estrategia
- Busca el testigo: propón un valor y mira si la condición se cumple
- Empuja la negación: predice cada paso de ¬∀∃ antes de verlo
- Cambiar el orden: una tabla de relaciones donde ∀∃ es verdadero y ∃∀ no

**Prácticas**

- Demuestra en Lean «Negar cuantificadores» y «El orden de los cuantificadores», del tomo 1. Qué observar: el recíproco falso se refuta dando un ejemplo concreto.

**La idea clave:** Para usar un «para todo» eliges tú; para usar un «existe» eligió otro.

### 05. Igualdad, reescritura y cálculo

Reemplazar iguales por iguales, encadenar pasos y dejar que Lean haga la aritmética.

- Iguales por definición: rfl
- Reescribir con rw, en los dos sentidos y en una hipótesis
- Cadenas de igualdades y desigualdades con calc
- Simplificar con simp sin perder el control: simp? y simp only
- La aritmética automática: norm_num, ring, omega y linarith, y qué resuelve cada una
- Pares, impares y divisores: los días 9 a 20 del tomo 1

**Laboratorios**

- Reescritura en vivo: elige una igualdad y mira qué parte de la expresión cambia
- La cadena rota: encuentra el eslabón de un calc que no se justifica
- ¿Qué táctica lo cierra? Clasifica metas entre ring, omega, linarith y norm_num
- Izquierda o derecha: resuelve una meta con el menor número de reescrituras

**Prácticas**

- Demuestra que el producto de dos impares es impar y que si n² es par, n es par. Qué observar: qué parte es una idea tuya y qué parte resuelve la aritmética automática.

**La idea clave:** La idea la pones tú; la cuenta se la dejas a una táctica que deja una demostración verificable.

### 06. Inducción y tipos inductivos

Los naturales, las listas y los árboles se definen igual, y por eso se demuestra sobre ellos igual.

- Los naturales como tipo inductivo: cero y sucesor
- Funciones por recursión y por qué terminan
- La táctica induction y la hipótesis de inducción
- Inducción fuerte y buen orden
- Listas y árboles: un caso por constructor
- Reglas como tipos inductivos: la inducción sobre derivaciones

**Laboratorios**

- Fichas de dominó: quita el caso base o el paso y mira hasta dónde llega la demostración
- La suma de 1 a n en papel, en dibujo y en Lean, sincronizada
- Un caso por constructor: define un tipo y mira el principio de inducción que resulta
- ¿Termina? Decide si una función recursiva baja en cada llamada

**Prácticas**

- Demuestra la suma de 1 a n, la suma geométrica y la desigualdad de Bernoulli. Qué observar: el paso inductivo usa la hipótesis de inducción exactamente una vez.

**La idea clave:** La forma de construir un objeto dicta la forma de demostrar sobre él.

### 07. Conjuntos, funciones y relaciones

Un conjunto es una propiedad; una igualdad de conjuntos se demuestra tomando un elemento.

- Un conjunto en Lean: una función a proposiciones
- Igualdades de conjuntos: ext y doble inclusión
- Familias, uniones e intersecciones
- Imagen e imagen inversa
- Inyectiva, sobreyectiva, biyectiva e inversa
- Relaciones de equivalencia y cocientes
- El teorema de Cantor en pocas líneas

**Laboratorios**

- Tomar un elemento: sigue un punto por las regiones de un diagrama de Venn mientras avanza la demostración
- Imagen e imagen inversa: arma una función con flechas y mira cuál respeta la intersección
- La diagonal de Cantor: propón una función de A en sus partes y mira el subconjunto que se escapa
- Bien definida o no: elige una función en las clases y busca dos representantes que la contradigan

**Prácticas**

- Demuestra De Morgan para familias, «la imagen inversa lo respeta todo» y Cantor. Qué observar: ext convierte cada igualdad de conjuntos en una equivalencia lógica.

**La idea clave:** Dos conjuntos son iguales si tienen los mismos elementos, y la demostración empieza siempre igual: sea x.

## Parte 3 · Mathlib

No empezar de cero: encontrar lo que ya está demostrado, entender cómo está organizado y usarlo en análisis y probabilidad.

### 08. Estructuras y clases: cómo se define un grupo

Reunir datos y propiedades en un solo objeto, y por qué un mismo teorema sirve para los enteros y las matrices.

- Estructuras: datos con sus propiedades
- Clases de tipos: cómo sabe Lean qué suma usar
- La jerarquía: del monoide al cuerpo ordenado
- Instancias: enseñarle a Lean un ejemplo nuevo
- Subtipos, coerciones y las flechas ↑
- Homomorfismos como estructuras

**Laboratorios**

- La escalera algebraica: elige propiedades y mira qué estructura resulta y qué ejemplos la cumplen
- Llena la ficha: completa los campos de un monoide y mira cuál propiedad falla
- Sigue la instancia: mira la búsqueda que hace Lean para encontrar una suma
- ¿De dónde vino esa flecha? Identifica las coerciones en una expresión

**Prácticas**

- Define un monoide de tres elementos y demuestra que su neutro es único. Qué observar: el teorema general de Mathlib se aplica sin cambios a tu ejemplo.

**La idea clave:** Se demuestra una vez para la estructura y sirve para todos sus ejemplos.

### 09. Buscar en Mathlib y trabajar con una IA

Cómo se llaman los teoremas, cómo encontrarlos y cómo revisar lo que propone un asistente.

- Crear un proyecto con Mathlib: lake, la versión fija y los archivos precompilados
- Cómo se nombran los teoremas: leer y adivinar un nombre
- Buscar desde el editor: exact?, apply? y rw?
- Buscar fuera: la documentación, Loogle y los buscadores por significado
- Leer un enunciado general de Mathlib sin asustarse
- Pedir ayuda a una IA y verificarla: enunciado correcto, sin sorry y sin axiomas nuevos

**Laboratorios**

- Adivina el nombre: arma el nombre de un teorema a partir de su enunciado
- Del enunciado general al caso: reemplaza cada variable hasta llegar a los números reales
- Auditoría: encuentra cuál de cuatro demostraciones que compilan demuestra otra cosa
- El filtro de búsqueda: agrega condiciones a un patrón y mira cómo se reduce la lista

**Prácticas**

- Busca en la documentación cinco teoremas del tomo 1. Qué observar: en qué hipótesis el enunciado de Mathlib es más general que el nuestro.
- Pide a una IA una demostración en Lean, compílala y revisa #print axioms. Qué observar: si el enunciado dice lo que querías.

**La idea clave:** Que compile garantiza la demostración; que el enunciado sea el correcto lo revisas tú.

### 10. Límites y análisis: de ε y N a los filtros

La definición de siempre escrita en Lean, y la idea con que Mathlib trata todos los límites a la vez.

- Los reales en Lean y su supremo
- La definición con ε y N, y las primeras demostraciones
- Desigualdades: gcongr, positivity y linarith
- Filtros: qué quiere decir «a partir de cierto momento»
- Tendsto: un solo límite para sucesiones, puntos e infinito
- Pasar de la versión con ε a la de Mathlib y volver
- Continuidad y derivada en Mathlib

**Laboratorios**

- El juego de ε y N: el rival elige ε y tú respondes con N
- Un filtro por dentro: elige qué conjuntos son «casi todo» y mira qué límite resulta
- La cadena de desigualdades: justifica cada paso de una cota
- Un límite, tres dibujos: sucesión, punto e infinito con la misma definición

**Prácticas**

- Demuestra con ε que el límite es único y el teorema del emparedado; después búscalos en Mathlib. Qué observar: cuánto más corta es la versión con filtros.

**La idea clave:** Un filtro dice qué cuenta como «casi todo», y con eso todos los límites son el mismo.

### 11. Medida y probabilidad en Mathlib

Cómo se escriben un espacio de probabilidad, una esperanza y un núcleo, y qué teoremas del tomo 1 ya están.

- Espacios medibles y medidas como estructuras y clases
- Funciones medibles y la táctica measurability
- «Casi en todas partes» es un filtro
- Dos integrales: con valores en [0, ∞] y la general
- Variables aleatorias, leyes e independencia
- Núcleos, esperanza condicional y martingalas
- Qué hay en Mathlib del tomo 1 y qué está en otros proyectos

**Laboratorios**

- Traduce el enunciado: une cada notación de probabilidad con su forma en Mathlib
- ¿Qué hipótesis falta? Quita una condición de convergencia dominada y mira el contraejemplo
- De simples a medibles: mira la escalera que usa la inducción sobre funciones medibles
- El mapa del tomo 1: elige un día y mira si su teorema está en Mathlib, en otro proyecto o por hacer

**Prácticas**

- Demuestra en Lean la desigualdad de Markov y compárala con la de Mathlib. Qué observar: dónde se usa que la función es medible.

**La idea clave:** La probabilidad en Lean es la del tomo 1: un espacio de medida de masa 1, escrito sin omitir ninguna hipótesis.

## Parte 4 · Proyectos

Usar Lean para algo propio: las categorías del tomo 2 y un teorema de principio a fin.

### 12. Categorías y mónadas en Lean

Las mónadas de dos maneras: como parte del lenguaje con que se programa y como objeto matemático en Mathlib.

- Categorías, funtores y transformaciones naturales en Mathlib
- Demostrar que un diagrama conmuta: reescrituras y la táctica aesop_cat
- Lean también es un lenguaje de programación: la notación do
- La mónada del azar finito, programada y demostrada
- La mónada de Giry en Mathlib
- Un lenguaje pequeño: sintaxis, tipos e inducción sobre las reglas
- Qué partes del tomo 2 no están formalizadas

**Laboratorios**

- Persigue el diagrama: elige qué camino reemplazar y mira la reescritura correspondiente
- Desarma un do: mira cada línea convertida en una operación de encadenar
- Las tres leyes: comprueba una mónada propuesta y encuentra la ley que falla
- Un árbol de tipos: construye la derivación de un término eligiendo reglas

**Prácticas**

- Define la mónada de las distribuciones finitas para un dado y una moneda, y demuestra una de sus leyes. Qué observar: la demostración es intercambiar dos sumas.

**La idea clave:** En Lean la mónada con que programas y la mónada que demuestras son la misma idea, escrita dos veces.

### 13. Un proyecto propio: formalizar un día de 365

Elegir un teorema, escribir el plano, llenar los huecos y dejarlo verificado y publicado.

- Elegir bien: tamaño, dependencias y qué hay en Mathlib
- El enunciado primero: probarlo con ejemplos antes de demostrarlo
- El plano: lemas con sorry y su grafo de dependencias
- Llenar los huecos y mantener la demostración legible
- Verificar todo en cada cambio: compilación automática en GitHub
- Actualizar la versión de Mathlib sin romper el proyecto
- Contribuir a Mathlib: qué se espera de un aporte

**Laboratorios**

- El plano: parte un teorema en lemas y mira cuáles se pueden hacer en paralelo
- ¿El enunciado es el correcto? Encuentra el caso límite que lo vuelve trivial o falso
- Del papel al plano: marca en una demostración las frases que esconden un lema
- Tablero del proyecto: cierra huecos y mira qué teoremas quedan verificados de verdad

**Prácticas**

- Formaliza un día de nivel 2 o 3 del tomo 1 con al menos tres lemas propios. Qué observar: al terminar, #print axioms no muestra sorryAx.

**La idea clave:** Una formalización se planifica como un programa: primero la forma, después los huecos.
