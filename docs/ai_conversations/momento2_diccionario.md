# Momento 2 – Diccionario de datos y confirmación de la limpieza

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 2 (Diccionario de datos y verificación del dataset), prompts 1 y 2

El texto completo de los prompts está en `prompts.md`, apartado 2.

---

## Respuesta al prompt 1

I profiled the five files with the project's Python. The ranges, empty values and codes mentioned below come from the files themselves.

| Variable | Archivo(s) | Descripción | Tipo de dato en Pandas | Tipo de variable estadística | Unidad |
|---|---|---|---|---|---|
| anio | Los 5 archivos | Año al que corresponde la fila: 2020–2025, y 2020–2023 en el archivo por comuna. En el archivo diario coincide con el año de fecha (lo comprobé). En los demás archivos, si es el año del hecho o del registro: Por confirmar | int64 | Discreta. Valores enteros con intervalos iguales; la diferencia entre años tiene sentido. En los gráficos se usa como eje de tiempo | Año |
| mes | crimes_monthly_2020_2025.csv, crimes_daily_2020_2025.csv | Mes del año, de 1 a 12. En el archivo diario coincide con el mes de fecha | int64 | Ordinal. El número solo indica la posición dentro del año y es cíclico (después del 12 viene el 1), así que operaciones como la media de mes no tienen sentido | Mes (1–12) |
| conducta | annual, monthly, daily, comunas | Tipo de delito: Hurto a persona, Hurto de moto, Hurto a residencia, Hurto de carro, Extorsión, Homicidio, Hurto de semoviente | str | Nominal | No aplica |
| casos | annual, monthly, daily, comunas | Casos registrados (denunciados) de la conducta en el período de la fila: año, mes, día o año y comuna. En el archivo por comuna la fuente es la Alcaldía; sus cifras no se comparan ni se suman con las del Ministerio | int64 | Discreta. Es un conteo | Casos |
| participacion_pct | crimes_annual_indicators_2020_2025.csv | Porcentaje de los casos de la conducta sobre el total de casos del año. Suma 100 en cada año, con redondeos de 100,01 | float64 | Continua. Es un cociente que puede tomar cualquier valor entre 0 y 100; el archivo lo guarda con 2 decimales | % (escala 0–100) |
| variacion_anual_pct | crimes_annual_indicators_2020_2025.csv | Cambio porcentual de los casos frente al año anterior. Está vacía en 2020 (7 filas) y también en Hurto de semoviente 2025, porque en 2024 hubo 0 casos y no se puede dividir entre 0 | float64 | Continua. Es un cociente; puede ser negativa | % |
| ranking_anio | crimes_annual_indicators_2020_2025.csv | Posición de la conducta dentro del año; 1 = más casos. Valores de 1 a 7 | int64 | Ordinal. Indica orden, pero la distancia entre puestos no es igual: del puesto 1 al 2 puede haber miles de casos y del 6 al 7 muy pocos | Posición (1–7) |
| fecha | crimes_daily_2020_2025.csv | Día del hecho en formato AAAA-MM-DD, del 2020-01-01 al 2025-12-31. No incluye los días con 0 casos: el mínimo de casos en este archivo es 1 | str | Discreta (temporal). El tiempo es continuo, pero aquí se registra por días completos, sin hora | Día |
| codigo_comuna | crimes_by_comuna_2020_2023.csv | Código de la comuna de Medellín donde ocurrió el hecho. Valores: 1–16, 50, 60, 70, 80 y 90, todos sin decimales. Qué representan 50–90: Por confirmar. Tiene 12 filas vacías; qué significan: Por confirmar | float64 | Nominal. Es un código que identifica un lugar; sumarlo o promediarlo no tiene sentido | No aplica |
| homicidios_medellin | homicides_context_2020_2025.csv | Homicidios registrados en Medellín en el año (Ministerio de Defensa) | int64 | Discreta. Es un conteo | Homicidios |
| tasa_homicidios_colombia | homicides_context_2020_2025.csv | Homicidios intencionales por cada 100.000 habitantes en Colombia (Banco Mundial, indicador VC.IHR.PSRC.P5). El archivo no tiene valor para 2024 ni para 2025 | float64 | Continua. Es una tasa | Homicidios por cada 100.000 habitantes |

**Variables cuyo tipo en Pandas no coincide con su tipo estadístico:**

**codigo_comuna (float64, nominal).** Es un código guardado como número decimal. Probablemente está en float por sus 12 filas vacías, porque int64 no admite vacíos; esto último no está confirmado.

