# SmartBudget — Landing Page

Proyecto de evaluación del Módulo 3: *Desarrollo de la Interfaz de Usuario Web*.

**Autor:** Bruno S. Alejandro Bustos Palma

## Vista previa

<table>
  <tr>
    <td align="center"><strong>Desktop</strong></td>
    <td align="center"><strong>Tablet (768px)</strong></td>
    <td align="center"><strong>Mobile (360px)</strong></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/preview_desktop_1440px.png" width="280"></td>
    <td><img src="assets/screenshots/preview_tablet_768px.png" width="180"></td>
    <td><img src="assets/screenshots/preview_mobile_360px.png" width="120"></td>
  </tr>
</table>

*Capturas completas de página disponibles en `assets/screenshots/` (sin el prefijo `preview_`).*

## Estructura del proyecto

```
smartbudget/
├── index.html
├── assets/
│   ├── icons/             # SVGs exportados de Figma (íconos, avatar, estrellas, favicon)
│   ├── img/                # ilustraciones (hero)
│   └── screenshots/         # capturas de la interfaz en desktop/tablet/mobile
├── css/
│   └── main.css            # CSS compilado (no editar a mano)
├── sass/
│   ├── abstracts/          # variables, mixins, funciones (no generan CSS)
│   ├── vendors/            # librerías de terceros (vacía, reservada por convención)
│   ├── base/                # reset, tipografía, estilos generales
│   ├── components/          # piezas de UI reutilizables (btn, card, navbar, badge, testimonial)
│   ├── layout/               # estructura de página (header, hero, grid, cta, footer)
│   ├── pages/                 # estilos específicos de una vista (home)
│   ├── themes/                # variantes de marca (reservado a futuro)
│   └── main.scss              # punto de entrada, importa todo en orden
├── js/
│   └── main.js                # toggle del menú hamburguesa en mobile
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

- **abstracts**: variables de color/tipografía/espaciado/breakpoints, mixins (`respond()` para media queries, `flex()`, `container()`, `focus-ring()`) y funciones (`rem()`). No generan CSS por sí solas.
- **vendors**: reservada para CSS de terceros (vacía por ahora, se mantiene por convención).
- **base**: reset, reglas tipográficas globales y estilos generales del `body`.
- **components**: cada archivo es un bloque BEM independiente y reutilizable (botón, card, navbar, badge, testimonial).
- **layout**: piezas estructurales de la página completa (header/spacer, hero, grid de secciones, CTA, footer).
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

### Paleta de colores
Extraída directamente del prototipo de Figma (colores exactos, no aproximados):

| Variable | Valor | Uso |
|---|---|---|
| `$color-primary` | `#1443BA` | Botones, links activos, logo |
| `$color-ink` | `#2D2D2D` | Texto principal |
| `$color-paper` | `#FFFFFF` | Fondo base |
| `$color-paper-alt` | `#EEF2FF` | Hero, CTA |
| `$color-paper-warm` | `#FEFBF2` | Sección de testimonio |

El texto secundario no usa un gris distinto: reutiliza `$color-ink` con `opacity: 0.5`, igual que en el diseño original.

### Responsive
Enfoque **mobile-first**: los estilos base están pensados para pantallas chicas y se amplían con el mixin `respond()`. Breakpoints (tomados de la referencia provista en clase):

| Breakpoint | Valor |
|---|---|
| `sm` | 576px |
| `md` | 768px |
| `lg` | 992px |
| `xl` | 1180px |

- El **navbar** en mobile muestra solo el logo + un botón de hamburguesa que despliega "Cuenta" y el CTA; en desktop (`lg`+) se muestran todos los elementos en fila.
- El **hero** pasa de una columna centrada (mobile, imagen cuadrada 320×320) a un grid de 2 columnas con anchos fijos (466px texto + 500×460px imagen) en desktop.
- Las **cards de features** pasan de apiladas (gap 60px, ícono 85×85) a una grilla de 4 columnas (ícono 56×56) en desktop.
- El **testimonio** pasa de centrado (avatar 200×200) a alineado a la izquierda (avatar 80×80) en desktop.
- El **footer**: el formulario de suscripción pasa de apilado (inputs de 54px de alto) a una fila en desktop.

### Modelo de cajas
Se usa `box-sizing: border-box` global desde el reset, y las secciones aplican `padding`, `margin`, `border-radius` y `box-shadow` de forma consistente a través de variables (`$space-*`, `$radius-*`, `$shadow-*`) para mantener coherencia visual en todo el sitio.

**Nota técnica:** el menú hamburguesa de mobile usa la técnica `max-height: 0` + `overflow: hidden` para colapsarse. Es importante que el elemento colapsado no tenga `padding` vertical fijo (los navegadores no lo comprimen), así que el padding se agrega recién junto con la clase `.is-open` — de lo contrario el menú nunca llega a una altura real de 0px.

## Cómo compilar los estilos

El proyecto usa SASS (dart-sass). Para recompilar `css/main.css` después de editar cualquier archivo `.scss`:

