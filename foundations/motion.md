# Motion

El sitio usa **Framer Motion** para animaciones. Las convenciones de timing y easing se deben respetar también en implementaciones CSS puras para mantener coherencia.

---

## Duraciones

| Token | Valor | Uso |
|---|---|---|
| `--duration-fast` | `150ms` | Hover states, color transitions, micro-interactions |
| `--duration-base` | `300ms` | Transiciones estándar (el valor por defecto del sitio) |
| `--duration-slow` | `500ms` | Animaciones de entrada de secciones |
| `--duration-slower` | `700ms` | Animaciones complejas, staggered reveals |

> **Nota del sitio:** El CSS global define `transition-duration: 300ms` para `background-color, border-color, color, fill, stroke` en todos los elementos (`*`).

---

## Easing Curves

| Token | Valor | Uso |
|---|---|---|
| `--ease-default` | `cubic-bezier(0.4, 0, 0.2, 1)` | Todo por defecto — suave entrada y salida |
| `--ease-in` | `cubic-bezier(0.4, 0, 1, 1)` | Elementos que salen / desaparecen |
| `--ease-out` | `cubic-bezier(0, 0, 0.2, 1)` | Elementos que entran / aparecen |
| `--ease-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Botones hover (translateY), cards, micro-bounces |

---

## Propiedades que se animan

### Todos los elementos (global)
```
transition-property: background-color, border-color, color, fill, stroke;
transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
transition-duration: 300ms;
```

### Botones (hover)
```
transition: all 300ms cubic-bezier(0.4, 0, 0.2, 1);
/* btn-primary hover */
transform: translateY(-1px);
/* btn-primary active */
transform: translateY(0);
```

### Cards (hover con spring)
```
transition: border-color 300ms ease,
            transform 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
/* hover */
transform: translateY(-2px);
```

### Inputs (focus)
```
transition: border-color 150ms ease,
            box-shadow 150ms ease;
```

### Nav links
```
transition: color 150ms ease;
```

---

## Framer Motion — Configuración base

El sitio usa `framer-motion` con componentes `motion.*` y `whileInView` para revelar secciones al hacer scroll. Los delays se escalonan entre elementos relacionados (ej. `delay: 0.1`, `delay: 0.2`, `delay: 0.4`).

```js
// Patrón de entrada estándar
initial={{ opacity: 0, y: 20 }}
animate={{ opacity: 1, y: 0 }}
transition={{ duration: 0.5, ease: [0, 0, 0.2, 1] }}

// Con stagger
transition={{ duration: 0.5, delay: 0.2 }}
```
