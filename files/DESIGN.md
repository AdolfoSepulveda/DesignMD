# Design System — DESIGN.md
> Guía de referencia para herramientas de IA y agentes de código

**Tema:** claro (light mode)
**Fuente principal:** Figtree
**Plataformas:** Web (desktop + mobile)
**Stack:** HTML + CSS puro (sin frameworks). Variables CSS en `:root`.

Este archivo define los tokens, componentes y reglas de decisión del Design System. Cualquier pantalla, componente o modificación generada por IA debe respetar estrictamente estos valores. No se deben introducir colores, tamaños de texto, espaciados ni border-radius fuera de los definidos aquí.


---

## Tokens — Colores

El sistema usa dos capas de color: **primitivos** (la paleta base) y **semánticos** (tokens con propósito). En los componentes, usar siempre los tokens semánticos. Los primitivos solo existen para construir los semánticos y no deben usarse directamente.

### Semánticos — Background

| Token | Valor | Primitivo | Uso |
|-------|-------|-----------|-----|
| `--bg-body` | `#FFFFFF` | blanco | Fondo base de la página |
| `--bg-surface` | `#F8FAFC` | gris-50 | Tarjetas, paneles, tablas, contenedores elevados |
| `--bg-hover` | `#F1F5F9` | gris-100 | Estado hover de filas, ítems de lista, elementos interactivos |
| `--bg-presionado` | `#E2E8F0` | gris-200 | Estado active/pressed de elementos interactivos |
| `--bg-deshabilitado` | `#F1F5F9` | gris-100 | Fondo de campos y botones en estado disabled |
| `--bg-accion` | `#475569` | gris-600 | Fondos de acciones secundarias específicas |
| `--bg-brand` | `#2563EB` | brand-500 | Botón primario, elementos de marca |
| `--bg-exito` | `#F0FDF5` | exito-50 | Fondo de alertas y badges de éxito |
| `--bg-error` | `#FEF2F2` | error-50 | Fondo de alertas y mensajes de error |
| `--bg-alerta` | `#FEF9E8` | alerta-50 | Fondo de alertas de advertencia |
| `--bg-info` | `#EFF5FF` | info-50 | Fondo de alertas informativas |
| `--bg-modal` | `rgba(2, 6, 23, 0.70)` | — | Overlay de modales |

### Semánticos — Texto

| Token | Valor | Primitivo | Uso |
|-------|-------|-----------|-----|
| `--text-default` | `#334155` | gris-700 | Color de texto por defecto: títulos, labels, botones y textos breves |
| `--text-subtle` | `#64748B` | gris-500 | Párrafos y descripciones (texto de lectura larga) |
| `--text-strong` | `#020617` | gris-950 | Solo en headings y displays (énfasis máximo) |
| `--text-disabled` | `#CBD5E1` | gris-300 | Texto en estados deshabilitados |
| `--text-onColor` | `#FFFFFF` | blanco | Texto sobre fondos oscuros o de color |
| `--text-info` | `#3B82F6` | info-500 | Texto de estado informativo |
| `--text-exito` | `#16A34A` | exito-600 | Texto de estado de éxito |
| `--text-error` | `#DC2626` | error-600 | Texto de estado de error, mensajes de validación |
| `--text-alerta` | `#CA9A04` | alerta-600 | Texto de advertencia |

### Semánticos — Bordes

| Token | Valor | Primitivo | Uso |
|-------|-------|-----------|-----|
| `--border-default` | `#E2E8F0` | gris-200 | Borde estándar de componentes en estado default |
| `--border-strong` | `#475569` | gris-600 | Borde con énfasis visual |
| `--border-active` | `#334155` | gris-700 | Borde en estado active/focus de inputs |
| `--border-focus` | `#94A3B8` | gris-400 | Sombra de foco en inputs |
| `--border-deshabilitado` | `#F1F5F9` | gris-100 | Borde en estado disabled |
| `--border-info` | `#3B82F6` | info-500 | Borde informativo |
| `--border-exito` | `#22C55E` | exito-500 | Borde de éxito |
| `--border-error` | `#DC2626` | error-600 | Borde de error en inputs y componentes |
| `--border-alerta` | `#EAB308` | alerta-500 | Borde de advertencia |

### Semánticos — Botones (específicos)

| Token | Valor | Uso |
|-------|-------|-----|
| `--button-error` | `#DC2626` | Fondo de botón destructivo/error |
| `--button-excel` | `#166533` | Fondo de botón Excel (exportar) |

### Primitivos — Grises

| Token | Valor |
|-------|-------|
| `--gris-50` | `#F8FAFC` |
| `--gris-100` | `#F1F5F9` |
| `--gris-200` | `#E2E8F0` |
| `--gris-300` | `#CBD5E1` |
| `--gris-400` | `#94A3B8` |
| `--gris-500` | `#64748B` |
| `--gris-600` | `#475569` |
| `--gris-700` | `#334155` |
| `--gris-800` | `#1E293B` |
| `--gris-900` | `#0F172A` |
| `--gris-950` | `#020617` |

