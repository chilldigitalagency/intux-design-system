# Tipografía

Intux usa **Manrope** como única familia tipográfica — tanto para headings como para body copy y labels. Es una fuente geométrica sans-serif con excelente legibilidad en pantalla y buena gama de pesos.

**Google Fonts:** `https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap`

---

## Familia

| Token | Valor |
|---|---|
| `--font-sans` | `'Manrope', sans-serif` |

---

## Pesos disponibles

| Token | Valor | Uso principal |
|---|---|---|
| `--font-regular` | `400` | Body copy, descripciones |
| `--font-medium` | `500` | Nav links, body relevante |
| `--font-semibold` | `600` | Labels, card titles, buttons |
| `--font-bold` | `700` | Headings medianos, sección títulos |
| `--font-extrabold` | `800` | Hero headings, display |

---

## Escala de tamaños

| Token | rem | px | Uso típico |
|---|---|---|---|
| `--text-xs` | `0.75rem` | `12px` | Labels, captions, overlines, badges |
| `--text-sm` | `0.875rem` | `14px` | Body small, nav links, hints |
| `--text-base` | `1rem` | `16px` | Body principal, card titles |
| `--text-lg` | `1.125rem` | `18px` | Body largo, subtítulos |
| `--text-xl` | `1.25rem` | `20px` | Subheadings |
| `--text-2xl` | `1.5rem` | `24px` | Section headings pequeños |
| `--text-3xl` | `1.875rem` | `30px` | Section headings estándar |
| `--text-4xl` | `2.25rem` | `36px` | Headings grandes |
| `--text-5xl` | `3rem` | `48px` | Headings XL |
| `--text-6xl` | `3.75rem` | `60px` | Hero heading principal |
| `--text-7xl` | `4.5rem` | `72px` | Display / hero máximo |

---

## Line Height

| Token | Valor | Uso |
|---|---|---|
| `--leading-tight` | `1.25` | Headings grandes (4xl+) |
| `--leading-snug` | `1.375` | Headings medianos, card titles |
| `--leading-normal` | `1.5` | Body estándar |
| `--leading-relaxed` | `1.625` | Descripciones largas, body secundario |

---

## Letter Spacing

| Token | Valor | Uso |
|---|---|---|
| `--tracking-tight` | `-0.05em` | Headings grandes (reduce espaciado) |
| `--tracking-normal` | `0em` | Body estándar |
| `--tracking-wide` | `0.025em` | Labels, badges |
| `--tracking-wider` | `0.05em` | Overlines, table headers |
| `--tracking-widest` | `0.1em` | Nav group labels, UPPERCASE caps |

---

## Combinaciones de uso

### Hero Heading
```
font-size:    --text-6xl (60px)
font-weight:  --font-extrabold (800)
letter-spacing: --tracking-tight (-0.05em)
line-height:  1.1
color:        --color-text-primary (#FFFFFF)
```

### Section Title
```
font-size:    --text-3xl (30px)
font-weight:  --font-extrabold (800)
letter-spacing: --tracking-tight
line-height:  --leading-tight (1.25)
color:        --color-text-primary
```

### Card Title
```
font-size:    --text-base (16px)
font-weight:  --font-semibold (600)
line-height:  --leading-snug (1.375)
color:        --color-text-primary
```

### Body / Descripción
```
font-size:    --text-sm o --text-base
font-weight:  --font-regular (400)
line-height:  --leading-relaxed (1.625)
color:        --color-text-muted (#61788C)
```

### Label / Overline
```
font-size:    --text-xs (12px)
font-weight:  --font-bold (700)
letter-spacing: --tracking-widest (0.1em)
text-transform: uppercase
color:        --color-text-muted
```

### Nav Link
```
font-size:    --text-sm (14px)
font-weight:  --font-medium (500)
color:        --color-text-muted  ←  default
color:        --color-text-primary ← hover/active
```

### Button
```
font-size:    --text-sm (14px) para sm/md
font-size:    --text-base (16px) para lg
font-weight:  --font-semibold (600)
```
