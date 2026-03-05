# 04 — Steering System

## Overview

The steering system uses Ackermann geometry with direct mechanical linkage — no power assist. This is a standard racing kart steering layout adapted for street use.

```
STEERING SYSTEM LAYOUT (Top View)

                    FRONT
                      |
    ┌─── left ────────┼────────── right ───┐
    │                 │                     │
    │   spindle       │        spindle      │
    │   ┌───┐    tie rod L    ┌───┐        │
    │   │ L │◄═══════╪═══════►│ R │        │
    │   └─┬─┘        │        └─┬─┘        │
    │     │     steering arm    │           │
    │     │       ┌───┐         │           │
    │     └───────┤ S ├─────────┘           │
    │             └─┬─┘                     │
    │               │  steering shaft       │
    │               │                       │
    │             ┌─┴─┐                     │
    │             │ W │  steering wheel     │
    │             └───┘                     │
    │                                       │
    └───────────────────────────────────────┘
```

## Ackermann Geometry

### Why Ackermann?

When a kart turns, the inside wheel traces a tighter circle than the outside wheel. Ackermann geometry angles the steering arms so the inside wheel turns more than the outside wheel, reducing tire scrub.

### Geometry Calculation

```
Given:
  Wheelbase (L)    = 1050 mm
  Front track (T)  = 1100 mm
  Kingpin spacing   = 900 mm  (distance between kingpin centers)

Ackermann angle (α):
  tan(α) = (kingpin spacing / 2) / wheelbase
  tan(α) = 450 / 1050
  α = arctan(0.4286)
  α = 23.2°

The steering arms must point inward at 23.2° from the
lateral axis (line connecting both kingpins) when the
wheels are pointing straight ahead.
```

### Steering Geometry Parameters

| Parameter | Value | Notes |
|---|---|---|
| Kingpin inclination (KPI) | 8° | Inward tilt of kingpin axis |
| Caster angle | 12° | Rearward tilt of kingpin axis |
| Camber (static) | 0° | Perpendicular to ground at rest |
| Toe (static) | 1mm toe-out | Each wheel 0.5mm outward |
| Ackermann angle | 23.2° | Steering arm angle |
| Maximum steering angle (inner) | 35° | Full lock |
| Maximum steering angle (outer) | 28° | Full lock (Ackermann effect) |
| Steering ratio | 1:1 | Direct — no reduction |

## Components

### Steering Wheel

| Parameter | Value |
|---|---|
| Diameter | 280 mm |
| Type | Flat, round profile |
| Material | Purchase aftermarket kart steering wheel |
| Hub pattern | 3-bolt, M5 on 35mm PCD |
| Alternative | Fabricate from 10mm steel rod, bent to circle, welded to center hub |

**Fabrication alternative**: Bend a 10mm mild steel rod into a 280mm circle. Weld three 6mm spokes to a center hub plate (50mm diameter, 6mm thick, with 3x M5 holes on 35mm PCD and a central 20mm bore with keyway or pinch bolt).

### Steering Shaft

| Parameter | Value |
|---|---|
| Material | Mild steel bright bar (cold drawn) |
| Diameter | 20 mm |
| Length | 400 mm |
| Bottom end | Welded to steering arm cross piece |
| Top end | Keyway or flat for steering wheel hub |
| Surface finish | Ground (purchase as "bright bar") |

### Steering Column Support

The steering shaft passes through two bearings mounted on the frame at node N9.

| Parameter | Value |
|---|---|
| Bearing type | 6204-2RS (sealed deep groove) |
| Bearing ID | 20 mm |
| Bearing OD | 47 mm |
| Bearing width | 14 mm |
| Quantity | 2 (upper and lower) |
| Bearing spacing | 100 mm apart |
| Column angle | 25° from vertical |

**Bearing housing fabrication:**
1. Cut two pieces of 50mm OD tube, 20mm long
2. Bore the ID to 47mm to accept bearing OD (use lathe)
3. Weld to a mounting plate that bolts to the frame at N9
4. Press bearings in after welding (never weld with bearings installed)

Alternative: Use two UCF204 flange bearings (20mm bore) bolted to a bracket.

### Tie Rods

| Parameter | Value |
|---|---|
| Material | 8mm mild steel rod |
| Length | 480 mm (adjustable with rod-ends) |
| Rod ends | M8 male rod-end bearing (SA8T/K) |
| Quantity | 2 rod-ends per tie rod, 2 tie rods total = 4 rod-ends |
| Thread | M8 x 1.25 |
| Adjustment | ±15mm per side by threading rod-ends in/out |

**Tie rod fabrication:**
1. Cut 8mm round bar to 440mm length
2. Thread both ends M8 x 1.25 for 20mm
3. Screw rod-end bearings onto each end
4. Lock with M8 jam nuts

Toe adjustment is done by threading the rod-ends in or out equally on both tie rods.

### Steering Arms

The steering arms connect the tie rods to the spindles.

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Length | 80 mm (from kingpin center to tie rod hole) |
| Width | 25 mm |
| Tie rod hole | 8mm diameter |
| Mounting | Welded to spindle bracket |
| Angle | 23.2° inward from lateral axis (Ackermann) |

### Steering Column Cross Piece

At the bottom of the steering shaft, a horizontal cross piece transmits rotation to the tie rods.

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Shape | T-shaped or straight bar |
| Width | 200 mm (100mm each side of shaft) |
| Hole spacing | 100mm from center to each tie rod connection |
| Tie rod holes | 8mm diameter |
| Connection to shaft | Welded to shaft bottom |

```
CROSS PIECE DETAIL (Top View)

         tie rod L           tie rod R
            ◄──── 100mm ────►
            ○────────┬────────○
                     │
                     │ steering shaft
                     │
                     ●
              (shaft center)
```

## Assembly Procedure

1. Install bearings into column housing (press fit)
2. Slide steering shaft through bearings
3. The cross piece (welded to shaft bottom) should be below the lower bearing
4. Attach steering wheel to shaft top with pinch bolt or key
5. Attach tie rods to cross piece using M8 bolts with nyloc nuts
6. Attach other end of tie rods to steering arms on spindles
7. Set toe: measure distance between front of tires and back of tires. Back should be 2mm more than front (1mm toe-out per side)
8. Lock all jam nuts

## Fasteners for Steering System

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Bearing housing bolts | M8 x 25mm | 8.8 | 4 | Column mount to frame |
| Tie rod to cross piece | M8 x 30mm | 8.8 | 2 | Cross piece ends |
| Tie rod to steering arm | M8 x 30mm | 8.8 | 2 | Steering arm ends |
| Steering wheel bolts | M5 x 20mm | 8.8 | 3 | Wheel hub to shaft |
| Nyloc nuts | M8 | 8 | 4 | All tie rod connections |
| Jam nuts | M8 | 8 | 4 | Tie rod adjustment lock |
| Flat washers | M8 | — | 8 | All tie rod connections |
