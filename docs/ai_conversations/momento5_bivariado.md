# Momento 5 – Análisis bivariado, por segmentos y visualización

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartados de la bitácora:** 5 (Análisis bivariado), prompt 1; 6 (Visualización), prompts 1 y 2

El texto completo de los prompts está en `prompts.md`, apartados 5 y 6.

---

## Apartado 5, prompt 1 – Respuesta de la IA (tablas del análisis bivariado)

Revisé el notebook para usar los mismos nombres que ya tienes (annual, monthly, comunas, display, CONDUCTAS). No cambié ningún archivo. Las 6 celdas usan solo pandas y no modifican los DataFrames originales.

Celda 1. Subpregunta 2: ranking de conductas por año

# 1. Comprobar que ranking_anio coincide con un ranking calculado desde casos.
#    method="min": si dos conductas empatan, ambas reciben el mismo puesto.
rank_calc = annual.groupby("anio")["casos"].rank(ascending=False, method="min").astype(int)
print("¿ranking_anio coincide con el calculado?", (rank_calc == annual["ranking_anio"]).all())
print("¿Hay 7 puestos distintos cada año (sin empates)?",
      annual.groupby("anio")["ranking_anio"].nunique().eq(7).all())
print()

# 2. Orden de cada año: filas = puesto, columnas = año, celdas = conducta
orden_anual = annual.pivot_table(index="ranking_anio", columns="anio",
                                 values="conducta", aggfunc="first")
display(orden_anual)

# 3. Puesto de cada conducta: filas = conducta, columnas = año (1 = más casos)
ranking = annual.pivot_table(index="conducta", columns="anio",
                             values="ranking_anio", aggfunc="first").sort_values(2020)
display(ranking)

# 4. ¿Quién cambió de puesto? diff(axis=1) compara cada año con el anterior:
#    negativo = subió en el ranking, positivo = bajó, 0 = se quedó igual.
cambios = ranking.diff(axis=1)
display(cambios)

resumen_rank = pd.DataFrame({
    "puesto_2020": ranking[2020],
    "puesto_2025": ranking[2025],
    "mejor_puesto": ranking.min(axis=1),
    "peor_puesto": ranking.max(axis=1),
    "anios_con_cambio": (cambios.drop(columns=2020) != 0).sum(axis=1),
})
resumen_rank["cambio_de_puesto"] = resumen_rank["anios_con_cambio"] > 0
display(resumen_rank)
Qué observar:

Las dos comprobaciones deben dar True. Si la segunda da False, hay un empate en algún año y la tabla orden_anual mostrará solo una de las conductas empatadas en ese puesto.
En orden_anual lee cada columna de arriba abajo: es el orden de ese año. Si las 6 columnas son iguales, el orden se mantuvo.
En cambios, la columna 2020 sale vacía porque no tiene año anterior. Un −1 significa que la conducta subió un puesto ese año.
En resumen_rank, cambio_de_puesto = False quiere decir que la conducta tuvo el mismo puesto los 6 años. Fíjate sobre todo si los primeros puestos son estables.
Un cambio de puesto entre dos conductas con casos parecidos pesa poco. Confírmalo con los casos de la celda 2.
Celda 2. Subpregunta 3: casos por año y cambio 2020 → 2025

UMBRAL = 30  # criterio de base baja (se usa también en la celda 3)

# 1. Casos por conducta y año
casos_anio = annual.pivot_table(index="conducta", columns="anio",
                                values="casos", aggfunc="sum")
casos_anio = casos_anio.sort_values(2025, ascending=False)
display(casos_anio)
print("Total por año (las 7 conductas):")
print(casos_anio.sum())
print()

# 2. Cambio absoluto y porcentual entre 2020 y 2025
cambio_20_25 = pd.DataFrame({
    "casos_2020": casos_anio[2020],
    "casos_2025": casos_anio[2025],
})
cambio_20_25["cambio_abs"] = cambio_20_25["casos_2025"] - cambio_20_25["casos_2020"]
cambio_20_25["cambio_pct"] = cambio_20_25["cambio_abs"] / cambio_20_25["casos_2020"] * 100
# Se aplica el mismo criterio de base baja a 2020: el % no se interpreta si 2020 < 30
cambio_20_25["base_baja_2020"] = cambio_20_25["casos_2020"] < UMBRAL
cambio_20_25["cambio_pct"] = cambio_20_25["cambio_pct"].mask(cambio_20_25["base_baja_2020"])

# 3. Año con más casos y año con menos casos (idxmax/idxmin devuelven el primero si hay empate)
cambio_20_25["anio_max"] = casos_anio.idxmax(axis=1)
cambio_20_25["anio_min"] = casos_anio.idxmin(axis=1)

display(cambio_20_25.sort_values("cambio_abs").round(1))
Qué observar:

El signo de cambio_abs dice si la conducta terminó 2025 con más casos (+) o con menos casos (−) que en 2020.
No compares solo porcentajes. Un +50 % sobre 40 casos son 20 casos, y un +10 % sobre 20.000 son 2.000.
Si cambio_pct sale vacío, el valor de 2020 era menor que 30. Le apliqué el mismo criterio de base baja de la subpregunta 4; si prefieres no hacerlo, quita la línea del mask.
2020 tuvo meses atípicos (por ejemplo, abril en Hurto a persona y Hurto de carro), así que usarlo como punto de partida puede agrandar el cambio. Mira anio_max y anio_min para saber si 2020 y 2025 son extremos o están en medio de la serie.
Comparar solo dos años no muestra lo que pasó entre ellos. La celda 3 completa esa parte.
Celda 3. Subpregunta 4: variación anual con base baja marcada

