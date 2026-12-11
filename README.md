<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

<a href="https://virtuanista.github.io/knowledge-atlas/">
  <img src="docs/hero.webp" width="100%" alt="Knowledge Atlas: el grafo de OSINT con 3500 fuentes, 21 clusters y 100 subclusters">
</a>

<h1 align="center">Knowledge Atlas</h1>

<p align="center">Seis grafos fractales con 5.958 fuentes, en una sola web.</p>

<p align="center">
  <a href="https://virtuanista.github.io/knowledge-atlas/"><img src="https://img.shields.io/badge/demo-en%20vivo-2ea44f?style=flat-square" alt="Demo en vivo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-blue?style=flat-square" alt="Licencia MIT"></a>
  <img src="https://img.shields.io/badge/Python-scripts-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript-Canvas%202D-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript, Canvas 2D">
</p>

## Qué es

Seis grafos fractales con 5.958 fuentes, en una sola web. Se abre con **OSINT** y un selector cambia de grafo: clusters → subclusters → puntos, con previews al acercar.

**Demo:** https://virtuanista.github.io/knowledge-atlas/

| OSINT | Zoom: previews | IA y LLM |
|:--:|:--:|:--:|
| ![OSINT](docs/img/osint-overview.jpg) | ![Previews](docs/img/osint-previews-zoom.jpg) | ![IA](docs/img/ia.jpg) |

## Características

| Grafo | Fuentes | Origen |
|:--|--:|:--|
| OSINT (por defecto) | 3.500 | ~430 listas OSINT; ver [osint/](osint/README.md) |
| IA y LLM | 590 | listas awesome de LLM, ML, agentes y RAG |
| Algoritmos y estructuras de datos | 490 | listas awesome de algoritmos, CS e interview prep |
| Estándares web | 380 | listas awesome de web standards y plataforma web |
| Datasets abiertos | 500 | listas awesome de datasets y datos abiertos |
| Juegos y game dev | 498 | listas awesome de game dev, motores y juegos |

Controles:

- Selector arriba a la izquierda para cambiar de grafo (`?g=osint`, `?g=ia`, `?g=algoritmos`, …).
- Rueda / pinch: zoom anclado al cursor. Doble clic: acercar. `+` / `-` / `0`.
- Clic en un punto: fija su tarjeta y el botón «abrir fuente» es un enlace nativo.
- `Esc`: suelta la selección. `/`: buscar. `D` (o el botón DOF): activa o desactiva la profundidad de campo.

## Empezar

No hace falta instalar nada para usarlo: abre la [demo](https://virtuanista.github.io/knowledge-atlas/). La web es estática y vive en [`docs/`](docs/) (`index.html`, `app.js`, `style.css` y los datos en `docs/data/`).

Para regenerar los datos (requiere `gh` autenticado y Python; los scripts solo usan la biblioteca estándar):

```bash
bash scripts/discover.sh && python scripts/extract.py
python scripts/select_crawl.py
python scripts/build_topics.py && python scripts/make_credits.py
```

El grafo de OSINT tiene su propia tubería, descrita en [osint/README.md](osint/README.md).

## Cómo funciona

1. `scripts/discover.sh`: busca listas awesome por tema con `gh search repos`.
2. `scripts/extract.py`: baja los READMEs, extrae enlaces, dedupe y ranking por nº de listas que los citan. Excluye listas fuera de tema por nombre (seguridad, CSS, etc.).
3. `scripts/select_crawl.py`: toma el top por tema y lee `<title>` y meta description de cada URL.
4. `scripts/build_topics.py`: TF-IDF + k-means determinista. Los grupos de más de 110 nodos se reclusterizan con su propio TF-IDF (división fractal, hasta 3 niveles). Escribe `docs/data/<tema>.json`.
5. `scripts/make_credits.py`: genera CREDITS.md solo con las listas que aportaron fuentes.

### Limitaciones

- Las fuentes vienen de listas comunitarias: pueden tener enlaces obsoletos o fuera de tema. Se filtra por palabras clave (seguridad ofensiva, CSS/UI), pero el filtro no es perfecto.
- Los nombres de clusters salen de las palabras más frecuentes de cada grupo (TF-IDF). Son orientativos, no etiquetas curadas: algunos son ruidosos (p. ej. «Julia · Python» en IA).
- Solo hay fuentes de listas awesome de GitHub. No hay búsqueda web ni datasets CSV/JSON directos.
- Los enlaces muertos se marcan, no se eliminan.
- Los metadatos (título, descripción) se leen una vez, en el momento de la construcción.

## Licencia

Código bajo [MIT](LICENSE) © 2026 Pepe Alvar; contenido de terceros bajo las licencias de sus autores. Créditos en [CREDITS.md](CREDITS.md) y [osint/CREDITS.md](osint/CREDITS.md).

---

<p align="center">Hecho por <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/">Portafolio</a> · <a href="https://virtuanista.github.io/p/atlas/">Ficha del proyecto</a></p>
