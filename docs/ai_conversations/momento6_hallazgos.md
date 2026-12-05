# Momento 6 – Hallazgos, respuesta a la pregunta y recomendaciones

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 7 (Hallazgos, respuesta a la pregunta y recomendaciones), prompts 1 y 2

El texto completo de los prompts está en `prompts.md`, apartado 7.

---

## Prompt 1 – Respuesta de la IA (primera versión)

scrito para: los tomadores de decisiones públicas que leerán el informe (sección 6 del notebook analytical_report.ipynb).


## 6. Hallazgos, respuesta a la pregunta y recomendaciones

### 6.1 Respuestas a las subpreguntas

1. Hurto a persona (73,20 %) y Hurto de moto (15,86 %) suman el 89,06 % de los 208.675 casos; les sigue Hurto a residencia (4,79 %).
2. Casi sí: los puestos 1 a 3, 6 y 7 no cambiaron. El único cambio fue en 2025: Extorsión (972 casos) pasó al 4.º puesto y Hurto de carro (926) al 5.º.
3. Entre 2020 y 2025 aumentaron Extorsión (+53,3 %), Hurto a persona (+40,2 %) y Hurto de moto (+18,7 %); bajaron Hurto a residencia (−9,9 %) y Homicidio (−9,0 %), y Hurto de carro quedó casi igual (−0,4 %).
4. Los mayores aumentos se dieron entre 2021 y 2023 (Hurto a persona +33,3 % en 2021; Extorsión +40,2 % en 2023) y las mayores caídas en 2024 y 2025 (Hurto a persona −22,4 % en 2024; Hurto de moto −22,2 % en 2025).
5. En la mayoría de las conductas el reparto es parejo: el mes pico concentra entre el 9 % y el 14 % de los casos del año (reparto igual = 8,3 %). La excepción es Extorsión, con picos de 24,3 % (2020) y 19,5 % (2022).

### 6.2 Respuesta a la pregunta analítica

Según el Ministerio de Defensa, los delitos con más casos registrados en Medellín entre 2020 y 2025 fueron Hurto a persona (152.747; 73,20 %) y Hurto de moto (33.092; 15,86 %), que reúnen el 89,06 % de los 208.675 casos, en un orden que se mantuvo casi igual todos los años. El total anual subió de 25.692 casos en 2020 a un máximo de 43.059 en 2023 y bajó a 33.765 en 2025: 31,4 % más que en 2020 y 21,6 % menos que en 2023. Hurto a persona siguió esa forma (+40,2 % entre 2020 y 2025) y Hurto de moto creció 18,7 %; Extorsión aumentó sin caídas anuales (+53,3 %), mientras que Hurto a residencia (−9,9 %) y Homicidio (−9,0 %) registraron menos casos en 2025 que en 2020.

### 6.3 Hallazgos clave

**Hallazgo 1. Dos delitos concentran casi 9 de cada 10 casos registrados.**
- **Qué se encontró:** Hurto a persona y Hurto de moto suman el 89,06 % de los casos registrados entre 2020 y 2025.
- **Evidencia:** 152.747 casos de Hurto a persona (73,20 %) y 33.092 de Hurto de moto (15,86 %), de un total de 208.675 (tabla de frecuencias de la sección 4.1 y figura 1).
- **Qué implica:** los cambios en estas dos conductas definen casi por completo la evolución del total de casos registrados en Medellín, así que cualquier lectura del total debe empezar por ellas.

**Hallazgo 2. Los casos registrados subieron hasta 2023 y luego bajaron.**
- **Qué se encontró:** el total anual creció entre 2020 y 2023 y cayó en 2024 y 2025.
- **Evidencia:** 25.692 casos en 2020, 43.059 en 2023 y 33.765 en 2025 (secciones 5.2 y 5.3, figuras 3 y 4).
- **Qué implica:** el resultado depende del año base: frente a 2021, Hurto a persona en 2025 aumentó solo 5,2 %.

**Hallazgo 3. Extorsión creció todos los años.**
- **Qué se encontró:** Extorsión no tuvo caídas anuales y en 2025 pasó al 4.º puesto.
- **Evidencia:** 634 casos en 2020 y 972 en 2025 (+53,3 %); variación mínima de +0,3 % en 2021 (secciones 5.1 y 5.3).
- **Qué implica:** aunque pesa poco (2,30 %), su tendencia difiere de las demás y merece seguimiento propio.

