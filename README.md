# La Cartelera de Vic

Catálogo de mis plataformas de streaming en un solo sitio. Al tocar una película o serie salta a la app oficial (Netflix, Prime Video, HBO Max, Movistar Plus+, Apple TV) para verla allí, y el avance se queda guardado en cada plataforma.

## Instalar
Abre el enlace en **Safari** (iPhone) → Compartir → **Añadir a pantalla de inicio**.

La primera vez pide una **clave de TMDB** (gratis): cuenta en themoviedb.org → Ajustes → API → pedir clave para uso personal → copiar la «Clave de la API».

## Qué hace
- **Inicio**: capítulos nuevos de tus series, capítulos estrenados esta semana, películas y series recientes, lo más popular y lo más visto en cada plataforma.
- **Explorar**: todo el catálogo de tus plataformas, con filtros de plataforma, género, años, nota mínima y orden.
- **Buscar**: primero lo que está en tus plataformas y después lo demás.
- **Ficha**: dónde está, botón para abrirlo en la app oficial, tráiler, reparto, próximo capítulo y títulos parecidos.
- **Mi lista**: pendientes, viendo (series) y vistas. Lo visto deja de salir en Inicio y Explorar.
- **Noticias** de cine y series (Espinof, SensaCine, Fotogramas, El País, Vertele), con filtro «De mis plataformas» y opción de añadir otras webs.
- Copia de seguridad en un archivo .json (Ajustes).

## Cómo salta a cada app
- Si se conoce el identificador del título (Netflix, Apple TV y a veces HBO Max), abre la ficha exacta.
- Si no, abre el buscador de la app y copia el título para pegarlo. En Movistar Plus+ abre la app y hay que pegar el título.
- Si un enlace abre la web en vez de la app: mantén pulsado el botón → «Abrir en …». El iPhone lo recuerda.

## Archivos
- `index.html`: toda la app. `manifest.json`, `icon-*.png`: icono en la pantalla de inicio. `sw.js`: funciona sin conexión.
- La clave, las listas y los ajustes se guardan solo en el móvil.

Catálogo y disponibilidad: [TMDB](https://www.themoviedb.org) (datos de JustWatch). Este producto usa la API de TMDB pero TMDB no lo respalda ni lo certifica. Enlaces directos: Wikidata.