# 1. Copia ordenada con los casos del año anterior (shift dentro de cada conducta)
var = annual.sort_values(["conducta", "anio"]).assign(
    casos_anterior=lambda d: d.groupby("conducta")["casos"].shift(1)
)
var["cambio_abs"] = var["casos"] - var["casos_anterior"]
var["base_baja"] = var["casos_anterior"] < UMBRAL   # en 2020 da False porque no hay año anterior
var = var[var["anio"] > 2020]                          # 2020 no tiene variación

# Comprobación: la columna variacion_anual_pct coincide con un cálculo propio.
# where(> 0) evita dividir entre 0.
calc = var["cambio_abs"] / var["casos_anterior"].where(var["casos_anterior"] > 0) * 100
print("Diferencia máxima con variacion_anual_pct:",
      (calc - var["variacion_anual_pct"]).abs().max())
print("Celdas con base baja:", var["base_baja"].sum())
print()

# 2. Tabla para leer: el % con 1 decimal, o el texto "base baja"
var["variacion_txt"] = (var["variacion_anual_pct"].round(1).astype("string")
                        .mask(var["base_baja"], "base baja"))
display(var.pivot_table(index="conducta", columns="anio",
                        values="variacion_txt", aggfunc="first"))

# 3. Año de mayor aumento y de mayor caída, sin base baja y sin valores vacíos
validas = var[~var["base_baja"]].dropna(subset=["variacion_anual_pct"])
fila_max = validas.loc[validas.groupby("conducta")["variacion_anual_pct"].idxmax()].set_index("conducta")
fila_min = validas.loc[validas.groupby("conducta")["variacion_anual_pct"].idxmin()].set_index("conducta")

extremos = pd.DataFrame({
    "anios_validos": validas.groupby("conducta")["anio"].count(),
    "anio_mayor_aumento": fila_max["anio"],
    "mayor_aumento_pct": fila_max["variacion_anual_pct"],
    "mayor_aumento_casos": fila_max["cambio_abs"],
    "anio_mayor_caida": fila_min["anio"],
    "mayor_caida_pct": fila_min["variacion_anual_pct"],
    "mayor_caida_casos": fila_min["cambio_abs"],
})
display(extremos.round(1))
Qué observar:

La diferencia máxima debe ser 0 o casi 0. Así confirmas que variacion_anual_pct está en porcentaje y se calculó contra el año anterior.
En la tabla de texto, cada base baja es una celda que no se interpreta. Si una conducta (probablemente Hurto de semoviente) tiene todos sus años en base baja, no saldrá en extremos.
Lee mayor_aumento_pct y mayor_caida_pct junto a sus columnas de casos. Un porcentaje alto con pocos casos pesa menos que uno moderado con miles de casos.
Si mayor_aumento_pct es negativo, esa conducta bajó todos los años y su "mayor aumento" es en realidad la caída más pequeña. Si mayor_caida_pct es positivo, pasa lo contrario: subió todos los años.
Mira si varias conductas tienen su mayor aumento o su mayor caída en el mismo año. Puedes describirlo como una coincidencia en el tiempo, pero no explica por qué ocurrió.
Celda 4. Subpregunta 5: reparto de los casos entre los meses

MESES = {1: "ene", 2: "feb", 3: "mar", 4: "abr", 5: "may", 6: "jun",
         7: "jul", 8: "ago", 9: "sep", 10: "oct", 11: "nov", 12: "dic"}

# 1. Promedio de cada mes del año (cada celda promedia 6 valores: 2020 a 2025)
prom_mes = monthly.pivot_table(index="mes", columns="conducta",
                               values="casos", aggfunc="mean")
display(prom_mes.rename(index=MESES).round(1))

# 2. Índice mensual: promedio del mes / promedio de los 12 meses × 100.
#    100 = mes típico; 115 = 15 % por encima; 85 = 15 % por debajo.
#    Sirve para comparar conductas con volúmenes muy distintos.
indice_mes = prom_mes / prom_mes.mean() * 100
display(indice_mes.rename(index=MESES).round(1))

# 3. Mes más alto y mes más bajo de cada año (si hay empate, idxmax/idxmin toman el primer mes)
idx_alto = monthly.groupby(["conducta", "anio"])["casos"].idxmax()
idx_bajo = monthly.groupby(["conducta", "anio"])["casos"].idxmin()
mes_alto = monthly.loc[idx_alto].pivot_table(index="conducta", columns="anio",
                                             values="mes", aggfunc="first")
mes_bajo = monthly.loc[idx_bajo].pivot_table(index="conducta", columns="anio",
                                             values="mes", aggfunc="first")
print("Mes con más casos en cada año:")
display(mes_alto.apply(lambda col: col.map(MESES)))
print("Mes con menos casos en cada año:")
display(mes_bajo.apply(lambda col: col.map(MESES)))

# 4. ¿Qué tan concentrado está el año? % de los casos anuales que cae en el mes pico.
#    Si el reparto fuera perfectamente parejo, cada mes tendría 100/12 = 8,3 %.
reparto = monthly.groupby(["conducta", "anio"])["casos"].agg(total="sum", maximo="max")
reparto["pct_mes_pico"] = reparto["maximo"] / reparto["total"] * 100
display(reparto["pct_mes_pico"].unstack().round(1))
Qué observar:

