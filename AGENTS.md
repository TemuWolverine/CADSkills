# CAD / Fusion 360 Workspace Rules

This workspace holds shared hardware standards and design conventions for 3D-printable and CNC-milled Fusion 360 projects (e.g. BadgerBot / BadgerCatapult).

## Always Use Hardware Standards

Before creating or editing holes, pockets, heatset inserts, fasteners, bearings, or servo mounts in Fusion 360, read `.agents/skills/hardware-standards/SKILL.md` and `hardware.md` and use the exact verified dimensions listed in `hardware.md` instead of guessing defaults.

## Design Conventions

- **Parametric first:** Where possible, make everything parametric in Fusion 360 — define dimensions in User Parameters (`design.userParameters`) and drive sketches, extrudes, holes, and derived values (e.g. pocket diameters, clearances, offsets) via parameter expressions rather than hard-coded numbers.
- **Units:** Fusion's UI is `mm`; Fusion's internal API lengths are `cm` (`mm / 10.0`) and angles are `radians` (never double-convert angular parameters!).
- **Printability (Bambu X2D — `256 × 256 × 260 mm`):**
  - Keep parts easily 3D printable and within the `256 × 256 × 260 mm` build volume.
  - **Layer-line strength:** Consider print orientation relative to load; if a part will be stressed along layer lines, consider splitting the part for stronger orientation or adding metal hardware for strength.
  - **Material shrinkage:** Account for the different shrink rates of **PLA** and **PETG** when setting tolerances and fits.
  - **Minimal supports:** Supports aren't banned, but prefer designs that minimize or eliminate supports where practical.
  - Put screw-tip relief bores under heatset inserts so bolts never bottom out, and separate curved features (e.g. ball cups) when it makes printing stronger/cleaner.
- **Joints & motion limits:** Where appropriate, add Fusion joints with motion limits/restrictions so moving parts accurately reflect their real-world range of motion.
- **Verification:** Always check timeline health (`HealthyFeatureHealthState`), run `design.analyzeInterference` on moving parts, and verify visually with screenshots.
- **Never auto-save** a Fusion document unless explicitly asked by the user.