### Primitivos — Estados

| Token | Valor |
|-------|-------|
| `--exito-50` | `#F0FDF5` |
| `--exito-500` | `#22C55E` |
| `--exito-600` | `#16A34A` |
| `--error-50` | `#FEF2F2` |
| `--error-500` | `#EF4444` |
| `--error-600` | `#DC2626` |
| `--alerta-50` | `#FEF9E8` |
| `--alerta-500` | `#EAB308` |
| `--alerta-600` | `#CA9A04` |
| `--info-50` | `#EFF5FF` |
| `--info-500` | `#3B82F6` |

---


---


---


---


---


---


---


---

## Tokens — Color de marca (Brand)

Este bloque se genera a partir del color primario del cliente. Reemplaza los tokens de acción en el proyecto.

### Paleta brand — Primitivos

| Token | Valor |
|-------|-------|
| `--brand-50` | `#f5f7f9` |
| `--brand-100` | `#ebeef5` |
| `--brand-200` | `#d0d9ec` |
| `--brand-300` | `#a1b5e3` |
| `--brand-400` | `#6289df` |
| `--brand-500` | `#2563EB` |
| `--brand-600` | `#174dc4` |
| `--brand-700` | `#0f3c9f` |
| `--brand-800` | `#0d2d72` |
| `--brand-900` | `#0d204a` |
| `--brand-950` | `#0a1429` |

### Semánticos — Brand

Los tokens semánticos brand se usan **únicamente** en elementos de acción o acento: tabs activos, tarjetas seleccionadas, botón primario, bordes de foco interactivo. **No usar en contenedores genéricos, fondos de página ni texto de lectura.**

| Token | Valor | Uso |
|-------|-------|-----|
| `--bg-brand` | `#2563EB` | Fondo brand — botón primario, elementos de acción |
| `--bg-brand-light` | `#f5f7f9` | Fondo brand claro — tarjetas seleccionadas, backgrounds de estados |
| `--bg-brand-hover` | `#ebeef5` | Hover de elementos brand |
| `--border-brand-light` | `#ebeef5` | Borde brand extra claro — contornos sutiles de marca |
| `--border-brand` | `#d0d9ec` | Borde brand default — tabs activos, tarjetas seleccionadas |
| `--border-brand-hover` | `#a1b5e3` | Borde brand en hover |
| `--border-brand-active` | `#6289df` | Borde brand en estado active/focus |
| `--border-brand-strong` | `#2563EB` | Borde brand con énfasis máximo |
| `--text-brand` | `#2563EB` | Texto brand — links activos, labels de acción |
| `--text-brand-subtle` | `#6289df` | Texto brand tenue |

### CSS — Variables brand

```css
:root {
  --brand-50: #f5f7f9;
  --brand-100: #ebeef5;
  --brand-200: #d0d9ec;
  --brand-300: #a1b5e3;
  --brand-400: #6289df;
  --brand-500: #2563EB;
  --brand-600: #174dc4;
  --brand-700: #0f3c9f;
  --brand-800: #0d2d72;
  --brand-900: #0d204a;
  --brand-950: #0a1429;
  --bg-brand: #2563EB;
  --bg-brand-light: #f5f7f9;
  --bg-brand-hover: #ebeef5;
  --bg-brand-subtle: #ebeef5;
  --border-brand-light: #ebeef5;
  --border-brand: #d0d9ec;
  --border-brand-hover: #a1b5e3;
  --border-brand-active: #6289df;
  --border-brand-strong: #2563EB;
  --text-brand: #2563EB;
  --text-brand-subtle: #6289df;
  --button-primary: #2563EB;
  --button-primary-hover: #174dc4;
  --button-primary-pressed: #0f3c9f;
  --button-primary-disabled-bg: #F1F5F9;
  --button-primary-disabled-text: #CBD5E1;
}
```

---

## Tokens — Tipografía

**Fuente:** Figtree — importar desde Google Fonts.
**Nunca usar otra fuente.** No se permiten tamaños intermedios ni pesos distintos a los definidos.

```html
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;600&display=swap" rel="stylesheet" />
```

### Escala tipográfica

| Nombre | Tamaño | Peso | Line-height | Uso |
|--------|--------|------|-------------|-----|
| display-48 | 48px | 600 | 57px | Títulos de hero, páginas de inicio |
| display-40 | 40px | 600 | 48px | Títulos de sección impactante |
| heading-1 | 32px | 600 | 40px | Título principal de página |
| heading-2 | 28px | 600 | 32px | Título de sección |
| heading-3 | 24px | 600 | 28px | Subtítulo de sección |
| heading-4 | 20px | 600 | 24px | Título de tarjeta o panel |
| body | 16px | 400 | 20px | Texto principal del contenido |
| body-strong | 16px | 600 | 20px | Texto destacado |
| small | 14px | 400 | 18px | Labels, descripciones, textos secundarios |
| small-strong | 14px | 600 | 18px | Títulos de alertas y toasts |
| extra-small | 12px | 400 | 16px | Metadatos, badges, texto de ayuda |
| extra-small-strong | 12px | 600 | 16px | Etiquetas destacadas |

