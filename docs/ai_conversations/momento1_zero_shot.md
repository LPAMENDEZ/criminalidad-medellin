# Momento 1 – Ejercicio zero-shot y prompt mejorado

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 4 (Análisis univariado), prompts 1 y 2

> Nota: un primer intento del prompt A se descartó porque la conversación tenía adjunto el PDF de EV09 y la IA usó ese contexto. Esta es la ejecución válida, en una conversación nueva sin archivos.

---

## Prompt A (zero-shot)

```text
Escribe código en Python con Pandas para calcular la media de la columna casos de un DataFrame llamado df.
```

### Respuesta de la IA

Para calcular la media de la columna `casos`:

```python
import pandas as pd

# Media de la columna 'casos'
media_casos = df["casos"].mean()

print(f"Media de casos: {media_casos:.2f}")
```

Notas:

* `.mean()` no cuenta los valores nulos (`NaN`). Para que los tenga en cuenta, usa `df["casos"].mean(skipna=False)`, que devuelve `NaN` si la columna tiene algún nulo.
* Si la columna llegó como texto (por ejemplo, al leer un CSV), conviértela primero a número:

```python
df["casos"] = pd.to_numeric(df["casos"], errors="coerce")
media_casos = df["casos"].mean()
```

Con `errors="coerce"`, los valores que no se pueden convertir quedan como `NaN` y no se cuentan en la media.

---

## Prompt B (zero-shot mejorado)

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

### Respuesta de la IA

```python
import pandas as pd

# 1. Comprobar que la columna 'casos' existe en df
if "casos" not in df.columns:
    raise KeyError("La columna 'casos' no existe en df. Revisa el archivo cargado.")

# 2. Calcular la media de 'casos' (solo se lee df, no se modifica)
media_casos = df["casos"].mean()

# 3. Calcular la mediana de 'casos'
mediana_casos = df["casos"].median()

# Mostrar los resultados con dos decimales
print(f"Media de casos:   {media_casos:,.2f}")
print(f"Mediana de casos: {mediana_casos:,.2f}")
```

1. `import pandas as pd`: carga Pandas, la única librería que usa el código. Si ya cargaste `df` con `pd.read_csv(...)` en la misma sesión, esta línea no cambia nada, pero así el bloque funciona aunque lo ejecutes solo.
2. `if "casos" not in df.columns: raise KeyError(...)`: revisa que la columna exista antes de usarla. Si falta, el programa se detiene con un mensaje claro en lugar de fallar más adelante con un error difícil de entender.
3. `df["casos"].mean()`: suma todos los valores de `casos` y divide por el número de filas. El resultado es un número decimal. Solo lee la columna, así que `df` no cambia.
4. `df["casos"].median()`: ordena los valores de menor a mayor y toma el del centro. Si hay una cantidad par de filas, promedia los dos valores centrales.
5. `print(f"...{media_casos:,.2f}")`: muestra cada resultado con dos decimales. La coma separa los miles al estilo inglés: por ejemplo, `1,234.56`.
6. Por qué la media y la mediana pueden ser diferentes: la media cambia mucho con los valores extremos y la mediana casi no. Si unas pocas conductas tienen muchos más casos que las demás (por ejemplo, las que están en el puesto 1 de `ranking_anio`), suben la media pero la mediana sigue en el valor central.
   * Si al ejecutar el código ves que la media es mayor que la mediana, los datos están sesgados a la derecha: muchas conductas tienen pocos casos y unas pocas tienen muchos.
   * Cada fila de `df` es una conducta en un año, así que estos dos valores mezclan todos los años y todas las conductas. Para verlos año por año, usa `df.groupby("anio")["casos"].agg(["mean", "median"])`.

---

## Verificación propia

| Comprobación | Resultado |
|---|---|
| `df.shape` | (42, 6) |
| Tipo de `conducta` en `df.dtypes` | `str` (pandas 3), no `object` como decía el prompt |
| Media de `casos` | 4968,45 |
| Mediana de `casos` | 990,5 |

## Comparación A vs. B

| Criterio | Respuesta A | Respuesta B |
|---|---|---|
| Comprobó que `casos` existe | No | Sí |
| Calculó la mediana | No | Sí |
| Explicó cada línea | No, solo notas generales | Sí, en 6 puntos |
| Respetó "no modificar df" | No, sugiere sobrescribir `df["casos"]` | Sí |
| Supuso cosas no indicadas | Sí, que `casos` podía venir como texto | No |
| Inventó cifras | No | No |

**Conclusión:** agregar rol, contexto con columnas y tipos reales, delimitadores, restricciones y formato produjo código validado, explicado y sin suposiciones. El prompt zero-shot solo dio el cálculo básico.