**Hallazgo 4. Los casos mensuales son parejos, con pocos meses atípicos.**
- **Qué se encontró:** la mayoría de las conductas no tiene picos mensuales fuertes.
- **Evidencia:** el mes pico concentra entre el 9 % y el 14 % de los casos del año; abril de 2020 fue el mes con menos casos en 6 de las 7 conductas y atípico en Hurto a persona (501) (secciones 4.2 y 5.4, figura 5).
- **Qué implica:** los totales anuales no dependen de uno o dos meses; los atípicos deben revisarse antes de interpretarse.

### 6.4 Recomendaciones

1. Presentar Hurto a persona y Hurto de moto por separado del total en los reportes de seguimiento (hallazgo 1).
2. Comparar con más de un año de referencia y mostrar la serie completa; que los pocos casos de 2020 se relacionen con la pandemia es solo una hipótesis por verificar (hallazgos 2 y 4).
3. Hacer seguimiento mensual propio de Extorsión, separando su tendencia entre años de su índice mensual (67,4 en enero; 145,4 en diciembre) (hallazgo 3).
4. Verificar con la fuente los meses atípicos (abril de 2020; diciembre de 2025 en Hurto de moto) antes de usarlos en conclusiones (hallazgo 4).

### 6.5 Limitaciones y próximos pasos

**Limitaciones**
- **Sesgo de registro:** son casos denunciados; hay subregistro.
- **Fuentes:** las cifras del Ministerio y de la Alcaldía no coinciden (en Hurto a residencia 2020 el Ministerio registra 58,6 % menos casos), por eso no se mezclan.
- **Cobertura territorial:** por comuna solo hay MEData 2020–2022; 2023 llega a noviembre y concentra casi todos los 5.762 casos sin comuna.
- **Variables faltantes:** sin datos de población no se calcularon tasas; la tasa de homicidios del Banco Mundial llega solo a 2023.
- **Período:** datos del Ministerio descargados el 2 de diciembre de 2026; pueden actualizarse.
- **Asociaciones:** la correlación más alta (0,49, Hurto a persona–Hurto de moto) se debe en parte a la tendencia común de 2020–2023.

**Próximos pasos**
1. Obtener datos oficiales de población para calcular tasas.
2. Actualizar la serie con 2026 y repetir el ranking y las variaciones.
3. Analizar la estacionalidad de Extorsión sin su tendencia.
4. Buscar una fuente por comuna con cobertura completa hasta 2025.
Algunas notas:

Extensión: el texto tiene unas 886 palabras, sin contar los símbolos de Markdown. Mi primer borrador tenía cerca de 1.380 y lo tuve que recortar.

Qué quité por espacio:

En la respuesta 6.1.1 solo aparece Hurto a residencia después de los dos primeros; los demás porcentajes siguen en la sección 4.1.
No incluí un quinto hallazgo sobre las comunas (MEData).
En la recomendación 4 dejé fuera diciembre de 2020 en Extorsión.
Puedo recuperar cualquiera de estos si recortamos otra parte.

Referencias: las secciones y figuras que cito (4.1, 4.2, 5.1–5.4 y figuras 1, 3, 4 y 5) las tomé de los títulos actuales del notebook.

Archivos: no modifiqué ningún archivo del repositorio. Para contar palabras guardé un borrador fuera del proyecto, en C:\Users\panes\AppData\Local\Temp\claude\f21b8efdc6fa899f\90d14cd4-464b-4686-a7c5-b185a523edf4\scratchpad\seccion6.md.

---

## Prompt 2 – Respuesta de la IA (autoverificación y versión corregida)

Escrito para: los mismos lectores del informe (tomadores de decisiones públicas).

