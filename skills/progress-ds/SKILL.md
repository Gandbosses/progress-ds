---
name: progress-ds
description: "Progress Design System v1.0.1 — official design skill for generating, editing, and auditing Figma mockups (via Figma MCP) and responsive Web UI for Progress (smart energy-based task, habit, focus timer, and gamified productivity app). Contains Light/Dark semantic color tokens, 4px spacing scale, Inter text styles, 24x24 outline stroke icons, and 16 Auto Layout components. Use when creating, updating, or reviewing any screen, modal, drawer, card, or UI code for Progress or when the user asks to design with the Progress Design System."
---

# Progress Design System Skill (`v1.0.1`)

This skill teaches the AI agent how to assemble **100% design-system-compliant Figma screens and Web UI** for **Progress** — a calm, energy-aware productivity platform for students and knowledge workers supporting **Kazakh (`ҚАЗ`), Russian (`РУС`), and English (`EN`)** across **Desktop (`1440×1024`)** and **Mobile (`390×844`)** in **Light and Dark** themes.

---

## 1. Mandatory References (Read First!)

Before creating or editing any Figma frame or Web UI screen, load the exact reference files from `references/`:

1. **[`references/tokens.md`](references/tokens.md)** — Variable Collection IDs (`Progress · Негіздер`, `Progress 2.0 · Жарық`, `Progress 2.0 · Қараңғы`), two-tier color tokens (`color/*` & CSS custom properties), 4px spacing scale (`space/0..48`), radii (`8 / 12 / 20`), and the 11 `Progress/*` `Inter` text styles.
2. **[`references/keys.md`](references/keys.md)** — All 16 verified Figma components (`P2/Button`, `P2/Chip`, `P2/EnergySelector`, `P2/NavItem`, `P2/ThemeToggle`, `P2/TaskCard`, `P2/TimeBlock`, `P2/HabitFreezeCard`, `P2/LifeBalance`, `P2/DaySummary`, `P2/EmptyState`, `Progress/Input`, etc.), their exact Node IDs, variant axes, text properties, and instantiation helpers.
3. **[`references/icons.md`](references/icons.md)** — The 21 unified `24×24` 2px-stroke icons (`icon/*`), standard pixel sizes (`12 / 14 / 16 / 20 / 24`), and the 3-bar `energy-bars` accessibility indicator.

**Canonical Figma Source File:** `https://www.figma.com/design/7I7EYi1I6V0GYq32dmPysP/Progress` (`fileKey: "7I7EYi1I6V0GYq32dmPysP"`).

---

## 2. Core Design Principles & Visual Discipline

1. **Calm Dark & Clean Light Surfaces (No Visual Overload):**
   - **Never** paint hero banners, progress cards, or filter bars with solid bright violet (`#7C3AED`).
   - Progress banners and cards always use `color/surface` (`#FFFFFF` Light / `#121216` Dark) with a `1px` `color/line` border.
   - Reserve solid `color/brand` (`#7C3AED`) strictly for **1–2 primary CTAs per screen** (e.g., `Добавить` / `+ Тапсырма`, `▶ Фокус-таймер`, or `✨ Күнді қайта теңгеру`) and progress bar fills.
2. **Muted Tinted Active States:**
   - Active navigation items (`P2/NavItem`), active filter chips (`P2/Chip`), and active energy segments (`P2/EnergySelector`) use `color/brandSoft` (`rgba(139, 92, 246, 0.16)` in Dark / `#F3EDFE` in Light) paired with readable `color/brandInk` (`#F4F4F5` / `#C4B5FD` on Dark, `#6D28D9` on Light).
   - **Never** render dark-purple text on a dark background.
3. **Energy-Aware Accessibility (WCAG AA ≥ 4.5:1):**
   - Every energy indicator must pair color with the **3-bar ascending meter** (`1 / 2 / 3` bars) + text label (`Төмен / Орташа / Жоғары` or `Низкая / Средняя / Высокая`).
   - Interactive touch targets (buttons, nav items, chips, segment controls, checkboxes Wrapper) must be **`36px–44px` tall**.

---

## 3. Component Selection Catalog ("What to Pick & When")

