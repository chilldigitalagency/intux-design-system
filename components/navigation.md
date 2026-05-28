# Navegación

La navegación de Intux es una sola barra horizontal (Navbar) con estructura de 3 zonas: logo · links · CTA.

---

## Navbar

```
height:          64px
background:      #191E26  (--color-bg-primary)
border-bottom:   1px solid #2A2F3A
padding:         0 32px  (--space-8)
position:        sticky top: 0
z-index:         20
```

### Estructura interna
```
[Logo + nombre]  ←  izquierda
[Inicio · Proceso · Contacto]  ←  centro (absolute centering)
[Automatizá ahora]  ←  derecha
```

---

## Logo

El logo se compone de un icono (cuadrado `32px`, fondo blanco, `border-radius: 8px`, ícono de rayo en negro) + nombre "Intux Solutions" en `14px / bold`.

---

## Nav Links

```
font-size:       14px  (--text-sm)
font-weight:     500   (--font-medium)
color default:   #61788C  (--color-text-muted)
color hover:     #FFFFFF  (--color-text-primary)
color active:    #FFFFFF
transition:      150ms ease
```

No hay underlines ni fondos en los links. La diferenciación activa/inactiva se hace solo con color.

### Links del sitio
1. **Inicio** — scroll a hero / top
2. **Proceso** — scroll a sección de proceso (3 pasos)
3. **Contacto** — scroll a formulario de contacto

---

## CTA en Navbar

```
variante:   btn-primary
tamaño:     btn-sm
texto:      "Automatizá ahora"
```

---

## Comportamiento scroll

El navbar es `sticky`. Al hacer scroll, el `border-bottom` y el fondo oscuro crean separación visual sin necesidad de sombra. Opcionalmente se puede agregar `box-shadow: var(--shadow-sm)` al hacer scroll.

---

## Mobile

En mobile la barra de navegación central se oculta. Se reemplaza por un menú hamburguesa (no documentado en el sitio actual) o se mantiene solo el logo y el CTA.

---

## Sidebar (Design System)

El design system documenta también un patrón de sidebar para herramientas y dashboards:

```
width:           240px
background:      #222832
border-right:    1px solid #2A2F3A
position:        sticky; height: 100vh; overflow-y: auto
padding:         24px 0
```

### Nav groups en sidebar
```
[group label]    10px / bold / #61788C / uppercase / tracking-widest
[nav link]       14px / medium / #61788C
[nav link hover] 14px / medium / #FFFFFF + border-left: 2px solid #FFFFFF
```
