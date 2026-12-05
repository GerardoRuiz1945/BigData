# Proyecto Final — Movilidad NYC 2025

Proyecto de Big Data sobre movilidad urbana en la Ciudad de Nueva York (2025).
El flujo de trabajo va desde los datos crudos hasta un tablero interactivo:

```
Ingesta (Databricks) → Bronze → Silver → Gold → CSV ligeros → Tableau → Presentación
```

## Estructura del proyecto

```
Proyecto_Final_Movilidad_NYC_2025/
├── notebooks/          # .ipynb exportado y ejecutado desde Databricks
├── data_gold_tableau/  # Solo los 4 CSV ligeros ya agregados en Databricks
├── tableau/            # Archivo .twbx o enlace a Tableau Public
├── docs/               # Presentación en PDF y diagrama de arquitectura
└── README.md
```

### Descripción de cada carpeta

| Carpeta | Contenido | Estado |
|---|---|---|
| `notebooks/` | Notebook `.ipynb` exportado desde Databricks, con las celdas ejecutadas y sus salidas. | Pendiente |
| `data_gold_tableau/` | Únicamente los 4 CSV agregados (capa Gold) que alimentan el tablero. | Pendiente |
| `tableau/` | Libro de Tableau (`.twbx`) o archivo `.txt` con el enlace a Tableau Public. | Pendiente |
| `docs/` | Presentación final en PDF y diagrama de arquitectura (PNG/PDF). | Pendiente |

## Entregables

- [ ] Notebook de Databricks exportado y ejecutado en `notebooks/`.
- [ ] 4 CSV ligeros (agregados) en `data_gold_tableau/`.
- [ ] Tablero de Tableau (`.twbx`) o enlace público en `tableau/`.
- [ ] Presentación en PDF en `docs/`.
- [ ] Diagrama de arquitectura en `docs/`.

## Convención para los 4 CSV de `data_gold_tableau/`

Los archivos deben ser ligeros (agregados, no datos a nivel de viaje) y con
nombres descriptivos, por ejemplo:

```
data_gold_tableau/
├── 01_<agregado_principal>.csv
├── 02_<agregado_secundario>.csv
├── 03_<agregado_terciario>.csv
└── 04_<agregado_cuarto>.csv
```

> Reemplaza los nombres de ejemplo por los agregados reales generados en
> Databricks (por ejemplo: viajes por día/hora, por zona, por tipo de servicio,
> por condiciones climáticas, etc.).

## Flujo de datos (resumen)

1. **Ingesta:** carga de los datos de movilidad de NYC 2025 en Databricks.
2. **Bronze:** datos crudos tal como llegan, sin transformaciones.
3. **Silver:** limpieza, tipado, deduplicación y validación.
4. **Gold:** agregaciones listas para análisis y visualización.
5. **Exportación:** 4 CSV ligeros hacia `data_gold_tableau/`.
6. **Visualización:** tablero en Tableau publicado en `tableau/`.
7. **Documentación:** presentación y diagrama de arquitectura en `docs/`.

## Notas

- El `.gitignore` del proyecto bloquea datos crudos/intermedios (`data/`, `raw/`,
  `bronze/`, `silver/`), formatos pesados (`.parquet`, `.orc`, `.delta`, `.hyper`,
  `.zip`, etc.) y credenciales.
- Todos los `.csv` se ignoran **excepto** los de `data_gold_tableau/`, así que
  solo esos 4 agregados quedan versionados.
- Se conservan los entregables: notebook `.ipynb`, tablero `.twbx`, PDFs y el
  diagrama de arquitectura.
- Mantener este README actualizado a medida que se completen los entregables.
