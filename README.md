# Control de costos en obra con datos reales: 6 proyectos de construcción en Australia

Proyecto de portafolio de datos para control de obra, con Python, SQL (DuckDB) e IA.
Analizo costo, avance y desviaciones de 6 obras civiles reales para responder una pregunta práctica: **¿en qué semana ya se notaba que una obra se desviaba?**

## El dataset

- 6 obras civiles reales en Queensland, Australia.
- 12,139 registros de costo real, con presupuesto, avance y revenue.
- Seguimiento durante casi 109 semanas consecutivas.
- 6 archivos Excel de 8 hojas enlazadas cada uno.

**Fuente:** Brett Thiele, Michael Ryan y Alireza Abbasi (UNSW Canberra), 2021.
Descarga: https://doi.org/10.6084/m9.figshare.12998822.v2
Artículo: https://doi.org/10.1016/j.dib.2020.106659

**Licencia:** CC BY 4.0, que permite redistribuir con crédito a los autores. Por eso los 6 Excel originales (P01 a P06) están en `data/raw/`, sin modificar.

**Cómo citar:**
Thiele, B., Ryan, M., & Abbasi, A. (2021). Developing a dataset of real projects for portfolio, program and project control management research. *Data in Brief*, 34, 106659. https://doi.org/10.1016/j.dib.2020.106659

## Estructura del repo

| Carpeta | Qué contiene |
|---|---|
| `data/raw/` | Excel originales (o instrucciones para descargarlos) |
| `data/processed/` | Tablas limpias |
| `src/` | Scripts numerados (`01_explorar.py`, `02_limpiar.py`, `03_modelo.sql`, …) |
| `outputs/figuras/` | Gráficas de cada episodio |
| `docs/diccionario.md` | Qué significa cada columna |

## Serie de episodios

| # | Tema | Estado |
|---|---|---|
| 0 | Ordenar el repo | En curso |
| 1 | El dataset: 6 obras reales y por qué casi nunca hay datos públicos de obra | Pendiente |
| 2 | De 6 Excel a una sola base en DuckDB | Pendiente |
| 3 | La curva S: valor planeado vs. valor ganado vs. costo real | Pendiente |
| 4 | CPI y SPI de las 6 obras | Pendiente |
| 5 | Repo terminado y resumen ejecutivo con IA | Pendiente |

Los enlaces a cada publicación de LinkedIn se agregan aquí conforme salgan.

## Autor

José, ingeniero civil especializado en control de obra.
