# Design System 2.0 — Seguritech

> Documentación viva para reutilizar en proyectos web. Fuente de verdad en Figma: [Design System 2.0](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=2-5).

| Campo | Valor |
| --- | --- |
| **Versión** | 2.0 |
| **Marca** | Seguritech |
| **Última revisión** | Mayo 2026 |
| **Estado** | En construcción |

---

## Tabla de contenidos

1. [Condiciones generales](#1-condiciones-generales)
2. [Tipografía](#2-tipografía) ✅ *documentado*
3. [Colores](#3-colores) ✅ *documentado*
4. [Botones](#4-botones) — *pendiente*
5. [Iconografía](#5-iconografía) ✅ *documentado*
6. [Sombras](#6-sombras) — *pendiente*

---

## 1. Condiciones generales

### 1.1 Propósito

Este documento centraliza los **fundamentos de diseño** y las **reglas de uso** del sistema visual Seguritech (Design System 2.0). Su objetivo es:

- Mantener **consistencia** entre productos, maquetas y código.
- Servir como **referencia única** para diseño, desarrollo y QA.
- Facilitar la **implementación** mediante tokens reutilizables (CSS Custom Properties, variables de diseño, etc.).

### 1.2 Alcance

El sistema cubre, según la página **GENERAL** del archivo Figma:

| Sección Figma | Contenido esperado |
| --- | --- |
| **Typography** | Familia tipográfica, escala y pesos |
| **Colores** | Marca, superficies, estados y neutros |
| **Button** | Variantes, tamaños y estados de botón |
| **Icon** | Biblioteca y criterios de uso |
| **Shadow** | Elevaciones y sombras |

Las secciones marcadas como *pendiente* se irán completando en iteraciones posteriores, siguiendo el mismo orden y estructura que en Figma.

### 1.3 Principios de diseño

1. **Consistencia** — Mismos tokens y componentes en toda la interfaz.
2. **Claridad** — Jerarquía visual legible (tipografía, color, espaciado).
3. **Accesibilidad** — Contraste adecuado, estados `:hover` / `:focus` visibles, áreas clicables claras.
4. **Escalabilidad** — Tokens con nombres semánticos, no valores sueltos en componentes.
5. **Tematización** — Soporte para temas mediante variables CSS (`:root`, `[data-theme]`).

### 1.4 Convenciones de implementación

Alineado con los estándares del proyecto (HTML/CSS vanilla, sin frameworks de UI):

| Tema | Regla |
| --- | --- |
| **Idioma de la UI** | Español |
| **Tipografía base** | Poppins (obligatoria en productos Seguritech) |
| **Tamaño base del cuerpo** | 14px (`0.875rem`) — ver *Body 14* |
| **Layout macro** | CSS Grid |
| **Layout interno** | Flexbox |
| **Unidades** | Preferir `rem` y `%`; evitar `px` fijos salvo en tokens definidos |
| **CSS** | Modular por componente; variables globales en `:root` |
| **HTML** | Semántico (`header`, `main`, `section`, `button`, etc.) |

### 1.5 Cómo usar este documento

1. **Diseño** — Validar que los estilos en Figma coincidan con las tablas de tokens de cada sección.
2. **Desarrollo** — Copiar los bloques de *Implementación CSS* al `style.css` del proyecto o a un archivo de tokens compartido.
3. **Nuevos componentes** — Consultar primero si existe un token; si no, proponerlo y actualizar este archivo.
4. **Figma** — Vincular estilos de texto y variables del archivo [Design System 2.0](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0) para mantener paridad diseño ↔ código.

### 1.6 Nomenclatura de tokens

Patrón recomendado para variables CSS:

```text
--{categoría}-{elemento}-{variante}-{propiedad}

Ejemplos:
--font-family-base
--font-heading-h5-size
--font-body-14-weight-semibold
```

En Figma, los estilos de texto siguen el patrón: `{Categoría}/{Nombre}/{Peso}` (ej. `Heading/H5 32/Semibold`, `Body/Body 14/Regular`).

### 1.7 Pesos tipográficos permitidos

| Nombre en Figma | `font-weight` CSS |
| --- | --- |
| Regular | `400` |
| Medium | `500` |
| Semibold | `600` |
| Bold | `700` |

---

## 2. Tipografía

> Referencia Figma: [Typography](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=4-8653)

### 2.1 Descripción

Esquema tipográfico de uso por **configuración manual del usuario**. Por defecto, la familia aplicada es **Poppins**.

La escala define cuatro categorías:

- **Heading** — Títulos de sección y jerarquía alta (H5, H6).
- **Body** — Texto de interfaz, párrafos, formularios y tablas.
- **Overline** — Etiquetas, metadatos y texto auxiliar en mayúsculas.

Cada tamaño se ofrece en cuatro pesos: Regular, Medium, Semibold y Bold.

### 2.2 Familia tipográfica

| Token | Valor |
| --- | --- |
| `--font-family-base` | `"Poppins", sans-serif` |
| **Fallback** | `system-ui, -apple-system, sans-serif` |
| **Carga recomendada** | Google Fonts — pesos 400, 500, 600, 700 |

**Especimen de caracteres:**

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
abcdefghijklmnopqrstuvwxyz
0123456789 !@#$%^&*()
```

**Implementación (HTML):**

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

### 2.3 Propiedades compartidas

Según los estilos de texto definidos en Figma:

| Propiedad | Heading / Body | Overline |
| --- | --- | --- |
| **Familia** | Poppins | Poppins *(ver nota sobre Overline 12)* |
| **Line height** | `100%` (`1` o `normal`) | `100%` |
| **Letter spacing** | `0` | `0.02em` (~2% del tamaño) |
| **Text transform** | Ninguno | `uppercase` |

> **Nota:** En Figma, la fila *Overline 12* muestra temporalmente la fuente Inter en la vista de especímen; el estándar del sistema es **Poppins** en todos los overlines.

> **Nota:** En las cabeceras de las filas Overline 14, 12 y 10, Figma repite por error la etiqueta «Font size: 16px». El tamaño correcto es el indicado en el nombre del estilo (14px, 12px, 10px).

### 2.4 Escala — Headings

#### H5 — 32px

| Estilo Figma | Peso | Token CSS sugerido |
| --- | --- | --- |
| H5 Regular | 400 | `--font-h5-weight-regular` |
| H5 Medium | 500 | `--font-h5-weight-medium` |
| H5 Semibold | 600 | `--font-h5-weight-semibold` |
| H5 Bold | 700 | `--font-h5-weight-bold` |

| Propiedad | Valor |
| --- | --- |
| Tamaño | `32px` / `2rem` |
| Line height | `100%` |
| Letter spacing | `0` |

**Uso recomendado:** Títulos de página, encabezados de paneles principales, hero interno.

#### H6 — 24px

| Estilo Figma | Peso | Token CSS sugerido |
| --- | --- | --- |
| H6 Regular | 400 | `--font-h6-weight-regular` |
| H6 Medium | 500 | `--font-h6-weight-medium` |
| H6 Semibold | 600 | `--font-h6-weight-semibold` |
| H6 Bold | 700 | `--font-h6-weight-bold` |

| Propiedad | Valor |
| --- | --- |
| Tamaño | `24px` / `1.5rem` |
| Line height | `100%` |
| Letter spacing | `0` |

**Uso recomendado:** Subtítulos de sección, encabezados de tarjetas y bloques de contenido.

### 2.5 Escala — Body

| Estilo | Tamaño | `rem` (base 16px) | Uso recomendado |
| --- | --- | --- | --- |
| **Body 20** | 20px | 1.25rem | Texto destacado, intros, valores importantes |
| **Body 16** | 16px | 1rem | Texto cómodo en lectura larga |
| **Body 14** | 14px | 0.875rem | **Texto base por defecto** de la aplicación |
| **Body 12** | 12px | 0.75rem | Texto secundario, ayudas, metadatos compactos |

Cada fila incluye: Regular (400), Medium (500), Semibold (600), Bold (700).

| Categoría | Token de tamaño |
| --- | --- |
| Body 20 | `--font-body-20-size: 1.25rem` |
| Body 16 | `--font-body-16-size: 1rem` |
| Body 14 | `--font-body-14-size: 0.875rem` |
| Body 12 | `--font-body-12-size: 0.75rem` |

**Convención de clases (ejemplo):**

```text
.text-body-14          → Regular
.text-body-14--medium  → Medium
.text-body-14--semibold → Semibold
.text-body-14--bold    → Bold
```

### 2.6 Escala — Overline

Texto en **mayúsculas**, con **letter-spacing** ampliado para legibilidad en etiquetas pequeñas.

| Estilo | Tamaño | Letter spacing | Uso recomendado |
| --- | --- | --- | --- |
| **Overline 16** | 16px / 1rem | `0.02em` | Etiquetas de sección, chips de categoría |
| **Overline 14** | 14px / 0.875rem | `0.02em` | Labels de formulario, badges |
| **Overline 12** | 12px / 0.75rem | `0.02em` | Microcopy, timestamps |
| **Overline 10** | 10px / 0.625rem | `0.02em` | Indicadores mínimos, leyendas de gráficos |

Cada fila incluye: Regular, Medium, Semibold y Bold (mismos pesos que Body).

| Propiedad compartida | Valor |
| --- | --- |
| `text-transform` | `uppercase` |
| `letter-spacing` | `0.02em` |
| `line-height` | `100%` |

### 2.7 Implementación CSS (tokens)

Bloque inicial para copiar en `:root`:

```css
:root {
  /* Familia */
  --font-family-base: "Poppins", system-ui, sans-serif;

  /* Tamaños */
  --font-h5-size: 2rem;        /* 32px */
  --font-h6-size: 1.5rem;      /* 24px */
  --font-body-20-size: 1.25rem;
  --font-body-16-size: 1rem;
  --font-body-14-size: 0.875rem;  /* base del sistema */
  --font-body-12-size: 0.75rem;
  --font-overline-16-size: 1rem;
  --font-overline-14-size: 0.875rem;
  --font-overline-12-size: 0.75rem;
  --font-overline-10-size: 0.625rem;

  /* Pesos */
  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;

  /* Comportamiento global */
  --font-line-height-compact: 1;
  --font-letter-spacing-default: 0;
  --font-letter-spacing-overline: 0.02em;
}

body {
  font-family: var(--font-family-base);
  font-size: var(--font-body-14-size);
  font-weight: var(--font-weight-regular);
  line-height: var(--font-line-height-compact);
}
```

### 2.8 Clases utilitarias (ejemplo)

```css
/* Headings */
.text-h5 { font-size: var(--font-h5-size); line-height: var(--font-line-height-compact); }
.text-h6 { font-size: var(--font-h6-size); line-height: var(--font-line-height-compact); }

/* Body */
.text-body-20 { font-size: var(--font-body-20-size); }
.text-body-16 { font-size: var(--font-body-16-size); }
.text-body-14 { font-size: var(--font-body-14-size); }
.text-body-12 { font-size: var(--font-body-12-size); }

/* Overline */
.text-overline-16,
.text-overline-14,
.text-overline-12,
.text-overline-10 {
  text-transform: uppercase;
  letter-spacing: var(--font-letter-spacing-overline);
  line-height: var(--font-line-height-compact);
}
.text-overline-16 { font-size: var(--font-overline-16-size); }
.text-overline-14 { font-size: var(--font-overline-14-size); }
.text-overline-12 { font-size: var(--font-overline-12-size); }
.text-overline-10 { font-size: var(--font-overline-10-size); }

/* Pesos */
.font-regular { font-weight: var(--font-weight-regular); }
.font-medium { font-weight: var(--font-weight-medium); }
.font-semibold { font-weight: var(--font-weight-semibold); }
.font-bold { font-weight: var(--font-weight-bold); }
```

### 2.9 Matriz completa de estilos

| Categoría | Nombre | Size (px) | Pesos disponibles |
| --- | --- | --- | --- |
| Heading | H5 | 32 | Regular, Medium, Semibold, Bold |
| Heading | H6 | 24 | Regular, Medium, Semibold, Bold |
| Body | Body 20 | 20 | Regular, Medium, Semibold, Bold |
| Body | Body 16 | 16 | Regular, Medium, Semibold, Bold |
| Body | Body 14 | 14 | Regular, Medium, Semibold, Bold |
| Body | Body 12 | 12 | Regular, Medium, Semibold, Bold |
| Overline | Overline 16 | 16 | Regular, Medium, Semibold, Bold |
| Overline | Overline 14 | 14 | Regular, Medium, Semibold, Bold |
| Overline | Overline 12 | 12 | Regular, Medium, Semibold, Bold |
| Overline | Overline 10 | 10 | Regular, Medium, Semibold, Bold |

### 2.10 Integración con Figma

Para alinear un archivo de diseño o desarrollo con la librería:

1. Abrir [Typography en Figma](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=4-8653).
2. Publicar o vincular la **librería** Design System 2.0 al archivo del proyecto.
3. Aplicar estilos de texto desde el panel *Text styles* (no valores sueltos).
4. En código, mapear cada estilo de Figma al token CSS homónimo de la sección 2.7.

---

## 3. Colores

> Referencia Figma: [Colores](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=4-8811)

### 3.1 Descripción

Esta sección define la **identidad cromática** del ecosistema CAD. El sistema utiliza **Design Tokens** para separar el *valor* del color de su *función*, permitiendo:

- Soporte nativo para **modo claro / oscuro**
- **Personalización por cliente** sin reescribir código
- Consistencia entre Figma, documentación e implementación

**Principio clave:** en código, referenciar siempre el **token semántico** (`--color-status-error`), nunca el hex directamente en componentes.

### 3.2 Nomenclatura de tokens

| Convención Figma | Variable CSS sugerida |
| --- | --- |
| `brand/primary` | `--color-brand-primary` |
| `surface/main` | `--color-surface-main` |
| `status/error-mid` | `--color-status-error-mid` |
| `impact/high-gradient` | `--gradient-impact-high` |
| `integration/ia` | `--color-integration-ia` |

Patrón general: `--color-{categoría}-{nombre}` · `--gradient-{categoría}-{nombre}`

---

### 3.3 A. Colores de Marca (Brand)

Colores que identifican al administrador y al producto core. Representan la marca Seguritech y refuerzan la presencia visual en interfaces y componentes principales.

| Token Figma | Alias | Hex | Uso |
| --- | --- | --- | --- |
| `brand/primary` | SeguriBlue | `#2A4A93` | Identidad principal, headers, acciones primarias |
| `brand/secondary` | — | `#4573FF` | Acentos interactivos, enlaces, estados informativos |
| `brand/accent` | — | `#DB2C34` | Énfasis de marca, alertas de identidad |

---

### 3.4 Surface

Colores de **superficie** que aportan variedad visual sin romper la identidad. Ideales para fondos, paneles, tablas y contenedores. Deben **apoyar** el contenido, no competir con los colores de marca.

#### Background

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `surface/main` | `#FFFFFF` | Fondo principal de la aplicación, tarjetas y modales |
| `surface/content` | `#F8F8F8` | Fondo secundario, áreas de contenido, canvas |

#### Sections

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `surface/primary` | `#263550` | Paneles oscuros, sidebars, encabezados de sección |
| `surface/secondary` | `#15243E` | Fondo principal oscuro, capas profundas de UI |

#### Tables

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `surface/row-zebra` | `#F3F3F3` | Filas alternas en tablas y listas densas |

---

### 3.5 Colores de estado

Comunican al usuario el estado del sistema: éxito, atención, error o inactividad. Cada familia incluye tres niveles:

| Nivel | Rol |
| --- | --- |
| **Base** | Iconos, bordes, texto de estado, botones semánticos |
| **Mid** | Fondos intermedios, badges, chips |
| **Light** | Fondos suaves, alertas, banners informativos |

#### Error

Los colores de error se usan en estados de fallo y acciones **destructivas**. Comunican una acción negativa o irreversible.

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `status/error` | `#F04438` | Error principal, iconografía crítica |
| `status/error-mid` | `#EA8881` | Fondo de alerta error |
| `status/error-light` | `#FDE1DF` | Banner / toast de error suave |

#### Success

Comunican una acción positiva, tendencia favorable o confirmación exitosa.

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `status/success` | `#30A07B` | Éxito principal |
| `status/success-mid` | `#91DBB7` | Fondo de confirmación |
| `status/success-light` | `#D1F0E1` | Banner / toast de éxito suave |

#### Neutral

Estados informativos o de proceso neutro (sin connotación de error ni éxito).

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `status/neutral` | `#4573FF` | Información, proceso en curso |
| `status/neutral-mid` | `#A1B8FF` | Fondo informativo |
| `status/neutral-light` | `#DFE7FF` | Banner informativo suave |

#### Disable

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `status/disable` | `#A0A0A0` | Elementos deshabilitados, texto inactivo |

---

### 3.6 Incidentes

Paleta para representar **niveles de impacto** de incidentes en el ecosistema CAD. Cada nivel incluye color base, variante media y degradado.

#### Alto impacto

| Token Figma | Hex / valor | Uso |
| --- | --- | --- |
| `impact/high` | `#FD4D4D` | Incidente crítico |
| `impact/high-mid` | `#F5B7B9` | Fondo / badge alto impacto |
| `impact/high-gradient` | `linear-gradient(to right, #FE4D4D 0%, rgba(254, 77, 77, 0) 100%)` | Indicadores visuales, barras, mapas |

#### Medio impacto

| Token Figma | Hex / valor | Uso |
| --- | --- | --- |
| `impact/mid` | `#FECD2E` | Incidente moderado |
| `impact/mid-mid` | `#FFEDAF` | Fondo / badge medio impacto |
| `impact/mid-gradient` | `linear-gradient(to right, #FFCE2F 0%, rgba(255, 206, 47, 0) 100%)` | Indicadores visuales |

#### Bajo impacto

| Token Figma | Hex / valor | Uso |
| --- | --- | --- |
| `impact/low` | `#2DA330` | Incidente leve |
| `impact/low-mid` | `#89DD95` | Fondo / badge bajo impacto |
| `impact/low-gradient` | `linear-gradient(to right, #2DA430 0%, rgba(45, 164, 48, 0) 100%)` | Indicadores visuales |

---

### 3.7 Integraciones (IA)

| Token Figma | Hex | Uso |
| --- | --- | --- |
| `integration/ia` | `#14DF9B` | Sugerencias del sistema, respuestas de IA, asistentes integrados |

---

### 3.8 Matriz completa de tokens

| Categoría | Tokens |
| --- | --- |
| **Brand** | primary, secondary, accent |
| **Surface** | main, content, primary, secondary, row-zebra |
| **Status** | error, error-mid, error-light, success, success-mid, success-light, neutral, neutral-mid, neutral-light, disable |
| **Impact** | high, high-mid, high-gradient, mid, mid-mid, mid-gradient, low, low-mid, low-gradient |
| **Integration** | ia |

**Total:** 28 tokens de color (+ 3 degradados)

---

### 3.9 Implementación CSS (tokens)

Bloque inicial para copiar en `:root`:

```css
:root {
  /* Brand */
  --color-brand-primary: #2a4a93;
  --color-brand-secondary: #4573ff;
  --color-brand-accent: #db2c34;

  /* Surface */
  --color-surface-main: #ffffff;
  --color-surface-content: #f8f8f8;
  --color-surface-primary: #263550;
  --color-surface-secondary: #15243e;
  --color-surface-row-zebra: #f3f3f3;

  /* Status — Error */
  --color-status-error: #f04438;
  --color-status-error-mid: #ea8881;
  --color-status-error-light: #fde1df;

  /* Status — Success */
  --color-status-success: #30a07b;
  --color-status-success-mid: #91dbb7;
  --color-status-success-light: #d1f0e1;

  /* Status — Neutral */
  --color-status-neutral: #4573ff;
  --color-status-neutral-mid: #a1b8ff;
  --color-status-neutral-light: #dfe7ff;

  /* Status — Disable */
  --color-status-disable: #a0a0a0;

  /* Impact */
  --color-impact-high: #fd4d4d;
  --color-impact-high-mid: #f5b7b9;
  --color-impact-mid: #fecd2e;
  --color-impact-mid-mid: #ffedaf;
  --color-impact-low: #2da330;
  --color-impact-low-mid: #89dd95;

  /* Gradients */
  --gradient-impact-high: linear-gradient(to right, #fe4d4d 0%, rgba(254, 77, 77, 0) 100%);
  --gradient-impact-mid: linear-gradient(to right, #ffce2f 0%, rgba(255, 206, 47, 0) 100%);
  --gradient-impact-low: linear-gradient(to right, #2da430 0%, rgba(45, 164, 48, 0) 100%);

  /* Integration */
  --color-integration-ia: #14df9b;
}
```

#### Tema oscuro (ejemplo)

Los tokens semánticos pueden reasignarse bajo `[data-theme="dark"]` sin cambiar los componentes:

```css
[data-theme="dark"] {
  --color-surface-main: #15243e;
  --color-surface-content: #263550;
  --color-surface-primary: #1a2740;
  /* Reasignar según necesidades del producto */
}
```

---

### 3.10 Reglas de uso

1. **Semántica sobre valor** — Usar `var(--color-status-error)`, no `#F04438` en componentes.
2. **Jerarquía de marca** — `brand/primary` domina; `secondary` y `accent` complementan.
3. **Surface vs. Status** — Superficies para layout; estados para feedback al usuario.
4. **Impacto** — Reservar tokens `impact/*` exclusivamente para incidentes CAD.
5. **Contraste** — Validar combinaciones texto/fondo (WCAG AA mínimo) antes de producción.
6. **Degradados** — Usar solo en indicadores visuales (barras, mapas, progress), no como fondo de texto largo.

---

### 3.11 Integración con Figma

1. Abrir [Colores en Figma](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=4-8811).
2. Vincular variables de color de la librería Design System 2.0.
3. Aplicar variables a fills y strokes (no valores hex sueltos).
4. Mapear cada variable Figma al token CSS homónimo de la sección 3.9.

---

### 3.12 Notas y discrepancias en Figma

Algunas etiquetas hex en los swatches de Figma no coinciden con el color de relleno real. **Priorizar el valor del fill / variable vinculada** al implementar:

| Token | Etiqueta en swatch (incorrecta) | Valor correcto (fill) |
| --- | --- | --- |
| `brand/secondary` | `3867FC` | `#4573FF` |
| `status/error-mid` | `F4ADA6` | `#EA8881` |
| `status/neutral` | `00A971` | `#4573FF` |
| `status/neutral-mid` | `91DBB7` | `#A1B8FF` |
| `status/neutral-light` | `D1F0E1` | `#DFE7FF` |
| `impact/high-mid` | `DF7A7E` | `#F5B7B9` |
| `impact/low-mid` | `FECD2E` | `#89DD95` |

Algunas descripciones de texto en Figma están duplicadas entre secciones (placeholders). Las descripciones de esta documentación prevalecen.

---

## 4. Botones

> Referencia Figma: frame `Button`

*Sección pendiente de documentación.*

**Subsecciones previstas:**

- Variantes y jerarquía (primario, secundario, etc.)
- Tamaños
- Estados (default, hover, focus, disabled)

---

## 5. Iconografía

> Referencia Figma: [Iconografía](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=4-9437)

### 5.1 Descripción

Los iconos proporcionan **contexto visual** y mejoran la **usabilidad** de la interfaz CAD. El sistema combina:

1. **Iconos propios del producto** — Conjuntos semánticos para módulos CAD (involucrados, incidentes, navegación, archivos).
2. **Biblioteca extendida** — Catálogo de referencia (Tabler Icons) para iconografía general de la aplicación.

**Principio clave:** usar siempre el **componente o SVG oficial** del design system; no sustituir por iconos genéricos si existe un token/nombre definido en Figma.

---

### 5.2 Parámetros técnicos

| Parámetro | Valor | Notas |
| --- | --- | --- |
| **Tamaño base** | `24×24` px (`1.5rem`) | Estándar en toda la guía CAD |
| **Tamaño compacto** | `~23.2×23.2` px | Algunos íconos de menú (`home`, `remarcar`) |
| **Ancho excepcional** | `25×24` px | `vehicles 1` en menú lateral |
| **Grid / área segura** | `24×24` px | Centrar el trazo dentro del frame |
| **Trazo (iconos de archivo)** | `1px` | Variante documentada: `Light/Dark mode · 24×24 · 1px` |
| **Formato de entrega** | SVG | Exportar desde Figma como SVG optimizado |
| **Color secundario** | `#9C9D9F` | Token Figma `Text/Dark/200` — iconos UI neutros |
| **Espaciado entre íconos** | `24px` – `38px` | Según fila; ver cada categoría |

#### Tamaños recomendados (tokens)

| Token | Tamaño | Uso |
| --- | --- | --- |
| `--icon-size-sm` | `1.25rem` (20px) | Inline en texto denso, badges |
| `--icon-size-md` | `1.5rem` (24px) | **Default** — botones, menús, tablas |
| `--icon-size-lg` | `2rem` (32px) | Empty states, destacados |

---

### 5.3 Nomenclatura

| Convención | Ejemplo | Uso |
| --- | --- | --- |
| **Figma / archivo** | `personas-involucradas` | Nombre del componente en la librería |
| **CSS clase** | `.icon-personas-involucradas` | Wrapper del SVG |
| **Token semántico** | `--icon-involved-person` | Opcional para tematización |
| **Archivos** | `icon/doc` · `Item=pdf` | Component set con variantes |

Reglas:

- Usar **kebab-case** en minúsculas.
- El nombre describe la **función**, no la forma (`ubicacion-incidente`, no `pin-icon`).
- Mantener paridad 1:1 entre Figma, carpeta de assets y código.

---

### 5.4 Categorías — Iconos CAD (producto)

#### 5.4.1 Involucrados

Iconos del menú y fichas de **entidades involucradas** en un incidente.

| Token / nombre Figma | Descripción |
| --- | --- |
| `personas-involucradas` | Personas físicas involucradas |
| `inmuebles-involucrados` | Inmuebles / propiedades |
| `vehiculos-involucrados` | Vehículos |
| `telefonos-involucrados` | Teléfonos / líneas |
| `armas-involucradas` | Armas |
| `sustancias-involucradas` | Sustancias |
| `documentos-involucrados` | Documentos |
| `fraudes` | Fraude general |
| `fraude-cibernetico` | Fraude cibernético |
| `fraude-bancario` | Fraude bancario |

**Layout en Figma:** fila horizontal, gap `38px`, tamaño `24×24`.

---

#### 5.4.2 Detalles de incidente

Iconos de **pestañas o secciones** dentro del detalle de un incidente.

| Token / nombre Figma | Descripción |
| --- | --- |
| `ubicacion-incidente` | Ubicación geográfica del incidente |
| `detalle-incidente` | Información general / ficha |
| `involucrados-incidente` | Panel de involucrados |
| `notas-incidente` | Notas y observaciones |

**Layout en Figma:** gap `~25px`, tamaño `24×24`.

---

#### 5.4.3 Menú lateral

Iconos de la **navegación principal** (sidebar).

| Token / nombre Figma | Tamaño | Descripción |
| --- | --- | --- |
| `home` | ~23.2px | Inicio / dashboard |
| `alert-triangle-filled` | 24px | Alertas (relleno) |
| `chats 1` | 24px | Mensajería / chats |
| `vehicles 1` | 25×24px | Vehículos |
| `quick_access 1` | 24px | Acceso rápido |
| `contacts 1` | 24px | Contactos |
| `consult` | 24px | Consultas |
| `no-procedentes` | 24px | No procedentes |

**Layout en Figma:** gap `28px`.

---

#### 5.4.4 Acciones

Iconos de **acciones puntuales** en la interfaz.

| Token / nombre Figma | Tamaño | Descripción |
| --- | --- | --- |
| `remarcar` | ~23.2px | Remarcar / destacar elemento |

---

#### 5.4.5 Archivos (tipos de documento)

Iconos para representar **formatos de archivo** en listados, adjuntos y previews. Existen dos temas visuales:

| Tema | Fondo de referencia | Especificación |
| --- | --- | --- |
| **Light mode** | `#FFFFFF` | `24×24` · trazo `1px` · colores de marca por tipo |
| **Dark mode** | `#060522` | Misma grilla; ajustar contraste si aplica |

**Variantes del component set `icon/doc`:**

| Item | Extensión / tipo |
| --- | --- |
| `fig` | Figma |
| `psd` | Photoshop |
| `ai` | Illustrator |
| `indd` | InDesign |
| `ae` | After Effects |
| `sketch` | Sketch |
| `png` | Imagen PNG |
| `mp3` | Audio |
| `mp4` | Video |
| `ppt` | Presentación |
| `pdf` | PDF |
| `txt` | Texto plano |
| `xls` | Hoja de cálculo |
| `html` | HTML |
| `eml` | Correo |
| `3d` | Modelo 3D |
| `cal` | Calendario |
| `sql` | Base de datos / SQL |
| `zip` | Comprimido |
| `locked` | Archivo protegido |

**Total:** 21 tipos de archivo.

---

### 5.5 Biblioteca extendida (referencia)

La sección **Preview** del frame Figma enlaza el catálogo **Tabler Icons** (más de 4000 iconos open source) como referencia para iconografía general fuera de los sets CAD anteriores.

| Aspecto | Directriz |
| --- | --- |
| **Cuándo usar** | Patrones UI genéricos (animales, flechas, UI común) sin icono CAD dedicado |
| **Cuándo NO usar** | Sustituir iconos ya definidos en §5.4 (involucrados, menú, archivos, etc.) |
| **Estilo** | Preferir variantes **outline** de `24×24` con trazo `1.5–2px` para alinearse visualmente |
| **Licencia** | Verificar licencia Tabler Icons en implementación |

---

### 5.6 Color de iconos

| Contexto | Color / token | Uso |
| --- | --- | --- |
| **UI neutro** | `#9C9D9F` (`Text/Dark/200`) | Iconos secundarios, inactivos |
| **Sobre fondo claro** | `var(--color-text-primary)` o `#080B10` | Acciones primarias en toolbar |
| **Sobre fondo oscuro** | `var(--color-surface-main)` `#FFFFFF` | Sidebar `surface/primary` |
| **Estado activo** | `var(--color-brand-secondary)` `#4573FF` | Pestaña o ítem seleccionado |
| **Estado error** | `var(--color-status-error)` | Alertas, destructive |
| **Archivos** | Color por tipo (marca del formato) | No unificar; respetar swatch Figma |

---

### 5.7 Reglas de uso

1. **Tamaño mínimo táctil** — En controles clicables, el área total del botón debe ser ≥ `44×44` px aunque el icono sea `24px`.
2. **Alineación** — Centrar en grid de `24px`; no escalar de forma no proporcional.
3. **Consistencia de trazo** — En un mismo contexto (toolbar, tabla), usar el mismo peso visual (outline vs filled).
4. **Filled vs outline** — Solo usar **filled** cuando está definido (ej. `alert-triangle-filled`); el resto del sistema CAD es predominantemente lineal/sólido simplificado.
5. **No mezclar librerías** en un mismo módulo sin criterio (CAD custom + Tabler en la misma barra).
6. **SVG inline** — Preferir `<svg>` con `currentColor` cuando el color deba heredarse del texto.

---

### 5.8 Accesibilidad

| Requisito | Implementación |
| --- | --- |
| **Decorativo** | `aria-hidden="true"` si hay texto visible junto al icono |
| **Significado único** | `aria-label="Descripción en español"` en el `<button>` padre |
| **Contraste** | Ratio mínimo WCAG AA contra el fondo del contenedor |
| **Focus** | El foco visible va en el control interactivo, no solo en el SVG |

Ejemplo:

```html
<button type="button" aria-label="Abrir notas del incidente">
  <svg class="icon icon--md" aria-hidden="true" focusable="false">
    <!-- notas-incidente -->
  </svg>
</button>
```

---

### 5.9 Implementación CSS

```css
:root {
  --icon-size-sm: 1.25rem;
  --icon-size-md: 1.5rem;   /* 24px — default */
  --icon-size-lg: 2rem;

  --icon-color-default: #9c9d9f;
  --icon-color-primary: var(--color-text-primary, #080b10);
  --icon-color-on-dark: var(--color-surface-main, #ffffff);
  --icon-color-active: var(--color-brand-secondary, #4573ff);
}

.icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  color: var(--icon-color-default);
}

.icon--sm { width: var(--icon-size-sm); height: var(--icon-size-sm); }
.icon--md { width: var(--icon-size-md); height: var(--icon-size-md); }
.icon--lg { width: var(--icon-size-lg); height: var(--icon-size-lg); }

.icon svg {
  width: 100%;
  height: 100%;
  fill: currentColor;
}
```

**Estructura de assets sugerida:**

```text
assets/icons/
├── involved/          # personas-involucradas.svg, …
├── incident/          # ubicacion-incidente.svg, …
├── navigation/        # home.svg, chats.svg, …
├── actions/           # remarcar.svg
└── files/             # pdf.svg, xls.svg, … (light + dark si aplica)
```

---

### 5.10 Matriz resumen

| Categoría | Cantidad | Tamaño | Ejemplos |
| --- | --- | --- | --- |
| Involucrados | 10 | 24px | `personas-involucradas`, `fraudes` |
| Detalles de incidente | 4 | 24px | `ubicacion-incidente`, `notas-incidente` |
| Menú lateral | 8 | 24px (≈23.2px) | `home`, `consult` |
| Acciones | 1 | ~23.2px | `remarcar` |
| Archivos | 21 | 24px · 1px stroke | `pdf`, `xls`, `locked` |
| **Total CAD** | **44** | — | — |
| Tabler (referencia) | 4000+ | 24px recom. | Catálogo general |

---

### 5.11 Integración con Figma

1. Abrir [Iconografía en Figma](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=4-9437).
2. Publicar componentes como **librería** (symbols `personas-involucradas`, sets `icon/doc`, etc.).
3. Exportar SVG por componente; nombrar archivo igual que el componente Figma.
4. En desarrollo, mapear cada SVG a la clase `.icon` + modificador de tamaño.
5. Para nuevos iconos CAD: crear primero en Figma, documentar aquí, luego exportar.

---

## 6. Sombras

> Referencia Figma: frame `Shadow`

*Sección pendiente de documentación.*

**Subsecciones previstas:**

- Niveles de elevación
- Tokens `--shadow-*` para superficies y overlays

---

## Historial de cambios

| Fecha | Cambio |
| --- | --- |
| Mayo 2026 | Documentación completa de Iconografía (44 iconos CAD + referencia Tabler) |
| Mayo 2026 | Documentación completa de la sección Colores (28 tokens + 3 degradados) |
| Mayo 2026 | Creación del documento: condiciones generales + tipografía completa |

---

© Seguritech — Design System 2.0