| UI Need | Component to Use | Variant / Configuration |
| :--- | :--- | :--- |
| Primary screen CTA (max 1–2 per view) | `P2/Button` (`2209:431`) | `Style=Primary, State=Default` |
| AI smart action (`Re-balance My Day`, milestone suggest) | `P2/Button` (`2209:431`) | `Style=AI, State=Default` (includes `icon/sparkles` + soft brand glow) |
| Secondary / supportive card action | `P2/Button` (`2209:431`) | `Style=Secondary, State=Default` |
| Cancel / tertiary / toolbar button | `P2/Button` (`2209:431`) | `Style=Ghost, State=Default` |
| Task filter pill with counter | `P2/Chip` (`2209:446`) | `State=Active` or `State=Default`, set `Label` & `Count` |
| Topbar daily energy switcher | `P2/EnergySelector` (`2209:518`) | `Level=Low`, `Medium`, or `High` |
| Desktop left sidebar navigation link | `P2/NavItem` (`2209:530`) | `State=Active` for current route, `State=Default` for others |
| Sidebar Light/Dark switcher | `P2/ThemeToggle` (`2209:549`) | `Mode=Light` or `Mode=Dark` |
| Task item in Today or Backlog list | `P2/TaskCard` (`2209:630`) | `State=Match` (matches user energy), `Default`, `Done`, or `Overdue` |
| Schedule slot in Daily Timeline | `P2/TimeBlock` (`2209:682`) | `State=Default`, `Free` (open slot), `Overdue`, or `Moved` (`ЖИ` badge) |
| Habit card with 7-day pills & Streak Freeze | `P2/HabitFreezeCard` | `State=Active` or `State=Frozen` (`❄ Мұздатылды`) |
| 4-sphere Life Balance breakdown | `P2/LifeBalance` | Place in Statistics or Goals right column (`380–400px` wide) |
| End-of-day reflection & completion bar | `P2/DaySummary` | `State=Collapsed` by default; `State=Expanded` when editing win |
| Zero results / empty filter view | `P2/EmptyState` | Centered inside task container with reset CTA |
| Text input in Auth, Modal, or Drawer | `Progress/Input` (`4:57`) | `State=Default`, `Focus`, or `Error` (with validation helper text) |

---

## 4. Screen Grid & Layout Dimensions

### 4.1 Desktop (`1440 × 1024`)
- **Root Frame:** Horizontal Auto Layout, `1440×1024`, `gap: 0`, `fill: color/bg`.
- **Left Sidebar (`Навигация`):** Vertical Auto Layout, fixed width `232px` (or `248px` in Web CSS), `height: FILL` (`1024px`), `padding: 20px`, `gap: 24px`, `fill: color/surface`, `1px` right stroke `color/line`.
  - Contains: Brand (`↗ Progress`), vertical `menu` stack (`gap: 4px`, `P2/NavItem` instances at `FILL` width), flexible spacer, user profile/coins pill (`🪙`), and `P2/ThemeToggle`.
- **Main Workspace (`Жұмыс аймағы`):** Vertical Auto Layout, `width: FILL` (`1208px`), `padding: 28px 32px` (use `space/24` and `space/32`), `gap: 20–24px`.
  - **Topbar (`header`):** Greeting + Page Title (`Progress/24/Bold`) on left; Focus Mini Pill + `P2/EnergySelector` + Avatar (`42×42`, `radius: 12`) on right.
  - **Two-Column Body (`columns`):** Horizontal Auto Layout, `gap: 24px`, `width: FILL`:
    - **Left Primary Column (`width: FILL`, ~`680–700px`):** Smart Quick-Add / Filter Bar (`P2/Chip` row) + `P2/TaskCard` stack (`gap: 12px`) + `P2/DaySummary`.
    - **Right Context Column (`fixed width: 400–420px`):** Daily Timeline card (`P2/TimeBlock` stack + `AI` Re-balance button) + `P2/HabitFreezeCard`. *(Place `P2/LifeBalance` in Statistics/Goals rather than overcrowding Today!)*

### 4.2 Mobile (`390 × 844`)
- **Root Frame:** Vertical Auto Layout, `390×844`, `fill: color/bg`.
- **Top Header:** Compact brand + greeting + avatar (`padding: 16px`, `gap: 12px`), followed by horizontal scrollable `P2/EnergySelector` / `P2/Chip` strip.
- **Scrollable Content:** Single-column vertical stack (`padding: 16px`, `gap: 16px`), all cards set to `layoutSizingHorizontal = 'FILL'`.
- **Bottom Navigation Bar (`Төменгі мәзір`):** Fixed height `64px`, Horizontal Auto Layout (`5` items: `Бүгін`, `Тапсырмалар`, `Оқу`, `Әдеттер`, `Дүкен`), `fill: color/surface`, `1px` top border `color/line`.

