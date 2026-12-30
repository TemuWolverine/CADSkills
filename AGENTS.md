# CAD / Fusion 360 Workspace Rules

This workspace holds shared hardware standards and design conventions for 3D-printable and CNC-milled Fusion 360 projects (e.g. BadgerBot / BadgerCatapult).

## Always Use Hardware Standards

Before creating or editing holes, pockets, heatset inserts, fasteners, bearings, or servo mounts in Fusion 360, read `.agents/skills/hardware-standards/SKILL.md` and `hardware.md` and use the exact verified dimensions listed in `hardware.md` instead of guessing defaults.

## Design Conventions

- **Parametric first:** Define key dimensions in Fusion User Parameters (`design.userParameters`) using expressions where practical.
- **Units:** Fusion's UI is `mm`; Fusion's internal API lengths are `cm` (`mm / 10.0`) and angles are `radians` (never double-convert angular parameters!).
- **Printability:** Design flat parts with minimal/no supports, put screw-tip relief bores under heatset inserts so bolts never bottom out, and separate curved features (e.g. ball cups) when it makes printing stronger/cleaner.
- **Verification:** Always check timeline health (`HealthyFeatureHealthState`), run `design.analyzeInterference` on moving parts, and verify visually with screenshots.
- **Never auto-save** a Fusion document unless explicitly asked by the user.
