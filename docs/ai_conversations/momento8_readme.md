# Momento 8 – README del repositorio

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 9 (Versionamiento y documentación del repositorio), prompts 1 y 2

El texto completo de los prompts está en `prompts.md`, apartado 9.

## Prompt 1 – Respuesta de la IA

Guardé el README nuevo; es el único archivo modificado y no hice commit. Todas las rutas existen, las URL son las mismas de antes y quedó solo una marca [VERIFICAR], en EV08.

Hice 3 cambios fuera de lo literal que debes conocer:

- **"Hurto de moto" en lugar de "Hurto de motocicleta":** usé "hurto de moto", que es el nombre de la conducta en los datos y en las figuras que se ven justo debajo. Las cifras son las de tus resultados.
- **Nota sobre las fuentes:** decía "ver la sección 4.4 del notebook". Ahora hay tres notebooks, así que la cambié a "de `notebooks/data_preparation.ipynb`", que es donde está esa sección. Fue el único cambio en esa parte: las URL y la fecha de descarga siguen igual.
- **Secciones que salieron:** el README anterior tenía "Transformaciones realizadas", "Datasets procesados", "Limitaciones" y unos resultados con otras cifras (−17,1 %, −5,4 %). No las incluí, porque pediste solo las secciones a–h y solo cifras de tus resultados. Ese contenido sigue en el informe y en `data_preparation.ipynb`.

## README.md completo

````markdown
# Delitos más frecuentes en Medellín y su variación (2020–2025)

Proyecto final de análisis de datos del SENA, desarrollado con Python, pandas, Matplotlib y Seaborn. Describe los casos registrados de siete conductas delictivas en Medellín entre 2020 y 2025, a partir de datos abiertos oficiales.

**Pregunta analítica:** ¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?

## Resultados principales

- Entre 2020 y 2025 el Ministerio de Defensa registró **208.675 casos** en Medellín. Hurto a persona (152.747 casos; 73,20 %) y hurto de moto (33.092; 15,86 %) suman el 89,06 %.
- El total anual pasó de 25.692 casos en 2020 a 32.071 en 2021, 38.405 en 2022 y un máximo de 43.059 en 2023; después bajó a 35.683 en 2024 y 33.765 en 2025.
- Entre 2020 y 2025, los casos registrados de hurto a persona aumentaron 40,2 %; frente a 2021, el aumento es de solo 5,2 % (2020 es un año base atípico). Los de hurto de moto aumentaron 18,7 %.
- Extorsión aumentó 53,3 % entre 2020 y 2025 y no tuvo ninguna caída anual.
- En los datos por comuna de MEData (2020–2022), una fuente aparte que no se mezcla con la del Ministerio, hay 132.417 casos: la comuna 10 concentra 30.585 (23,10 %) y las comunas 10, 11, 14 y 16 suman el 53,03 %.

El análisis es descriptivo: habla de casos registrados y no afirma causas.

![Casos registrados por conducta en Medellín, 2020–2025](reports/figures/crimes_total_by_type_2020_2025.png)

![Casos registrados por conducta y año en Medellín, 2020–2025](reports/figures/crimes_annual_trend_by_type_2020_2025.png)

**Informe completo:** [Markdown](reports/analytical_report.md) · [PDF](reports/analytical_report.pdf)

## Fuentes de datos

### Fuente principal: Ministerio de Defensa Nacional (EV07)

El diagnóstico (EV06) encontró que los datos de MEData terminan en noviembre de 2023. Para cubrir 2020–2025 se incorporaron seis datasets del Ministerio de Defensa Nacional, publicados en Datos Abiertos Colombia, uno por cada conducta del proyecto:

