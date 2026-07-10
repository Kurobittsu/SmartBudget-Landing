<div align="center">

# ✦ SmartBudget · Landing Page ✦

**Evaluación Módulo 3 · Desarrollo de la Interfaz de Usuario Web**

[![Ver sitio en vivo](https://img.shields.io/badge/Ver_sitio-en_vivo-1443BA?style=for-the-badge)](https://kurobittsu.github.io/SmartBudget-Landing/)
[![GitHub](https://img.shields.io/badge/GitHub-repositorio-181717?style=for-the-badge&logo=github)](https://github.com/Kurobittsu/SmartBudget-Landing)

</div>

---

## Vista previa

<table>
  <tr>
    <td align="center"><strong>Desktop</strong></td>
    <td align="center"><strong>Tablet (768px)</strong></td>
    <td align="center"><strong>Mobile (360px)</strong></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/screenshots/desktop_1440px.png" target="_blank"><img src="assets/screenshots/preview_desktop_1440px.png" width="280"></a></td>
    <td align="center"><a href="assets/screenshots/tablet_768px.png" target="_blank"><img src="assets/screenshots/preview_tablet_768px.png" width="180"></a></td>
    <td align="center"><a href="assets/screenshots/mobile_360px.png" target="_blank"><img src="assets/screenshots/preview_mobile_360px.png" width="120"></a></td>
  </tr>
</table>

*Capturas de página completa disponibles en `assets/screenshots/`.*

---

## Descripción

Landing page para **SmartBudget**, una app ficticia de finanzas personales. El proyecto parte de un prototipo diseñado en Figma y se implementa con HTML semántico, metodología BEM y SASS bajo arquitectura 7-1, con foco en fidelidad de diseño (colores, tipografía y espaciados exactos al prototipo) y responsive real mobile-first.

---

## Características

- ✅ HTML5 semántico
- ✅ Metodología **BEM** en el 100% de las clases
- ✅ **SASS** con arquitectura **7-1** y sistema de módulos `@use`
- ✅ **Responsive** mobile-first (576px / 768px / 992px / 1180px)
- ✅ Prototipo de **Figma** calzado al pixel (colores, tipografía y espaciados exactos)
- ✅ **Bootstrap 4** integrado de forma acotada (modal de contacto + utilidades)
- ✅ Íconos, ilustración y avatar exportados directamente de Figma (no genéricos)
- ✅ Código limpio, comentado, y sin CSS muerto

---

## Tecnologías

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![SASS](https://img.shields.io/badge/SASS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_4-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

</div>

---

## Estructura del proyecto

```
smartbudget/
├── index.html
├── assets/
│   ├── icons/             # SVGs exportados de Figma (íconos, avatar, estrellas, favicon)
│   ├── img/                # ilustraciones (hero)
│   └── screenshots/         # capturas de la interfaz en desktop/tablet/mobile
├── css/
│   └── main.css             # CSS compilado (no editar a mano)
├── sass/
│   ├── abstracts/           # variables, mixins, funciones
│   ├── vendors/              # librerías de terceros (reservada)
│   ├── base/                  # reset, tipografía, estilos generales
│   ├── components/             # btn, card, navbar, badge, testimonial
│   ├── layout/                  # header, hero, grid, cta, footer
│   ├── pages/                    # estilos específicos de home
│   ├── themes/                    # reservada a futuro
│   └── main.scss                  # punto de entrada
├── vendor/
│   ├── bootstrap/            # Bootstrap 4 (instalación local)
│   ├── jquery/
│   └── popper/
├── js/
│   └── main.js                # toggle del menú hamburguesa
└── README.md
```

---

## Diseño

Paleta y tipografía extraídas directamente del prototipo de Figma:

| Color | Uso |
|---|---|
| `#1443BA` | Marca — botones, links activos, logo |
| `#2D2D2D` | Texto principal |
| `#EEF2FF` | Fondo — hero, CTA |
| `#FEFBF2` | Fondo — testimonio |

**Tipografía:** [Poppins](https://fonts.google.com/specimen/Poppins) — Bold para el logo, SemiBold para títulos, Regular para texto de cuerpo (18px / line-height 32px).

El texto secundario no usa un gris distinto: reutiliza el color principal con `opacity: 0.5`, igual que en el diseño original.

---

## Metodología

### BEM
Convención `.bloque`, `.bloque__elemento`, `.bloque--modificador` en el 100% de las clases del proyecto — facilita identificar relaciones entre bloques y variantes sin colisiones de especificidad.

### SASS — Arquitectura 7-1
```scss
@use '../abstracts/variables';
@use '../abstracts/mixins';

.btn {
  color: variables.$color-primary;
  @include mixins.flex(row, center, center);
}
```
Se usa `@use` (no `@import`, deprecado). Cada partial declara explícitamente qué módulos necesita; el namespace es el nombre del archivo.

### Responsive
Mobile-first con el mixin `respond()`. Breakpoints: `576px` / `768px` / `992px` / `1180px`. El navbar colapsa a menú hamburguesa en mobile, el hero pasa de una columna centrada a un grid de 2 columnas con anchos fijos (466px + 500px) en desktop, y las cards de features van de apiladas (gap 60px) a una grilla de 4 columnas.

### Bootstrap 4 — Integración acotada
Se usó Bootstrap únicamente donde agrega algo que el sitio no tenía (modal de contacto + clases utilitarias), para no sobreescribir el diseño ya calzado con Figma. Instalación **local** (`vendor/`), no CDN.

**Bug real encontrado:** varias clases propias coinciden en nombre con clases nativas de Bootstrap (`.card`, `.navbar`, `.btn`), que traen estilos por defecto (borde, `display:flex`, padding). Se agregaron resets explícitos comentados en el código para neutralizar la colisión.

---

## Reflexión — Rol del front-end

Este proyecto arrancó directamente en código, sin un prototipo cerrado — lo que permitió iterar rápido en la estructura (HTML semántico, BEM, SASS) pero también significó rehacer decisiones de diseño (colores, tipografía) una vez que el prototipo de Figma existió y no coincidían.

Traducir un diseño ya definido cambió la naturaleza del trabajo: dejó de ser "inventar algo razonable" para ser **precisión y verificación** — colores exactos, píxeles exactos, pesos tipográficos exactos, medidos con el inspector de Figma en vez de estimados a ojo.

También quedó claro que diseño y código se corrigen mutuamente: bugs reales como un menú mobile que no colapsaba del todo (un `padding` que no se comprime con `max-height: 0`) o clases de Bootstrap pisando estilos propios por coincidencia de nombre, sólo aparecen cuando el código se lleva a un navegador real — no alcanza con que el diseño "se vea bien" en Figma.

El front-end es, en el fondo, el punto donde el diseño se vuelve verificable.

---

<div align="center">

© 2026 Bruno S. Alejandro Bustos Palma · Todos los derechos reservados.

</div>
