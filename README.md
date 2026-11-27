# Control de costos en obra con datos reales: 6 proyectos de construcción en Australia

Proyecto de portafolio de datos para control de obra, con Python, SQL (DuckDB) e IA.
Analizo costo, avance y desviaciones de 6 obras civiles reales para responder una pregunta práctica: **¿en qué semana ya se notaba que una obra se desviaba?**

## El dataset

- 6 obras civiles reales en Queensland, Australia.
- Más de 12,000 registros de costo real, con presupuesto, avance y revenue.
- Seguimiento durante unas 109 semanas.
- 6 archivos Excel de 8 hojas enlazadas cada uno.

**Fuente:** Thiele, Ryan y Abbasi (2021), *Data in Brief*.
Descarga: https://doi.org/10.6084/m9.figshare.12998822.v2
Artículo: https://www.sciencedirect.com/science/article/pii/S2352340920315390

> Los datos no se incluyen en este repo hasta confirmar la licencia. Descarga los Excel desde el enlace y colócalos en `data/raw/`.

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