Parte A. Autoverificación
1. Cifras usadas y su origen
Cifra	Frase de <resultados>
208.675	"Totales 2020–2025 (Ministerio de Defensa): 208.675 casos."
152.747; 73,20 %	"Hurto a persona 152.747 (73,20 %)"
33.092; 15,86 %	"Hurto de moto 33.092 (15,86 %)"
4,79 %	"Hurto a residencia 9.986 (4,79 %)"
2,30 %	"Extorsión 4.804 (2,30 %)"
89,06 %	"Hurto a persona y Hurto de moto suman el 89,06 %."
puestos 1 a 3, 6 y 7	"los puestos 1 a 3 (…), el 6 (Homicidio) y el 7 (Hurto de semoviente) no cambiaron en ningún año"
4.º, 5.º; 972; 926	"en 2025 Extorsión pasó del 5.º al 4.º puesto (972 casos) y Hurto de carro del 4.º al 5.º (926)"
25.692; 43.059; 33.765	"2020: 25.692 … 2023: 43.059 (máximo) … 2025: 33.765"
31,4 %; 21,6 %	"2025 quedó 31,4 % por encima de 2020 y 21,6 % por debajo de 2023"
+40,2 %; +18,7 %; +53,3 %; −0,4 %; −9,9 %; −9,0 %	"Cambio 2020 → 2025: Hurto a persona +40,2 % … Hurto de moto +18,7 %; Extorsión +53,3 %; Hurto de carro −0,4 %; Hurto a residencia −9,9 %; Homicidio −9,0 %"
634	"Extorsión 634 / 636 / …" (casos de 2020)
5,2 %	"frente a 2021, Hurto a persona en 2025 aumentó solo 5,2 %"
+33,3 % (2021); +40,2 % (2023, Extorsión)	"Hurto a persona +33,3 % en 2021 … Extorsión +40,2 % en 2023"
−22,4 % (2024); −22,2 % (2025)	"Hurto a persona −22,4 % en 2024 … Hurto de moto −22,2 % … en 2025"
+0,3 % (2021)	"Extorsión no tuvo ninguna caída anual (mínimo +0,3 % en 2021)"
9 %–14 %; 8,3 %	"el mes pico concentra entre el 9 % y el 14 % … (reparto parejo = 8,3 %)"
24,3 % (2020); 19,5 % (2022)	"meses pico de 24,3 % (2020) y 19,5 % (2022)"
67,4; 145,4	"índice mensual que sube de enero (67,4) a diciembre (145,4)"
6 de las 7	"Abril de 2020 fue el mes con menos casos en 6 de las 7 conductas."
501	"abril de 2020 en Hurto a persona (501)"
2.121,49	"Hurto a persona media 2.121,49"
132.417; 137; 0,10 %	"Comunas (MEData, 2020–2022): 132.417 casos; 137 sin comuna (0,10 %)."
30.585; 23,10 %	"Comuna 10: 30.585 casos (23,10 %)"
53,03 %	"las comunas 10, 11, 14 y 16 suman el 53,03 %"
89,9 %	"En la comuna 10, Hurto a persona es el 89,9 % de sus casos."
58,6 %	"en Hurto a residencia 2020 el Ministerio registra 58,6 % menos casos"
noviembre de 2023; 5.762	"El archivo por comuna llega solo a noviembre de 2023 y casi todos sus 5.762 casos sin comuna son de 2023."
2023 (Banco Mundial)	"La tasa nacional de homicidios del Banco Mundial llega solo a 2023."
2 de diciembre de 2026	"Los datos del Ministerio se descargaron el 2 de diciembre de 2026."
⚠️ "casi 9 de cada 10"	No está en <resultados>. Viene del <ejemplo> y redondea el 89,06 %.
⚠️ Secciones 4.1, 4.2, 5.1–5.6 y figuras 1, 3, 4, 5 y 6	No están en <resultados>. Son referencias que tomé de los títulos del notebook, no datos.
⚠️ 2025 y 2026 en "Próximos pasos"	No son resultados. Son años que uso para proponer actualizaciones.
2. Frases problemáticas y corrección
"Los totales anuales no dependen de uno o dos meses" (hallazgo 4). No se sostiene.
El 9 %–14 % del mes pico solo dice que ningún mes concentra mucho. No dice que un mes muy bajo deje de afectar el total.
Abril de 2020 tuvo 501 casos de Hurto a persona, frente a una media mensual de 2.121,49. Esa media es de todo el período, no solo de 2020.
2020 es el año con menos casos y es la base del +40,2 %. Un solo mes atípico puede bajar ese total y agrandar la variación 2020–2025.
No puedo decir cuánto sin calcular cifras nuevas.
Corrección: "un mes atípico puede bajar el total de un año; como abril de 2020 está en el año base, las variaciones 2020–2025 deben leerse con cautela".
Título del hallazgo 4, "Los casos mensuales son parejos, con pocos meses atípicos". Oculta el peso de abril de 2020. Corrección: "Reparto mensual parejo, con un mes atípico en el año base".
"La excepción es Extorsión" (6.1, subpregunta 5). Da a entender que es la única excepción. Los resultados solo dicen "en la mayoría de las conductas". Corrección: "Extorsión es una excepción".
"Aumentaron Extorsión, Hurto a persona…" (6.1, subpregunta 3). Habla de delitos, no de casos registrados. Corrección: "aumentaron los casos registrados de…", con la frase de precaución sobre 2020.
Título del hallazgo 3, "Extorsión creció todos los años". Exagera: en 2021 la variación fue de +0,3 %. Corrección: "Extorsión no tuvo ninguna caída anual".
"Su tendencia difiere de las demás" (hallazgo 3). Es una generalización que los resultados no muestran. Corrección: "es la única conducta que subió de puesto". Esto sí se sostiene, porque el resultado dice que fue el "único cambio".
"Datos… pueden actualizarse" (limitaciones). Es un supuesto que no está en los resultados. Corrección: "datos del Ministerio descargados el 2 de diciembre de 2026".
La pandemia (recomendación 2). Es un contexto externo a los resultados. Lo mantengo solo como hipótesis explícita, como permiten las restricciones.
Ajustes por extensión: quité la limitación sobre correlaciones y la mención de diciembre de 2020 en Extorsión. La Parte B tiene unas 1.082 palabras.

