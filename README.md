# 2.º Festival Patagónico de Gimnasia

Landing page en español para presentar el **2.º Festival Patagónico de Gimnasia**, comunicar la propuesta a instituciones y familias, y convocar marcas que quieran acompañar el evento.

El proyecto está desarrollado como una página estática autocontenida en [`index.html`](./index.html), con HTML, CSS y JavaScript en un único archivo.

## Datos principales

- **Evento:** 2.º Festival Patagónico de Gimnasia.
- **Fecha:** 17 de octubre de 2026.
- **Lugar:** Polideportivo Municipal de Cipolletti.
- **Ciudad:** Cipolletti, Patagonia Argentina.
- **Organiza:** Club CIF.
- **Propuesta:** encuentro de gimnasia de nivel escuela para gimnastas, clubes, escuelas y familias.
- **Modalidad:** circuitos, shows, música, juegos y entretenimientos organizados por bloques de edades y niveles.
- **Enfoque:** no competitivo; orientado al aprendizaje, el disfrute, el bienestar, los hábitos saludables y la comunidad.
- **Contacto para marcas:** `info@clubcif.com`.

## Contenido del sitio

### Hero

Presenta el logo del festival, la fecha, la ubicación y los conceptos principales:

- Gimnasia para todos/as.
- Actividad para toda la familia.
- Sede en Cipolletti.
- Movimiento, juego y reencuentro sin competencia.

Incluye accesos directos a la explicación del festival y a la propuesta para marcas.

### El festival

Explica qué es el Festival Patagónico de Gimnasia, quién lo organiza, qué instituciones participan y dónde se realizará la segunda edición.

### La experiencia

Describe el funcionamiento de la jornada:

- Circuitos para distintas edades y niveles.
- Shows, música, juegos y propuestas familiares.
- Transmisión de los circuitos en pantalla.
- Rotación constante de público, gimnastas y espectáculos.

### Galería

Sección agregada para presentar fotografías del evento. La composición tiene cinco espacios:

- Una fotografía vertical destacada.
- Cuatro fotografías horizontales complementarias.

### Movimiento desde el disfrute

Comunica los valores centrales del festival: movimiento, disfrute, bienestar, hábitos saludables y participación integral de las familias.

### Resultados de la primera edición

Presenta las cifras de 2025 mediante contadores animados:

- 350 gimnastas.
- 7 clubes y escuelas participantes.
- 750 espectadores presenciales.
- Más de 1.000 personas durante la jornada.
- 1.500 visualizaciones en vivo.
- 2025 como año en que la región se reunió por primera vez en el festival.

### Participantes

Detalla los públicos que pueden formar parte:

- Clubes privados.
- Escuelas municipales.
- Instituciones de gimnasia de la región.
- Gimnastas de distintas edades y niveles.
- Familias, docentes, entrenadores y referentes deportivos.

### Visibilidad para marcas

Organiza los beneficios en tres momentos:

1. **Antes del evento:** flyers, piezas digitales, materiales institucionales, redes, página oficial y prensa.
2. **Durante el evento:** marquesinas, señalética, pantalla LED, menciones del animador y premiación.
3. **Después del evento:** video resumen, publicaciones, reporte de resultados, métricas y agradecimientos.

### Aporte por marca

- **Aporte sugerido:** $800.000.
- **Pago único con descuento:** $700.000.
- **Dos cuotas:** $400.000 cada una.
- **Opción A:** agosto y septiembre, antes del día 15.
- **Opción B:** septiembre y primeros días de octubre.
- **Opción C:** canje por un valor equivalente, sujeto a consulta.

### Cierre

Refuerza el rol organizador del Club CIF e incluye un llamado a sumar la marca con contacto directo por correo electrónico.

## Cambios realizados

### Espacios reservados para imágenes

Se creó un sistema reutilizable de placeholders mediante la clase `.image-placeholder`. Los marcos permiten visualizar la futura disposición de fotografías antes de incorporarlas al proyecto.

Características:

- Borde celeste grueso.
- Fondo celeste translúcido con trama diagonal.
- Líneas cruzadas para identificar visualmente el espacio.
- Etiqueta descriptiva centrada.
- Esquinas redondeadas.
- Sombra azul.
- Proporciones adaptables a escritorio, tablet y móvil.
- Textos alternativos mediante `role="img"` y `aria-label`.

Los placeholders se incorporaron en:

- Hero, con formato panorámico.
- Presentación de “El festival”.
- Galería.
- “Movimiento desde el disfrute”.
- Resultados de la primera edición.
- Participantes: clubes, gimnastas y familias.
- Visibilidad y presencia de marcas.
- Sección institucional del Club CIF.

### Nueva galería

Se agregó la sección `#galeria` con una grilla editorial asimétrica. En escritorio utiliza tres columnas y dos filas; en tablet pasa a dos columnas y en móvil se presenta como una columna.

