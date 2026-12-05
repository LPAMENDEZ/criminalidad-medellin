<div align="center">

<br>

**Análisis de los delitos más frecuentes en Medellín y su variación a través del tiempo (2020–2025)**

Informe analítico – Evidencia GA1-220501094-01-AA1-EV09

<br>

Liliana Sofia Panesso Mendez

Ficha: 3223873

Programa de formación: Análisis y Desarrollo de Software

Centro de Tecnología de la Manufactura Avanzada – SENA, Regional Antioquia

<br>

Medellín, 5 de diciembre de 2026

</div>

---

## Resumen ejecutivo

Este informe responde la pregunta: ¿cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025? Se hizo un análisis descriptivo con Python y pandas de 208.675 casos de siete conductas registrados por el Ministerio de Defensa Nacional y, como complemento, de datos por comuna de MEData (2020–2022).

Hurto a persona (152.747 casos; 73,20 %) y Hurto de moto (33.092; 15,86 %) concentran el 89,06 % de los casos, y el orden de los delitos según sus casos registrados fue casi constante: solo en 2025 Extorsión pasó al 4.º puesto y Hurto de carro al 5.º. El total anual subió de 25.692 casos en 2020 a 43.059 en 2023 y bajó a 33.765 en 2025. Extorsión fue la única conducta sin caídas anuales (+53,3 % entre 2020 y 2025), mientras que Hurto a residencia (−9,9 %) y Homicidio (−9,0 %) terminaron con menos casos que en 2020. El año base exige cautela: abril de 2020 fue el mes con menos casos en 6 de las 7 conductas. En MEData, las comunas 10, 11, 14 y 16 reúnen el 53,03 % de los casos de 2020–2022.

Se recomienda mostrar Hurto a persona y Hurto de moto por separado del total, comparar con más de un año de referencia, seguir mensualmente Extorsión, verificar con la fuente los meses atípicos y presentar las cifras por comuna como totales absolutos, sin clasificar zonas por riesgo hasta contar con datos de población.

---

## 1. Contexto y pregunta analítica

### 1.1 Problema

En Medellín se publican datos abiertos sobre delitos de distintas fuentes, con coberturas y formas de registro diferentes. Sin una revisión ordenada de esos datos no es posible saber qué delitos concentran la mayor parte de los casos registrados ni si su número ha aumentado o disminuido en los últimos años. Además, el diagnóstico de calidad del proyecto encontró que los consolidados de MEData terminan en noviembre de 2023, por lo que no cubren todo el período de interés.

### 1.2 Propósito

Identificar los delitos con más casos registrados en Medellín entre 2020 y 2025 y describir cómo cambió su número de casos en ese período, a partir de datos abiertos oficiales preparados y validados con Python. El informe describe casos registrados (denunciados); no busca explicar las causas de los cambios.

### 1.3 Pregunta analítica

¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?

### 1.4 Subpreguntas

1. ¿Qué delitos tuvieron más casos en total en Medellín entre 2020 y 2025 y qué porcentaje del total representa cada uno?
2. ¿Se mantiene cada año el mismo orden de los delitos con más casos?
3. ¿Cómo cambió el número de casos de cada delito entre 2020 y 2025?
4. ¿En qué años hubo los mayores aumentos o caídas de cada delito?
5. Dentro de cada año, ¿los casos se reparten de forma pareja entre los meses o hay meses con picos?

Las subpreguntas 1 y 2 responden *cuáles* delitos tienen más casos; las subpreguntas 3, 4 y 5 responden *cómo han variado* entre 2020 y 2025.

### 1.5 Tipo de análisis

Descriptivo. Se resumen y comparan los casos registrados por conducta, año, mes y zona, sin hacer pronósticos ni afirmar relaciones de causa y efecto.

---

## 2. Datos

### 2.1 Fuentes y su confiabilidad

| Fuente | Contenido | Período usado | Uso en el informe |
|---|---|---|---|
| Ministerio de Defensa Nacional, seis conjuntos de datos publicados en Datos Abiertos Colombia (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f) | Casos registrados en Medellín de las 7 conductas: Hurto a persona, Hurto de moto, Hurto a residencia, Hurto de carro, Extorsión, Homicidio y Hurto de semoviente | 2020–2025 | Fuente principal: subpreguntas 1 a 5 |
| MEData, Alcaldía de Medellín (Alcaldía de Medellín, 2025) | Casos de las mismas 7 conductas por comuna o corregimiento y año | 2020–2022 (el archivo llega a noviembre de 2023) | Análisis complementario por segmentos (comunas) |
| Banco Mundial, indicador VC.IHR.PSRC.P5 (Banco Mundial, s. f.) | Homicidios intencionales por cada 100.000 habitantes en Colombia | 2020–2023 | Solo contexto nacional |

Los seis conjuntos del Ministerio de Defensa Nacional son *Extorsión* (2026a), *Homicidio* (2026b), *Hurto a residencias* (2026c), *Hurto a vehículos* (2026d), que se separó en Hurto de carro y Hurto de moto, *Hurto abigeato* (2026e), que corresponde a Hurto de semoviente, y *Hurto personas* (2026f). Se descargaron el 2 de diciembre de 2026 con la API de Datos Abiertos Colombia, filtrados para Medellín.