### 4.3 Overlays (Modals & Drawers)
- **Modal (`560px` wide):** Centered over `1440×1024` screen with full-bleed backdrop (`color/overlay` at `48%` opacity), `padding: 24–28px`, `gap: 20px`, `radius: 20px`, `fill: color/surface`, `1px` stroke `color/line`.
- **Side Drawer (`420px` wide, `1024px` tall):** Right-aligned (`x = 1020`, `y = 0`) over backdrop, `padding: 28px`, `gap: 20px`, `1px` left stroke `color/line`.

---

## 5. Fallback Behavior When a Component Does Not Exist

If a requested screen needs a specialized UI block that has **no exact match** in `references/keys.md` (for example: *Focus Timer circular dial*, *Shop Cosmetics Live Preview card*, *Coins `🪙` pill*, or *Achievements 6-badge grid*):

1. **Do NOT invent new colors, fonts, or arbitrary spacing.** Compose the new block strictly out of existing primitives and tokens:
   - Container: Auto Layout frame with `fill: color/surface` (or `color/surface2` for nested cells), `1px` stroke `color/line`, `radius: 20px` (card) or `12px` (sub-card), `padding: 20px` or `24px`, `gap: 12px` or `16px`.
   - Actions inside the new block: **must still be real `P2/Button` or `P2/Chip` instances** — never fake rectangle buttons.
   - Inputs inside the new block: **must use `Progress/Input`**.
   - Icons: use only `24×24` 2px-stroke icons from `references/icons.md` (or matching Lucide 2px round-cap geometry).
2. **Promote Only When Repeated:** Only turn a new pattern into a reusable `COMPONENT` / `COMPONENT_SET` if it appears on **at least 2 distinct screens**. Keep one-off compositions as clean, named Auto Layout frames.

---

## 6. Strict Anti-Patterns ("What NEVER To Do")

- ❌ **Never detach component instances** (`detachInstance()` is forbidden). Use variant props and text props instead.
- ❌ **Never hardcode hex colors** on fills or strokes in Figma or CSS when a `color/*` variable / `var(--*)` token exists.
- ❌ **Never use non-4px spacing** (no `5px`, `7px`, `13px`, `15px`, `18px`, `22px` gaps or paddings — snap to `4, 8, 12, 16, 20, 24, 32, 48`).
- ❌ **Never put 3 different "+ Add Task" buttons in the same viewport** — keep one clear primary Quick-Add input/CTA.
- ❌ **Never place permanent AI banners inline in the main flow** — AI Re-balance feedback and Undo actions belong in a dismissible toast/snackbar with an `Undo` (`Болдырмау` / `Отменить`) button.
- ❌ **Never leave unnamed layers** like `Frame 412` or `Group 9` — name every Auto Layout container semantically (`Sidebar`, `Header`, `TasksColumn`, `TimelineCard`, `RewardCard`).
- ❌ **Never guess Inter font style names in Figma Plugin API** — always load `{ family: "Inter", style: "Semi Bold" }` (with space), never `"SemiBold"`.

---

## 7. Pre-Delivery QA Checklist

Before finishing any Figma or Web UI task with this skill, verify:
- [ ] Every button, chip, nav item, task card, and timeline block uses an instance from `keys.md` (zero detached instances).
- [ ] All fills, strokes, spacings, and radii are bound to `Progress` tokens (`tokens.md`).
- [ ] Solid `color/brand` appears on at most 1–2 primary CTAs; cards and banners remain calm (`color/surface`).
- [ ] Text contrast meets WCAG AA (`≥ 4.5:1`) in both Light (`Жарық`) and Dark (`Қараңғы`) modes.
- [ ] Copy matches the user's requested language (`ҚАЗ`, `РУС`, or `EN`) without mixing languages on the same screen.
- [ ] Visual screenshot (`get_screenshot` or browser check) confirms zero clipped text, zero overlapping layers, and balanced alignment.
