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
3. [Colores](#3-colores) — *pendiente*
4. [Botones](#4-botones) — *pendiente*
5. [Iconografía](#5-iconografía) — *pendiente*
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

> Referencia Figma: [Colores](https://www.figma.com/design/FtruT1cL2ujai9ytqwVaN4/Design-System-2.0?node-id=2-5) — frame `Colores`

*Sección pendiente de documentación.*

**Subsecciones previstas (según estructura Figma):**

- Marca (`brand/primary`, `brand/secondary`, `brand/accent`)
- Superficies (`surface/main`, `surface/content`, `surface/primary`, `surface/secondary`, `surface/row-zebra`)
- Estados (`status/error`, variantes mid/light, y demás tokens de estado)
- Neutros y texto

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

> Referencia Figma: frame `Icon`

*Sección pendiente de documentación.*

**Subsecciones previstas:**

- Tamaños y grid
- Categorías (menú involucrados, detalles de incidente, etc.)
- Criterios de uso y accesibilidad (`aria-label`, contraste)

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
| Mayo 2026 | Creación del documento: condiciones generales + tipografía completa |

---

© Seguritech — Design System 2.0
