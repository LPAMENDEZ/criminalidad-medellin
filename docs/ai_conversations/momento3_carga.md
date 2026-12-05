# Momento 3 – Carga y validación de los datos, y depuración de dependencias

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartados de la bitácora:** 3 (Carga y validación), prompt 1; 11 (Depuración), prompt 1

El texto completo de los prompts está en `prompts.md`, apartados 3 y 11.

---

## Apartado 3 – Respuesta de la IA (revisión de la carga)

Revisé el código y probé las mejoras con los datos reales y el Python del proyecto, ejecutando desde notebooks/.

### 1. Qué hace cada bloque

- **Importaciones.** Carga pathlib, Pandas, Matplotlib y Seaborn. Matplotlib y Seaborn están instalados en .venv, pero no aparecen en requirements.txt. Si alguien instala el proyecto desde cero con ese archivo, la celda 1 falla con ModuleNotFoundError.
- **Rutas.** `Path("../data/processed")` se calcula desde la carpeta donde se ejecuta el kernel, no desde la ubicación del archivo .ipynb. `..` significa "subir un nivel": desde notebooks/ llega a la raíz del proyecto. `FIGURES.mkdir(parents=True, exist_ok=True)` crea la carpeta de figuras, con sus carpetas intermedias, y no da error si ya existe.
- **Carga simple.** annual, monthly y context se leen con read_csv, y Pandas deduce el tipo de cada columna.
- **Carga con ajustes.** daily usa `parse_dates=["fecha"]` para que fecha sea una fecha y no texto. comunas usa `dtype={"codigo_comuna": "Int64"}`: la "I" mayúscula indica un entero que admite vacíos. Sin esto, los 12 vacíos convierten toda la columna en float64.
- **Diccionario datos y mensaje.** Agrupa los cinco DataFrames para recorrerlos en un bucle. El mensaje "Archivos cargados" solo imprime los nombres del diccionario: no prueba que los datos estén bien. Si un archivo no existiera, el error saldría antes de este mensaje.
- **Diccionario esperado.** Guarda, para cada archivo, la forma (filas, columnas) y el tipo de cada columna según el diccionario de datos.
- **Bucle de validación.** Compara la forma real con la esperada; compara los nombres y el orden de las columnas; compara cada tipo con startswith, para que "datetime64" acepte datetime64[us]. El and de ok_tipos evita un KeyError cuando faltan columnas. El resultado solo se imprime: no detiene el notebook.
- **Si se ejecuta desde otra carpeta** (por ejemplo, desde la raíz del proyecto): `../data/processed` apunta fuera del proyecto y el primer read_csv falla con FileNotFoundError. Antes de ese error, mkdir ya creó una carpeta reports/figures fuera del proyecto, sin avisar. Si en esa otra ubicación hubiera una copia vieja de data/processed, el notebook cargaría esos datos sin error. Cómo detectarlo: la celda 0, que debe ir antes de la celda 1, justamente porque mkdir se ejecuta primero.

### 2. Qué comprueba y qué no

| Qué comprueba la validación | Qué no comprueba | Riesgo |
|---|---|---|
| Número de filas y columnas de cada archivo | Los valores. Un archivo regenerado con otras cifras y la misma forma pasa la validación | Medio |
| Que el tipo sea el esperado. Las columnas int64 no admiten vacíos, así que en ellas también garantiza que no haya nulos | Nulos en conducta, fecha, columnas float64 y codigo_comuna. No verifica que codigo_comuna tenga 12 vacíos ni que la tasa esté vacía justo en 2024 y 2025. Tampoco los 8 vacíos de variacion_anual_pct | Medio |
| Que conducta sea texto | Que tenga exactamente las 7 conductas bien escritas. "Extorsion" sin tilde o con un error de codificación pasaría, y los totales de esa conducta quedarían divididos | Alto |
| Que anio, mes, ranking_anio, casos y codigo_comuna sean enteros | Los rangos: años 2020–2025 (2020–2023 en comunas), meses 1–12, ranking 1–7, casos ≥ 0, códigos 1–16 y 50–90, y que la participación sume 100 en cada año | Medio |
| La forma de cada archivo | Que no haya claves repetidas, por ejemplo dos filas con el mismo año y conducta | Medio |
| Cada archivo por separado | La coherencia entre archivos: el mismo total de casos en annual, monthly y daily, que anio y mes de daily coincidan con fecha, y que homicidios_medellin coincida con Homicidio en annual | Medio |
| Que fecha sea datetime64 | Fechas fuera del período | Bajo |
| Imprime OK o NO COINCIDE | No detiene la ejecución: con un error, las celdas siguientes siguen con datos incorrectos | Alto |
| Que el tipo de conducta sea "str" | Este nombre depende de pandas 3: en pandas 2 aparece "object". Como requirements.txt fija pandas==3.1.1, el riesgo es bajo | Bajo |

