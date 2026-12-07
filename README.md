# 🛸 Universo BT21

Sitio de exploración del universo animado **BT21** (creado por **LINE FRIENDS** y **BTS**): catálogo de capítulos, fichas de personajes y el lore del Planeta BT.

Construido con **Astro** y **Tailwind CSS v4.3**, con una estética oscura y futurista estilo sci-fi.

## 📖 Descripción

**Universo BT21** reúne, en una sola experiencia:

- 🌌 La **portada** con el hero oficial, texto descriptivo y llamadas a la acción.
- 🎬 El **catálogo de capítulos** (`/episodios`) con tarjetas animadas que incluyen sinopsis, número, duración y personajes.
- 📺 El **detalle de cada capítulo** (`/episodios/[slug]`) con miniatura, sinopsis, enlace a YouTube y personajes relacionados.
- 👤 El **directorio de personajes** (`/personajes`) y sus **fichas** (`/personajes/[slug]`) con especie, creador, biografía y capítulos donde aparecen.
- 🗺️ La **página de lore** (`/lore`) con la historia y los orígenes del universo.

Los contenidos se consumen dinámicamente desde el archivo local `src/data/bt21.json`.

## 🧰 Stack tecnológico

- [Astro](https://astro.build) — framework de componentes y renderizado.
- [Tailwind CSS v4.3](https://tailwindcss.com) — vía el plugin `@tailwindcss/vite`.
- Tokens de diseño personalizados en `@theme` dentro de `src/styles/global.css`.

## 📁 Estructura del proyecto

```text
/
├── public/
│   └── images/
│       └── hero-bt21.jpg
├── src/
│   ├── assets/            # Recursos estáticos propios
│   ├── components/        # Componentes reutilizables (EpisodeCard, CharacterCard)
│   ├── data/
│   │   └── bt21.json      # Fuentes de datos (personajes y episodios)
│   ├── layouts/
│   │   └── BaseLayout.astro  # Layout base con nav + footer
│   ├── pages/
│   │   ├── index.astro           # Inicio / hero
│   │   ├── lore.astro            # Lore del universo
│   │   ├── episodios/
│   │   │   ├── index.astro      # Catálogo de capítulos
│   │   │   └── [slug].astro     # Detalle de capítulo
│   │   └── personajes/
│   │       ├── index.astro      # Directorio de personajes
│   │       └── [slug].astro     # Ficha de personaje
│   └── styles/
│       └── global.css            # Tailwind v4 + tokens + animaciones
└── package.json
```

## 🚀 Comandos

| Comando              | Acción                                             |
| :------------------- | :------------------------------------------------ |
| `npm install`        | Instala las dependencias                          |
| `npm run dev`        | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build`      | Genera el sitio de producción en `./dist/`        |
| `npm run preview`    | Previsualiza el build localmente                  |

## 📄 Páginas disponibles

| Ruta                    | Descripción                                    |
| :---------------------- | :--------------------------------------------- |
| `/`                     | Portada con hero, badge, título y CTAs.      |
| `/episodios`            | Catálogo con filtro por personaje y estado vacío. |
| `/episodios/[slug]`     | Ficha de capítulo: sinopsis, miniatura, YouTube y personajes. |
| `/personajes`           | Directorio de personajes.                     |
| `/personajes/[slug]`   | Ficha con especie, creador, biografía y capítulos. |
| `/lore`                 | Historia y mitología del universo.            |

## 🎬 Datos

El contenido se gestiona en `src/data/bt21.json`:

- `official` — información general de BT21.
- `characters` — personajes con `slug`, `nombre`, `rol`, `descripcion`, `imagen`, `enlaces`, `especie`, `creadoPor`.
- `episodes` — capítulos con `slug`, `titulo`, `numero`, `sinopsis`, `personajes`, `duracion`, `fecha`, `urlYouTube`, `miniatura`.

## ♿ Accesibilidad y diseño

- Preferencia de `prefers-reduced-motion` respetada.
- Contraste alto sobre fondos oscuros.
- Sin desbordamiento horizontal en móvil (360px) y escritorio.
- Navegación responsive con menú móvil.

## 🛠️ Desarrollo

```sh
npm install
npm run dev
```

Luego abre <http://localhost:4321>.