**Confiabilidad.** Las tres fuentes son oficiales y públicas. La serie del Ministerio de Defensa es la única que cubre 2020–2025 completo, y en el proyecto mostró coherencia interna: el total de casos es el mismo en las tablas diaria, mensual y anual (208.675), y los homicidios de la tabla de contexto coinciden con la conducta Homicidio de la tabla anual en los 6 años. MEData termina en noviembre de 2023 y el 3,4 % de sus casos de 2020–2023 (5.762 de 169.472) no tiene comuna. La tasa del Banco Mundial es nacional y no tiene dato para 2024 y 2025. En todas las fuentes se trata de delitos denunciados y registrados, por lo que existe subregistro.

**Por qué no se mezclan las fuentes.** Las cifras del Ministerio de Defensa y de la Alcaldía no coinciden: por ejemplo, en Hurto a residencia 2020 el Ministerio registra 58,6 % menos casos. Por eso la serie 2020–2025 usa solo el Ministerio de Defensa, las cifras por comuna se presentan solo con MEData y ninguna comparación de este informe pone cifras de las dos fuentes lado a lado.

### 2.2 Diccionario de datos

Los datos analizados están en cinco archivos procesados de `data/processed/`: `annual` (42 filas × 6 columnas), `monthly` (504 × 4), `daily` (11.617 × 5), `comunas` (520 × 4) y `context` (6 × 3).

**Tabla 1**

*Diccionario de datos de los archivos procesados*

| Variable | Archivo(s) | Descripción | Tipo en pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|---|
| `anio` | Los 5 archivos | Año de la fila. En los archivos del Ministerio sale de la fecha del hecho; en el archivo por comuna corresponde al campo `Fecha_hecho` de MEData, que solo contiene el año. | int64 | Discreta (temporal) | Año |
| `mes` | monthly, daily | Mes del año, de 1 a 12. | int64 | Ordinal (cíclica) | Mes |
| `conducta` | annual, monthly, daily, comunas | Tipo de delito: Hurto a persona, Hurto de moto, Hurto a residencia, Hurto de carro, Extorsión, Homicidio, Hurto de semoviente. | str | Nominal | — |
| `casos` | annual, monthly, daily, comunas | Casos registrados (denunciados) de la conducta en el período de la fila. En el archivo por comuna la fuente es la Alcaldía y no se compara con el Ministerio. | int64 | Discreta (conteo) | Casos |
| `participacion_pct` | annual | Porcentaje de casos de la conducta sobre el total del año. Suma 100 en cada año (100,01 por redondeo). | float64 | Continua | % |
| `variacion_anual_pct` | annual | Cambio porcentual frente al año anterior. Vacía en 2020 (7 filas) y en Hurto de semoviente 2025, porque en 2024 tuvo 0 casos. | float64 | Continua | % |
| `ranking_anio` | annual | Posición de la conducta en el año; 1 = más casos. Valores de 1 a 7. | int64 | Ordinal | Posición |
| `fecha` | daily | Día del hecho, del 2020-01-01 al 2025-12-31. No incluye los días con 0 casos. | str (se convierte con `pd.to_datetime`) | Discreta (temporal) | Día |
| `codigo_comuna` | comunas | 1 a 16 son comunas; 50, 60, 70, 80 y 90 son corregimientos (el repositorio no documenta el nombre de cada uno). 12 filas vacías corresponden a registros "SIN DATO" de MEData. | float64 en el CSV; se carga como Int64 | Nominal | — |
| `homicidios_medellin` | context | Homicidios registrados en Medellín en el año (Ministerio de Defensa). Coincide con la conducta Homicidio del archivo anual en los 6 años. | int64 | Discreta (conteo) | Homicidios |
| `tasa_homicidios_colombia` | context | Homicidios intencionales por cada 100.000 habitantes en Colombia, indicador VC.IHR.PSRC.P5 (Banco Mundial, s. f.). Sin dato para 2024 y 2025. | float64 | Continua | Homicidios por cada 100.000 habitantes |

*Nota.* Elaboración propia a partir de la sección 2 de `notebooks/analytical_report.ipynb`.

### 2.3 Diagnóstico de calidad, preparación y limpieza

El diagnóstico de calidad que la guía de la actividad llama EV05 corresponde, en este repositorio, a la evidencia EV06 (`reports/data_quality.md` y `notebooks/data_quality.ipynb`). Ese diagnóstico encontró que los consolidados de MEData terminan en noviembre de 2023, que el código de comuna aparecía como texto, con el valor "SIN DATO" y con códigos en dos formatos (`1` y `1.0`), y que los meses sin casos no tenían registro.

La preparación y limpieza (EV07, `notebooks/data_preparation.ipynb`) resolvió esos problemas así:

- **Cambio de fuente para 2020–2025:** se incorporaron los seis conjuntos del Ministerio de Defensa, uno por conducta.
- **Tipos de datos:** la fecha del hecho pasó de texto a fecha y la cantidad de casos de texto a entero; el código de comuna de MEData quedó como entero con vacíos (`Int64`).
- **Filas idénticas:** no se eliminaron, porque son hechos distintos ocurridos el mismo día y la fuente no tiene un identificador por caso. Se consolidaron sumando los casos por día y conducta, sin perder ningún caso.
- **Valores faltantes:** se eliminó una columna 100 % vacía en Hurto a residencia; los nulos de arma y modalidad en Homicidio se completaron con las etiquetas que ya usa la fuente ("No reportado" y "No reportada"); "SIN DATO" en MEData se convirtió en un nulo real y no se imputó.
- **Columnas constantes:** se eliminaron las columnas de ubicación después de comprobar que todos los registros son de Medellín.
- **Estandarización:** categorías con mayúscula inicial, códigos de comuna unificados y conductas con los mismos nombres que usa MEData.
- **Estructuración:** los seis conjuntos se unieron en una tabla de casos por día y conducta; los meses sin casos se completaron con 0 en la tabla mensual; se construyeron la tabla anual de indicadores y la tabla de contexto de homicidios.

Antes del análisis, el notebook del informe volvió a validar los cinco archivos procesados: coinciden con el diccionario en filas, columnas y tipos; no tienen duplicados ni casos negativos; tienen las mismas 7 conductas; las fechas del archivo diario se convierten sin errores; y solo tienen los vacíos documentados (8 en `variacion_anual_pct`, 12 en `codigo_comuna` y 2 en `tasa_homicidios_colombia`).

---

## 3. Metodología

### 3.1 Herramientas

| Herramienta | Uso en el proyecto |
|---|---|
| Python (3.12 o superior) | Lenguaje de todo el análisis |
| pandas 3.1.1 (The pandas development team, 2026) | Carga, validación, agrupación (`groupby`, `pivot_table`), medidas estadísticas y correlaciones |
| Matplotlib 3.11.2 (Hunter, 2007) | Construcción y exportación de las figuras |
| Seaborn 0.13.2 (Waskom, 2021) | Diagrama de caja, mapa de calor y diagrama de dispersión (figuras 2, 4 y 5) |
| JupyterLab 4.6.5 | Ejecución y documentación del análisis en notebooks |
| Git | Control de versiones del repositorio, con las ramas `main` y `develop` y ramas `feature/` para la preparación de datos y el informe analítico |

### 3.2 Medidas estadísticas

- **Variable cualitativa (`conducta`):** frecuencia absoluta (suma de casos), frecuencia relativa (%) y frecuencia relativa acumulada (%).
- **Variable cuantitativa (casos mensuales, por conducta):** media, mediana, desviación estándar muestral, mínimo, primer y tercer cuartil, máximo, rango, rango intercuartílico (RIC) y coeficiente de variación (CV = desviación estándar / media). Las medidas se calcularon por conducta, porque mezclar delitos con volúmenes tan distintos no tiene sentido.
- **Relación con el tiempo:** ranking anual, cambio absoluto y porcentual entre 2020 y 2025, variación porcentual frente al año anterior, índice mensual (promedio del mes / promedio de los 12 meses × 100) y porcentaje de los casos del año que cae en el mes pico.
- **Relación entre dos variables cuantitativas:** coeficiente de correlación de Spearman entre los casos mensuales de cada par de conductas (72 meses), con el de Pearson como contraste.
- **Segmentos:** total y porcentaje de casos por comuna y corregimiento (MEData, 2020–2022).

### 3.3 Criterios de decisión

- **Umbral de base baja (30 casos):** si el año anterior tuvo menos de 30 casos, la variación porcentual no se interpreta, porque con tan pocos casos exagera cambios mínimos. El criterio solo afecta a Hurto de semoviente (entre 0 y 9 casos por año), que se muestra en gris como "base baja".
- **Regla 1,5 × RIC:** un mes es atípico si sus casos están por debajo de Q1 − 1,5 × RIC o por encima de Q3 + 1,5 × RIC, calculados para cada conducta.
- **Spearman:** se usa en lugar de Pearson porque, en los pares con Hurto de moto y Hurto de carro, Pearson es hasta 0,15 mayor que Spearman, lo que indica que los meses extremos influyen en el coeficiente.
- **Período por comuna:** solo se usan los años completos 2020–2022, porque 2023 en MEData cubre de enero a noviembre. Los casos sin comuna se reportan aparte.
- **Sin imputación:** la tasa nacional de homicidios de 2024 y 2025 no se imputa, y `codigo_comuna` no se suma ni se promedia porque es un código.

### 3.4 Uso de inteligencia artificial y verificación

En cada apartado del proyecto se usó Claude Code con el modelo Claude Opus 5.5 (Anthropic, 2026) como asistente: para plantear las subpreguntas, construir el diccionario de datos, escribir el código de carga, validación y análisis, mejorar las figuras y redactar los hallazgos, y como base para el borrador de este informe. Se aplicaron técnicas de zero-shot y few-shot, rol, contexto, formato de salida, delimitadores, restricciones, paso a paso, encadenamiento de prompts, refinamiento iterativo, autoverificación y solicitud de alternativas. Todo resultado se verificó ejecutando el código en el notebook y contrastando cada cifra con sus salidas. Así se detectaron y corrigieron errores de la IA: por ejemplo, una etiqueta de la figura 1 que mostraba Hurto de semoviente como "0,0 %" (se cambió a dos decimales), una afirmación en un hallazgo que no se había calculado (se reemplazó por una advertencia sobre el año base) y una comprobación de colores que la IA dijo haber hecho y que no se pudo repetir (no se citó como comprobada). Las cifras de este informe se tomaron solo de las salidas y del texto del notebook. Los prompts completos, las técnicas, los errores detectados y las verificaciones están registrados en `prompts.md`, y las conversaciones, en `docs/ai_conversations/`.

