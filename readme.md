# CAD Design Standards (`hardware-standards`)

This workspace holds shared hardware standards, inventory, and Fusion 360 design conventions for 3D-printable and CNC-milled projects.

## What `hardware-standards` Does

The [`hardware-standards`](.agents/skills/hardware-standards/SKILL.md) skill instructs the AI agent to use your verified hardware specs before modeling mounting holes, heatset insert pockets, fasteners, bearing seats, or servo brackets in Fusion 360. Specifically, it enforces:

- **Verified dimensions:** Reads [`hardware.md`](hardware.md) instead of guessing default hole, insert, or clearance sizes, and flags `TBD` entries for caliper measurement.
- **Heatset insert pockets:** Sizes pocket hole diameters to `OD − 0.5 mm` with melt/ooze relief depth and screw-tip clearance bores.
- **Inventory-first selection:** Prefers hardware already listed in `hardware.md`, permits other sizes when needed, and asks with justified options if unsure.
- **Parametric modeling:** Drives hardware dimensions and derived offsets via Fusion User Parameters and expressions rather than hard-coded numbers.

## Workspace Files

- [`hardware.md`](hardware.md) — Single source of truth for measured heatset inserts, fastener clearances, confirmed inventory, bearings, servos, and 3D-printing tolerances.
- [`.agents/skills/hardware-standards/SKILL.md`](.agents/skills/hardware-standards/SKILL.md) — Hardware standards and inventory rules loaded by the agent.
- [`.agents/skills/teardrop-holes/SKILL.md`](.agents/skills/teardrop-holes/SKILL.md) — Teardrop profile rules for horizontal/side-printed through-holes and heatset insert pockets.
- [`AGENTS.md`](AGENTS.md) — Workspace-wide Fusion 360 conventions (parametric design, Bambu X2D printability, joints/motion limits, and verification).