### Reglas de uso tipográfico

- **Peso por defecto:** todo el texto es 400 (regular). `body`, `small` y `extra-small` son los pesos normales. El peso 600 se reserva para los displays/headings (`display-48`, `display-40`, `heading-1`…`heading-4`) y para las variantes `-strong` (`body-strong`, `small-strong`, `extra-small-strong`). **No usar las variantes `-strong` ni el peso 600 por defecto**: solo cuando el componente lo indique explícitamente.
- **Todo el texto va alineado a la izquierda**, sin excepciones. La única excepción son números en tablas (derecha) y cantidades monetarias (derecha).
- Los Headings van siempre acompañados de texto `small` como descripción. Nunca `body`.
- La separación entre un Heading y su descripción es `--spacing-none` (0px).
- No usar `text-align: center` en párrafos ni cuerpos de texto.
- Capitalización: **Sentence case** por defecto. Title Case solo en títulos de 3 palabras o menos.
- Truncamiento en tablas: máximo 2 líneas. En tarjetas: máximo 3 líneas.

### CSS — Variables tipográficas

Los tamaños, pesos y alturas de línea de la escala se exponen como tokens. Usar siempre el token, nunca el valor literal.

```css
:root {
  --font-family: 'Figtree', system-ui, sans-serif;
  --font-size-xs:  12px;
  --font-size-sm:  14px;
  --font-size-md:  16px;
  --font-size-lg:  20px;
  --font-size-xl:  24px;
  --font-size-2xl: 28px;
  --font-size-3xl: 32px;
  --font-size-4xl: 40px;
  --font-size-5xl: 48px;
  --line-height-xs:  16px;
  --line-height-sm:  18px;
  --line-height-md:  20px;
  --line-height-lg:  24px;
  --line-height-xl:  28px;
  --line-height-2xl: 32px;
  --line-height-3xl: 40px;
  --line-height-4xl: 48px;
  --line-height-5xl: 57px;
  --font-weight-regular:  400;
  --font-weight-semibold: 600;
}
```

---

## Tokens — Espaciado

**Unidad base:** 4px. Todo espaciado es múltiplo de 4.
Usar siempre un token. Nunca valores arbitrarios como `10px`, `15px`, `22px`.

| Token | Valor | Uso típico |
|-------|-------|------------|
| `--spacing-none` | `0px` | Agrupación visual compacta (título + descripción) |
| `--spacing-xxs` | `4px` | Gap interno en botones sm, íconos con texto |
| `--spacing-xs` | `8px` | Gap en botones md/lg, separación mínima entre elementos |
| `--spacing-sm` | `12px` | Padding de botones md, separación entre ítems de lista |
| `--spacing-md` | `16px` | Padding general de contenedores, separación entre campos de formulario |
| `--spacing-lg` | `20px` | Padding de botones lg, separación entre grupos de elementos |
| `--spacing-xl` | `24px` | Separación entre secciones dentro de una tarjeta |
| `--spacing-2xl` | `32px` | Separación entre bloques de contenido en página |
| `--spacing-3xl` | `40px` | Separación entre secciones grandes |
| `--spacing-4xl` | `48px` | Márgenes de layout, padding de página |
| `--spacing-5xl` | `64px` | Separación máxima entre secciones de página |

---

## Tokens — Forma y Elevación

### Border radius

Un único valor de border-radius en todo el sistema: **8px** (`--radius-base`).
No usar 4px, 12px, 16px ni border-radius: 9999px salvo que el componente lo especifique.

### Sombras

| Token | Valor | Uso |
|-------|-------|-----|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Hover de inputs y componentes interactivos |
| `--shadow-md` | `0 4px 6px -1px rgba(0,0,0,0.08), 0 2px 4px -1px rgba(0,0,0,0.04)` | Tarjetas, paneles elevados |
| `--shadow-lg` | `0 10px 15px -3px rgba(0,0,0,0.08), 0 4px 6px -2px rgba(0,0,0,0.04)` | Modales, dropdowns |

---

## Tokens — Border Radius

El sistema define una escala progresiva de radios de esquina vinculada a tokens de diseño. Cada token corresponde a un contexto de uso específico y no debe intercambiarse arbitrariamente. Nunca usar valores numéricos directamente — siempre referenciar el token correspondiente.

### Escala

| Token | Valor | Uso |
|-------|-------|-----|
| `--radius-none` | `0px` | Tablas, separadores, líneas divisoras, imágenes a sangre, elementos que deben fusionarse con el borde del contenedor padre |
| `--radius-xs` | `4px` | Tags, badges de estado, chips de filtro, tooltips, popovers, inputs cuando forman parte de un formulario estándar |
| `--radius-sm` | `8px` | Botones primarios, secundarios y de texto (regla sin excepción), chips de selección, etiquetas de acción |
| `--radius-md` | `12px` | Tarjetas (cards), modales, paneles, cards de contenido, componentes principales de la interfaz |
| `--radius-lg` | `16px` | Cards destacadas, drawers laterales (esquinas superiores), ventanas emergentes, componentes que requieren mayor suavidad |
| `--radius-xl` | `24px` | Hero cards, banners, secciones de bienvenida, elementos de marketing destacados |
| `--radius-full` | `999px` | Pills, avatares, badges circulares, toggles, icon buttons, elementos visualmente circulares o semicirculares |

