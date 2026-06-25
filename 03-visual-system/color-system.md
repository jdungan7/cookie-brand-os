---
record: color-system
status: draft
last-updated: 2026-06-25
source: Color system locked 2026-05-15; Figma stylescapes; existing 12-color palette
---

# Color System

The answer key for color. Read before designing, picking colors, or coding UI. This file exists specifically to end the teal drift (the brand has appeared as #4AE0D0, #5FCEC4, and #73BFB8 across artifacts).

## Locked structure (2026-05-15)

The color system is a **5 primary + 4 warm secondary** system. This supersedes the legacy 12-color palette.

### Primary (5)

| Role | Name | Hex |
|---|---|---|
| Ground (dark) | Navy | `#162535` |
| Brand spark | Teal | `#5FCEC4` |
| Ground (light) | Paper White | `[CONFIRM: exact hex]` |
| Ink | Cookie Black | `#1c1c1c` |
| Neutral | Slate | `[CONFIRM: exact hex]` |

### Secondary (4, warm)

| Name | Hex |
|---|---|
| Orange | `[CONFIRM: exact hex]` |
| Coral | `[CONFIRM: exact hex]` |
| Pink | `[CONFIRM: exact hex]` |
| Yellow | `[CONFIRM: exact hex]` |

> **Canonical teal is `#5FCEC4`.** If you see `#4AE0D0` (logo brief, 2026-05-14) or `#73BFB8` (legacy stylescape swatch), it is stale. Use `#5FCEC4`.

## Inversion pair

**Navy `#162535` + Teal `#5FCEC4`.** Pages flip between navy-ground-with-teal-spark and the light inverse. Pink is a secondary accent, not the primary contrast partner.

## Legacy palette (reference only, do not use as primary)

The prior 12-color palette: Light teal `#F1F9F8`, Dark teal `#73BFB8`, Navy `#162535`, Light orange `#FDF4EA`, Dark orange `#F8DCC0`, Light blue `#EDF4FA`, Dark blue `#D0E1F1`, Light pink `#FDEFF3`, Dark pink `#F8CFDB`, Light green `#E3F2F1`, White `#FFFFFF`, Black `#162535`.

## Open items (why this is draft)

- Exact hex for Paper White, Slate, and all four secondaries need to be confirmed and filled in.
- Per-color roles and **forbidden pairings** to be documented (Develop Workstream 3).
- WCAG-audited text/background pairings to be added once hex values are final.
- Final palette breadth depends on the chosen stylescape direction. See [[brand-decision-log]].

## Related records

- Type that pairs with these: [[typography]]
- Logo color rules: [[logo-system]]
- Direction pick that unblocks this: [[brand-decision-log]]