---

## 4. Resultados

### 4.1 Análisis univariado

#### 4.1.1 Casos por conducta (subpregunta 1)

**Tabla 2**

*Casos registrados por conducta en Medellín, 2020–2025*

| Conducta | Casos | Frecuencia relativa (%) | Frecuencia relativa acumulada (%) |
|---|---:|---:|---:|
| Hurto a persona | 152.747 | 73,20 | 73,20 |
| Hurto de moto | 33.092 | 15,86 | 89,06 |
| Hurto a residencia | 9.986 | 4,79 | 93,84 |
| Hurto de carro | 5.906 | 2,83 | 96,67 |
| Extorsión | 4.804 | 2,30 | 98,97 |
| Homicidio | 2.116 | 1,01 | 99,99 |
| Hurto de semoviente | 24 | 0,01 | 100,00 |
| **Total** | **208.675** | **100,00** | |

*Nota.* Elaboración propia a partir de seis conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f).

**Figura 1**

*Casos registrados por conducta en Medellín, 2020–2025*

![Barras horizontales con los casos registrados por conducta entre 2020 y 2025](figures/crimes_total_by_type_2020_2025.png)

*Nota.* Cada barra indica el total de casos y su porcentaje sobre el total de 208.675 casos. Elaboración propia a partir de seis conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f), con Matplotlib (Hunter, 2007).

**Interpretación.** Entre 2020 y 2025 se registraron 208.675 casos de las 7 conductas. Hurto a persona concentra 152.747 casos (73,20 %), unas 4,6 veces los de Hurto de moto (33.092 casos; 15,86 %). Entre las dos suman el 89,06 % del total, y las cinco conductas restantes reúnen el 10,94 %. Hurto de semoviente es marginal: 24 casos (0,01 %). La barra de Hurto a persona domina la figura; las de Homicidio y Hurto de semoviente casi no se ven, por eso cada barra lleva su valor y su porcentaje. La escala es lineal y empieza en 0, para que la longitud de las barras se pueda comparar directamente.

#### 4.1.2 Casos mensuales por conducta

**Tabla 3**

*Medidas de los casos mensuales por conducta, 2020–2025 (72 meses)*

| Conducta | Media | Mediana | Desv. est. | Mín. | Q1 | Q3 | Máx. | RIC | CV (%) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Hurto a persona | 2.121,49 | 2.169,5 | 515,63 | 501 | 1.807,50 | 2.528,50 | 3.103 | 721,00 | 24,31 |
| Hurto de moto | 459,61 | 476,5 | 102,83 | 156 | 384,75 | 525,25 | 662 | 140,50 | 22,37 |
| Hurto a residencia | 138,69 | 140,0 | 24,95 | 75 | 122,00 | 154,50 | 193 | 32,50 | 17,99 |
| Hurto de carro | 82,03 | 81,5 | 16,55 | 21 | 73,00 | 93,00 | 119 | 20,00 | 20,17 |
| Extorsión | 66,72 | 64,5 | 29,24 | 19 | 43,00 | 83,00 | 154 | 40,00 | 43,82 |
| Homicidio | 29,39 | 28,5 | 6,26 | 16 | 25,00 | 33,25 | 44 | 8,25 | 21,30 |
| Hurto de semoviente | 0,33 | 0,0 | 0,53 | 0 | 0,00 | 1,00 | 2 | 1,00 | 159,22 |

*Nota.* Desv. est. = desviación estándar muestral; RIC = rango intercuartílico; CV = coeficiente de variación. Elaboración propia a partir de seis conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f).

**Figura 2**

*Distribución de los casos mensuales por conducta en Medellín, 2020–2025*

![Diagramas de caja horizontales de los casos mensuales por conducta, en dos paneles con escalas distintas](figures/monthly_cases_boxplot_by_type_2020_2025.png)

*Nota.* Cada caja resume 72 meses. La línea negra es la mediana, el rombo blanco es la media y los círculos grises son meses atípicos (fuera de 1,5 × RIC). Los dos paneles tienen escalas distintas. Elaboración propia a partir de seis conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f), con Matplotlib (Hunter, 2007) y Seaborn (Waskom, 2021).

**Interpretación.** En promedio, Hurto a persona registró 2.121,49 casos por mes (mediana: 2.169,5) y Hurto de moto 459,61 (mediana: 476,5). En ambas la media es algo menor que la mediana: unos pocos meses con valores bajos bajan el promedio. En Hurto a residencia, Hurto de carro y Homicidio la media y la mediana son casi iguales, y sus cajas son angostas, lo que indica distribuciones más simétricas y casos mensuales que varían poco. Sin contar Hurto de semoviente, cuyo CV (159,22 %) es poco confiable porque su media es de 0,33 casos al mes, Extorsión es la conducta con los casos mensuales más variables (CV de 43,82 %) y Hurto a residencia la más estable (17,99 %).

