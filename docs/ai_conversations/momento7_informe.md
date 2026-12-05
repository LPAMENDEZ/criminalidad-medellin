# Momento 7 – Informe analítico

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 8 (Informe analítico), prompts 1 y 2

El texto completo de los prompts está en `prompts.md`, apartado 8. El prompt 1 se ejecutó dos veces.

---

## Prompt 1 – Primera ejecución (respuesta de la IA)

Paso 1. De dónde sale cada apartado

| # | Apartado del informe | De dónde se tomó el contenido |
|---|---|---|
| 1 | Portada | Los datos de <portada> de tu mensaje |
| 2 | Resumen ejecutivo | Notebook, sección 6 (6.2 respuesta, 6.3 hallazgos, 6.4 recomendaciones) |
| 3 | Contexto y pregunta analítica | Notebook, sección 1 y tabla de subpreguntas; README.md y reports/data_quality.md para el problema y el propósito |
| 4 | Datos | README.md (los 6 conjuntos y la descarga), data_quality.md (EV06), data_preparation.ipynb (decisión de no mezclar fuentes y limpieza), notebook secciones 2 y 3 (diccionario, verificación y validación) |
| 5 | Metodología | Código y notas del notebook, secciones 4 y 5 (medidas, umbral de 30, regla 1,5 × RIC, Spearman); README y requirements.txt (versiones); prompts.md 12.1 y 12.2 (uso de la IA) |
| 6 | Resultados | Notebook secciones 4.1–4.2 (figuras 1 y 2) y 5.1–5.7 (figuras 3 a 6), con sus tablas e interpretaciones |
| 7 | Respuesta y hallazgos | Notebook 6.1, 6.2 y 6.3 |
| 8 | Recomendaciones | Notebook 6.4 |
| 9 | Limitaciones y próximos pasos | Notebook 6.5, más la nota del README sobre actualizaciones de las fuentes |
| 10 | Referencias | <referencias_permitidas>; títulos y URL del Ministerio de Defensa tomados de la tabla de fuentes del README.md |

Paso 2. Resultado

Creé reports/analytical_report.md. No hice git add, commit ni push; es el único archivo cambiado.

- Resumen ejecutivo: 246 palabras, contadas con wc -w. Si cuentas solo palabras con letras o números, quedan 239.
- Rutas de las figuras: las 6 imágenes existen en esas rutas.
- Tablas: además de las figuras, agregué 4 tablas en formato APA: diccionario de datos, frecuencias, medidas mensuales y casos por año. Copié sus cifras tal cual de las salidas del notebook y no calculé ninguna nueva.
- Limpieza (EV07): la resumí sin cifras, porque los conteos (por ejemplo, las filas idénticas) solo aparecen en data_preparation.ipynb y no en el notebook del informe.

Referencias con [VERIFICAR]: las seis referencias del Ministerio de Defensa Nacional. En todas falta solo el año; el título y la URL sí están en el README:

- EXTORSIÓN: https://www.datos.gov.co/d/q2ib-t9am
- HOMICIDIO: https://www.datos.gov.co/d/m8fd-ahd9
- HURTO A RESIDENCIAS: https://www.datos.gov.co/d/7mn7-vzqp
- HURTO A VEHÍCULOS: https://www.datos.gov.co/d/csb4-y6v2
- HURTO ABIGEATO: https://www.datos.gov.co/d/p88b-5ac7
- HURTO PERSONAS: https://www.datos.gov.co/d/4rxi-8m8d

En el texto hay 15 marcas [VERIFICAR año]: estas 6 referencias y las citas en el texto, en las notas de las tablas y en las de las figuras 1 a 5. Cuando consultes los años en datos.gov.co, reemplázalas todas. Si los seis conjuntos tienen el mismo año, APA 7 pide agregar letras (2026a, 2026b…) en las referencias y en las citas.

Hay que revisar tres cosas más:
- Títulos: los títulos en mayúsculas son los nombres que aparecen en el README. Conviene confirmar en el portal que son exactamente los títulos publicados.
- Párrafo sobre la IA (sección 3.4): dice que las cifras del informe salen solo del notebook. Eso se cumple en este borrador, pero debes revisarlo tú antes de entregar.
- prompts.md: el apartado 8 todavía está vacío y debe registrar el prompt de este informe.

