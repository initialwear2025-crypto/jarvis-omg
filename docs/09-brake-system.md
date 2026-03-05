# 09 — Brake System

## Overview

The kart uses a single rear hydraulic disc brake. Rear-only braking is standard for karts — the rear axle carries most of the weight (especially under deceleration weight transfer is less extreme at kart speeds) and a single rear disc provides adequate stopping power for the speed range of this kart.

```
BRAKE SYSTEM LAYOUT

    brake pedal ──► master cylinder ──► brake line ──► caliper ──► disc on axle
        │                │                                │
     pivot bolt      pushrod              flexible hose    brake pads
     return spring   reservoir                             clamp on disc
```

## Brake Disc

| Parameter | Value |
|---|---|
| Outer diameter | 200 mm |
| Inner diameter | 100 mm |
| Thickness | 4 mm |
| Material | Mild steel plate (or purchase kart/ATV disc) |
| Mount pattern | 4x M6 on 66mm PCD |
| Mount location | Right rear wheel hub |

### Fabricated Disc

1. **Cut** 200mm diameter circle from 4mm mild steel plate (use plasma cutter, or drill center hole and cut on lathe, or use jigsaw)
2. **Cut** 100mm center hole
3. **Drill** 4x M6.5mm bolt holes on 66mm PCD
4. **Face** both sides flat on lathe (critical — disc must be flat within 0.2mm)
5. **Deburr** all edges
6. **DO NOT paint** the braking surfaces

**Purchase alternative**: Chinese ATV brake disc, 200mm, 4-bolt pattern. Available on AliExpress or in Lahore auto parts markets. Approximate cost: PKR 800-1500.

## Brake Caliper

| Parameter | Value |
|---|---|
| Type | Single-piston hydraulic |
| Piston diameter | 32 mm |
| Pad type | Scooter/ATV brake pads |
| Mount | 2-bolt, custom bracket |
| Recommended | Chinese ATV front caliper (most common and cheapest) |

**Source**: Purchase a Chinese quad/ATV hydraulic caliper. These are available in Lahore auto markets (Shah Alam Market area, ATV/quad parts shops) for PKR 1000-2500. They come with pads and bleed nipple.

### Caliper Bracket

The caliper must be positioned so the pads straddle the disc at the correct radius.

| Parameter | Value |
|---|---|
| Material | 6mm mild steel plate |
| Shape | L-bracket |
| Bracket width | 40mm |
| Height | 80mm |
| Mount to frame | 2x M8 bolts to rear axle bearing mount area |
| Mount to caliper | Match caliper bolt pattern (typically 2x M8, ~84mm spacing) |

```
CALIPER BRACKET (Side View)

    frame mount ──►  ┌────────┐
                     │        │
                     │  ○  ○  │ ◄── caliper bolts
                     │        │
                     └────┬───┘
                          │
                     ┌────┴───┐
                     │  ○  ○  │ ◄── frame mount bolts
                     └────────┘
```

### Fabrication

1. Cut L-bracket from 6mm plate: 80mm vertical x 60mm horizontal x 40mm wide
2. Drill caliper mount holes to match your caliper (measure the caliper, do not guess)
3. Drill frame mount holes: 2x M8, spacing to match frame
4. **Critical**: Test fit before final welding/bolting. The disc must sit centered in the caliper gap

## Master Cylinder

