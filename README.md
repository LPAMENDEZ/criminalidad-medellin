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

Requisitos: Python 3.12 o superior y Git. La instalación se probó en un entorno nuevo con Python 3.14. Las dependencias están en `requirements.txt` (pandas 3.1.1, Matplotlib 3.11.2, Seaborn 0.13.2 y JupyterLab 4.6.5, entre otras).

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

## Uso de inteligencia artificial

En cada apartado del proyecto se usó Claude Code (modelo Claude Opus 5.5) como asistente, y cada resultado se verificó contra las salidas de los notebooks. Los prompts, las técnicas, los errores detectados y las verificaciones están en [prompts.md](prompts.md), y las conversaciones en [docs/ai_conversations/](docs/ai_conversations/).

## Evidencias del SENA

| Evidencia | Actividad | Entregables |
|---|---|---|
| GA1-220501094-01-AA1-EV06 | Diagnóstico de calidad de datos | `notebooks/data_quality.ipynb`, `reports/data_quality.md` |
| GA1-220501094-01-AA1-EV07 | Preparación, limpieza y estructuración de datos | `notebooks/data_preparation.ipynb`, `data/processed/` |
| GA1-220501094-01-AA1-EV08 | Tipos de variables y gráficas | Documento PDF entregado aparte (no está en el repositorio) |
| GA1-220501094-01-AA1-EV09 | Proyecto final: informe analítico de la idea de proyecto de ciencia de datos | `notebooks/analytical_report.ipynb`, `reports/analytical_report.md`, `reports/analytical_report.pdf`, `reports/figures/`, `prompts.md`, `docs/ai_conversations/` |

## Autora

Liliana Sofia Panesso Mendez · Ficha 3223873 · Análisis y Desarrollo de Software, SENA
