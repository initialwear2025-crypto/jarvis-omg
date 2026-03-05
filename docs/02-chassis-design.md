# 02 — Chassis Design

## Design Philosophy

The frame follows the same proportions as a professional racing kart chassis (Tony Kart / OTK style) but is designed for mild steel ERW tube instead of chromoly. The key geometry — waist narrowing, front hoop shape, rear axle cassette position — mirrors racing kart practice to preserve the handling characteristics.

All dimensions assume the kart is sitting on a flat surface at ride height.

## Coordinate System

- **X-axis**: Longitudinal (positive = forward, 0 = rear axle centerline)
- **Y-axis**: Lateral (positive = driver's left, 0 = centerline)
- **Z-axis**: Vertical (positive = up, 0 = ground)

All tube positions are defined by their start and end node coordinates.

## Node Map

Nodes are numbered reference points where tubes meet or change direction.

```
TOP VIEW — Node Layout

     N1────────────N2
    / |              | \
   /  |              |  \
  N3  |              |  N4
  |   N5────────────N6   |
  |  /                \  |
  | /                  \ |
  N7        N9         N8
  |        /  \          |
  |      N10  N11        |
  |       |    |         |
  N12─────N13──N14──────N15
  |       |    |         |
  |      N16  N17        |
  |       |    |         |
  N18────N19───N20──────N21
         |      |
        N22────N23

Front = Top of diagram
Rear = Bottom of diagram
```

### Node Coordinates

| Node | X (mm) | Y (mm) | Z (mm) | Description |
|---|---|---|---|---|
| N1 | 1050 | -350 | 80 | Front left bumper mount |
| N2 | 1050 | 350 | 80 | Front right bumper mount |
| N3 | 950 | -550 | 80 | Front left frame corner |
| N4 | 950 | 550 | 80 | Front right frame corner |
| N5 | 900 | -280 | 80 | Front left inner rail start |
| N6 | 900 | 280 | 80 | Front right inner rail start |
| N7 | 650 | -550 | 80 | Left side rail mid-front |
| N8 | 650 | 550 | 80 | Right side rail mid-front |
| N9 | 700 | 0 | 80 | Steering column mount (top frame) |
| N10 | 600 | -150 | 80 | Left waist rail start |
| N11 | 600 | 150 | 80 | Right waist rail start |
| N12 | 400 | -550 | 80 | Left side rail mid-seat |
| N13 | 400 | -200 | 80 | Left seat rail |
| N14 | 400 | 200 | 80 | Right seat rail |
| N15 | 400 | 550 | 80 | Right side rail mid-seat |
| N16 | 200 | -200 | 80 | Left rear seat rail |
| N17 | 200 | 200 | 80 | Right rear seat rail |
| N18 | 100 | -550 | 80 | Left rear frame corner |
| N19 | 100 | -200 | 80 | Left rear inner rail |
| N20 | 100 | 200 | 80 | Right rear inner rail |
| N21 | 100 | 550 | 80 | Right rear frame corner |
| N22 | 0 | -200 | 185 | Left rear bearing mount |
| N23 | 0 | 200 | 185 | Right rear bearing mount |

Note: Z=80 is the main frame rail height. The rear bearing mounts (N22, N23) are at Z=185 to align the axle centerline at 185mm above ground for proper ground clearance with rear tires.

## Tube Inventory

### Main Frame Rails (32mm OD x 2mm wall)

| Label | From | To | Length | Bends | Description |
|---|---|---|---|---|---|
| M1 | N3 | N7 | 300 mm | None | Left front side rail |
| M2 | N4 | N8 | 300 mm | None | Right front side rail |
| M3 | N7 | N12 | 250 mm | None | Left mid side rail |
| M4 | N8 | N15 | 250 mm | None | Right mid side rail |
| M5 | N12 | N18 | 300 mm | None | Left rear side rail |
| M6 | N15 | N21 | 300 mm | None | Right rear side rail |
| M7 | N5 | N10 | 320 mm | 1x 15° | Left inner rail (front to waist) |
| M8 | N6 | N11 | 320 mm | 1x 15° | Right inner rail (front to waist) |
| M9 | N10 | N13 | 205 mm | None | Left waist-to-seat rail |
| M10 | N11 | N14 | 205 mm | None | Right waist-to-seat rail |
| M11 | N13 | N16 | 200 mm | None | Left seat rail |
| M12 | N14 | N17 | 200 mm | None | Right seat rail |
| M13 | N16 | N19 | 100 mm | None | Left rear inner rail |
| M14 | N17 | N20 | 100 mm | None | Right rear inner rail |

### Front Hoop (32mm OD x 2mm wall)

| Label | From | To | Length | Bends | Description |
|---|---|---|---|---|---|
| F1 | N1 | N3 | 250 mm | 1x 30° | Left front hoop section |
| F2 | N1 | N5 | 220 mm | 1x 20° | Left front hoop inner |
| F3 | N2 | N4 | 250 mm | 1x 30° | Right front hoop section |
| F4 | N2 | N6 | 220 mm | 1x 20° | Right front hoop inner |
| F5 | N1 | N2 | 700 mm | 1x continuous arc R=400 | Front hoop cross tube |

Note: F1-F4 and F5 form a single continuous front hoop. In practice, this is bent from a single piece of tube approximately 1800mm long with multiple bends. See fabrication instructions.

### Cross Tubes (28mm OD x 2mm wall)

| Label | From | To | Length | Bends | Description |
|---|---|---|---|---|---|
| C1 | N3 | N5 | 270 mm | None | Front left cross brace |
| C2 | N4 | N6 | 270 mm | None | Front right cross brace |
| C3 | N7 | N9 | 570 mm | None | Steering column cross tube |
| C4 | N9 | N8 | 570 mm | None | Steering column cross tube R |
| C5 | N10 | N11 | 300 mm | None | Waist cross tube |
| C6 | N12 | N13 | 350 mm | None | Left seat cross tube |
| C7 | N14 | N15 | 350 mm | None | Right seat cross tube |
| C8 | N13 | N14 | 400 mm | None | Seat front cross tube |
| C9 | N16 | N17 | 400 mm | None | Seat rear cross tube |
| C10 | N18 | N19 | 350 mm | None | Left rear cross tube |
| C11 | N20 | N21 | 350 mm | None | Right rear cross tube |
| C12 | N19 | N20 | 400 mm | None | Rear cross tube (main) |

### Rear Bearing Mount Structure (32mm OD x 2mm wall)

| Label | From | To | Length | Bends | Description |
|---|---|---|---|---|---|
| R1 | N19 | N22 | 220 mm | 1x 25° | Left bearing mount upright |
| R2 | N20 | N23 | 220 mm | 1x 25° | Right bearing mount upright |
| R3 | N22 | N23 | 400 mm | None | Rear bearing cross tube |
| R4 | N18 | N22 | 400 mm | 1x 15° | Left rear diagonal brace |
| R5 | N21 | N23 | 400 mm | 1x 15° | Right rear diagonal brace |

### Engine Mount Rails (28mm OD x 2mm wall)

| Label | From | To | Length | Bends | Description |
|---|---|---|---|---|---|
| E1 | N19 | (rear) | 200 mm | None | Left engine mount rail, extends rearward from N19 |
| E2 | N20 | (rear) | 200 mm | None | Right engine mount rail, extends rearward from N20 |
| E3 | — | — | 300 mm | None | Engine mount cross tube (connects E1, E2 at 100mm back) |

The engine mount plate bolts to the top of E1, E2, and E3.

## Frame Diagrams

### Top View

```
                    FRONT
                      |
         N1══════════F5══════════N2
        / ║                      ║ \
       /  ║                      ║  \
     N3───C1──N5          N6──C2───N4
      |        ║          ║        |
     M1       M7          M8      M2
      |        ║          ║        |
     N7───────C3───N9───C4────────N8
      |        ║          ║        |
     M3       M9         M10      M4
      |        ║          ║        |
     N12──C6──N10──C5──N11──C7──N15
      |        ║          ║        |
     M5       M11        M12      M6
      |        |    C8     |        |
      |       N13════════N14       |
      |        |    C9     |        |
      |       N16════════N17       |
      |        |          |        |
     N18──C10─N19──C12──N20──C11──N21
               ║          ║
              R1          R2
               ║          ║
              N22═══R3══N23
               |          |
              E1    E3   E2
               |──────────|

  ═══ = 32mm main tube        ─── = 28mm cross tube
```

### Side View (Left)

```
                FRONT                              REAR
                  |                                  |
    Z(mm)         |                                  |
    200 ─         |                                 N22 ─── engine
                  |                              ╱   |      mount
    150 ─         |                            ╱     |
                  |                          ╱       |
    100 ─         |                        ╱         |
                  N1─────────────────────N18         |
     80 ─    ════╪══════════════════════╪════        |
                  |    main frame rail   |           |
     50 ─    ────ground clearance────────────────────|──
              front                                rear
      0 ─    ═══════════════════════════════════════════
                  |                                  |
              X=1050                             X=0 (rear axle)
```

### Front View

```
                    550mm          550mm
               ◄──────────►  ◄──────────►
                      │              │
    Z(mm)        N3   │    N1───N2   │   N4
    100 ─         ╲   │   ╱ ╲  ╱ ╲  │  ╱
                   ╲  │  ╱   ╲╱   ╲ │ ╱
     80 ─    ═══════╲═╪═╱════════════╪╱═══════
                     ╲│╱              │
     50 ─             │               │
                      │               │
      0 ─    ═══╤═════╧═══════════════╧═════╤═══
              tire                         tire
               ◄──────────── 1100mm ────────────►
                         front track
```

## Gussets and Reinforcements

Add 3mm mild steel plate gussets at these locations:

| Location | Gusset Size | Shape | Purpose |
|---|---|---|---|
| N3 (front left corner) | 60 x 60 mm | Triangle | Side rail to front hoop |
| N4 (front right corner) | 60 x 60 mm | Triangle | Side rail to front hoop |
| N7 (left mid joint) | 60 x 60 mm | Triangle | Side rail to cross tube |
| N8 (right mid joint) | 60 x 60 mm | Triangle | Side rail to cross tube |
| N18 (left rear corner) | 80 x 80 mm | Triangle | Side rail to rear cross |
| N21 (right rear corner) | 80 x 80 mm | Triangle | Side rail to rear cross |
| N22 (left bearing mount) | 80 x 60 mm | Triangle | Bearing mount to diagonal |
| N23 (right bearing mount) | 80 x 60 mm | Triangle | Bearing mount to diagonal |
| N9 (steering column mount) | 60 x 50 mm | Plate | Column bracket reinforcement |

Total gussets: 9 pieces, all cut from 3mm mild steel plate.

## Bearing Mount Plates

At N22 and N23, weld flat 6mm mild steel plates to receive the rear axle bearing carriers.

| Parameter | Value |
|---|---|
| Plate size | 100 mm wide x 80 mm tall |
| Plate thickness | 6 mm |
| Bolt pattern | 4x M10 holes on 75mm x 55mm rectangle |
| Material | Mild steel plate |

These plates must be welded with the bolt holes precisely aligned so the axle runs true. Use the axle with bearings installed as an alignment fixture during welding.

## Steering Column Mount

At node N9, a 28mm tube stub (50mm long) is welded at 25° from vertical, angled toward the driver. A 20mm ID bearing housing is welded or bolted to this stub to receive the steering shaft.

| Parameter | Value |
|---|---|
| Column angle | 25° from vertical |
| Stub tube | 28mm OD x 50mm long |
| Bearing | 6204-2RS (20mm ID x 47mm OD) |
| Quantity | 2 bearings (top and bottom of column) |

## Seat Mount Tabs

Weld 3mm steel tabs (30mm x 50mm with M8 hole) at:
- N13 left and right (2 tabs)
- N16 left and right (2 tabs)
- C8 center (1 tab for rear seat stay)

Total: 5 seat mount tabs.

## Summary

| Category | Count | Total Length (approx) |
|---|---|---|
| 32mm main tubes | 19 pieces | ~6,200 mm |
| 28mm cross tubes | 15 pieces | ~4,500 mm |
| Total tube | 34 pieces | ~10,700 mm |
| Gussets (3mm plate) | 9 pieces | ~0.05 m² plate |
| Bearing mount plates (6mm) | 2 pieces | 100x80mm each |
| Seat tabs (3mm) | 5 pieces | 30x50mm each |

Purchase: 2x 6m lengths of 32mm tube, 1x 6m length of 28mm tube, plus offcuts for adjustments.
