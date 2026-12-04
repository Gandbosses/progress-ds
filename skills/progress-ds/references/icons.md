# Progress Design System — Iconography Reference (`icons.md`)

> **Visual Style:** Unified Lucide-compatible **outline stroke icons** on a `24×24` viewBox (`fill="none"`, `stroke-width="2"`, `stroke-linecap="round"`, `stroke-linejoin="round"`).  
> **Strict Rule:** Never mix filled Material glyphs, 3D illustrations, or multi-weight icons inside UI controls. Emojis are allowed **only** inside user-created Custom Rewards or Achievement showcase badges in Web UI — never as navigation, filter, or button icons in Figma!

---

## 1. Standard Icon Sizes

| Context | Pixel Size | Stroke Width | Bound Color Token |
| :--- | :--- | :--- | :--- |
| Inline metadata (`clock`, `flag`, day `check`/`snow`) | `12px × 12px` | `2` (`3` for `check`) | `color/muted` (`color/danger` if overdue, `color/onBrand` on filled check) |
| Compact chip / segment / timeline action (`zap`, `sun`, `moon`, `edit`, `undo`) | `14px × 14px` | `2` | `color/brand`, `color/brandInk`, or `color/muted` |
| Standard button & input adornment (`plus`, `sparkles`, `x`, `repeat`) | `16px × 16px` | `2` | `color/onBrand` (primary CTA) or `color/ink` / `color/muted` |
| Card header icon inside `36–40px` `icon-box` (`trophy`, `target`, `snow`) | `18–20px` | `2` | `color/brand` on `color/brandSoft` (`radius: 12px`) |
| Empty state hero icon inside `52–60px` `icon-box` (`sparkles`) | `24–28px` | `2` | `color/brand` on `color/brandSoft` (`radius: 16px`) |

---

## 2. Verified SVG Path Dictionary (18 System Icons)

All icons share `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">` with stroke attributes applied to every child shape:

| Icon Key (`icon/<key>`) | Semantic Meaning in Progress | SVG Inner Geometry (`24×24` viewBox) |
| :--- | :--- | :--- |
| `icon/check` | Completed checkbox, finished habit day | `<path d="M20 6 9 17l-5-5"/>` |
| `icon/plus` | Add task, add goal, free time slot | `<path d="M12 5v14M5 12h14"/>` |
| `icon/x` | Close modal, close drawer, dismiss toast | `<path d="M18 6 6 18M6 6l12 12"/>` |
| `icon/down` | Expand collapsible `DaySummary` / select | `<path d="m6 9 6 6 6-6"/>` |
| `icon/up` | Collapse `DaySummary` | `<path d="m18 15-6-6-6 6"/>` |
| `icon/right` | Drill-down / next navigation arrow | `<path d="m9 18 6-6-6-6"/>` |
| `icon/sparkles` | AI Re-balance (`ЖИ`), smart suggestions, empty state | `<path d="M12 3l1.8 4.9L19 10l-5.2 2.1L12 17l-1.8-4.9L5 10l5.2-2.1z"/><path d="M19 15l.8 1.9 1.9.8-1.9.8L19 20.4l-.8-1.9-1.9-.8 1.9-.8z"/>` |
| `icon/zap` | Energy level header & mindfulness indicator | `<path d="M13 2 3 14h9l-1 8 10-12h-9l1-8z"/>` |
| `icon/snow` | Habit **Streak Freeze** (`Мұздату`) | `<path d="M12 2v20M3.3 7l17.4 10M20.7 7 3.3 17M9 4l3 2 3-2M9 20l3-2 3 2"/>` |
| `icon/clock` | Task time & duration metadata, Focus Timer | `<circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>` |
| `icon/cal` | Date / deadline / backlog schedule | `<rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>` |
| `icon/target` | Long-term Goals (`Мақсаттар`) & milestones | `<circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="5"/><circle cx="12" cy="12" r="1"/>` |
| `icon/flame` | Active Habit Streak (`14 күн`) | `<path d="M12 22a7 7 0 0 0 7-7c0-4-3-6-4-9-1 2-2 3-3.5 3.5C10 8 9 5 9 3 6 6 5 10 5 15a7 7 0 0 0 7 7z"/>` |
| `icon/trophy` | Day Summary (`Күн қорытындысы`) & Achievements | `<path d="M8 21h8M12 17v4M7 4h10v5a5 5 0 0 1-10 0V4zM7 6H4a3 3 0 0 0 3 4M17 6h3a3 3 0 0 1-3 4"/>` |
| `icon/sun` | Light theme (`Жарық`) & Move task to Today | `<circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/>` |
| `icon/moon` | Dark theme (`Қараңғы`) | `<path d="M21 13A9 9 0 1 1 11 3a7 7 0 0 0 10 10z"/>` |
| `icon/repeat` | Linked daily habit on Goal cards | `<path d="m17 2 4 4-4 4M3 11V9a3 3 0 0 1 3-3h15M7 22l-4-4 4-4M21 13v2a3 3 0 0 1-3 3H3"/>` |
| `icon/edit` | Edit task or time block (`Hover` action) | `<path d="M12 20h9M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4z"/>` |
| `icon/undo` | Undo AI Re-balance / Undo delete | `<path d="M9 14 4 9l5-5M4 9h11a5 5 0 0 1 0 10h-3"/>` |
| `icon/filter` | Filter tasks | `<path d="M22 3H2l8 9.5V19l4 2v-8.5z"/>` |
| `icon/flag` | Overdue / high-priority indicator | `<path d="M4 22V4M4 4h13l-2 4 2 4H4"/>` |

---

## 3. Energy Bars Micro-Indicator (`energy-bars`)

Accessibility rule (Lab №9): **Never communicate energy level with color alone.** Always render the 3-bar ascending meter (`4px` wide each, `2px` gap, `2px` radius, heights `[6px, 10px, 14px]` bottom-aligned):
- **Low (`Төмен` / `Низкая`):** `1` active bar (`brand`), `2` inactive bars (`line`)
- **Medium (`Орташа` / `Средняя`):** `2` active bars (`brand`), `1` inactive bar (`line`)
- **High (`Жоғары` / `Высокая`):** `3` active bars (`brand`), `0` inactive bars

---

## 4. `use_figma` Helper Snippet for Token-Bound Icons

```js
function createProgressIcon(svgInner, name, sizePx, strokePaint, strokeWidth = 2) {
  const svg = `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">${
    svgInner.replace(/\/>/g, ` stroke="#000" stroke-width="${strokeWidth}" stroke-linecap="round" stroke-linejoin="round" fill="none"/>`)
  }</svg>`;
  const node = figma.createNodeFromSvg(svg);
  node.name = `icon/${name}`;
  node.resize(sizePx, sizePx);
  node.fills = [];
  for (const vec of node.findAll(x => 'strokes' in x && x.type !== 'FRAME')) {
    if (vec.strokes.length) vec.strokes = [strokePaint];
  }
  return node;
}
```