### Border radius por componente

- **Botones:** siempre `--radius-sm` (8px) sin excepción. Los icon buttons son la única excepción: usar `--radius-full` (999px).
- **Inputs y selects:** `--radius-xs` (4px) cuando forman parte de un formulario estándar.
- **Tarjetas (cards):** `--radius-md` (12px).
- **Modales y drawers:** `--radius-lg` (16px) en esquinas superiores.
- **Tooltips y popovers:** `--radius-xs` (4px).
- **Avatares:** siempre `--radius-full` (999px).
- **Skeleton loaders:** replicar exactamente el border radius del componente que reemplazan.

### Regla de anidamiento

Cuando un elemento con border radius contiene otro elemento con border radius, el valor del hijo debe ser menor que el del padre: radius_hijo = radius_padre − padding_contenedor

Si el resultado es negativo o cero, los elementos internos no llevan border radius. Ejemplo: una card con `--radius-md` (12px) y `padding: 16px` — los elementos internos no deben llevar border radius.

**Excepción de imágenes dentro de contenedores redondeados:**
- Imagen en esquina superior: `--radius-md` en esquinas superiores, `--radius-none` en las inferiores.
- Imagen de fondo completa: mismo radius del contenedor en todas las esquinas.
- Prohibido aplicar border radius directamente a imágenes que no estén dentro de un contenedor redondeado.

### Relación padding–radius

A mayor padding interno, mayor debe ser el border radius para mantener la proporción visual.

| Tamaño de componente | Padding | Radius |
|----------------------|---------|--------|
| Pequeño (sm) | `--spacing-xs` (8px) | `--radius-xs` (4px) |
| Mediano (md) | `--spacing-sm` (12px) | `--radius-sm` (8px) |
| Grande (lg+) | `--spacing-md` (16px) o más | `--radius-md` (12px) o más |

No usar `--radius-full` en componentes con padding mayor a `--spacing-md`, ya que genera una proporción visual inconsistente con el resto del sistema.

### CSS Custom Properties

```css
:root {
  --radius-none: 0px;
  --radius-xs:   4px;
  --radius-sm:   8px;
  --radius-md:   12px;
  --radius-lg:   16px;
  --radius-xl:   24px;
  --radius-full: 999px;
}
```

---

## Iconografía

Set único de iconos: **Iconoir** (iconoir.com). Estilo outline sobre grid nativo de 24×24. No se mezcla con ningún otro set de iconos.

### Fuente y carga

- CDN (webfont): `https://cdn.jsdelivr.net/npm/iconoir-font@7.11.3/dist/styles.css`
- Uso: `<i class="iconoir-search"></i>` — la clase es siempre `iconoir-` + el nombre del icono. Los nombres están en iconoir.com.

### Estilo

- Solo variante **outline**. Nunca iconos rellenos ni multicolor.
- El trazo viene definido por el set: no se modifica ni se escala de forma independiente.
- No mezclar con otros sets (Material, FontAwesome, Feather, etc.).
- No usar emojis como iconos.

### Escala de tamaños

| Token | Valor | Uso |
|-------|-------|-----|
| `--icon-xs` | `12px` | Junto a texto extra-small y badges |
| `--icon-sm` | `16px` | Junto a texto body, en inputs y botones sm |
| `--icon-md` | `20px` | Botones y UI por defecto |
| `--icon-lg` | `24px` | Navegación, títulos, alertas (tamaño nativo) |
| `--icon-xl` | `32px` | Estados vacíos y elementos destacados |

### Color

El icono hereda el color del texto (`currentColor`). Usar siempre tokens semánticos, nunca hex directo.

| Contexto | Token |
|----------|-------|
| Icono por defecto | `--text-default` |
| Icono secundario o tenue | `--text-subtle` |
| Sobre fondo brand o de color | `--text-onColor` |
| Estados | `--text-exito`, `--text-error`, `--text-alerta`, `--text-info` |

### Alineación y espaciado

- Icono + texto: contenedor `display: inline-flex; align-items: center;`.
- Separación icono↔texto: el mismo gap del componente — `--spacing-xxs` (4px) en sm, `--spacing-xs` (8px) en md y lg.
- Icono dentro de un botón: usar el gap del botón, sin márgenes manuales.

### Usos incorrectos

| Incorrecto | Correcto |
|------------|----------|
| Iconos rellenos o de otros sets | Outline de Iconoir |
| `color: #EF4444` | `color: var(--text-error)` |
| Ancho y alto distintos (icono deformado) | Clase `--icon-*` (siempre cuadrado) |
| Emoji como icono | Icono de Iconoir (`iconoir-check-circle`) |
| Icono sin texto y sin `aria-label` | Añadir un `aria-label` descriptivo |

