# Momento 2 – Subpreguntas de la pregunta analítica

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 1 (Planteamiento), prompts 1 y 2

El texto completo de los prompts está en `prompts.md`, apartado 1.

---

## Respuesta al prompt 1

| N.º | Subpregunta | Archivo y columnas | Operación de Pandas | Gráfico |
|---|---|---|---|---|
| 1 | ¿Qué delitos tuvieron más casos en total en Medellín entre 2020 y 2025? | crimes_annual_indicators_2020_2025.csv: conducta, casos | `df.groupby("conducta")["casos"].sum().sort_values(ascending=False)` | Barras horizontales, de mayor a menor |
| 2 | ¿Se mantiene cada año el mismo orden de los delitos con más casos? | crimes_annual_indicators_2020_2025.csv: anio, conducta, ranking_anio | `df.pivot(index="conducta", columns="anio", values="ranking_anio")` | Gráfico de ranking (bump chart): una línea por conducta, eje Y invertido para que el puesto 1 quede arriba |
| 3 | ¿Cómo cambió el número de casos de cada delito entre 2020 y 2025? | crimes_annual_indicators_2020_2025.csv: anio, conducta, casos | `df.pivot(index="anio", columns="conducta", values="casos")` | Líneas, una por conducta. Si las escalas son muy distintas, un panel por conducta (small multiples) |
| 4 | ¿En qué años hubo los mayores aumentos o caídas de cada delito? | crimes_annual_indicators_2020_2025.csv: anio, conducta, variacion_anual_pct | `df[df["anio"] > 2020].pivot(index="conducta", columns="anio", values="variacion_anual_pct")` | Mapa de calor con escala divergente centrada en 0 % |
| 5 | Dentro de cada año, ¿los casos se reparten de forma pareja entre los meses o hay meses con picos? | crimes_monthly_2020_2025.csv: anio, mes, conducta, casos | `pd.to_datetime(dict(year=df["anio"], month=df["mes"], day=1))` para crear la fecha y luego `df.pivot_table(index="fecha", columns="conducta", values="casos", aggfunc="sum")` | Líneas mensuales de 2020 a 2025, una por conducta o un panel por conducta |

1. Responde directamente la parte de cuáles delitos tienen más casos, porque ordena las conductas por su total en los seis años.
2. Muestra si los delitos con más casos son los mismos todos los años o si alguno sube o baja de puesto. Une las dos partes de la pregunta: cuáles y cómo cambian.
3. Responde directamente la parte de cómo ha variado entre 2020 y 2025, porque muestra la tendencia de cada delito en número de casos.
4. Mide en porcentaje cuánto cambió cada delito de un año al siguiente. Así se pueden comparar delitos con volúmenes muy distintos. Se excluye 2020 porque no tiene año anterior y su variación está vacía.
5. Detalla mes a mes la variación anual, para ver si el cambio de un año fue gradual o se concentró en pocos meses. Es una descripción, no una explicación de causas.

---

## Respuesta al prompt 2

I checked the five files in data/processed/ and ran the code with the project's Python (pandas 3.1.1). All the details below come from those checks.

| N.º | Subpregunta | Archivo y columnas | Operación de Pandas | Gráfico |
|---|---|---|---|---|
| 1 | ¿Qué delitos tuvieron más casos en total en Medellín entre 2020 y 2025 y qué porcentaje del total representa cada uno? | crimes_annual_indicators_2020_2025.csv: conducta, casos | `total = df.groupby("conducta")["casos"].sum().sort_values(ascending=False)`<br>`pct = (total / total.sum() * 100).round(2)` | Barras horizontales de mayor a menor; cada barra con la etiqueta "total (pct %)" |
| 2 | ¿Se mantiene cada año el mismo orden de los delitos con más casos? | crimes_annual_indicators_2020_2025.csv: anio, conducta, ranking_anio | `df.pivot(index="conducta", columns="anio", values="ranking_anio")` | Gráfico de ranking (bump chart) con el eje Y invertido, para que el puesto 1 quede arriba |
| 3 | ¿Cómo cambió el número de casos de cada delito entre 2020 y 2025? | crimes_annual_indicators_2020_2025.csv: anio, conducta, casos | `df.pivot(index="anio", columns="conducta", values="casos")` | Líneas, una por conducta. Si las escalas son muy distintas, un panel por conducta |
| 4 | ¿En qué años hubo los mayores aumentos o caídas de cada delito? | crimes_annual_indicators_2020_2025.csv: anio, conducta, casos, variacion_anual_pct | `v = df.assign(casos_anterior=df.sort_values("anio").groupby("conducta")["casos"].shift(1))`<br>`v = v[v["anio"] > 2020]`<br>`var = v.pivot(index="conducta", columns="anio", values="variacion_anual_pct")`<br>`base = v.pivot(index="conducta", columns="anio", values="casos_anterior")`<br>`var.where(base >= umbral)` | Mapa de calor con escala divergente centrada en 0 %. Cada celda muestra "variación % (casos del año anterior)". Las celdas por debajo del umbral van en gris con la etiqueta "base baja" |
| 5 | Dentro de cada año, ¿los casos se reparten de forma pareja entre los meses o hay meses con picos? | crimes_monthly_2020_2025.csv: anio, mes, conducta, casos | `df.assign(fecha=pd.to_datetime(dict(year=df["anio"], month=df["mes"], day=1))).pivot_table(index="fecha", columns="conducta", values="casos", aggfunc="sum")` | Líneas mensuales de 2020 a 2025, una por conducta o un panel por conducta |

