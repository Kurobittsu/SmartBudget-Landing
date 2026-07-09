# SmartBudget — Landing Page

Proyecto de evaluación del Módulo 3: *Desarrollo de la Interfaz de Usuario Web*.

## Estructura del proyecto

```
smartbudget/
├── index.html
├── css/
│   └── main.css          # CSS compilado (no editar a mano)
├── sass/
│   ├── abstracts/        # variables, mixins, funciones (no generan CSS)
│   ├── vendors/          # librerías de terceros
│   ├── base/             # reset, tipografía, estilos generales
│   ├── components/       # piezas de UI reutilizables (btn, card, navbar, badge)
│   ├── layout/           # estructura de página (hero, grid, steps, cta, footer)
│   ├── pages/            # estilos específicos de una vista (home)
│   ├── themes/           # variantes de marca (reservado a futuro)
│   └── main.scss         # punto de entrada, importa todo en orden
├── js/
│   └── main.js           # toggle del menú mobile
└── README.md
```

## Justificación metodológica

### Metodología CSS: BEM
Se eligió **BEM** (Block, Element, Modifier) porque:
- Es la metodología más directa de aplicar sobre HTML semántico, sin necesitar clases de utilidad adicionales.
- Facilita identificar a simple vista la relación entre un bloque y sus partes (`.card__title`, `.navbar__link`) y sus variantes (`.btn--primary`, `.card--featured`).
- Evita colisiones de especificidad: casi todas las reglas usan un único nivel de clase, por lo que no compiten entre sí.

Convención usada: `.bloque`, `.bloque__elemento`, `.bloque--modificador`.

### SASS con arquitectura 7-1
Se usó la estructura 7-1 (simplificada a las carpetas necesarias para el alcance del proyecto):

- **abstracts**: variables de color/tipografía/espaciado, mixins (`respond()` para media queries, `flex()`, `focus-ring`) y funciones (`rem()`). No generan CSS por sí solas.
- **vendors**: reservada para CSS de terceros (vacía por ahora, se mantiene por convención).
- **base**: reset, reglas tipográficas globales y estilos generales del `body`.
- **components**: cada archivo es un bloque BEM independiente y reutilizable (botón, card, navbar, badge).
- **layout**: piezas estructurales de la página completa (hero, grid de secciones, pasos, CTA, footer).
- **pages**: ajustes puntuales que sólo aplican a la vista "home", separados de los componentes reutilizables.
- **themes**: reservada para variantes de marca o modo oscuro a futuro.

Todo se centraliza en `main.scss`, que importa las capas en orden de especificidad creciente (abstracts → vendors → base → components → layout → pages → themes).

**Sistema de módulos:** se usa `@use` (no `@import`, que está deprecado) en todos los archivos, tal como se trabajó en clase. Cada partial que necesita variables o mixins los declara explícitamente al principio del archivo:

```scss
@use '../abstracts/variables';
@use '../abstracts/mixins';

.btn {
  color: variables.$color-primary;
  @include mixins.flex(row, center, center);
}
```

El namespace de cada módulo es el nombre del archivo (sin el guion bajo ni la extensión), por eso se accede como `variables.$color-x` o `mixins.nombre-del-mixin(...)`.

### Responsive
Enfoque **mobile-first**: los estilos base están pensados para pantallas chicas y se amplían con el mixin `respond()` en los breakpoints `sm` (480px), `md` (768px), `lg` (1024px) y `xl` (1280px).

- El **hero** pasa de una columna (mobile) a un grid de 2 columnas (desktop) usando CSS Grid.
- El **navbar** colapsa a un menú desplegable en mobile y se despliega en fila en desktop (Flexbox).
- Las **cards** (features, testimonios) usan una utilidad `.grid--3` que pasa de 1 → 2 → 3 columnas según el ancho de pantalla.
- Los **steps** ("Cómo funciona") pasan de lista vertical a fila horizontal en desktop.

### Modelo de cajas
Se usa `box-sizing: border-box` global desde el reset, y las secciones aplican `padding`, `margin`, `border-radius` y `box-shadow` de forma consistente a través de variables (`$space-*`, `$radius-*`, `$shadow-*`) para mantener coherencia visual en todo el sitio.

## Cómo compilar los estilos

El proyecto usa SASS (dart-sass). Para recompilar `css/main.css` después de editar cualquier archivo `.scss`:

```bash
npm install -g sass
sass sass/main.scss css/main.css --style=expanded

# o en modo watch mientras desarrollás:
sass --watch sass/main.scss:css/main.css
```

## Pendiente para próximas lecciones
- Lección 5: reemplazar componentes propios por equivalentes de Bootstrap 4 (opcional según alcance final de la evaluación).

## Nota
La sintaxis `@use` requiere Dart Sass (no funciona con `node-sass`, que está deprecado). Si el compilador tira error de módulos, verificá que estés usando el paquete `sass` (dart-sass) y no `node-sass`.