---

## Prompt 1 – Segunda ejecución (respuesta de la IA)

Paso 1. De dónde sale cada apartado

| N.º | Apartado del informe | Fuente del contenido |
|---|---|---|
| 1 | Portada | Datos de <portada> |
| 2 | Resumen ejecutivo | Notebook, sección 6 (6.2 respuesta, 6.3 hallazgos, 6.4 recomendaciones) |
| 3 | Contexto y pregunta analítica | Notebook, secciones 1 y 2 (tabla de subpreguntas); reports/data_quality.md (problema de cobertura de MEData) |
| 4 | Datos | README.md (fuentes, URL, fecha de descarga); notebook, sección 2 (diccionario y calidad) y celdas 6–8 (vacíos y 3,4 % sin comuna); reports/data_quality.md (EV06); README.md y notebooks/data_preparation.ipynb (limpieza EV07) |
| 5 | Metodología | Notebook, secciones 3 a 5 (medidas, umbral de 30, 1,5 × RIC, Spearman); requirements.txt (versiones); prompts.md 12.1 y 12.2 (uso de IA y errores detectados) |
| 6 | Resultados | Notebook, secciones 4.1–4.2 (figuras 1 y 2) y 5.1–5.7 (figuras 3 a 6), con sus tablas e interpretaciones |
| 7 | Respuesta y hallazgos | Notebook, secciones 6.1, 6.2 y 6.3 |
| 8 | Recomendaciones | Notebook, sección 6.4 |
| 9 | Limitaciones y próximos pasos | Notebook, sección 6.5 |
| 10 | Referencias | <referencias_permitidas>; títulos y URL del Ministerio sacados del README.md y de data_preparation.ipynb (celda 1) |

Paso 2. Resultado

El informe está en reports/analytical_report.md.

Ya existía un borrador en ese archivo (sin seguimiento en Git), y no lo reescribí desde cero. Comparé cada cifra con las salidas del notebook y cada afirmación sobre los datos, la limpieza y la IA con el README, data_quality.md, requirements.txt y prompts.md. Coincidía todo salvo dos frases, que corregí:

- Git: decía "una rama por etapa del proyecto". Ahora nombra las ramas reales: main, develop y las dos feature/.
- Técnicas de IA: la lista estaba incompleta. La completé con la tabla 12.1 de prompts.md (zero-shot, few-shot, paso a paso y solicitud de alternativas).

Las 6 imágenes apuntan a archivos que existen en reports/figures/. No modifiqué ningún otro archivo ni hice add, commit ni push.

En el archivo, la portada, el resumen y las referencias van sin número, como en APA. Por eso el apartado 3 de tu lista aparece como "1. Contexto" y el 9 como "7. Limitaciones".

Resumen ejecutivo: 246 palabras, dentro del límite de 250.

Referencias que quedaron con [VERIFICAR]: las 6 del Ministerio de Defensa Nacional. El título y la URL sí están en el repositorio, pero el año de publicación no aparece en ningún archivo. El año también falta en 9 citas dentro del texto. En total hay 15 marcas [VERIFICAR] que debes reemplazar.

Dos cosas pendientes:
- Letras en las referencias: si los 6 conjuntos tienen el mismo año, APA 7 pide agregarle una letra (2026a, 2026b…), asignadas en el orden alfabético de los títulos, tanto en las referencias como en las citas del texto.
- prompts.md: el apartado 8 (Informe analítico) sigue vacío.

---

## Verificación de los años de las referencias del Ministerio de Defensa

Antes del prompt 2 se consultaron los metadatos de cada conjunto en datos.gov.co (`/api/views/<id>.json`):

| Conjunto | Entidad | Última actualización | Frecuencia |
|---|---|---|---|
| EXTORSIÓN (q2ib-t9am) | Ministerio de Defensa Nacional – MinDefensa | 17 nov. 2026 | Mensual |
| HOMICIDIO (m8fd-ahd9) | Ministerio de Defensa Nacional – MinDefensa | 17 nov. 2026 | Mensual |
| HURTO A RESIDENCIAS (7mn7-vzqp) | Ministerio de Defensa Nacional – MinDefensa | 21 oct. 2026 (datos) | Mensual |
| HURTO A VEHÍCULOS (csb4-y6v2) | Ministerio de Defensa Nacional – MinDefensa | 16 sep. 2026 | Mensual |
| HURTO ABIGEATO (p88b-5ac7) | Ministerio de Defensa Nacional – MinDefensa | 17 nov. 2026 | Mensual |
| HURTO PERSONAS (4rxi-8m8d) | Ministerio de Defensa Nacional – MinDefensa | 17 nov. 2026 | Mensual |

