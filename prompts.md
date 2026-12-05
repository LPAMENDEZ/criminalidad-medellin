# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Liliana Sofia Panesso Mendez |
| Ficha | 3223873 |
| Nombre del proyecto | Análisis de los delitos más frecuentes en Medellín y su variación a través del tiempo |
| Pregunta analítica | ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025? |
| URL del repositorio | https://github.com/LPAMENDEZ/criminalidad-medellin |
| Asistentes de IA usados (nombre y versión o modelo) | Claude Code (modelo Claude Opus 5.5) |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text
Pega aquí el prompt completo, tal como lo escribiste.
```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida |
| Objetivo del prompt | Dividir la pregunta analítica en 3 a 5 subpreguntas que se puedan responder solo con las columnas reales de los archivos procesados |
| Evidencia del resultado | Sección 1 de `notebooks/analytical_report.ipynb` (tabla "Subpreguntas del análisis"); `docs/ai_conversations/momento2_subpreguntas.md` |

```text
<rol>
Actúa como analista de datos senior especializado en datos públicos de seguridad.
</rol>

<contexto>
Proyecto SENA de análisis descriptivo sobre delitos en Medellín.
Pregunta analítica: ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?
Fuente principal: Ministerio de Defensa Nacional (2020–2025).
Fuente complementaria: Alcaldía de Medellín, solo por comuna (2020–2023).
Contexto nacional: Banco Mundial (tasa de homicidios de Colombia).
Las fuentes no se mezclan en una misma serie, porque sus cifras difieren.
</contexto>

<estructura_datos>
1. crimes_annual_indicators_2020_2025.csv (42 filas) – Ministerio de Defensa
   anio int64 | conducta str | casos int64 | participacion_pct float64 | variacion_anual_pct float64 (vacía en 2020) | ranking_anio int64

2. crimes_monthly_2020_2025.csv (504 filas) – Ministerio de Defensa
   anio int64 | mes int64 | conducta str | casos int64

3. crimes_daily_2020_2025.csv (11.617 filas) – Ministerio de Defensa
   fecha str | anio int64 | mes int64 | conducta str | casos int64
   (no incluye los días con 0 casos)

4. crimes_by_comuna_2020_2023.csv (520 filas) – Alcaldía de Medellín
   anio int64 | conducta str | codigo_comuna float64 | casos int64

5. homicides_context_2020_2025.csv (6 filas) – Ministerio de Defensa y Banco Mundial
   anio int64 | homicidios_medellin int64 | tasa_homicidios_colombia float64

Conductas: Hurto a persona, Hurto de moto, Hurto a residencia, Hurto de carro, Extorsión, Homicidio, Hurto de semoviente.
</estructura_datos>

<instruccion>
Propón entre 3 y 5 subpreguntas que ayuden a responder la pregunta analítica.
Para cada subpregunta indica:
- el archivo y las columnas que usa;
- la operación de Pandas sugerida;
- el tipo de gráfico.
</instruccion>

<restricciones>
- Usa solo las columnas que aparecen en <estructura_datos>.
- No propongas análisis de causas ni predicciones: el análisis es descriptivo.
- Ninguna subpregunta puede unir datos del Ministerio de Defensa con datos de la Alcaldía.
- Al menos una subpregunta debe responder la parte "cuáles delitos tienen más casos" y al menos una la parte "cómo ha variado entre 2020 y 2025".
</restricciones>

<formato>
Una tabla con las columnas: N.º, Subpregunta, Archivo y columnas, Operación de Pandas, Gráfico.
Debajo, una línea por subpregunta que explique cómo aporta a la pregunta principal.
</formato>
```

**Verificación y ajustes:** Antes del prompt ejecuté en el notebook un recorrido por los 5 archivos de `data/processed/` para obtener las columnas y los tipos reales, y con esa salida armé `<estructura_datos>`. La IA propuso 5 subpreguntas: todas usan columnas existentes, ninguna mezcla fuentes, no usa el archivo diario (al que le faltan los días con 0 casos) y cubren las dos partes de la pregunta (subpreguntas 1–2: cuáles; 3–5: cómo variaron). Encontré cuatro problemas que corregí con el prompt 2: (1) la subpregunta 1 no incluía el porcentaje sobre el total, que la EV02 sí planteaba; (2) la variación porcentual del mapa de calor exagera los cambios en conductas con muy pocos casos; (3) el código de la subpregunta 5 agregaba una columna a `df` y no era seguro que `day=1` funcionara; (4) ninguna subpregunta usaba los datos por comuna, que decidí dejar como análisis complementario del Momento 5.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Autoverificación o crítica, Refinamiento iterativo, Restricciones, Formato de salida |
| Objetivo del prompt | Corregir los cuatro problemas detectados en la primera respuesta sin cambiar el propósito de las subpreguntas |
| Evidencia del resultado | Sección 1 de `notebooks/analytical_report.ipynb` (celda de verificación y tabla final de subpreguntas); `docs/ai_conversations/momento2_subpreguntas.md` |

```text
Revisa tu tabla con estos criterios y corrígela:

1. En la subpregunta 1, agrega el porcentaje que representa cada conducta sobre el total de casos 2020–2025, no solo el total.
2. En la subpregunta 4, la variación porcentual puede ser engañosa en conductas con muy pocos casos (por ejemplo, Hurto de semoviente tuvo 9 casos en 2020). Explica cómo afecta esto al mapa de calor y propón cómo presentarlo para no exagerar esos cambios.
3. En la subpregunta 5, tu código agrega una columna "fecha" al DataFrame. Reescríbelo para no modificar el DataFrame original. Además, confirma si pd.to_datetime acepta day=1 como valor único dentro del diccionario; si no estás seguro, dilo y propón una alternativa que funcione.
4. Confirma que cada columna que usas existe en <estructura_datos> y que ninguna subpregunta mezcla fuentes.

Restricciones:
- No agregues subpreguntas nuevas ni cambies el propósito de las actuales.
- No inventes cifras.

Formato: la tabla corregida con las mismas columnas y, debajo, una lista con lo que cambiaste en cada subpregunta y por qué.
```

**Verificación y ajustes:** La IA corrigió los cuatro puntos. Como tiene acceso al repositorio, ejecutó el código sobre los archivos reales, así que repetí cada comprobación en mi notebook. Resultados: (1) el total 2020–2025 es de 208.675 casos, Hurto a persona representa el 73,20 % y los porcentajes suman 100 %; además, 208.675 ÷ 42 = 4.968,45, la misma media del Momento 1. (2) Hurto de semoviente tuvo 9, 5, 6, 2, 0 y 2 casos; su variación de 2025 está vacía porque 2024 tuvo 0 casos. (3) Con `assign()` el DataFrame `monthly` conserva sus 4 columnas, no quedan fechas vacías y la tabla mensual es de 72 × 7. (4) Todas las columnas existen y solo se usan datos del Ministerio. La IA no propuso un número para el umbral de la subpregunta 4, lo cual es correcto porque habría sido una cifra inventada; lo definí yo en 30 casos y comprobé que solo afecta a Hurto de semoviente. Su explicación de por qué no promediar `participacion_pct` (cada año tiene un total distinto) es correcta. Detalle: la respuesta empezó con una línea en inglés aunque el prompt estaba en español.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida |
| Objetivo del prompt | Construir el diccionario de datos de los 5 archivos procesados (variable, descripción, tipo en Pandas, tipo estadístico y unidad) e identificar las variables cuyo tipo en Pandas no corresponde a su tipo estadístico |
| Evidencia del resultado | Sección 2 de `notebooks/analytical_report.ipynb` (tabla "Diccionario de datos"); `docs/ai_conversations/momento2_diccionario.md` |

```text
<rol>
Actúa como analista de datos experto en Pandas y estadística descriptiva.
</rol>

<contexto>
Proyecto SENA de análisis descriptivo de delitos en Medellín (2020–2025). Necesito el diccionario de datos de los archivos procesados que usaré en el informe analítico.
Fuentes: Ministerio de Defensa Nacional (serie principal), Alcaldía de Medellín – MEData (casos por comuna, 2020–2023) y Banco Mundial (indicador VC.IHR.PSRC.P5, homicidios intencionales por cada 100.000 habitantes en Colombia).
</contexto>

<estructura_datos>
1. crimes_annual_indicators_2020_2025.csv (42 filas) – Ministerio de Defensa
   anio int64 | conducta str | casos int64 | participacion_pct float64 | variacion_anual_pct float64 | ranking_anio int64

2. crimes_monthly_2020_2025.csv (504 filas) – Ministerio de Defensa
   anio int64 | mes int64 | conducta str | casos int64

3. crimes_daily_2020_2025.csv (11.617 filas) – Ministerio de Defensa
   fecha str | anio int64 | mes int64 | conducta str | casos int64

4. crimes_by_comuna_2020_2023.csv (520 filas) – Alcaldía de Medellín
   anio int64 | conducta str | codigo_comuna float64 | casos int64

5. homicides_context_2020_2025.csv (6 filas) – Ministerio de Defensa y Banco Mundial
   anio int64 | homicidios_medellin int64 | tasa_homicidios_colombia float64
</estructura_datos>

<significado_conocido>
- conducta: tipo de delito. Valores: Hurto a persona, Hurto de moto, Hurto a residencia, Hurto de carro, Extorsión, Homicidio, Hurto de semoviente.
- casos: casos registrados (denunciados) de la conducta en el período de la fila.
- participacion_pct: porcentaje de los casos de la conducta sobre el total de casos del año.
- variacion_anual_pct: cambio porcentual de casos frente al año anterior; vacía en 2020.
- ranking_anio: posición de la conducta dentro del año; 1 = más casos.
- fecha: día del hecho en formato AAAA-MM-DD; el archivo diario no incluye los días con 0 casos.
- codigo_comuna: código de la comuna de Medellín donde ocurrió el hecho.
- homicidios_medellin: homicidios registrados en Medellín en el año (Ministerio de Defensa).
- tasa_homicidios_colombia: homicidios intencionales por cada 100.000 habitantes en Colombia (Banco Mundial).
</significado_conocido>

<instruccion>
1. Construye el diccionario de datos con una fila por variable. Si una variable aparece en varios archivos con el mismo significado, deja una sola fila e indica todos los archivos donde aparece.
2. Clasifica cada variable como nominal, ordinal, discreta o continua, y justifica en pocas palabras las que puedan generar duda.
3. Señala las variables cuyo tipo de dato en Pandas no corresponde a su tipo estadístico y sugiere cómo tratarlas en el análisis sin modificar los archivos.
</instruccion>

<restricciones>
- No inventes significados: usa solo lo que está en <significado_conocido>. Si no puedes deducir la descripción o la unidad, escribe "Por confirmar".
- No incluyas variables que no estén en <estructura_datos>.
- No propongas modificar los archivos de data/processed/.
</restricciones>

<formato>
1. Una tabla Markdown con las columnas: Variable, Archivo(s), Descripción, Tipo de dato en Pandas, Tipo de variable estadística, Unidad.
2. Debajo, una lista con las variables cuyo tipo en Pandas no coincide con su tipo estadístico y cómo tratarlas.
</formato>
```

**Verificación y ajustes:** La IA entregó las 11 variables en una fila cada una y señaló cuatro variables cuyo tipo en Pandas no coincide con su tipo estadístico: `codigo_comuna` (float64, nominal), `fecha` (str, temporal), `ranking_anio` y `mes` (int64, ordinales). Como tiene acceso al repositorio, ejecutó código sobre los archivos reales; repetí las comprobaciones en mi notebook y todo coincidió: 8 nulos en `variacion_anual_pct` (7 de 2020 y Hurto de semoviente 2025), 12 en `codigo_comuna` y 2 en `tasa_homicidios_colombia` (2024–2025); 0 duplicados y 0 casos negativos; las mismas 7 conductas en los 4 archivos; fechas del 2020-01-01 al 2025-12-31 sin errores de conversión; códigos de comuna 1–16 y 50–90 sin decimales. El mínimo de casos del archivo diario es 1, lo que confirma su hallazgo de que faltan los días con 0 casos (3.727 combinaciones día–conducta). Comprobé además que `homicidios_medellin` es igual a la conducta Homicidio del archivo anual en los 6 años. Revisé las clasificaciones y las mantuve, incluyendo `mes` como ordinal (cíclica) y `ranking_anio` como ordinal. Quedaron tres puntos "Por confirmar" (las 12 filas vacías, los códigos 50–90 y el significado de `anio` en comunas), que resolví con el prompt 2. Detalle: la respuesta empezó con una línea en inglés.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Descomposición o encadenamiento, Delimitadores, Autoverificación o crítica, Restricciones, Formato de salida |
| Objetivo del prompt | Confirmar que se aplicaron las acciones de limpieza del diagnóstico de calidad (EV06 en el repositorio) y resolver los puntos "Por confirmar" del diccionario |
| Evidencia del resultado | Sección 2 de `notebooks/analytical_report.ipynb` (celda de corrección y "Verificación de calidad y tratamiento de pendientes"); `docs/ai_conversations/momento2_diccionario.md` |

```text
<instruccion>
Lee reports/data_quality.md y notebooks/data_preparation.ipynb. Para cada problema de calidad que señala el diagnóstico, indica si se aplicó una acción en la preparación y cuál fue.
Después responde estas tres preguntas pendientes de tu diccionario:
1. ¿Las 12 filas vacías de codigo_comuna corresponden a los registros "SIN DATO" del diagnóstico? Muestra la celda o el código de data_preparation.ipynb que lo demuestra.
2. ¿Qué representan los códigos 50, 60, 70, 80 y 90? Responde solo si aparece en los archivos del repositorio; si no aparece, dilo.
3. En el archivo por comuna, ¿anio es el año del hecho o del registro? Responde solo con lo que esté documentado en el repositorio.
</instruccion>