- Cómo tratarla: convierte la columna en una serie aparte, sin cambiar el archivo: `comuna = df["codigo_comuna"].astype("Int64").astype("category")`. Lo probé: los 12 vacíos quedan como <NA> y no se pierde ningún código.
- No calcules media ni suma de la columna.
- Vacíos: agrupa con `groupby(..., dropna=False)` para que esas filas aparezcan como un grupo aparte y no se descarten sin avisar.

**fecha (str, temporal).** Como texto no se puede ordenar por tiempo ni sacar el día de la semana.

- Conversión: `fecha = pd.to_datetime(df["fecha"], format="%Y-%m-%d")`. Lo comprobé: las 11.617 fechas se convierten sin errores.
- Días con 0 casos: para promedios o gráficos diarios, completa esos días con 0 en un objeto derivado. Si no, el promedio diario sale más alto de lo real:

```python
fecha = pd.to_datetime(df["fecha"], format="%Y-%m-%d")
indice = pd.MultiIndex.from_product(
    [pd.date_range("2020-01-01", "2025-12-31", freq="D"), sorted(df["conducta"].unique())],
    names=["fecha", "conducta"],
)
serie_completa = (
    df.assign(fecha=fecha)
    .groupby(["fecha", "conducta"])["casos"].sum()
    .reindex(indice, fill_value=0)
)
```

Lo probé: la serie completa tiene 15.344 filas (2.192 días × 7 conductas), agrega 3.727 días con 0 casos y el total de casos queda igual que en el archivo.

**ranking_anio (int64, ordinal).** Pandas la trata como número y permitiría calcular un "ranking promedio" que no tiene sentido.

- Cómo tratarla: úsala para ordenar, para contar cuántos años estuvo cada conducta en cada puesto (`value_counts`) o para sacar la mediana o la moda.
- En gráficos: invierte el eje para que el puesto 1 quede arriba.

**mes (int64, ordinal).** La media de mes no significa nada.

- Cómo tratarla: para gráficos o tablas por mes, crea una variable aparte: `mes = pd.Categorical(df["mes"], categories=range(1, 13), ordered=True)`. Así se mantiene el orden de enero a diciembre aunque falte algún mes en un filtro.

Ningún archivo de data/processed/ se modifica: todas las conversiones se hacen sobre series o copias. Las demás variables tienen un tipo en Pandas que coincide con su tipo estadístico.

---

## Respuesta al prompt 2

No modifiqué ningún archivo. En la tabla, (comprobado) marca lo que verifiqué ejecutando código con el Python del proyecto; lo demás lo leí en reports/data_quality.md o en notebooks/data_preparation.ipynb. Las secciones (§) son las del notebook de preparación.

| Problema del diagnóstico | Acción aplicada en la preparación | Dónde se ve | Estado |
|---|---|---|---|
| Los datos de MEData terminan en nov. 2023; faltan 2024 y 2025 | La serie 2020–2025 se construyó con el Ministerio de Defensa. MEData se usa solo para el análisis por comuna (2020–2023) | §0; §3.1 (between() y assert de 12 meses por año) | Resuelto |
| 2023 tiene solo 11 meses en MEData | Serie principal: el Ministerio de Defensa tiene los 12 meses de 2023. En la comparación de fuentes se usó solo ene–nov. El archivo por comuna sigue con 2023 de ene–nov y §3.8 no lo advierte (comprobado: el total 2023 del archivo es 37.055, igual al de crim_mes, que termina en 2023-11) | §3.1, §4.4, §3.8 | Pendiente (análisis por comuna) |
| Fecha_hecho es texto y no es fecha | crim_mes no se usa. En el Ministerio de Defensa, convertir_tipos() pasa la columna a datetime, y anio y mes salen de .dt.year y .dt.month. Al leer el CSV procesado, fecha vuelve a ser str (comprobado); §5 indica usar parse_dates | §2.4, §3.1, §5 | Resuelto |
| Fecha_hecho significa año y mes en un dataset y solo año en el otro | En comunas se renombró a anio (entero); crim_mes no se usa | §2.5 renombrar_medata | Resuelto |
| Los meses sin casos no tienen registro | Grilla completa de año × mes × conducta, merge(how="left") y fillna(0): se completaron 50 meses, todos de Hurto de semoviente | §4.3 | Resuelto |
| SIN DATO es un faltante disfrazado | Se reemplaza por <NA> y no se imputa; un assert verifica que la cantidad de nulos coincide con la de SIN DATO | §2.3, §2.5, §2.6 | Resuelto |
| Códigos de zona en dos formatos (1 y 1.0) | pd.to_numeric() y Int64; un assert verifica 21 códigos únicos. El CSV guarda los códigos sin .0 (comprobado) | §2.5, §2.6 | Resuelto |
| Codigo_comuna debe ser entero | Quedó Int64 dentro del notebook, pero al leer el CSV se carga como float64 (comprobado), porque los vacíos impiden el entero por defecto | §2.5; analytical_report.ipynb | Pendiente |
| Calcular las estadísticas por conducta y no en general | groupby("conducta") y pivot_table por conducta y año | §3.2, §3.4 | Resuelto |
| Reportar el % de SIN DATO en todo análisis por comuna | La preparación lo reporta: 5.762 casos, 3,4 %. analytical_report.ipynb todavía no lo reporta | §3.8 | Pendiente (en el informe analítico) |
| Banco Mundial necesita skiprows=4 | Aplicado en la carga | §1 | Resuelto |
| Banco Mundial mezcla países y regiones (AFE, AFW) | Se filtra solo Country Code == "COL" | §2.5 | Resuelto |
| Banco Mundial en formato ancho, con 33 columnas vacías y 2 constantes | melt() a formato largo y dropna(); quedan solo anio y la tasa | §2.5 | Resuelto |
| Banco Mundial no tiene 2024 ni 2025 | No se imputan: quedan como NaN y se documenta | §4.5, §5 | Resuelto (documentado) |
| La tasa nacional no es comparable con los casos de Medellín | Se usa solo como tabla de contexto, sin cálculos combinados | §4.1, §4.5 | Resuelto |
| Subregistro de los delitos no denunciados | Se documenta como limitación; no se corrige con datos | §6 | Resuelto (documentado) |

