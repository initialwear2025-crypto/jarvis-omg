# 08 — Chain Drive

## Overview

The chain drive transmits power from the engine output shaft to the rear axle. This design uses #420 chain, which is commonly available in Pakistan through motorcycle parts markets.

## Chain Specification

| Parameter | Value |
|---|---|
| Chain type | #420 (12.7mm pitch, 7.75mm roller diameter) |
| Breaking strength | ~3,500 kg (typical quality chain) |
| Width (inner) | 6.35 mm |
| Availability | Motorcycle parts markets — used on Chinese mini-bikes and some 70cc bikes |

**Alternative**: #428 chain (12.7mm pitch, 8.51mm roller width) is more commonly available (used on Honda CD70, CG125). It is wider but same pitch. Use #428 if #420 is difficult to source, but match sprockets to chain pitch and width.

## Sprocket Sizing

### Engine Sprocket (Driver)

| Parameter | Value |
|---|---|
| Teeth | 10T |
| Bore | 3/4" (19.05mm) with keyway — matches GX200 output shaft |
| Chain pitch | #420 |
| Type | Bolt-on or set-screw |

The GX200 output shaft is 3/4" (19.05mm) diameter with a 3/16" keyway. Sprockets for this shaft are widely available.

### Rear Sprocket (Driven)

| Parameter | Value |
|---|---|
| Teeth | 65T (primary recommendation) |
| Bore | 30mm or bolt-on to sprocket carrier |
| Chain pitch | #420 |
| Bolt pattern | 4x M6 on 80mm PCD (matches sprocket carrier) |

### Gear Ratio Calculation

```
Gear ratio = Driven teeth / Driver teeth
           = 65 / 10
           = 6.5 : 1

GX200 specs:
  Max RPM (governed) = 3600 RPM
  Output shaft       = direct (no gearbox)

Rear tire diameter = 11 inches = 279mm
Tire circumference = π × 279 = 876mm = 0.876m

Wheel RPM = Engine RPM / Gear ratio
          = 3600 / 6.5
          = 554 RPM

Speed = Wheel RPM × Tire circumference / 1000 × 60
      = 554 × 0.876 / 1000 × 60
      = 29.1 m/min...

Corrected:
Speed (km/h) = (Wheel RPM × Tire circumference in meters × 60) / 1000
             = (554 × 0.876 × 60) / 1000
             = 29.1 km/h at 3600 RPM (governed)

With governor removed (max ~5500 RPM):
Speed = (846 × 0.876 × 60) / 1000
      = 44.5 km/h
```

### Ratio Options

| Engine Sprocket | Rear Sprocket | Ratio | Top Speed (governed) | Top Speed (ungoverned) | Use Case |
|---|---|---|---|---|---|
| 10T | 72T | 7.2:1 | 26 km/h | 40 km/h | Maximum torque, hill climbing |
| 10T | 65T | 6.5:1 | 29 km/h | 44 km/h | **Recommended street ratio** |
| 10T | 60T | 6.0:1 | 31 km/h | 48 km/h | Flat terrain, higher speed |
| 12T | 60T | 5.0:1 | 37 km/h | 58 km/h | High speed, flat only |
| 12T | 54T | 4.5:1 | 42 km/h | 64 km/h | Race setup, strong engine only |

**Recommendation**: Start with 10T/65T (6.5:1). This gives good acceleration and reasonable top speed. Change rear sprocket to adjust — the sprocket carrier makes this easy.

## Chain Length Calculation

```
Chain length (in links) = (2 × C / P) + (N1/2 + N2/2) + (P × (N2 - N1)²) / (4π² × C)

Where:
  C = center distance between sprockets = 300mm
  P = chain pitch = 12.7mm
  N1 = driver teeth = 10
  N2 = driven teeth = 65

Chain length = (2 × 300 / 12.7) + (10/2 + 65/2) + (12.7 × (65-10)²) / (4 × 9.87 × 300)
             = 47.2 + 37.5 + 3.3
             = 88 links

Round to nearest even number: 88 links

Purchase chain with 90-92 links (extra for adjustment and master link).
```