<restricciones>
- No modifiques ningún archivo.
- No inventes: si algo no está documentado en el repositorio, escribe "No documentado".
- Distingue lo que comprobaste ejecutando código de lo que leíste en los archivos.
</restricciones>

<formato>
1. Una tabla con las columnas: Problema del diagnóstico, Acción aplicada en la preparación, Dónde se ve (celda o archivo), Estado (Resuelto / Pendiente).
2. Las respuestas a las tres preguntas, cada una con su evidencia.
3. Una lista final con los problemas que siguen pendientes y deben corregirse antes del análisis.
</formato>
```

**Verificación y ajustes:** La IA revisó 16 problemas del diagnóstico: 13 resueltos en la preparación y 3 pendientes. Confirmó con código que las 12 filas vacías de `codigo_comuna` son las mismas filas "SIN DATO" del archivo original, y señaló que el `assert` de la preparación solo comparaba cantidades, no filas. Corregí y documenté los 3 pendientes en el notebook y verifiqué los resultados: (1) `codigo_comuna` se carga con `dtype={"codigo_comuna": "Int64"}` y queda como Int64 con 12 vacíos; (2) 5.762 de 169.472 casos del archivo por comuna (3,4 %) no tienen comuna y se reportarán como grupo aparte; (3) en el archivo por comuna, 2023 solo cubre de enero a noviembre (37.055 casos frente a 49.580 en 2022), así que no se compara como año completo. Los códigos 50–90 están documentados como corregimientos, pero el repositorio no dice cuál es cada uno; en el informe los llamaré "corregimientos" sin nombres y descarté una lista de nombres que no tenía fuente verificable. El significado oficial de `Fecha_hecho` en MEData no está documentado y quedará como limitación.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Cadena de pensamiento (paso a paso), Restricciones, Formato de salida |
| Objetivo del prompt | Revisar el código de carga y validación, entender qué hace cada bloque e identificar qué no comprueba la validación frente al diccionario de datos |
| Evidencia del resultado | Sección 3 de `notebooks/analytical_report.ipynb` (celda 0 de carpeta de trabajo, carga, validación de forma y tipos, celda 3 de validación de contenido); `docs/ai_conversations/momento3_carga.md` |

```text
<rol>
Actúa como instructor de Python especializado en Pandas y Jupyter Notebook.
</rol>

<contexto>
Proyecto SENA de análisis descriptivo de delitos en Medellín (2020–2025).
El notebook está en notebooks/analytical_report.ipynb y los datos procesados en data/processed/.
El notebook se ejecuta desde la carpeta notebooks/.
Diccionario de datos (tipos esperados después de cargar):
- annual (42 × 6): anio int64, conducta str, casos int64, participacion_pct float64, variacion_anual_pct float64, ranking_anio int64
- monthly (504 × 4): anio int64, mes int64, conducta str, casos int64
- daily (11.617 × 5): fecha datetime64, anio int64, mes int64, conducta str, casos int64
- comunas (520 × 4): anio int64, conducta str, codigo_comuna Int64 (12 vacíos), casos int64
- context (6 × 3): anio int64, homicidios_medellin int64, tasa_homicidios_colombia float64 (vacía en 2024 y 2025)
</contexto>

<codigo>
# Celda 1: carga
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

DATA = Path("../data/processed")
FIGURES = Path("../reports/figures")
FIGURES.mkdir(parents=True, exist_ok=True)

annual = pd.read_csv(DATA / "crimes_annual_indicators_2020_2025.csv")
monthly = pd.read_csv(DATA / "crimes_monthly_2020_2025.csv")
daily = pd.read_csv(DATA / "crimes_daily_2020_2025.csv", parse_dates=["fecha"])
comunas = pd.read_csv(DATA / "crimes_by_comuna_2020_2023.csv", dtype={"codigo_comuna": "Int64"})
context = pd.read_csv(DATA / "homicides_context_2020_2025.csv")

datos = {"annual": annual, "monthly": monthly, "daily": daily,
         "comunas": comunas, "context": context}
print("Archivos cargados:", list(datos))

# Celda 2: validación
esperado = {
    "annual":  ((42, 6),    {"anio": "int64", "conducta": "str", "casos": "int64",
                             "participacion_pct": "float64", "variacion_anual_pct": "float64",
                             "ranking_anio": "int64"}),
    "monthly": ((504, 4),   {"anio": "int64", "mes": "int64", "conducta": "str", "casos": "int64"}),
    "daily":   ((11617, 5), {"fecha": "datetime64", "anio": "int64", "mes": "int64",
                             "conducta": "str", "casos": "int64"}),
    "comunas": ((520, 4),   {"anio": "int64", "conducta": "str", "codigo_comuna": "Int64", "casos": "int64"}),
    "context": ((6, 3),     {"anio": "int64", "homicidios_medellin": "int64",
                             "tasa_homicidios_colombia": "float64"}),
}

for nombre, (forma, tipos) in esperado.items():
    d = datos[nombre]
    reales = {col: str(t) for col, t in d.dtypes.items()}
    ok_forma = d.shape == forma
    ok_columnas = list(reales) == list(tipos)
    ok_tipos = ok_columnas and all(reales[c].startswith(t) for c, t in tipos.items())
    print(f"{nombre:8} | shape {d.shape}: {'OK' if ok_forma else 'NO COINCIDE'} "
          f"| columnas y tipos: {'OK' if ok_tipos else 'NO COINCIDE -> ' + str(reales)}")
</codigo>

<resultado_obtenido>
Archivos cargados: ['annual', 'monthly', 'daily', 'comunas', 'context']
annual   | shape (42, 6): OK | columnas y tipos: OK
monthly  | shape (504, 4): OK | columnas y tipos: OK
daily    | shape (11617, 5): OK | columnas y tipos: OK
comunas  | shape (520, 4): OK | columnas y tipos: OK
context  | shape (6, 3): OK | columnas y tipos: OK
</resultado_obtenido>

<instruccion>
1. Explica paso a paso, en lenguaje sencillo, qué hace cada bloque del código.
2. Revisa si la validación realmente comprueba lo que dice el diccionario. Señala qué cosas importantes NO comprueba.
3. Indica qué podría fallar si el notebook se ejecuta desde otra carpeta y cómo lo detectaría.
4. Si propones mejoras, entrégalas como código adicional, sin cambiar la lógica de la carga.
</instruccion>

<restricciones>
- Usa solo Pandas, pathlib y las librerías que ya importa el código.
- Usa rutas relativas; no rutas absolutas.
- No modifiques los archivos de data/processed/ ni la estructura del proyecto.
- No inventes resultados: yo ejecutaré el código.
</restricciones>

<formato>
1. Explicación por bloques (máximo 8 viñetas).
2. Tabla con las columnas: Qué comprueba la validación, Qué no comprueba, Riesgo.
3. Código adicional comentado, si propones mejoras.
</formato>
```

**Verificación y ajustes:** Antes del prompt ejecuté la carga y la validación: los 5 archivos dieron OK en forma, columnas y tipos, e `info()` confirmó `fecha` como `datetime64[us]`, `codigo_comuna` como `Int64` con 508 no nulos de 520 y la tasa nacional con 4 no nulos de 6. La IA explicó cada bloque y encontró riesgos reales que mi validación no cubría: conductas mal escritas, valores fuera de rango, claves repetidas, totales distintos entre archivos, que la validación solo imprime y no detiene el notebook, y que `mkdir` crearía una carpeta fuera del proyecto si se ejecuta desde otra carpeta. Adopté sus dos celdas adicionales sin cambiar la carga: la celda 0 confirmó la carpeta de trabajo (`C:\Users\panes\criminalidad-medellin\notebooks`) y la celda 3 dio "Validación de contenido: OK" con 208.675 casos iguales en `annual`, `monthly` y `daily`, la misma cifra de los momentos 1 y 2. La IA aclaró que no probó si la celda 3 detecta errores reales, así que lo probé yo: en una copia de `annual` cambié una conducta por "Extorsion" (sin tilde) y la comparación de conductas devolvió `{'Extorsion'}`; después borré esa celda de prueba. La IA también detectó que matplotlib y seaborn no estaban en `requirements.txt`, lo que resolví en el apartado 11. Ejecutó un script de prueba en una carpeta temporal fuera del proyecto y no modificó el notebook ni los datos.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Zero-shot |
| Objetivo del prompt | Obtener el código para calcular la media de la columna `casos` sin dar contexto, para compararlo con un prompt estructurado |
| Evidencia del resultado | `docs/ai_conversations/momento1_zero_shot.md`; celda de práctica en `notebooks/analytical_report.ipynb` |

```text
Escribe código en Python con Pandas para calcular la media de la columna casos de un DataFrame llamado df.
```

**Verificación y ajustes:** Ejecuté el prompt en una conversación nueva, sin archivos adjuntos; un primer intento con el PDF de EV09 adjunto lo descarté porque la IA usó contexto que el prompt no le dio. El código `df["casos"].mean()` funcionó y dio 4968,45, igual a mi cálculo en `notebooks/analytical_report.ipynb`. La respuesta no comprueba que la columna exista, no calcula la mediana ni explica cada línea. Además supuso, sin que se lo dijera, que `casos` podía venir como texto, y sugirió sobrescribir `df["casos"]` con `pd.to_numeric()`. No lo apliqué, porque `df.dtypes` confirma que `casos` es int64. La nota sobre `skipna=False` es correcta según la documentación de pandas.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida |
| Objetivo del prompt | Mejorar el prompt 1 con rol, columnas reales y sus tipos, restricciones y formato, y comparar la calidad de la respuesta |
| Evidencia del resultado | `docs/ai_conversations/momento1_zero_shot.md`; celda de práctica en `notebooks/analytical_report.ipynb` |

```text
<rol>
Eres un instructor senior de Python especializado en Pandas.
Tu audiencia es una aprendiz del SENA que está aprendiendo análisis de datos.
</rol>

<contexto>
Proyecto: análisis de los delitos más frecuentes en Medellín entre 2020 y 2025.
Fuente: Ministerio de Defensa Nacional.
El DataFrame df se cargó desde data/processed/crimes_annual_indicators_2020_2025.csv.
</contexto>

<entrada>
Columnas y tipos de df:
- anio: int64
- conducta: object (texto)
- casos: int64
- participacion_pct: float64
- variacion_anual_pct: float64 (vacía en 2020)
- ranking_anio: int64
</entrada>

<instruccion>
Escribe el código para calcular la media de la columna casos.
1. Verifica que la columna casos exista en df.
2. Calcula la media.
3. Calcula la mediana.
4. Explica por qué la media y la mediana pueden ser diferentes.
</instruccion>

<restricciones>
- Usa solo Pandas.
- No modifiques df.
- No inventes resultados numéricos: yo ejecutaré el código.
</restricciones>

