# Pattern: Hero Section

La sección hero es el primer bloque visible al cargar el sitio. Texto centrado, animado con Framer Motion, con badge eyebrow, heading en dos líneas y dos CTAs.

---

## Contenido real del sitio

```
[badge]
• Agencia de Automatización e IA

[heading]
Escalá tu negocio
sin aumentar tu carga operativa.

[body]
Transformamos tareas manuales y repetitivas en sistemas
autónomos inteligentes, permitiendo que tu equipo se
enfoque en estrategias de alto valor.

[CTAs]
[⚡ Automatizá ahora]   [Conocé el proceso]
```

---

## Estructura y estilos

### Wrapper
```
text-align:      center
padding:         96px 32px  (--space-24 --space-8)
display:         flex; flex-direction: column; align-items: center
```

### Badge eyebrow
```
display:         inline-flex; align-items: center; gap: 8px
padding:         4px 12px
background:      rgba(255,255,255,0.07)
border:          1px solid rgba(255,255,255,0.10)
border-radius:   full
font-size:       12px / semibold / #B8CAD9 / tracking-wide
margin-bottom:   32px

[dot] 6x6px · border-radius: full · background: #FFFFFF
```

### Heading
```
font-size:       60px  (--text-6xl)
font-weight:     800   (--font-extrabold)
letter-spacing:  -0.05em  (--tracking-tight)
line-height:     1.1
color:           #FFFFFF
max-width:       720px
margin-bottom:   24px
```

La segunda línea puede tener un tono más bajo usando `color: #B8CAD9` (text-secondary) para crear énfasis relativo sin necesitar color de acento.

### Body copy
```
font-size:       18px  (--text-lg)
color:           #61788C  (--color-text-muted)
line-height:     1.625  (--leading-relaxed)
max-width:       540px
margin-bottom:   40px
```

### CTAs
```
display:         flex; align-items: center; gap: 16px

CTA principal:   btn-primary xl  →  "Automatizá ahora"  (con ícono ⚡ izquierda)
CTA secundario:  btn-secondary xl  →  "Conocé el proceso"
```

---

## Animación (Framer Motion)

Los elementos entran con fade + slide from bottom con stagger:

```js
// Badge
initial={{ opacity: 0, y: 16 }}
animate={{ opacity: 1, y: 0 }}
transition={{ duration: 0.5, delay: 0 }}

// Heading
transition={{ duration: 0.5, delay: 0.1 }}

// Body
transition={{ duration: 0.5, delay: 0.2 }}

// CTAs
transition={{ duration: 0.5, delay: 0.4 }}
```

---

## Adaptaciones mobile

- Heading: reducir a `--text-4xl` (36px) o `--text-5xl` (48px)
- CTAs: stack vertical (`flex-col`) con botones full-width
- Padding vertical: reducir a `--space-16` (64px)
