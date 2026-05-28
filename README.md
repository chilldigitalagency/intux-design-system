# Intux Solutions — Design System

**Versión:** 1.0.0  
**Fuente:** [intux.solutions](https://www.intux.solutions)  
**Fecha:** Mayo 2026

---

## ¿Qué es esto?

Este repositorio documenta el sistema de diseño de Intux Solutions — Agencia de Automatización e IA. Contiene todos los tokens de diseño, guías de componentes y patrones de interfaz extraídos del sitio oficial.

**Principio de diseño:** Dark-first. La interfaz parte de un fondo navy oscuro (`#191E26`) y construye jerarquía visual a través de capas de grises azulados, sin necesidad de un color de acento saturado.

---

## Estructura

```
design-system/
│
├── foundations/
│   ├── colors.md           Paleta de colores y tokens
│   ├── typography.md       Familia, escala y pesos tipográficos
│   ├── spacing.md          Sistema de espaciado (4px base)
│   ├── border-radius.md    Escala de radios
│   ├── shadows.md          Sistema de sombras
│   └── motion.md           Duraciones y easing curves
│
├── components/
│   ├── buttons.md          Variantes, tamaños y estados
│   ├── badges.md           Etiquetas de estado y categoría
│   ├── cards.md            Cards base, feature y process
│   ├── inputs.md           Campos, select, textarea y estados
│   ├── navigation.md       Navbar y links de navegación
│   └── feedback.md         Toasts, spinners, toggles
│
├── patterns/
│   ├── hero.md             Sección hero principal
│   ├── features.md         Grid de servicios/features
│   ├── process.md          Steps de proceso (3 etapas)
│   ├── problems.md         Cards de problemas del cliente
│   └── contact.md          Formulario de conversión final
│
└── tokens/
    ├── tokens.json         Todos los tokens en JSON (Style Dictionary)
    └── tokens.css          CSS custom properties listas para usar
```

---

## Resumen rápido

| Atributo | Valor |
|---|---|
| Tipografía | Manrope (Google Fonts) |
| Pesos | 400 · 500 · 600 · 700 · 800 |
| Color base | `#191E26` |
| Color card | `#222832` |
| Color borde | `#2A2F3A` |
| Texto primario | `#FFFFFF` |
| Texto secundario | `#B8CAD9` |
| Texto muted | `#61788C` |
| Modo | Dark-first |
| Animaciones | Framer Motion (300ms default) |
| Base espaciado | 4px |

---

## Identidad de marca

**Nombre:** Intux Solutions  
**Tagline:** *"Agencia de Automatización e IA"*  
**Propuesta de valor:** Escalá tu negocio sin aumentar tu carga operativa.  
**Descripción:** Transformamos tareas manuales y repetitivas en sistemas autónomos inteligentes, permitiendo que tu equipo se enfoque en estrategias de alto valor.

**Navegación principal:** Inicio · Proceso · Contacto  
**CTAs principales:** "Automatizá ahora" · "Enviar consulta"
