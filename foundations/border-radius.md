# Border Radius

Escala progresiva de radios. Los componentes principales de Intux usan `--radius-xl` (16px) como radio estándar de cards y contenedores.

---

## Escala

| Token | px | Uso principal |
|---|---|---|
| `--radius-none` | `0px` | Sin radio (tablas, divisores) |
| `--radius-sm` | `4px` | Elementos muy pequeños, spacing bars |
| `--radius-base` | `8px` | Botones XS, íconos pequeños, code blocks |
| `--radius-md` | `10px` | Inputs, selects, textareas |
| `--radius-lg` | `12px` | Botones estándar (sm/md/lg), icon containers |
| `--radius-xl` | `16px` | **Cards principales**, canvas, panels |
| `--radius-2xl` | `20px` | Cards grandes (card-lg) |
| `--radius-full` | `9999px` | Badges, avatares, toggles, dots |

---

## Por componente

| Componente | Radio |
|---|---|
| Badge | `--radius-full` |
| Avatar | `--radius-full` |
| Toggle | `--radius-full` |
| Dot / indicator | `--radius-full` |
| Botón XS | `--radius-base` (8px) |
| Botón SM · MD · LG · XL | `--radius-lg` (12px) |
| Input / Select / Textarea | `--radius-lg` (12px) |
| Card base | `--radius-xl` (16px) |
| Card LG | `--radius-2xl` (20px) |
| Toast | `--radius-xl` (16px) |
| Navbar | sin radio (full-width) |
| Icon container (feature) | `--radius-lg` (12px) |

---

## Criterio de decisión

- **full** → elementos circulares o que representen "estado" (badges, dots, avatares)
- **lg/xl** → contenedores y superficies — el lenguaje de Intux es redondeado pero no excesivo
- **base/md** → inputs y controles de formulario, más alineados al control visual
- **none** → solo para divisores y elementos que forman parte del layout sin forma propia