Parte B. Sección 6 corregida

## 6. Hallazgos, respuesta a la pregunta y recomendaciones

### 6.1 Respuestas a las subpreguntas

1. Hurto a persona (73,20 %) y Hurto de moto (15,86 %) suman el 89,06 % de los 208.675 casos registrados; les sigue Hurto a residencia (4,79 %).
2. Casi sí: los puestos 1 a 3, 6 y 7 no cambiaron; solo en 2025 Extorsión (972 casos) pasó al 4.º puesto y Hurto de carro (926) al 5.º.
3. Entre 2020 y 2025 aumentaron los casos registrados de Extorsión (+53,3 %), Hurto a persona (+40,2 %) y Hurto de moto (+18,7 %); bajaron los de Hurto a residencia (−9,9 %) y Homicidio (−9,0 %), y los de Hurto de carro quedaron casi iguales (−0,4 %). Precaución: 2020 fue el año con menos casos registrados en esas tres conductas, lo que agranda sus aumentos; frente a 2021, Hurto a persona en 2025 aumentó solo 5,2 %.
4. Los mayores aumentos ocurrieron en 2021–2023 (Hurto a persona +33,3 % en 2021; Extorsión +40,2 % en 2023) y las mayores caídas en 2024–2025 (Hurto a persona −22,4 % en 2024; Hurto de moto −22,2 % en 2025).
5. En la mayoría de las conductas el reparto es bastante parejo: el mes pico concentra entre el 9 % y el 14 % de los casos del año (reparto igual = 8,3 %). Extorsión es una excepción, con meses pico de 24,3 % (2020) y 19,5 % (2022).

### 6.2 Respuesta a la pregunta analítica

Según el Ministerio de Defensa, los delitos con más casos registrados en Medellín entre 2020 y 2025 fueron Hurto a persona (152.747; 73,20 %) y Hurto de moto (33.092; 15,86 %), que reúnen el 89,06 % de los 208.675 casos, en un orden casi constante cada año. El total anual de casos registrados subió de 25.692 en 2020 a un máximo de 43.059 en 2023 y bajó a 33.765 en 2025: 31,4 % más que en 2020 y 21,6 % menos que en 2023. Hurto a persona siguió esa forma (+40,2 % entre 2020 y 2025) y Hurto de moto creció 18,7 %; Extorsión no tuvo caídas anuales (+53,3 %), y Hurto a residencia (−9,9 %) y Homicidio (−9,0 %) bajaron.

### 6.3 Hallazgos clave

**Hallazgo 1. Dos delitos concentran casi 9 de cada 10 casos registrados.**
- **Qué se encontró:** Hurto a persona y Hurto de moto suman el 89,06 % de los casos registrados entre 2020 y 2025.
- **Evidencia:** 152.747 casos de Hurto a persona (73,20 %) y 33.092 de Hurto de moto (15,86 %), de un total de 208.675 (tabla de frecuencias de la sección 4.1 y figura 1).
- **Qué implica:** los cambios en estas dos conductas definen casi por completo la evolución del total de casos registrados en Medellín, así que cualquier lectura del total debe empezar por ellas.

**Hallazgo 2. Los casos registrados subieron hasta 2023 y luego bajaron.**
- **Qué se encontró:** el total anual creció entre 2020 y 2023 y cayó en 2024 y 2025.
- **Evidencia:** 25.692 casos en 2020, 43.059 en 2023 y 33.765 en 2025 (secciones 5.2 y 5.3, figuras 3 y 4).
- **Qué implica:** el resultado depende del año base: frente a 2021, Hurto a persona en 2025 aumentó solo 5,2 %.

