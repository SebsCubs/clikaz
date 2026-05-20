# Clikaz

Sitio web profesional en Hugo para un servicio B2B de **captación y firma de inmuebles** dirigido a inmobiliarias de la **Sabana de Occidente** (Mosquera, Funza y Madrid). Firmamos contratos de exclusividad con propietarios y entregamos el inventario firmado a una sola inmobiliaria aliada por zona — que se encarga de la comercialización y la venta.

> El sitio está orientado a **inmobiliarias**, no al consumidor final. Ningún CTA empuja hacia "compre este inmueble"; todos llevan hacia "conviértase en inmobiliaria aliada".

## Estructura

```
.
├── hugo.toml                  # Configuración del sitio (marca, menú, contacto, taxonomías)
├── content/
│   ├── _index.md              # Inicio (renderizado por layouts/index.html)
│   ├── nosotros.md
│   ├── servicios.md
│   ├── contacto.md
│   └── inmuebles/             # Portafolio (un .md por inmueble)
├── layouts/
│   ├── _default/              # baseof, single, list, contact
│   ├── partials/              # header, footer, property-card
│   ├── inmuebles/             # Plantillas de inmueble (ficha y listado)
│   └── index.html             # Página de inicio personalizada
├── static/
│   ├── css/style.css          # Sistema de diseño propio (sin framework)
│   └── favicon.svg
└── README.md
```

Sin tema externo — el diseño es propio, usted controla cada línea.

## Correr en local

