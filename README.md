# Progress Design System — AI Design Skill (`progress-ds`)

[![Version](https://img.shields.io/badge/version-1.0.0-7C3AED)](./changelog.md)
[![Figma](https://img.shields.io/badge/Figma-Design%20System-A855F7)](https://www.figma.com/design/7I7EYi1I6V0GYq32dmPysP/Progress)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981)](./LICENSE)

Official **Claude Code / AI Agent Design Skill & Plugin** for **Progress** — an energy-aware daily planner, habit tracker with Streak Freeze, focus timer, and gamified productivity web platform (`ҚАЗ` / `РУС` / `EN`).

- **Figma Design System & Screens (Public View):** [Open Progress in Figma](https://www.figma.com/design/7I7EYi1I6V0GYq32dmPysP/Progress-%C2%B7-%D0%96%D0%90%D2%A2%D0%90-%D0%94%D0%98%D0%97%D0%90%D0%99%D0%9D---%D0%9F%D0%A0%D0%9E%D0%A2%D0%9E%D0%A2%D0%98%D0%9F-%C2%B7-%E2%84%961%E2%80%938?node-id=2209-393)
- **GitHub Marketplace Repository:** `https://github.com/Gandbosses/progress-ds`

---

## What's Inside

```text
progress-ds/
├── .claude-plugin/
│   ├── marketplace.json                  # Claude Code Marketplace registry
│   └── plugin.json                       # Claude Code plugin manifest (v1.0.0)
├── plugin.json                           # Root plugin manifest (Antigravity / multi-agent compatible)
├── assets/
│   └── logo.svg                          # Plugin icon
├── skills/
│   └── progress-ds/
│       ├── SKILL.md                      # Main Design Skill rules, layout specs & component catalog
│       └── references/
│           ├── tokens.md                 # Light/Dark semantic color tokens, 4px spacing, radii & Inter styles
│           ├── keys.md                   # 16 Figma Component / ComponentSet IDs, variants & instantiation code
│           └── icons.md                  # 21 outline stroke icons (24×24, 2px) + 3-bar energy indicator
├── changelog.md                          # Versioned release log
├── LICENSE                               # MIT License
└── README.md                             # Installation & usage guide (EN / RU / ҚАЗ)
```

---

## Quick Installation (Claude Code)

### 1. Connect Figma MCP (if generating directly in Figma)
```bash
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

### 2. Add Marketplace & Install Plugin from GitHub
```text
/plugin marketplace add Gandbosses/progress-ds
/plugin install progress-ds@progress-ds-marketplace
```
*(Restart Claude Code after installing so the `progress-ds` skill activates.)*

### Updating to New Versions
```text
/plugin marketplace update
/plugin update
```

---

## Product & Design System Summary (One-Pager)

- **Target Users:** Students and young professionals balancing study, work, health, and personal growth without burnout.
- **Platforms:** Responsive Desktop Web (`1440×1024`, 2-column workspace + `232px` sidebar) and Mobile Web (`390×844`, single-column + bottom nav).
- **Themes:** Semantic **Light (`Жарық`)** and calm **Dark (`Қараңғы`)** modes (`#09090B` canvas, `#121216` cards, `#7C3AED` primary CTA), plus 3 unlockable dark palettes (`minimal-mono`, `warm-obsidian`, `deep-emerald`).
- **Languages:** Kazakh (`ҚАЗ`), Russian (`РУС`), English (`EN`).
- **Foundations & Components:**
  - **2-tier Colors:** Primitives → 18 semantic `color/*` roles (`bg`, `surface`, `surface2`, `ink`, `muted`, `line`, `brand`, `brand2`, `brandHover`, `brandSoft`, `brandInk`, `onBrand`, `success*`, `warning*`, `danger*`).
  - **Typography:** `Inter` across 11 role-based styles (`12 Regular` → `48 Bold`).
  - **Spacing & Radii:** Strict `4px` base scale (`0, 4, 8, 12, 16, 24, 32, 48`) and `8 / 12 / 20` corner radii.
  - **16 Verified Components:** `P2/Button`, `P2/Chip`, `P2/EnergySelector`, `P2/NavItem`, `P2/ThemeToggle`, `P2/TaskCard`, `P2/TimeBlock`, `P2/HabitFreezeCard`, `P2/LifeBalance`, `P2/DaySummary`, `P2/EmptyState`, `Progress/Input`, and core v1 primitives.

---

## Қысқаша нұсқаулық (ҚАЗ) / Кратко (RU)

- **ҚАЗ:** Бұл репозиторий **Progress** жобасының Figma дизайн-жүйесі негізінде құрылған ИИ дизайн-скиллі (`SKILL.md`, `tokens.md`, `keys.md`, `icons.md`). Ол Claude Code және басқа ИИ-агенттерге дайын компоненттер мен токендерді қолданып, стильді бұзбай жаңа экрандар (Desktop және Mobile, Жарық және Қараңғы тақырыпта) құрастыруды үйретеді.
- **RU:** Этот репозиторий содержит упакованный в плагин дизайн-скилл проекта **Progress** (`SKILL.md` + справочники `tokens.md`, `keys.md`, `icons.md`). Агент использует реальные токены, шкалу отступов кратную `4px` и инстансы компонентов из Figma без детача и визуального перегруза.

---

## Example Prompts

- *"Build a Desktop Focus Session & Course Modules screen (`1440×1024`, Dark mode) in Figma using the Progress Design System."*
- *"Create a Mobile Shop & Personal Rewards screen (`390×844`) following Progress spacing, calm dark card rules, and `P2/Button` instances."*
- *"Generate responsive HTML/CSS for a Weekly Statistics view using Progress CSS tokens and the `P2/LifeBalance` layout."*
