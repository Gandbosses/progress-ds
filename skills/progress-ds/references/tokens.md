# Progress Design System — Tokens Reference (`tokens.md`)

> **Source Figma File:** `7I7EYi1I6V0GYq32dmPysP` (`Progress · ЖАҢА ДИЗАЙН + ПРОТОТИП`)  
> **Font Family:** `Inter` (`Regular`, `Medium`, `Semi Bold`, `Bold`)

---

## 1. Variable Collections in Figma

| Collection Name | Collection ID | Mode(s) | Purpose |
| :--- | :--- | :--- | :--- |
| `Progress · Негіздер` | `VariableCollectionId:3:2` | `Жарық` | Base spacing (`space/*`), corner radii (`radius/*`), and v1 primitive colors |
| `Progress 2.0 · Жарық` | `VariableCollectionId:2208:434` | `Жарық` (Light) | Semantic Light mode color roles (`color/*`) |
| `Progress 2.0 · Қараңғы` | `VariableCollectionId:2208:454` | `Қараңғы` (Dark) | Semantic Dark mode color roles (`color/*`) |

> **Note on Figma Starter Plan Mode Limit:** Because Figma Starter restricts a single Variable Collection to 1 mode, Light and Dark semantic tokens are stored in paired collections (`VariableCollectionId:2208:434` and `VariableCollectionId:2208:454`) with identical `color/<role>` token names so dark screens can be bound or remapped deterministically.

---

## 2. Two-Tier Color System (Primitives → Semantic Roles)

### 2.1 Primitives Palette

| Primitive Token | Hex | Usage |
| :--- | :--- | :--- |
| `neutral/0` | `#FFFFFF` | Pure white surface / text on brand |
| `neutral/50` | `#F6F5FA` | Soft cool-tinted Light page canvas |
| `neutral/100` | `#F3F1F8` | Secondary Light surface / subtle container |
| `neutral/200` | `#E6E3EE` / `#E4E4E7` | Light hairline border & divider |
| `neutral/500` | `#5E5A6B` / `#71717A` | Light muted/secondary text |
| `neutral/400-dark` | `#A19DAE` / `#A1A1AA` | Dark muted/secondary text (AA ≥ 4.5:1) |
| `neutral/800` | `#27272A` / `#2A2833` | Dark hairline border & divider |
| `neutral/850` | `#19191F` / `#1C1B22` | Dark elevated/nested surface (`surface2`) |
| `neutral/900` | `#121216` / `#141418` | Dark card & sidebar surface (`surface`) |
| `neutral/950` | `#09090B` / `#0A0A0C` | Dark app background (`bg`) & Light primary ink |
| `violet/100` | `#F3EDFE` | Soft violet tint (Light) |
| `violet/300` | `#C4B5FD` | Readable violet accent text on dark |
| `violet/500` | `#A855F7` | Secondary vibrant violet / gradient accent |
| `violet/600` | `#8B5CF6` | Active ring / dark hover violet |
| `violet/700` | `#7C3AED` | Primary brand accent (`brand`) |
| `violet/800` | `#6D28D9` | Light hover & readable brand ink on light |
| `violet/950` | `#241A38` | Soft violet tint surface on dark |
| `green/600` / `green/400` | `#15803D` / `#4ADE80` | Semantic success (Light / Dark) |
| `green/50` / `green/950` | `#E9F8EF` / `#102619` | Semantic success soft background |
| `amber/700` / `amber/400` | `#B45309` / `#FBBF24` | Semantic warning & coin economy |
| `amber/50` / `amber/950` | `#FEF3E2` / `#2B2111` | Semantic warning soft background |
| `red/600` / `red/400` | `#DC2626` / `#F87171` | Semantic danger / overdue |
| `red/50` / `red/950` | `#FDECEC` / `#2D1515` | Semantic danger soft background |

### 2.2 Semantic Color Roles (`color/*` & CSS Custom Properties)

