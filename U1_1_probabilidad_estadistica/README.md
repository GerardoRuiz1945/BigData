# U1.1 — Probabilidad y Estadística

Fundamentos de probabilidad, estadística descriptiva e inferencial aplicados al análisis de datos.

## Estructura

```text
U1_1_probabilidad_estadistica/
├── .venv/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_probabilidad_estadistica.ipynb
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

## Entorno virtual

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Dependencias

- `jupyterlab>=4.2`
- `numpy>=1.26`
- `pandas>=2.2`
- `matplotlib>=3.9`
- `seaborn>=0.13`
- `scipy>=1.13`

## Uso

```powershell
jupyter lab notebooks/01_probabilidad_estadistica.ipynb
```

## Descripción de carpetas

- `data/raw/`: datos originales sin modificar.
- `data/processed/`: datos limpios o transformados.
- `notebooks/`: cuadernos de análisis y prácticas.
- `src/`: código reutilizable (funciones, scripts, módulos).
