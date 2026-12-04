# Progress Design System — Components & Keys Catalog (`keys.md`)

> **Source Figma File:** `7I7EYi1I6V0GYq32dmPysP`  
> **Rule:** Never draw ad-hoc buttons, chips, nav items, task cards, or timeline blocks from raw rectangles when a system component exists. Instantiate the verified component/component-set below and configure its variant & text properties!

---

## 1. Primary Components (`Progress 2.0` — Page `2:359`, Section `2208:474`, Kit `2209:393`)

| Component / Set Name | Node ID | Component Key (`c.key`) | Variant Axes & Values | Text Properties |
| :--- | :--- | :--- | :--- | :--- |
| `P2/Button` | `2209:431` | `5dfb47634cb4619433ae5d606183840e77caf8b8` | `Style`: `Primary`, `Secondary`, `Ghost`, `AI`<br>`State`: `Default`, `Hover`, `Disabled` | `Label` (`"Батырма"`) |
| `P2/Chip` | `2209:446` | `f31e2ba91edf9c2d9bff98e49e2ec7447772c284` | `State`: `Default`, `Hover`, `Active` | `Label` (`"Барлығы"`), `Count` (`"7"`) |
| `P2/EnergySelector` | `2209:518` | `f69d1e06263ddcbecb341f92d4c291db2fa00b6f` | `Level`: `Low`, `Medium`, `High` | — (3 segments + 3-bar meter) |
| `P2/NavItem` | `2209:530` | `1fd02bdbbd7f21de3804331fc0da160ade2e1f9e` | `State`: `Default`, `Hover`, `Active` | `Label` (`"Бүгін"`) |
| `P2/ThemeToggle` | `2209:549` | `e947038e9a4299c49318e2cdf305a7417fdec450` | `Mode`: `Light`, `Dark` | — (`sun` + `moon` 36×36) |
| `P2/TaskCard` | `2209:630` | `96aeb06673880980d07e8602daea8955335bf550` | `State`: `Default`, `Hover`, `Match`, `Done`, `Overdue` | `Title`, `Meta` |
| `P2/TimeBlock` | `2209:682` | `c42f61712d8f14791408793c0607447edb00f092` | `State`: `Default`, `Hover`, `Overdue`, `Moved`, `Free` | `Start`, `End`, `Title`, `Meta` |
| `P2/HabitFreezeCard` | `2210:523` | `5c14b819f52b2263e3bd5c66a1a5b038b8764f3c` | `State`: `Active`, `Frozen` | Title, status, streak pill, 7 day pills (`Дс–Жс`) |
| `P2/LifeBalance` | `2210:526` | `2341b6f711f3120fc593bd9dc5c0f497e735d233` | Single component | Header + score + 4 domain bars |
| `P2/DaySummary` | `2210:594` | `5016383c6dd098e2e0f9c0fe949c8cff4b1930ce` | `State`: `Expanded`, `Collapsed` | Header + completion rate + daily win input |
| `P2/EmptyState` | `2210:597` | `c2e99e420514664c117c0faf1f6f76edeee1eed5` | Single component | Sparkles icon badge + title + reset CTA |

### Variant-Level Keys (for `figma.importComponentByKeyAsync`)

- **`P2/Button`:**
  - `Style=Primary, State=Default`: `d882510403c420be177919fee5b7cc7c98255a54`
  - `Style=Secondary, State=Default`: `a99d1d4f7296271fd7240c69534af3390377b16b`
  - `Style=Ghost, State=Default`: `854a4f40fc1360e7ce61cb7812fa37f5da33208d`
  - `Style=AI, State=Default`: `dd184fbf5a35f579604fa4654c22cf76edc275de`
