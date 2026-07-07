# Weather Data Stack 🌦️

Pipeline de datos completo containerizado con Docker, construido con una **arquitectura medallón** (Raw → Staging → Marts), orquestado con Airflow y visualizado con Metabase.

## Arquitectura

El stack implementa el patrón de **arquitectura medallón**, muy usado en ingeniería de datos, donde la información va ganando calidad y valor a medida que atraviesa capas sucesivas:

| Capa medallón | Schema Postgres | Tipo de objeto | Contenido |
|---|---|---|---|
| 🥉 **Bronze (Raw)** | `raw` | Tablas | Datos crudos, tal cual llegan de la API, sin transformar |
| 🥈 **Silver (Staging)** | `staging` | Vistas | Datos limpios: sin nulos, sin duplicados, normalizados |
| 🥇 **Gold (Marts)** | `marts` | Tablas | Datos agregados y listos para análisis/BI |

```
API (Open-Meteo, HTTPS) 
        │
        ▼
  ┌───────────┐        ┌──────────────┐        ┌─────────────┐
  │  raw      │──────▶ │  staging     │──────▶ │   marts     │
  │ (Bronze)  │  dbt   │  (Silver)    │  dbt   │  (Gold)     │
  │  Tablas   │        │  Vistas      │        │  Tablas     │
  └───────────┘        └──────────────┘        └─────────────┘
                                                        │
                                                        ▼
                                                  📊 Metabase (BI)
```

## Componentes del stack

| # | Contenedor | Rol |
|---|---|---|
| 1 | **etl** (Python) | Dos jobs: carga inicial (histórico) y carga incremental, vía API pública HTTPS (Open-Meteo) |
| 2 | **db** (PostgreSQL 16) | Almacena los 3 schemas de la arquitectura medallón: `raw`, `staging`, `marts` |
| 3 | **adminer** | UI web ligera para explorar/administrar la base de datos |
| 4 | **dbt** | Transforma `raw` → `staging` (vistas) → `marts` (tablas). Expone la UI de documentación de dbt (linaje de modelos) |
| 5 | **airflow** | Orquesta la ejecución periódica de la carga incremental (`etl`) y el refresco de las transformaciones (`dbt run`) |
| 6 | **metabase** | Dashboard de BI sobre los datos ya agregados en `marts` |

Todos los contenedores se comunican a través de una **red Docker interna** (`datanet`), resolviéndose por nombre de servicio (`db`, `etl`, etc.), con redirección de puertos hacia el host para las interfaces web.

## Puertos expuestos

| Servicio | Puerto | UI |
|---|---|---|
| PostgreSQL | `5432` | — (acceso por cliente SQL) |
| Adminer | `8080` | Explorador de base de datos |
| dbt docs | `8081` | Documentación y linaje de modelos dbt |
| Airflow | `8082` | Orquestación y monitorización de DAGs |
| Metabase | `8083` | Dashboards y BI |

## Fuente de datos

Se utiliza la API pública y gratuita **[Open-Meteo](https://open-meteo.com/)** (HTTPS, sin necesidad de API key):
- **Archive API**: histórico meteorológico para la carga inicial.
- **Forecast API**: datos actuales/previsión para la carga incremental.

Ciudades monitorizadas: Madrid, Salamanca y Barcelona (configurable en `etl/config.py`).

## Modelos de datos

**`raw.weather_hourly`**: temperatura, humedad, viento y código de tiempo por hora y ciudad, tal como llega de la API.

**`staging.vw_weather_clean`** (vista dbt): limpia registros sin temperatura, elimina duplicados y normaliza el nombre de ciudad.

**`marts.weather_daily_avg`** (tabla dbt): media diaria de temperatura, humedad y viento por ciudad.

**`marts.weather_hourly_pattern`** (tabla dbt): patrón medio por hora del día y ciudad — permite ver cómo varía la temperatura a lo largo de un día típico.

## Dashboard (Metabase)

Ejemplo de visualización construida sobre la capa **Gold (marts)**:

![Dashboard Metabase](./screenshots/dashboard_metabase.png)

*Evolución de la temperatura media diaria por ciudad — datos agregados desde `marts.weather_daily_avg`.*

## Orquestación (Airflow)

El DAG `weather_pipeline` encadena dos tareas cada 15 minutos:

1. `carga_continuada` → ejecuta el job incremental del contenedor `etl`.
2. `dbt_run` → refresca las vistas de `staging` y las tablas de `marts` con los datos nuevos.

```
carga_continuada  >>  dbt_run
```

Airflow lanza estas tareas como **contenedores hermanos** (mediante acceso al socket de Docker del host), en vez de tener el código embebido directamente en el propio contenedor de Airflow.

## Cómo levantar el stack

```bash
git clone <url-del-repo>
cd stack
docker compose up -d --build
```

Espera a que todos los contenedores estén `Up`/`Healthy`:

```bash
docker compose ps
```

Accede a las distintas UIs en `http://<IP_DEL_HOST>:<puerto>` según la tabla de puertos de arriba.

## Estructura del repositorio

```
stack/
├── docker-compose.yml
├── etl/                  # Contenedor Python: carga inicial + incremental
├── postgres/
│   └── init/             # Scripts SQL: schemas y tabla raw
├── dbt_project/          # Modelos dbt: staging (vistas) y marts (tablas)
├── airflow/
│   └── dags/              # DAG de orquestación
└── screenshots/           # Capturas para este README
```
