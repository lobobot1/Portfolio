# Design.md — Kevin Colmenares Portfolio

Documento vivo de dirección de producto/diseño para este portafolio. Se actualiza
según avanzan las decisiones — no es una spec congelada.

## Objetivo

Portafolio personal de una sola página, 100% estático (Astro, sin backend),
para mostrar quién es Kevin como ingeniero: experiencia, skills, certificaciones
y contacto. No es una app — es información sobre una persona.

## Arquitectura de contenido

Scroll único de arriba hacia abajo, en este orden:

1. **Hero** — nombre, título profesional, ubicación (Caracas / remoto), contacto
   directo (email, teléfono, LinkedIn, GitHub).
2. **About** — resumen profesional (5 años de experiencia, backend-focused
   full-stack, integraciones de IA/ERP).
3. **Experience** — timeline de trabajos reales, cada uno con bullets de logros
   concretos y el stack tecnológico usado.
4. **Selected Work** — 5 tarjetas, una por trabajo, con el logro más destacado
   de cada uno (extraído de Experience), para escaneo rápido sin leer todo el
   timeline.
5. **Skills** — agrupadas por categoría (Languages, Backend, Frontend,
   Databases, Cloud & DevOps, AI & Automation, API Integrations, Methodologies).
6. **Education** — UCAB, Ingeniería en Sistemas (en curso).
7. **Certifications** — 12 certificaciones/cursos.
8. **Languages** — Español (nativo), Inglés (B2).
9. **Command palette** (Ctrl+K, `ninja-keys`) — acceso rápido a acciones como
   imprimir/exportar el CV. Se mantiene como "easter egg" para perfiles
   técnicos que lo reconocen.

La fuente de verdad del contenido es `cv.json`, con forma inspirada en
JSON Resume pero adaptada (ver comentario en el propio archivo si aplica).

## Decisiones confirmadas

- **Astro estático, sin backend.** El sitio es solo información — no hay
  formularios que envíen datos, ni endpoints propios.
- **Dark mode como default.** El sitio arranca en oscuro; no se apoya en
  `prefers-color-scheme` como único criterio.
- **Se mantiene el command palette** (`ninja-keys`, Ctrl+K) y el scroll único
  de una sola página — no se migra a multi-página ni a nav lateral fija.
- **Anime.js para animaciones de entrada.** Ver estrategia abajo.
- **"Selected Work" en vez de "Projects."** El CV real no tiene una sección de
  proyectos independiente; en vez de inventar proyectos ficticios (como tenía
  la plantilla original) o eliminar la sección, se usa para destacar el logro
  más fuerte de cada trabajo como tarjeta.

## Estrategia de animación (anime.js)

Objetivo: sensación de producto cuidado sin ser ruidoso ni depender de la
paleta final (para que sobreviva al rediseño visual pendiente).

- **Reveal por sección**: cada `Sections.astro` (el wrapper que envuelve cada
  bloque de contenido) observa su propia entrada al viewport con
  `IntersectionObserver` y dispara un fade + slide-up sutil una sola vez.
  Punto de integración único — cualquier sección nueva lo hereda gratis.
- **Hero intro**: al cargar la página, stagger de entrada (nombre → título →
  ubicación → iconos de contacto), no scroll-triggered.
- **Stagger interno**: dentro de Skills (tags por categoría) y Selected Work /
  Certifications (tarjetas), stagger corto al entrar en viewport.
- **Accesibilidad**: si `prefers-reduced-motion: reduce` está activo, las
  animaciones se desactivan o se reducen a un fade instantáneo — nunca se
  fuerza movimiento.

## Pendiente / a discutir (identidad visual final)

El usuario quiere que el sitio "se parezca más a él" en vez del diseño
minimalista genérico actual (heredado de BartoszJarocki/cv). Esto se dejó
explícitamente abierto para retomar en otra conversación. Lo implementado
ahora es un **tema oscuro neutro de trabajo** (placeholder), no la identidad
final. Preguntas para esa conversación futura:

- ¿Paleta de color? (¿algo relacionado a su marca personal, o inspirado en
  syntax-highlighting/terminal ya que el sitio usa Hack Nerd Font?)
- ¿Tipografía con más personalidad, o se mantiene monospace en todo el sitio?
- ¿Hay algún motivo visual recurrente que lo represente (ícono, patrón,
  ilustración) que quiera usar como firma?
- ¿Qué tan "producto pulido" (cards, sombras, gradientes) vs. "crudo/técnico"
  (texto plano, bordes duros, estética terminal) quiere que se sienta el sitio?