### 3. Código adicional

La IA propuso dos celdas nuevas, sin cambiar la lógica de carga: la **celda 0** (comprobar la carpeta de trabajo, antes de la carga) y la **celda 3** (validación de contenido: nulos permitidos, años, conductas, rangos, claves únicas y coherencia entre archivos; detiene el notebook si algo falla). Ambas quedaron tal cual en la sección 3 de `notebooks/analytical_report.ipynb`.

Lo que la IA comprobó: desde notebooks/ todas las validaciones pasan y el total de casos coincide en los tres archivos (208.675). Desde la raíz del proyecto, la celda 0 detiene la ejecución con el mensaje de carpeta incorrecta. Lo que no probó: que la celda 3 detecte errores reales. No modificó el notebook ni los datos; su script de prueba quedó en una carpeta temporal fuera del proyecto. Recomendó agregar matplotlib y seaborn a requirements.txt.

---

## Apartado 11 – Respuesta de la IA (error de seaborn)

Agregué matplotlib y seaborn a requirements.txt, junto con seis paquetes que matplotlib necesita. Ahora el archivo coincide con lo instalado en .venv. Solo modifiqué requirements.txt; no hice commit ni push.

### 1. Por qué ocurrió el error

- import busca el paquete en el entorno del kernel, que es .venv. seaborn no estaba instalado ahí, así que Python lanzó ModuleNotFoundError en la línea 4. La línea 3 funcionó porque matplotlib sí estaba instalado.
- requirements.txt no incluía ninguno de los dos. Era una lista generada con pip freeze, pero anterior a esas instalaciones.
- pip install seaborn arregló solo el .venv local. Otra persona que instalara desde requirements.txt habría recibido el mismo error.
- Para que no se repita: instalar con `python -m pip install ...` con el .venv activado y después actualizar requirements.txt.

### 2. requirements.txt antes y después

Se agregaron 8 líneas, con el mismo formato `paquete==versión` del archivo; ninguna línea existente cambió ni se borró (de 92 a 100 líneas):

```text
+contourpy==1.4.0
+cycler==0.12.1
+fonttools==4.69.1
+kiwisolver==1.5.1
+matplotlib==3.11.2
+pillow==13.0.0
+pyparsing==3.3.3
+seaborn==0.13.2
```

Las seis adicionales son dependencias de matplotlib; se agregaron para que un entorno nuevo quede igual al .venv. La IA comprobó que requirements.txt coincide con `pip freeze` de .venv y que `pip check` responde "No broken requirements found". No comprobó la instalación en un entorno nuevo.

### 3. Cómo comprobarlo en un entorno nuevo (PowerShell, desde la raíz del proyecto)

```powershell
python -m venv $env:TEMP\venv_prueba
& "$env:TEMP\venv_prueba\Scripts\python.exe" -m pip install -r requirements.txt
& "$env:TEMP\venv_prueba\Scripts\python.exe" -m pip check
& "$env:TEMP\venv_prueba\Scripts\python.exe" -c "import pandas, matplotlib, seaborn; print('Importaciones OK')"
& "$env:TEMP\venv_prueba\Scripts\jupyter.exe" nbconvert --to notebook --execute notebooks/analytical_report.ipynb --output-dir $env:TEMP
Remove-Item -Recurse -Force $env:TEMP\venv_prueba
```

---

## Verificación propia

| Comprobación | Resultado |
|---|---|
| Celda 0 | "Carpeta de trabajo correcta: C:\Users\panes\criminalidad-medellin\notebooks" |
| Validación de forma y tipos | OK en los 5 archivos |
| Celda 3 (contenido) | "Validación de contenido: OK"; 208.675 casos en annual, monthly y daily |
| Prueba con "Extorsion" sin tilde en una copia | La comparación devolvió `{'Extorsion'}`: la validación detecta la conducta mal escrita |
| `git diff requirements.txt` | Solo 8 líneas agregadas |
| `pip check` en .venv | "No broken requirements found" |
