# 05 — Front Spindles

## Overview

The front spindles are the most precision-critical fabricated components on the kart. Each spindle assembly consists of a C-bracket (yoke) that pivots on a kingpin, a stub axle that carries the wheel bearing and hub, and a steering arm that connects to the tie rod.

```
SPINDLE ASSEMBLY (Front View — Left Side)

                  kingpin bolt
                      │
         frame        │
         mount ──►  ┌─┴─┐ ◄── upper bracket
         tab        │   │
                    │   │  kingpin axis
                    │   │  (8° KPI)
                    │   │
         mount ──►  └─┬─┘ ◄── lower bracket
         tab          │
                      │
              ┌───────┴───────┐
              │   C-bracket   │
              │   (yoke)      │
              └───────┬───────┘
                      │
               ┌──────┴──────┐
               │  stub axle  │──── wheel bearing
               │  (17mm)     │──── wheel hub
               └─────────────┘──── wheel + tire
```

## C-Bracket (Yoke) Design

The C-bracket is the main structural piece of each spindle. It is fabricated from 6mm mild steel plate.

### Dimensions

```
C-BRACKET (Side View)

    ┌──── 40mm ────┐
    │               │
    │   ○ kingpin   │ ─── 12mm hole
    │   hole (top)  │         ▲
    │               │         │
    ├───────────────┤        100mm
    │               │     (kingpin
    │               │      spacing)
    │               │         │
    │   ○ kingpin   │         ▼
    │   hole (btm)  │ ─── 12mm hole
    │               │
    └───────┬───────┘
            │
            │ 50mm extension
            │ downward for
            │ stub axle mount
            │
      ┌─────┴─────┐
      │  stub axle │
      │  boss      │
      └────────────┘
```

| Parameter | Value |
|---|---|
| Material | Mild steel plate, 6mm thick |
| Overall height | 160 mm |
| Width | 40 mm |
| Kingpin hole diameter | 12.1 mm (for M12 bolt) |
| Kingpin hole spacing | 100 mm center-to-center |
| Stub axle boss | 30mm diameter, 25mm long, bored 17mm |
| Stub axle boss position | 50mm below lower kingpin hole |
| Weight per bracket | ~0.4 kg |

### Fabrication

1. **Cut** two plates 160mm x 40mm from 6mm plate (one left, one right)
2. **Mark** kingpin hole centers: 30mm from top edge, centered on width. Second hole 100mm below first
3. **Drill** 12.1mm holes for kingpin bolts (use drill press, center punch first)
4. **Mark** stub axle boss location: centered, 50mm below lower kingpin hole
5. **Fabricate stub axle boss**: Turn a piece of 30mm round bar on lathe. Bore center to 17mm. Length 25mm
6. **Weld** stub axle boss to the C-bracket plate at the marked location
7. **Weld** steering arm to C-bracket (see below for angle)

## Stub Axle

The stub axle is a short shaft that passes through the C-bracket boss and carries the wheel bearing and hub.

| Parameter | Value |
|---|---|
| Material | EN8 (1045 steel), ground bar |
| Diameter | 17 mm |
| Total length | 90 mm |
| Shoulder | 20mm OD x 3mm wide (retains inner bearing race) |
| Thread (outboard end) | M12 x 1.25, 15mm long |
| Retention | Castle nut + cotter pin |

### Fabrication

1. **Cut** 17mm EN8 bar to 95mm (5mm extra for facing)
2. **Face** both ends on lathe
3. **Turn** shoulder: at 25mm from inboard end, turn down to create a 20mm OD shoulder, 3mm wide
4. **Thread** outboard end: M12 x 1.25 for 15mm
5. **Polish** bearing surface to smooth finish

```
STUB AXLE (Section View)

    inboard          outboard
       │                  │
       ▼                  ▼
  ┌────┬──┬───────────────┬────┐
  │    │  │               │    │  M12 thread
  │17mm│  │    17mm       │12mm│
  │    │  │               │    │
  └────┴──┴───────────────┴────┘
    25mm 3mm     47mm       15mm
         ▲
     shoulder (20mm OD)
```

## Wheel Bearings

| Parameter | Value |
|---|---|
| Bearing type | 6203-2RS (sealed deep groove) |
| Bearing ID | 17 mm |
| Bearing OD | 40 mm |
| Bearing width | 12 mm |
| Quantity | 2 per wheel, 4 total for front |
| Fit | Press fit OD into hub, sliding fit on stub axle |

## Front Wheel Hubs

The front wheel hubs can be purchased (standard 17mm kart front hubs) or fabricated.

### Fabricated Hub Design