| Archivo en `data/raw/` | Conducta del proyecto | Dataset en datos.gov.co |
|---|---|---|
| `mindefensa_homicidio_medellin.csv` | Homicidio | [HOMICIDIO (`m8fd-ahd9`)](https://www.datos.gov.co/d/m8fd-ahd9) |
| `mindefensa_hurto_personas_medellin.csv` | Hurto a persona | [HURTO PERSONAS (`4rxi-8m8d`)](https://www.datos.gov.co/d/4rxi-8m8d) |
| `mindefensa_hurto_vehiculos_medellin.csv` | Hurto de carro y Hurto de moto | [HURTO A VEHÍCULOS (`csb4-y6v2`)](https://www.datos.gov.co/d/csb4-y6v2) |
| `mindefensa_hurto_residencias_medellin.csv` | Hurto a residencia | [HURTO A RESIDENCIAS (`7mn7-vzqp`)](https://www.datos.gov.co/d/7mn7-vzqp) |
| `mindefensa_extorsion_medellin.csv` | Extorsión | [EXTORSIÓN (`q2ib-t9am`)](https://www.datos.gov.co/d/q2ib-t9am) |
| `mindefensa_abigeato_medellin.csv` | Hurto de semoviente | [HURTO ABIGEATO (`p88b-5ac7`)](https://www.datos.gov.co/d/p88b-5ac7) |

Los archivos se descargaron el 2 de diciembre de 2026 con la API de datos.gov.co, filtrados para Medellín (código DANE `05001`) y con todos los años disponibles (enero de 2003 a septiembre u octubre de 2026). Por ejemplo, para homicidio:

```
https://www.datos.gov.co/resource/m8fd-ahd9.csv?$where=cod_muni='05001'&$order=fecha_hecho,:id&$limit=100000
```

### Fuentes complementarias (EV06)

| Archivo en `data/raw/` | Fuente | Uso en EV07 |
|---|---|---|
| `criminalidad_comunas_anio.csv` | MEData, Alcaldía de Medellín (Secretaría de Seguridad y Convivencia). Licencia CC BY-SA 4.0. [CSV](http://medata.app.medellin.gov.co/sites/default/files/distribution/1-027-23-000303/consolidado_cantidad_casos_criminalidad_en_comunas_por_anio.csv) · [Ficha](https://www.datos.gov.co/dataset/Consolidado-cantidad-de-casos-criminalidad-en-comu/wtnd-h3vi) | Análisis por comuna (2020–2023) y comparación de fuentes |
| `criminalidad_anio_mes.csv` | MEData, Alcaldía de Medellín. Licencia CC BY-SA 4.0. [CSV](http://medata.app.medellin.gov.co/sites/default/files/distribution/1-027-23-000306/consolidado_cantidad_casos_criminalidad_por_anio_mes.csv) · [Ficha](https://www.datos.gov.co/dataset/Consolidado-cantidad-de-casos-criminalidad-por-a-o/ha7m-7wwj) | Solo en el diagnóstico (EV06) |
| `homicidios_banco_mundial.csv` | Banco Mundial, indicador VC.IHR.PSRC.P5 (homicidios intencionales por cada 100.000 habitantes). [Descarga (ZIP)](https://api.worldbank.org/v2/es/indicator/VC.IHR.PSRC.P5?downloadformat=csv) · [Indicador](https://datos.bancomundial.org/indicador/vc.ihr.psrc.p5) | Contexto nacional de homicidios |

**Las fuentes no se mezclan en una misma serie:** los totales anuales de MEData y del Ministerio de Defensa difieren hasta en un 58,6 % en algunas conductas (ver la sección 4.4 de `notebooks/data_preparation.ipynb`). La serie 2020–2025 usa solo el Ministerio de Defensa.

Todos los archivos de `data/raw/` se conservan sin modificaciones y son de tamaño reducido (menos de 3 MB cada uno).

## Estructura del repositorio

```
criminalidad-medellin/
├── README.md                         # este archivo
├── requirements.txt                  # dependencias de Python con versiones fijas
├── prompts.md                        # bitácora de uso de inteligencia artificial
├── data/
│   ├── raw/                          # datasets originales, sin modificar
│   └── processed/                    # 5 datasets limpios y estructurados (EV07)
├── notebooks/
│   ├── data_quality.ipynb            # diagnóstico de calidad (EV06)
│   ├── data_preparation.ipynb        # limpieza, indicadores y estructuración (EV07)
│   └── analytical_report.ipynb       # carga, validación, análisis y figuras del informe (EV09)
├── reports/
│   ├── data_quality.md               # informe técnico del diagnóstico (EV06)
│   ├── analytical_report.md          # informe analítico (EV09)
│   ├── analytical_report.pdf         # informe analítico en PDF (EV09)
│   └── figures/                      # 6 figuras del informe analítico (PNG)
└── docs/
    └── ai_conversations/             # conversaciones con el asistente de IA, por momento
```

## Cómo ejecutar el proyecto en Windows

Requisitos: Python 3.12 o superior y Git. Las dependencias están en `requirements.txt` (pandas 3.1.1, Matplotlib 3.11.2, Seaborn 0.13.2 y JupyterLab 4.6.5, entre otras).

En Windows PowerShell:

```powershell
git clone https://github.com/LPAMENDEZ/criminalidad-medellin.git
cd criminalidad-medellin
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

En JupyterLab, abre los notebooks de la carpeta `notebooks/` en este orden y ejecuta en cada uno **Run → Restart Kernel and Run All Cells**:

1. `data_quality.ipynb`: diagnóstico de calidad de los datos originales.
2. `data_preparation.ipynb`: limpieza y estructuración; genera de nuevo los archivos de `data/processed/`.
3. `analytical_report.ipynb`: análisis del informe; genera de nuevo las figuras de `reports/figures/`.

## Uso de inteligencia artificial

En cada apartado del proyecto se usó Claude Code (modelo Claude Opus 5.5) como asistente, y cada resultado se verificó contra las salidas de los notebooks. Los prompts, las técnicas, los errores detectados y las verificaciones están en [prompts.md](prompts.md), y las conversaciones en [docs/ai_conversations/](docs/ai_conversations/).

## Evidencias del SENA

| Evidencia | Actividad | Entregables |
|---|---|---|
| GA1-220501094-01-AA1-EV06 | Diagnóstico de calidad de datos | `notebooks/data_quality.ipynb`, `reports/data_quality.md` |
| GA1-220501094-01-AA1-EV07 | Preparación, limpieza y estructuración de datos | `notebooks/data_preparation.ipynb`, `data/processed/` |
| GA1-220501094-01-AA1-EV08 | [VERIFICAR] | [VERIFICAR] |
| GA1-220501094-01-AA1-EV09 | Proyecto final: informe analítico de la idea de proyecto de ciencia de datos | `notebooks/analytical_report.ipynb`, `reports/analytical_report.md`, `reports/analytical_report.pdf`, `reports/figures/`, `prompts.md`, `docs/ai_conversations/` |

## Autora

Liliana Sofia Panesso Mendez · Ficha 3223873 · Análisis y Desarrollo de Software, SENA
````

## Marcas [VERIFICAR]

- **EV08, columnas "Actividad" y "Entregables":** ni el README anterior ni ningún otro archivo del repositorio menciona EV08.
  - Según mis notas de sesiones anteriores, EV08 fue un documento PDF en APA sobre tipos de variables y gráficas, que guardaste fuera del repositorio. Si es así, la fila podría decir algo como "Tipos de variables y gráficas" y "Documento PDF entregado aparte (no está en el repositorio)".
  - Confírmamelo o dame el texto y lo cambio.
- **Posible conflicto con EV09:** mis notas también guardan "EV09" para un documento de clasificación de variables, mientras que `prompts.md` y el informe dicen que EV09 es el proyecto final. En el README seguí lo que dice el repositorio; revisa que ese código de evidencia sea el correcto.

## Rutas comprobadas

Todas existen:
- **Enlaces e imágenes:**
  - `reports/figures/crimes_total_by_type_2020_2025.png`
  - `reports/figures/crimes_annual_trend_by_type_2020_2025.png`
  - `reports/analytical_report.md`
  - `reports/analytical_report.pdf`
  - `prompts.md`
  - `docs/ai_conversations/`
- **Árbol y tablas:**
  - `data/raw/` con los 9 CSV de las tablas de fuentes
  - `data/processed/` con 5 CSV
  - los 3 notebooks
  - `reports/data_quality.md`
  - `reports/figures/` con 6 PNG
  - `requirements.txt`
- **Lo que dice el README sobre la ejecución:** confirmé en el código que `analytical_report.ipynb` guarda las figuras en `reports/figures/`.

## Otras comprobaciones

- Las URL son las mismas que en la versión anterior del README y la fecha de descarga (2 de diciembre de 2026) no cambió.
- No hay palabras causales como "debido a", "causó", "provocó" o "porque". La única palabra con "caus" es "no afirma causas".
- Todas las cifras están en formato colombiano. Los únicos números con punto decimal son versiones de software y nombres de modelo.
- `git status` muestra solo `M README.md`. No hice commit.

## Prompt 2 – Respuesta de la IA

Apliqué las dos correcciones y el proyecto se instala y ejecuta bien en un entorno nuevo desde CMD. La autoverificación no encontró nada que corregir. Las restricciones de tu mensaje llegaron cortadas después de "No ejecutes data_quality.ipynb ni data_preparation.ipynb,": cumplí esa y las de siempre (solo README.md, sin commit).

## Paso 1. Correcciones
- **Fila de EV08:** quedó con "Tipos de variables y gráficas" y "Documento PDF entregado aparte (no está en el repositorio)".
- **Cómo ejecutar:** ahora van primero los comandos de CMD (`.venv\Scripts\activate.bat`). Los de PowerShell quedan como alternativa, con la nota sobre `Activate.ps1`.

## Paso 2. Prueba en un entorno nuevo
1. **Entorno:** lo creé con `py -m venv %TEMP%\test_criminalidad` y lo activé con `activate.bat` desde CMD.
   - `py` usó **Python 3.14.0**.
   - Mi primer intento falló por un error mío de comillas en un comando de diagnóstico, no por el proyecto. Lo repetí sin ese comando.
2. **Instalación:** `python -m pip install -r requirements.txt` terminó con código 0. Últimas líneas:
   ```
   Successfully installed Jinja2-3.1.6 MarkupSafe-3.0.4 ... (lista completa)
   [notice] A new release of pip is available: 25.2 -> 26.3
   ```
   - Quedaron pandas 3.1.1, matplotlib 3.11.2, seaborn 0.13.2, jupyterlab 4.6.5, nbconvert 7.17.2 e ipykernel 7.4.0.
   - `pip check` respondió "No broken requirements found".
   - El kernel `python3` era el del entorno temporal, no el `.venv` del proyecto.
3. **Ejecución:** corrí `jupyter nbconvert --to notebook --execute notebooks\analytical_report.ipynb --output salida --output-dir %TEMP%\test_criminalidad`. Terminó con código 0 y escribió `salida.ipynb`, sin tocar el notebook del proyecto.
4. **Resultado:** se ejecutaron **29 de 29 celdas de código**, sin ningún error.
   - Las celdas de validación imprimieron "Carpeta de trabajo correcta" y "Validación de contenido: OK … 208675".
   - El notebook vuelve a guardar las 6 figuras en `reports/figures/`. Comparé su hash antes y después: son idénticas byte a byte.
5. **Limpieza:** borré `%TEMP%\test_criminalidad` y comprobé que ya no existe.

## Paso 3. Autoverificación
- **a. ¿Cada cifra del README aparece igual en el informe? Sí.** Las 24 cifras de los resultados aparecen tal cual en `reports/analytical_report.md`. También están ahí 58,6 % y 100.000, de la sección de fuentes.
  - "Menos de 3 MB" no está en el informe porque viene de la sección de fuentes que se conservó. Lo comprobé: el CSV más grande de `data/raw/` pesa 2.822.139 bytes.
- **b. ¿Existen todas las rutas y enlaces relativos? Sí.**
  - Los 6 enlaces e imágenes, las 12 rutas del árbol y los 12 archivos que nombran las tablas existen.
  - Las URL son las mismas que en el último commit y la fecha de descarga no cambió.
- **c. ¿Los comandos coinciden con los que funcionaron? Sí, en lo que probé.** Funcionaron `py -m venv`, `activate.bat` y `python -m pip install -r requirements.txt`, igual que en el README salvo la ruta del entorno. Hay tres cosas que no probé:
  - `git clone` no lo ejecuté, porque usé la copia local.
  - `jupyter lab` abre un servidor interactivo, así que en su lugar ejecuté el notebook con nbconvert, de la misma instalación de Jupyter.
  - No ejecuté `data_quality.ipynb` ni `data_preparation.ipynb`, por tu restricción.
  - Además, el README dice "Python 3.12 o superior", pero la prueba solo cubre la 3.14.
- **d. ¿Las versiones coinciden con requirements.txt? Sí:** pandas 3.1.1, Matplotlib 3.11.2, Seaborn 0.13.2 y JupyterLab 4.6.5.
- **e. ¿Queda alguna marca [VERIFICAR]? No**, quedan 0.

## Paso 4. Estado y secciones

`git status` muestra solo `modified: README.md` (sin commit).

````markdown
## Cómo ejecutar el proyecto en Windows

Requisitos: Python 3.12 o superior y Git. Las dependencias están en `requirements.txt` (pandas 3.1.1, Matplotlib 3.11.2, Seaborn 0.13.2 y JupyterLab 4.6.5, entre otras).

En el símbolo del sistema (CMD):

```bat
git clone https://github.com/LPAMENDEZ/criminalidad-medellin.git
cd criminalidad-medellin
py -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r requirements.txt
jupyter lab
```

Alternativa en PowerShell (cambia solo la activación del entorno):

```powershell
git clone https://github.com/LPAMENDEZ/criminalidad-medellin.git
cd criminalidad-medellin
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Si PowerShell bloquea `Activate.ps1` por la política de ejecución de scripts, usa los comandos de CMD.

En JupyterLab, abre los notebooks de la carpeta `notebooks/` en este orden y ejecuta en cada uno **Run → Restart Kernel and Run All Cells**:

1. `data_quality.ipynb`: diagnóstico de calidad de los datos originales.
2. `data_preparation.ipynb`: limpieza y estructuración; genera de nuevo los archivos de `data/processed/`.
3. `analytical_report.ipynb`: análisis del informe; genera de nuevo las figuras de `reports/figures/`.

## Evidencias del SENA

| Evidencia | Actividad | Entregables |
|---|---|---|
| GA1-220501094-01-AA1-EV06 | Diagnóstico de calidad de datos | `notebooks/data_quality.ipynb`, `reports/data_quality.md` |
| GA1-220501094-01-AA1-EV07 | Preparación, limpieza y estructuración de datos | `notebooks/data_preparation.ipynb`, `data/processed/` |
| GA1-220501094-01-AA1-EV08 | Tipos de variables y gráficas | Documento PDF entregado aparte (no está en el repositorio) |
| GA1-220501094-01-AA1-EV09 | Proyecto final: informe analítico de la idea de proyecto de ciencia de datos | `notebooks/analytical_report.ipynb`, `reports/analytical_report.md`, `reports/analytical_report.pdf`, `reports/figures/`, `prompts.md`, `docs/ai_conversations/` |
````
