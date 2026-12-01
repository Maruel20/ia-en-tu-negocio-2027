# Inteligencia Artificial en tu Negocio 2027 — landing page

Mini-sitio de una sola página para una conferencia ficticia de TechCaribe en el Hotel Sinú, Montería, Colombia.
Proyecto de portafolio: la conferencia, los invitados y las cifras son de ejemplo.

## Qué incluye

- Hero con un campo de datos animado en canvas que se agrupa en tres racimos de luz y reacciona al cursor
- Cuenta regresiva en vivo hasta el 22 de abril de 2027, 6:00 p.m. (hora de Colombia)
- Agenda en línea de tiempo vertical, con conferencias, casos prácticos y pausas diferenciados por color
- Tarjetas de invitados con halo de color
- Formulario de inscripción con validación accesible y mensaje de éxito sin recargar
- Inscripción alternativa por WhatsApp con mensaje prellenado
- Mapa de Google embebido (en tono oscuro) y botón "Agregar a Google Calendar"
- Preguntas frecuentes en acordeón nativo (`<details>`)
- Botones para compartir en WhatsApp y Facebook, botón flotante de WhatsApp y botón para volver arriba

## Tecnología

Un solo `index.html` con HTML, CSS y JavaScript puro, sin frameworks. Solo usa Google Fonts
(Instrument Serif y Hanken Grotesk).

- Diseño mobile first, 100 % responsive
- Paleta definida en variables CSS: lavanda `#CEA0F2`, menta `#A0F2A5` y limón `#EDF2A0` sobre fondo noche
- La animación del canvas se pausa cuando el hero sale de pantalla (`content-visibility` + `contentvisibilityautostatechange`)
- Aparición de secciones con `animation-timeline: view()` y respaldo con IntersectionObserver
- Respeta `prefers-reduced-motion` (el campo de datos queda estático)
- HTML semántico, metadatos SEO y Open Graph, datos estructurados `Event` de schema.org
- Lighthouse: 100 en Accesibilidad, Buenas prácticas y SEO

## Personalizar

- **Colores:** variables `--lavender`, `--mint` y `--lemon` al inicio del `<style>`.
- **Datos del evento y WhatsApp:** objeto `EVENT` y constante `WA_NUMBER` al inicio del `<script>`.
  Con `WA_NUMBER` vacío, el botón abre WhatsApp y el visitante elige el contacto.
- **Formulario:** el envío es simulado; conéctalo a tu backend, Google Sheets o un servicio de formularios.

---

Sitio desarrollado por Maruel Pacheco.