| Parameter | Value |
|---|---|
| Material | Mild steel or aluminum |
| OD | 75 mm |
| ID (bearing bore) | 40 mm (press fit for 6203 bearing) |
| Length | 60 mm |
| Wheel bolt pattern | 3x M8 on 58mm PCD (or match your rims) |
| Bearing pockets | 2x 40mm bore, 12mm deep, from each end |
| Spacer between bearings | 36mm internal spacer tube |

### Fabrication

1. **Chuck** 75mm round bar in lathe
2. **Face** and cut to 60mm length
3. **Bore** center to 40mm for bearing OD, 12mm deep from each end
4. **Leave** 36mm unbored in the middle (or bore to 30mm for spacer tube clearance)
5. **Drill** wheel stud holes: 3x M8 on 58mm PCD, equally spaced at 120°
6. **Make** internal spacer tube: 30mm OD x 17mm ID x 36mm long (keeps bearings spaced apart)

## Kingpin

The kingpin is simply an M12 grade 10.9 bolt with appropriate bushings.

| Parameter | Value |
|---|---|
| Bolt | M12 x 130mm, grade 10.9 |
| Bushing | Bronze bushing, 12mm ID x 16mm OD x 15mm long |
| Quantity per side | 1 bolt, 2 bushings, 2 washers, 1 nyloc nut |
| Total | 2 bolts, 4 bushings, 4 washers, 2 nyloc nuts |

### Kingpin Installation

The frame has two mounting tabs at each front corner (welded during frame fabrication). The C-bracket fits between these tabs, with the kingpin bolt passing through:

```
upper tab → washer → bronze bushing → C-BRACKET → bronze bushing → washer → lower tab → nyloc nut
```

The bronze bushings allow the C-bracket to rotate smoothly on the kingpin.

### Frame Mounting Tabs

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Size | 40mm x 30mm |
| Hole | 12.1mm |
| Spacing | 100mm vertical (matches C-bracket holes) |
| Weld to | Front frame corners at N3/N7 and N4/N8 areas |
| Tab pairs | 2 per side (upper and lower), 4 tabs total per side, 8 total |

**Critical**: The tab pairs must be aligned vertically. Use the M12 bolt as an alignment fixture when welding. The bolt must pass cleanly through both tabs before welding the second tab.

### Kingpin Inclination and Caster

The kingpin axis is NOT vertical. The mounting tabs must be positioned to create:

| Angle | Value | How to Achieve |
|---|---|---|
| Kingpin inclination (KPI) | 8° inward | Offset upper tab 14mm inward vs lower tab |
| Caster | 12° rearward | Offset upper tab 21mm rearward vs lower tab |

```
KPI OFFSET (Front View)

         upper tab
            │  14mm offset inward
            ▼─────►
            ○
            │\
            │ \  kingpin axis (8° from vertical)
            │  \
            │   \
            │    \
            ○ ◄── lower tab (reference position)
```

## Steering Arm Attachment

The steering arm is welded to the bottom of the C-bracket, pointing rearward and inward at the Ackermann angle.

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Length | 80 mm from kingpin centerline |
| Width | 25 mm |
| Angle | 23.2° inward from lateral axis |
| Tie rod hole | 8.1mm (for M8 bolt) |
| Hole position | 80mm from kingpin center |

```
STEERING ARM ANGLE (Top View — Left Spindle)

                FRONT
                  │
                  │ 23.2°
         ────────○╲──────── lateral axis
         kingpin  │ ╲
         center   │  ╲  steering arm
                  │   ╲
                  │    ○ tie rod hole
                  │
                REAR
```

Both left and right steering arms angle inward toward the rear axle. This is the Ackermann geometry.

## Assembly Sequence

1. Weld kingpin mounting tabs to frame (during frame fabrication, Step 6)
2. Weld steering arm to C-bracket at correct angle
3. Weld stub axle boss to C-bracket
4. Press stub axle into boss (or weld if preferred)
5. Install kingpin bolt through upper tab → bushings → C-bracket → lower tab
6. Tighten nyloc nut — the C-bracket should rotate freely with no play
7. Press bearings into wheel hub
8. Slide hub onto stub axle
9. Install spacer tube between bearings
10. Thread castle nut onto stub axle, tighten, insert cotter pin

## Fasteners for Spindle System

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Kingpin bolt | M12 x 130mm | 10.9 | 2 | Kingpin pivot |
| Kingpin nyloc nut | M12 | 10 | 2 | Kingpin pivot |
| Kingpin washers | M12 flat | — | 4 | Between tabs and bushings |
| Bronze bushings | 12mm ID x 16mm OD x 15mm | — | 4 | Kingpin pivot |
| Castle nut | M12 | 8 | 2 | Stub axle retention |
| Cotter pin | 3.2 x 32mm | — | 2 | Castle nut lock |
| Wheel bearings | 6203-2RS | — | 4 | Front hubs |
