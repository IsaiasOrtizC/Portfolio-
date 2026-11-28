# Portafolio de Isaías Ortiz

Mi portafolio personal. Soy estudiante de Ingeniería Civil Informática y técnico de nivel medio en telecomunicaciones. Aquí reúno mis proyectos, mis habilidades, mi formación y cómo contactarme.

**Sitio en vivo:** https://portfolio.isatrollxd-ab.workers.dev

## Qué contiene

- **Sobre mí:** quién soy y qué busco (una práctica profesional).
- **Proyectos:** ConviData y EasyFood, con sus tecnologías y el enlace a cada repositorio.
- **Habilidades:** backend, frontend y herramientas.
- **Formación y certificaciones:** Ingeniería Civil Informática, técnico en telecomunicaciones y Samsung Innovation Campus (IoT con Arduino y Raspberry Pi, y programación avanzada).
- **Contacto:** correo, WhatsApp, GitHub y LinkedIn.

## Proyectos destacados

| Proyecto | Descripción | Tecnologías |
|---|---|---|
| [ConviData](https://github.com/IsaiasOrtizC/sistema_convivenciacss) | Sistema web para registrar y dar seguimiento a casos de convivencia escolar. Proyecto en equipo para Ingeniería de Software II. | Python, Django, Django REST Framework, PostgreSQL, JWT, React, TypeScript, Vite |
| [EasyFood](https://github.com/IsaiasOrtizC/Easyfood) | (Proyecto escolar)Plataforma web para encontrar dónde comer, con filtros, favoritos y reseñas. Proyecto de Innovación y Emprendimiento. | HTML, CSS, JavaScript, Bootstrap, Python |

## Cómo está hecho

Es una sola página estática, sin frameworks ni proceso de compilación: HTML, CSS y un poco de JavaScript.

- **Diseño:** fondo negro con un acento dorado. Tipografías Sora y DM Sans, cargadas desde Google Fonts.
- **Animaciones:** entrada del titular, aparición de secciones al hacer scroll, brillo que sigue al mouse en las tarjetas y una barra de progreso de lectura. Se reducen o se quitan si el dispositivo tiene activado "reducir movimiento".
- **Accesibilidad:** HTML semántico, enlace para saltar al contenido, foco visible con el teclado y texto alternativo en la foto.
- **Responsivo:** se adapta a celular, tablet y escritorio.
- **Vista previa al compartir:** etiquetas Open Graph y la imagen `og-image.png`, para que el enlace se vea bien en LinkedIn y WhatsApp.

## Estructura

```
.
├── index.html     La página completa (estilos, scripts y foto incluidos)
├── og-image.png   Imagen que aparece al compartir el enlace
└── README.md
```

## Ver el sitio en tu computador

No necesita instalar nada. Descarga el repositorio y abre `index.html` en el navegador.

## Publicarlo con GitHub Pages

1. Sube `index.html` y `og-image.png` a la raíz del repositorio.
2. Ve a **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. Guarda. En uno o dos minutos el sitio queda publicado.

Si el repositorio se llama `IsaiasOrtizC.github.io`, el sitio queda en la dirección raíz. Con otro nombre, queda en `https://isaiasortizc.github.io/nombre-del-repositorio`. En ese caso, actualiza las dos direcciones de `og:url` y `og:image` en el `<head>` de `index.html`.

## Personalizar

Todo el contenido está en `index.html`. Cada sección tiene un `id` que se puede buscar con el editor: `sobre-mi`, `proyectos`, `habilidades`, `formacion`, `certificaciones` y `contacto`. Los colores están al comienzo del archivo, en las variables `--bg`, `--accent` y las demás.

## Contacto

- Correo: i.ortizcastro@icloud.com
- LinkedIn: https://www.linkedin.com/in/isaias-ortiz-a57888395
- GitHub: https://github.com/IsaiasOrtizC
