# Sombras

Sistema de sombras oscuras diseñado para fondos dark. Las sombras refuerzan la elevación sin romper la paleta de colores.

---

## Escala

| Token | Valor CSS | Uso |
|---|---|---|
| `--shadow-sm` | `0 1px 2px 0 rgba(0,0,0,0.30)` | Elementos muy pegados al fondo |
| `--shadow-base` | `0 2px 8px 0 rgba(0,0,0,0.40)` | Cards con elevación leve |
| `--shadow-md` | `0 4px 16px 0 rgba(0,0,0,0.50)` | Dropdowns, tooltips |
| `--shadow-lg` | `0 8px 32px 0 rgba(0,0,0,0.60)` | Toasts, popovers |
| `--shadow-xl` | `0 16px 48px 0 rgba(0,0,0,0.70)` | Modals, overlays flotantes |

---

## Criterio de uso

En la paleta dark de Intux, las sombras **rara vez son visibles por sí solas** — el contraste entre `#191E26` y `#222832` ya crea separación. Las sombras se usan principalmente en:

- **Elementos flotantes** que rompen el flujo: toasts, modals, dropdowns
- **Hover de cards** para intensificar el efecto de elevación
- **Navbar** al hacer scroll para marcar que es sticky

Las cards base generalmente no necesitan sombra — su separación viene del `border: 1px solid --color-border`.

---

## Sombra como alternativa a la opacidad de borde

Para toasts y elementos que aparecen sobre contenido, combinar sombra con borde semitransparente:
```
box-shadow: 0 8px 32px 0 rgba(0,0,0,0.60);
border: 1px solid #3A3F4A;
```
