# 10 — Pedals & Controls

## Overview

The kart has two pedals: brake (left foot) and throttle (right foot). Both are floor-mounted, pivoting on the same cross-shaft or individual pivot bolts.

```
PEDAL LAYOUT (Top View — Driver's Perspective)

         LEFT FOOT              RIGHT FOOT
    ┌──────────────┐      ┌──────────────┐
    │              │      │              │
    │    BRAKE     │      │   THROTTLE   │
    │    PEDAL     │      │    PEDAL     │
    │              │      │              │
    │   ┌──────┐   │      │   ┌──────┐   │
    │   │ pad  │   │      │   │ pad  │   │
    │   └──┬───┘   │      │   └──┬───┘   │
    │      │       │      │      │       │
    │   ┌──┴───┐   │      │   ┌──┴───┐   │
    │   │pivot │   │      │   │pivot │   │
    │   └──────┘   │      │   └──────┘   │
    └──────────────┘      └──────────────┘

    ◄──── 120mm ────►      ◄──── 120mm ────►
              ◄── 50mm gap ──►
```

## Brake Pedal

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Pedal arm length | 250 mm (pivot to foot pad) |
| Pedal arm width | 30 mm |
| Foot pad | 80mm x 60mm, welded to arm top |
| Pivot to pushrod distance | 50 mm |
| Leverage ratio | 250/50 = 5:1 |
| Travel at foot pad | 40 mm |
| Pushrod travel | 8 mm |

### Pedal Arm Design

```
BRAKE PEDAL (Side View)

                       foot pad (80x60mm)
                       ┌─────────┐
                       │  ////// │ ◄── anti-slip surface
                       └────┬────┘
                            │
                            │  250mm pedal arm
                            │
                            │
               pushrod ─────┤ ◄── 50mm from pivot
               connection   │
                       ┌────┴────┐
                       │  pivot  │ ◄── M10 bolt + bronze bushing
                       └─────────┘
                            │
                       return spring
```

### Fabrication

1. **Cut** pedal arm: 250mm x 30mm from 6mm plate
2. **Cut** foot pad: 80mm x 60mm from 3mm plate
3. **Weld** foot pad to arm at 90° angle, at the top end
4. **Drill** pivot hole: 10.5mm (for M10 bolt), at bottom of arm
5. **Drill** pushrod hole: 6.1mm (for clevis pin), 50mm from pivot center
6. **Weld** anti-slip ridges on foot pad (small beads of weld in parallel lines)
7. **Install** bronze bushing in pivot hole: 10mm ID x 14mm OD x 12mm long

## Throttle Pedal

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Pedal arm length | 200 mm |
| Pedal arm width | 30 mm |
| Foot pad | 80mm x 60mm |
| Cable attachment | 30mm from pivot |
| Travel at foot pad | 30 mm |
| Cable pull | ~15 mm |

### Throttle Cable Connection

The throttle cable runs from the pedal to the carburetor throttle lever on the engine.

```
THROTTLE CABLE ROUTING

    throttle    cable    frame rail    cable    carburetor
    pedal ──────────────────────────────────────► throttle
    arm                                           lever
    (pull)    cable sheath secured              (pull)
              with P-clips every 200mm
```

| Parameter | Value |
|---|---|
| Cable type | Bicycle brake cable + housing |
| Cable length | ~900mm |
| Housing length | ~800mm |
| Pedal end | Cable clamped to pedal arm with M5 bolt and cable clamp |
| Engine end | Cable clamped to carburetor throttle lever |
| Routing | Along right frame rail |

## Pedal Pivot Mount

Both pedals pivot on individual M10 bolts mounted on a pedal bracket welded to the frame cross tube C8 (seat front cross tube).

### Pedal Bracket

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Shape | Inverted U-bracket |
| Width | 290mm (spans both pedals + gap) |
| Height | 50mm (sides) |
| Depth | 40mm (top) |
| Mount | Weld to frame cross tube C8, or bolt with 2x M8 |

