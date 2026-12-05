# U5.1 — PySpark y Big Data

Procesamiento distribuido de grandes volúmenes de datos con PySpark.

## Estructura

```text
U5_1_pyspark/
├── .venv/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_pyspark.ipynb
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
- `pyspark>=3.5`

## Uso

```powershell
jupyter lab notebooks/01_pyspark.ipynb
```

## Descripción de carpetas

- `data/raw/`: datos originales sin modificar.
- `data/processed/`: datos limpios o transformados.
- `notebooks/`: cuadernos de análisis y prácticas.
- `src/`: código reutilizable (funciones, scripts, módulos).