<formato>
1. Un bloque de código Python comentado.
2. Una lista numerada con la explicación de cada línea, máximo 6 elementos.
</formato>
```

**Verificación y ajustes:** Lo ejecuté en la misma conversación del prompt 1; el prompt incluye todo su contexto, así que no depende de la respuesta anterior. Ejecuté el código sin cambios: la media (4968,45) y la mediana (990,5) coinciden con mi cálculo directo, y `df.shape` confirmó 42 filas y 6 columnas. Cumplió todas las instrucciones: comprobó la columna, usó solo Pandas, no modificó `df`, no inventó cifras y explicó cada línea en 6 puntos. Confirmé su interpretación con mis datos: la media es unas 5 veces la mediana, lo que indica una asimetría positiva fuerte; pocas combinaciones de conducta y año concentran muchos casos. Como esta media mezcla delitos con volúmenes muy distintos, no la usaré como resultado del informe. Ajustes: (1) en mi prompt escribí que `conducta` era `object`, pero `df.dtypes` muestra `str` porque uso pandas 3; lo corregí en el diccionario de datos. (2) En el informe escribiré las cifras con formato en español (4.968,45), no con el formato inglés del `print`. Comparado con el prompt 1, agregar rol, contexto, delimitadores y restricciones produjo código validado y explicado, sin suposiciones.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida, Cadena de pensamiento (paso a paso) |
| Objetivo del prompt | Obtener el código del análisis univariado de `conducta` (frecuencias) y de los casos mensuales por conducta (tendencia central, dispersión, cuartiles y coeficiente de variación), con una figura por variable |
| Evidencia del resultado | Sección 4 de `notebooks/analytical_report.ipynb`; `reports/figures/crimes_total_by_type_2020_2025.png` y `reports/figures/monthly_cases_boxplot_by_type_2020_2025.png`; `docs/ai_conversations/momento4_univariado.md` |

```text
<rol>
Actúa como analista de datos senior y tutor de estadística descriptiva con Pandas y Matplotlib. Explicas de forma sencilla para una aprendiz del SENA.
</rol>

<contexto>
Proyecto SENA de análisis descriptivo de delitos en Medellín (2020–2025), fuente Ministerio de Defensa Nacional.
Pregunta analítica: ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?
Estoy en el análisis univariado del notebook notebooks/analytical_report.ipynb. Los datos ya están cargados en estas variables:
- annual (42 × 6): anio int64, conducta str, casos int64, participacion_pct float64, variacion_anual_pct float64, ranking_anio int64. Una fila por año y conducta.
- monthly (504 × 4): anio int64, mes int64, conducta str, casos int64. Una fila por año, mes y conducta (72 meses × 7 conductas, ya incluye los meses con 0 casos).
- FIGURES = Path("../reports/figures"), carpeta donde se guardan las figuras.
Conductas: Hurto a persona, Hurto de moto, Hurto a residencia, Hurto de carro, Extorsión, Homicidio, Hurto de semoviente.
</contexto>

<instruccion>
Escribe el código del análisis univariado en celdas separadas:

1. Variable cualitativa conducta:
   a. Frecuencia absoluta y relativa (%) de casos por conducta en 2020–2025, sumando la columna casos de annual.
   b. Explica por qué en annual no sirve value_counts() para contar casos, y muestra dónde sí sirve value_counts() y value_counts(normalize=True) como comprobación de la estructura.
   c. Una gráfica adecuada para esta variable.

2. Variable cuantitativa casos mensuales (monthly), calculada por conducta:
   a. Media, mediana, desviación estándar, mínimo, máximo, rango, Q1, Q3 y rango intercuartílico.
   b. El coeficiente de variación (desviación / media) para comparar la dispersión entre conductas con volúmenes distintos.
   c. Una gráfica adecuada para ver la distribución de los casos mensuales. Ten en cuenta que Hurto a persona tiene muchísimos más casos que las demás conductas.

3. Para cada gráfica: título, ejes con etiqueta y unidad en español, leyenda si aplica, y plt.savefig() en FIGURES con nombre de archivo en inglés.

4. Después de cada bloque de código, explica paso a paso qué debo observar en la salida para interpretarla. No escribas la interpretación con cifras: yo te pasaré los resultados.
</instruccion>

<restricciones>
- Usa solo pandas, matplotlib y, si es necesario, seaborn. No uses bucles for para los cálculos estadísticos: usa groupby y agg.
- No modifiques annual ni monthly: usa copias o resultados nuevos.
- No inventes cifras ni resultados: yo ejecutaré el código.
- No modifiques ningún archivo del proyecto: entrégame el código para que yo lo pegue en el notebook.
- No uses el archivo diario ni el de comunas.
</restricciones>

<formato>
Para cada celda: un título corto, el bloque de código comentado y, debajo, una lista de máximo 5 viñetas con qué observar en la salida.
Al final, una tabla con las figuras propuestas: Nombre del archivo, Tipo de gráfica, Variable, Por qué ese tipo de gráfica.
</formato>
```

**Verificación y ajustes:** La IA entregó el código en celdas separadas (tabla de frecuencias, uso de `value_counts()`, figura de barras, medidas por conducta, coeficiente de variación y figura de cajas) y una tabla con las figuras propuestas. Revisé el código antes de ejecutarlo: solo usa columnas existentes, no modifica `annual` ni `monthly` y no usa bucles `for` en los cálculos. Quité una línea sin uso (`for_ejes = None`) que la propia IA reconoció como error, y agregué `describe()`, que pide la guía, como comprobación: sus valores coinciden con la tabla de `agg()`. Todo se ejecutó sin errores: el total es de 208.675 casos, igual al de los momentos anteriores; el total anual coincide con el mensual (`True`); las frecuencias relativas suman 100 %, y `value_counts()` confirmó 6 filas por conducta en `annual`, 72 en `monthly` y 84 por año. Ajusté la etiqueta de la figura 1, que con un decimal mostraba Hurto de semoviente como "0,0 %"; con dos decimales queda "0,01 %". La guía de lectura de la IA anticipaba que una media mayor que la mediana indica meses altos, pero en Hurto a persona y Hurto de moto la media es menor que la mediana (2.121,49 frente a 2.169,5; 459,61 frente a 476,5) por meses bajos, así que las interpretaciones se basan en mis cifras y no en lo que anticipaba la IA. Redacté las interpretaciones con apoyo de un asistente de IA a partir de mis resultados y revisé cada cifra contra las salidas del notebook. Agregué una celda que identifica los meses atípicos con la misma regla del diagrama de caja (1,5 × RIC): abril de 2020 en Hurto a persona (501) y Hurto de carro (21), diciembre de 2020 en Extorsión (154) y diciembre de 2025 en Hurto de moto (156).

---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Descomposición o encadenamiento, Restricciones, Formato de salida, Cadena de pensamiento (paso a paso) |
| Objetivo del prompt | Obtener las tablas que responden las subpreguntas 2 a 5, la correlación entre los casos mensuales de las conductas y el análisis por comunas, como primera parte de una tarea dividida en pasos (las figuras se pidieron después) |
| Evidencia del resultado | Sección 5 (5.1 a 5.6) de `notebooks/analytical_report.ipynb`; `docs/ai_conversations/momento5_bivariado.md` |

```text
<rol>
Actúa como analista de datos senior especializado en Pandas y estadística descriptiva. Explicas de forma sencilla para una aprendiz del SENA.
</rol>

<contexto>
Proyecto SENA de análisis descriptivo de delitos en Medellín (2020–2025).
Pregunta analítica: ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?
La subpregunta 1 (qué delitos tienen más casos) ya está respondida en el análisis univariado.
Estoy en el análisis bivariado de notebooks/analytical_report.ipynb. Estas variables ya están cargadas:
- annual (42 × 6), fuente Ministerio de Defensa: anio, conducta, casos, participacion_pct, variacion_anual_pct (vacía en 2020 y en Hurto de semoviente 2025), ranking_anio. Una fila por año y conducta.
- monthly (504 × 4), fuente Ministerio de Defensa: anio, mes, conducta, casos. 72 meses × 7 conductas, incluye los meses con 0 casos.
- comunas (520 × 4), fuente Alcaldía de Medellín (MEData): anio, conducta, codigo_comuna (Int64; 1–16 comunas, 50–90 corregimientos, 12 vacíos = "SIN DATO", 5.762 casos), casos. Años 2020–2023, pero 2023 solo tiene enero a noviembre.
Conductas: Hurto a persona, Hurto de moto, Hurto a residencia, Hurto de carro, Extorsión, Homicidio, Hurto de semoviente.
Meses atípicos ya identificados (regla 1,5 × RIC): abril de 2020 en Hurto a persona y Hurto de carro, diciembre de 2020 en Extorsión y diciembre de 2025 en Hurto de moto.
</contexto>

<subpreguntas>
2. ¿Se mantiene cada año el mismo orden de los delitos con más casos?
3. ¿Cómo cambió el número de casos de cada delito entre 2020 y 2025?
4. ¿En qué años hubo los mayores aumentos o caídas de cada delito? Criterio: si el año anterior tuvo menos de 30 casos, esa variación se marca como "base baja" y no se interpreta.
5. Dentro de cada año, ¿los casos se reparten de forma pareja entre los meses o hay meses con picos?
</subpreguntas>

<instruccion>
Esta es la primera parte de una tarea dividida en pasos: ahora solo quiero las TABLAS y los cálculos. Las figuras las pediré después.
Escribe el código en celdas separadas, una por análisis:
1. Subpregunta 2: tabla de ranking por conducta y año, y una forma de saber qué conductas cambiaron de puesto.
2. Subpregunta 3: tabla de casos por conducta y año, y el cambio absoluto y porcentual entre 2020 y 2025 de cada conducta.
3. Subpregunta 4: tabla de variación anual por conducta y año, con las celdas de base baja marcadas, y el año de mayor aumento y de mayor caída de cada conducta (sin contar base baja).
4. Subpregunta 5: casos por mes del año (enero a diciembre) para cada conducta, usando el promedio de los 6 años, para ver si hay meses que se repiten como altos o bajos.
5. Relación entre dos variables cuantitativas: matriz de correlación de los casos mensuales entre conductas. Indica qué método usar (Pearson o Spearman) y por qué, teniendo en cuenta los meses atípicos.
6. Análisis por segmentos (comunas): total de casos por comuna o corregimiento en 2020–2022 (años completos), con el grupo "Sin dato" aparte y su porcentaje, y las 10 zonas con más casos.
Después de cada celda, explica paso a paso qué debo observar en la salida.
</instruccion>

<restricciones>
- Usa solo pandas. Usa groupby, agg o pivot_table.
- No modifiques annual, monthly ni comunas: crea resultados nuevos.
- No mezcles datos del Ministerio de Defensa con datos de la Alcaldía en una misma tabla.
- No uses 2023 en el análisis por comunas, porque está incompleto.
- No afirmes causas: el análisis es descriptivo. Una correlación no indica que una conducta cause la otra.
- No inventes cifras: yo ejecutaré el código.
- No modifiques ningún archivo: entrégame el código para pegarlo en el notebook.
</restricciones>

<formato>
Para cada celda: un título corto, el bloque de código comentado y, debajo, una lista de máximo 5 viñetas con qué observar en la salida.
</formato>
```

**Verificación y ajustes:** Revisé el código antes de ejecutarlo: usa solo pandas con `groupby`, `agg` o `pivot_table`, no modifica `annual`, `monthly` ni `comunas`, no mezcla fuentes y excluye 2023 en el análisis por comunas. La IA agregó comprobaciones propias que confirmé al ejecutar: `ranking_anio` coincide con un ranking calculado desde los casos y no hay empates (`True` y `True`); la variación anual recalculada difiere como máximo 0,047 puntos de `variacion_anual_pct`, por el redondeo del archivo; la tabla mensual es de 72 × 7, y en comunas hay 21 zonas y la suma de zonas más "Sin dato" es igual al total (`True`). Recomendó Spearman por los meses atípicos y calculó Pearson para comparar; las diferencias de hasta 0,15 en los pares con Hurto de moto y Hurto de carro confirmaron que los extremos influyen. Por su cuenta aplicó el criterio de base baja también al cambio 2020 → 2025; lo acepté por coherencia, y solo afecta a Hurto de semoviente. Al revisar las salidas encontré que 2020 fue el año con menos casos en Hurto a persona, Hurto de moto y Extorsión, así que contrasté el cambio con 2021 (Hurto a persona: +40,2 % frente a 2020, pero +5,2 % frente a 2021) para no exagerar los aumentos. También encontré que en 2020–2022 solo 137 casos (0,10 %) no tienen comuna, así que casi todos los 5.762 casos sin comuna son de 2023. Las 6 celdas se ejecutaron sin errores. Redacté las interpretaciones con apoyo de un asistente de IA a partir de mis resultados y revisé cada cifra contra las salidas del notebook.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Generación de alternativas, Restricciones, Formato de salida |
| Objetivo del prompt | Comparar 2 o 3 alternativas de gráfica para cada una de las 4 figuras del análisis bivariado y obtener el código de la recomendada |
| Evidencia del resultado | Sección 5.7 de `notebooks/analytical_report.ipynb`; figuras 3 a 6 en `reports/figures/`; `docs/ai_conversations/momento5_bivariado.md` |

```text
<rol>
Actúa como analista de datos experto en visualización con Matplotlib y Seaborn. Explicas de forma sencilla para una aprendiz del SENA.
</rol>

