# DS7002 Spatial Data Analysis (Weeks 1–4)

Practical companion to the single Word portfolio, with simple Python and R notebooks. The ZIP is supplementary evidence, not a replacement for the required Word submission.

## Run

1. Extract the ZIP and open a terminal in the extracted repository folder.
2. Install Python 3.11+ and run `python -m pip install -r requirements.txt`.
3. Start `jupyter notebook`. Open each notebook from the repository root and select **Run All**.

Python notebooks use relative paths, include executed outputs, and save figures in `plots/`. Each is independent. Week 2 also runs a SpatiaLite SQL check if the system extension `mod_spatialite` is installed (on Linux it is commonly provided by `libsqlite3-mod-spatialite`). Without it the GeoPandas analysis still runs. On Windows/macOS, install SpatiaLite for your platform and, if necessary, replace the extension name with its installed path.

For R, install R 4.2+ and Jupyter, then use the R console:
```r
install.packages(c("IRkernel", "sf", "dplyr", "ggplot2", "classInt", "units", "lwgeom"))
IRkernel::installspec()
```
Open the two notebooks in `R/` with the R kernel. R is not installed in the preparation environment; these notebooks are source-only and their outputs must be generated locally. No R results are claimed.

## Contents

- Week 1: photograph resolution, raster encoding, geometry and topology.
- Week 2: spatial queries, boundary predicates, area/distance conditions and SpatiaLite.
- Week 3: municipal centroids and HDI, indigenous intersection, closest projects, buffers and housing aggregation.
- Week 4: unemployment choropleth, classification comparison, proportional and graduated symbols, and seven legend sketches.
- R: matching practical workflows for Weeks 3 and 4.
- data: the original supplied photograph and three spatial archives, downloaded-source unemployment table, and the generated Q3 intersection shapefile (all sidecar files must stay together).
- plots: generated PNG figures for use in the Word portfolio.

## Data and sources

The three original archives are supplied with DS7002 Week 3:
- https://jonnyphillips.github.io/Intro_Spatial/Day_2/Data/municipalities.zip
- https://jonnyphillips.github.io/Intro_Spatial/Day_2/Data/BC250_Terra_Indigena_A.zip
- https://jonnyphillips.github.io/Intro_Spatial/Day_2/Data/MCMV_new.zip

The supplied municipality data contain 2010 HDI values. Housing project dates are not documented in the supplied fields; the maps describe the supplied records, not current housing conditions.

`unemployment.csv`: 27 federation-unit rates, transcribed from IBGE (2025), Quarterly Continuous PNAD, Q4 2024, unemployment of persons aged 14 and over. Values are percentages, reported to one decimal place. National average excluded from the state join.
- [IBGE release, 14 February 2025](https://agenciadenoticias.ibge.gov.br/en/agencia-press-room/2185-news-agency/releases-en/42709-quarterly-continuous-pnad-unemployment-retreats-in-three-out-of-27-fus-in-q4-2024)
- [IBGE quarterly report, Table 1](https://ftp.ibge.gov.br/Trabalho_e_Rendimento/Pesquisa_Nacional_por_Amostra_de_Domicilios_continua/Trimestral/Novos_Indicadores_Sobre_a_Forca_de_Trabalho/pnadc_202404_trimestre_novos_indicadores.pdf#page=9)

Week 2 uses synthetic demonstration geometries, not a real study area. Keep the repository private because it contains a personal photo and university-supplied files. Confirm dataset redistribution permission and whether your tutor permits a supplementary repository link. Class references appear within notebooks.

## Checks

All four Python notebooks' code cells were run sequentially with actual data; their outputs and figures were embedded in the notebooks. SpatiaLite 5.1.0 and GeoPandas agreed on the synthetic building query. Python 3.12, GeoPandas 1.2.1, Shapely 2.2.0, pandas 3.1.2 and Matplotlib 3.10.8 were used. The notebook execution used a local Python process because the hosted Jupyter kernel socket was restricted.

QGIS 3.40.6 independently validated two Week 3 results: 645 unique São Paulo municipality codes and 8,085.35 km² of intersection in EPSG:31982. To reproduce in QGIS: load the shapefiles, dissolve municipality parts by COD_MUN, select SP or GAUCHA DO NORTE, select Parque do Xingu, reproject the two selected layers to EPSG:31982 and run Intersection. Calculate geometry area in km². The Python notebook also checks unmatched housing records and housing totals. Review the original lab questions and tutor feedback before submitting the Word portfolio.
