# Botones

El CTA principal de Intux es el botón `primary` en tamaño `lg` o `xl`. Todos los botones usan Manrope `semibold` y `border-radius: --radius-lg` (12px).

---

## Variantes

### `btn-primary`
Botón de acción principal. Fondo blanco, texto oscuro. Se usa para los CTAs principales: *"Automatizá ahora"*, *"Enviar consulta"*.

```
background:    #FFFFFF
color:         #191E26 (--color-text-inverse)
hover bg:      #B8CAD9
hover:         translateY(-1px)
active:        translateY(0)
```

### `btn-secondary`
Botón alternativo / segundo CTA. Borde visible sobre fondo transparente.

```
background:    transparent
color:         #FFFFFF
border:        1px solid #3A3F4A
hover border:  #B8CAD9
hover bg:      rgba(255,255,255,0.04)
```

### `btn-muted`
Para acciones terciarias. Fondo ligeramente visible.

```
background:    rgba(255,255,255,0.07)
color:         #B8CAD9
border:        1px solid #2A2F3A
hover bg:      rgba(255,255,255,0.12)
hover color:   #FFFFFF
```

### `btn-ghost`
Sin fondo ni borde. Para acciones de menor jerarquía dentro de cards.

```
background:    transparent
color:         #B8CAD9
hover color:   #FFFFFF
hover bg:      rgba(255,255,255,0.06)
```

### `btn-danger`
Para acciones destructivas o de advertencia.

```
background:    rgba(248,113,113,0.15)
color:         #F87171
border:        1px solid rgba(248,113,113,0.25)
hover bg:      rgba(248,113,113,0.25)
```

---

## Tamaños

| Variante | Padding | Font size | Radius |
|---|---|---|---|
| `btn-xs` | `4px 12px` | `12px` | `8px` |
| `btn-sm` | `8px 16px` | `14px` | `12px` |
| `btn-md` | `12px 24px` | `14px` | `12px` |
| `btn-lg` | `16px 32px` | `16px` | `12px` |
| `btn-xl` | `20px 40px` | `18px` | `12px` |

---

## Estados

| Estado | Comportamiento |
|---|---|
| Default | Estilo base de la variante |
| Hover | Color/bg ligero, leve elevación |
| Active (pressed) | `translateY(0)` — vuelve al origen |
| Focus | Ring de accesibilidad (outline) |
| Disabled | `opacity: 0.4` · `cursor: not-allowed` · `pointer-events: none` |
| Loading | Spinner SM interno + texto "Enviando..." |

---

## Con íconos

- Ícono a la **izquierda** del texto: para acciones que inician algo (Automatizá ahora con ⚡)
- Ícono a la **derecha** del texto: para acciones de navegación (Conocé más con →)
- Botón **solo ícono**: padding cuadrado `--space-3`, sin texto visible

Tamaño de ícono recomendado: `16px` para sm/md/lg, `18px` para xl.

---

## CTAs del sitio

| CTA | Variante | Tamaño | Ubicación |
|---|---|---|---|
| "Automatizá ahora" | `primary` | `xl` | Hero, Navbar |
| "Enviar consulta" | `primary` | `xl` | Contact form |
| "Conocé el proceso" | `secondary` | `xl` | Hero (secundario) |
| "Ver más" dentro de card | `ghost` | `sm` | Card footer |
