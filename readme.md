# CAD Design Standards (`CADSkills`)

This workspace holds shared hardware standards, inventory, and Fusion 360 design conventions for 3D-printable and CNC-milled projects.

## What `CADSkills` Does

The [`hardware-standards`](.agents/skills/hardware-standards/SKILL.md) skill instructs the AI agent to use your verified hardware specs before modeling mounting holes, heatset insert pockets, fasteners, bearing seats, or servo brackets in Fusion 360. Specifically, it enforces:

- **Verified dimensions:** Reads [`hardware.md`](hardware.md) instead of guessing default hole, insert, or clearance sizes, and flags `TBD` entries for caliper measurement.
- **Heatset insert pockets:** Sizes pocket hole diameters to `OD − 0.5 mm` (M3 and smaller) or `OD − 0.75 mm` (larger than M3), with a full-`OD × 0.5 mm` starter counterbore, melt/ooze relief depth, and screw-tip clearance bores.
- **Inventory-first selection:** Prefers hardware already listed in `hardware.md`, permits other sizes when needed, and asks with justified options if unsure.
- **Parametric modeling:** Drives hardware dimensions and derived offsets via Fusion User Parameters and expressions rather than hard-coded numbers.

## Workspace Files

- [`hardware.md`](hardware.md) — Single source of truth for measured heatset inserts, fastener clearances, confirmed inventory, bearings, servos, and 3D-printing tolerances.
- [`.agents/skills/hardware-standards/SKILL.md`](.agents/skills/hardware-standards/SKILL.md) — Hardware standards and inventory rules loaded by the agent.
- [`.agents/skills/teardrop-holes/SKILL.md`](.agents/skills/teardrop-holes/SKILL.md) — Teardrop profile rules for horizontal/side-printed through-holes and heatset insert pockets.
- [`AGENTS.md`](AGENTS.md) — Workspace-wide Fusion 360 conventions (parametric design, Bambu X2D printability, joints/motion limits, and verification).

## Example
> Lets give these skills a test.
In Fusion, design two blocks that are to screw together using M5 hardware. One will have a heatset insert and will not be a through hole, the other will have a through hole.
Add some features so that the block with the heatset insert would have to be printed such that its hole is on a vertical face

<img width="760" height="613" alt="image" src="https://github.com/user-attachments/assets/3663c464-509d-4a33-97fa-ed3632a4765a" />
<img width="1094" height="819" alt="image" src="https://github.com/user-attachments/assets/39be9027-8553-4cb7-95ae-fc5d179eb6e7" />