<contexto>
Proyecto SENA de análisis descriptivo de delitos en Medellín (2020–2025). Estoy en la sección 5 (análisis bivariado) de notebooks/analytical_report.ipynb y necesito las figuras.
Ya tengo dos figuras con este estilo, que las nuevas deben mantener: color principal "#2F6EBA", título y ejes en español, unidad en el eje, sin bordes superior y derecho, cuadrícula gris clara, nota "Fuente: ..." abajo a la izquierda y plt.savefig(FIGURES / "nombre_en_ingles.png", dpi=150, bbox_inches="tight").
Variables ya calculadas en el notebook:
- casos_anio: tabla conducta × año (2020–2025) con los casos (fuente Ministerio de Defensa). Hurto a persona tiene entre 17.776 y 32.439 casos por año; las demás conductas entre 0 y 6.522.
- var: filas por conducta y año (2021–2025) con las columnas variacion_anual_pct, casos_anterior, cambio_abs y base_baja (True cuando el año anterior tuvo menos de 30 casos; solo ocurre en Hurto de semoviente).
- casos_mes: tabla de 72 meses (índice anio, mes) × 7 conductas con los casos mensuales.
- corr_spearman: matriz de correlación de Spearman de casos_mes.
- zonas: total de casos 2020–2022 por codigo_comuna (21 zonas), con las columnas casos, tipo ("Comuna" o "Corregimiento") y pct_del_total (fuente MEData, Alcaldía). Hay además 137 casos sin comuna (0,10 %).
- FIGURES: carpeta reports/figures.
</contexto>

<instruccion>
Necesito 4 figuras nuevas. Para cada una:
1. Propón 2 o 3 alternativas de gráfica, con una ventaja y una desventaja de cada una.
2. Recomienda una y explica por qué.
3. Escribe el código completo de la alternativa recomendada.

Las 4 figuras:
a. Evolución de los casos por conducta entre 2020 y 2025 (usa casos_anio). Debe verse bien aunque Hurto a persona tenga muchos más casos que las demás.
b. Variación anual (%) por conducta y año (usa var). Las celdas con base_baja deben verse distintas y no interpretarse como un valor.
c. Relación entre los casos mensuales de Hurto a persona y Hurto de moto (usa casos_mes), mostrando en la figura el coeficiente de Spearman calculado con corr_spearman, no escrito a mano.
d. Casos por comuna y corregimiento en 2020–2022 (usa zonas), diferenciando comunas de corregimientos.
</instruccion>

<restricciones>
- Usa solo pandas, matplotlib y seaborn.
- No modifiques casos_anio, var, casos_mes, corr_spearman ni zonas.
- Los números que aparezcan en las figuras deben salir de las variables, nunca escritos a mano.
- Usa formato colombiano en las etiquetas numéricas: punto de miles y coma decimal.
- No pongas en las figuras textos que afirmen causas.
- No mezcles en una figura datos del Ministerio de Defensa con datos de MEData.
- No modifiques ningún archivo: entrégame el código para pegarlo en el notebook.
</restricciones>

<formato>
Para cada figura (a, b, c, d):
1. Una tabla con las columnas: Alternativa, Ventaja, Desventaja.
2. La recomendación en 2 o 3 líneas.
3. El código comentado.
4. Una lista de máximo 4 viñetas con qué observar en la figura.
Al final, una tabla con las 4 figuras: Nombre del archivo, Tipo de gráfica, Subpregunta que responde.
</formato>
```

**Verificación y ajustes:** Para cada figura la IA propuso 2 o 3 alternativas con su ventaja y su desventaja. Acepté sus 4 recomendaciones: un panel de líneas por conducta (descartó la escala logarítmica porque Hurto de semoviente tuvo 0 casos en 2024), un mapa de calor centrado en 0 % con la base baja en gris rayado, una dispersión con un color por año (descartó el doble eje vertical por engañoso) y barras horizontales que distinguen comunas y corregimientos. Revisé el código: todos los números de las figuras salen de las variables (ρ, porcentajes, años y el umbral de 30), usa formato colombiano, no mezcla fuentes y las notas aclaran que la correlación no es causa y que los totales no están ajustados por población. El notebook se ejecutó sin errores y quedaron 6 figuras de 5 tipos en `reports/figures/`. Revisé cada imagen: las figuras 3, 4 y 6 se leen bien, pero en la figura 5 los 6 tonos de azul no se distinguían, la leyenda tapaba parte del área de datos y los meses atípicos no estaban identificados, lo que corregí con el prompt 2. La IA afirmó haber comprobado con un validador que el azul y el naranja de la figura 6 se distinguen con daltonismo; no pude verificarlo, pero cada barra lleva su valor escrito, así que el color no es la única forma de leerla.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Refinamiento iterativo, Contexto estructurado, Delimitadores, Restricciones |
| Objetivo del prompt | Corregir la figura 5: colores distinguibles por año, leyenda fuera del área de datos y meses atípicos identificados |
| Evidencia del resultado | Figura 5 (`reports/figures/monthly_person_vs_motorcycle_theft_scatter_2020_2025.png`) en la sección 5.7 de `notebooks/analytical_report.ipynb`; `docs/ai_conversations/momento5_bivariado.md` |

```text
<contexto>
Revisé la figura c (monthly_person_vs_motorcycle_theft_scatter_2020_2025.png) en el notebook y tiene tres problemas:
1. Los 6 tonos de azul de la paleta "Blues" casi no se distinguen: no se puede saber si un punto es de 2022, 2023 o 2024.
2. La leyenda "Año" quedó dentro del área de datos, abajo a la derecha, muy cerca de algunos puntos.
3. Los dos meses atípicos que se ven separados del resto (abril de 2020 en Hurto a persona y diciembre de 2025 en Hurto de moto) no están identificados.
</contexto>

<instruccion>
1. Corrige la figura c:
   a. Usa una paleta secuencial con más contraste entre años, que también se distinga con daltonismo. Explica en una línea por qué la elegiste.
   b. Mueve la leyenda fuera del área de datos, a la derecha.
   c. Agrega una etiqueta corta junto a los dos meses atípicos (por ejemplo "abr-2020" y "dic-2025"). Identifícalos con código a partir de casos_mes (el mínimo de cada conducta), no escribiendo las coordenadas a mano.
   d. Mantén todo lo demás: el recuadro con el ρ de Spearman tomado de corr_spearman, los títulos, los ejes, el formato colombiano, la nota de fuente y el nombre del archivo.
2. Reemplaza en notebooks/analytical_report.ipynb SOLO la celda de código de la figura c (la que empieza con x_col, y_col = "Hurto a persona", "Hurto de moto") por el código corregido. JupyterLab está cerrado.
3. Ejecuta el notebook completo desde cero:
   .venv\Scripts\jupyter.exe nbconvert --to notebook --execute --inplace notebooks/analytical_report.ipynb
   Confirma que no hay celdas con error y que las celdas de código están numeradas en orden desde 1.
4. Muéstrame el código nuevo de la celda, explicando qué cambió en cada parte, y la salida de git status.
</instruccion>

<restricciones>
- No cambies ninguna otra celda ni ningún otro archivo.
- No modifiques casos_mes ni corr_spearman.
- No escribas números a mano en la figura: todo debe salir de las variables.
- No hagas git add, commit ni push.
- Si algo falla, detente, muéstrame el error completo y no intentes otra solución sin preguntarme.
</restricciones>
```

**Verificación y ajustes:** La IA cambió la paleta a viridis, puso un borde gris a los puntos para que el amarillo de 2025 se vea sobre el fondo blanco, movió la leyenda a la derecha, fuera del área de datos, y agregó las etiquetas "abr-2020" y "dic-2025" calculadas con `idxmin()` sobre `casos_mes`. Revisé la imagen nueva: los años se distinguen mucho mejor, aunque dos años seguidos se parecen un poco, como advirtió la misma IA; la leyenda ya no tapa puntos, y las dos etiquetas coinciden con los meses atípicos del Momento 4 (501 casos de Hurto a persona en abril de 2020 y 156 de Hurto de moto en diciembre de 2025). Solo cambió la celda de la figura 5; el notebook se ejecutó completo sin errores, con las 29 celdas de código numeradas en orden.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Few-shot, Restricciones, Formato de salida |
| Objetivo del prompt | Redactar las respuestas a las subpreguntas, la respuesta a la pregunta analítica, los hallazgos (siguiendo un hallazgo de ejemplo), las recomendaciones y las limitaciones, usando solo mis resultados reales |
| Evidencia del resultado | Sección 6 de `notebooks/analytical_report.ipynb`; `docs/ai_conversations/momento6_hallazgos.md` |

```text
<rol>
Actúa como analista de datos senior que redacta informes para tomadores de decisiones públicas. Escribes en lenguaje académico claro y sencillo.
</rol>

<contexto>
Proyecto SENA de análisis DESCRIPTIVO de delitos en Medellín (2020–2025).
Pregunta analítica: ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?
Subpreguntas:
1. ¿Qué delitos tuvieron más casos en total y qué porcentaje del total representa cada uno?
2. ¿Se mantiene cada año el mismo orden de los delitos con más casos?
3. ¿Cómo cambió el número de casos de cada delito entre 2020 y 2025?
4. ¿En qué años hubo los mayores aumentos o caídas de cada delito?
5. Dentro de cada año, ¿los casos se reparten de forma pareja entre los meses o hay meses con picos?
Fuente principal: Ministerio de Defensa Nacional (casos registrados, 2020–2025). Fuente complementaria: MEData, Alcaldía de Medellín (casos por comuna, 2020–2022). Las fuentes no se mezclan.
</contexto>

<resultados>
Totales 2020–2025 (Ministerio de Defensa): 208.675 casos. Hurto a persona 152.747 (73,20 %); Hurto de moto 33.092 (15,86 %); Hurto a residencia 9.986 (4,79 %); Hurto de carro 5.906 (2,83 %); Extorsión 4.804 (2,30 %); Homicidio 2.116 (1,01 %); Hurto de semoviente 24 (0,01 %). Hurto a persona y Hurto de moto suman el 89,06 %.
Ranking anual: los puestos 1 a 3 (Hurto a persona, Hurto de moto, Hurto a residencia), el 6 (Homicidio) y el 7 (Hurto de semoviente) no cambiaron en ningún año. Único cambio: en 2025 Extorsión pasó del 5.º al 4.º puesto (972 casos) y Hurto de carro del 4.º al 5.º (926).
Total anual de las 7 conductas: 2020: 25.692; 2021: 32.071; 2022: 38.405; 2023: 43.059 (máximo); 2024: 35.683; 2025: 33.765. 2025 quedó 31,4 % por encima de 2020 y 21,6 % por debajo de 2023.
Casos por año: Hurto a persona 17.776 / 23.703 / 28.733 / 32.439 / 25.172 / 24.924. Hurto de moto 4.274 / 4.780 / 5.949 / 6.493 / 6.522 / 5.074. Hurto a residencia 1.703 / 1.665 / 1.679 / 1.771 / 1.634 / 1.534. Extorsión 634 / 636 / 671 / 941 / 950 / 972. Hurto de carro 930 / 891 / 1.009 / 1.054 / 1.096 / 926. Homicidio 366 / 391 / 358 / 359 / 309 / 333. Hurto de semoviente 9 / 5 / 6 / 2 / 0 / 2.
Cambio 2020 → 2025: Hurto a persona +40,2 % (+7.148); Hurto de moto +18,7 % (+800); Extorsión +53,3 % (+338); Hurto de carro −0,4 % (−4); Hurto a residencia −9,9 % (−169); Homicidio −9,0 % (−33); Hurto de semoviente: base baja, no se interpreta. 2020 fue el año con menos casos en Hurto a persona, Hurto de moto y Extorsión; frente a 2021, Hurto a persona en 2025 aumentó solo 5,2 %.
Variación anual: mayores aumentos entre 2021 y 2023 (Hurto a persona +33,3 % en 2021; Hurto de moto +24,5 % en 2022; Hurto de carro +13,2 % en 2022; Extorsión +40,2 % en 2023). Mayores caídas en 2024 y 2025 (Hurto a persona −22,4 % en 2024; Homicidio −13,9 % y Hurto a residencia −7,7 % en 2024; Hurto de moto −22,2 % y Hurto de carro −15,5 % en 2025). Extorsión no tuvo ninguna caída anual (mínimo +0,3 % en 2021). Hurto de semoviente: todas sus variaciones son base baja (año anterior con menos de 30 casos).
Casos mensuales: el mes pico concentra entre el 9 % y el 14 % de los casos del año en la mayoría de las conductas (reparto parejo = 8,3 %). Extorsión tiene un índice mensual que sube de enero (67,4) a diciembre (145,4) y meses pico de 24,3 % (2020) y 19,5 % (2022), posiblemente influido por su crecimiento entre años. Abril de 2020 fue el mes con menos casos en 6 de las 7 conductas. Diciembre fue el mes con menos casos de Hurto de moto en 2023–2025 y de Hurto de carro y Hurto a residencia en 2024–2025.
Meses atípicos (regla 1,5 × RIC): abril de 2020 en Hurto a persona (501) y Hurto de carro (21); diciembre de 2020 en Extorsión (154); diciembre de 2025 en Hurto de moto (156).
Medidas de casos mensuales: Hurto a persona media 2.121,49, mediana 2.169,5; Hurto de moto media 459,61, mediana 476,5. Coeficiente de variación más alto (sin Hurto de semoviente): Extorsión 43,82 %; más bajo: Hurto a residencia 17,99 %.
Correlación de Spearman entre casos mensuales: Hurto a persona–Hurto de moto 0,49; Hurto de carro–Hurto de moto 0,39; Extorsión–Hurto a persona 0,35; los demás pares por debajo de 0,3; Homicidio entre −0,15 y 0,13 con todas. Parte de la correlación se debe a que varias conductas subieron juntas entre 2020 y 2023.
Comunas (MEData, 2020–2022): 132.417 casos; 137 sin comuna (0,10 %). Comunas 95,87 %, corregimientos 4,02 %. Comuna 10: 30.585 casos (23,10 %); las comunas 10, 11, 14 y 16 suman el 53,03 %. En la comuna 10, Hurto a persona es el 89,9 % de sus casos.
Calidad y limitaciones conocidas: los datos son casos denunciados (hay subregistro). Las cifras del Ministerio y de la Alcaldía no coinciden (en Hurto a residencia 2020 el Ministerio registra 58,6 % menos casos). El archivo por comuna llega solo a noviembre de 2023 y casi todos sus 5.762 casos sin comuna son de 2023. No hay datos de población, así que no se calcularon tasas. La tasa nacional de homicidios del Banco Mundial llega solo a 2023. Los datos del Ministerio se descargaron el 2 de diciembre de 2026.
</resultados>