Necesita [Hugo extended](https://gohugo.io/installation/) v0.120 o superior.

```bash
hugo server
```

Abra <http://localhost:1313>.

Para un build de producción:

```bash
hugo --minify
```

El sitio estático se genera en `public/`, listo para desplegar en cualquier hosting estático (Netlify, Cloudflare Pages, GitHub Pages, S3 + CloudFront, etc.).

## Agregar un inmueble

Cree un archivo nuevo en `content/inmuebles/`, por ejemplo `content/inmuebles/casa-cacique-funza.md`:

```markdown
---
title: "Casa Cacique"
date: 2026-05-20
subtitulo: "Casa de cuatro habitaciones con estudio independiente"
precio: "$725.000.000"
estado: "Firmado"               # Firmado | Firmado — Exclusivo | En proceso
tipo: "Casa en conjunto"
municipio: "Funza"              # Mosquera | Funza | Madrid | ...
habitaciones: 4
banos: 3
area: "245"
lote: "180 m²"
estrato: 4
ano_construccion: 2017
parqueaderos: "2 cubiertos"
administracion: "$340.000 / mes"
firmado_el: "20 de mayo de 2026"
gradient_from: "#2d3a4a"        # Gradiente de la tarjeta (izquierda)
gradient_to:   "#4a6178"        # Gradiente de la tarjeta (derecha)
destacados:
  - "Punto destacado mostrado en la barra lateral"
  - "Otro punto destacado"
resumen: "Texto corto mostrado en la tarjeta del portafolio."
---

Descripción larga en Markdown. Notas de captación, estrategia sugerida
de listado, todo lo que ayude a la inmobiliaria aliada a evaluar el
inmueble.
```

Listo — la tarjeta del inmueble aparece automáticamente en la página de inicio, en el listado del portafolio y en la ficha individual.

## Cómo añadir imágenes y videos a un inmueble

Cada inmueble puede ser un **page bundle** (carpeta propia con sus archivos al lado). Es la práctica recomendada en Hugo para colecciones con medios.

### Estructura

```
content/inmuebles/casa-cacique-funza/
├── index.md         ← el front matter y el texto largo
├── cover.jpg        ← portada (tarjeta del portafolio + hero de la ficha)
├── gallery-01.jpg   ← galería (cuantos quiera, prefijo "gallery-")
├── gallery-02.jpg
├── gallery-03.jpg
└── tour.mp4         ← (opcional) video local
```

Reglas de nombres que las plantillas reconocen automáticamente:

| Archivo                      | Dónde aparece                                                |
| ---------------------------- | ------------------------------------------------------------ |
| `cover.*` (jpg/png/webp)     | Portada de la tarjeta del inmueble y hero de la ficha        |
| `gallery-*.*`                | Sección **Galería** al pie de la ficha (orden alfabético)    |
| `tour.*` (mp4/webm)          | Sección **Recorrido en video** (video local con `<video>`)   |

> Hugo (extended) redimensiona automáticamente las imágenes a tamaños óptimos y las convierte a WebP en tiempo de build — usted solo sube el original.

### Video desde YouTube o Vimeo

Si prefiere no subir un MP4 pesado, ponga el ID del video en el front matter del `index.md`:

```yaml
video_youtube: "dQw4w9WgXcQ"   # el ID que aparece después de v= en la URL
# o
video_vimeo:   "76979871"
```

La plantilla muestra el iframe responsivo (16:9, calidad sin trackers de YouTube).

### Alternativa: imagen externa o desde `static/`

Si no quiere usar page bundles (por ejemplo, el inmueble es un archivo plano `.md`), también puede apuntar a una imagen colocada en `static/images/`:

```yaml
cover_image: "/images/casa-cacique-portada.jpg"
```

…y subir el archivo a `static/images/casa-cacique-portada.jpg`. Es más simple pero pierde el redimensionamiento automático.

### Imágenes dentro del texto largo

Dentro del cuerpo Markdown puede insertar imágenes con la sintaxis estándar:

```markdown
![Fachada principal de la casa](gallery-01.jpg)
```

Si la imagen está en el mismo page bundle, basta con el nombre del archivo. Si está en `static/`, use la ruta absoluta (`/images/...`).

### Convertir un inmueble existente a page bundle

Si tiene un archivo plano `content/inmuebles/casa-cacique.md` y quiere agregarle imágenes:

1. Cree la carpeta `content/inmuebles/casa-cacique/`
2. Mueva el archivo dentro y renómbrelo a `index.md`
3. Suba `cover.jpg`, `gallery-*.jpg`, etc. en esa carpeta

La URL del inmueble (`/inmuebles/casa-cacique/`) **no cambia** — Hugo trata ambas estructuras igual desde el punto de vista del visitante.

### Activos compartidos del sitio

Para imágenes que NO pertenecen a un inmueble específico (logo, fondos institucionales, hero genérico, favicons), use la carpeta `static/`:

```
static/
├── images/
│   └── logo.png
└── videos/
    └── intro-empresa.mp4
```

Todo lo de `static/` se sirve tal cual desde la raíz: `static/images/logo.png` → `https://su-sitio.com/images/logo.png`.

## Personalizar la marca

Abra `hugo.toml` y edite:

- `title` — título completo (usado en `<title>` y SEO)
- `[params].brand` — nombre corto visible en encabezado y pie de página
- `[params].description` — meta description y hero del inicio
- `[params].tagline`, `cta`, `email`, `phone`, `whatsapp`, `address`, `region`
- `[params.social]` — redes sociales

Los tokens visuales (colores, tipografías, espaciados) viven al inicio de `static/css/style.css` dentro de `:root`. Cambie el color de acento, el color de tinta y las fuentes serif/sans para re-skinear el sitio completo en minutos.

## Desplegar

Elija cualquier hosting estático. Genere el sitio (`hugo --minify`) y suba la carpeta `public/`.

Recomendado: **Cloudflare Pages** o **Netlify**, ambos detectan Hugo automáticamente y ejecutan el build en cada push.

## Notas sobre el posicionamiento

Cada página refuerza tres ideas sobre el modelo de negocio:

1. **Captamos y firmamos** inmuebles — no vendemos al consumidor final.
2. Cada inmueble firmado se entrega **en exclusividad** a una sola inmobiliaria aliada por zona.
3. La entrega es un **paquete documental completo**, no un lead tibio.

Si ajusta el contenido, mantenga ese encuadre B2B consistente — es lo que diferencia el servicio frente a una inmobiliaria competidora a ojos de las aliadas.
