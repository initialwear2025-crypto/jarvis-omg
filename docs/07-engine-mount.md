# 07 — Engine Mount

## Overview

The engine mount is a flat steel plate with slotted holes, bolted to the engine mount rails (E1, E2, E3) at the rear of the chassis. Slotted holes allow the engine to slide forward/backward for chain tension adjustment.

```
ENGINE MOUNT PLATE (Top View)

              FRONT (toward driver)
                    │
    ┌───────────────┼───────────────┐
    │               │               │
    │   ╔═══╗       │       ╔═══╗   │  ◄── frame mount slots
    │   ║   ║       │       ║   ║   │      (slotted, 30mm long)
    │   ╚═══╝       │       ╚═══╝   │
    │               │               │
    │       ○───────┼───────○       │  ◄── engine bolt holes
    │       │       │       │       │      (match GX200 pattern)
    │       │       │       │       │
    │       ○───────┼───────○       │
    │               │               │
    │   ╔═══╗       │       ╔═══╗   │  ◄── frame mount slots
    │   ║   ║       │       ║   ║   │
    │   ╚═══╝       │       ╚═══╝   │
    │               │               │
    └───────────────┼───────────────┘
                    │
              REAR (away from driver)

    Overall: 250mm wide x 200mm long
```

## Mount Plate Design

| Parameter | Value |
|---|---|
| Material | Mild steel plate |
| Thickness | 6 mm |
| Width | 250 mm |
| Length | 200 mm |
| Weight | ~2.4 kg |

## Honda GX200 / 212cc Clone Bolt Pattern

The Honda GX200 and most Chinese 212cc clones (Ducar, Lifan, Predator) share the same base bolt pattern.

| Parameter | Value |
|---|---|
| Bolt pattern | 4 holes in rectangular pattern |
| Hole spacing (longitudinal) | 75.3 mm |
| Hole spacing (lateral) | 80.5 mm |
| Bolt size | M8 (8mm clearance holes in plate) |
| Bolt length | M8 x 25mm (from below plate, into engine base) |

### Engine Bolt Hole Coordinates

Origin = center of bolt pattern

| Hole | X (mm) | Y (mm) |
|---|---|---|
| A (front-left) | -37.6 | -40.3 |
| B (front-right) | -37.6 | +40.3 |
| C (rear-left) | +37.6 | -40.3 |
| D (rear-right) | +37.6 | +40.3 |

Drill these as 8.5mm holes (0.5mm clearance for M8 bolts).

## Frame Mount Slots

The plate attaches to the engine mount rails with slotted holes that allow 30mm of fore-aft adjustment for chain tension.

| Parameter | Value |
|---|---|
| Slot width | 10.5mm (for M10 bolts) |
| Slot length | 30mm |
| Number of slots | 4 (two per side) |
| Slot spacing (lateral) | 200mm (matching E1-E2 rail spacing) |
| Slot spacing (longitudinal) | 140mm |

### Slot Coordinates

Origin = center of plate

| Slot | X (mm) | Y (mm) |
|---|---|---|
| S1 (front-left) | -70 | -100 |
| S2 (front-right) | -70 | +100 |
| S3 (rear-left) | +70 | -100 |
| S4 (rear-right) | +70 | +100 |

## Chain Alignment

The engine output shaft sprocket must align with the rear axle sprocket. Both sprockets must be in the same plane.

```
CHAIN ALIGNMENT (Top View)

    engine sprocket          rear sprocket
         ○ ─────────────────── ○
         │                     │
    engine shaft          rear axle
         │                     │
    ◄────┤                     ├────►
   output side             sprocket carrier
```

### Alignment Procedure

1. Install engine on mount plate loosely (bolts finger-tight)
2. Install engine sprocket on output shaft
3. Install rear sprocket on axle carrier
4. Place straightedge across both sprocket faces
5. Adjust engine position laterally until straightedge sits flat on both sprockets
6. Tighten engine bolts
7. Adjust chain tension by sliding plate in slots (chain should have 10-15mm deflection at midpoint)
8. Tighten frame mount bolts

### Engine Position

| Parameter | Value |
|---|---|
| Engine output shaft height | ~95mm above mount plate |
| Rear axle height above mount plate | Variable (depends on mount rail height) |
| Chain line offset from centerline | ~80mm to left (driver's left) |
| Engine-to-axle center distance | ~300mm |

## Vibration Isolation (Optional)

For street use, rubber isolation mounts reduce vibration transfer to the frame.

| Parameter | Value |
|---|---|
| Mount type | Rubber bobbin mount, M8 thread |
| Quantity | 4 |
| Load rating | 15-25 kg each |
| Installation | Replace direct M10 bolts with rubber bobbins between plate and frame rails |

**Note**: Rubber mounts allow slight engine movement. Re-check chain alignment after installing rubber mounts and after the first hour of operation.

## Throttle Cable Routing

| Parameter | Value |
|---|---|
| Cable type | Motorcycle throttle cable or bicycle brake cable |
| Cable length | ~800mm (from throttle pedal to carburetor) |
| Routing | Along left frame rail, secured with cable ties every 200mm |
| Carburetor connection | Standard GX200 throttle lever |
| Pedal connection | See [10-pedals-controls.md](10-pedals-controls.md) |

## Fabrication Steps

1. **Cut** 6mm plate to 250mm x 200mm
2. **Mark** all hole and slot positions using coordinates above
3. **Center punch** all hole positions
4. **Drill** engine bolt holes: 8.5mm
5. **Cut slots**: Drill two 10.5mm holes at each slot end (30mm apart), then remove material between with jigsaw or angle grinder. File smooth
6. **Deburr** all holes and edges
7. **Test fit** engine on plate to verify bolt alignment
8. **Paint** plate with zinc primer before installation

## Fasteners for Engine Mount

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Engine bolts | M8 x 25mm | 8.8 | 4 | Engine base to plate |
| Engine bolt washers | M8 flat | — | 4 | Under bolt heads |
| Engine lock washers | M8 spring | — | 4 | Between flat washer and plate |
| Frame mount bolts | M10 x 35mm | 8.8 | 4 | Plate to frame rails |
| Frame mount nyloc | M10 | 8 | 4 | Under frame rails |
| Frame mount washers | M10 flat | — | 8 | Under heads and nuts |
