# Criminalidad en Medellín: delitos más frecuentes y su variación

Proyecto de análisis de datos sobre los delitos con más casos registrados en Medellín y su variación entre 2020 y 2025, desarrollado con Python y Pandas.

**Aprendiz:** Liliana Sofia Panesso Mendez · Análisis y Desarrollo de Software, SENA

| Evidencia | Actividad | Entregables |
|---|---|---|
| GA1-220501094-01-AA1-EV06 | Diagnóstico de calidad de datos | `notebooks/data_quality.ipynb`, `reports/data_quality.md` |
| GA1-220501094-01-AA1-EV07 | Preparación, limpieza y estructuración de datos | `notebooks/data_preparation.ipynb`, `data/processed/` |

## Pregunta analítica

¿Cuáles son los delitos con mayor cantidad de casos registrados en Medellín y cómo ha variado su número de casos entre 2020 y 2025?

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

**Las fuentes no se mezclan en una misma serie:** los totales anuales de MEData y del Ministerio de Defensa difieren hasta en un 58,6 % en algunas conductas (ver la sección 4.4 del notebook). La serie 2020–2025 usa solo el Ministerio de Defensa.

Todos los archivos de `data/raw/` se conservan sin modificaciones y son de tamaño reducido (menos de 3 MB cada uno).

## Estructura del repositorio

```
criminalidad-medellin/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/                          # datasets originales, sin modificar
│   └── processed/                    # datasets limpios y estructurados (EV07)
├── notebooks/
│   ├── data_quality.ipynb            # diagnóstico de calidad (EV06)
│   └── data_preparation.ipynb        # limpieza, análisis y estructuración (EV07)
└── reports/
    └── data_quality.md               # informe técnico del diagnóstico (EV06)
```

## Requisitos

- Python 3.12 o superior
- Git

Las dependencias están en `requirements.txt` (pandas 3.1.1 y JupyterLab 4.6.5, entre otras).

## Cómo ejecutar el proyecto

Comandos para Windows PowerShell:

```powershell
git clone https://github.com/LPAMENDEZ/criminalidad-medellin.git
cd criminalidad-medellin
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

En macOS o Linux, el entorno se activa con `source .venv/bin/activate`.

En JupyterLab, abre los notebooks en este orden y ejecuta en cada uno **Run → Restart Kernel and Run All Cells**:

1. `notebooks/data_quality.ipynb`: diagnóstico de calidad.
2. `notebooks/data_preparation.ipynb`: limpieza, análisis y estructuración. Al ejecutarlo se generan de nuevo los archivos de `data/processed/`.

También se puede ejecutar sin abrir JupyterLab:

```powershell
jupyter nbconvert --to notebook --execute --inplace notebooks/data_preparation.ipynb
```

## Transformaciones realizadas (EV07)

### Limpieza y estandarización (Lección 2)

- **Tipos de datos:** `fecha_hecho` (texto con hora 00:00) se convirtió a fecha y `cantidad` (texto) a entero. En MEData, `Codigo_comuna` pasó de texto a entero (`Int64`).
- **Duplicados:** las filas idénticas (28.251 en Homicidio, Hurto a residencia y Extorsión) no se eliminaron, porque son hechos distintos ocurridos el mismo día y la fuente no tiene un identificador por caso. Se consolidaron sumando los casos por día y conducta, sin perder ningún caso.
- **Valores faltantes:**
  - Se eliminó la columna `tipo_delito` de Hurto a residencia, que estaba 100 % vacía.
  - Los 27 nulos de `arma_medio` y `modalidad_presunta` en Homicidio se completaron con las etiquetas que ya usa la fuente (`No reportado` y `No reportada`).
  - En MEData, `SIN DATO` se convirtió en un nulo real y no se imputó.
- **Columnas constantes:** se eliminaron las columnas de ubicación (`cod_depto`, `departamento`, `cod_muni`, `municipio`), después de verificar que todos los registros son de Medellín.
- **Estandarización:**
  - Las categorías se escribieron con mayúscula inicial.
  - Los códigos de comuna `1.0` se unificaron como `1`.
  - Las conductas quedaron con los mismos nombres que usa MEData. Los hurtos de vehículos se separaron en Hurto de carro y Hurto de moto.
- **Funciones y pipeline:** cada transformación es una función reutilizable. Las funciones se encadenan con `pipe()` y se validan con `assert` (filas, total de casos, nulos y tipos).

### Filtrado, agrupación e indicadores (Lección 3)

- Filtro del período 2020–2025 con `between()`. También se usan filtros con `isin()` y `query()`, y ordenamiento con `sort_values()` y `nlargest()`.
- Resúmenes con `groupby()` y `agg()`, una tabla dinámica de conducta por año con `pivot_table()` y una categorización de la tendencia con `pd.cut()`.
- Indicadores:
  1. Total de casos y ranking por conducta.
  2. Participación de cada conducta en el total.
  3. Variación porcentual anual.
  4. Variación acumulada 2020–2025, clasificada como Aumenta, Estable o Disminuye.

### Combinación y estructuración (Lección 4)

- `concat()` de los seis datasets del Ministerio de Defensa en una tabla única de casos por día y conducta.
- `merge()` con una grilla de año, mes y conducta, para que los meses sin casos aparezcan con 0.
- `merge()` con MEData para comparar fuentes, y con el Banco Mundial para una tabla de contexto de homicidios.
- Validación de claves con `validate="one_to_one"` e `indicator=True`, y comprobación de que el total de casos coincide en las tablas diaria, mensual y anual.

## Datasets procesados

| Archivo en `data/processed/` | Filas | Contenido |
|---|---|---|
| `crimes_daily_2020_2025.csv` | 11.617 | Casos por día y conducta (`fecha`, `anio`, `mes`, `conducta`, `casos`) |
| `crimes_monthly_2020_2025.csv` | 504 | Casos por mes y conducta (72 meses × 7 conductas), con los meses sin casos en 0 |
| `crimes_annual_indicators_2020_2025.csv` | 42 | Casos, participación, variación anual y ranking por año y conducta |
| `crimes_by_comuna_2020_2023.csv` | 520 | Casos por comuna, año y conducta (MEData) |
| `homicides_context_2020_2025.csv` | 6 | Homicidios en Medellín y tasa nacional de Colombia del Banco Mundial (hasta 2023) |

Los archivos usan codificación UTF-8. Para leer la tabla diaria con la fecha como fecha: `pd.read_csv("data/processed/crimes_daily_2020_2025.csv", parse_dates=["fecha"])`.

## Resultados principales

- Entre 2020 y 2025 se registraron 208.675 casos de las siete conductas en Medellín. Los delitos con más casos fueron:
  - el **hurto a persona** (152.747 casos, 73,2 %);
  - el **hurto de moto** (33.092 casos, 15,9 %);
  - el **hurto a residencia** (9.986 casos, 4,8 %).
- El total de casos creció de 25.692 en 2020 a 43.059 en 2023, y bajó en 2024 (−17,1 %) y en 2025 (−5,4 %).
- La **extorsión** es la única conducta que aumentó todos los años: tuvo 53,3 % más casos en 2025 que en 2020.
- Homicidio, hurto de carro y hurto a residencia se mantuvieron estables (variación 2020–2025 entre −10 % y +10 %).

El diagnóstico de calidad de EV06 se encuentra en el [informe técnico](reports/data_quality.md).

## Limitaciones

- Los datos corresponden a delitos denunciados y registrados: los casos no denunciados no aparecen.
- Las fuentes pueden actualizar sus cifras después de la fecha de descarga.
- El análisis por comuna solo cubre 2020–2023, y el 3,4 % de esos casos no tiene comuna registrada.
- La tasa de homicidios del Banco Mundial es nacional y llega hasta 2023, por lo que se usa solo como contexto.