<ejemplo>
**Hallazgo 1. Dos delitos concentran casi 9 de cada 10 casos registrados.**
- **Qué se encontró:** Hurto a persona y Hurto de moto suman el 89,06 % de los casos registrados entre 2020 y 2025.
- **Evidencia:** 152.747 casos de Hurto a persona (73,20 %) y 33.092 de Hurto de moto (15,86 %), de un total de 208.675 (tabla de frecuencias de la sección 4.1 y figura 1).
- **Qué implica:** los cambios en estas dos conductas definen casi por completo la evolución del total de casos registrados en Medellín, así que cualquier lectura del total debe empezar por ellas.
</ejemplo>

<instruccion>
Redacta, en Markdown, la sección "6. Hallazgos, respuesta a la pregunta y recomendaciones" del notebook, con estas partes:
6.1 Respuestas a las subpreguntas: una respuesta de 1 a 3 frases por cada una de las 5 subpreguntas, con cifras.
6.2 Respuesta a la pregunta analítica: un solo párrafo que responda las dos partes de la pregunta (cuáles delitos y cómo variaron), con valores, porcentajes y comparaciones.
6.3 Hallazgos clave: entre 3 y 5 hallazgos en total, con el mismo formato exacto del <ejemplo> (puedes conservar el hallazgo 1 del ejemplo y redactar los demás).
6.4 Recomendaciones: al menos 3. Cada una debe indicar de qué hallazgo se deriva. Como el análisis es descriptivo, las recomendaciones deben tratar sobre cómo usar esta información, cómo hacer seguimiento a los datos o cómo mejorar el análisis; no propongas políticas o acciones para reducir delitos como si los datos demostraran su efecto.
6.5 Limitaciones y próximos pasos: lista de limitaciones (cobertura, período, calidad de los datos, sesgos, variables faltantes) y al menos 3 próximos pasos.
</instruccion>

<restricciones>
- Usa solo las cifras que aparecen en <resultados>. No calcules cifras nuevas ni inventes ninguna.
- No afirmes causas: los datos muestran cambios y asociaciones, no explican por qué ocurrieron. Si mencionas un posible contexto, preséntalo como hipótesis.
- No digas que la criminalidad aumentó o disminuyó: habla de casos registrados.
- No mezcles en una misma comparación cifras del Ministerio de Defensa con cifras de MEData.
- Distingue los resultados de las interpretaciones.
- No modifiques ningún archivo: entrégame el texto para pegarlo en el notebook.
</restricciones>

<formato>
Markdown con encabezados "## 6. Hallazgos, respuesta a la pregunta y recomendaciones" y "### 6.1" a "### 6.5". Cifras en formato colombiano (punto de miles y coma decimal). Extensión total máxima: 900 palabras.
</formato>
```

**Verificación y ajustes:** La IA redactó la sección con el formato del hallazgo de ejemplo y usó solo cifras de `<resultados>`; revisé cada cifra contra las salidas del notebook (208.675, 89,06 %, 43.059, +53,3 %, entre otras). La pandemia aparece solo como hipótesis y las recomendaciones tratan sobre el uso y la verificación de la información, no sobre políticas. Encontré tres problemas que corregí con el prompt 2: (1) el hallazgo 4 afirmaba que "los totales anuales no dependen de uno o dos meses", algo que no calculé y que choca con el efecto de abril de 2020 sobre el año base; (2) omitió el hallazgo de comunas para cumplir el límite de 900 palabras que yo había puesto, y con eso quedaba fuera el análisis por segmentos; (3) en la subpregunta 3 hablaba de delitos y no de casos registrados, sin la precaución sobre 2020 como año base. Descarté la nota inicial "Escrito para…", que no es parte del texto.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Autoverificación o crítica, Refinamiento iterativo, Delimitadores, Restricciones, Formato de salida |
| Objetivo del prompt | Que la IA comprobara el origen de cada cifra, detectara afirmaciones sin respaldo o causales y entregara la sección corregida con el hallazgo de comunas |
| Evidencia del resultado | Sección 6 de `notebooks/analytical_report.ipynb`; `docs/ai_conversations/momento6_hallazgos.md` |

```text
<instruccion>
Revisa la sección 6 que redactaste, en dos partes.

Parte A. Autoverificación (muéstramela antes del texto corregido):
1. Haz una tabla con cada cifra que usaste y la frase exacta de <resultados> de donde sale. Marca cualquier cifra que no esté en <resultados>.
2. Señala cualquier frase que afirme algo que los resultados no muestran o que suene a causa. Revisa en especial esta frase del hallazgo 4: "los totales anuales no dependen de uno o dos meses". Abril de 2020 tuvo 501 casos de Hurto a persona, frente a una media mensual de 2.121,49, y 2020 fue el año con menos casos: ¿esa frase se sostiene?

Parte B. Texto corregido de toda la sección 6, con estos cambios:
1. Corrige o elimina las frases que encontraste en la Parte A.
2. Agrega el hallazgo 5 sobre las comunas (MEData, 2020–2022), con el mismo formato del <ejemplo>, y una recomendación que se derive de él. Deja claro que son totales absolutos de otra fuente, sin ajustar por población.
3. En la respuesta a la subpregunta 3, habla de "casos registrados" y agrega en una frase la precaución sobre 2020 como año base.
4. Puedes usar hasta 1.100 palabras en total.
</instruccion>

<restricciones>
- Mantén las mismas restricciones del mensaje anterior: solo cifras de <resultados>, sin causas, hablando de casos registrados y sin mezclar fuentes en una misma comparación.
- No agregues ninguna nota antes del encabezado "## 6.": entrega solo el Markdown de la sección.
- No modifiques ningún archivo.
</restricciones>

<formato>
1. Parte A: la tabla de cifras (Cifra | Frase de <resultados>) y la lista de frases problemáticas con su corrección.
2. Parte B: el Markdown completo y corregido de la sección 6.
</formato>
```

**Verificación y ajustes:** La tabla de autoverificación relacionó cada cifra con su frase en `<resultados>`. Las únicas expresiones sin respaldo directo eran "casi 9 de cada 10", un redondeo del 89,06 % que venía de mi propio ejemplo, y las referencias a secciones y figuras, que comprobé en el notebook. La IA confirmó que la frase del hallazgo 4 no se sostenía y la reemplazó por una advertencia sobre el año base. Además corrigió por su cuenta el título "Extorsión creció todos los años", que exageraba porque en 2021 la variación fue de +0,3 %, la frase "La excepción es Extorsión" y la afirmación de que los datos "pueden actualizarse". Agregó el hallazgo 5 de comunas con su recomendación, aclarando que son totales absolutos de MEData sin ajustar por población. Al llevar el texto al notebook hice dos ajustes: en la respuesta a la pregunta analítica cambié "bajaron" por "registraron menos casos que en 2020", y recuperé la limitación sobre las correlaciones, que la IA había quitado por extensión. La sección quedó con 5 hallazgos y 5 recomendaciones.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Descomposición o encadenamiento, Restricciones, Formato de salida |
| Objetivo del prompt | Que la IA indicara primero de qué sección del notebook saldría cada apartado y después escribiera el informe con los 10 apartados, usando solo cifras del notebook y referencias permitidas |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf`; `docs/ai_conversations/momento7_informe.md` |

```text
<rol>
Actúa como analista de datos senior y asesor de redacción académica en normas APA 7.ª edición, en español.
</rol>

<contexto>
Proyecto SENA, evidencia GA1-220501094-01-AA1-EV09: informe analítico del proyecto "Análisis de los delitos más frecuentes en Medellín y su variación a través del tiempo".
Repositorio: C:\Users\panes\criminalidad-medellin (rama feature/analytical-report).
Todo el análisis ya está hecho y ejecutado en notebooks/analytical_report.ipynb:
- Sección 1: pregunta y subpreguntas.
- Sección 2: diccionario de datos y verificación de calidad.
- Sección 3: carga y validación.
- Sección 4: análisis univariado (figuras 1 y 2).
- Sección 5: análisis bivariado y por segmentos (figuras 3 a 6).
- Sección 6: respuestas a las subpreguntas, respuesta a la pregunta, 5 hallazgos, 5 recomendaciones y limitaciones.
Otros archivos que puedes leer: README.md (fuentes y período), reports/data_quality.md (diagnóstico de calidad, EV06 en este repositorio), notebooks/data_preparation.ipynb (preparación y limpieza, EV07) y prompts.md (bitácora de uso de IA).
Las figuras están en reports/figures/ con estos nombres:
Figura 1: crimes_total_by_type_2020_2025.png
Figura 2: monthly_cases_boxplot_by_type_2020_2025.png
Figura 3: crimes_annual_trend_by_type_2020_2025.png
Figura 4: crimes_annual_change_heatmap_2021_2025.png
Figura 5: monthly_person_vs_motorcycle_theft_scatter_2020_2025.png
Figura 6: crimes_by_zone_2020_2022.png
</contexto>

<portada>
Título: Análisis de los delitos más frecuentes en Medellín y su variación a través del tiempo (2020–2025)
Subtítulo: Informe analítico – Evidencia GA1-220501094-01-AA1-EV09
Aprendiz: Liliana Sofia Panesso Mendez
Ficha: 3223873
Programa de formación: Análisis y Desarrollo de Software
Centro de Tecnología de la Manufactura Avanzada – SENA, Regional Antioquia
Medellín, 5 de diciembre de 2026
</portada>

<referencias_permitidas>
Alcaldía de Medellín. (2025). Consolidado cantidad de casos criminalidad en comunas por año [Conjunto de datos]. Datos Abiertos Colombia. https://www.datos.gov.co/dataset/Consolidado-cantidad-de-casos-criminalidad-en-comu/wtnd-h3vi
Banco Mundial. (s. f.). Homicidios intencionales (por cada 100.000 personas) [Indicador VC.IHR.PSRC.P5]. https://datos.bancomundial.org/indicador/vc.ihr.psrc.p5
Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
Waskom, M. L. (2021). seaborn: Statistical data visualization. Journal of Open Source Software, 6(60), 3021. https://doi.org/10.21105/joss.03021
The pandas development team. (2026). pandas (versión 3.1.1) [Software]. https://pandas.pydata.org
Anthropic. (2026). Claude (versión Claude Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai
Ministerio de Defensa Nacional: los 6 conjuntos de datos de Datos Abiertos Colombia que se usaron. Busca su título y su URL exactos en el README.md, en notebooks/data_preparation.ipynb o en otros archivos del repositorio.
</referencias_permitidas>

<instruccion>
Trabaja en dos pasos encadenados:

Paso 1. Lee el notebook y los archivos indicados y muéstrame una tabla con los 10 apartados del informe y, para cada uno, de qué sección del notebook o archivo vas a tomar el contenido.

Paso 2. Escribe el informe en reports/analytical_report.md con estos 10 apartados:
1. Portada (con los datos de <portada>).
2. Resumen ejecutivo: máximo 250 palabras, con la pregunta, la respuesta, los hallazgos principales y las recomendaciones.
3. Contexto y pregunta analítica: el problema, el propósito, la pregunta, las 5 subpreguntas y el tipo de análisis (descriptivo).
4. Datos: fuentes y su confiabilidad, por qué no se mezclan, diccionario de datos (tabla) y resumen de la preparación y limpieza. Aclara en una frase que el diagnóstico de calidad que la guía llama EV05 corresponde a la EV06 de este repositorio.
5. Metodología: herramientas (Python, pandas, Matplotlib, Seaborn, JupyterLab, Git), medidas estadísticas usadas, criterios de decisión (umbral de base baja de 30 casos, regla 1,5 × RIC, Spearman) y un párrafo sobre cómo se usó la IA y cómo se verificó, remitiendo a prompts.md.
6. Resultados: análisis univariado y bivariado con las 6 figuras numeradas. Cada figura en formato APA 7: "**Figura N**" en una línea, el título en cursiva en la siguiente, la imagen con ruta relativa (figures/nombre.png) y una "*Nota.*" con la fuente. Después de cada figura, su interpretación.
7. Respuesta a la pregunta analítica y hallazgos clave.
8. Recomendaciones.
9. Limitaciones y próximos pasos.
10. Referencias en APA 7, en orden alfabético.
</instruccion>

<restricciones>
- Usa solo cifras que aparezcan en las salidas o en el texto del notebook. No calcules cifras nuevas ni inventes ninguna.
- Usa solo las referencias de <referencias_permitidas>. Si no encuentras el título o la URL exacta de un conjunto del Ministerio de Defensa en el repositorio, escribe la referencia con [VERIFICAR] en lugar del dato que falta. No inventes títulos, autores, años ni URL.
- No afirmes causas; habla de casos registrados.
- No mezcles en una misma comparación cifras del Ministerio de Defensa con cifras de MEData.
- Cifras en formato colombiano (punto de miles y coma decimal).
- Crea o modifica solo reports/analytical_report.md. No hagas git add, commit ni push.
</restricciones>

<formato>
Primero la tabla del Paso 1. Después confirma que creaste el archivo, di cuántas palabras tiene el resumen ejecutivo y lista las referencias que quedaron con [VERIFICAR].
</formato>
```

