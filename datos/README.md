# Datos

El análisis usa la **Encuesta de Movilidad de Hogares 2023 (EODH 2023)** de la Secretaría
Distrital de Movilidad de Bogotá, publicada en SIMUR. La encuesta no se incluye en este
repositorio: es de un tercero, pesa varios cientos de MB y tiene registros por persona y
hogar. Hay que descargarla de la fuente.

## Cómo descargarla

1. Entra a <https://www.simur.gov.co/encuestas-de-movilidad>.
2. Abre **Encuestas de movilidad 2023** (haz clic en el **+**).
3. En **Encuesta de Hogares**, haz clic en **Descargar**. Baja un archivo comprimido
   llamado `2.PublicacionSIMUR-20240521T211042Z-001.zip`
   ([enlace directo](https://www.simur.gov.co/sites/www.simur.gov.co/files/2024-05-21/basico/2.PublicacionSIMUR-20240521T211042Z-001.zip)).
4. Descomprímelo. Adentro hay una carpeta `2.PublicacionSIMUR` con dos carpetas: `EODH`
   (la encuesta de hogares) y `EODI` (la de interceptación, que no se usa).
5. Copia la carpeta `EODH` completa dentro de `datos/`, de modo que quede `datos/EODH/`.
6. Las zonas vienen comprimidas. En `datos/EODH/03_Zonificacion/` descomprime
   `a. Shapefile UTAM.zip` y `b. Shapefile ZAT.zip` ahí mismo: se crean las carpetas
   `UTAM2023/` y `ZAT2023/`.

## Qué archivos usa el análisis

```
datos/EODH/
├── 05_Base datos procesada/
│   └── CSV/
│       └── d. Modulo viajes.csv
└── 03_Zonificacion/
    ├── ZAT2023/
    │   └── ZAT2023.shp (y sus archivos .dbf, .shx, .prj, etc.)
    └── UTAM2023/
        └── UTAM2023.shp (y sus archivos .dbf, .shx, .prj, etc.)
```

Si SIMUR cambia los nombres de carpetas o archivos, ajusta las rutas del bloque `rutas`
al inicio de `proyecto_final_utam.Rmd`.