Con la regla 1,5 × RIC hay 4 meses atípicos. Tres son bajos: abril de 2020 en Hurto a persona (501 casos) y en Hurto de carro (21 casos), y diciembre de 2025 en Hurto de moto (156 casos). Uno es alto: diciembre de 2020 en Extorsión (154 casos). Que Hurto a persona y Hurto de carro tengan su mínimo en abril de 2020 coincide con el período de restricciones de movilidad por la pandemia de COVID-19, pero estos datos no permiten afirmar que esa sea la causa. Como los dos paneles tienen escalas distintas, el ancho de las cajas solo se compara dentro de un mismo panel.

### 4.2 Análisis bivariado y por segmentos

#### 4.2.1 Orden de los delitos cada año (subpregunta 2)

El orden de los delitos según sus casos registrados fue muy estable. Los tres primeros puestos no cambiaron en ningún año: Hurto a persona (1.º), Hurto de moto (2.º) y Hurto a residencia (3.º); Homicidio fue siempre 6.º y Hurto de semoviente 7.º. El único cambio ocurrió en 2025: Extorsión pasó del 5.º al 4.º puesto y Hurto de carro del 4.º al 5.º (972 frente a 926 casos). La columna `ranking_anio` coincide con un ranking calculado a partir de los casos y no hay empates.

#### 4.2.2 Evolución de los casos entre 2020 y 2025 (subpregunta 3)

**Tabla 4**

*Casos registrados por conducta y año en Medellín, 2020–2025*

| Conducta | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | Cambio 2020–2025 (%) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Hurto a persona | 17.776 | 23.703 | 28.733 | 32.439 | 25.172 | 24.924 | +40,2 |
| Hurto de moto | 4.274 | 4.780 | 5.949 | 6.493 | 6.522 | 5.074 | +18,7 |
| Hurto a residencia | 1.703 | 1.665 | 1.679 | 1.771 | 1.634 | 1.534 | −9,9 |
| Extorsión | 634 | 636 | 671 | 941 | 950 | 972 | +53,3 |
| Hurto de carro | 930 | 891 | 1.009 | 1.054 | 1.096 | 926 | −0,4 |
| Homicidio | 366 | 391 | 358 | 359 | 309 | 333 | −9,0 |
| Hurto de semoviente | 9 | 5 | 6 | 2 | 0 | 2 | Base baja |
| **Total** | **25.692** | **32.071** | **38.405** | **43.059** | **35.683** | **33.765** | **+31,4** |

*Nota.* "Base baja": en 2020 hubo menos de 30 casos, por lo que la variación porcentual no se interpreta. Elaboración propia a partir de seis conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f).

**Figura 3**

*Evolución de los casos registrados por conducta en Medellín, 2020–2025*

![Siete gráficos de líneas, uno por conducta, con los casos registrados por año](figures/crimes_annual_trend_by_type_2020_2025.png)

*Nota.* Cada panel tiene su propia escala y todos empiezan en 0. Se etiquetan el primer año, el último y el año con más casos. Elaboración propia a partir de seis conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f), con Matplotlib (Hunter, 2007).

**Interpretación.** El total de las 7 conductas pasó de 25.692 casos en 2020 a un máximo de 43.059 en 2023 (+67,6 %) y luego bajó a 35.683 en 2024 y a 33.765 en 2025. Así, 2025 terminó 31,4 % por encima de 2020, pero 21,6 % por debajo de 2023. Hurto a persona siguió el mismo patrón: subió de 17.776 casos en 2020 a 32.439 en 2023 y bajó a 24.924 en 2025. Hurto de moto llegó a su máximo en 2024 (6.522) y bajó a 5.074 en 2025. Extorsión es la única conducta que aumentó todos los años, con un salto entre 2022 (671 casos) y 2023 (941). Hurto a residencia, Hurto de carro y Homicidio se mantuvieron relativamente estables: entre 1.534 y 1.771, entre 891 y 1.096 y entre 309 y 391 casos por año, respectivamente. Como cada panel tiene su propia escala, la inclinación de una línea no se compara con la de otro panel; para comparar magnitudes entre conductas se usa la figura 1.

**Precaución:** 2020 fue el año con menos casos en Hurto a persona, Hurto de moto y Extorsión, así que tomarlo como punto de partida agranda los aumentos. Por ejemplo, frente a 2021 el aumento de Hurto a persona en 2025 es de solo 5,2 %.

#### 4.2.3 Años con los mayores aumentos y caídas (subpregunta 4)

**Figura 4**

*Variación anual de los casos por conducta en Medellín, 2021–2025*

![Mapa de calor con la variación porcentual de cada conducta frente al año anterior](figures/crimes_annual_change_heatmap_2021_2025.png)

*Nota.* Rojo = aumento; azul = disminución; la escala está centrada en 0 %. Las celdas grises con rayas ("base baja") corresponden a años cuyo año anterior tuvo menos de 30 casos; su variación no se interpreta. Elaboración propia a partir de seis conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026a, 2026b, 2026c, 2026d, 2026e, 2026f), con Matplotlib (Hunter, 2007) y Seaborn (Waskom, 2021).

