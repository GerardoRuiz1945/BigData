# U2.1 — Análisis Exploratorio de Datos

Limpieza, transformación, visualización y exploración de conjuntos de datos.

## Estructura

```text
U2_1_analisis_exploratorio_datos/
├── .venv/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_analisis_exploratorio_datos.ipynb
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

## Uso

```powershell
jupyter lab notebooks/01_analisis_exploratorio_datos.ipynb
```

## Descripción de carpetas

- `data/raw/`: datos originales sin modificar.
- `data/processed/`: datos limpios o transformados.
- `notebooks/`: cuadernos de análisis y prácticas.
- `src/`: código reutilizable (funciones, scripts, módulos).
