---
name: teardrop-holes
description: >-
  Rules for converting horizontal/side-printed through-holes and heatset insert
  pockets into printable teardrop profiles to avoid overhang droop and
  deformation. Load when modeling horizontal bores, cross-holes, or
  side-oriented insert pockets in 3D-printed Fusion 360 parts.
---

# Teardrop Holes Skill

When a hole or heatset insert pocket is oriented **horizontally (parallel to the build plate)** in the planned print orientation, convert its top overhang into a teardrop profile so it prints cleanly without supports or top-layer droop on a Bambu X2D.

> Always pair with [`hardware-standards`](../hardware-standards/SKILL.md) and [`hardware.md`](../../../hardware.md) for base hole and insert pocket diameters.

## When to Apply

- **Apply to:**
  - Horizontal through-holes (bolt/screw clearance holes, wire channels, alignment bores).
  - Horizontal/side-oriented heatset insert pockets (keeps the bore round enough on the sides/bottom for even knurl engagement while relieving top droop).
- **Do not apply to:**
  - Vertical holes (Z-axis aligned during printing).
  - Precision bearing press-fit bores (e.g. `608ZZ`) or smooth sliding-axle bores that require continuous 360° radial contact — consider reorienting the part or using supports/reaming instead.
  - Countersinks/counterbores where a teardrop apex would compromise fastener head seating (unless truncated/relieved carefully or oriented vertically).

## Geometry Rules

1. **Base circle:** Keep the full circular diameter from `hardware.md` (e.g. clearance hole or insert pocket diameter: `OD − 0.5 mm` for ≤ M3, `OD − 0.75 mm` for > M3) on the lower portion and sides.
2. **Tangent roof:** Draw two straight lines tangent to the upper sides of the circle at **`45°` from vertical** (i.e. `45°` overhang relative to the print bed), angled upward toward the **+Z (top)** direction of the planned print orientation.
3. **Apex:**
   - **Standard teardrop:** Extend the tangent lines until they meet at a pointed apex.
   - **Truncated / flattened teardrop:** When vertical wall thickness or clearance above the hole is tight, cap the apex with a short horizontal bridge flat (short enough to bridge cleanly without sagging) instead of letting the point break through or weaken the wall.
4. **Heatset insert pockets:** Keep the teardrop relief focused on the top roof only so the brass insert still gets solid contact around most of its circumference, and preserve the **full-OD × `0.5 mm` starter counterbore**, **ooze-relief depth**, and **screw-tip clearance bore** rules from `hardware-standards`.

## Parametric Construction

- Drive the teardrop sketch from the same Fusion User Parameters as the round hole (e.g. `hole_dia`, `teardrop_angle = 45 deg`).
- Do **not** hard-code apex height — compute it from the hole radius and tangent angle (for a `45°` standard teardrop, apex height from center is `r * sqrt(2)`).
- Always remember Fusion API units: lengths are `cm` (`mm / 10.0`) and angles are `radians`.
- Confirm the teardrop points **upward** relative to the intended print orientation, not rotated arbitrarily.