En indice_mes busca los valores que se alejan de 100. Un mes cuenta como "alto" o "bajo" de forma consistente si se repite en varias conductas o si mes_alto / mes_bajo lo muestran en varios años.
El promedio es sensible a los atípicos. Abril de 2020 baja el promedio de abril en Hurto a persona y Hurto de carro, y diciembre de 2025 sube el de diciembre en Hurto de moto. Antes de concluir algo sobre esos meses, revisa si el patrón se ve en los otros años de mes_alto y mes_bajo.
En pct_mes_pico, un valor cercano a 8,3 % indica un año repartido de forma pareja. Valores muy por encima indican un mes pico.
Hurto de semoviente tiene pocos casos y muchos meses empatados. En esa conducta, mes_bajo toma el primer mes empatado y no es informativo. Si algún año tuvo 0 casos, pct_mes_pico saldrá vacío.
Esto solo describe cuándo se registran más casos. No explica por qué.
Celda 5. Correlación de los casos mensuales entre conductas
Método recomendado: Spearman. Mide si dos conductas suben y bajan juntas usando el orden de los valores (rangos), no los valores exactos. Es la opción adecuada aquí por tres razones:

Hay meses atípicos (abril y diciembre de 2020, diciembre de 2025). En Pearson un solo mes extremo puede subir o bajar mucho el coeficiente.
Los conteos mensuales no tienen por qué seguir una relación lineal ni una distribución normal.
Hurto de semoviente tiene muchos valores pequeños repetidos.
Calculo también Pearson solo para comparar.


# 1. Tabla ancha: una fila por mes (72) y una columna por conducta
casos_mes = monthly.pivot_table(index=["anio", "mes"], columns="conducta",
                                values="casos", aggfunc="sum")
print("Forma de la tabla:", casos_mes.shape)   # debe ser (72, 7)

# 2. Matrices de correlación
corr_spearman = casos_mes.corr(method="spearman")
corr_pearson = casos_mes.corr(method="pearson")
print("Spearman:")
display(corr_spearman.round(2))

# 3. Diferencia Pearson − Spearman: muestra dónde pesan más los valores extremos
print("Diferencia Pearson − Spearman:")
display((corr_pearson - corr_spearman).round(2))

# 4. Los 21 pares, cada uno una sola vez, ordenados por fuerza (valor absoluto)
def pares_unicos(matriz):
    s = matriz.rename_axis(index="conducta_1", columns="conducta_2").stack()
    return s[s.index.get_level_values("conducta_1") < s.index.get_level_values("conducta_2")]

pares = pd.DataFrame({"spearman": pares_unicos(corr_spearman),
                      "pearson": pares_unicos(corr_pearson)})
display(pares.sort_values("spearman", key=lambda s: s.abs(), ascending=False).round(2))
Qué observar:

La forma debe ser (72, 7) y la diagonal de la matriz debe ser 1.
Como guía: |r| < 0,3 es débil, de 0,3 a 0,7 es moderada y > 0,7 es fuerte. El signo + indica que las dos conductas suben y bajan juntas, y el − que se mueven en sentidos contrarios.
Una diferencia grande entre Pearson y Spearman en un par (por ejemplo, mayor que 0,15) indica que los meses atípicos influyen en ese par.
Cuidado con las tendencias: si dos conductas aumentan a lo largo de 2020–2025, saldrán correlacionadas aunque no tengan relación entre sí. La correlación solo dice que se mueven juntas en el tiempo; no indica que una conducta cause la otra.
En los pares con Hurto de semoviente, el coeficiente se apoya en pocos casos y muchos empates, así que interprétalos con cautela.
Celda 6. Análisis por comunas y corregimientos (Alcaldía, 2020–2022)

# 1. Solo años completos (sin 2023). Es un subconjunto nuevo: comunas no cambia.
com = comunas[comunas["anio"].between(2020, 2022)]
total_com = com["casos"].sum()
sin_dato = com.loc[com["codigo_comuna"].isna(), "casos"].sum()

print("Años incluidos:", sorted(com["anio"].unique()))
print("Total de casos 2020–2022 (Alcaldía):", total_com)
print(f"Sin dato de zona: {sin_dato} casos ({sin_dato / total_com * 100:.2f} % del total)")
print()

# 2. Total por zona, sin las filas "Sin dato" (que quedan aparte)
zonas = (com.dropna(subset=["codigo_comuna"])
            .groupby("codigo_comuna")["casos"].sum()
            .to_frame("casos"))
zonas["tipo"] = ["Comuna" if c < 50 else "Corregimiento" for c in zonas.index]
zonas["pct_del_total"] = zonas["casos"] / total_com * 100            # incluye Sin dato en la base
zonas["pct_con_zona"] = zonas["casos"] / zonas["casos"].sum() * 100  # solo casos con zona conocida

print("Número de zonas:", len(zonas), "(se esperan 21: 16 comunas + 5 corregimientos)")
print("¿Zonas + Sin dato = total?", zonas["casos"].sum() + sin_dato == total_com)
display(zonas.sort_values("casos", ascending=False).round(2))

