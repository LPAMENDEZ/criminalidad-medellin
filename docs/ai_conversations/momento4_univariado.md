# Momento 4 – Análisis univariado

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 4 (Análisis univariado), prompt 3

El texto completo del prompt está en `prompts.md`, apartado 4, prompt 3.

---

## Respuesta de la IA

Este es el código para pegar en el notebook. No modifiqué ningún archivo. Ninguna celda cambia annual ni monthly: groupby, los filtros con [...] y assign crean objetos nuevos. Las celdas usan pd, plt, sns y FIGURES, que ya cargaste en la celda de carga.

Celda 1a. Tabla de frecuencias de conducta (en casos)

# Frecuencia absoluta: suma de la columna casos por conducta (2020–2025).
# Se suma porque cada fila de annual ya trae un total de casos.
frec_abs = annual.groupby("conducta")["casos"].sum().sort_values(ascending=False)
total_casos = frec_abs.sum()

# Tabla de frecuencias: absoluta, relativa (%) y relativa acumulada (%)
tabla_frec = pd.DataFrame({
    "frec_absoluta": frec_abs,
    "frec_relativa_pct": frec_abs / total_casos * 100,
})
# La acumulada se calcula sobre el porcentaje sin redondear, para que termine en 100
tabla_frec["frec_rel_acum_pct"] = tabla_frec["frec_relativa_pct"].cumsum()

print("Total de casos 2020–2025:", total_casos)
display(tabla_frec.round(2))

# Comprobaciones
print("Suma de frecuencias relativas:", round(tabla_frec["frec_relativa_pct"].sum(), 2))
print("¿El total anual coincide con el total mensual?", total_casos == monthly["casos"].sum())
Qué observar:

La tabla queda ordenada de mayor a menor. La primera fila es el delito con más casos, que responde la primera parte de la pregunta analítica.
En frec_relativa_pct, compara la primera conducta con las demás. Fíjate si una sola concentra una parte muy grande del total.
En frec_rel_acum_pct, busca en qué fila se pasa del 80 % o del 90 %. Así sabes cuántas conductas reúnen casi todos los casos.
La suma de frecuencias relativas debe dar 100.
La comparación con monthly debe dar True. Si da False, no sigas: avísame, porque los dos archivos no cuadrarían entre sí.
Celda 1b. Por qué value_counts() no cuenta casos en annual
value_counts() cuenta filas, no suma valores. En annual cada fila es un año de una conducta, y la columna casos ya trae el total de ese año. Entonces annual["conducta"].value_counts() responde "¿en cuántas filas aparece cada conducta?" y no "¿cuántos casos tiene?". Como las 7 conductas aparecen en los 6 años, todas tendrían la misma frecuencia, y eso no dice nada sobre los delitos. value_counts() solo contaría casos si cada fila fuera un caso, como en una base de microdatos. Donde sí sirve aquí es para comprobar la estructura: que cada conducta tenga el mismo número de filas.


# 1. Conteo de FILAS por conducta en annual (estructura, no casos)
print("Filas por conducta en annual:")
print(annual["conducta"].value_counts())
print()

# 2. Proporción de filas por conducta (normalize=True)
print("Proporción de filas por conducta en annual:")
print(annual["conducta"].value_counts(normalize=True).round(4))
print()

# 3. Estructura de monthly: filas por conducta y filas por año
print("Filas por conducta en monthly:")
print(monthly["conducta"].value_counts())
print()
print("Filas por año en monthly:")
print(monthly["anio"].value_counts().sort_index())
print()

# 4. Contraste: contar filas frente a sumar casos
contraste = pd.DataFrame({
    "filas (value_counts)": annual["conducta"].value_counts(),
    "casos (suma)": frec_abs,
}).sort_values("casos (suma)", ascending=False)
display(contraste)
Qué observar:

Con la estructura que describiste (6 años × 7 conductas), annual debería dar 6 filas por conducta y monthly 72 (6 años × 12 meses). Si una conducta da otro número, falta o sobra alguna fila.
Con normalize=True todas las proporciones deberían ser iguales (1/7 ≈ 0,1429). Eso confirma un panel balanceado, no que los delitos pesen igual.
En monthly, cada año debería tener 84 filas (12 meses × 7 conductas).
En la tabla de contraste, la columna de filas es igual para todas las conductas y la de casos es muy distinta. Esa diferencia es el argumento para usar groupby().sum().
Celda 1c. Gráfica de conducta: barras horizontales ordenadas

# Copia ordenada de menor a mayor: barh dibuja de abajo hacia arriba,
# así la conducta con más casos queda arriba
datos_graf = tabla_frec.sort_values("frec_absoluta")

fig, ax = plt.subplots(figsize=(9, 5))
ax.barh(datos_graf.index, datos_graf["frec_absoluta"], color="#2F6EBA", height=0.6)

# Etiquetas "total (pct %)" con formato colombiano: punto de miles y coma decimal
etiquetas = (
    datos_graf["frec_absoluta"].map("{:,}".format).str.replace(",", ".")
    + " ("
    + datos_graf["frec_relativa_pct"].round(1).astype(str).str.replace(".", ",")
    + " %)"
)
ax.bar_label(ax.containers[0], labels=etiquetas, padding=3, fontsize=9)

ax.set_title("Casos registrados por conducta en Medellín, 2020–2025")
ax.set_xlabel("Casos registrados 2020–2025 (número de casos)")
ax.set_ylabel("Conducta")
ax.set_xlim(0, datos_graf["frec_absoluta"].max() * 1.3)  # espacio para las etiquetas
ax.grid(axis="x", color="0.9")
ax.set_axisbelow(True)
ax.spines[["top", "right"]].set_visible(False)
fig.text(0.01, -0.02, "Fuente: Ministerio de Defensa Nacional.", fontsize=8, color="0.4")

plt.tight_layout()
plt.savefig(FIGURES / "crimes_total_by_type_2020_2025.png", dpi=150, bbox_inches="tight")
plt.show()
Qué observar:

La longitud de cada barra es el total de casos. Compara la barra superior con la segunda: ¿cuántas veces más larga es?
Las barras pequeñas pueden verse casi vacías. Para esas conductas, lee la etiqueta numérica, que da el valor exacto.
Revisa que los números de las etiquetas coincidan con la tabla de la celda 1a.
No lleva leyenda porque hay una sola serie (casos) y cada barra tiene su nombre en el eje.
La escala empieza en 0 y es lineal, a propósito: con barras no se usa escala logarítmica, porque se pierde la comparación por longitud.
Celda 2a. Medidas de tendencia central, dispersión y posición de los casos mensuales

# Funciones de cuartiles para usarlas dentro de agg
def q1(s):
    return s.quantile(0.25)

def q3(s):
    return s.quantile(0.75)

# Una fila por conducta, con 72 valores mensuales cada una.
# std usa ddof=1 (desviación estándar muestral), que es el valor por defecto de pandas.
stats_mensual = monthly.groupby("conducta")["casos"].agg(
    n="count",
    media="mean",
    mediana="median",
    desv_est="std",
    minimo="min",
    q1=q1,
    q3=q3,
    maximo="max",
)

# Rango y rango intercuartílico (RIC) como columnas nuevas
stats_mensual = stats_mensual.assign(
    rango=stats_mensual["maximo"] - stats_mensual["minimo"],
    ric=stats_mensual["q3"] - stats_mensual["q1"],
).sort_values("media", ascending=False)

display(stats_mensual.round(2))
Qué observar:

Primero mira que n sea 72 en todas las conductas. Si no, faltan meses.
Compara la media con la mediana en cada fila. Si la media es claramente mayor, hay meses con valores altos que la "jalan" (asimetría positiva). Si son parecidas, la distribución es más simétrica.
Mira el mínimo: un 0 indica meses sin casos registrados. Es más probable en las conductas pequeñas.
La desviación estándar y el RIC miden la dispersión. El RIC no se afecta por meses extremos y la desviación sí. Si la desviación es mucho mayor que el RIC, sospecha valores atípicos.
Estos valores no se pueden comparar entre conductas en números absolutos: una desviación de 50 es mucho para un delito pequeño y poco para Hurto a persona. Por eso sigue el coeficiente de variación.
Celda 2b. Coeficiente de variación por conducta

