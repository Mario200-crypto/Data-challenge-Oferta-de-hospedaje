# Data Challenge Mundial 2026 – Equipo 7: Oferta de hospedaje (Airbnb CDMX)

Efecto del Mundial 2026 (CDMX, 11 jun – 5 jul) sobre la oferta de Airbnb en Ciudad de México, con efectos fijos por alcaldía, semana del año y año.

## Datos
Fuente: Inside Airbnb, Mexico City (https://insideairbnb.com/get-the-data/). Para versiones anteriores, usar "show archived data" en la sección de Mexico City.

Guardar en la carpeta `data/` con estos nombres:

| Archivo en `data/` | Archivo original de Inside Airbnb | Corte |
|---|---|---|
| `listings_jun.csv` | `listings.csv` (Summary information) | junio 2026 (archivado) |
| `listings_sep.csv.gz` | `listings.csv.gz` (Detailed Listings) | 23-sep-2026 |
| `reviews_sep.csv` | `reviews.csv` (Summary Review data) | 23-sep-2026 |
| `reviews_jun.csv` | `reviews.csv` (Summary Review data) | junio 2026 (archivado) |

Links del corte de septiembre:
- https://data.insideairbnb.com/mexico/df/mexico-city/2026-09-23/data/listings.csv.gz
- https://data.insideairbnb.com/mexico/df/mexico-city/2026-09-23/visualisations/reviews.csv

## Cómo replicar
1. `pip install pyfixest statsmodels pandas matplotlib`
2. Abrir `Data_Challenge_Equipo7.ipynb` y correr todas las celdas en orden.
3. Las tablas y gráficas se guardan en `output/`.

## Contenido del notebook
1. Modelo final (principal): anuncios creados, activos y primera reseña, con ventanas de anticipación, torneo y después. Placebo 2025.
2. Oferta medida por ID: event study semanal.
3. Robustez: versión semanal con primera reseña.
4. Robustez: versión mensual.
5. Heterogeneidad por anillos.
