# Verified Hardware Standards & Inventory

> Replace any `TBD` entries with measurements taken from your actual stock (digital calipers recommended).

## Heatset Inserts (Brass, Knurled)

| Size | Measured OD | Height / Length | Pocket Hole Dia | Pocket Depth | Screw-Tip Relief | Status |
| :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| **M2** | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | Needs measurement |
| **M3** | `4.1 mm` | `TBD` | **`3.6 mm`** | `TBD` | `3.4 mm` clearance beyond pocket | OD measured; length TBD |
| **M4** | `5.9 mm` | `TBD` | **`5.15 mm`** | `TBD` | `TBD` | OD measured; length TBD |
| **M5** | `7.0 mm` | `4.0 mm` | **`6.25 mm`** | **`5.0 mm`** | `5.4 mm` clearance to `10.0 mm` total | Verified (`BadgerCatapult`) |

> **Pocket rule:** Add a **starter counterbore** at the entry face sized to the **full measured `OD × 0.5 mm` deep** to help position the insert during installation. Size the main pocket hole diameter to **`OD − 0.5 mm` for M3 and smaller**, and **`OD − 0.75 mm` for inserts larger than M3** (M4, M5, etc.), so the insert melts into the plastic for a strong knurl bite. Make the insert pocket `~0.8–1.0 mm` deeper than the insert height for melt/ooze relief, and add a clearance bore deeper than that so longer bolts never bottom out inside the plastic.

## Standard Fasteners & Clearances

| Size | Clearance Hole | Socket Head Counterbore (Dia × Depth) | Countersink 90° ISO 10642 (Dia) | Hex Nut Across Flats |
| :--- | ---: | :--- | ---: | ---: |
| **M2** | `2.2 mm` | `4.2 mm × 2.2 mm` | `4.0 mm` | `4.0 mm` |
| **M3** | `3.4 mm` | `6.2 mm × 3.2 mm` | `6.0 mm` | `5.5 mm` |
| **M4** | `4.2 mm` | `7.6 mm × 4.2 mm` | `8.0 mm` | `7.0 mm` |
| **M5** | `5.4 mm` | `9.2 mm × 5.2 mm` | **`10.0 mm`** (`2.3 mm` chamfer from `5.4 mm`) | `8.0 mm` |
| **M6** | `6.4 mm` | `11.0 mm × 6.2 mm` | `12.0 mm` | `10.0 mm` |

## Confirmed Hardware on Hand

- **M2.5 Countersunk Phillips Drive Head Screws:** `4 mm`, `8 mm`
- **M3 Countersunk Phillips Drive Head Screws:** `5 mm`, `10 mm`, `20 mm`
- **M5 Countersunk Phillips Drive Head Screws:** `12 mm`, `16 mm`, `30 mm` (`M5 × 16 mm` used with the `7.0 × 4.0 mm` M5 heatset inserts through `8 mm` base plate, `8 mm` protrusion into mating frame)
- **M5 Dome Socket Head Screws:** `20 mm`, `30 mm`, `40 mm`
- **`8 mm × 70 mm` M6 Shoulder Bolt** — `~5.5 mm` socket head, **`70.0 mm` smooth `8 mm` shoulder**, **`~10 mm` M6 threaded stub** (`~85.5–86.5 mm` overall).
- **`M6 × 115 mm` Bolts + M6 Hex Nuts** — used for throwing-arm horn band anchor and front frame cross-brace anchor.
- **34 mm EVA Foam Cat Toy Balls** — forgiving cup ID: `44 mm` (`5 mm` radial clearance).

## Bearings

| Bearing | OD | ID | Width | 3D-Print Press-Fit Pocket OD | Retaining Lip ID |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **608ZZ / 608-2RS** | `22.0 mm` | `8.0 mm` | `7.0 mm` | `22.2 mm` | `17.0 mm` |

## Servos

| Model | Body (L × W × H) | Flange Hole Spacing (L × W) | Mount Hole Dia | Notes |
| :--- | :--- | :--- | ---: | :--- |
| **MG996R / MG995 (360° or 180°)** | `41.0 × 20.4 × 43.0 mm` | `48.5 × 10.0 mm` | `4.2 mm` (`M4`) | Power at `6V` via `≥3A` UBEC (e.g. Hobbywing 3A) |
| **SG90 / MG90S (Micro)** | `23.2 × 12.6 × 23.0 mm` | `28.0 mm` (center-to-center) | `2.2 mm` (`M2`) | Best kept at `5V` |

## 3D-Printing Tolerances

- **Moving/sliding axle clearance:** `+0.35 mm` on diameter (`8.35 mm` bore for `8 mm` shaft)
- **General moving-part clearance:** `0.4 mm`
- **CNC aluminum spur gear backlash (`m = 2.0 mm`):** `0.12 mm`