---

## Prompt 2 – Respuesta de la IA (autoverificación y correcciones)

Se omiten los comandos intermedios que la IA ejecutó; se conserva su respuesta final.

Corregí el archivo, que se mantiene en 250 palabras de resumen y sin marcas [VERIFICAR]. Hice la Parte B sobre el archivo antes de tocarlo y luego apliqué los cambios.

1. Parte B: autoverificación
B.1 Cifras del informe y dónde están en el notebook
Un script buscó cada número del informe en el texto y las salidas de notebooks/analytical_report.ipynb, en formato colombiano (73,20) y de pandas (73.20). Después corregí a mano los casos en que el script se detuvo en una coincidencia casual. Las celdas se cuentan desde 0.

No incluí en la tabla los años, los números de figuras, tablas o secciones, ni las versiones de software, que salen de requirements.txt y del README.

Cifras	Sección del informe	Celda del notebook
208.675; 152.747 (73,20 %); 33.092 (15,86 %); 89,06 %; 4,6 veces; 10,94 %; 24 (0,01 %)	Resumen, 4.1.1, 5.1–5.3, 6	20 (texto)
9.986 (4,79 %); 5.906 (2,83 %); 4.804 (2,30 %); 2.116 (1,01 %); acumulados 93,84 / 96,67 / 98,97 / 99,99 / 100,00	Tabla 2	19 (salida)
2.121,49; 2.169,5; 459,61; 476,5; 66,72; 64,5; 0,33	4.1.2, 5.3	27 (texto)
Resto de la Tabla 3: desv. est., mín., Q1, Q3, máx., RIC (p. ej., 515,63; 1.807,50; 721,00; 24,95; 44; 8,25)	Tabla 3	26 (salida)
CV: 159,22; 43,82; 24,31; 22,37; 21,30; 20,17; 17,99	Tabla 3, 4.1.2	28 (salida), 29 (texto)
Atípicos: 501, 21, 156, 154; regla 1,5 × RIC	4.1.2, 3.3, 5.3	32 (salida), 33 (texto)
Ranking 2025: 972 frente a 926	Resumen, 4.2.1, 5.2	37 (texto)
Tabla 4: casos por año (17.776 … 333) y totales 25.692 / 32.071 / 38.405 / 43.059 / 35.683 / 33.765	Tabla 4, 4.2.2	39 (salida)
+40,2; +18,7; +53,3; −9,9; −9,0; −0,4; +31,4; +67,6; −21,6; 5,2	Resumen, 4.2.2, 5.1–5.3	40 (texto)
1.534–1.771; 891–1.096; 309–391; 671 → 941	4.2.2	57 (texto)
+33,3 (+5.927); +24,5 (+1.169); +13,2; +40,2 (+270); −22,4 (−7.267); −13,9; −7,7; −22,2 (−1.448); −15,5; +0,3	4.2.3, 5.2, 5.3	43 (texto)
8,3 %; 9–14 %; 67,4; 145,4; 24,3; 19,5; 80,7; 90,3; "6 de las 7"	Resumen, 4.2.4, 5.2, 5.3, 6	46 (texto)
Spearman 0,49; 0,39; 0,35; < 0,3; −0,15 a 0,13; diferencia con Pearson 0,15	3.3, 4.2.5, 7.1	48 (salida), 49 (texto)
132.417; 137 (0,10 %); 95,87; 4,02; 30.585 (23,10 %); 53,03; 89,9; 18,8–23,1	Resumen, 4.2.6, 5.3	51 (salida), 52 (texto)
14.980 (11,31 %); 2.170	4.2.6	66 (texto)
3,4 %; 5.762 de 169.472	2.1, 7.1	8 (salida)
58,6 %; fecha de descarga 2 de diciembre de 2026	2.1, 7.1	71 (texto)
Diccionario: 42×6, 504×4, 11.617×5, 520×4, 6×3; vacíos 8 / 12 / 2; 100,01; códigos 50–90	2.2, 2.3	9 (texto), 16 (texto)
Base baja de 30 casos; Hurto de semoviente entre 0 y 9 casos	3.3, Tabla 4, Figura 4	5 (texto)
Cifras que no están en el notebook:

"0,0 %" (apartado 3.4): es la etiqueta errónea de la IA que se cita como ejemplo. Viene de prompts.md 12.2, no es un dato del análisis, así que la dejé.
"Python 3.12" viene del README, y las versiones de pandas, Matplotlib, Seaborn y JupyterLab vienen de requirements.txt.
No encontré ninguna cifra de datos sin respaldo, así que no eliminé ninguna.

B.2 Citas frente a referencias
Referencia	¿Se cita en el texto?
Alcaldía de Medellín (2025)	Sí: 2.1 y nota de la Figura 6
Anthropic (2026)	Sí: 3.4
Banco Mundial (s. f.)	Sí: 2.1. En el diccionario estaba escrita como "(Banco Mundial, VC.IHR.PSRC.P5)", que no es formato APA. La corregí.
Hunter (2007)	Sí: 3.1 y notas de las 6 figuras
Ministerio de Defensa Nacional (6 conjuntos)	Antes, solo con [VERIFICAR año]. Ahora 2026a a 2026f se citan en 2.1 y en todas las notas.
The pandas development team (2026)	Sí: 3.1
Waskom (2021)	Sí: 3.1 y notas de las figuras 2, 4 y 5
Todas las citas del texto tienen su referencia en la lista.

B.3 Frases sobre causas o sobre "delitos" en lugar de "casos registrados"
Las corregí:

Resumen: "el orden de los delitos fue casi constante".
Apartado 4.2.1: "El orden de los delitos fue muy estable".
Figura 5: "parte de esta relación se debe al tiempo". Era una atribución causal.
Figura 5: "años en que los dos delitos crecieron".
Apartado 5.1: "Hurto de moto creció 18,7 %".
Hallazgo 2: "el total anual creció".
Limitaciones: "se deben en parte a que varias conductas subieron juntas". Era afirmativo; el notebook dice "puede deberse".
Las revisé y las dejé:

Pandemia (apartado 4.1.2): ya dice que los datos no permiten afirmar que sea la causa.
"Influido" (4.2.4) e "influyen en el coeficiente" (3.3): son efectos estadísticos y están matizados.
"Datos sobre delitos" y "delitos denunciados" (1.1 y 2.1): describen las fuentes, no resultados.
"Criminalidad": solo aparece en el título oficial del conjunto de MEData, que no se puede cambiar.
2. Cambios en el archivo
Referencias: reemplacé las 6 del Ministerio por las de <referencias_mindefensa>, con el título en cursiva y en orden alfabético.
Tabla de fuentes (2.1): cita los seis conjuntos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f).
Párrafo de 2.1: cambié los nombres en mayúsculas por los títulos de las referencias, cada uno con su letra: Extorsión (2026a) … Hurto personas (2026f).
Notas de las tablas 2, 3 y 4 y de las figuras 1 a 4: citan los seis conjuntos.
Nota de la Figura 5: solo usa Hurto a persona y Hurto de moto, así que cito los dos conjuntos de los que salen esas conductas: (Ministerio de Defensa Nacional, 2026d, 2026f).
Diccionario: la cita del Banco Mundial ahora dice "indicador VC.IHR.PSRC.P5 (Banco Mundial, s. f.)".
Redacción: corregí las 7 frases de la lista B.3.
No agregué cifras ni referencias. Solo modifiqué reports/analytical_report.md, y no hice add, commit ni push.

3. Parte C: formato
Resumen ejecutivo: quedó en 250 palabras exactas, justo en el límite. Antes tenía 246; el cambio de redacción le sumó 4. Si quieres margen, se puede quitar "con Python y pandas" de la primera oración.
Figuras:
Las 6 están numeradas del 1 al 6 en orden.
Cada una tiene "Figura N" en una línea y el título en cursiva en la siguiente.
La imagen usa la ruta figures/…png, y comprobé que los 6 archivos existen.
Cada una tiene su Nota. con la fuente.
[VERIFICAR]: no queda ninguna marca (0 de las 15 originales).