### Fondos irregulares en títulos

Se incorporó el sistema `.shape-title` y `.shape-line`, inspirado en carteles recortados o cuadrados deformados con vértices estirados.

El recurso utiliza:

- Formas generadas con `clip-path`.
- Inclinaciones leves.
- Sombras desplazadas.
- Variaciones azules, rosas, amarillas y celestes.
- Ajuste específico de tamaño para pantallas pequeñas.

Se aplicó selectivamente en:

- “¿Qué es el FPG?”.
- “Galería”.
- “¿Quiénes pueden participar?”.
- “¿Dónde aparece tu marca?”.
- “¿Sumás tu marca?”.

### Corrección de contraste

Las tarjetas de opciones de pago estaban heredando texto blanco desde la sección azul, lo que generaba texto blanco sobre fondo blanco.

Se corrigió agregando explícitamente:

```css
.pay {
  color: var(--ink);
}
```

Los textos ahora se muestran en color oscuro, mientras que los importes conservan sus colores destacados.

## Sistema visual

### Paleta

| Variable | Color | Uso principal |
|---|---:|---|
| `--teal` | `#5bbccb` | Celeste, placeholders y secciones |
| `--blue` | `#3f7fd1` | Fondos azules |
| `--blue-deep` | `#1f6fbf` | Bloques de títulos y acentos |
| `--magenta` | `#c93591` | Botones y destacados |
| `--pink` | `#e79ad6` | Detalles rosas |
| `--pink-soft` | `#f0b9e4` | Fondos suaves |
| `--yellow` | `#f4d155` | Destacados y llamados a la acción |
| `--coral` | `#e0564a` | Secciones y acentos |
| `--green` | `#2f6b46` | Identidad institucional de CIF |
| `--ink` | `#1a1420` | Texto, bordes y sombras |
| `--paper` | `#fffdf7` | Fondo general |

### Tipografías

- **Thunderhouse Pro:** títulos grandes.
- **Fredoka:** subtítulos, botones y elementos de interfaz.
- **Nunito:** cuerpo de texto.

Las fuentes se cargan desde Adobe Fonts y Google Fonts, por lo que se necesita conexión a internet para visualizarlas exactamente como fueron diseñadas.

## Comportamiento e interacción

- Barra superior fija con efecto translúcido.
- Desplazamiento suave entre anclas.
- Confetti animado en el fondo.
- Marquesina horizontal animada.
- Aparición progresiva de secciones al hacer scroll.
- Contadores animados para las métricas de 2025.
- Estados hover y active en botones y tarjetas.
- Respeto de `prefers-reduced-motion` para reducir animaciones cuando el sistema del usuario así lo solicita.

## Diseño responsive

Los principales puntos de quiebre son:

- **Hasta 860 px:** las grillas de dos columnas pasan a una; se reorganizan estadísticas, tarjetas, galería y bloque institucional.
- **Hasta 480 px:** estadísticas y galería pasan a una columna; se reducen los títulos irregulares y las dimensiones mínimas de los placeholders.

## Cómo reemplazar un placeholder por una imagen

Cada marco se identifica en `index.html` con una estructura similar a:

```html
<div class="image-placeholder wide-image-slot" role="img" aria-label="Descripción">
  <div class="image-label">Nombre de la imagen<small>Formato sugerido</small></div>
</div>
```

Para incorporar una fotografía real, puede reemplazarse por:

```html
<figure class="image-placeholder wide-image-slot has-image">
  <img src="src/nombre-de-la-imagen.jpg" alt="Descripción clara de la fotografía">
</figure>
```

Y agregarse al CSS:

```css
.image-placeholder.has-image {
  background: none;
}

.image-placeholder.has-image::before,
.image-placeholder.has-image::after {
  display: none;
}

.image-placeholder.has-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

Se recomienda:

- Usar imágenes optimizadas en WebP o AVIF.
- Mantener las proporciones sugeridas en las etiquetas.
- Escribir textos `alt` descriptivos.
- Evitar archivos demasiado pesados para no perjudicar la carga inicial.

## Archivos actuales

```text
FPG2/
├── index.html
├── README.md
└── src/
    ├── Logo FPG26Mesa de trabajo 6@2x.png
    ├── Logo FPG26Mesa de trabajo 6 copia@2x.png
    └── borrador esteticaMesa de trabajo 7@2x.png
```

## Ejecución local

Al ser un sitio estático, puede abrirse `index.html` directamente en un navegador. Para una prueba más fiel, especialmente con recursos y rutas locales, se recomienda levantar un servidor HTTP desde la carpeta del proyecto.

Por ejemplo:

```bash
python3 -m http.server 8000
```

Luego abrir:

```text
http://localhost:8000
```