| Parameter | Value |
|---|---|
| Type | Hydraulic master cylinder |
| Bore diameter | 12.7mm (1/2") |
| Stroke | 25mm minimum |
| Reservoir | Integral or remote |
| Recommended | Motorcycle rear brake master cylinder |

**Source**: Honda CD70 or CG125 rear brake master cylinder. Available at any motorcycle parts shop in Pakistan. Cost: PKR 500-1500.

| Specification | Value |
|---|---|
| Mounting | 2x M6 bolts |
| Pushrod connection | Clevis pin to brake pedal arm |
| Outlet | M10 x 1.0 banjo fitting (standard motorcycle) |
| Reservoir cap | Built-in with rubber diaphragm |

### Master Cylinder Mounting Position

Mount the master cylinder on the frame near the brake pedal, oriented so the pushrod connects directly to the pedal arm.

| Parameter | Value |
|---|---|
| Location | Left frame rail, near node N12 area |
| Height | Level with brake pedal pivot or slightly higher |
| Orientation | Pushrod pointing toward brake pedal |
| Mount bracket | 3mm steel L-bracket, welded to frame rail |

## Brake Line

| Parameter | Value |
|---|---|
| Material | Flexible braided hydraulic brake hose |
| Fitting | M10 x 1.0 banjo fittings (both ends) |
| Length | ~1200mm (from master cylinder to caliper, routed along frame) |
| Routing | Along left frame rail, cross under to right side at rear |

**Source**: Purchase motorcycle brake hose with banjo fittings from motorcycle parts shop. Specify length needed.

### Brake Line Routing

1. From master cylinder, route hose along left frame rail
2. Secure with cable clips (P-clips) every 200mm — use rubber-lined clips
3. Cross under frame at rear cross tube (C12)
4. Connect to caliper on right side of axle
5. Ensure no sharp bends (minimum bend radius 50mm)
6. Ensure hose does not contact any moving parts (chain, axle, wheels)

## Brake Pedal

See [10-pedals-controls.md](10-pedals-controls.md) for full pedal design. Key parameters for brake system integration:

| Parameter | Value |
|---|---|
| Pedal leverage ratio | 5:1 |
| Pedal travel | 40mm at foot pad |
| Pushrod travel | 8mm at master cylinder |
| Pushrod length | ~120mm (adjustable with clevis) |
| Clevis pin | 6mm diameter |

### Leverage Ratio

```
Pedal leverage = pedal pad distance from pivot / pushrod distance from pivot
              = 200mm / 40mm
              = 5 : 1

Master cylinder force = Pedal force × leverage ratio
With 150N foot force: MC force = 150 × 5 = 750N

Hydraulic pressure = Force / MC piston area
MC piston area = π × (12.7/2)² = 126.7 mm²
Pressure = 750 / 126.7 = 5.92 MPa (860 psi)

Caliper clamping force = Pressure × caliper piston area
Caliper piston area = π × (32/2)² = 804 mm²
Clamping force = 5.92 × 804 = 4,760N (per pad)

This is more than adequate for a 175kg kart at 65 km/h.
```

## Brake Fluid

| Parameter | Value |
|---|---|
| Type | DOT 3 or DOT 4 |
| Quantity | ~50ml for the system |
| Source | Any auto parts shop |

## Bleeding Procedure

1. Fill master cylinder reservoir with DOT 3/4 fluid
2. Attach a clear tube to the caliper bleed nipple
3. Place the other end of the tube in a jar with some brake fluid
4. Pump brake pedal slowly 5 times, hold on the 5th pump
5. While holding pedal, crack open bleed nipple 1/4 turn
6. Air bubbles will exit through tube. Close nipple before pedal reaches bottom
7. Release pedal, let master cylinder refill
8. Repeat steps 4-7 until no air bubbles are visible
9. Top off master cylinder reservoir
10. Test: pedal should feel firm, not spongy. If spongy, bleed again

## Fasteners for Brake System

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Caliper bracket to frame | M8 x 25mm | 8.8 | 2 | Bracket mount |
| Caliper to bracket | M8 x 35mm | 8.8 | 2 | Caliper mount |
| Master cylinder mount | M6 x 20mm | 8.8 | 2 | MC bracket |
| Banjo bolts | M10 x 1.0 | — | 2 | Brake line fittings |
| Crush washers (copper) | M10 | — | 4 | Banjo bolt sealing |
| Clevis pin | 6mm x 25mm | — | 1 | Pushrod to pedal |
| Cotter pin | 1.6 x 20mm | — | 1 | Clevis pin retention |
| P-clips (rubber lined) | 10mm | — | 6 | Brake line routing |
| Brake disc bolts | M6 x 16mm CSK | 8.8 | 4 | Disc to hub |
| Nyloc nuts | M8 | 8 | 4 | Caliper and bracket |
| Flat washers | M8 | — | 8 | All M8 connections |
