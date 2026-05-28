# Badges

Etiquetas compactas para estado, categoría o indicadores. Siempre con `border-radius: full` y texto en `uppercase` o `sentence case` según el uso.

---

## Variantes

### `badge-default`
La más usada. Para etiquetas neutras y el eyebrow badge del hero.

```
background:    rgba(255,255,255,0.08)
color:         #B8CAD9
border:        1px solid #3A3F4A
```

### `badge-accent`
Para destacar categorías o info relevante.

```
background:    rgba(184,202,217,0.12)
color:         #B8CAD9
border:        1px solid rgba(184,202,217,0.20)
```

### `badge-success`
Para estados activos o completados.

```
background:    rgba(52,211,153,0.12)
color:         #34D399
border:        1px solid rgba(52,211,153,0.20)
```

### `badge-error`
Para estados de error o alertas críticas.

```
background:    rgba(248,113,113,0.12)
color:         #F87171
border:        1px solid rgba(248,113,113,0.20)
```

### `badge-warning`
Para estados pendientes o advertencias.

```
background:    rgba(251,191,36,0.12)
color:         #FBBF24
border:        1px solid rgba(251,191,36,0.20)
```

---

## Anatomía

```
[dot?] [texto]
```

- **Dot:** círculo de `6x6px` con `border-radius: full` y `background: currentColor`
- **Texto:** `12px` / `font-semibold` / `letter-spacing: 0.025em`
- **Padding:** `2px` vertical · `8px` horizontal
- **Gap entre dot y texto:** `4px`

---

## Usos en el sitio

| Badge | Variante | Ubicación |
|---|---|---|
| `• Agencia de Automatización e IA` | `default` con dot blanco | Hero eyebrow |
| `Paso 01` | `accent` | Card de proceso / auditoría |
| Estado activo de un proceso | `success` | Dashboards o listas |

---

## Regla de capitalización

- **Con dot:** usar sentence case — *"Agencia de IA"*
- **Sin dot, categoría:** usar sentence case — *"Automatización"*
- **Labels técnicos / overline:** usar UPPERCASE con tracking-wider — *"DESIGN SYSTEM"*