```
PEDAL BRACKET (Front View)

    ┌──────────────────────────────────┐
    │            top plate             │
    ├────┐                        ┌────┤
    │    │                        │    │
    │    │  ○ brake     throt ○   │    │
    │    │  pivot       pivot     │    │
    │    │                        │    │
    └────┘                        └────┘
     side                          side

    ◄──────────── 290mm ──────────────►
```

### Pivot Bolt Assembly

Each pedal uses:

| Component | Size | Qty per pedal |
|---|---|---|
| Pivot bolt | M10 x 60mm, grade 8.8 | 1 |
| Bronze bushing | 10mm ID x 14mm OD x 12mm | 1 (in pedal arm) |
| Flat washer | M10 | 2 |
| Nyloc nut | M10 | 1 |
| Spacer tube | 14mm OD x 10.1mm ID x varies | As needed |

## Return Springs

### Brake Pedal Return Spring

| Parameter | Value |
|---|---|
| Type | Extension spring |
| Free length | 60mm |
| Wire diameter | 1.5mm |
| OD | 12mm |
| Spring rate | ~3 N/mm |
| Preload | ~10N |
| Hook ends | Both ends |

One end hooks to pedal arm (below pivot), other end hooks to frame or pedal bracket.

### Throttle Pedal Return Spring

| Parameter | Value |
|---|---|
| Type | Extension spring |
| Free length | 50mm |
| Wire diameter | 1.2mm |
| OD | 10mm |
| Spring rate | ~2 N/mm |
| Preload | ~8N |

The throttle pedal must always return to idle when the foot is lifted. The return spring is a safety-critical component.

## Engine Kill Switch

A kill switch immediately stops the engine. This is a safety requirement.

| Parameter | Value |
|---|---|
| Type | Momentary push button, normally open |
| Rating | 12V 5A minimum |
| Location | Steering wheel or left side of frame near driver's hand |
| Wiring | Connects engine ignition wire to ground when pressed |

### Wiring

The GX200 has a single ignition kill wire (usually a yellow or black wire near the ignition coil).

1. Run a wire from the engine kill wire to the kill switch
2. Run a second wire from the kill switch to the engine frame (ground)
3. When the button is pressed, it grounds the ignition → engine stops
4. Release button → engine can be restarted

| Wire | Length | Gauge |
|---|---|---|
| Kill wire to switch | ~1200mm | 18 AWG |
| Switch to ground | ~300mm | 18 AWG |

Secure wires along frame with cable ties. Keep away from exhaust.

## Pedal Stop Bolts

Install stop bolts to limit pedal travel and prevent over-extension.

| Parameter | Value |
|---|---|
| Brake pedal stop | M8 x 30mm bolt threaded into pedal bracket, adjustable |
| Throttle pedal stop | M8 x 30mm bolt, limits wide-open-throttle travel |

## Fasteners for Pedals & Controls

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Brake pedal pivot | M10 x 60mm | 8.8 | 1 | Brake pedal |
| Throttle pedal pivot | M10 x 60mm | 8.8 | 1 | Throttle pedal |
| Pivot nyloc nuts | M10 | 8 | 2 | Pedal pivots |
| Pivot washers | M10 flat | — | 4 | Pedal pivots |
| Bronze bushings | 10x14x12mm | — | 2 | Pedal pivot holes |
| Pedal bracket bolts | M8 x 25mm | 8.8 | 2 | Bracket to frame (if bolted) |
| Pedal stop bolts | M8 x 30mm | 8.8 | 2 | Travel limiters |
| Cable clamp bolt | M5 x 16mm | 8.8 | 1 | Throttle cable to pedal |
| Kill switch screws | M4 x 10mm | — | 2 | Switch to mount bracket |
| P-clips | 6mm | — | 4 | Cable routing |