**Verificación y ajustes:** La IA mostró primero la tabla con el origen de cada apartado y después escribió `reports/analytical_report.md` con los 10 apartados, las 6 figuras en formato APA y 4 tablas. Ejecuté el prompt dos veces; en la segunda, la IA encontró el borrador existente, comparó cada cifra con las salidas del notebook y corrigió dos frases: la que describía las ramas de Git y la lista incompleta de técnicas de IA. Dejó con [VERIFICAR] las 6 referencias del Ministerio de Defensa porque el año no estaba en el repositorio, en vez de inventarlo. Con apoyo de un asistente de IA consulté los metadatos de cada conjunto en datos.gov.co: los seis títulos coinciden con el README y todos se actualizaron en 2026, antes de mi descarga del 2 de diciembre de 2026. Esos datos los incluí en el prompt 2. Comprobé que las rutas de las 6 figuras existen.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Autoverificación o crítica, Refinamiento iterativo, Delimitadores, Restricciones, Formato de salida |
| Objetivo del prompt | Completar las referencias del Ministerio de Defensa, comprobar cada cifra del informe contra el notebook, revisar citas y redacción, y verificar el formato APA |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf`; `docs/ai_conversations/momento7_informe.md` |

```text
<instruccion>
Revisa reports/analytical_report.md en tres partes y corrígelo.

Parte A. Referencias del Ministerio de Defensa:
Verifiqué los años en datos.gov.co: los seis conjuntos fueron actualizados en 2026. Reemplaza las 6 referencias con [VERIFICAR] por las de <referencias_mindefensa>, y cambia las 15 marcas [VERIFICAR año] de las citas y notas por la cita que corresponda (2026a a 2026f, según la conducta). Cuando una tabla o figura use las 7 conductas, cita los seis conjuntos: (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f).

Parte B. Autoverificación de cifras (muéstramela antes de corregir):
1. Haz una tabla con cada cifra del informe, la sección del informe donde aparece y la celda o salida del notebook donde se ve. Marca cualquier cifra que no encuentres en el notebook.
2. Confirma que cada cita del texto tiene su referencia en la lista y que cada referencia de la lista se cita en el texto.
3. Señala cualquier frase que afirme una causa o que hable de "criminalidad" o "delitos" cuando debería decir "casos registrados".

Parte C. Revisión de formato:
1. Confirma que el resumen ejecutivo tiene máximo 250 palabras.
2. Confirma que las 6 figuras están numeradas en orden, con título en cursiva, ruta relativa válida y nota.
3. Confirma que no queda ninguna marca [VERIFICAR].
</instruccion>

