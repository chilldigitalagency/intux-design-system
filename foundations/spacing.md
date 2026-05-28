# Espaciado

Sistema basado en una unidad de **4px**. Todos los valores son múltiplos de esa base, lo que garantiza alineación visual consistente entre componentes.

---

## Escala

| Token | px | rem | Uso típico |
|---|---|---|---|
| `--space-0` | `0px` | `0` | Reset |
| `--space-1` | `4px` | `0.25rem` | Gaps mínimos, badges internos |
| `--space-2` | `8px` | `0.5rem` | Padding interno de badges, gaps de íconos |
| `--space-3` | `12px` | `0.75rem` | Padding de inputs pequeños, gaps de listas |
| `--space-4` | `16px` | `1rem` | Padding estándar de inputs, gaps de grid |
| `--space-5` | `20px` | `1.25rem` | Padding de botones XL |
| `--space-6` | `24px` | `1.5rem` | Padding de cards, gap entre elementos |
| `--space-8` | `32px` | `2rem` | Padding de canvas/secciones internas |
| `--space-10` | `40px` | `2.5rem` | Padding de botones XL |
| `--space-12` | `48px` | `3rem` | Padding de contenido principal |
| `--space-16` | `64px` | `4rem` | Separación entre secciones menores |
| `--space-20` | `80px` | `5rem` | Separación entre secciones |
| `--space-24` | `96px` | `6rem` | Sección hero, padding vertical |
| `--space-32` | `128px` | `8rem` | Separaciones máximas |

---

## Guía de uso por contexto

### Padding interno de componentes
| Componente | Padding |
|---|---|
| Badge | `2px` vertical · `--space-2` horizontal |
| Botón XS | `--space-1` vertical · `--space-3` horizontal |
| Botón SM | `--space-2` vertical · `--space-4` horizontal |
| Botón MD | `--space-3` vertical · `--space-6` horizontal |
| Botón LG | `--space-4` vertical · `--space-8` horizontal |
| Botón XL | `--space-5` vertical · `--space-10` horizontal |
| Input | `--space-3` vertical · `--space-4` horizontal |
| Card base | `--space-6` (24px) en todos los lados |
| Card LG | `--space-8` (32px) en todos los lados |

### Gaps entre elementos
| Contexto | Gap |
|---|---|
| Íconos + texto | `--space-2` (8px) |
| Botones en fila | `--space-3` (12px) |
| Items de lista / form | `--space-4` (16px) |
| Cards en grid | `--space-4` (16px) |
| Secciones internas | `--space-6` (24px) |

### Separación entre secciones de página
| Contexto | Padding |
|---|---|
| Sección estándar | `--space-16` (64px) vertical |
| Hero | `--space-24` (96px) vertical |

---

## Navbar
- Altura fija: `64px`
- Padding horizontal: `--space-8` (32px)