```bash
npm install -g sass
sass sass/main.scss css/main.css --style=expanded

# o en modo watch mientras desarrollás:
sass --watch sass/main.scss:css/main.css
```

## Assets
Los archivos en `assets/icons/` y `assets/img/` fueron exportados directamente desde Figma (ilustración del hero, íconos de features, avatar del testimonio, estrellas, íconos sociales y favicon), no son ilustraciones genéricas.

### Lección 5: Bootstrap 4
Se integró Bootstrap 4 de forma **acotada**, no reemplazando todo el sitio. La razón: el resto del proyecto ya está calzado al pixel con el prototipo de Figma (colores exactos, espaciados exactos, tipografía exacta), y reemplazar esos componentes por los de Bootstrap habría implicado sobreescribir todo su estilo por defecto — básicamente duplicar trabajo ya hecho, además de ir en contra de la buena práctica de "integración sin sobreescrituras innecesarias".

En cambio, se usó Bootstrap específicamente donde agrega algo que el sitio **no tenía todavía**:

- **Modal real de Bootstrap 4**: el botón "Contactar ahora" del CTA abre un modal (`.modal`, `.modal-dialog-centered`, `data-toggle="modal"`) con un formulario de contacto.
- **Clases utilitarias de Bootstrap** dentro del modal (`.form-control`, `.form-group`, `.mb-3`, `.text-muted`, `.d-flex`, `.justify-content-between`).
- **Instalación local** (`vendor/bootstrap`, `vendor/jquery`, `vendor/popper`) en vez de CDN, para que el sitio funcione sin depender de internet.

**Todo lo demás del sitio (navbar, hero, cards, testimonio, footer) sigue siendo 100% código propio con BEM + SASS**, sin ningún componente de Bootstrap.

**Bug real encontrado al integrar Bootstrap:** varias clases propias coinciden en nombre con clases nativas de Bootstrap (`.card`, `.navbar`, `.btn`), que traen sus propios estilos por defecto (borde gris en `.card`, `display:flex` + padding en `.navbar`, borde en `.btn`). Se agregaron resets explícitos en cada componente para neutralizar esa colisión — se puede ver comentado directamente en el código (`sass/components/_card.scss`, `_navbar.scss`, `_button.scss`).

## Pendiente para próximas lecciones
Ninguno — las 5 lecciones del módulo están implementadas.

## Nota
La sintaxis `@use` requiere Dart Sass (no funciona con `node-sass`, que está deprecado). Si el compilador tira error de módulos, verificá que estés usando el paquete `sass` (dart-sass) y no `node-sass`.

---

## Reflexión — Lección 1: Del diseño a la implementación

### El rol del front-end en este proceso

Trabajar en este proyecto mostró en la práctica algo que en teoría suena obvio pero que se siente distinto cuando lo vivís: el front-end no es "traducir un diseño a código" en un solo sentido. Es una ida y vuelta constante.

Arranqué construyendo la landing directamente en código, sin un prototipo cerrado de antemano. Esto tuvo una ventaja: pude iterar rápido sobre la estructura (HTML semántico, metodología BEM, arquitectura SASS) sin esperar a que el diseño estuviera "terminado". Pero también mostró la desventaja real de saltarse el paso del prototipo: sin un Figma de referencia, tomé decisiones de diseño (paleta de colores, tipografía, espaciados) que después tuve que rehacer por completo cuando armé el prototipo real y noté que no coincidían.

Una vez que tuve el prototipo en Figma, el trabajo cambió de naturaleza. Ya no era "inventar" un diseño razonable, sino **traducir con precisión** decisiones ya tomadas: colores exactos (`#1443BA`, no un azul aproximado), tamaños en píxeles exactos (40px de separación entre un ícono y un título, no "más o menos un espacio mediano"), pesos tipográficos exactos (Regular vs SemiBold, que a simple vista pueden parecer iguales pero no lo son). Ahí entendí que gran parte del trabajo de front-end no es creativo, es de **precisión y verificación**: usar las herramientas de inspección de Figma, medir en vez de adivinar, y comparar el resultado renderizado contra el diseño original en vez de confiar en que "se ve parecido".

También aprendí que el diseño y el código se corrigen mutuamente. Encontré errores reales en el proceso —un menú mobile que no colapsaba del todo por un problema de padding con `max-height`, clases de Bootstrap que pisaban silenciosamente mis propios estilos por coincidir en el nombre (`.card`, `.navbar`, `.btn`)— que no se hubieran detectado solo mirando el diseño; hizo falta llevar el código a un navegador real y comprobar el comportamiento.

**Conclusión:** el front-end funciona como el punto donde el diseño se vuelve verificable. Un diseño en Figma puede verse perfecto y aun así esconder inconsistencias (como un color que cambia sin querer entre pantallas, o un espaciado que no se definió) que sólo aparecen cuando alguien tiene que convertirlo en algo que realmente funcione en un navegador. Esa fricción entre lo que el diseño "dice" y lo que el código "hace" es, en el fondo, el trabajo.
