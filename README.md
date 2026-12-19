# Brand Studio Avla · Central de Pedidos

Proyecto final del curso de desarrollo web. Pre-entrega 1: estructura en HTML semántico. Pre-entrega 2: estilización visual con CSS.

Sitio de pedidos del Brand Studio de Avla, el equipo de Marketing que diseña, escribe, graba y revisa los materiales de la marca.

## Estructura

```
brand-studio-avla/
├── index.html              Inicio
├── pages/
│   ├── servicios.html      Catálogo de servicios con plazos
│   ├── pedido.html         Reglas clave y formulario de pedido
│   ├── seguimiento.html    Etapas del pedido y búsqueda
│   └── preguntas.html      Preguntas frecuentes y reglas
├── img/                    Logo de Avla e ilustraciones propias
└── styles/
    └── styles.css          Hoja de estilos del sitio
```

## Qué incluye cada página

- `<header>` con logo y `<nav>` hacia las 5 páginas.
- `<main>` con un único `<h1>`, secciones con `<h2>` y artículos con `<h3>`.
- Una imagen dentro de `<figure>` con `alt` descriptivo y `<figcaption>`.
- `<footer>` con copyright y enlaces a redes sociales.

## Estilos (Pre-entrega 2)

- Hoja externa `styles/styles.css` vinculada en los 5 HTML, sin estilos en línea ni `!important`.
- Paleta: azul Avla `#0071CE` (primario), beige `#F4F3EC` (secundario, fondo) y verde `#00CE7E` (acento).
- Tipografías de Google Fonts: Fraunces para títulos (600 y 700) y DM Sans para el cuerpo (400), con fuentes genéricas de respaldo.
- Estilos aplicados solo con clases; los IDs quedan para JavaScript.