**Interpretación.** Predominan los aumentos entre 2021 y 2023 y las caídas en 2024 y 2025. Los mayores aumentos fueron: Hurto a persona +33,3 % en 2021 (+5.927 casos), Hurto de moto +24,5 % en 2022 (+1.169), Hurto de carro +13,2 % en 2022 y Extorsión +40,2 % en 2023 (+270). Las mayores caídas fueron: Hurto a persona −22,4 % en 2024 (−7.267 casos), Homicidio −13,9 % y Hurto a residencia −7,7 % en 2024, y Hurto de moto −22,2 % (−1.448) y Hurto de carro −15,5 % en 2025. La fila de Extorsión no tiene ninguna caída: su variación más baja fue +0,3 % en 2021. Hurto de semoviente queda fuera en los 5 años por tener una base menor de 30 casos. Que varias conductas tengan sus mayores cambios en los mismos años es una coincidencia en el tiempo; estos datos no explican por qué ocurrió.

#### 4.2.4 Reparto de los casos entre los meses (subpregunta 5)

En la mayoría de las conductas los casos se reparten de forma bastante pareja entre los meses: el mes pico concentra entre el 9 % y el 14 % de los casos del año, cerca del 8,3 % que tendría un reparto perfectamente parejo. La excepción es Extorsión: su índice mensual sube de enero (67,4) a diciembre (145,4), y su mes pico llegó a concentrar el 24,3 % de los casos del año en 2020 y el 19,5 % en 2022. Ese aumento a lo largo del año puede estar influido por el crecimiento de Extorsión entre años, así que no se presenta como un patrón estacional confirmado. Abril de 2020 fue el mes con menos casos en 6 de las 7 conductas, lo que baja el promedio de abril (índice de 80,7 en Hurto de carro y de 90,3 en Hurto a persona). En los últimos años, diciembre fue el mes con menos casos de Hurto de moto (2023 a 2025) y de Hurto de carro y Hurto a residencia (2024 y 2025). En Hurto de semoviente los valores no son interpretables por la poca cantidad de casos.

#### 4.2.5 Relación entre los casos mensuales de las conductas

Las correlaciones de Spearman entre los casos mensuales de las conductas son entre débiles y moderadas. La más alta es la de Hurto a persona con Hurto de moto (0,49), seguida por Hurto de carro con Hurto de moto (0,39) y Extorsión con Hurto a persona (0,35); los demás pares están por debajo de 0,3. Homicidio prácticamente no se relaciona con las demás conductas (valores entre −0,15 y 0,13).

**Figura 5**

*Casos mensuales de Hurto a persona y Hurto de moto en Medellín, 2020–2025*

![Diagrama de dispersión de los casos mensuales de Hurto a persona frente a Hurto de moto, coloreado por año](figures/monthly_person_vs_motorcycle_theft_scatter_2020_2025.png)

*Nota.* Cada punto es un mes (72 meses); el color indica el año. ρ de Spearman = 0,49. Se etiquetan los meses con menos casos de cada conducta. La correlación indica que los casos se mueven juntos, no que uno cause el otro. Elaboración propia a partir de dos conjuntos de datos abiertos (Ministerio de Defensa Nacional, 2026d, 2026f), con Matplotlib (Hunter, 2007) y Seaborn (Waskom, 2021).

**Interpretación.** La nube de puntos sube hacia la derecha: en los meses con más casos de Hurto a persona también suele haber más casos de Hurto de moto (ρ de Spearman = 0,49, una relación moderada). Los colores muestran que parte de esta relación coincide con la tendencia entre años: los meses de 2020 se concentran abajo a la izquierda y los de 2022 y 2023 hacia arriba y a la derecha, años en que crecieron los casos registrados de los dos delitos. Los meses de 2025 combinan muchos casos de Hurto a persona con casos de Hurto de moto más dispersos. Los dos puntos aislados son los meses atípicos del análisis univariado: abril de 2020 y diciembre de 2025. La relación indica que los casos se mueven juntos, no que una conducta cause la otra.

#### 4.2.6 Análisis por segmentos: comunas y corregimientos (MEData, 2020–2022)

**Figura 6**

*Casos registrados por comuna y corregimiento en Medellín, 2020–2022*

![Barras horizontales con los casos registrados en cada comuna y corregimiento entre 2020 y 2022](figures/crimes_by_zone_2020_2022.png)

*Nota.* Datos de MEData (Alcaldía de Medellín, 2025); no se comparan con las cifras del Ministerio de Defensa. Porcentajes sobre el total 2020–2022 (132.417 casos), que incluye 137 casos sin comuna (0,10 %) que no se muestran. Azul = comuna; naranja = corregimiento. Totales absolutos, sin ajustar por población. Elaboración propia con Matplotlib (Hunter, 2007).

