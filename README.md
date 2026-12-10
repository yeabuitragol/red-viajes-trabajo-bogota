# ¿Dónde trabajas y cómo llegas?

Red de viajes al trabajo y tiempo de viaje en Bogotá y su región, con la Encuesta de
Movilidad de Hogares 2023 (EODH 2023).

Proyecto final del curso Análisis de Redes, Maestría, Universidad Nacional de Colombia.
Autor: Yeison Armando Buitrago López.

## Qué hay aquí

| Archivo o carpeta | Qué es |
|---|---|
| `proyecto_final_utam.Rmd` | Todo el análisis en R: lee la encuesta, arma las redes entre UTAM, calcula las medidas, Louvain, SBM, matrices W, I de Moran, modelos SAR y SEM, y produce las figuras. |
| `sbm_utam_bernoulli.rds` | El SBM ya ajustado. Si existe, el Rmd lo usa en lugar de volver a ajustarlo (tarda). Si lo borras, se vuelve a estimar. |
| `datos/` | Aquí va la encuesta. No se incluye en el repositorio: ver `datos/README.md`. |
| `latex/articulo/` | El artículo en LaTeX (`main.tex`, secciones, referencias y figuras). |
| `latex/presentacion/` | La presentación en Beamer. |
| `latex/fuentes/` | Fuentes de la presentación (no incluidas: ver abajo). |
| `paquetes.txt` | Versión de R y de los paquetes con que se corrió el análisis. |

## Cómo replicarlo

1. Descarga la encuesta y ponla en `datos/EODH/` siguiendo `datos/README.md`.
2. Instala R (4.6 o más reciente) y los paquetes de `paquetes.txt`:

   ```r
   install.packages(c("sf", "dplyr", "tidyr", "igraph", "ggplot2", "gridExtra", "knitr",
                      "lme4", "lmtest", "sandwich", "sbm", "scales", "spatialreg", "spdep"))
   ```

3. Desde la carpeta del repositorio, corre el análisis:

   ```r
   knitr::knit("proyecto_final_utam.Rmd")
   ```

   o ábrelo en RStudio y usa *Knit*. Las figuras quedan en `figure/` y
   `figuras_latex/`, y las tablas de la red en `matriz_od_utam.csv` y
   `nodos_utam_medidas.csv`. Las simulaciones usan `set.seed(2026)`, así que los
   resultados se repiten.

4. Para compilar los documentos:
   - Artículo: en `latex/articulo/`, `latexmk -pdf main.tex` (usa biber para las referencias).
   - Presentación: en `latex/presentacion/`, `latexmk -lualatex presentacion.tex`. Necesita
     las fuentes en `latex/fuentes/`.

## Fuentes de la presentación

La presentación usa Anton, Fraunces (itálica), Space Mono e Inter, de Google Fonts, con
licencia SIL Open Font License 1.1. No se incluyen en el repositorio. Descárgalas de
<https://fonts.google.com> o de <https://github.com/google/fonts> y guarda en
`latex/fuentes/` estos archivos, con estos nombres:

`Anton-Regular.ttf`, `Fraunces-Italic.ttf`, `SpaceMono-Regular.ttf`, `SpaceMono-Bold.ttf`,
`Inter.ttf`, `Inter-Italic.ttf`.

## Datos

Secretaría Distrital de Movilidad (2023). *Encuesta de Movilidad de Hogares 2023*.
Alcaldía Mayor de Bogotá. Bases de datos publicadas en SIMUR.

## Uso de inteligencia artificial

En este trabajo se usó Claude (Anthropic), una herramienta de inteligencia artificial
generativa, para generar y depurar código y como apoyo en la redacción. El autor revisó
los resultados y asume la responsabilidad por el contenido.
