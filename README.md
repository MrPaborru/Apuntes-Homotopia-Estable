# Apuntes de Homotopía Estable

Apuntes personales en español para el curso **Temas Selectos de Topología II: Homotopía Estable**, impartido por el Dr. José María Cantarero López en el Centro de Investigación en Matemáticas (CIMAT). El material organiza y complementa las clases con definiciones, demostraciones, ejemplos, diagramas y referencias bibliográficas. No es una publicación oficial del CIMAT.

## PDF

La versión compilada más reciente está disponible en [`build/main.pdf`](build/main.pdf) y se conserva en el repositorio junto con los archivos fuente.

## Contenido y estado actual

El documento reúne las **clases 1–31**. La última clase del curso fue la **clase 31, del 30 de noviembre de 2026**. El PDF tiene **465 páginas**. La clase 31 ocupa las páginas 447–463 del visor, incluida su portadilla. La bibliografía se encuentra en las páginas 464–465.

La [clase 31](Apuntes/C31.tex) desarrolla estos temas.

- Convolución de Day y producto smash de espectros simétricos y ortogonales mediante una extensión de Kan izquierda.
- Espectros anillo, módulos, cambio de escalares, Hom interno y producto relativo.
- Operad de Barratt–Eccles, coherencia de las multiplicaciones y rectificación de álgebras E∞.
- Haz de orientación, unidades de un espectro anillo, espectros de Thom y orientaciones de haces vectoriales reales.

El ejercicio 67 construye la acción tras extender escalares sin exigir conmutatividad. El ejercicio 68 comprueba que la unidad de un espectro anillo es un morfismo de espectros anillo. Ambos incluyen su solución.

La [clase 30](Apuntes/C30.tex) desarrolla estos temas.

- Corrección del argumento del telescopio y comparación de las estructuras de modelos estables.
- Criterio de equivalencia estable para espectros ortogonales y grupos de homotopía verdaderos para espectros simétricos.
- Producto smash por generadores y relaciones, cálculo del producto de la esfera consigo misma y compatibilidad con la estructura de modelos.
- Bimorfismos, propiedad universal, espectro de funciones y adjunción.
- Producto smash externo de diagramas basados y primer paso de la convolución de Day.

Los ejercicios 65 y 66 incluyen sus soluciones. La clase 31 completa el paso de dos índices a uno mediante una extensión de Kan izquierda.

La [clase 29](Apuntes/C29.tex) desarrolla estos temas.

- El ejemplo del espectro simétrico libre y la obstrucción a invertir solo los π*-isomorfismos.
- Detección de equivalencias estables mediante Ω-espectros.
- Comparación de la suspensión con el desplazamiento y solución del ejercicio 64.
- Cálculo de los niveles del telescopio y demostración por retractos de que todo π*-isomorfismo es una equivalencia estable.
- Alcance de la comparación en los casos ortogonal y simétrico.

La [clase 28](Apuntes/C28.tex) desarrolla estos temas.

- El haz de complementos ortogonales sobre la variedad de Stiefel y la composición en los espacios de Thom.
- Espectros ortogonales, diagramas libres y acciones sobre los espectros de suspensión.
- Pegado de celdas estables, acciones en los niveles superiores y grupos de homotopía del espectro subyacente.
- Extensión de Kan izquierda y prolongación de un espectro secuencial a uno simétrico.

Los ejercicios 60–63 incluyen sus soluciones. La clase 29 explica por qué los isomorfismos en los grupos de homotopía subyacentes no bastan para los espectros simétricos.

La [clase 27](Apuntes/C27.tex) desarrolla estos temas.

- Espacios de morfismos de la categoría esfera simétrica como cuñas indizadas por encajes.
- Composición por transporte de coordenadas, acciones de los grupos simétricos y equivariancia de las funciones estructurales.
- Definición de espectro simétrico y demostración del isomorfismo entre espectros simétricos y diagramas basados.
- Formulación por conjuntos finitos y paso a los espectros ortogonales.

La demostración corrige el cálculo de equivariancia que quedó pendiente en clase, precisando sobre qué bloque actúa la permutación.

Las clases 26 y 27 se revisaron el 13 de noviembre de 2026. La revisión corrigió la notación de un rótulo en la clase 26, restituyó dos motivaciones de clase y recompuso los diagramas de la clase 27 con nodos de una sola línea, de modo que las flechas guarden proporción con los objetos que conectan. El PDF de este repositorio incorpora esa revisión.

La clase 21 mantiene una versión elaborada únicamente a partir de las pizarras, pendiente de ampliación cuando se disponga de su transcripción. Las pizarras y transcripciones originales se conservan por separado del repositorio de apuntes. Para la clase 28 se cotejaron las dos versiones disponibles de la primera hora y se completó la transcripción con el resto de la grabación procesada. Para las clases 29, 30 y 31 se reunieron las tres partes de cada transcripción y se indicó el intervalo de cada una en el audio procesado. El reloj de la clase 30 excluye el descanso entre las dos grabaciones.

## Criterios editoriales

La exposición utiliza redacción matemática directa y conserva la notación y la estrategia de los argumentos de clase. Cada diagrama de la pizarra se presenta completo en una figura, con la disposición ajustada cuando hace falta. Si el diagrama tiene varias regiones, se pueden numerar y justificar debajo. Las flechas que solo representan evaluaciones pueden escribirse aparte. Se resuelven los ejercicios propuestos. Las correcciones, los complementos editoriales y las cuestiones abiertas se distinguen del contenido demostrado en clase.

Cada introducción incorpora una orientación bibliográfica breve con localizadores comprobados en las fuentes consultadas. Se distingue entre referencias a enunciados, ejercicios y demostraciones disponibles.

## Compilación

Se requiere una instalación de TeX Live con `latexmk`, pdfLaTeX, Biber y los paquetes LaTeX utilizados por el documento. Desde la raíz del repositorio, ejecuta:

```sh
latexmk -pdf
```

El PDF se genera en `build/main.pdf`. La configuración de `latexmkrc` dirige allí también los archivos auxiliares. Para borrar los auxiliares y conservar el PDF, ejecuta `latexmk -c`; `latexmk -C` elimina todos los archivos generados, incluido el PDF.

## Organización

- `Apuntes/`: apuntes de las clases y archivo que los reúne.
- `Apuntes/Cuerpo.tex`: fechas y orden de las clases, cargadas mediante `\include{Apuntes/Cn}`.
- `Figuras/`: diagramas reutilizados por los apuntes.
- `Personalizacion/`: estilos, encabezados, títulos y entornos LaTeX.
- `Portada/`: portada y recursos gráficos.
- `Referencias.bib`: bibliografía del documento.
- `build/main.pdf`: PDF compilado para lectura.

## Sincronización con GitHub

Se versionan los archivos LaTeX, la bibliografía, las figuras y recursos de la plantilla, la documentación y el PDF final. Dentro de `build/` se sincroniza únicamente `main.pdf`; los auxiliares de compilación, las memorias locales de trabajo y los archivos temporales quedan excluidos mediante `.gitignore`.

## Licencia

Este repositorio no especifica una licencia abierta de reutilización. Para reutilizar o redistribuir su contenido, consulta al autor.