# CV = desviación estándar / media. Se expresa en % para leerlo mejor.
# Sirve para comparar la dispersión entre conductas con volúmenes muy distintos.
cv = (
    stats_mensual[["media", "desv_est"]]
    .assign(cv_pct=lambda d: d["desv_est"] / d["media"] * 100)
    .sort_values("cv_pct", ascending=False)
)
display(cv.round(2))
Qué observar:

El CV no tiene unidades. Un CV mayor significa que los casos mensuales varían más en proporción a su promedio.
Compara el orden de esta tabla con el de la tabla de frecuencias. La conducta con más casos no tiene por qué ser la más variable en términos relativos.
En las conductas con muy pocos casos al mes, el CV tiende a salir alto, porque una diferencia de 1 o 2 casos ya es mucho frente a una media pequeña. Interprétalo con cuidado.
La desviación se calcula con los 72 meses juntos. Si una conducta cambió mucho de un año a otro, eso también sube el CV, aunque sea estable dentro de cada año. Contrástalo luego con el análisis de la variación anual.
Celda 2c. Gráfica de los casos mensuales: diagramas de caja en dos paneles
Hurto a persona tiene muchos más casos que el resto. Con un solo eje, sus casos aplastarían las otras cajas hasta volverlas una línea. La escala logarítmica tampoco sirve, porque hay meses con 0 casos y el logaritmo de 0 no existe. Por eso se usan dos paneles, cada uno con su propia escala. No es un eje doble: son dos gráficas separadas, cada una con un solo eje.


from matplotlib.lines import Line2D

COLOR = "#2F6EBA"

# Orden de las cajas: de mayor a menor mediana (calculado en la celda 2a)
orden = stats_mensual.sort_values("mediana", ascending=False).index
otras = orden.drop("Hurto a persona")

# Subconjuntos nuevos (no modifican monthly)
m_persona = monthly[monthly["conducta"] == "Hurto a persona"]
m_otras = monthly[monthly["conducta"].isin(otras)]

# Estilo común: mediana negra, media como rombo blanco, atípicos como círculos grises
estilo = dict(
    orient="h", color=COLOR, showmeans=True,
    medianprops={"color": "black", "linewidth": 2},
    meanprops={"marker": "D", "markerfacecolor": "white",
               "markeredgecolor": "black", "markersize": 6},
    flierprops={"marker": "o", "markerfacecolor": "none",
                "markeredgecolor": "0.5", "markersize": 5},
)

fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(9, 7),
                               gridspec_kw={"height_ratios": [1, 5]})

sns.boxplot(data=m_persona, x="casos", y="conducta", order=["Hurto a persona"],
            width=0.5, ax=ax1, **estilo)
sns.boxplot(data=m_otras, x="casos", y="conducta", order=otras,
            width=0.6, ax=ax2, **estilo)

ax1.set_title("Hurto a persona (escala propia)", loc="left", fontsize=10)
ax2.set_title("Otras seis conductas (escala propia)", loc="left", fontsize=10)
for_ejes = None  # (sin bucle: se configura cada eje por separado)
ax1.set_xlabel("Casos por mes (número de casos)")
ax2.set_xlabel("Casos por mes (número de casos)")
ax1.set_ylabel("Conducta")
ax2.set_ylabel("Conducta")
ax1.grid(axis="x", color="0.9"); ax1.set_axisbelow(True)
ax2.grid(axis="x", color="0.9"); ax2.set_axisbelow(True)
ax1.spines[["top", "right"]].set_visible(False)
ax2.spines[["top", "right"]].set_visible(False)

# Leyenda manual: explica qué representa cada marca de la caja
leyenda = [
    Line2D([0], [0], color="black", linewidth=2, label="Mediana"),
    Line2D([0], [0], marker="D", color="w", markerfacecolor="white",
           markeredgecolor="black", markersize=6, label="Media"),
    Line2D([0], [0], marker="o", color="w", markerfacecolor="none",
           markeredgecolor="0.5", markersize=5, label="Mes atípico (fuera de 1,5 × RIC)"),
]
fig.legend(handles=leyenda, loc="lower center", ncol=3, frameon=False,
           bbox_to_anchor=(0.5, -0.04))

