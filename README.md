# Predios ganaderos — El Tambo, Cauca

Mapa interactivo con **1.150 predios ganaderos georreferenciados** del municipio de
El Tambo (Cauca, Colombia), distribuidos en **120 veredas**.

**Mapa:** https://kaxtillo.github.io/predios-el-tambo-cauca/

## Datos

| Archivo | Contenido |
|---|---|
| `data/el_tambo_predios.geojson` | 1.150 puntos, CRS84 (WGS84) |
| `data/el_tambo_predios.csv` | mismos registros en CSV (UTF-8 con BOM) |
| `data/predios_piagua.geojson` | subconjunto: 4 predios de la vereda Piagua |

Campos: `predio`, `municipio`, `vereda`, `ganadero`, `total_animales_aftosa`,
`latitud`, `longitud`.

## Funciones del mapa

- Color por vereda y tamaño del marcador según tamaño del hato
- Buscador por predio, vereda o ganadero
- Filtros por vereda y por hato mínimo
- Capas base conmutables: satélite, calles y relieve
- Enlace de ruta (Google Maps) y a OpenStreetMap en cada predio

## Fuente y advertencias

Datos del tablero **Observatorio Epidemiológico Cauca** (Ciclo II 2025), obtenidos de
la información geográfica que publica su visor. **No son datos oficiales del ICA ni de
Fedegán/SAGARI**: para trámites o actos administrativos deben contrastarse con SIGMA
(registro ICA / RSPP) o solicitarse a la fuente primaria.

Del total de 1.156 registros originales se excluyeron **6** por tener coordenadas
inválidas (valores de relleno que ubicaban predios en la India y en Italia).

## Licencia

Los datos derivan de fuentes públicas; el mapa base satelital es de Esri, Maxar y
Earthstar Geographics. Código HTML/Leaflet de este repositorio: uso libre citando la fuente.