## Chain Tensioner

A chain tensioner takes up slack and prevents chain derailment.

### Design: Adjustable Idler Roller

```
CHAIN TENSIONER (Side View)

         chain (top run)
    ═══════════════════════════
                 │
                 │  spring pressure
                 ▼
              ┌─────┐
              │  ○  │  ◄── idler roller (nylon or steel)
              └──┬──┘
                 │
              ┌──┴──┐
              │pivot│  ◄── tensioner arm
              └──┬──┘
                 │
              ┌──┴──┐
              │mount│  ◄── bolts to frame
              └─────┘
```

| Parameter | Value |
|---|---|
| Roller diameter | 30mm |
| Roller width | 10mm |
| Roller material | Nylon or steel with bearing |
| Roller bearing | 608-2RS (8mm ID) |
| Arm length | 80mm |
| Arm material | 6mm mild steel plate |
| Spring | Small extension spring, ~15N |
| Mount | M8 bolt to engine mount rail |
| Position | Under the slack (bottom) run of chain |

### Fabrication

1. **Roller**: Turn from nylon bar — 30mm OD, 10mm wide, 8mm center bore. Or use a standard skateboard wheel on a 608 bearing
2. **Arm**: Cut 80mm x 20mm from 6mm plate. Drill 8mm hole at one end (roller), 8mm hole at other end (pivot)
3. **Mount bracket**: Small L-bracket welded to engine mount rail
4. **Assembly**: Roller on 8mm bolt through arm end, arm pivots on 8mm bolt through bracket, spring pulls arm upward against chain

## Chain Guard

A chain guard prevents fingers and clothing from contacting the chain.

| Parameter | Value |
|---|---|
| Material | 1mm mild steel sheet or 1.5mm aluminum |
| Shape | U-channel covering top run of chain |
| Width | 30mm (inside) — wider than chain |
| Length | 250mm (covers sprocket-to-sprocket span) |
| Mount | 2x M6 bolts to frame/engine mount |

### Fabrication

1. Cut sheet to 70mm x 250mm
2. Bend into U-channel: 20mm sides, 30mm bottom
3. Drill 2x M6 mounting holes
4. Bolt to engine mount rail with standoffs

## Sprocket Mounting

### Engine Sprocket
1. Slide sprocket onto GX200 output shaft
2. Align with rear sprocket (same plane)
3. Tighten set screw or bolt
4. Verify with straightedge across both sprocket faces

### Rear Sprocket
1. Bolt sprocket to sprocket carrier using 4x M6 bolts
2. Install carrier on axle at KW2 position
3. Tighten grub screws
4. Install key

## Chain Installation

1. Route chain over engine sprocket and rear sprocket
2. Join chain with master link
3. Adjust engine mount plate position in slots until chain has 10-15mm deflection at midpoint when pressed with finger
4. Tighten all engine mount bolts
5. Adjust tensioner spring to maintain light contact with bottom run
6. Verify chain alignment with straightedge
7. Apply chain lube

## Maintenance

- Check chain tension before every ride
- Lubricate chain every 2-3 rides (motorcycle chain lube or motor oil)
- Replace chain when it has stretched beyond tensioner adjustment range
- Inspect sprocket teeth for wear — hooked teeth indicate replacement needed

## Fasteners for Chain Drive

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Sprocket to carrier bolts | M6 x 20mm | 8.8 | 4 | Rear sprocket |
| Sprocket nyloc nuts | M6 | 8 | 4 | Rear sprocket |
| Chain master link | #420 | — | 1 | Chain joining |
| Tensioner pivot bolt | M8 x 30mm | 8.8 | 1 | Tensioner arm |
| Tensioner roller bolt | M8 x 25mm | 8.8 | 1 | Roller axle |
| Tensioner nyloc nuts | M8 | 8 | 2 | Tensioner |
| Chain guard bolts | M6 x 16mm | 8.8 | 2 | Guard to frame |