<referencias_mindefensa>
Ministerio de Defensa Nacional. (2026a). Extorsión [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/q2ib-t9am
Ministerio de Defensa Nacional. (2026b). Homicidio [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/m8fd-ahd9
Ministerio de Defensa Nacional. (2026c). Hurto a residencias [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/7mn7-vzqp
Ministerio de Defensa Nacional. (2026d). Hurto a vehículos [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/csb4-y6v2
Ministerio de Defensa Nacional. (2026e). Hurto abigeato [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/p88b-5ac7
Ministerio de Defensa Nacional. (2026f). Hurto personas [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/4rxi-8m8d
</referencias_mindefensa>

<restricciones>
- Modifica solo reports/analytical_report.md.
- No agregues cifras nuevas ni referencias distintas de las permitidas.
- Si una cifra no está en el notebook, no la cambies por otra: elimínala o reformula la frase sin ella, y dímelo.
- No hagas git add, commit ni push.
</restricciones>

<formato>
1. Parte B: la tabla de cifras y las listas de problemas encontrados.
2. Lista de los cambios que hiciste en el archivo.
3. Resultado de la Parte C.
</formato>
```

**Verificación y ajustes:** La IA hizo la autoverificación antes de corregir: con un script buscó cada número del informe en el texto y las salidas del notebook y armó la tabla cifra–celda. Todas las cifras de datos tienen respaldo; las únicas sin celda son el año de la cita de Hunter (2007), las versiones de software de `requirements.txt` y la etiqueta "0,0 %", citada como ejemplo de un error de la IA. Confirmó que cada cita tiene su referencia y cada referencia se cita, y corrigió la cita del Banco Mundial, que no estaba en formato APA. Encontró y corrigió 7 frases que hablaban de "delitos" en lugar de casos registrados o que sonaban causales, como "parte de esta relación se debe al tiempo". Reemplazó las 15 marcas [VERIFICAR] por 2026a a 2026f; en la figura 5 cita solo 2026d y 2026f, porque Hurto de moto sale del conjunto de Hurto a vehículos y Hurto a persona del de Hurto personas. El resumen ejecutivo quedó en 250 palabras y las 6 figuras están numeradas, con título en cursiva, nota y ruta válida. Abrí cada enlace de la lista de referencias y comprobé que existe. Revisé el PDF exportado: se ven las 6 figuras y las tablas completas.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Descomposición o encadenamiento (usa los resultados del informe), Restricciones, Formato de salida |
| Objetivo del prompt | Reescribir el README con la descripción, los resultados, las fuentes, la estructura del repositorio, las instrucciones de ejecución, el uso de IA y las evidencias del SENA, usando solo cifras del informe |
| Evidencia del resultado | `README.md`; `docs/ai_conversations/momento8_readme.md` |

```text
<rol>
Actúa como analista de datos que documenta repositorios de GitHub para proyectos académicos. Escribes en español claro, sin adornos y sin inventar información.
</rol>

<contexto>
Proyecto final del SENA (evidencia GA1-220501094-01-AA1-EV09). Repositorio: https://github.com/LPAMENDEZ/criminalidad-medellin
Pregunta analítica: ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?
El README.md actual viene de las evidencias anteriores (EV06 a EV08). Tiene la tabla de fuentes con sus URL y la fecha de descarga, pero no tiene los resultados ni las instrucciones del proyecto final. El informe completo está en reports/analytical_report.md y reports/analytical_report.pdf.
</contexto>

<resultados>
- Total 2020–2025 (Ministerio de Defensa): 208.675 casos registrados.
- Hurto a persona: 152.747 casos (73,20 %). Hurto de motocicleta: 33.092 (15,86 %). Juntos suman 89,06 %.
- Totales por año: 25.692 (2020), 32.071 (2021), 38.405 (2022), 43.059 (2023), 35.683 (2024), 33.765 (2025).
- Variación 2020→2025: hurto a persona +40,2 % (solo +5,2 % frente a 2021, porque 2020 es un año base atípico); hurto de motocicleta +18,7 %; extorsión +53,3 %, sin ninguna caída anual.
- Comunas 2020–2022 (MEData, fuente aparte que no se mezcla con la del Ministerio): 132.417 casos; la comuna 10 concentra 30.585 (23,10 %); las comunas 10, 11, 14 y 16 suman 53,03 %.
- El análisis es descriptivo: habla de casos registrados y no afirma causas.
</resultados>

<instruccion>
1. Lee el README.md actual, requirements.txt, prompts.md y la estructura de carpetas del repositorio (sin entrar en .venv ni en .git).
2. Reescribe README.md con estas secciones, en este orden:
   a. Título y descripción del proyecto (máximo 5 líneas), con la pregunta analítica.
   b. Resultados principales: 4 o 5 viñetas tomadas de <resultados> y 2 figuras enlazadas con ruta relativa: reports/figures/crimes_total_by_type_2020_2025.png y reports/figures/crimes_annual_trend_by_type_2020_2025.png. Enlace al informe en Markdown y en PDF.
   c. Fuentes de datos: conserva la tabla de fuentes del README actual sin cambiar sus URL ni la fecha de descarga.
   d. Estructura del repositorio, como árbol de carpetas con una línea de descripción por carpeta o archivo importante.
   e. Cómo ejecutar el proyecto en Windows: crear el entorno virtual, instalar requirements.txt, abrir JupyterLab y el orden en que se ejecutan los notebooks.
   f. Uso de inteligencia artificial: una o dos líneas y el enlace a prompts.md.
   g. Evidencias del SENA: qué entrega cubre cada evidencia (EV06, EV07, EV08 y EV09), tomando la información del README actual.
   h. Autora: Liliana Sofia Panesso Mendez, ficha 3223873.
3. Guarda el archivo y muéstrame el README completo.
</instruccion>

<restricciones>
- Usa solo las cifras de <resultados> y la información que encuentres en el repositorio. Si falta un dato, escribe [VERIFICAR] en lugar de inventarlo.
- Números en formato colombiano (punto para miles, coma para decimales).
- No uses palabras causales como "debido a", "causó" o "provocó".
- Verifica que existan todas las rutas que escribas en el README.
- No modifiques ningún archivo aparte de README.md. No hagas commit.
</restricciones>

<formato>
README en Markdown con títulos ##. Al final de tu respuesta, una lista de las marcas [VERIFICAR] que dejaste y de las rutas que comprobaste.
</formato>
```

**Verificación y ajustes:** La IA leyó el README anterior, requirements.txt, prompts.md y la estructura del repositorio, y reescribió README.md con las 8 secciones pedidas. Revisé el README completo. Las cifras coinciden con las del informe y el notebook, y la IA comprobó que existen todas las rutas y que las URL y la fecha de descarga no cambiaron. La IA hizo tres cambios por su cuenta y los acepté: usó "hurto de moto", que es el nombre de la conducta en los datos y en las figuras; corrigió la referencia a la sección 4.4 para que apunte a notebooks/data_preparation.ipynb, y quitó secciones del README anterior (transformaciones, datasets procesados, limitaciones y resultados anteriores), que incluían cifras que no aparecen en el informe: las variaciones del total en 2024 y 2025 (−17,1 % y −5,4 %). El resto de ese contenido sigue en el informe y en el notebook de preparación. Dejó una marca [VERIFICAR] en la fila de EV08 porque ningún archivo del repositorio la menciona; la corregí en el prompt 2 con la información de mi entrega. También advirtió una posible confusión con el código EV09; lo confirmé con la guía: EV09 es el proyecto final. Noté que las instrucciones de ejecución solo traían PowerShell y pedí agregar CMD en el prompt 2.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida, Paso a paso, Refinamiento iterativo, Autoverificación |
| Objetivo del prompt | Corregir la fila de EV08 y las instrucciones para CMD, probar requirements.txt en un entorno nuevo y verificar que las cifras, rutas, comandos y versiones del README sean correctos |
| Evidencia del resultado | `README.md`; prueba de instalación y ejecución en un entorno temporal; `docs/ai_conversations/momento8_readme.md` |

```text
<rol>
Actúa como revisor técnico de repositorios de análisis de datos. Tu trabajo es comprobar, no suponer: cada afirmación de tu respuesta debe venir de un comando que ejecutaste.
</rol>

<contexto>
Proyecto: C:\Users\panes\criminalidad-medellin, rama feature/analytical-report.
En el prompt anterior reescribiste README.md (aún sin commit). Ahora hay que corregir dos puntos y comprobar que cualquier persona pueda ejecutar el proyecto siguiendo el README.
Trabajo en Windows con CMD, no con PowerShell.
</contexto>

<correcciones>
1. Fila de EV08 en la tabla "Evidencias del SENA":
   | GA1-220501094-01-AA1-EV08 | Tipos de variables y gráficas | Documento PDF entregado aparte (no está en el repositorio) |
2. En "Cómo ejecutar el proyecto en Windows", agrega los comandos para CMD (activación con .venv\Scripts\activate.bat) y deja los de PowerShell como alternativa, con una nota de que si PowerShell bloquea Activate.ps1 se puede usar CMD.
</correcciones>

<instruccion>
Paso 1. Aplica las <correcciones> en README.md.
Paso 2. Prueba requirements.txt en un entorno nuevo, fuera del proyecto:
   a. Crea un entorno virtual temporal en %TEMP%\test_criminalidad con py -m venv.
   b. Instala requirements.txt en ese entorno y muéstrame las últimas líneas de la salida.
   c. Con ese entorno, ejecuta notebooks/analytical_report.ipynb con jupyter nbconvert --to notebook --execute, guardando el resultado en %TEMP%\test_criminalidad\salida.ipynb (no sobrescribas el notebook del proyecto).
   d. Dime si terminó sin errores y cuántas celdas de código se ejecutaron.
   e. Borra la carpeta %TEMP%\test_criminalidad.
Paso 3. Autoverificación del README. Revisa y responde Sí o No, con la prueba:
   a. ¿Cada cifra del README aparece igual en reports/analytical_report.md?
   b. ¿Existen todas las rutas y enlaces relativos?
   c. ¿Los comandos de ejecución coinciden con los que funcionaron en el Paso 2?
   d. ¿Las versiones nombradas (pandas, Matplotlib, Seaborn, JupyterLab) coinciden con requirements.txt?
   e. ¿Queda alguna marca [VERIFICAR]?
   Si algo da No, corrígelo en README.md y dime qué cambiaste.
Paso 4. Muéstrame git status y la sección "Cómo ejecutar el proyecto en Windows" y la tabla de evidencias como quedaron.
</instruccion>

<restricciones>
- No ejecutes data_quality.ipynb ni data_preparation.ipynb, y no modifiques data/, notebooks/ ni reports/.
- No modifiques ningún archivo aparte de README.md. No hagas commit.
- Si necesitas instalar algo fuera de requirements.txt, o si algo falla, detente y muéstrame el error completo.
</restricciones>

<formato>
Una sección por paso. En el Paso 3, una tabla con las columnas: Revisión | Resultado | Prueba.
</formato>
```

**Verificación y ajustes:** La IA aplicó las dos correcciones: la fila de EV08 y los comandos de CMD, con PowerShell como alternativa. Probó requirements.txt en un entorno virtual nuevo, fuera del proyecto, con Python 3.14.0: la instalación terminó sin errores, pip check no encontró dependencias rotas y notebooks/analytical_report.ipynb se ejecutó completo con nbconvert (29 de 29 celdas de código, sin errores) sin sobrescribir el notebook del proyecto. Las 6 figuras que el notebook vuelve a guardar son idénticas byte a byte a las del repositorio. Después borró el entorno temporal. En la autoverificación confirmó que las cifras del README están en el informe, que existen todas las rutas, que las versiones coinciden con requirements.txt y que no quedan marcas [VERIFICAR]. Advirtió que no probó git clone, jupyter lab ni los notebooks de EV06 y EV07, y que el README dice "Python 3.12 o superior" aunque solo se probó con la 3.14; por eso agregué al README la versión con la que se hizo la prueba. Al pegar el prompt, la sección de restricciones llegó cortada; la IA lo advirtió y aun así cumplió las restricciones: solo modificó README.md y no hizo commit.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 10. Sustentación

*Usa la IA para estructurar la presentación de 8 a 10 minutos, escoger las visualizaciones clave o practicar con preguntas que podría hacerte el instructor.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida, Paso a paso, Solicitud de alternativas |
| Objetivo del prompt | Obtener dos estructuras posibles para la presentación de 8 a 10 minutos, elegir una y preparar las notas del orador |
| Evidencia del resultado | Presentación de 8 diapositivas (opción B); `docs/ai_conversations/momento9_sustentacion.md` |

```text
<rol>
Actúa como asesor de presentaciones académicas de análisis de datos. Ayudas a aprendices del SENA a explicar resultados con claridad ante un instructor, sin exagerar ni afirmar más de lo que muestran los datos.
</rol>

<contexto>
Proyecto final SENA (GA1-220501094-01-AA1-EV09). Debo sustentar el proyecto en una presentación de 8 a 10 minutos con 5 a 8 diapositivas.
Pregunta analítica: ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?
El informe completo está en reports/analytical_report.md y las 6 figuras en reports/figures/. La bitácora de uso de IA está en prompts.md.
</contexto>

<instruccion>
1. Lee reports/analytical_report.md, la lista de figuras de reports/figures/ y las secciones 12.1 y 12.2 de prompts.md.
2. Propón dos estructuras distintas para la presentación:
   - Opción A: siguiendo el orden del informe (problema, datos, método, resultados, conclusiones).
   - Opción B: empezando por el hallazgo principal y después explicando cómo se llegó a él.
3. Para cada opción, da una tabla con: número de diapositiva, título, idea principal (una frase), figura o tabla que usaría (máximo 3 figuras en toda la presentación) y tiempo en minutos.
4. Compara las dos opciones en 3 o 4 líneas y recomienda una, explicando por qué.
5. Para la opción recomendada, escribe las notas del orador de cada diapositiva: lo que debo decir, en primera persona, en 3 a 5 frases cortas.
</instruccion>

<restricciones>
- Usa solo cifras que aparezcan en reports/analytical_report.md. Si necesitas una cifra que no está, escribe [VERIFICAR].
- Los tiempos deben sumar entre 8 y 10 minutos y cada opción debe tener entre 5 y 8 diapositivas.
- Incluye en ambas opciones una diapositiva sobre limitaciones y otra sobre cómo usé la IA (técnicas y errores que detecté).
- Habla de "casos registrados", no de "delitos ocurridos", y no uses lenguaje causal.
- Números en formato colombiano.
- No modifiques ni crees archivos. Solo responde en el chat.
</restricciones>

<formato>
Títulos ## para cada opción, tablas Markdown y las notas del orador en una lista numerada por diapositiva. Al final, la suma de minutos de cada opción y la lista de marcas [VERIFICAR], si quedó alguna.
</formato>
```

**Verificación y ajustes:** Revisé las dos opciones: ambas tienen 8 diapositivas, suman 9,5 minutos, usan las figuras 1, 3 y 4, e incluyen limitaciones y uso de la IA, como pedí. Elegí la opción B porque responde la pregunta en el primer minuto y deja el método para cuando ya se conoce el resultado. Con apoyo de un asistente de IA recalculé las variaciones que aparecen en las notas del orador y la IA las confirmó: 33.765 casos en 2025 frente a 25.692 en 2020 es +31,4 %, frente a 43.059 en 2023 es −21,6 %, y extorsión de 634 a 972 casos es +53,3 %. Confirmé en la figura 4 que rojo es aumento y azul es disminución, como dice la nota de la diapositiva 3; en el código del notebook la paleta es RdBu_r. Como la opción B no tiene portada, decidí poner mi nombre, la ficha y la pregunta en el encabezado de la primera diapositiva. Por sugerencia de la IA, esos datos van en letra pequeña, dejando el título y la figura 1 como lo más visible, y agregué una frase de presentación al inicio de la nota 1; con ella la presentación pasa de 9,5 a unos 9,7 minutos, dentro del límite. Las diapositivas las armé con apoyo de un asistente de IA a partir de esta estructura y de las notas del orador, usando las figuras del repositorio.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Few-shot (pregunta y respuesta de ejemplo), Restricciones, Formato de salida, Paso a paso, Autoverificación |
| Objetivo del prompt | Practicar la sustentación con 10 preguntas probables del instructor y respuestas verificadas contra el informe |
| Evidencia del resultado | `docs/ai_conversations/momento9_sustentacion.md` |

```text
<rol>
Actúa como instructor del SENA que evalúa la sustentación de un proyecto de análisis de datos. Haces preguntas exigentes pero justas, de las que revelan si el aprendiz entiende su proyecto o solo lo repite.
</rol>

<contexto>
Voy a sustentar el proyecto "Análisis de los delitos más frecuentes en Medellín y su variación a través del tiempo" (GA1-220501094-01-AA1-EV09). El informe está en reports/analytical_report.md, el análisis en notebooks/analytical_report.ipynb y la bitácora de IA en prompts.md.
</contexto>

<ejemplo>
Pregunta: ¿Por qué no uniste los datos de MEData y del Ministerio de Defensa en una sola serie?
Respuesta: Porque las dos fuentes registran cantidades distintas para la misma conducta y el mismo año; en hurto a residencia de 2020 el Ministerio registra 58,6 % menos casos que MEData. Si las uniera, algunos cambios en la serie vendrían del cambio de fuente y no de los registros. Por eso usé el Ministerio para 2020–2025 y MEData solo para el análisis por comuna.
Dónde verificarlo: informe, apartado de datos; notebooks/data_preparation.ipynb, sección 4.4.
</ejemplo>

<instruccion>
1. Lee el informe, la sección 6 del notebook y las secciones 12.1 y 12.2 de prompts.md.
2. Escribe 10 preguntas que podría hacerme el instructor, con el mismo formato del <ejemplo>:
   - 3 sobre datos y método (fuentes, limpieza, criterios como el umbral de 30 casos, la regla 1,5 × RIC o Spearman).
   - 3 sobre resultados y hallazgos.
   - 2 sobre limitaciones.
   - 2 sobre el uso de la IA (técnicas, errores detectados y cómo verifiqué).
   Al menos 2 de las 10 deben ser preguntas difíciles o "trampa", por ejemplo sobre causalidad o sobre el año base 2020.
3. Autoverificación: al terminar, revisa cada cifra de tus respuestas contra el informe y dime en una tabla cuáles comprobaste y dónde están.
</instruccion>

<restricciones>
- Respuestas de máximo 4 frases, en primera persona, como las diría yo.
- Usa solo cifras y hechos del informe, del notebook o de prompts.md. Si algo no está, escribe [VERIFICAR].
- Habla de "casos registrados" y no uses lenguaje causal en las respuestas.
- Números en formato colombiano.
- No modifiques ni crees archivos. Solo responde en el chat.
</restricciones>

<formato>
Las 10 preguntas numeradas, agrupadas por tema con títulos ##. Al final, la tabla de autoverificación con las columnas: Cifra | Pregunta | Dónde está.
</formato>
```

**Verificación y ajustes:** Ejecuté el prompt dos veces. En la segunda ejecución, la IA quitó de la pregunta 3 la frase "Spearman, que trabaja con rangos, es menos sensible a ellos", porque es un dato general de estadística que no está en el informe, el notebook ni prompts.md, y la restricción pedía usar solo esos archivos. Revisé las 10 preguntas y la tabla de autoverificación: cada cifra tiene su ubicación y no quedaron marcas [VERIFICAR]. Dos cifras no están en el informe: el coeficiente de Pearson 0,54 está en la sección 5.5 del notebook y "29 de 29 celdas" está en el apartado 9 de la bitácora. Corregí la respuesta de la pregunta 1: la IA afirmaba que las filas repetidas "son hechos distintos", pero eso no se puede saber porque la fuente no tiene un identificador por caso; en la sustentación diré que no puedo saber si son duplicados y que por eso los traté como registros distintos del mismo día.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 11. Depuración y corrección de errores

*Registra aquí los prompts con los que resolviste errores de ejecución o resultados incorrectos. Incluye el mensaje de error y el código afectado dentro del prompt.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (modelo Claude Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Cadena de pensamiento (paso a paso), Restricciones, Formato de salida |
| Objetivo del prompt | Entender la causa del error `ModuleNotFoundError: No module named 'seaborn'` y dejar `requirements.txt` con todas las dependencias del notebook |
| Evidencia del resultado | `requirements.txt`; celda de carga de la sección 3 de `notebooks/analytical_report.ipynb`; `docs/ai_conversations/momento3_carga.md` |

```text
<rol>
Actúa como instructor senior de Python especializado en entornos virtuales y Jupyter Notebook.
</rol>

<contexto>
Proyecto SENA de análisis de delitos en Medellín. Trabajo en Windows con un entorno virtual .venv y JupyterLab.
Al ejecutar la celda de carga de notebooks/analytical_report.ipynb apareció el error de <error>.
Lo resolví instalando el paquete con pip install seaborn y la celda funcionó.
Al revisar la carga, otra conversación me indicó que matplotlib y seaborn están instalados en .venv pero no aparecen en requirements.txt.
</contexto>

<error>
ModuleNotFoundError                       Traceback (most recent call last)
Cell In[7], line 4
      1 from pathlib import Path
      2 import pandas as pd
      3 import matplotlib.pyplot as plt
----> 4 import seaborn as sns

ModuleNotFoundError: No module named 'seaborn'
</error>

<codigo>
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
</codigo>

<instruccion>
1. Explica paso a paso por qué se produjo el error.
2. Revisa el archivo requirements.txt del proyecto e indica si matplotlib y seaborn están incluidos.
3. Si no están, agrégalos con la versión instalada en .venv, siguiendo el mismo formato que usan las demás líneas del archivo.
4. Indica cómo comprobar que requirements.txt instala todo lo necesario en un entorno nuevo.
</instruccion>

<restricciones>
- Modifica solo requirements.txt; no cambies ningún otro archivo.
- No elimines ni cambies las versiones de los paquetes que ya están en requirements.txt.
- No hagas commit ni push.
</restricciones>

<formato>
1. Explicación de la causa (máximo 4 viñetas).
2. El contenido de requirements.txt antes y después del cambio.
3. Los comandos para comprobarlo, cada uno con una línea que explique qué hace.
</formato>
```

**Verificación y ajustes:** La IA explicó que `import` busca el paquete en el entorno del kernel (.venv), donde seaborn no estaba instalado, y que `requirements.txt` era un `pip freeze` anterior a la instalación de matplotlib y seaborn, así que cualquier instalación nueva del proyecto habría fallado igual. Agregó 8 líneas a `requirements.txt`: matplotlib 3.11.2, seaborn 0.13.2 y seis dependencias de matplotlib (contourpy, cycler, fonttools, kiwisolver, pillow y pyparsing), con el mismo formato `paquete==versión` del archivo. Revisé el cambio con `git diff requirements.txt`: solo hay líneas agregadas y ninguna versión existente cambió. Ejecuté `pip check` en .venv y respondió "No broken requirements found". Conservé las 8 líneas para que un entorno nuevo quede igual al mío. Después de corregirlo, borré del notebook la celda que había quedado con el error y ejecuté todo con Restart Kernel and Run All Cells sin errores. La prueba completa en un entorno nuevo (los comandos que propuso la IA) la haré en el Momento 8, cuando la guía pide verificar `requirements.txt`.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Marca con una X las técnicas que aplicaste en cada apartado.

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | | | X | X | X | X | X | | | X | X | |
| 2. Diccionario de datos | | | X | X | X | X | X | | X | | X | |
| 3. Carga y validación | | | X | X | X | X | X | X | | | | |
| 4. Análisis univariado | X | | X | X | X | X | X | X | | | | |
| 5. Análisis bivariado | | | X | X | X | X | X | X | X | | | |
| 6. Visualización | | | X | X | X | X | X | | | X | | X |
| 7. Hallazgos | | X | X | X | X | X | X | | | X | X | |
| 8. Informe | | | X | X | X | X | X | | X | X | X | |
| 9. Repositorio | | | X | X | X | X | X | X | X | X | X | |
| 10. Sustentación | | X | X | X | X | X | X | X | | | X | X |
| 11. Depuración | | | X | X | X | X | X | X | | | | |

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 4. Análisis univariado (práctica) | Con el prompt zero-shot supuso que `casos` podía venir como texto y sugirió sobrescribir `df["casos"]` con `pd.to_numeric()` | `df.dtypes` mostró que `casos` ya es int64 | No apliqué la conversión; usé el prompt estructurado con columnas y tipos reales |
| 4. Análisis univariado (práctica) | Un primer intento del prompt zero-shot usó el PDF de EV09 adjunto y sugirió la columna `anio`, que el prompt no mencionaba | La respuesta nombraba una columna que yo no le había dado | Repetí el prompt en una conversación nueva sin archivos adjuntos |
| 1. Planteamiento | La primera respuesta omitió el porcentaje sobre el total y su código agregaba una columna al DataFrame original | Comparé con lo planteado en la EV02 y con la restricción de no modificar datos | Prompt 2 de autoverificación; la versión corregida usa `assign()` |
| 1, 2 y 3 | Varias respuestas empezaron con una línea en inglés aunque el prompt estaba en español | Lectura de la respuesta | Usé solo el contenido en español; no afectó los resultados |
| 4. Análisis univariado | Dejó en el código de la figura 2 una línea sin uso (`for_ejes = None`) | La propia IA lo advirtió y lo confirmé al leer el código | Eliminé la línea antes de ejecutar |
| 4. Análisis univariado | La etiqueta de la figura 1 redondeaba a un decimal y mostraba Hurto de semoviente como "0,0 %", como si no tuviera casos | Revisé la figura contra la tabla de frecuencias (0,01 %) | Cambié el redondeo a dos decimales |
| 6. Visualización | En la figura 5 usó 6 tonos de azul que casi no se distinguían y dejó la leyenda dentro del área de datos | Revisé la imagen generada | Prompt 2 de refinamiento: paleta viridis, leyenda a la derecha y meses atípicos etiquetados |
| 6. Visualización | Afirmó haber comprobado con un validador que los colores de la figura 6 se distinguen con daltonismo, algo que no pude verificar | La respuesta no mostraba el resultado de esa comprobación y no podía repetirla desde el notebook | No lo cité como comprobado; cada barra lleva su valor escrito, así que el color no es la única forma de leer la figura |
| 7. Hallazgos | En el hallazgo 4 afirmó que "los totales anuales no dependen de uno o dos meses", algo que no se calculó | Lo contrasté con abril de 2020 (501 casos frente a una media de 2.121,49) en el año base | Prompt 2 de autoverificación: la frase se reemplazó por una advertencia sobre el año base |
| 7. Hallazgos | Omitió el hallazgo de comunas para cumplir el límite de palabras | Noté que faltaba el análisis por segmentos que pide la guía | Amplié el límite y pedí el hallazgo 5 con su recomendación |
| 7. Hallazgos | Tituló un hallazgo "Extorsión creció todos los años", aunque en 2021 la variación fue de +0,3 % | La propia IA lo detectó en la autoverificación | El título quedó "Extorsión no tuvo ninguna caída anual" |
| 8. Informe | Usó "delitos" en lugar de "casos registrados" y frases que sonaban causales, como "parte de esta relación se debe al tiempo" | La propia IA las detectó en la autoverificación del prompt 2 | Se reescribieron las 7 frases |
| 8. Informe | Escribió una cita del Banco Mundial sin formato APA: "(Banco Mundial, VC.IHR.PSRC.P5)" | Cruce de citas y referencias del prompt 2 | Quedó "indicador VC.IHR.PSRC.P5 (Banco Mundial, s. f.)" |
| 9. Repositorio | En el README solo dio los comandos de PowerShell para activar el entorno, aunque trabajo en CMD y PowerShell suele bloquear Activate.ps1 | Revisé las instrucciones de ejecución contra la forma en que trabajo | Pedí en el prompt 2 los comandos de CMD, con PowerShell como alternativa |
| 9. Repositorio | El README decía "Python 3.12 o superior" sin haberlo probado | La propia IA lo advirtió en la autoverificación: la prueba en un entorno nuevo solo usó Python 3.14 | Agregué al README la versión de Python con la que se hizo la prueba |
| 9. Repositorio | Al redactar la verificación del prompt 1, el asistente describió como "cifras distintas a las del informe" dos variaciones correctas (−17,1 % y −5,4 %) que simplemente no aparecen en el informe | El agente las recalculó con los totales anuales del informe | Corregí la redacción: son cifras que no aparecen en el informe |
| 10. Sustentación | En la respuesta de práctica sobre filas repetidas afirmó que "son hechos distintos", algo que no se puede saber sin un identificador por caso | Revisé la respuesta contra lo que se sabe de la fuente | La reformulé: no puedo saber si son duplicados, por eso los traté como registros distintos del mismo día |

### 12.3 Reflexión final

1. La IA me ayudó más en el análisis bivariado, la visualización y el informe (apartados 5, 6 y 8). En el análisis y las figuras escribió el código de tablas y gráficos a partir de las columnas y tipos reales que le di, y yo me concentré en ejecutarlo y revisar cada salida. En el informe organizó los 10 apartados a partir del notebook e indicó de dónde salía cada uno, lo que me facilitó comprobar las cifras. Además, en los prompts de autoverificación encontró problemas en sus propias respuestas, como siete frases del informe que hablaban de "delitos" en lugar de casos registrados o que sonaban causales.

2. La técnica que mejores resultados me dio fue la autoverificación, combinada con delimitadores y restricciones. En los hallazgos (apartado 7), la primera respuesta afirmaba que "los totales anuales no dependen de uno o dos meses", algo que no se había calculado, y omitía el hallazgo de comunas, que agregué ampliando el límite de palabras. Con el prompt de autoverificación, la IA reemplazó esa frase por una advertencia sobre el año base 2020 y detectó que el título "Extorsión creció todos los años" exageraba, porque en 2021 la variación fue de +0,3 %; quedó como "Extorsión no tuvo ninguna caída anual". También noté la diferencia entre un prompt zero-shot y uno estructurado: sin contexto, la IA supuso que la columna `casos` podía venir como texto; con las columnas y tipos reales, el código fue correcto desde el principio.

3. Las decisiones principales del proyecto fueron mías: la pregunta analítica y las subpreguntas, el periodo 2020–2025, usar el Ministerio de Defensa como fuente principal y MEData solo para las comunas, sin mezclar las dos fuentes, y mantener un análisis descriptivo que habla de casos registrados y no afirma causas. También decidí qué respuestas de la IA aceptar y cuáles no: no cité como comprobada la revisión de colores de la figura 6 que no pude repetir, completé la fila de la EV08 con la información de mi entrega, elegí la estructura de la presentación y revisé que los criterios del análisis (umbral de 30 casos, regla 1,5 × RIC y Spearman) tuvieran sentido con mis datos antes de usarlos.

4. Aprendí que la calidad de la respuesta depende de lo que le doy a la IA: rol, contexto con datos reales, delimitadores para separar las partes del prompt, restricciones claras y el formato de salida que necesito. Pedirle que escriba [VERIFICAR] en lugar de inventar un dato evitó referencias y cifras falsas. También aprendí que la IA puede afirmar con seguridad algo que no calculó, por eso la verificación es mi responsabilidad: ejecutar el código, comparar cada cifra con el notebook y abrir cada enlace. Por último, aprendí a usar una conversación nueva cuando quiero una respuesta sin contexto previo y a dividir los prompts muy largos.

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| 1. Planteamiento | `docs/ai_conversations/momento2_subpreguntas.md` |
| 2. Diccionario de datos | `docs/ai_conversations/momento2_diccionario.md` |
| 3. Carga y validación | `docs/ai_conversations/momento3_carga.md` |
| 4. Análisis univariado (ejercicio de práctica) | `docs/ai_conversations/momento1_zero_shot.md` |
| 4. Análisis univariado | `docs/ai_conversations/momento4_univariado.md` |
| 5. Análisis bivariado | `docs/ai_conversations/momento5_bivariado.md` |
| 6. Visualización | `docs/ai_conversations/momento5_bivariado.md` |
| 7. Hallazgos | `docs/ai_conversations/momento6_hallazgos.md` |
| 8. Informe | `docs/ai_conversations/momento7_informe.md` |
| 9. Repositorio | `docs/ai_conversations/momento8_readme.md` |
| 10. Sustentación | `docs/ai_conversations/momento9_sustentacion.md` |
| 11. Depuración | `docs/ai_conversations/momento3_carga.md` |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** Liliana Sofia Panesso Mendez **Fecha:** 5 de diciembre de 2026

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:
> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com
