# DESIGN.md — ManualCheck

Design source of truth. Lee esto antes de escribir cualquier valor de color, fuente, spacing, radio o sombra. Si necesitas algo que no está aquí, agréguelo a ESTE archivo primero, luego úsalo — nunca al revés.

---

## Aesthetic

**Industrial / Utilitarian — Cockpit-grade**

La app es una herramienta de trabajo profesional para pilotos. No es un SaaS de marketing. La UI debe sentirse como software de aviación: densa de información, precisa, sin decoración innecesaria. Cada píxel que no está sirviendo una función de comunicación está sobrando.

- Decoración: mínima
- Layout: grid disciplinado, App UI (no landing page)
- Radius: casi cero (0–4px) — ángulos angulares, no tarjetas redondeadas
- Motion: solo funcional (progreso, feedback de estado) — sin animaciones decorativas

---

## Palette

### Tokens de color (variables CSS)

| Token | Valor | Uso |
|-------|-------|-----|
| `--c-bg` | `#0F172A` | Fondo de app — navy oscuro |
| `--c-surface` | `#162033` | Superficies secundarias (cards, sidebars) |
| `--c-surface-2` | `#1C2A42` | Superficies terciarias, hover states internos |
| `--c-border` | `#1E3A5F` | Bordes primarios |
| `--c-border-2` | `#2D4A72` | Bordes secundarios, inputs |
| `--c-text` | `#F1F5F9` | Texto primario |
| `--c-muted` | `#94A3B8` | Texto secundario, labels, hints |
| `--c-muted-2` | `#64748B` | Texto terciario, placeholders, metadata |
| `--c-accent` | `#3B82F6` | Interactivo principal, CTAs, links |
| `--c-accent-hover` | `#2563EB` | Hover de accent |
| `--c-accent-dim` | `rgba(59,130,246,0.12)` | Fondos de estado accent (badges, highlights) |
| `--c-success` | `#22C55E` | Confirmado, exitoso |
| `--c-success-dim` | `rgba(34,197,94,0.12)` | Fondo de hallazgo confirmado |
| `--c-error` | `#EF4444` | Error, descartado, destructivo |
| `--c-error-dim` | `rgba(239,68,68,0.12)` | Fondo de hallazgo descartado |
| `--c-warning` | `#F59E0B` | Baja confianza, advertencia |
| `--c-warning-dim` | `rgba(245,158,11,0.12)` | Fondo de advertencia |

### Regla absoluta
**Cero hex values hardcodeados en componentes.** Siempre el token: `bg-accent`, `text-primary`, `var(--c-accent)`. Si el token no existe, agrégalo a esta tabla primero.

---

## Typography

### Familias

| Rol | Familia | Peso(s) | Uso |
|-----|---------|---------|-----|
| Display | Cabinet Grotesk | 700, 800 | Títulos de pantalla, números hero, app name |
| Body / UI | Geist | 400, 500 | Texto de contenido, labels, botones, inputs |
| Mono | JetBrains Mono | 400, 500 | Metadatos técnicos (chunk ID, status codes, sección/párrafo), valores de DB |

### Tokens tipográficos

| Clase | Familia | Peso | Size | Line-height | Letter-spacing | Uso |
|-------|---------|------|------|-------------|----------------|-----|
| `t-display` | Cabinet Grotesk | 800 | 48px | 1.05 | -0.02em | Hero numbers, nombre de pantalla principal |
| `t-heading` | Cabinet Grotesk | 700 | 28px | 1.15 | -0.01em | Títulos de sección |
| `t-subheading` | Cabinet Grotesk | 500 | 18px | 1.3 | 0 | Subtítulos, nombres de manual |
| `t-body` | Geist | 400 | 15px | 1.65 | 0 | Texto de hallazgo, descripción |
| `t-label` | Geist | 500 | 12px | 1.4 | 0.06em | Labels de campo, uppercase metadata |
| `t-mono` | JetBrains Mono | 400 | 13px | 1.5 | 0 | Sección/párrafo refs, status técnico |
| `t-mono-sm` | JetBrains Mono | 400 | 11px | 1.4 | 0.05em | Sección-label encima de hallazgo |

### Cargar fuentes

```html
<link rel="preconnect" href="https://fonts.bunny.net">
<link href="https://fonts.bunny.net/css?family=cabinet-grotesk:400,500,700,800&family=geist:400,500&family=jetbrains-mono:400,500" rel="stylesheet">
```

O en Next.js con `next/font/google` (Geist y JetBrains Mono disponibles; Cabinet Grotesk cargar desde Bunny o self-host).

---

## Spacing

Base: **4px**. Escala:

| Token | Valor | Uso típico |
|-------|-------|------------|
| `space-1` | 4px | Gap entre badge e icono |
| `space-2` | 8px | Padding interno de badge, gap entre elementos inline |
| `space-3` | 12px | Padding de input, gap entre campos |
| `space-4` | 16px | Padding de card compacta, gap entre filas |
| `space-6` | 24px | Padding de card estándar, gap entre secciones de form |
| `space-8` | 32px | Padding de pantalla lateral, gap entre bloques |
| `space-12` | 48px | Margen entre secciones mayores |
| `space-16` | 64px | Padding de página, margen entre pantallas en preview |

**Prohibición absoluta**: cero valores arbitrarios (`padding: 17px`, `gap: 23px`). Si el diseño lo pide, redondear al múltiplo de 4 más cercano.