**Interpretación.** Entre 2020 y 2022 el archivo por comuna de MEData registra 132.417 casos, y solo 137 (0,10 %) no tienen comuna; por lo tanto, casi todos los 5.762 casos sin comuna del archivo corresponden a 2023. Las 16 comunas reúnen el 95,87 % de los casos y los 5 corregimientos el 4,02 %. Los casos están concentrados: la comuna 10 tiene 30.585 (23,10 %), más del doble que la comuna 11 (14.980; 11,31 %), y junto con las comunas 11, 14 y 16 suma el 53,03 % del total. En la comuna 10 predomina Hurto a persona (89,9 % de sus casos), mientras que en las comunas 4, 7 y 9 Hurto de moto tiene un peso mayor (entre 18,8 % y 23,1 %). Los corregimientos ocupan casi todos los últimos puestos; el corregimiento 60 (2.170 casos) supera a las comunas 1 y 2. Son totales absolutos, sin ajustar por población ni por actividad de cada zona, así que no indican en qué zona es mayor el riesgo.

---

## 5. Respuesta a la pregunta analítica y hallazgos clave

### 5.1 Respuesta a la pregunta analítica

Según el Ministerio de Defensa, los delitos con más casos registrados en Medellín entre 2020 y 2025 fueron Hurto a persona (152.747; 73,20 %) y Hurto de moto (33.092; 15,86 %), que reúnen el 89,06 % de los 208.675 casos, en un orden casi constante cada año. El total anual de casos registrados subió de 25.692 en 2020 a un máximo de 43.059 en 2023 y bajó a 33.765 en 2025: 31,4 % más que en 2020 y 21,6 % menos que en 2023. Hurto a persona siguió esa forma (+40,2 % entre 2020 y 2025) y los casos registrados de Hurto de moto crecieron 18,7 %; Extorsión no tuvo caídas anuales (+53,3 %), y Hurto a residencia (−9,9 %) y Homicidio (−9,0 %) registraron menos casos que en 2020.

### 5.2 Respuestas a las subpreguntas

1. Hurto a persona (73,20 %) y Hurto de moto (15,86 %) suman el 89,06 % de los 208.675 casos registrados; les sigue Hurto a residencia (4,79 %).
2. Casi sí: los puestos 1 a 3, 6 y 7 no cambiaron; solo en 2025 Extorsión (972 casos) pasó al 4.º puesto y Hurto de carro (926) al 5.º.
3. Entre 2020 y 2025 aumentaron los casos registrados de Extorsión (+53,3 %), Hurto a persona (+40,2 %) y Hurto de moto (+18,7 %); bajaron los de Hurto a residencia (−9,9 %) y Homicidio (−9,0 %), y los de Hurto de carro quedaron casi iguales (−0,4 %). Frente a 2021, Hurto a persona en 2025 aumentó solo 5,2 %.
4. Los mayores aumentos ocurrieron en 2021–2023 (Hurto a persona +33,3 % en 2021; Extorsión +40,2 % en 2023) y las mayores caídas en 2024–2025 (Hurto a persona −22,4 % en 2024; Hurto de moto −22,2 % en 2025).
5. En la mayoría de las conductas el reparto es bastante parejo: el mes pico concentra entre el 9 % y el 14 % de los casos del año (reparto igual = 8,3 %). Extorsión es una excepción, con meses pico de 24,3 % (2020) y 19,5 % (2022).

### 5.3 Hallazgos clave

**Hallazgo 1. Dos delitos concentran casi 9 de cada 10 casos registrados.**
- **Qué se encontró:** Hurto a persona y Hurto de moto suman el 89,06 % de los casos registrados entre 2020 y 2025.
- **Evidencia:** 152.747 casos de Hurto a persona (73,20 %) y 33.092 de Hurto de moto (15,86 %), de un total de 208.675 (tabla 2 y figura 1).
- **Qué implica:** los cambios en estas dos conductas definen casi por completo la evolución del total de casos registrados en Medellín, así que cualquier lectura del total debe empezar por ellas.

**Hallazgo 2. Los casos registrados subieron hasta 2023 y luego bajaron.**
- **Qué se encontró:** el total anual de casos registrados creció entre 2020 y 2023 y cayó en 2024 y 2025.
- **Evidencia:** 25.692 casos en 2020, 43.059 en 2023 y 33.765 en 2025 (tabla 4 y figuras 3 y 4).
- **Qué implica:** el resultado depende del año base: frente a 2021, Hurto a persona en 2025 aumentó solo 5,2 %.

**Hallazgo 3. Extorsión no tuvo ninguna caída anual.**
- **Qué se encontró:** los casos registrados de Extorsión subieron o se mantuvieron cada año, y en 2025 pasó al 4.º puesto.
- **Evidencia:** 634 casos en 2020 y 972 en 2025 (+53,3 %); variación mínima de +0,3 % en 2021 (secciones 4.2.1 y 4.2.3, figura 4).
- **Qué implica:** aunque pesa poco (2,30 %), es la única conducta que subió de puesto; conviene seguirla por separado.

**Hallazgo 4. Reparto mensual parejo, con un mes atípico en el año base.**
- **Qué se encontró:** en la mayoría de las conductas ningún mes concentra gran parte del año, pero abril de 2020 fue muy bajo.
- **Evidencia:** el mes pico concentra entre el 9 % y el 14 % de los casos del año. Abril de 2020 fue el mes con menos casos en 6 de las 7 conductas y fue atípico en Hurto a persona (501 casos, frente a una media mensual de 2.121,49) (secciones 4.1.2 y 4.2.4, figuras 2 y 5).
- **Qué implica:** un mes atípico puede bajar el total de un año; como abril de 2020 está en el año base, las variaciones 2020–2025 deben leerse con cautela.

