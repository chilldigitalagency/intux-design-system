# Inputs & Forms

Todos los campos de formulario siguen el mismo patrón oscuro: fondo `#1C222B`, borde `#3A3F4A` y focus ring en `#B8CAD9`.

---

## Anatomía de un campo

```
[label]       ← 14px / medium / #B8CAD9
[input]       ← campo principal
[hint]        ← 12px / regular / #61788C (opcional)
```

---

## Input base

```
background:      #1C222B  (--color-bg-tertiary)
border:          1px solid #3A3F4A  (--color-border-strong)
border-radius:   12px  (--radius-lg)
padding:         12px 16px  (--space-3 --space-4)
font:            14px / Manrope / #FFFFFF
placeholder:     #61788C

focus border:    #B8CAD9
focus shadow:    0 0 0 3px rgba(184,202,217,0.12)
transition:      150ms ease
```

---

## Tipos de campos

### Text input
```html
<label>Nombre *</label>
<input type="text" placeholder="Tu nombre completo" />
```

### Email input
```html
<label>Email *</label>
<input type="email" placeholder="tu@empresa.com" />
```

### Tel input
```html
<label>WhatsApp</label>
<input type="tel" placeholder="+54 11 1234-5678" />
```

### Select
```
cursor:          pointer
/* mismos estilos que input base */
```

Opciones del formulario de contacto:
- Automatización de procesos
- Integración de sistemas
- Consultoría de IA

### Textarea
```
resize:          vertical
min-height:      100px
/* mismos estilos que input base */
```

### Input con ícono
El ícono se posiciona `absolute` a la izquierda. El `padding-left` del input se amplía a `--space-10` (40px) para dejar espacio.

```
[wrapper] position: relative; display: flex; align-items: center;
  [icon]  position: absolute; left: 12px; color: #61788C;
  [input] padding-left: 40px;
```

---

## Label

```
font-size:   14px  (--text-sm)
font-weight: 500   (--font-medium)
color:       #B8CAD9  (--color-text-secondary)
```

**Campo requerido:** añadir asterisco `*` en color `#F87171`.

---

## Estados

| Estado | Estilo |
|---|---|
| Default | Borde `#3A3F4A` |
| Focus | Borde `#B8CAD9` + ring `rgba(184,202,217,0.12)` |
| Error | Borde `#F87171` + ring `rgba(248,113,113,0.12)` |
| Disabled | `opacity: 0.5` + `cursor: not-allowed` |
| Filled | Borde `#3A3F4A`, texto `#FFFFFF` |

---

## Hint / mensaje de ayuda

```
font-size:   12px  (--text-xs)
color:       #61788C  (--color-text-muted)
```

**En error:**
```
color:       #F87171  (--color-error)
```

---

## Grid de formulario

El formulario de contacto usa una grilla de **2 columnas** en desktop con gap de `--space-4` (16px). El textarea y el botón CTA ocupan el ancho completo (`grid-column: 1 / -1`).

```
[Nombre]     [Email    ]
[Empresa ]   [WhatsApp ]
[Mensaje — full width   ]
[Enviar consulta — full width, centered]
```

---

## Campos del formulario de contacto

| Campo | Tipo | Requerido |
|---|---|---|
| Nombre | text | Sí |
| Email | email | Sí |
| Empresa | text | No |
| WhatsApp | tel | No |
| ¿Cómo podemos ayudarte? | textarea | No |
