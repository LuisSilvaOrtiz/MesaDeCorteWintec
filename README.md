# Productividad y costos operacionales de la mesa de corte Wintec

**Diplomado en Ingeniería de Datos con Python · DPL1056 · Grupo 05** (Luis Silva, Iván Gallegos)

## Big Idea

Entre junio y noviembre de 2026 la mesa de corte de Wintec subió su productividad lo suficiente para **bajar el costo por plancha un 8 %**, aun cuando el costo de la hora-hombre (+11,3 %) y el de la electricidad (+6,8 %) subieron. Agosto fue el mes menos productivo y el más caro por plancha ($825,73 CLP).

El análisis cruza los registros operacionales de la máquina (5 CSV HOP) con el dólar observado del Banco Central de Chile, el precio medio de mercado eléctrico de la CNE y el tipo de cambio del Banco Mundial.

## Cómo ejecutarlo en VS Code

### Requisitos

- Python 3.11 o superior.
- VS Code con las extensiones **Python** y **Jupyter** de Microsoft (pestaña *Extensions*, buscar por nombre e instalar).

### Paso a paso, sin usar la terminal

1. **Clonar el repositorio.** En VS Code, abrir la paleta con `Cmd+Shift+P` (`Ctrl+Shift+P` en Windows), escribir **Git: Clone**, pegar la URL del repositorio y elegir una carpeta. Al terminar, aceptar **Open**.
2. **Crear el archivo `.env`.** En el explorador de archivos, duplicar `.env.example` (clic derecho, *Copy* y *Paste*) y renombrar la copia a `.env`. Abrirlo y pegar el token del BCCh después de `BCCH_TOKEN=`. El token se entrega por un canal aparte y nunca se sube al repositorio. Si se deja vacío, el notebook usa los valores de respaldo y corre igual.
3. **Abrir el notebook** `notebooks/e1_analisis.ipynb`.
4. **Crear el entorno e instalar las dependencias.** Arriba a la derecha, hacer clic en **Select Kernel**, luego en **Python Environments…**, **Create Python Environment** y **Venv**. Elegir la versión de Python (3.11 o superior) y, cuando VS Code pregunte por dependencias, **marcar `requirements.txt`** y aceptar. VS Code crea la carpeta `.venv`, instala todo y la deja seleccionada como kernel.
5. **Ejecutar.** Hacer clic en **Run All**. Las figuras se guardan en `figures/`.

No hay que seleccionar archivos ni escribir rutas: el notebook encuentra la raíz del repositorio, lee los CSV desde `data/` y el token desde `.env`.

> Si VS Code pregunta "Install ipykernel?" al ejecutar, responder **Install**.

### Alternativa con la terminal

```bash
git clone <URL-del-repositorio>
cd <carpeta-del-repositorio>

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # Windows: copy .env.example .env
```

Luego seguir desde el paso 3 y, en **Select Kernel → Python Environments…**, elegir `.venv`.

Para ejecutarlo sin abrir VS Code:

```bash
pip install nbconvert
jupyter nbconvert --to notebook --execute notebooks/e1_analisis.ipynb --output /tmp/e1_ejecutado.ipynb
```

## Estructura

```
├── README.md
├── requirements.txt
├── .env.example        # plantilla de variables; copiar como .env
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