### CSS — Variables de iconografía

```css
:root {
  --icon-xs: 12px;
  --icon-sm: 16px;
  --icon-md: 20px;
  --icon-lg: 24px;
  --icon-xl: 32px;
}
```

---

## Componentes

### Botones

#### Variantes

| Variante | Fondo | Texto | Icono | Borde | Uso |
|----------|-------|-------|-------|-------|-----|
| Primario | `--bg-brand` (#020617) | `--text-onColor` (#fff) | `--text-onColor` | ninguno | Acción principal. Máximo 1 por vista. |
| Secundario | `--bg-body` (#fff) | `--text-default` (#334155) | `--text-default` (`currentColor`) | `1px solid --border-default` | Acciones de apoyo o cancelación. |
| Link | transparente | `--text-default` | `--text-default` (`currentColor`) | ninguno | Acciones terciarias, navegación contextual. |
| Error / Destructivo | `--button-error` (#DC2626) | `--text-onColor` (#fff) | `--text-onColor` | ninguno | Acciones irreversibles: eliminar, deshabilitar. |
| Excel | `--button-excel` (#166533) | `--text-onColor` (#fff) | `--text-onColor` | ninguno | Exclusivo para exportar a Excel. |

#### Tamaños

| Tamaño | Font-size | Padding vertical | Padding horizontal | Gap |
|--------|-----------|------------------|--------------------|-----|
| sm | 12px | `--spacing-xxs` (4px) | `--spacing-xs` (8px) | `--spacing-xxs` (4px) |
| md | 14px | `--spacing-sm` (12px) | `--spacing-md` (16px) | `--spacing-xs` (8px) |
| lg | 16px | `--spacing-md` (16px) | `--spacing-lg` (20px) | `--spacing-xs` (8px) |

Border-radius: 8px en todos los tamaños y variantes.
Peso del texto: 400 (regular) en todos los tamaños y variantes.

#### Estados

- **Primario** — Hover: brightness(1.15). Active: brightness(0.88). Disabled: opacity 0.5.
- **Secundario** — Hover: `--bg-hover` + `--shadow-sm`. Active: `--bg-presionado`. Disabled: opacity 0.5.
- **Error** — Hover: brightness(1.1). Active: brightness(0.88). Disabled: opacity 0.5.
- **Excel** — Hover: brightness(1.1). Active: brightness(0.88). Disabled: opacity 0.5.

#### Reglas de jerarquía

- Máximo 1 botón Primario por vista.
- Cancelar siempre es Secundario, nunca Destructivo.
- El botón Destructivo requiere confirmación antes de ejecutar.
- El botón Excel se usa únicamente para exportar a Excel.

---

### Inputs de texto

#### Anatomía

- **Label:** small (14px/400), `--text-default`. Obligatorio: incluir asterisco (*).
- **Placeholder:** small (14px/400), `--text-subtle`.
- **Texto ingresado:** small (14px/400), `--text-default`.
- **Texto de ayuda:** extra-small (12px/400), `--text-subtle`. Bajo el campo.
- **Fondo:** `--bg-body`. **Borde:** `1px solid --border-default`, border-radius 8px.

#### Estados

| Estado | Fondo | Borde | Sombra |
|--------|-------|-------|--------|
| Default | `--bg-body` | `--border-default` | ninguna |
| Hover | `--bg-body` | `--border-default` (sin cambio) | `--shadow-sm` |
| Active | `--bg-body` | `--border-active` (#334155) | ninguna |
| Filled | `--bg-body` | `--border-default` | ninguna |
| Error | `--bg-body` | `--border-error` (#DC2626) | ninguna |
| Disabled | `--bg-deshabilitado` | `--border-deshabilitado` | ninguna |

---

### Inputs de código de verificación (OTP)

Variante de input para códigos de verificación: una fila de recuadros (uno por dígito) con el texto centrado.

#### Anatomía

- **Recuadro:** ancho fluido (se adapta al contenedor), altura 42px, fondo `--bg-body`, borde `1px solid --border-default`, radius `--radius-sm` (8px).
- **Texto:** centrado, `--font-size-lg` (20px), `--text-default` cuando está relleno.
- **Placeholder:** `_` centrado, `--text-subtle`.
- **Separación entre recuadros:** `--spacing-sm` (12px).

#### Estados

| Estado | Fondo | Borde | Sombra |
|--------|-------|-------|--------|
| Default | `--bg-body` | `--border-default` | ninguna |
| Hover | `--bg-body` | `--border-default` (sin cambio) | `--shadow-sm` |
| Active | `--bg-body` | `--border-brand-strong` (brand-500) | ninguna |
| Relleno | `--bg-body` | `--border-default` | ninguna |
| Error | `--bg-body` | `--border-error` (#DC2626) | ninguna |
| Deshabilitado | `--bg-deshabilitado` | `--border-deshabilitado` | ninguna |

#### CSS

```css
.otp-group { display: flex; gap: var(--spacing-sm); }
.otp-input {
  width: 100%;
  min-width: 0;
  height: 42px;
  text-align: center;
  font-family: var(--font-family);
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-regular);
  color: var(--text-default);
  background: var(--bg-body);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-sm);
  outline: none;
  transition: box-shadow 0.15s, border-color 0.15s;
}
.otp-input::placeholder { color: var(--text-subtle); }
.otp-input:hover { box-shadow: var(--shadow-sm); }
.otp-input:focus { border-color: var(--border-brand-strong); }
.otp-input-error { border-color: var(--border-error); }
.otp-input-disabled {
  background: var(--bg-deshabilitado);
  border-color: var(--border-deshabilitado);
  color: var(--text-disabled);
  cursor: not-allowed;
}
```

#### HTML

```html
<div class="otp-group">
  <input class="otp-input" type="text" inputmode="numeric" maxlength="1" placeholder="_" aria-label="Dígito 1" />
  <input class="otp-input" type="text" inputmode="numeric" maxlength="1" placeholder="_" aria-label="Dígito 2" />
  <input class="otp-input" type="text" inputmode="numeric" maxlength="1" placeholder="_" aria-label="Dígito 3" />
  <input class="otp-input" type="text" inputmode="numeric" maxlength="1" placeholder="_" aria-label="Dígito 4" />
</div>
```

---

### Selector (Select)

Campo de selección con panel desplegable. Label superior (con asterisco si es obligatorio), recuadro con ícono guía opcional, texto y chevron. El panel admite un buscador opcional y barra de desplazamiento cuando hay muchas opciones.

#### Anatomía

- **Label:** small (14px/400), `--text-default`. Obligatorio: asterisco (*) en `--text-error`.
- **Recuadro:** `--bg-body`, borde `1px solid --border-default`, radius `--radius-sm` (8px), padding `--spacing-sm` (12px) `--spacing-md` (16px), gap `--spacing-sm` (12px).
- **Ícono guía (opcional):** a la izquierda, `--icon-md` (20px), `--text-subtle`.
- **Texto:** md (16px/400). Placeholder `Seleccione` en `--text-subtle`; valor elegido en `--text-default`.
- **Chevron:** a la derecha, `iconoir-nav-arrow-down`, `--icon-md` (20px), `--text-subtle`.
- **Panel:** `--bg-body`, borde `1px solid --border-default`, radius `--radius-sm` (8px), sombra `--shadow-lg`, padding `--spacing-sm` (12px). Separación con el recuadro: `--spacing-sm` (12px).
- **Buscador (opcional):** fondo `--bg-surface`, radius `--radius-sm` (8px), padding `--spacing-xs` (8px) `--spacing-sm` (12px), ícono `iconoir-search` `--icon-md`. Placeholder `Buscar...` en `--text-subtle`.
- **Opción:** padding `--spacing-sm` (12px) `--spacing-xs` (8px), radius `--radius-sm` (8px), texto md (16px/400). Ícono de opción opcional (`--icon-md`, `--text-subtle`).
- **Scroll:** si las opciones superan la altura máxima, aparece una barra fina (8px) con el pulgar en `--gris-300`.

#### Estados

| Elemento | Estado | Borde | Fondo | Texto |
|----------|--------|-------|-------|-------|
| Recuadro | Default | `--border-default` | `--bg-body` | `--text-subtle` (placeholder) |
| Recuadro | Hover | `--border-default` | `--bg-body` | — |
| Recuadro | Abierto / foco | `--border-brand-strong` | `--bg-body` | — |
| Opción | Default | — | transparente | `--text-default` |
| Opción | Hover | — | `--bg-hover` | `--text-default` |
| Opción | Pressed | — | `--bg-presionado` | `--text-default` |

#### CSS

```css
.label-req { color: var(--text-error); }
.select-field { display: flex; flex-direction: column; gap: var(--spacing-xxs); }
.select-trigger {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  width: 100%;
  padding: var(--spacing-sm) var(--spacing-md);
  font-family: var(--font-family);
  font-size: var(--font-size-md);
  font-weight: var(--font-weight-regular);
  color: var(--text-default);
  background: var(--bg-body);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-sm);
  outline: none;
  cursor: pointer;
  text-align: left;
  transition: box-shadow 0.15s, border-color 0.15s;
}
.select-trigger:hover { box-shadow: var(--shadow-sm); }
.select-trigger.is-open,
.select-trigger:focus-visible { border-color: var(--border-brand-strong); }
.select-trigger-icon,
.select-trigger-chevron { display: inline-flex; color: var(--text-subtle); }
.select-trigger-value { flex: 1; }
.select-trigger-value.is-placeholder { color: var(--text-subtle); }
.select-panel {
  display: flex;
  flex-direction: column;
  margin-top: var(--spacing-sm);
  padding: var(--spacing-sm);
  background: var(--bg-body);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-sm);
  box-shadow: var(--shadow-lg);
}
.select-search {
  display: flex;
  align-items: center;
  gap: var(--spacing-xs);
  padding: var(--spacing-xs) var(--spacing-sm);
  background: var(--bg-surface);
  border-radius: var(--radius-sm);
  color: var(--text-subtle);
}
.select-search input {
  flex: 1;
  min-width: 0;
  border: none;
  background: transparent;
  outline: none;
  font-family: var(--font-family);
  font-size: var(--font-size-md);
  color: var(--text-default);
}
.select-search input::placeholder { color: var(--text-subtle); }
.select-options { margin-top: var(--spacing-xs); max-height: 168px; overflow-y: auto; }
.select-option {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  padding: var(--spacing-sm) var(--spacing-xs);
  border-radius: var(--radius-sm);
  font-size: var(--font-size-md);
  color: var(--text-default);
  cursor: pointer;
}
.select-option:hover  { background: var(--bg-hover); color: var(--text-default); }
.select-option:active { background: var(--bg-presionado); color: var(--text-default); }
.select-option-icon { display: inline-flex; color: var(--text-subtle); }
.select-options::-webkit-scrollbar { width: 8px; }
.select-options::-webkit-scrollbar-thumb { background: var(--gris-300); border-radius: var(--radius-full); }
```

#### HTML

```html
<div class="select-field">
  <label class="input-label">Etiqueta <span class="label-req">*</span></label>
  <button type="button" class="select-trigger is-open" aria-haspopup="listbox" aria-expanded="true">
    <span class="select-trigger-icon"><i class="iconoir-view-grid icon-md" aria-hidden="true"></i></span>
    <span class="select-trigger-value is-placeholder">Seleccione</span>
    <span class="select-trigger-chevron"><i class="iconoir-nav-arrow-down icon-md" aria-hidden="true"></i></span>
  </button>
  <div class="select-panel" role="listbox">
    <div class="select-search">
      <i class="iconoir-search icon-md" aria-hidden="true"></i>
      <input type="text" placeholder="Buscar..." aria-label="Buscar opción" />
    </div>
    <div class="select-options">
      <div class="select-option" role="option">Opción 1</div>
      <div class="select-option" role="option">Opción 2</div>
      <div class="select-option" role="option">Opción 3</div>
    </div>
  </div>
</div>
```

---

### Buscador

Sin label. Ícono de lupa a la izquierda. En estado default: sin borde visible (única excepción). No tiene estado disabled.

---

### Alertas

Componente de notificación con 5 variantes. Todas comparten la misma estructura y estilo base (fondo `--bg-body` y borde `--border-default`); solo cambia el color del icono. No usan fondos de color.

#### Anatomía

- **Contenedor:** `display: flex`, padding `--spacing-md` (16px), gap `--spacing-sm` (12px), borde `1px solid --border-default`, radius `--radius-lg` (16px), fondo `--bg-body`, sombra `--shadow-md`. Ancho `380px` (`max-width: 100%`).
- **Caja de icono:** borde `1px solid --border-default`, fondo `--bg-body`, sombra `--shadow-sm`, padding `--spacing-xs` (8px), radius `--radius-sm` (8px). Icono `--icon-md` (20px).
- **Título:** small-strong (14px/600), `--text-default`.
- **Descripción:** small (14px/400), `--text-subtle`. Separación título-descripción: `--spacing-none` (0px).
- **Botón de cierre (X):** `position: absolute`, a `--spacing-sm` (12px) del borde superior y del derecho. Icono `iconoir-xmark` en `--icon-sm` (16px). Reservar espacio a la derecha del texto.

#### Variantes

| Variante | Icono | Color del icono |
|----------|-------|-----------------|
| Notificación | `iconoir-bell-notification` | `--text-default` |
| Éxito | `iconoir-check-circle` | `--text-exito` |
| Error | `iconoir-xmark-circle` | `--text-error` |
| Advertencia | `iconoir-warning-triangle` | `--text-alerta` |
| Información | `iconoir-info-circle` | `--text-info` |

#### Comportamiento

- **Estática (descartable):** se coloca en la página y se oculta al pulsar la X.
- **Toast:** aparece flotando arriba a la derecha y se auto-descarta a los 5s (el temporizador se pausa al pasar el cursor por encima). Animación de entrada/salida: fade + desplazamiento de 8px.

#### Uso obligatorio de notificaciones (Toast)

Todo mensaje de feedback del sistema debe mostrarse con este componente en modo **Toast**. No crear avisos propios ni usar `alert()`/`confirm()` del navegador.

Aplica a **todos** los avisos, incluidos:

- Confirmaciones o fallos de acciones (guardado, envío, eliminación).
- Avisos, advertencias e información general.
- Validaciones de formulario, incluso las de campo obligatorio tipo «rellene este campo» / «este campo es obligatorio».

Elegir la variante según la semántica (Éxito, Error, Advertencia, Información o Notificación) y **redactar el título y la descripción según el contexto**: la IA debe completar los textos con el mensaje real de cada caso (breve, claro y en el idioma del producto), no dejar los textos de ejemplo.

#### CSS

```css
.alert {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  width: 380px;
  max-width: 100%;
  padding: var(--spacing-md);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-lg);
  background: var(--bg-body);
  box-shadow: var(--shadow-md);
}
.alert-icon-box {
  display: flex;
  align-items: center;
  justify-content: center;
  align-self: center;
  flex-shrink: 0;
  padding: var(--spacing-xs);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-sm);
  background: var(--bg-body);
  box-shadow: var(--shadow-sm);
}
.alert-title { font-size: var(--font-size-sm); font-weight: var(--font-weight-semibold); line-height: var(--line-height-sm); color: var(--text-default); }
.alert-desc  { font-size: var(--font-size-sm); font-weight: var(--font-weight-regular); line-height: var(--line-height-sm); color: var(--text-subtle); }
.alert--success .alert-icon-box { color: var(--text-exito); }
.alert--error   .alert-icon-box { color: var(--text-error); }
.alert--warning .alert-icon-box { color: var(--text-alerta); }
.alert--info    .alert-icon-box { color: var(--text-info); }
```

#### HTML

```html
<div class="alert alert--success" role="status">
  <span class="alert-icon-box"><i class="iconoir-check-circle icon-md" aria-hidden="true"></i></span>
  <div class="alert-content">
    <p class="alert-title">Acción completada</p>
    <p class="alert-desc">Los cambios se han guardado correctamente.</p>
  </div>
  <button class="alert-close" aria-label="Cerrar"><i class="iconoir-xmark icon-sm" aria-hidden="true"></i></button>
</div>
```

---

## Reglas generales de composición

### Color
- Nunca hardcodear valores. Usar siempre el token semántico.
- Los tokens de estado deben usarse en conjunto: `--bg-error` + `--border-error` + `--text-error`.
- **Color de texto:** por defecto todo texto usa `--text-default` (títulos, labels, botones, valores y, en general, textos cortos).
- `--text-subtle` se reserva para párrafos y descripciones (texto de lectura larga).
- `--text-strong` se usa **solo en headings y displays**. Ningún otro elemento lo usa.

### Tipografía
- **Prioridad de estilos:** sigue los estilos aplicados en Figma para cada componente. Usa `--text-default` para títulos y textos principales, salvo que Figma indique explícitamente `--text-strong`.
- Solo los tamaños de la escala. Solo Figtree. Solo pesos 400 o 600.
- Todo texto alineado a la izquierda, excepto números en tablas.

### Espaciado
- Todo margin, padding y gap usa un token de espaciado.
- Separación entre título y descripción: `--spacing-none`.
- Separación entre campos de formulario: `--spacing-md` (16px).
- Padding interno de tarjeta: `--spacing-xl` (24px).

### Señales de alerta

| Patrón incorrecto | Corrección |
|-------------------|------------|
| `color: #334155` hardcodeado | Usar `var(--text-default)` |
| `font-size: 15px` | Solo tamaños de la escala (14px o 16px) |
| `margin: 10px` | Usar `var(--spacing-xs)` o `var(--spacing-sm)` |
| `font-family: Arial` | Solo Figtree |
| `border-radius: 4px` o `16px` | Solo 8px |
| `text-align: center` en párrafos | Siempre a la izquierda |
| `font-weight: 500` o `700` | Solo 400 o 600 |

---

## CSS Custom Properties

```css
:root {
  --gris-50: #F8FAFC; --gris-100: #F1F5F9; --gris-200: #E2E8F0;
  --gris-300: #CBD5E1; --gris-400: #94A3B8; --gris-500: #64748B;
  --gris-600: #475569; --gris-700: #334155; --gris-800: #1E293B;
  --gris-900: #0F172A; --gris-950: #020617;
  --exito-50: #F0FDF5; --exito-500: #22C55E; --exito-600: #16A34A;
  --error-50: #FEF2F2; --error-500: #EF4444; --error-600: #DC2626;
  --alerta-50: #FEF9E8; --alerta-500: #EAB308; --alerta-600: #CA9A04;
  --info-50: #EFF5FF; --info-500: #3B82F6;
  /* Iconografía */
  --icon-xs: 12px; --icon-sm: 16px; --icon-md: 20px;
  --icon-lg: 24px; --icon-xl: 32px;
  /* Tipografía */
  --font-family: 'Figtree', system-ui, sans-serif;
  --font-size-xs: 12px; --font-size-sm: 14px; --font-size-md: 16px;
  --font-size-lg: 20px; --font-size-xl: 24px; --font-size-2xl: 28px;
  --font-size-3xl: 32px; --font-size-4xl: 40px; --font-size-5xl: 48px;
  --line-height-xs: 16px; --line-height-sm: 18px; --line-height-md: 20px;
  --line-height-lg: 24px; --line-height-xl: 28px; --line-height-2xl: 32px;
  --line-height-3xl: 40px; --line-height-4xl: 48px; --line-height-5xl: 57px;
  --font-weight-regular: 400; --font-weight-semibold: 600;
}
```
