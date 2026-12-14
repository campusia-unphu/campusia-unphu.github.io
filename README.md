# CampusIA UNPHU

Catálogo de aplicaciones docentes con IA: **https://campusia-unphu.github.io/**

Cada aplicación vive en su propio repositorio de esta organización (por ejemplo, [`mat330`](https://github.com/campusia-unphu/mat330)) y se publica en `https://campusia-unphu.github.io/<repositorio>/`.

## Añadir una aplicación al catálogo

En `index.html`, añade un objeto a la lista `APPS` con:

- `id`, `codigo`, `nombre` y `color`;
- `asig`, `plan` y `desc` en español, inglés y portugués (`{es, en, pt}`);
- `url` y `repo`;
- `doi` (déjalo vacío hasta acuñarlo en Zenodo), `version` y `anio`;
- `autores`, cada uno con `n`, `cita`, `af` y `orcid`;
- `titulo` para la cita.

La página es un único HTML sin dependencias, salvo las fuentes de Google Fonts, que son opcionales: sin red se usan las del sistema.
