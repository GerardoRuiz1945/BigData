# U4.1 — Clustering

Aprendizaje no supervisado y segmentación de clientes mediante técnicas de clustering.

## Estructura

```text
U4_1_clustering/
├── .venv/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_clustering.ipynb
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
- `scikit-learn>=1.5`

## Uso

```powershell
jupyter lab notebooks/01_clustering.ipynb
```

## Descripción de carpetas

- `data/raw/`: datos originales sin modificar.
- `data/processed/`: datos limpios o transformados.
- `notebooks/`: cuadernos de análisis y prácticas.
- `src/`: código reutilizable (funciones, scripts, módulos).
