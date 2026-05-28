# Pattern: Proceso

Sección que explica el método de trabajo de Intux en 3 pasos numerados. Layout vertical de cards con número + texto.

---

## Contenido real del sitio

### Paso 01 — Auditoría y Diagnóstico
Analizamos tu operación para identificar los procesos que más tiempo consumen y tienen mayor impacto al ser automatizados.

### Paso 02 — Implementación a Medida
Diseñamos y conectamos soluciones de IA y automatizaciones personalizadas, integrándolas con tus herramientas actuales sin interrumpir tu operación diaria.

### Paso 03 — Optimización y Soporte
Monitoreamos el rendimiento, ajustamos según los resultados y te damos soporte continuo para escalar.

---

## Encabezado de sección

**Título:** *"Un enfoque metódico para resultados predecibles."*

---

## Estructura

```
[section heading]  →  "Un enfoque metódico para resultados predecibles."

[columna vertical]
  [process-step]   01
  [process-step]   02
  [process-step]   03
```

---

## Process Step (especificación)

Ver [../components/cards.md](../components/cards.md) — variante **Process Step Card**.

```
Layout:    flex horizontal · gap: 16px

[número]
  36x36px · border-radius: full
  bg: rgba(255,255,255,0.06) · border: 1px #3A3F4A
  font: 12px / bold / #61788C

[contenido]
  título:  16px / semibold / #FFFFFF
  desc:    14px / regular / #61788C / leading-relaxed
```

---

## Espaciado entre steps

```
gap entre steps:   12px  (--space-3)
```

---

## Variante con línea conectora

Para versiones más visuales se puede agregar una línea vertical entre los números de proceso:

```
/* Línea que conecta los números */
position: absolute;
left: 17px; (centro del número de 36px)
top: 36px;  (debajo del primer número)
width: 1px;
height: calc(100% - 36px);
background: linear-gradient(to bottom, #3A3F4A, transparent);
```
