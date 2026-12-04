# Progress Design System — Components & Keys Catalog (`keys.md`)

> **Source Figma File:** `7I7EYi1I6V0GYq32dmPysP`  
> **Rule:** Never draw ad-hoc buttons, chips, nav items, task cards, or timeline blocks from raw rectangles when a system component exists. Instantiate the verified component/component-set below and configure its variant & text properties!

---

## 1. Primary Components (`Progress 2.0` — Page `2:359`, Section `2208:474`, Kit `2209:393`)

| Component / Set Name | Node ID | Type | Variant Axes & Values | Text Properties | Dimensions & Layout |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `P2/Button` | `2209:431` | `COMPONENT_SET` | `Style`: `Primary`, `Secondary`, `Ghost`, `AI`<br>`State`: `Default`, `Hover`, `Disabled` | `Label` (default: `"Батырма"`) | Horizontal Auto Layout, `gap: 8`, `padding: 12×24`, `radius: 12` |
| `P2/Chip` | `2209:446` | `COMPONENT_SET` | `State`: `Default`, `Hover`, `Active` | `Label` (`"Барлығы"`), `Count` (`"7"`) | Horizontal Auto Layout, `gap: 8`, `padding: 8×12`, `radius: 20` (pill) |
| `P2/EnergySelector` | `2209:518` | `COMPONENT_SET` | `Level`: `Low`, `Medium`, `High` | — (3 segments: `Төмен` / `Орташа` / `Жоғары` + 3-bar icon) | Horizontal Auto Layout, `gap: 4`, `padding: 4`, `radius: 12`, `stroke: line` |
| `P2/NavItem` | `2209:530` | `COMPONENT_SET` | `State`: `Default`, `Hover`, `Active` | `Label` (`"Бүгін"`) | Horizontal Auto Layout, `w: 192` (`FILL` in sidebar), `h: 44`, `gap: 12`, `padding: 0×16`, `radius: 12` |
| `P2/ThemeToggle` | `2209:549` | `COMPONENT_SET` | `Mode`: `Light`, `Dark` | — (`sun` + `moon` 36×36 segments) | Horizontal Auto Layout, `gap: 4`, `padding: 4`, `radius: 12` |
| `P2/TaskCard` | `2209:630` | `COMPONENT_SET` | `State`: `Default`, `Hover`, `Match`, `Done`, `Overdue` | `Title` (`"Ағылшын тілінен сабақ"`), `Meta` (`"Оқу · 19:00 · 30 мин"`) | Horizontal Auto Layout, `w: 640` (`FILL` in column), `gap: 12`, `padding: 16`, `radius: 12` |
| `P2/TimeBlock` | `2209:682` | `COMPONENT_SET` | `State`: `Default`, `Hover`, `Overdue`, `Moved`, `Free` | `Start` (`"09:00"`), `End` (`"10:00"`), `Title` (`"Терең жұмыс"`), `Meta` (`"60 мин"`) | Horizontal Auto Layout, `w: 400` (`FILL` in timeline card), `gap: 12`, inner block `radius: 12` |
| `P2/HabitFreezeCard` | *(in `2209:393`)* | `COMPONENT_SET` | `State`: `Active`, `Frozen` | Title, status subtitle, streak pill, 7 day pills (`Дс–Жс`), freeze footer | Vertical Auto Layout, `w: 380` (`FILL`), `gap: 12`, `padding: 20`, `radius: 16` |
| `P2/LifeBalance` | *(in `2209:393`)* | `COMPONENT` | Single component | Header + score pill + 4 domain progress bars (`Оқу / Жұмыс`, `Денсаулық`, `Жеке өсу`, `Сана / Ой`) | Vertical Auto Layout, `w: 380`, `gap: 16`, `padding: 24`, `radius: 20` |
| `P2/DaySummary` | *(in `2209:393`)* | `COMPONENT_SET` | `State`: `Expanded`, `Collapsed` | Header + completion rate + daily win input & save button | Vertical Auto Layout, `w: 720` (`FILL`), `gap: 16`, `padding: 24`, `radius: 20` |
| `P2/EmptyState` | *(in `2209:393`)* | `COMPONENT` | Single component | Sparkles icon badge + title + helper text + secondary reset CTA | Vertical Auto Layout, `w: 520` (`FILL`), `gap: 12`, `padding: 32`, `radius: 20`, dashed `line` stroke |

---

## 2. Core v1 Foundation Components (Page `2:358` — `02 · Дизайн жүйесі · №6`, Frame `4:2`)

Use `Progress/Input` whenever building forms, modals, login/registration screens, or drawers:

| Component / Set Name | Node ID | Type | Variant Axes & Values | Dimensions & Usage |
| :--- | :--- | :--- | :--- | :--- |
| `Progress/Input` | `4:57` | `COMPONENT_SET` | `State`: `Default`, `Focus`, `Error` | Form text field with label, 12px radius, focus border (`brand2`), and validation error state (`danger`) |
| `Progress/Button` | `4:44` | `COMPONENT_SET` | `Style`: `Primary`, `Secondary` · `State`: `Default`, `Hover`, `Disabled` | Legacy v1 button set (prefer `P2/Button` `2209:431` for new screens) |
| `Progress/TaskRow` | `4:71` | `COMPONENT_SET` | `State`: `Default`, `Done` | Compact v1 task item (prefer `P2/TaskCard` `2209:630` when energy/overdue states matter) |
| `Progress/Habit` | `4:81` | `COMPONENT_SET` | `State`: `Default`, `Done` | Simple habit row (prefer `P2/HabitFreezeCard` when 7-day tracker & Streak Freeze are shown) |
| `Progress/NavItem` | `4:87` | `COMPONENT_SET` | `State`: `Default`, `Active` | Legacy v1 nav item (prefer `P2/NavItem` `2209:530`) |

---

## 3. Canonical Instantiation Pattern (`use_figma` Plugin API)

### Same-File Instantiation (inside `7I7EYi1I6V0GYq32dmPysP`)

```js
// 1. Switch to page 2:359 where UI Kit 2.0 lives (or resolve by ID)
const page = await figma.getNodeByIdAsync('2:359');
await figma.setCurrentPageAsync(page);

// 2. Resolve ComponentSet by exact Node ID (or name inside 2209:393)
const taskCardSet = await figma.getNodeByIdAsync('2209:630'); // P2/TaskCard

// 3. Helper to pick variant and apply text properties cleanly
function instantiate(set, variantProps, textProps = {}) {
  const variant = set.children.find(c =>
    Object.entries(variantProps).every(([k, v]) => c.name.split(', ').includes(`${k}=${v}`))
  ) || set.defaultVariant;

  const inst = variant.createInstance();
  const defs = set.componentPropertyDefinitions;
  const patch = {};
  for (const [propName, val] of Object.entries(textProps)) {
    const defKey = Object.keys(defs).find(k => k.split('#')[0] === propName);
    if (defKey) patch[defKey] = val;
  }
  if (Object.keys(patch).length > 0) inst.setProperties(patch);
  return inst;
}

// Example: Create an energy-matched TaskCard instance and make it FILL its column
const card = instantiate(
  taskCardSet,
  { State: 'Match' },
  { Title: 'Ағылшын тілі · B1 модулі', Meta: 'Оқу · 18:30 · 25 мин' }
);
tasksColumn.appendChild(card);
card.layoutSizingHorizontal = 'FILL';
```

### Cross-File Library Import (when library is published to a Team/Edu plan)

If working in a separate Figma file where `Progress` is enabled as a published library, discover keys via `search_design_system` (or read `c.key` from the library file) and import with:

```js
const comp = await figma.importComponentByKeyAsync(COMPONENT_KEY);
const instance = comp.createInstance();
```

**Never call `instance.detachInstance()`** — all customization must happen through variant selection, component properties, Auto Layout `FILL` sizing, or semantic variable mode switching.

---

## 4. Reference Screens in Figma (Ground-Truth Examples)

Inspect these existing screens on Page `2:359` (`Section 2208:474`) before composing a new screen:
- `2211:393` — `P2 · Desktop · Бүгін (Жарық)` (`1440×1024`, 2-column layout)
- `2211:668` — `P2 · Desktop · Бүгін (Қараңғы)` (`1440×1024`, Dark mode)
- `2211:943` — `P2 · Desktop · ЖИ Қайта теңгеру · Нәтиже` (`1440×1024`, AI Rebalance state)
- `P2 · Desktop · Мақсаттар және Өмір теңгерімі` (`1440×1024`)
- `P2 · Desktop · Әдеттер · Серияны қорғау` (`1440×1024`)
- `P2 · Desktop · Модаль · Жаңа мақсат` (`560px` centered modal over `1440×1024`)
- `P2 · Desktop · Панель · Уақыт блогын өңдеу` (`420px` right drawer)
- `P2 · Desktop · Бос күй (Empty State)` (`1440×1024`)
- `P2 · Mobile · Бүгін (Жарық / Қараңғы)` (`390×844`, mobile bottom nav)
