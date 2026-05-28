# Pattern: Formulario de Contacto

Sección final de conversión. Título fuerte + subtítulo + formulario 2 columnas + CTA. Fondo oscuro base (`#191E26`) para separarse visualmente de las secciones con cards.

---

## Contenido real del sitio

**Título:**
> *"Dejá atrás la gestión manual y escalá."*

**Subtítulo:**
> *"Completá el formulario y trabajemos juntos en el crecimiento de tu negocio."*

**Mensaje de éxito:**
> *"Gracias por tu interés. Hemos recibido tus datos y un especialista se pondrá en contacto con vos a la brevedad."*

**Mensaje de error:**
> *"Hubo un error al enviar la consulta. Por favor, intentá de nuevo."*

---

## Estructura

```
[encabezado centrado]
  heading:   "Dejá atrás la gestión manual y escalá."
  body:      "Completá el formulario..."

[formulario]
  [Nombre *]      [Email *      ]
  [Empresa ]      [WhatsApp     ]
  [¿Cómo podemos ayudarte? — full width]
  [Enviar consulta — full width, centered]
```

---

## Estilos del encabezado

```
max-width:     560px
text-align:    center
margin-bottom: 40px

heading:
  font-size:   36px  (--text-4xl)
  font-weight: 800
  tracking:    --tracking-tight
  line-height: --leading-tight
  color:       #FFFFFF

body:
  margin-top:  16px
  font-size:   16px
  color:       #61788C
  line-height: --leading-relaxed
```

---

## Formulario

Ver campos completos en [../components/inputs.md](../components/inputs.md).

```
display:               grid
grid-template-columns: repeat(2, 1fr)
gap:                   16px

/* Textarea y botón: full width */
.textarea, .cta { grid-column: 1 / -1; }
```

---

## CTA del formulario

```
variante:    btn-primary
tamaño:      btn-xl
texto:       "Enviar consulta"
ícono:       send icon (izquierda)
margin-top:  24px
display:     block; margin: 0 auto; (centrado)
```

---

## Estado de carga

Al enviar el formulario, el botón se reemplaza por:
```
[spinner sm]  "Enviando..."
disabled:     true
```

---

## Fondo de la sección

Esta sección usa `#191E26` (el fondo base) en lugar del card background `#222832`. Esto crea un espacio de "respiro" visual al final del contenido y da protagonismo al formulario sin elementos que compitan.
