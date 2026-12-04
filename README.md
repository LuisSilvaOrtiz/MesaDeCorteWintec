# Productividad y costos operacionales de la mesa de corte Wintec

**Diplomado en Ingeniería de Datos con Python · DPL1056 · Grupo 05** (Luis Silva, Iván Gallegos)

Análisis de productividad y costos operacionales para la mesa de corte de la empresa Wintec en base a los archivos de log de operación de la mesa de corte, la API de costo de energía de la Comisión Nacional de Energía y el Banco Central de Chile (valor del dólar).

Los datos considerados son del 27 de mayo al 28 de noviembre. Anterior a este trabajo no existía una herramienta de medición de rendimiento y costo de la operatividad de la mesa de corte.

## Big Idea

Entre junio y noviembre de 2026 la mesa de corte de Wintec subió su productividad lo suficiente para **bajar el costo por plancha un 8 %**, aun cuando el costo de la hora-hombre (+11,3 %) y el de la electricidad (+6,8 %) subieron. Agosto fue el mes menos productivo y el más caro por plancha ($825,73 CLP).

El análisis cruza los registros operacionales de la máquina (5 CSV HOP) con el dólar observado del Banco Central de Chile, el precio medio de mercado eléctrico de la CNE y el tipo de cambio del Banco Mundial.



## Cómo ejecutarlo en VS Code
### Requisitos

- Python 3.11 o superior.
- VS Code con las extensiones **Python** y **Jupyter** de Microsoft (pestaña *Extensions*, buscar por nombre e instalar).
### Ejecución

1. Clonar el repositorio y abrirlo en VS Code.
2. Copiar `.env.example` como `.env` y agregar el token del BCCh (se entrega aparte).
3. Abrir `notebooks/e1_analisis.ipynb`, crear un entorno virtual desde Select Kernel usando `requirements.txt`.
4. Run All.



## Estructura

```
├── README.md
├── requirements.txt
├── .env.example        # plantilla de variables
├── .gitignore          # excluye .env, caché, checkpoints y archivos del SO
├── data/
│   ├── README.md       # fuente, licencia, fecha y regeneración de cada archivo
│   └── HOP0001.csv … HOP0005.csv
├── figures/            # figuras exportadas por el notebook (B1–B9)
└── notebooks/
    └── e1_analisis.ipynb
```

## Variables de entorno (`.env`)

| Variable | Uso |
|---|---|
| `BCCH_TOKEN` | Token de la API del Banco Central de Chile. Vacío = usa respaldo. |
| `WINTEC_OFFLINE` | `1` para no consultar APIs externas (solo respaldo). |
| `WINTEC_DATA_URL` | Opcional: URL «raw» de `data/` si los CSV no están en local (p. ej. en Colab). |

## Fuentes

- Wintec, registros HOP de la mesa de corte (fuente interna).
- Banco Central de Chile, API BDE, dólar observado.
- Comisión Nacional de Energía, Precio Medio de Mercado 2026.