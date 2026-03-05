# JARVIS OMG — Master Blueprint

This is the master assembly document. It provides the build sequence and links to every engineering section. Follow the sections in order — each depends on the previous.

---

## Build Sequence Overview

```
Phase 1: FRAME
  01-specifications  →  Define all dimensions
  02-chassis-design  →  Design every tube
  03-frame-fabrication → Cut, bend, weld the frame

Phase 2: FRONT END
  04-steering-system →  Steering column, tie rods
  05-front-spindles  →  Spindles, kingpins, hubs

Phase 3: REAR END
  06-rear-axle       →  Live axle, bearings, hubs
  07-engine-mount    →  Engine mount plate
  08-chain-drive     →  Sprockets, chain, tensioner

Phase 4: CONTROLS
  09-brake-system    →  Hydraulic brake
  10-pedals-controls →  Throttle, brake pedal

Phase 5: DRIVER INTERFACE
  11-seat-system     →  Seat mounting
  12-floor-pan       →  Floor pan installation

Phase 6: FINISHING
  13-body-bumpers    →  Bumpers and nerf bars
  14-graphics-livery →  Paint and decals

Phase 7: REFERENCE
  15-teardown-guide  →  Disassembly instructions
  16-3d-model-views  →  Visual reference diagrams
```

---

## Critical Cross-References

These dimensions depend on each other. Confirm them before cutting:

| Dimension | Defined In | Used In |
|---|---|---|
| Wheelbase (1050mm) | 01-specifications | 02-chassis, 04-steering |
| Front track (1100mm) | 01-specifications | 02-chassis, 04-steering, 05-spindles |
| Rear track (1200mm) | 01-specifications | 02-chassis, 06-rear-axle |
| Steering column angle (25°) | 04-steering | 02-chassis (column mount tube) |
| Rear axle height (185mm CL) | 06-rear-axle | 02-chassis (rear bearing mounts) |
| Engine sprocket position | 07-engine-mount | 08-chain-drive (alignment) |
| Master cylinder position | 09-brake-system | 10-pedals (pushrod length) |
| Seat position | 11-seat-system | 02-chassis (seat rails), 12-floor-pan |

---

## Phase 1: Frame

### [01 — Specifications](docs/01-specifications.md)
Overall kart dimensions, weight targets, center of gravity, driver size range, performance targets, and material availability in Pakistani markets.

### [02 — Chassis Design](docs/02-chassis-design.md)
Complete tube-by-tube specification of the frame. Every tube is labeled with diameter, wall thickness, length, bend angles, and weld joint locations. Includes top-view, side-view, and front-view ASCII diagrams.

### [03 — Frame Fabrication](docs/03-frame-fabrication.md)
Step-by-step instructions for building the frame: jig setup, tube cutting order, bending sequence, tack welding order, full welding, and alignment verification.

---

## Phase 2: Front End

### [04 — Steering System](docs/04-steering-system.md)
Complete Ackermann steering geometry design. Steering wheel, column, bearings, tie rods, and steering arms. Full geometry calculations.

### [05 — Front Spindles](docs/05-front-spindles.md)
Custom fabricated spindle assemblies. Stub axles, kingpin brackets, steering arm attachment, wheel bearings, and hub design. This is the most precision-critical fabrication in the build.

---

## Phase 3: Rear End

### [06 — Rear Axle](docs/06-rear-axle.md)
Live axle drivetrain. Axle shaft, bearing carriers, keyways, sprocket carrier, brake disc mount, and rear wheel hubs.

### [07 — Engine Mount](docs/07-engine-mount.md)
Universal adjustable engine mount plate for Honda GX200 and 212cc clone engines. Slotted holes for chain tension adjustment.

### [08 — Chain Drive](docs/08-chain-drive.md)
Complete chain drive system. Sprocket sizing, gear ratio calculations, chain tensioner, and chain guard.

---

## Phase 4: Controls

### [09 — Brake System](docs/09-brake-system.md)
Rear hydraulic disc brake. Master cylinder, brake disc, caliper, pedal linkage, line routing, and bleeding procedure.

### [10 — Pedals & Controls](docs/10-pedals-controls.md)
Throttle pedal with cable linkage, brake pedal with hydraulic pushrod, pedal pivots, return springs, and engine kill switch.

---

## Phase 5: Driver Interface

### [11 — Seat System](docs/11-seat-system.md)
Seat mounting brackets, adjustment slots, rear seat stays, and compatibility with standard fiberglass kart seats.

### [12 — Floor Pan](docs/12-floor-pan.md)
Sheet metal floor pan. Material, thickness, mounting pattern, and cutout locations.

---

## Phase 6: Finishing

### [13 — Body & Bumpers](docs/13-body-bumpers.md)
Front bumper hoop, rear bumper, side nerf bars. All bolt-on for easy replacement.

### [14 — Graphics & Livery](docs/14-graphics-livery.md)
Racing green and black paint scheme. Surface prep, primer, paint system, number panels, and powder coating option.

---

## Phase 7: Reference

### [15 — Teardown Guide](docs/15-teardown-guide.md)
Complete disassembly sequence for maintenance, transport, or rebuild. Inspection checklist included.

### [16 — 3D Model Views](docs/16-3d-model-views.md)
ASCII art diagrams showing isometric, top, side, and exploded views of the completed kart with labeled components.

---

## Data Files

| File | Use |
|---|---|
| [tube-cut-list.csv](data/tube-cut-list.csv) | Print this and use it as your cutting checklist |
| [fastener-database.csv](data/fastener-database.csv) | Buy all fasteners before starting assembly |
| [parts-list.csv](data/parts-list.csv) | Master shopping list with cost estimates |
