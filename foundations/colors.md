# Colores

La paleta se construye sobre una base navy oscuro sin colores de acento saturados. La jerarquía visual emerge de la diferencia entre capas de fondo, bordes y texto en una escala de azules-grises.

---

## Fondos

| Token | Hex | Uso |
|---|---|---|
| `--color-bg-primary` | `#191E26` | Fondo principal de la app |
| `--color-bg-secondary` | `#222832` | Cards, superficies elevadas |
| `--color-bg-tertiary` | `#1C222B` | Hover de cards y superficies |
| `--color-bg-light` | `#EAEFF5` | Modo claro / fondos alternativos |

**Relación entre capas:**
```
#191E26  ←  fondo base
#222832  ←  +1 elevación (cards)
#1C222B  ←  hover de cards (ligeramente más oscuro)
#3A3F4A  ←  bordes activos / hover
```

---

## Bordes

| Token | Hex | Uso |
|---|---|---|
| `--color-border` | `#2A2F3A` | Borde estándar de cards e inputs |
| `--color-border-strong` | `#3A3F4A` | Bordes en hover, divisores visibles |
| `--color-border-subtle` | `#222832` | Divisores muy sutiles |

---

## Texto

| Token | Hex | Uso |
|---|---|---|
| `--color-text-primary` | `#FFFFFF` | Títulos, labels principales |
| `--color-text-secondary` | `#B8CAD9` | Subtítulos, body copy |
| `--color-text-muted` | `#61788C` | Placeholders, meta-info, labels secundarios |
| `--color-text-inverse` | `#191E26` | Texto sobre fondos claros (btn-primary) |

**Jerarquía:**
```
#FFFFFF    ← nivel 1 — máximo contraste
#B8CAD9    ← nivel 2 — body, subheadings
#61788C    ← nivel 3 — muted, placeholders, caps labels
```

---

## Acento

| Token | Hex | Uso |
|---|---|---|
| `--color-accent` | `#61788C` | Bordes focus, highlights sutiles |
| `--color-accent-light` | `#B8CAD9` | Focus ring de inputs, badges accent |

> El acento de Intux no es un color brillante. Es el mismo azul-gris del texto secundario, lo que da coherencia y sobriedad a la paleta.

---

## Status

| Token | Hex | Uso |
|---|---|---|
| `--color-error` | `#F87171` | Errores, problem cards, destructivos |
| `--color-success` | `#34D399` | Estados ok, confirmaciones |
| `--color-warning` | `#FBBF24` | Advertencias, pendientes |
| `--color-info` | `#60A5FA` | Información neutral |

Los colores de status siempre se usan con fondo semitransparente al 12% y borde al 20–25%. Ejemplo para error:
```css
background: rgba(248, 113, 113, 0.12);
border: 1px solid rgba(248, 113, 113, 0.20);
color: #F87171;
```

---

## Superposiciones (Overlays)

Para elementos sobre el fondo oscuro sin un color definido:

| Uso | Valor |
|---|---|
| Hover muy sutil | `rgba(255,255,255,0.04)` |
| Hover leve | `rgba(255,255,255,0.06)` |
| Hover medio | `rgba(255,255,255,0.08)` |
| Elemento activo / badge | `rgba(255,255,255,0.10)` |
| Fondo badge eyebrow | `rgba(255,255,255,0.07)` |
| Fondo icon container | `rgba(255,255,255,0.06)` |
