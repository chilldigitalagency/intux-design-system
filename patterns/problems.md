# Pattern: Problems / Pain Points

Sección que presenta los problemas del cliente antes de mostrar los servicios. Usa un tono visual rojizo para generar tensión narrativa, contrastando con las feature cards positivas.

---

## Contenido real del sitio

### Problema 1 — Procesos Manuales Lentos
Tareas que se repiten todos los días y podrían resolverse solas con procesos automatizados.

### Problema 2 — Falta de Estandarización
Sin sistemas claros, cada empleado resuelve los problemas a su manera, creando inconsistencias y dificultando la escalabilidad.

### Problema 3 — Errores Operativos
Inconsistencias o pasos mal ejecutados generan retrabajo, costos ocultos y pérdida de oportunidades.

---

## Textos de contexto del sitio

> *"Perder tiempo en procesos manuales no solo es costoso, sino que frena el crecimiento real de tu empresa."*

> *"Automatizar no es solo ahorrar tiempo. Es evitar errores, delegar lo que no suma y tener el control real de tu operación."*

---

## Problem Card (especificación)

Ver [../components/cards.md](../components/cards.md) — variante **Problem Card**.

```
background:    rgba(248,113,113,0.05)
border:        1px solid rgba(248,113,113,0.15)
border-radius: 16px
padding:       24px

[dot]
  width/height: 8px
  border-radius: full
  background:   #F87171
  margin-bottom: 16px

título:   16px / semibold / #FFFFFF
desc:     14px / regular / #61788C / leading-relaxed
```

---

## Narrativa de la sección

La sección de problemas funciona como el **"antes"** del antes/después. Se coloca antes de la sección de servicios o del proceso para:

1. Validar al visitante — *"Intux entiende mi situación"*
2. Crear urgencia narrativa — los problemas se resuelven con los servicios que siguen
3. Aumentar la relevancia del CTA

**Flujo narrativo sugerido:**
```
Problems  →  Features/Servicios  →  Proceso  →  Contacto
```

---

## Grid layout

```
Desktop:   3 columnas · gap: 16px
Tablet:    2 columnas
Mobile:    1 columna
```

---

## Regla de diseño

No usar problem cards y feature cards en el mismo grid. Son intencionalmente opuestas: las problem cards usan rojo + bajo contraste para generar tensión; las feature cards usan el estilo neutro estándar para transmitir solución y confianza.
