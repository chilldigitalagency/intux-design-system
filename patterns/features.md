# Pattern: Features / Servicios

Grid de 3 cards que presenta los servicios principales de Intux. Cada card tiene ícono, título y descripción.

---

## Contenido real del sitio

### Servicio 1
**Automatización de tareas manuales y repetitivas**
Convertimos tareas manuales y repetitivas en flujos autónomos que funcionan 24/7 sin intervención humana.

### Servicio 2
**Integración de sistemas y fuentes de información**
Conectamos tus herramientas actuales para eliminar silos de información y centralizar tu operación.

### Servicio 3
**Tecnología que trabaja para vos, no al revés.**
En Intux desarrollamos soluciones a medida que permiten automatizar procesos, integrar herramientas y reducir la carga operativa diaria de tu equipo.

---

## Subtítulo de sección

> *"El objetivo es simple. Menos fricción operativa y mayor eficiencia en el funcionamiento del negocio."*

---

## Estructura de la sección

```
[section label]    ← 10px / bold / uppercase / #61788C
[section heading]  ← 30px / extrabold / #FFFFFF
[section desc]     ← 16px / #61788C

[grid 3 columnas]
  [feature-card]  [feature-card]  [feature-card]
```

---

## Feature Card (especificación)

Ver [../components/cards.md](../components/cards.md) — variante **Feature Card**.

```
Ícono:     44x44px · bg rgba(255,255,255,0.06) · border 1px #3A3F4A · radius 12px
Título:    16px / semibold / #FFFFFF
Desc:      14px / regular / #61788C / leading-relaxed
Hover:     border-color → #3A3F4A + translateY(-2px) spring
```

---

## Grid layout

```
Desktop:   3 columnas · gap: 16px
Tablet:    2 columnas
Mobile:    1 columna
```

---

## Íconos sugeridos (Lucide React)

| Servicio | Ícono Lucide |
|---|---|
| Automatización | `Zap` ⚡ |
| Integración | `Monitor` o `Layers` |
| IA / Tecnología | `Shield` o `Brain` |