# 3. Comunas frente a corregimientos
display(zonas.groupby("tipo")[["casos", "pct_del_total"]].sum().round(2))

# 4. Las 10 zonas con más casos y su reparto por conducta
top10 = zonas.nlargest(10, "casos")
display(top10.round(2))
display(com[com["codigo_comuna"].isin(top10.index)]
        .pivot_table(index="codigo_comuna", columns="conducta",
                     values="casos", aggfunc="sum", fill_value=0)
        .loc[top10.index])
Qué observar:

Las dos comprobaciones deben dar 21 zonas y True. Usa el porcentaje de "Sin dato" en el texto del informe: es la parte de los casos que no se puede ubicar en ninguna zona.
Hay dos porcentajes. pct_del_total incluye "Sin dato" en la base y pct_con_zona no. Cuando cites una cifra, aclara cuál usas.
En top10, mira si los primeros puestos concentran una parte grande del total o si los casos están repartidos entre muchas zonas.
En la tabla por conducta, revisa si una zona aparece arriba por una sola conducta (por ejemplo, Hurto a persona) o por varias.
Estas cifras son de MEData (Alcaldía) y no coinciden con las del Ministerio de Defensa. No las compares en una misma tabla. Además, son totales absolutos: una zona con más población puede tener más casos, así que esta tabla no dice qué zona es "más peligrosa".
Las celdas dependen de las de carga y validación. La celda 3 usa UMBRAL, que se define en la celda 2, así que ejecútalas en orden. Cuando tengas las salidas, pégamelas y te ayudo a interpretarlas antes de pasar a las figuras.

---

## Apartado 6, prompt 1 – Respuesta de la IA (alternativas y código de las figuras)

Las 4 figuras funcionan. Ejecuté el código con tus datos en una carpeta temporal y revisé cada imagen. Las cinco variables (casos_anio, var, casos_mes, corr_spearman y zonas) terminan sin cambios: lo comprobé con .equals(). No modifiqué ningún archivo del repositorio.

Antes de pegar el código:

Ejecuta primero las celdas de las secciones 5.2, 5.3, 5.5 y 5.6, porque el código también usa UMBRAL (celda 5.2) y com, total_com y sin_dato (celda 5.6). Así el umbral de 30 casos y los 137 casos sin comuna salen de las variables y no van escritos a mano.
Los años de los títulos también salen de los datos.
Celda previa: formato colombiano (pégala una sola vez, antes de la figura a)

from matplotlib.ticker import FuncFormatter, MaxNLocator

COLOR = "#2F6EBA"


def miles(x):
    """Entero con punto de miles: 32439 -> '32.439'."""
    return f"{x:,.0f}".replace(",", ".")


def decimal(x, n=1, signo=False):
    """Coma decimal y punto de miles: 1234.56 -> '1.234,6'. Con signo=True: '+1.234,6' o '−1.234,6'."""
    if round(x, n) == 0:   # el cero se escribe sin signo: "0", no "+0" ni "−0"
        x, signo = 0.0, False
    txt = f"{x:+,.{n}f}" if signo else f"{x:,.{n}f}"
    # Intercambia separadores: la coma inglesa pasa a punto y el punto a coma
    txt = txt.replace(",", "X").replace(".", ",").replace("X", ".")
    return txt.replace("-", "−")  # signo menos tipográfico


# Formateador para los números de los ejes (punto de miles)
fmt_miles = FuncFormatter(lambda x, pos: miles(x))
a. Evolución de los casos por conducta (2020–2025)
Alternativa	Ventaja	Desventaja
Un panel por conducta, cada uno con su escala	La forma de cada línea se ve completa, aunque una conducta tenga 9 casos y otra 32.439	Las alturas no se pueden comparar entre paneles
Dos paneles: Hurto a persona solo y las otras seis juntas (como la Figura 2)	Sigue el mismo diseño de la Figura 2	En el panel de las seis, Hurto de moto (hasta 6.522) aplasta a Homicidio y a Hurto de semoviente
Una sola gráfica con eje vertical logarítmico	Las 7 líneas caben juntas	Es difícil de leer para el público, y el 0 de Hurto de semoviente en 2024 no se puede dibujar en escala logarítmica
Recomendación: un panel por conducta. Así se ve cómo cambió cada delito sin que Hurto a persona aplaste a los demás. Todos los paneles empiezan en 0, para no exagerar cambios pequeños, y la nota avisa que las escalas son distintas.


anios = casos_anio.columns                 # 2020 a 2025
periodo = f"{anios.min()}–{anios.max()}"   # el periodo del título sale de los datos

# 7 conductas en una cuadrícula de 4 × 2; el octavo panel queda vacío
fig, axes = plt.subplots(4, 2, figsize=(10, 10), sharex=True)
axes = axes.flatten()

# casos_anio ya está ordenada de mayor a menor según 2025: ese es el orden de los paneles
for ax, conducta in zip(axes, casos_anio.index):
    serie = casos_anio.loc[conducta]       # casos de una conducta por año (no modifica casos_anio)
    ax.plot(anios, serie.values, color=COLOR, linewidth=2, marker="o", markersize=5)

    # Etiquetas solo en el primer año, el último y el año con más casos
    for anio in sorted({anios[0], anios[-1], serie.idxmax()}):
        ax.annotate(miles(serie[anio]), (anio, serie[anio]), textcoords="offset points",
                    xytext=(0, 7), ha="center", fontsize=8)

    ax.set_title(conducta, loc="left", fontsize=10)
    ax.set_ylim(0, max(serie.max(), 1) * 1.3)              # cada panel empieza en 0, con espacio arriba
    ax.yaxis.set_major_locator(MaxNLocator(nbins=4, integer=True))
    ax.yaxis.set_major_formatter(fmt_miles)
    ax.grid(axis="y", color="0.9")
    ax.set_axisbelow(True)
    ax.spines[["top", "right"]].set_visible(False)

