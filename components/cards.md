# Cards

El componente de card es la unidad base de contenido en la UI de Intux. Todas las variantes comparten la misma estética oscura con borde sutil.

---

## Anatomía base

```
┌─────────────────────────────────┐
│  [header]                        │
│    título              [badge]   │
│    descripción                   │
│                                  │
│  [footer]                        │
│    meta                [acción]  │
└─────────────────────────────────┘
```

### Estilos base
```
background:      #222832  (--color-bg-secondary)
border:          1px solid #2A2F3A  (--color-border)
border-radius:   16px  (--radius-xl)
padding:         24px  (--space-6)
```

### Estado hover
```
border-color:    #3A3F4A  (--color-border-strong)
background:      #1C222B  (--color-bg-tertiary)
transition:      300ms ease
```

---

## Tamaños

| Variante | Padding | Radius |
|---|---|---|
| `card-sm` | `16px` | `12px` |
| `card` (base) | `24px` | `16px` |
| `card-lg` | `32px` | `20px` |

---

## Variantes por contenido

### Card estándar (con header + footer)
Estructura con título, descripción, badge opcional y footer con meta-info y acción secundaria.

```
[card-header]
  card-title:        16px / semibold / #FFFFFF
  card-description:  14px / regular / #61788C
  [badge opcional]

[card-footer]
  border-top:    1px solid #2A2F3A
  margin-top:    24px
  padding-top:   16px
  flex:          space-between
  texto meta:    14px / muted
  acción:        btn-ghost sm
```

### Feature Card
Card para sección de servicios. Con ícono en contenedor, título y descripción. Sin footer.

```
[feature-icon]
  width/height:  44px
  background:    rgba(255,255,255,0.06)
  border:        1px solid #3A3F4A
  border-radius: 12px
  margin-bottom: 16px

feature-title:   16px / semibold / #FFFFFF
feature-desc:    14px / regular / #61788C / leading-relaxed

hover:           border-color: #3A3F4A + translateY(-2px) spring
```

### Process Step Card
Card de proceso numerado. Layout horizontal con número a la izquierda.

```
display:         flex
gap:             16px

[process-number]
  width/height:  36px
  background:    rgba(255,255,255,0.06)
  border:        1px solid #3A3F4A
  border-radius: full
  font:          12px / bold / #61788C

process-title:   16px / semibold / #FFFFFF
process-desc:    14px / regular / #61788C
```

### Problem Card
Card con tono rojo para destacar pain points. Contrasta con las feature cards.

```
background:      rgba(248,113,113,0.05)
border:          1px solid rgba(248,113,113,0.15)
border-radius:   16px
padding:         24px

[problem-dot]
  width/height:  8px
  border-radius: full
  background:    #F87171
  margin-bottom: 16px

problem-title:   16px / semibold / #FFFFFF
problem-desc:    14px / regular / #61788C
```

---

## Reglas de uso

- **Máximo de contenido:** el título no debe superar 2 líneas en desktop
- **Sin sombra por defecto:** la separación del fondo la da el borde `#2A2F3A`
- **Grid recomendado:** 2 o 3 columnas en desktop, 1 columna en mobile
- **No mezclar** feature cards y problem cards en la misma fila — son conceptualmente opuestos
