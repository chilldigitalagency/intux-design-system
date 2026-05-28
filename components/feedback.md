# Feedback

Componentes para comunicar resultados de acciones al usuario: toasts, spinners y toggles.

---

## Toasts

Aparecen en la esquina de la pantalla para confirmar o reportar errores de acciones asíncronas (ej: envío del formulario).

### Anatomía
```
[ícono]  [título]
         [descripción]
```

### Estilos base
```
display:         flex; align-items: flex-start; gap: 12px
padding:         16px 20px  (--space-4 --space-5)
background:      #222832
border:          1px solid #3A3F4A
border-radius:   16px  (--radius-xl)
box-shadow:      var(--shadow-lg)
max-width:       360px
```

### Toast de éxito
```
border-color:    rgba(52,211,153,0.25)
ícono:           checkmark en #34D399
título:          "Consulta enviada"
cuerpo:          "Un especialista se pondrá en contacto con vos pronto."
```

### Toast de error
```
border-color:    rgba(248,113,113,0.25)
ícono:           círculo con exclamación en #F87171
título:          "Error al enviar"
cuerpo:          "Hubo un error al enviar la consulta. Por favor, intentá de nuevo."
```

### Tipografía dentro del toast
```
título:   14px / semibold / #FFFFFF
cuerpo:   12px / regular / #61788C / leading-relaxed
ícono:    20x20px
```

---

## Spinner

Indicador de carga circular. Se usa dentro de botones y como loader de página.

```
width/height:    20px (base) · 14px (sm) · 28px (lg)
border:          2px solid rgba(255,255,255,0.2)
border-top:      2px solid #FFFFFF
border-radius:   full
animation:       spin 0.7s linear infinite
```

### Spinner dentro de botón
```
/* El borde top toma el color del texto del botón */
/* En btn-primary: border-top-color: #191E26 */
/* En btn-secondary: border-top-color: #FFFFFF */
border-color:    rgba(del-color-del-texto, 0.2)
border-top-color: color-del-texto
```

Texto sugerido durante carga: `"Enviando..."` (no desaparece el label, se reemplaza).

---

## Toggle

Switch binario para activar/desactivar opciones.

```
width:           44px
height:          24px

[track]
  background default:   #3A3F4A
  background checked:   #B8CAD9
  border-radius:        full
  transition:           300ms ease

[thumb]
  width/height:         18px
  background:           #FFFFFF
  border-radius:        full
  top/left offset:      3px
  translate on checked: translateX(20px)
  transition:           300ms spring
```

---

## Mensajes del sistema (del sitio)

| Situación | Mensaje |
|---|---|
| Formulario enviado | *"Gracias por tu interés. Hemos recibido tus datos y un especialista se pondrá en contacto con vos a la brevedad."* |
| Error al enviar | *"Hubo un error al enviar la consulta. Por favor, intentá de nuevo."* |