| Figma Token (`color/*`) | CSS Variable | Light (`Жарық`) | Dark (`Қараңғы`) | Allowed Scopes & Role |
| :--- | :--- | :--- | :--- | :--- |
| `color/bg` | `var(--bg)` | `#F6F5FA` | `#09090B` (`#0A0A0C` in Figma) | `FRAME_FILL` — App canvas background only |
| `color/surface` | `var(--surface)` / `var(--bg-card)` | `#FFFFFF` | `#121216` (`#141418` in Figma) | `FRAME_FILL`, `SHAPE_FILL` — Cards, sidebar, modals, drawers |
| `color/surface2` | `var(--surface2)` | `#F3F1F8` | `#19191F` (`#1C1B22` in Figma) | `FRAME_FILL`, `SHAPE_FILL` — Inputs, inactive pills, nested blocks |
| `color/ink` | `var(--ink)` | `#09090B` | `#F4F4F5` (`#F5F4F8` in Figma) | `TEXT_FILL` — Primary headings and body text |
| `color/muted` | `var(--muted)` | `#5E5A6B` | `#A1A1AA` (`#A19DAE` in Figma) | `TEXT_FILL` — Subtitles, timestamps, metadata |
| `color/line` | `var(--line)` / `var(--border)` | `#E6E3EE` | `#27272A` (`#2A2833` in Figma) | `STROKE_COLOR` — 1px card borders, dividers, input outlines |
| `color/brand` | `var(--brand)` | `#7C3AED` | `#7C3AED` | `FRAME_FILL`, `SHAPE_FILL`, `STROKE_COLOR` — Primary CTA & progress fill |
| `color/brand2` | `var(--brand2)` | `#A855F7` | `#8B5CF6` / `#A855F7` | `STROKE_COLOR`, `SHAPE_FILL` — Focus ring, AI accent border |
| `color/brandHover` | `var(--brandHover)` | `#6D28D9` | `#6D28D9` / `#8B5CF6` | `FRAME_FILL` — Hover state on primary CTA |
| `color/brandSoft` | `var(--brandSoft)` / `var(--accentAlpha)` | `#F3EDFE` (`rgba(124,58,237,0.12)`) | `#241A38` (`rgba(139,92,246,0.16)`) | `FRAME_FILL` — Active nav item, active filter chip, active energy segment |
| `color/brandInk` | `var(--brandInk)` | `#6D28D9` | `#F4F4F5` / `#C4B5FD` | `TEXT_FILL` — Text inside `brandSoft` containers (never dark purple on dark!) |
| `color/onBrand` | `var(--onBrand)` | `#FFFFFF` | `#FFFFFF` | `TEXT_FILL` — Text & icons placed on solid `color/brand` buttons |
| `color/success` | `var(--success)` | `#15803D` | `#4ADE80` | `TEXT_FILL`, `SHAPE_FILL` — Completed status, positive trend |
| `color/successSoft` | `var(--successSoft)` | `#E9F8EF` | `#102619` | `FRAME_FILL` — Completed / positive pill background |
| `color/warning` | `var(--warning)` | `#B45309` | `#FBBF24` | `TEXT_FILL`, `SHAPE_FILL` — Streak flame, coin badge `🪙`, caution |
| `color/warningSoft` | `var(--warningSoft)` | `#FEF3E2` | `#2B2111` | `FRAME_FILL` — Streak / coin pill background |
| `color/danger` | `var(--danger)` | `#DC2626` | `#F87171` | `TEXT_FILL`, `STROKE_COLOR` — Overdue task/slot, form validation error |
| `color/dangerSoft` | `var(--dangerSoft)` | `#FDECEC` | `#2D1515` | `FRAME_FILL` — Overdue tag, destructive button background |
| `color/overlay` | — | `#0B0B0F` (48% alpha) | `#000000` (55% alpha) | `FRAME_FILL` — Modal and side-drawer backdrop |

### 2.3 Unlockable Dark Theme Palettes (Web UI Extension)

When generating code for unlockable Shop themes (`html[data-theme="<id>"]`), only the brand/surface variables shift while all layout, spacing, and semantic status tokens stay identical:

| Theme ID | `--bg` | `--bg-card` | `--brand` | `--onBrand` | Character |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `default-violet` | `#09090B` | `#121216` | `#7C3AED` | `#FFFFFF` | Calm graphite + violet CTA (Default) |
| `minimal-mono` | `#09090B` | `#121214` | `#F4F4F5` | `#09090B` | Monochrome high-contrast white CTA |
| `warm-obsidian` | `#111110` | `#1A1917` | `#F59E0B` | `#111110` | Warm stone + amber gold accent |
| `deep-emerald` | `#0B1114` | `#121B20` | `#10B981` | `#042217` | Deep pine + emerald mint accent |

---

## 3. Spacing Scale (4px Base — `Progress · Негіздер`)

All `itemSpacing`, `paddingTop`, `paddingRight`, `paddingBottom`, and `paddingLeft` values **must** sit on the 4px grid:

| Figma Variable | Variable ID | Value | Standard Usage |
| :--- | :--- | :--- | :--- |
| `progress/space/0` | `VariableID:3:19` | `0px` | Flush containers |
| `progress/space/4` | `VariableID:3:20` | `4px` | Label-to-meta stack, segmented control inner padding |
| `progress/space/8` | `VariableID:3:21` | `8px` | Icon-to-label gap, chip row gap, compact pill padding |
| `progress/space/12` | `VariableID:3:22` | `12px` | Task list vertical gap, input vertical padding, nav gap |
| `progress/space/16` | `VariableID:3:23` | `16px` | TaskCard padding, column internal stack gap |
| `progress/space/24` | `VariableID:3:24` | `24px` | Primary card padding (`20–24px`), 2-column grid gap, sidebar section gap |
| `progress/space/32` | `VariableID:3:25` | `32px` | Desktop workspace horizontal/vertical outer padding |
| `progress/space/48` | `VariableID:3:26` | `48px` | EmptyState padding, UI Kit section spacing |

---

## 4. Corner Radius Scale (`Progress · Негіздер`)

| Figma Variable | Variable ID | Value | Standard Usage |
| :--- | :--- | :--- | :--- |
| *(inline)* | — | `6px` | Task checkbox (`22×22`) |
| `progress/radius/8` | `VariableID:3:27` | `8px` | Small tags, energy segment buttons, day pills, icon badges |
| `progress/radius/12` | `VariableID:3:28` | `12px` | Buttons, inputs, `NavItem`, `TaskCard`, `TimeBlock`, avatar (`42×42`) |
| `progress/radius/20` | `VariableID:3:29` | `20px` | Primary dashboard cards, modals, filter chips (pill `20px` / `999px` in CSS) |

---

## 5. Typography Scale (Role-Based `Inter` Styles)

> **Figma Plugin API Gotcha:** In Figma, `Inter` semi-bold is spelled `"Semi Bold"` (with a space), **not** `"SemiBold"`. Always load fonts before mutating text!

| Text Style Name | Style ID | Font & Weight | Size / Line-Height | Semantic Role |
| :--- | :--- | :--- | :--- | :--- |
| `Progress/12/Regular` | `S:66b6409eb8df4fd9cfc61f56040f51e9512f2948,` | `Inter Regular` | `12px` / `140%` | Metadata, timestamps, secondary hints |
| `Progress/12/Semi Bold` | `S:d33b9aa0dff0b572a0f43a792a4e907cf348c29d,` | `Inter Semi Bold` | `12px` / `140%` | Badges, tags, overline labels, form field labels |
| `Progress/14/Regular` | `S:44ca10e77bfc8c9326556d91c2adacb7332d45dd,` | `Inter Regular` | `14px` / `145%` | Default body copy, input values, empty-state description |
| `Progress/14/Medium` | `S:b06d8d9114a99388ccbd1d99f1df93d7f961bd9a,` | `Inter Medium` | `14px` / `145%` | Default navigation items, filter chip labels, list rows |
| `Progress/14/Semi Bold` | `S:eca3b1bdb9a7dffadcb7f526cafb9177e6fe3e29,` | `Inter Semi Bold` | `14px` / `140%` | Button labels, task card titles, active nav item |
| `Progress/16/Regular` | `S:b1c8c2f4f23c205ab82881ed33dffaf67a654694,` | `Inter Regular` | `16px` / `145%` | Lead text / onboarding body |
| `Progress/16/Semi Bold` | `S:ef43b9070422bd82c3318c0ec06d616ba7c238bb,` | `Inter Semi Bold` | `16px` / `135%` | Card titles (`Күндік таймлайн`, `Күн қорытындысы`, Habit title) |
| `Progress/20/Semi Bold` | `S:3d33c4d54f33eda8c1401a309220c788505f5d9d,` | `Inter Semi Bold` | `20px` / `130%` | Modal/Drawer headers, major widget titles |
| `Progress/24/Bold` | `S:29fd51a4fc9c4cf335e25bdb9bcfe0702536b67d,` | `Inter Bold` | `24px` / `125%` | Desktop page header (`Бүгінгі жоспар`) & Sidebar brand logo |
| `Progress/36/Bold` | `S:c640d1d8c6fbc1b3db3c2b49495d5eba1052c316,` | `Inter Bold` | `36px` / `120%` | Section display headers & Focus Timer readout |
| `Progress/48/Bold` | `S:684e0856b2328f9258521773db3f543a4d790a8b,` | `Inter Bold` | `48px` / `115%` | Hero KPI / full-screen Focus countdown |

---

## 6. Elevation & Shadows

- **Light Card Shadow:** `0 8px 24px -6px rgba(11, 11, 15, 0.08)` (used sparingly; borders `1px solid color/line` are the primary separator).
- **Dark Card Shadow:** `0 12px 32px -8px rgba(0, 0, 0, 0.50)`.
- **Primary / AI CTA Glow:** `0 8px 20px -6px rgba(124, 58, 237, 0.32)` — applied **only** to primary CTA or `AI` button variants, never to cards or filter chips.
