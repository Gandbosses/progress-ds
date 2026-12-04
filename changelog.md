# Changelog

All notable changes to the **Progress Design System (`progress-ds`)** plugin and skill are documented in this file.

## [1.1.0] — 2026-12-05

### Added
- Components P2/ShopItem and P2/AchievementBadge; 5 new Figma screens (Registration/Login, Onboarding, Learn + Focus Timer, Shop + Live Preview, Profile + Achievements); calm dark tokens synced with web app.

## [1.0.1] — 2026-12-04

### Updated
- Added exact 40-character Figma component & variant keys (`c.key`) for all 16 `P2/*` and `Progress/*` component sets in `references/keys.md` (`importComponentByKeyAsync` ready).
- Bumped plugin and skill version to `1.0.1` across `plugin.json`, `.claude-plugin/marketplace.json`, and `SKILL.md`.

## [1.0.0] — 2026-12-04

### Added
- Initial release of the `progress-ds` Claude Code / AI Agent plugin and marketplace manifest (`.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`).
- Authored `skills/progress-ds/SKILL.md` (`v1.0.0`) with complete layout rules (`1440×1024` Desktop 2-column & `390×844` Mobile), calm Dark-theme discipline, component selection matrix, fallback composition rules, and anti-patterns.
- Extracted `references/tokens.md` from Figma file `7I7EYi1I6V0GYq32dmPysP` (`Progress · Негіздер`, `Progress 2.0 · Жарық`, `Progress 2.0 · Қараңғы`) plus the 4 Web dark palettes (`default-violet`, `minimal-mono`, `warm-obsidian`, `deep-emerald`).
- Extracted `references/keys.md` covering all 16 UI Kit & UI Kit 2.0 components, Node IDs, variant properties, and non-destructive Plugin API instantiation helpers.
- Extracted `references/icons.md` with 21 unified `24×24` 2px-stroke SVG icons and the accessible 3-bar energy level meter.

