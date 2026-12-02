# Datos

| Archivo | Fuente | Licencia | Fecha de obtención | Cómo regenerar |
|---|---|---|---|---|
| `HOP0001.csv` … `HOP0005.csv` | Wintec, registros HOP de la mesa de corte (fuente interna) | Uso autorizado por Wintec; permiso de difusión por confirmar | [completar] | Exportar los registros HOP desde el sistema de la mesa de corte (UTF-16, separador tabulación) |

Formato: UTF-16, separado por tabulaciones, columnas `Date`, `Time`, `Address`, `Pre Value`, `Change Value`.

## Fuentes externas (no se guardan aquí)

El notebook las consulta en cada ejecución y guarda una caché local en `.cache_wintec/` (ignorada por git):

- **Banco Mundial WDI** `PA.NUS.FCRF` — CC BY 4.0. Sin credenciales.
- **BCCh, dólar observado** `F073.TCO.PRE.Z.D` — requiere `BCCH_TOKEN` en `.env`. Si no está, se usan los promedios mensuales de respaldo escritos en el notebook.
- **CNE, Precio Medio de Mercado (PMM SEN)** — Excel oficial descargado por HTTP. Si falla, se usa el respaldo escrito en el notebook.