fig.suptitle("Distribución de los casos mensuales por conducta en Medellín, 2020–2025 (72 meses)")
fig.text(0.01, -0.08, "Fuente: Ministerio de Defensa Nacional. "
         "Los paneles tienen escalas distintas.", fontsize=8, color="0.4")

plt.tight_layout()
plt.savefig(FIGURES / "monthly_cases_boxplot_by_type_2020_2025.png", dpi=150, bbox_inches="tight")
plt.show()
Borra la línea for_ejes = None. Se me quedó por error y no hace nada.

Qué observar:

La línea negra (mediana): si está más cerca de un lado de la caja, la distribución es asimétrica hacia el otro lado.
El rombo (media) frente a la línea (mediana): si el rombo está a la derecha, hay meses altos que suben el promedio. Debe coincidir con lo que viste en la celda 2a.
El ancho de la caja es el RIC, donde está el 50 % central de los meses. Compara anchos solo dentro de un mismo panel, porque los dos paneles tienen escalas distintas.
Los círculos son meses atípicos. Anota a qué conducta pertenecen y si están del lado alto o del bajo. Luego puedes buscar en monthly en qué año y mes ocurrieron.
Si la caja de una conducta pequeña (por ejemplo Hurto de semoviente) queda muy aplastada contra 0, lee sus valores en la tabla de la celda 2a.
Figuras propuestas
Nombre del archivo	Tipo de gráfica	Variable	Por qué ese tipo de gráfica
crimes_total_by_type_2020_2025.png	Barras horizontales ordenadas, con etiqueta "total (pct %)"	conducta (cualitativa nominal), medida por la suma de casos	Compara magnitudes entre categorías sin orden natural. Las barras horizontales dejan leer los nombres largos y el orden de mayor a menor muestra el ranking. Las etiquetas dan el valor de las barras pequeñas.
monthly_cases_boxplot_by_type_2020_2025.png	Diagramas de caja horizontales en dos paneles con escalas propias	Casos mensuales (cuantitativa discreta), por conducta	Muestra en una sola figura la mediana, la media, el RIC, el rango y los atípicos de cada conducta, que son las medidas de la celda 2a. Separar Hurto a persona evita que aplaste a las demás. No se usa escala logarítmica porque hay meses con 0 casos.
Cuando ejecutes las celdas, pásame las salidas y escribimos juntas la interpretación con tus cifras.

---

## Ajustes al código antes de ejecutarlo

- Se eliminó la línea `for_ejes = None` de la figura 2 (la propia IA indicó que era un error).
- Se agregó `display(monthly.groupby("conducta")["casos"].describe().round(2))` en la celda de medidas, porque la guía pide `describe()`; sus valores coinciden con los de `agg()`.
- En la figura 1 se cambió el redondeo del porcentaje de `.round(1)` a `.round(2)`, para que Hurto de semoviente no aparezca como "0,0 %".
- Se agregó una celda que identifica los meses atípicos con la regla de 1,5 × RIC.

## Verificación propia (notebook)

| Comprobación | Resultado |
|---|---|
| Total de casos 2020–2025 | 208.675 |
| Total anual = total mensual | True |
| Suma de frecuencias relativas | 100,0 |
| Filas por conducta | 6 en `annual`, 72 en `monthly`; 84 filas por año en `monthly` |
| `describe()` frente a `agg()` | Mismos valores |
| Hurto a persona: media / mediana | 2.121,49 / 2.169,5 |
| Hurto de moto: media / mediana | 459,61 / 476,5 |
| CV más alto (sin Hurto de semoviente) | Extorsión, 43,82 % |
| CV más bajo | Hurto a residencia, 17,99 % |
| Meses atípicos | Hurto a persona abr-2020 (501), Hurto de carro abr-2020 (21), Extorsión dic-2020 (154), Hurto de moto dic-2025 (156) |
| Ejecución completa del notebook | Sin errores, celdas numeradas en orden |