**Hallazgo 5. En MEData, cuatro comunas reúnen más de la mitad de los casos registrados (2020–2022).**
- **Qué se encontró:** los casos registrados en MEData se concentran en pocas comunas.
- **Evidencia:** de 132.417 casos, la comuna 10 registra 30.585 (23,10 %) y las comunas 10, 11, 14 y 16 suman el 53,03 %; en la comuna 10, Hurto a persona es el 89,9 % de sus casos. Solo 137 casos (0,10 %) no tienen comuna (sección 4.2.6, figura 6).
- **Qué implica:** son totales absolutos de otra fuente, sin ajustar por población: muestran dónde se registran más casos, no dónde es mayor el riesgo, y no se comparan con las cifras del Ministerio.

---

## 6. Recomendaciones

1. **Separar las dos conductas principales del total.** Mostrar Hurto a persona y Hurto de moto por separado del total en los reportes de seguimiento, porque concentran el 89,06 % de los casos registrados (hallazgo 1).
2. **Comparar con más de un año de referencia.** Mostrar la serie completa y no solo el cambio frente a 2020, ya que el resultado cambia según el año base. La relación entre los pocos casos de 2020 y la pandemia es solo una hipótesis (hallazgos 2 y 4).
3. **Hacer un seguimiento mensual propio de Extorsión.** Separar su crecimiento entre años de su patrón mensual (índice de 67,4 en enero y 145,4 en diciembre) (hallazgo 3).
4. **Verificar los meses atípicos con la fuente.** Confirmar abril de 2020 y diciembre de 2025 en Hurto de moto antes de usarlos en conclusiones (hallazgo 4).
5. **Presentar las cifras por comuna como totales absolutos de MEData.** Mantenerlas separadas de las del Ministerio y no clasificar comunas por riesgo hasta contar con su población para calcular tasas (hallazgo 5).

---

## 7. Limitaciones y próximos pasos

### 7.1 Limitaciones

- **Sesgo de registro:** son casos denunciados; hay subregistro, y los casos no denunciados no aparecen.
- **Fuentes:** las cifras del Ministerio y de la Alcaldía no coinciden (en Hurto a residencia 2020 el Ministerio registra 58,6 % menos casos), por eso no se mezclan.
- **Cobertura territorial:** por comuna solo se usa MEData 2020–2022; el archivo llega a noviembre de 2023 y casi todos sus 5.762 casos sin comuna son de 2023.
- **Variables faltantes:** sin población no se calcularon tasas (ni por ciudad ni por comuna); la tasa nacional de homicidios del Banco Mundial llega solo a 2023.
- **Fecha de corte:** datos del Ministerio descargados el 2 de diciembre de 2026; las fuentes pueden actualizar sus cifras después de esa fecha.
- **Asociaciones:** las correlaciones entre conductas son entre débiles y moderadas (la más alta, 0,49, entre Hurto a persona y Hurto de moto) y pueden deberse en parte a que los casos registrados de varias conductas subieron juntos entre 2020 y 2023; no indican que una conducta cause otra.
- **Conductas con pocos casos:** las variaciones y los índices mensuales de Hurto de semoviente no son interpretables por su base baja.

### 7.2 Próximos pasos

1. Obtener población oficial de la ciudad y de cada comuna para calcular tasas.
2. Actualizar la serie con 2026 y repetir ranking y variaciones.
3. Analizar la estacionalidad de Extorsión sin su crecimiento entre años.
4. Buscar una fuente por comuna con cobertura completa hasta 2025.

---

## Referencias

Alcaldía de Medellín. (2025). *Consolidado cantidad de casos criminalidad en comunas por año* [Conjunto de datos]. Datos Abiertos Colombia. https://www.datos.gov.co/dataset/Consolidado-cantidad-de-casos-criminalidad-en-comu/wtnd-h3vi

Anthropic. (2026). *Claude* (versión Claude Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Banco Mundial. (s. f.). *Homicidios intencionales (por cada 100.000 personas)* [Indicador VC.IHR.PSRC.P5]. https://datos.bancomundial.org/indicador/vc.ihr.psrc.p5

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Ministerio de Defensa Nacional. (2026a). *Extorsión* [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/q2ib-t9am

Ministerio de Defensa Nacional. (2026b). *Homicidio* [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/m8fd-ahd9

Ministerio de Defensa Nacional. (2026c). *Hurto a residencias* [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/7mn7-vzqp

Ministerio de Defensa Nacional. (2026d). *Hurto a vehículos* [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/csb4-y6v2

Ministerio de Defensa Nacional. (2026e). *Hurto abigeato* [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/p88b-5ac7

Ministerio de Defensa Nacional. (2026f). *Hurto personas* [Conjunto de datos]. Datos Abiertos Colombia. Recuperado el 2 de diciembre de 2026, de https://www.datos.gov.co/d/4rxi-8m8d

The pandas development team. (2026). *pandas* (versión 3.1.1) [Software]. https://pandas.pydata.org

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021