axes[-1].axis("off")                                       # panel sobrante
axes[-3].xaxis.set_tick_params(labelbottom=True)           # años visibles sobre el panel vacío
for ax in axes[:-1]:
    ax.set_xticks(anios)
for ax in axes[0::2]:
    ax.set_ylabel("Casos (número)")
for ax in (axes[-2], axes[-3]):
    ax.set_xlabel("Año")

fig.suptitle(f"Casos registrados por conducta en Medellín, {periodo}")
fig.text(0.01, -0.02, "Fuente: Ministerio de Defensa Nacional. Cada panel tiene su propia escala; "
         "todos empiezan en 0.", fontsize=8, color="0.4")

plt.tight_layout()
plt.savefig(FIGURES / "crimes_annual_trend_by_type_2020_2025.png", dpi=150, bbox_inches="tight")
plt.show()
Qué observar:

Hurto a persona sube hasta 32.439 casos en 2023 y baja a 24.924 en 2025.
Hurto de moto llega a su máximo en 2024 (6.522).
Extorsión es la única línea que sube todos los años, de 634 a 972 casos.
El panel de Hurto de semoviente va de 0 a 9: sus cambios parecen grandes solo por la escala.
b. Variación anual (%) por conducta y año
Alternativa	Ventaja	Desventaja
Mapa de calor divergente centrado en 0 %, con las celdas de base baja en gris rayado	Muestra las 35 celdas de un vistazo, y el gris rayado no se confunde con ningún valor	El color da una idea aproximada; el valor exacto está en el texto de cada celda
Barras agrupadas por año (una barra por conducta)	Las longitudes se comparan con precisión	35 barras saturan la figura, y una celda sin valor queda como un hueco confuso
Un panel de barras por conducta	Cada conducta se lee fácilmente	Las celdas de base baja quedan como barras exageradas (−100 %) o como huecos
Recomendación: el mapa de calor, que es lo que ya planeaste en la tabla de subpreguntas. La escala es simétrica y se calcula solo con las celdas válidas. Las celdas con base_baja no reciben color ni número, solo el texto "base baja", y se explican en la leyenda.


from matplotlib.patches import Patch, Rectangle

orden = casos_anio.index                   # mismo orden de conductas que la figura a

# Tablas nuevas conducta × año (no modifican var). pivot conserva la celda vacía de 2025.
pct = var.pivot(index="conducta", columns="anio", values="variacion_anual_pct").reindex(orden)
base = var.pivot(index="conducta", columns="anio", values="base_baja").reindex(orden).astype(bool)
ocultar = base | pct.isna()                # celdas que no se colorean

# Escala simétrica alrededor de 0 %, calculada solo con las celdas válidas
limite = pct.mask(ocultar).abs().max().max()

# Texto de cada celda en formato colombiano, por ejemplo "+33,3 %"
textos = pct.apply(lambda col: col.map(lambda v: "" if pd.isna(v) else decimal(v, 1, signo=True) + " %"))

fig, ax = plt.subplots(figsize=(9, 5.5))
sns.heatmap(pct, mask=ocultar, cmap="RdBu_r", center=0, vmin=-limite, vmax=limite,
            annot=textos, fmt="", annot_kws={"fontsize": 9},
            linewidths=2, linecolor="white", ax=ax,
            cbar_kws={"label": "Variación frente al año anterior (%)",
                      "format": FuncFormatter(lambda x, pos: decimal(x, 0, signo=True) + " %")})

# Celdas con base baja: gris con rayas y el texto "base baja" (no reciben color ni valor)
for i, conducta in enumerate(pct.index):
    for j, anio in enumerate(pct.columns):
        if ocultar.loc[conducta, anio]:
            ax.add_patch(Rectangle((j + 0.03, i + 0.03), 0.94, 0.94, facecolor="0.93",
                                   edgecolor="0.7", hatch="///", linewidth=0))
            ax.text(j + 0.5, i + 0.5, "base baja", ha="center", va="center", fontsize=8, color="0.3")

ax.set_title(f"Variación anual de los casos por conducta en Medellín, {pct.columns.min()}–{pct.columns.max()}")
ax.set_xlabel("Año (variación frente al año anterior, %)")
ax.set_ylabel("Conducta")
ax.tick_params(axis="both", length=0)

ax.legend(handles=[Patch(facecolor="0.93", edgecolor="0.7", hatch="///",
                         label=f"Base baja: el año anterior tuvo menos de {UMBRAL} casos; "
                               "la variación no se interpreta")],
          loc="upper left", bbox_to_anchor=(0, -0.12), frameon=False, fontsize=8)
fig.text(0.01, -0.06, "Fuente: Ministerio de Defensa Nacional. Rojo = aumento, azul = disminución.",
         fontsize=8, color="0.4")

plt.tight_layout()
plt.savefig(FIGURES / "crimes_annual_change_heatmap_2021_2025.png", dpi=150, bbox_inches="tight")
plt.show()
Qué observar:

Los rojos más intensos están entre 2021 y 2023 (+33,3 % en Hurto a persona en 2021; +40,2 % en Extorsión en 2023).
Los azules más intensos están en 2024 y 2025 (−22,4 % en Hurto a persona en 2024; −22,2 % en Hurto de moto en 2025).
La fila de Extorsión no tiene ninguna celda azul.
Toda la fila de Hurto de semoviente es "base baja", incluido 2025, cuya variación está vacía porque en 2024 hubo 0 casos.
c. Hurto a persona frente a Hurto de moto (casos mensuales)
Alternativa	Ventaja	Desventaja
Dispersión de un solo color con el ρ en un recuadro	Es la gráfica más simple para mostrar la relación entre dos variables	No muestra en qué año está cada mes
Dispersión con cada año en un tono de azul (de claro a oscuro) y el ρ en un recuadro	Deja ver si la relación viene en parte de que los dos delitos subieron juntos entre años, como advierte tu interpretación de la 5.5	Tiene una leyenda más que leer
Dos líneas de tiempo con dos ejes verticales	Muestra la secuencia de los meses	El doble eje es engañoso: la impresión de "se mueven juntas" depende de cómo se elija cada escala
Recomendación: dispersión con tonos por año. Toma el ρ directamente de corr_spearman. No incluye recta de regresión, porque Spearman mide una relación monótona y no lineal.


x_col, y_col = "Hurto a persona", "Hurto de moto"
rho = corr_spearman.loc[x_col, y_col]      # coeficiente ya calculado, no escrito a mano
n_meses = len(casos_mes)

# DataFrame nuevo con las dos columnas y el año como columna (casos_mes no cambia)
pares_mes = casos_mes[[x_col, y_col]].reset_index()
anios_c = sorted(pares_mes["anio"].unique())

# Un tono de azul por año: de claro (primer año) a oscuro (último año)
paleta = dict(zip(anios_c, sns.color_palette("Blues", len(anios_c) + 2)[2:]))

fig, ax = plt.subplots(figsize=(8, 6))
sns.scatterplot(data=pares_mes, x=x_col, y=y_col, hue="anio", palette=paleta,
                s=55, edgecolor="white", linewidth=0.8, ax=ax)

# Recuadro con el coeficiente de Spearman y el número de meses
ax.text(0.02, 0.97, f"ρ de Spearman = {decimal(rho, 2)}\n{n_meses} meses",
        transform=ax.transAxes, va="top", fontsize=10,
        bbox={"boxstyle": "round", "facecolor": "white", "edgecolor": "0.8"})

ax.set_title(f"Casos mensuales de {x_col} y {y_col} en Medellín, {anios_c[0]}–{anios_c[-1]}")
ax.set_xlabel(f"{x_col}: casos por mes (número de casos)")
ax.set_ylabel(f"{y_col}: casos por mes (número de casos)")
ax.xaxis.set_major_formatter(fmt_miles)
ax.yaxis.set_major_formatter(fmt_miles)
ax.grid(color="0.9")
ax.set_axisbelow(True)
ax.spines[["top", "right"]].set_visible(False)
ax.legend(title="Año", loc="lower right", frameon=False)
fig.text(0.01, -0.02, "Fuente: Ministerio de Defensa Nacional. Cada punto es un mes. "
         "La correlación indica que los casos se mueven juntos, no que uno cause el otro.",
         fontsize=8, color="0.4")

plt.tight_layout()
plt.savefig(FIGURES / "monthly_person_vs_motorcycle_theft_scatter_2020_2025.png", dpi=150, bbox_inches="tight")
plt.show()
Qué observar:

El recuadro muestra ρ = 0,49 con 72 meses: una relación moderada.
Los puntos de 2020 (los más claros) se agrupan abajo a la izquierda. Parte de la relación puede venir de que ambos delitos subieron entre 2020 y 2023.
Abril de 2020 (501 casos de Hurto a persona) queda solo en la esquina inferior izquierda.
Diciembre de 2025 (156 casos de Hurto de moto) queda abajo, separado del resto.
d. Casos por comuna y corregimiento (MEData, 2020–2022)
Alternativa	Ventaja	Desventaja
Barras horizontales ordenadas, con un color para comunas y otro para corregimientos	El orden de las 21 zonas se lee de inmediato, y el color marca el tipo de zona	21 barras ocupan una figura alta
Dos paneles: comunas y corregimientos por separado	La separación por tipo es muy clara	Se pierde el orden conjunto (por ejemplo, que el Corregimiento 60 supera a las comunas 1 y 2)
Diagrama de Pareto (barras con una línea del % acumulado)	Muestra la concentración de los casos (las 4 primeras zonas suman el 53,03 %)	Tiene dos escalas en la misma figura, lo que es más difícil de leer
Recomendación: barras horizontales ordenadas con dos colores, con el mismo estilo de la Figura 1. El naranja #E69F00 se distingue del azul también para personas con daltonismo (lo comprobé con un validador de paleta). Cada barra lleva su valor, así que el color no es la única forma de leer la figura.


COLOR_CORREG = "#E69F00"                   # naranja: se distingue del azul también con daltonismo
COLORES_TIPO = {"Comuna": COLOR, "Corregimiento": COLOR_CORREG}

