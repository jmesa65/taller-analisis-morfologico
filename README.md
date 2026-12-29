# Taller de análisis morfológico

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25762720.svg)](https://doi.org/10.5281/zenodo.25762720)

Aplicación interactiva de un solo archivo HTML para que el alumnado de Bachillerato analice palabras con andamiaje: pistas, ayuda teórica, avisos, listas de cotejo y progreso guardado en el navegador.

Creada por Joaquín Mesa con ayuda de IA (nivel 4 del [MIAE](https://jjdeharo.github.io/miae/v2.1/es/#nivel-4) de Juan José de Haro).

## Recorrido

Se elige una palabra del banco o se escribe una propia y se analiza en tres pasos:

1. **Base o bases**: identificar la base o las bases, lo que produce una primera segmentación.
2. **Formantes**: reconocer los demás segmentos (prefijos, sufijos, interfijos, vocal temática y morfemas flexivos).
3. **Proceso**: determinar cómo se ha formado la palabra (derivación, parasíntesis, composición, flexión o ninguno), siguiendo los corchetes de dentro hacia fuera.

Al terminar, la revisión permite repasar el análisis, descargarlo en `.txt` y preparar una petición para el tutor de IA.

## Banco de palabras

`banco_morfologico.md` recoge las 75 palabras del banco con su análisis anotado: nivel de dificultad, corchetes, formantes, proceso y nota. Lo preceden 17 convenciones que explican los criterios y sus fuentes, de modo que también puede leerse como una breve guía de morfología del español.

La aplicación solo responde de las palabras de su banco: en ellas corrige y valida. En una palabra propia guía el análisis y comprueba su coherencia, pero no puede afirmar que sea correcto. Ese análisis debe contrastarse con fuentes externas: el tutor de IA y/o el profesor.

## Criterios teóricos

- Se encorcheta, no se guioniza. Cada par de corchetes es un paso de la formación y se lee de dentro hacia fuera; la única excepción es el interfijo.
- Solo se segmentan morfemas, salvo los interfijos y la vocal de enlace que une dos bases. La marca de palabra y la vocal fijada no se segmentan: se explican en la nota.
- La *-r* del infinitivo y la *-d-* del participio se rotulan TAM. Las formas no personales carecen de número y persona.
- El proceso se denomina siempre «derivación», con independencia de que sea por sufijación o por prefijación. Si hay varios sufijos y/o prefijos, se indica doble o triple derivación.
- El derivado se denomina deverbal, denominal o deadjetival según la categoría de su base, sea sustantivo, adjetivo o verbo.
- El término «parasíntesis» se reserva para el prefijo y el sufijo que se unen a la vez. Si no hay sufijo, la vocal temática convierte la base en verbo.
- Referencias: NGLE y GTG de la RAE; Santiago Alcoba, en la GDLE; Soledad Varela, *Morfología léxica*. Cuando el banco se aparta de alguna de ellas, lo indica.

## Uso

Aplicación publicada: <https://jmesa65.github.io/taller-analisis-morfologico/>. También puedes abrir `index.html` en un navegador. Todo el trabajo se guarda en el propio navegador (`localStorage`). Puede publicarse con GitHub Pages o incrustarse en Moodle.

El tutor de IA es independiente de la aplicación: la aplicación no usa IA y solo ayuda a preparar la petición que el alumno puede llevarle.

## Pruebas

Se ha comprobado con un navegador automatizado que las 75 palabras del banco, resueltas con su análisis anotado, se validan correctamente.

## Licencia

GNU AGPL v3.
