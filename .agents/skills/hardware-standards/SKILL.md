---
name: hardware-standards
description: >-
  Verified hardware dimensions (heatset inserts, screws, bolts, bearings,
  servos, and 3D-printing clearances) for Fusion 360 designs in this workspace.
  Load before modeling any mounting holes, insert pockets, bearing seats, or
  servo brackets.
---

# Hardware Standards Skill

Before creating or editing any mounting holes, heatset insert pockets, fasteners, bearing seats, or servo brackets, **read [`hardware.md`](../../../hardware.md)** in the workspace root (`d:\Source\CAD_design\hardware.md`) and use the exact verified dimensions listed there instead of guessing defaults.

## Rules

- **Heatset insert pockets:** Add a **starter counterbore** at the entry face sized to the **full measured `OD × 0.5 mm` deep** to help align the insert during installation. Size the main pocket hole diameter to **`OD − 0.5 mm` for M3 and smaller**, and **`OD − 0.75 mm` for inserts larger than M3** (M4, M5, etc.), so the insert melts into the plastic for a strong knurl bite. Make the insert pocket `~0.8–1.0 mm` deeper than the insert height for melt/ooze relief, and add a clearance bore deeper than that so longer bolts never bottom out inside the plastic.
- **Hardware selection:** Prefer existing inventory listed in `hardware.md` first, though other hardware sizes are always permitted. If unsure which size to use, present options (mixing existing inventory and/or new hardware as appropriate) and justify any recommendation that requires new hardware.
- **Parametric features:** Where possible, define all hardware dimensions in Fusion User Parameters (`design.userParameters`) and derive related dimensions via expressions (e.g. `m3_insert_pocket_dia = m3_insert_od - 0.5 mm`, `m5_insert_pocket_dia = m5_insert_od - 0.75 mm`, `insert_starter_depth = 0.5 mm`, pocket depths from insert height + ooze relief) instead of hard-coding numbers.
- **Explicit hardware callout:** Whenever summarizing or presenting a design, explicitly list every piece of hardware being used or modeled for — including exact fastener type and length (e.g. `"this uses an M5 (7.0 × 4.0 mm) heatset insert and an M5 × 16 mm countersunk bolt"`).
- **Missing measurements:** Do not guess `TBD` dimensions in `hardware.md` — flag them and ask the user to measure with calipers.