# Copia ordenada de menor a mayor: barh dibuja de abajo hacia arriba
z = zonas.sort_values("casos")
nombres = [f"{tipo} {codigo}" for tipo, codigo in zip(z["tipo"], z.index)]

fig, ax = plt.subplots(figsize=(9, 8))
barras = ax.barh(nombres, z["casos"], color=z["tipo"].map(COLORES_TIPO), height=0.7)

# Etiquetas "casos (pct %)" en formato colombiano
etiquetas = [f"{miles(c)} ({decimal(p, 2)} %)" for c, p in zip(z["casos"], z["pct_del_total"])]
ax.bar_label(barras, labels=etiquetas, padding=3, fontsize=8)

anios_z = f"{com['anio'].min()}–{com['anio'].max()}"
ax.set_title(f"Casos registrados por comuna y corregimiento en Medellín, {anios_z}")
ax.set_xlabel(f"Casos registrados {anios_z} (número de casos)")
ax.set_ylabel("Zona (código)")
ax.set_xlim(0, z["casos"].max() * 1.3)    # espacio para las etiquetas
ax.xaxis.set_major_formatter(fmt_miles)
ax.grid(axis="x", color="0.9")
ax.set_axisbelow(True)
ax.spines[["top", "right"]].set_visible(False)
ax.legend(handles=[Patch(color=c, label=t) for t, c in COLORES_TIPO.items()],
          loc="lower right", frameon=False)

fig.text(0.01, -0.03,
         f"Fuente: MEData, Alcaldía de Medellín. Porcentajes sobre el total {anios_z} "
         f"({miles(total_com)} casos), que incluye {miles(sin_dato)} casos sin comuna "
         f"({decimal(sin_dato / total_com * 100, 2)} %) que no se muestran.\n"
         "Totales absolutos, sin ajustar por población.", fontsize=8, color="0.4")

plt.tight_layout()
plt.savefig(FIGURES / "crimes_by_zone_2020_2022.png", dpi=150, bbox_inches="tight")
plt.show()
Qué observar:

La Comuna 10 tiene 30.585 casos (23,10 %), el doble que la Comuna 11, que es la segunda.
Las comunas 10, 11, 14 y 16 suman el 53,03 % del total.
El Corregimiento 60 (2.170 casos) está por encima de las comunas 1 y 2. Los demás corregimientos ocupan los últimos puestos.
Son totales sin ajustar por población: no indican en qué zona es mayor el riesgo.
Resumen
Nombre del archivo	Tipo de gráfica	Subpregunta que responde
crimes_annual_trend_by_type_2020_2025.png	Un panel de líneas por conducta, cada uno con su escala	Subpregunta 3: ¿cómo cambió el número de casos entre 2020 y 2025?
crimes_annual_change_heatmap_2021_2025.png	Mapa de calor divergente centrado en 0 %, con "base baja" en gris rayado	Subpregunta 4: ¿en qué años hubo los mayores aumentos o caídas?
monthly_person_vs_motorcycle_theft_scatter_2020_2025.png	Dispersión con tonos por año y el ρ de Spearman	Sección 5.5: relación entre los casos mensuales de dos conductas
crimes_by_zone_2020_2022.png	Barras horizontales ordenadas, comuna frente a corregimiento	Sección 5.6: análisis por segmentos (comunas y corregimientos, MEData)
Si quieres revisar las imágenes de prueba antes de pegar el código, están en C:\Users\panes\AppData\Local\Temp\claude\f21b8efdc6fa899f\2bf1f207-35fb-46cf-9df6-8103da8b22ff\scratchpad\figs\. Cuando ejecutes las celdas en el notebook, las figuras se guardarán en reports/figures.

---

## Apartado 6, prompt 2 – Respuesta de la IA (refinamiento de la figura 5)

Corregí la figura c, reemplacé solo su celda (la 60) en el notebook y la ejecución completa desde cero terminó sin errores. Revisé la imagen nueva en reports/figures/.

Por qué viridis: su luminosidad sube de forma pareja de un año al siguiente (de morado oscuro a verde amarillento), y se diseñó para distinguirse también con daltonismo y en escala de grises.

Primero probé viridis sin su tono más claro, pero 2023 y 2024 seguían pareciéndose. Por eso usé la escala completa. Ahora los años se distinguen mucho mejor que con "Blues", aunque dos años seguidos, como 2022 y 2023, todavía se parecen un poco. Eso pasa con cualquier escala secuencial de 6 tonos.

Código nuevo de la celda

x_col, y_col = "Hurto a persona", "Hurto de moto"
rho = corr_spearman.loc[x_col, y_col]      # coeficiente ya calculado, no escrito a mano
n_meses = len(casos_mes)

# DataFrame nuevo con las dos columnas y el año como columna (casos_mes no cambia)
pares_mes = casos_mes[[x_col, y_col]].reset_index()
anios_c = sorted(pares_mes["anio"].unique())

# Paleta viridis: su luminosidad sube de forma pareja de un año al siguiente (de morado oscuro
# a amarillo) y se distingue también con daltonismo y en escala de grises.
paleta = dict(zip(anios_c, sns.color_palette("viridis", len(anios_c))))

fig, ax = plt.subplots(figsize=(9, 6))
sns.scatterplot(data=pares_mes, x=x_col, y=y_col, hue="anio", palette=paleta,
                s=55, edgecolor="0.3", linewidth=0.5, ax=ax)   # borde gris oscuro: el amarillo se ve sobre blanco

