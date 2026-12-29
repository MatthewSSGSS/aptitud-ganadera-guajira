# Aptitud del suelo para ganadería en La Guajira

¿Qué parte del departamento sirve para producir carne bovina en pastoreo, y dónde queda? Análisis geoespacial hecho para la Universidad del Norte con datos oficiales.

![Mapa de aptitud](figuras/mapa_aptitud.png)

## Resultados

| Categoría | Hectáreas | % del área |
|---|---:|---:|
| Aptitud alta | 86.304 | 4,2 % |
| Aptitud media | 66.214 | 3,2 % |
| Aptitud baja | 42.746 | 2,1 % |
| Exclusión legal | 214.932 | 10,4 % |
| No apta | 1.651.739 | 80,1 % |

- Uribia y Manaure, casi la mitad del departamento, no tienen tierra apta.
- En proporción ganan municipios pequeños del sur: La Jagua del Pilar (53 %) y Villanueva (45 %).
- En Dibulla, el 60 % del territorio está excluido por ley.

![Aptitud por municipio](figuras/aptitud_por_municipio.png)

## Contenido

- [`analisis.ipynb`](analisis.ipynb): el análisis paso a paso, con límites y conclusiones.
- `aptitud_guajira.geojson`: las zonas, unidas por municipio y aptitud.

El mapa interactivo está en [tablero-aptitud-guajira](https://github.com/MatthewSSGSS/tablero-aptitud-guajira), junto con los datos originales y el código que los prepara.

```bash
pip install -r requirements.txt
jupyter notebook analisis.ipynb
```

**Fuente:** zonificación de aptitud para carne bovina en pastoreo, [Datos Abiertos Colombia](https://www.datos.gov.co).

---

*In English: geospatial analysis of land suitability for cattle grazing in La Guajira, Colombia. 80% of the area is not suitable.*
