# Computabilidad y Complejidad

Material de estudio para Computabilidad y Complejidad. El repositorio reúne diapositivas de teoría, prácticas con resoluciones, finales de años anteriores y un resumen teórico en PDF y LaTeX.

## Material del repositorio

| Material | Contenido |
| --- | --- |
| [Teoría](Teoría/) | Diapositivas organizadas por tema. También disponibles en un [PDF unificado](Teoría%20Merged.pdf). |
| [Prácticas](Práctica/) | Ocho guías con sus resoluciones. Se pueden consultar todos los [enunciados](Práctica/Merged/Prácticas%20Merged.pdf) y las [resoluciones](Práctica/Merged/Prácticas%20Resueltas%20Merged.pdf) en dos PDF unificados. |
| [Finales](Práctica/Finales/) | Enunciados de años anteriores en PDF, texto e imagen. |
| [Resumen teórico](Resumen/resumen.pdf) | Documento acumulado con índice navegable. En [Resumen](Resumen/) también están los PDF y las fuentes LaTeX de cada unidad. |
| [Repaso de las nueve unidades](Resumen/repaso.pdf) | Síntesis de 21 páginas con índice, definiciones, hipótesis de los teoremas y propiedades. Incluye la [fuente LaTeX](Resumen/repaso.tex). |
| [Ejercicios y demostraciones de la teoría](Resumen/ejercicios-y-demostraciones.pdf) | Cuaderno para el final con consignas, ejemplos desarrollados y pruebas de las nueve unidades. Cada ficha indica su página en las diapositivas. Incluye la [fuente LaTeX](Resumen/ejercicios-y-demostraciones.tex). |
| [Material complementario de TCVP](Material%20TCVP/README.md) | Diapositivas de computabilidad y complejidad de otra materia. |

## Unidades del resumen

1. [Problemas computacionales, lógica y conjuntos](Resumen/unidad-01.pdf)
2. [Cardinalidad y límites de la computabilidad](Resumen/unidad-02.pdf)
3. [Máquinas de Turing y lenguajes formales](Resumen/unidad-03.pdf)
4. [Lenguajes decidibles y reconocibles](Resumen/unidad-04.pdf)
5. [Reducibilidad e indecidibilidad](Resumen/unidad-05.pdf)
6. [Notación asintótica](Resumen/unidad-06.pdf)
7. [Complejidad temporal](Resumen/unidad-07.pdf)
8. [Análisis de algoritmos por conteo y por casos](Resumen/unidad-08.pdf)
9. [Recurrencias, estructuras de datos y diseño](Resumen/unidad-09.pdf)

## Compilación del resumen

Desde la raíz del repositorio, ejecutá estos comandos con pdfLaTeX disponible. La segunda compilación actualiza el índice y las referencias cruzadas.

```sh
cd Resumen
pdflatex -halt-on-error resumen.tex
pdflatex -halt-on-error resumen.tex
```

Para compilar el cuaderno, ejecutá dos veces
`pdflatex -halt-on-error ejercicios-y-demostraciones.tex` desde el mismo directorio.

## Alcance del material de TCVP

Las diapositivas de **Teoría de la Computación y Verificación de Programas (TCVP)** pertenecen a otra materia. Sus temas, su orden y su nivel de detalle pueden diferir de los de Computabilidad y Complejidad. Pueden servir como apoyo para entender algunos temas de las unidades. Para conocer el alcance de cada tema, consultá el programa y los apuntes de la materia actual.