- **`P2/Chip`:** `Default`: `2e053966a1cef014d83c534cc620821b225848e3` · `Active`: `99ffceb5a048c4a9152fde7f8729174c4c9b25cc`
- **`P2/EnergySelector`:** `Low`: `8c613c54cba5713ad9f0b35056676c69586de442` · `Medium`: `227c6ef90a705a9a9bc070d56e907ad4e4981c8c` · `High`: `37379306e2b0b04507a011f5a64cc2b251f6af5e`
- **`P2/NavItem`:** `Default`: `74d75c4d2ca9d8a8ddc26bbf8f92011996f13afe` · `Active`: `7e0fe3afc1bde950073c6d17ab8c5f7f2b72c42c`
- **`P2/ThemeToggle`:** `Light`: `592cc4f50786aa74b2e2174e3feb4f8458ea2f22` · `Dark`: `f10b6d4c38426798b5f0bd7800992ef5321c11f7`
- **`P2/TaskCard`:** `Default`: `6005aaca1a83a6817a53df3fa1ac4e3b3a2bb543` · `Match`: `1f59beb3644679e43ae1ffc0835ec8eb122539ce` · `Done`: `6240f7315d579ab9f05d735d2eb114d505eb9e31` · `Overdue`: `84789c8cc181d7271da94b8110c5fd74328f6571`
- **`P2/TimeBlock`:** `Default`: `fefe591a9b098ec0b9e1782db45b2cc99c05292d` · `Overdue`: `fb1f3c71db50305fc8fc9e7d525a1165dae1850f` · `Moved`: `fd86e32054fa5b579279045e074861a7f243bbe2` · `Free`: `a865b0527dbba0a816b46a333ca7a0baddc83d26`
- **`P2/HabitFreezeCard`:** `Active`: `0b81d0e8dd79346989d03714bba2446ca55bb82d` · `Frozen`: `4eb10c6eb8738f702ae9db05d502d768774121ff`
- **`P2/DaySummary`:** `Expanded`: `8979720dbce90e0c5ed8fdaf02f09da8c6094304` · `Collapsed`: `796ca086e288a1c7cda1efcde547cc38102ba912`

---

## 2. Core v1 Foundation Components (Page `2:358` — `02 · Дизайн жүйесі · №6`, Frame `4:2`)

Use `Progress/Input` whenever building forms, modals, login/registration screens, or drawers:

| Component / Set Name | Node ID | Component Key (`c.key`) | Variant Axes & Values | Dimensions & Usage |
| :--- | :--- | :--- | :--- | :--- |
| `Progress/Input` | `4:57` | `b14fc3e0ce83ffc9cc19c3b16d929012b8819f37` | `State`: `Default`, `Focus`, `Error` | Form text field with label, 12px radius, focus border (`brand2`), and validation error state (`danger`) |
| `Progress/Button` | `4:44` | `f2fdc8108169c202604f3c13b14f979fa96a4422` | `Style`: `Primary`, `Secondary` · `State`: `Default`, `Hover`, `Disabled` | Legacy v1 button set (prefer `P2/Button` `2209:431` for new screens) |
| `Progress/TaskRow` | `4:71` | `d199e8dd8525f13921660dba9cc8dc32323d33bb` | `State`: `Default`, `Done` | Compact v1 task item (prefer `P2/TaskCard` `2209:630` when energy/overdue states matter) |
| `Progress/Habit` | `4:81` | `97f4f75a820a753ca1d5a527f42694a2444086c9` | `State`: `Default`, `Done` | Simple habit row (prefer `P2/HabitFreezeCard` when 7-day tracker & Streak Freeze are shown) |
| `Progress/NavItem` | `4:87` | `3c9585fffe26a1a3494cd34e45538a3010d5ead8` | `State`: `Default`, `Active` | Legacy v1 nav item (prefer `P2/NavItem` `2209:530`) |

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

---

## 5. Gamification Components (added in v1.1.0 — Kit `2209:393`)

| Component / Set Name | Node ID | Component Key | Variants | Text Properties |
| :--- | :--- | :--- | :--- | :--- |
| `P2/ShopItem` | `2236:425` | `50243d98a62e85bd8595671100cd7756717c94e9` | `State`: `Buy`, `Preview`, `Active` | `Title`, `Desc`, `BtnLabel` |
| `P2/AchievementBadge` | `2236:446` | `20f3aaef06e80aff50cafb24d37fc4ede44fdb0f` | `State`: `Unlocked`, `Progress` | `Title`, `Desc`, `Status` |

## 6. Reference Screens added in v1.1.0 (Page `2:359`, Section `2208:474`, x=6320)

- `2237:393` — Тіркелу және Кіру (Registration / Login, Dark)
- `2237:475` — Онбординг · Бағыт таңдау (Onboarding, Dark)
- `2237:555` — Оқу және Фокус-таймер (Courses + Pomodoro dial, Dark)
- `2238:455` — Дүкен · Монеталар және Live Preview (Shop, Dark)
- `2238:639` — Профиль және Жетістіктер (Profile + 6 Achievements, Dark)