# Meses atípicos: el mes con menos casos de cada conducta, buscado con idxmin en casos_mes.
# idxmin devuelve el índice (anio, mes); si hay empate, toma el primero.
for conducta in (x_col, y_col):
    anio, mes = casos_mes[conducta].idxmin()
    x, y = casos_mes.loc[(anio, mes), x_col], casos_mes.loc[(anio, mes), y_col]
    ax.annotate(f"{MESES[mes]}-{anio}", (x, y), textcoords="offset points",
                xytext=(7, 0), ha="left", va="center", fontsize=8, color="0.25")

# Recuadro con el coeficiente de Spearman y el número de meses
ax.text(0.02, 0.97, f"ρ de Spearman = {decimal(rho, 2)}\n{n_meses} meses",
        transform=ax.transAxes, va="top", fontsize=10,
        bbox={"boxstyle": "round", "facecolor": "white", "edgecolor": "0.8"})

ax.set_title(f"Casos mensuales de {x_col} y {y_col} en Medellín, {anios_c[0]}–{anios_c[-1]}")
ax.set_xlabel(f"{x_col}: casos por mes (número de casos)")
ax.set_ylabel(f"{y_col}: casos por mes (número de casos)")
ax.xaxis.set_major_formatter(fmt_miles)
ax.yaxis.set_major_formatter(fmt_miles)
ax.grid(color="0.9")
ax.set_axisbelow(True)
ax.spines[["top", "right"]].set_visible(False)
# Leyenda fuera del área de datos, a la derecha
ax.legend(title="Año", loc="upper left", bbox_to_anchor=(1.02, 1), frameon=False)
fig.text(0.01, -0.02, "Fuente: Ministerio de Defensa Nacional. Cada punto es un mes. "
         "La correlación indica que los casos se mueven juntos, no que uno cause el otro.",
         fontsize=8, color="0.4")

plt.tight_layout()
plt.savefig(FIGURES / "monthly_person_vs_motorcycle_theft_scatter_2020_2025.png", dpi=150, bbox_inches="tight")
plt.show()
Qué cambió en cada parte
Parte	Antes	Ahora	Por qué
Paleta	sns.color_palette("Blues", len(anios_c) + 2)[2:]	sns.color_palette("viridis", len(anios_c))	Hay más diferencia entre años y se distingue con daltonismo (punto a)
Borde de los puntos	Blanco, linewidth=0.8	Gris oscuro ("0.3"), linewidth=0.5	Con borde blanco, el tono amarillento de 2025 se perdía sobre el fondo blanco
Tamaño de la figura	figsize=(8, 6)	figsize=(9, 6)	Da espacio a la leyenda que ahora va afuera, sin reducir el área de los puntos
Meses atípicos	No había	Bucle for con casos_mes[conducta].idxmin() y ax.annotate	Encuentra el mes con menos casos de cada conducta y escribe "abr-2020" y "dic-2025" a partir de los datos (punto c)
Leyenda	loc="lower right" (dentro de los datos)	loc="upper left", bbox_to_anchor=(1.02, 1)	Queda fuera del área de datos, a la derecha (punto b)
Resto	—	Sin cambios	El ρ sigue saliendo de corr_spearman, y se mantienen los títulos, los ejes, el formato colombiano, la nota de fuente y el nombre del archivo (punto d)
La etiqueta del mes usa el diccionario MESES, que ya está definido en la celda de la sección 5.4. Así "abr" y "dic" salen de esa variable y no van escritos a mano.

Verificación
Celdas cambiadas: solo cambió el texto de la celda 60. El notebook sigue teniendo 63 celdas.
Errores: ninguna celda tiene error.
Numeración: las 29 celdas de código están numeradas en orden del 1 al 29.
Variables: en la prueba previa, casos_mes y corr_spearman quedaron sin cambios (lo comprobé con .equals()).
git status:


On branch feature/analytical-report
Your branch is up to date with 'origin/feature/analytical-report'.

Changes not staged for commit:
	modified:   notebooks/analytical_report.ipynb

Untracked files:
	reports/figures/

no changes added to commit (use "git add" and/or "git commit -a")
No hice git add, commit ni push.

---

## Verificación propia (notebook)

| Comprobación | Resultado |
|---|---|
| `ranking_anio` frente al ranking calculado / empates | Coinciden / sin empates |
| Variación recalculada frente a `variacion_anual_pct` | Diferencia máxima de 0,047 puntos (redondeo del archivo) |
| Tabla de casos mensuales | 72 × 7 |
| Zonas en 2020–2022 / zonas + sin dato = total | 21 / True |
| Casos sin comuna en 2020–2022 | 137 (0,10 %) |
| Total de casos por año (Ministerio de Defensa) | 2020: 25.692 · 2021: 32.071 · 2022: 38.405 · 2023: 43.059 · 2024: 35.683 · 2025: 33.765 |
| Correlación más alta (Spearman) | Hurto a persona – Hurto de moto: 0,49 |
| Figuras en `reports/figures/` | 6 figuras de 5 tipos (barras, cajas, líneas, mapa de calor, dispersión) |
| Revisión visual de las figuras | Figuras 3, 4 y 6 correctas; la figura 5 se corrigió con el prompt 2 |
| Ejecución completa del notebook | Sin errores, 29 celdas de código numeradas en orden |