**Qué cambió y por qué:**

**Subpregunta 1:** agregué el porcentaje de cada conducta sobre el total 2020–2025. Se calcula con la suma de casos, no con un promedio de participacion_pct. La razón es que participacion_pct es un porcentaje dentro de cada año: comprobé que suma 100 en cada año (con redondeos de 100,01). Promediar esos porcentajes daría a 2020 y a 2025 el mismo peso aunque tengan totales distintos.

**Subpregunta 4:** confirmé el caso en el archivo. Hurto de semoviente tuvo 9 casos en 2020, 5 en 2021, 6 en 2022, 2 en 2023, 0 en 2024 y 2 en 2025.

- Efecto en el mapa de calor: con tan pocos casos, la variación da -44,4 %, +20,0 %, -66,7 % y -100,0 %. Son los colores más intensos del mapa aunque los cambios sean de 1 a 4 casos. Al lado, un cambio de cientos de casos en un delito grande puede verse más pálido.
- Celda vacía en 2025: el archivo tiene NaN en la variación 2025 de esta conducta porque 2024 tuvo 0 casos y no se puede dividir entre 0. Esa celda no debe pintarse como 0 %.
- Cómo presentarlo: calculo los casos del año anterior con shift(1) dentro de assign, así no se modifica df. Escribo esa base en cada celda y pongo en gris las celdas cuya base sea menor que umbral.
- El umbral lo defines tú. No propongo un número porque sería una cifra inventada; escribe en el informe el criterio que uses.
- Opcional: mostrar Hurto de semoviente en una tabla aparte con los casos absolutos.

**Subpregunta 5:**

- Sin modificar df: df.assign(...) devuelve una copia con la columna fecha. Lo comprobé: después de ejecutarlo, df conserva sus 4 columnas originales. El resultado es una tabla de 72 meses × 7 conductas.
- day=1 como valor único: sí funciona. Lo probé en pandas 3.1.1 y no quedó ninguna fecha vacía. pd.to_datetime convierte el diccionario en un DataFrame, y el 1 se repite en todas las filas porque year y month son columnas completas. Lo que sí es obligatorio es que las llaves se llamen year, month y day.
- Alternativa sin crear fecha: `df.pivot_table(index=["anio", "mes"], columns="conducta", values="casos", aggfunc="sum")`.

**Columnas y fuentes:**

- Columnas: todas las que uso existen en <estructura_datos> y en los archivos reales: anio, conducta, casos, ranking_anio y variacion_anual_pct del archivo anual, y anio, mes, conducta y casos del mensual. casos_anterior y fecha solo existen en copias temporales.
- Fuentes: las cinco subpreguntas usan solo archivos del Ministerio de Defensa. Ninguna usa datos de la Alcaldía ni del Banco Mundial, así que no hay mezcla de fuentes.
- Tipo de conducta: en pandas 3.1.1 aparece como str y no como object. Es el mismo texto con otro nombre de tipo, y no cambia el código.

Las subpreguntas 2 y 3 quedan igual: cumplen los criterios y no tenían errores.

---

## Verificación propia (notebook)

| Comprobación | Resultado |
|---|---|
| Total de casos 2020–2025 | 208.675 (Hurto a persona: 73,20 %) |
| Hurto de semoviente por año | 9, 5, 6, 2, 0, 2 |
| Celdas con base menor que 30 casos | Solo Hurto de semoviente (2021–2025) |
| Columnas de `monthly` después de `assign()` | 4 (sin cambios) |
| Fechas vacías / tamaño de la tabla mensual | 0 / 72 × 7 |