**Hallazgo 3. Extorsión no tuvo ninguna caída anual.**
- **Qué se encontró:** los casos registrados de Extorsión subieron o se mantuvieron cada año, y en 2025 pasó al 4.º puesto.
- **Evidencia:** 634 casos en 2020 y 972 en 2025 (+53,3 %); variación mínima de +0,3 % en 2021 (secciones 5.1 y 5.3).
- **Qué implica:** aunque pesa poco (2,30 %), es la única conducta que subió de puesto; conviene seguirla por separado.

**Hallazgo 4. Reparto mensual parejo, con un mes atípico en el año base.**
- **Qué se encontró:** en la mayoría de las conductas ningún mes concentra gran parte del año, pero abril de 2020 fue muy bajo.
- **Evidencia:** el mes pico concentra entre el 9 % y el 14 % de los casos del año. Abril de 2020 fue el mes con menos casos en 6 de las 7 conductas y fue atípico en Hurto a persona (501 casos, frente a una media mensual de 2.121,49) (secciones 4.2 y 5.4, figura 5).
- **Qué implica:** un mes atípico puede bajar el total de un año; como abril de 2020 está en el año base, las variaciones 2020–2025 deben leerse con cautela.

**Hallazgo 5. En MEData, cuatro comunas reúnen más de la mitad de los casos registrados (2020–2022).**
- **Qué se encontró:** los casos registrados en MEData se concentran en pocas comunas.
- **Evidencia:** de 132.417 casos, la comuna 10 registra 30.585 (23,10 %) y las comunas 10, 11, 14 y 16 suman el 53,03 %; en la comuna 10, Hurto a persona es el 89,9 % de sus casos. Solo 137 casos (0,10 %) no tienen comuna (sección 5.6, figura 6).
- **Qué implica:** son totales absolutos de otra fuente, sin ajustar por población: muestran dónde se registran más casos, no dónde es mayor el riesgo, y no se comparan con las cifras del Ministerio.

### 6.4 Recomendaciones

1. Mostrar Hurto a persona y Hurto de moto por separado del total en los reportes de seguimiento (hallazgo 1).
2. Comparar con más de un año de referencia y mostrar la serie completa. La relación entre los pocos casos de 2020 y la pandemia es solo una hipótesis (hallazgos 2 y 4).
3. Hacer seguimiento mensual propio de Extorsión, separando su crecimiento entre años de su patrón mensual (índice de 67,4 en enero y 145,4 en diciembre) (hallazgo 3).
4. Verificar con la fuente los meses atípicos (abril de 2020; diciembre de 2025 en Hurto de moto) antes de usarlos en conclusiones (hallazgo 4).
5. Presentar las cifras por comuna como totales absolutos de MEData, separadas de las del Ministerio, y no clasificar comunas por riesgo hasta contar con su población para calcular tasas (hallazgo 5).

### 6.5 Limitaciones y próximos pasos

**Limitaciones**
- **Sesgo de registro:** son casos denunciados; hay subregistro.
- **Fuentes:** las cifras del Ministerio y de la Alcaldía no coinciden (en Hurto a residencia 2020 el Ministerio registra 58,6 % menos casos), por eso no se mezclan.
- **Cobertura territorial:** por comuna solo se usa MEData 2020–2022; el archivo llega a noviembre de 2023 y casi todos sus 5.762 casos sin comuna son de 2023.
- **Variables faltantes:** sin población no se calcularon tasas (ni por ciudad ni por comuna); la tasa nacional de homicidios del Banco Mundial llega solo a 2023.
- **Fecha de corte:** datos del Ministerio descargados el 2 de diciembre de 2026.

**Próximos pasos**
1. Obtener población oficial de la ciudad y de cada comuna para calcular tasas.
2. Actualizar la serie con 2026 y repetir ranking y variaciones.
3. Analizar la estacionalidad de Extorsión sin su crecimiento entre años.
4. Buscar una fuente por comuna con cobertura completa hasta 2025.

---

## Ajustes propios al llevar el texto al notebook

- En 6.2 se cambió "Hurto a residencia (−9,9 %) y Homicidio (−9,0 %) bajaron" por "registraron menos casos que en 2020", para hablar de casos registrados.
- En 6.5 se recuperó la limitación sobre las correlaciones (0,49 como máximo, en parte por la tendencia común de 2020–2023), que la IA había quitado por extensión.
