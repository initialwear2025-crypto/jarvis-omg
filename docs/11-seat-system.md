# 11 — Seat System

## Overview

The seat system supports a standard fiberglass kart seat or a fabricated aluminum/steel seat. The mounting system uses adjustable brackets welded to the frame, allowing 80mm of fore-aft adjustment.

## Seat Options

### Option A: Fiberglass Kart Seat (Recommended)

| Parameter | Value |
|---|---|
| Type | Standard fiberglass racing kart seat |
| Size | Medium (for 60-85 kg drivers) or Large (for 80-100 kg) |
| Width | 310-340 mm |
| Height | 340 mm backrest |
| Source | Import from AliExpress or kart parts supplier |
| Cost | PKR 3,000-8,000 |

### Option B: Fabricated Aluminum Seat

| Parameter | Value |
|---|---|
| Material | 1.5mm aluminum sheet |
| Base width | 320 mm |
| Backrest height | 350 mm |
| Construction | Bent and riveted from flat sheet |

Fabrication: Cut aluminum sheet to pattern, bend sides up 90°, bend backrest at 100° from base. Rivet corners with 4mm pop rivets. Add foam padding.

### Option C: Fabricated Steel Seat Frame + Cushion

| Parameter | Value |
|---|---|
| Frame material | 20mm OD x 1.5mm wall tube |
| Frame shape | Bucket outline |
| Covering | Plywood base + foam + vinyl |

## Mounting System

The seat mounts to the frame at 5 points using the seat tabs welded during frame fabrication (see [02-chassis-design.md](02-chassis-design.md)).

```
SEAT MOUNTING (Top View)

              FRONT
                │
        ┌───────┼───────┐
        │       │       │
        │  ○────┼────○  │  ◄── front mount tabs (at N13, N14)
        │  │    │    │  │
        │  │  SEAT   │  │
        │  │    │    │  │
        │  ○────┼────○  │  ◄── rear mount tabs (at N16, N17)
        │       │       │
        └───────┼───────┘
                │
           ┌────┴────┐
           │  ○      │     ◄── rear seat stay (at C8 center)
           └─────────┘
                │
              REAR
```

### Mount Tab Dimensions

| Parameter | Value |
|---|---|
| Tab material | 3mm mild steel plate |
| Tab size | 30mm x 50mm |
| Hole pattern | Single 8.5mm hole + 30mm slot |
| Slot orientation | Fore-aft (allows 80mm adjustment) |
| Tab quantity | 4 side tabs + 1 rear stay tab = 5 total |

### Seat Struts

Two aluminum or steel flat bars connect the seat sides to the frame tabs.

| Parameter | Value |
|---|---|
| Material | 30mm x 3mm mild steel flat bar |
| Length | ~150mm each (depends on seat shape) |
| Holes | 8.5mm at each end |
| Quantity | 4 (2 per side, front and rear) |

### Rear Seat Stay

A single diagonal strut supports the top of the seat backrest, preventing it from flexing rearward.

| Parameter | Value |
|---|---|
| Material | 20mm OD x 1.5mm wall tube or 25mm x 3mm flat bar |
| Length | ~250mm (from frame tab to seat back) |
| Upper mount | Bolts to seat back using seat's existing holes or drilled holes |
| Lower mount | Bolts to rear tab on cross tube C8 |

## Seat Position

| Parameter | Value |
|---|---|
| Seat front edge | 480mm from rear axle centerline (at X=480) |
| Seat centerline | On kart centerline (Y=0) |
| Seat base height | 80mm above ground (rests on frame rails) |
| Backrest angle | 10-15° reclined from vertical |
| Adjustment range | ±40mm fore-aft (80mm total) |

### Adjustment

To adjust seat position:
1. Loosen 4 side strut bolts (M8)
2. Slide seat forward or backward in slots
3. Re-tighten bolts
4. Check that driver's feet reach pedals comfortably and arms can reach steering wheel

## Padding (for fabricated seats)

| Parameter | Value |
|---|---|
| Material | Closed-cell foam (EVA or PE) |
| Thickness | 15-20mm |
| Coverage | Seat base and backrest |
| Attachment | Contact adhesive |

## Fasteners for Seat System

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Seat strut bolts | M8 x 30mm | 8.8 | 8 | Strut to frame tabs (4) + strut to seat (4) |
| Nyloc nuts | M8 | 8 | 8 | All seat bolts |
| Flat washers | M8 | — | 16 | Under all bolt heads and nuts |
| Rear stay bolt | M8 x 25mm | 8.8 | 2 | Stay to frame + stay to seat |
| Rear stay nyloc | M8 | 8 | 2 | Rear stay |
| Rear stay washers | M8 | — | 4 | Rear stay |
