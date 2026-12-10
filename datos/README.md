# Datos

El análisis usa la **Encuesta de Movilidad de Hogares 2023 (EODH 2023)** de la Secretaría
Distrital de Movilidad de Bogotá, publicada en SIMUR. La encuesta no se incluye en este
repositorio: es de un tercero, pesa varios cientos de MB y tiene registros por persona y
hogar. Hay que descargarla de la fuente.

## Qué descargar

De la publicación de la EODH 2023 en SIMUR se necesitan estos archivos, con esta estructura
dentro de `datos/EODH/`:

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

Los nombres de carpetas y archivos son los de la publicación original. Si cambian, ajusta
las rutas del bloque `rutas` al inicio de `proyecto_final_utam.Rmd`.

Enlace de descarga: *(pendiente: agregar el enlace de SIMUR donde está publicada la
encuesta)*.