**Respuestas a las tres preguntas**

**1. ¿Las 12 filas vacías de codigo_comuna son los registros SIN DATO?** Sí. En §2.5 la única transformación que produce nulos es `normalizar_codigo_comuna`, que reemplaza "SIN DATO" por `pd.NA`. En §2.6 un assert compara el total de nulos con el total de SIN DATO. En §5 el notebook dice: "12 en codigo_comuna: los registros SIN DATO de 2020–2023". Como el assert compara cantidades y no filas, lo comprobé ejecutando código: el archivo original tiene 12 filas SIN DATO en 2020–2023 que suman 5.762 casos; el procesado tiene 12 filas vacías que también suman 5.762 casos, y las dos listas son idénticas en anio, conducta y casos.

**2. ¿Qué representan los códigos 50, 60, 70, 80 y 90?** Documentado: son corregimientos (data_preparation.ipynb §3.8; data_quality.md §4.3). Qué corregimiento es cada código: No documentado.

**3. En el archivo por comuna, ¿anio es el año del hecho o del registro?** anio es la columna Fecha_hecho de MEData renombrada; según data_quality.md contiene solo el año. Si la fuente la define como año del hecho o del registro: No documentado. En los archivos del Ministerio, anio sale de fecha_hecho con .dt.year.

**Pendientes antes del análisis**

- codigo_comuna se carga como float64. Corrígelo al leer el archivo: `pd.read_csv(..., dtype={"codigo_comuna": "Int64"})`.
- 2023 en el archivo por comuna solo cubre enero a noviembre. Debe advertirse y no compararse como año completo con 2020–2022.
- El % de casos sin comuna (3,4 %, 5.762 casos) debe aparecer en el análisis por comuna de analytical_report.ipynb.
- Qué corregimiento es cada código y cómo define la fuente Fecha_hecho: no se pueden confirmar con el repositorio.

---

## Verificación propia (notebook)

| Comprobación | Resultado |
|---|---|
| Nulos | `variacion_anual_pct`: 8 · `codigo_comuna`: 12 · `tasa_homicidios_colombia`: 2 |
| Duplicados / casos negativos | 0 / ninguno en los 5 archivos |
| Conductas | Las mismas 7 en annual, monthly, daily y comunas |
| Fechas del archivo diario | 0 errores; del 2020-01-01 al 2025-12-31; mínimo de casos 1 |
| Códigos de comuna | 1–16 y 50–90, sin decimales |
| Homicidios anual vs. contexto | Iguales en los 6 años |
| `codigo_comuna` con `dtype="Int64"` | Int64, 12 vacíos |
| Casos sin comuna | 5.762 de 169.472 (3,4 %) |
| Casos por año en comunas | 2020: 37.816 · 2021: 45.021 · 2022: 49.580 · 2023 (ene–nov): 37.055 |