---

## Border Radius

| Token | Valor | Uso |
|-------|-------|-----|
| `--radius-none` | 0px | Elementos de UI planos (sin borde redondeado) — estética industrial |
| `--radius-sm` | 2px | Botones, badges, inputs — mínima suavidad |
| `--radius-md` | 4px | Cards, paneles, modales |
| `--radius-lg` | 6px | Upload zones, elementos contenedores grandes |

---

## Shadows

Sombras en un fondo oscuro casi nunca se ven. Usar bordes (`--c-border`) en lugar de sombras para separar superficies. Si se necesita elevación, usar diferencia de `--c-surface` vs `--c-surface-2`.

| Caso | Solución |
|------|----------|
| Card elevada sobre fondo | `border: 1px solid var(--c-border)` + `background: var(--c-surface)` |
| Modal / overlay | `background: var(--c-surface)` + `border: 1px solid var(--c-border-2)` |
| Sombra suave si estrictamente necesaria | `box-shadow: 0 4px 16px rgba(0,0,0,0.4)` |

---

## Motion

Solo cuando hay una función clara. Sin animaciones decorativas.

| Caso | Duración | Easing | Descripción |
|------|----------|--------|-------------|
| Progress bar fill | 200ms | ease-out | Avance de `chunks_done / chunks_total` |
| Status badge transition | 150ms | ease-out | pending → confirmed / discarded |
| Button hover | 150ms | ease-out | `background` color change |
| Upload zone hover | 150ms | ease-out | `border-color` change |
| Modal / overlay open | 180ms | ease-out | opacity 0→1 |

**Prohibido**: `transition: all`, animaciones > 300ms, efectos de entrada decorativos (bounce, slide-in sin propósito funcional).

---

## Components — patrones establecidos

### Button

```
Primary: bg=var(--c-accent), color=white, border=none
Secondary: bg=transparent, color=var(--c-text), border=1px solid var(--c-border-2)
Ghost: bg=transparent, color=var(--c-muted), border=none
Danger: bg=var(--c-error-dim), color=var(--c-error)
Disabled: opacity=0.5, cursor=not-allowed
Padding: 10px 20px | Border-radius: var(--radius-sm)
Font: Geist 500, 14px, letter-spacing: 0.01em
```

### Badge

```
Confirmed: bg=var(--c-success-dim), color=var(--c-success)
Discarded: bg=var(--c-error-dim), color=var(--c-error)
Pending/Processing: bg=var(--c-accent-dim), color=var(--c-accent)
Warning: bg=var(--c-warning-dim), color=var(--c-warning)
Font: JetBrains Mono 500, 11px | Padding: 2px 8px | Radius: var(--radius-sm)
```

### Card

```
Background: var(--c-surface)
Border: 1px solid var(--c-border)
Radius: var(--radius-md)
Padding estándar: 24px | Padding compacto: 16px
```

### Input / Textarea

```
Background: var(--c-surface)
Border: 1px solid var(--c-border-2)
Focus: border-color=var(--c-accent)
Color: var(--c-text) | Placeholder: var(--c-muted-2)
Font: Geist 400, 14px | Padding: 9px 12px | Radius: var(--radius-sm)
```

### Upload Zone

```
Default: border=1px dashed var(--c-border-2), bg=transparent
Hover: border-color=var(--c-accent)
Filled (archivo cargado): border=1px dashed var(--c-accent), bg=var(--c-accent-dim)
Radius: var(--radius-md) | Padding: 32px 20px | Text-align: center
```

### Progress Bar

```
Track: background=var(--c-surface-2), height=4px, radius=2px
Fill: background=var(--c-accent), transition=width 200ms ease-out
```

### Top Bar / Nav

```
Background: var(--c-surface)
Border-bottom: 1px solid var(--c-border)
Padding: 14px 24px
Logo: "Manual" (Geist 300, 11px, uppercase, letter-spacing 0.08em, color=var(--c-muted)) + "Check" (Cabinet Grotesk 800, 14px, color=var(--c-text))
```

---

## Logo

Archivo: `public/logo.svg` — mark (dos documentos + checkmark en azul) + wordmark "ManualCheck".

**No escalar el SVG por debajo de 48px de alto** — el detalle del checkmark se pierde.
**Fondos válidos**: solo `var(--c-bg)` (#0F172A) y `var(--c-surface)` (#162033) — el logo está diseñado exclusivamente para fondo oscuro.

---

## Viewport / Responsive

**MVP: solo desktop (≥1024px)**. La pantalla de upload con dos zonas lado a lado requiere al menos 768px; subir PDFs de 100MB desde móvil es incómodo. Tablet y móvil son Fase 2.

Decisión pendiente en TODOS.md — si se decide agregar tablet (≥768px) antes de construir UI, actualizar esta sección.

---

## Checklist antes de hacer code review de UI

- [ ] ¿Todos los colores son tokens (`var(--c-*)`)? Cero hex en componentes.
- [ ] ¿Todos los spacing son múltiplos de 4? Cero valores arbitrarios.
- [ ] ¿Las fuentes son Cabinet Grotesk / Geist / JetBrains Mono? Cero otras fuentes.
- [ ] ¿Las animaciones tienen función? Cero decorativas.
- [ ] ¿Los radius son `var(--radius-*)`? Cero valores inventados.
