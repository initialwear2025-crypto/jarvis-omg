# 06 — Rear Axle System

## Overview

The kart uses a live (solid) rear axle — both rear wheels are fixed to the axle and rotate together. This is standard racing kart practice. The axle is supported by two bearing carriers bolted to the frame.

```
REAR AXLE ASSEMBLY (Rear View)

   left wheel                                right wheel
      ║                                          ║
      ║    bearing        bearing                ║
   ┌──╫──┐carrier  ┌────┐carrier  ┌────┐    ┌──╫──┐
   │  ║  │  ┌──┐   │sprk│  ┌──┐  │disc│    │  ║  │
   │hub│  ├──┤B ├───┤    ├──┤B ├──┤    ├────┤  │hub│
   │  ║  │  └──┘   │    │  └──┘  │    │    │  ║  │
   └──╫──┘         └────┘        └────┘    └──╫──┘
      ║                                        ║
   ◄──╫── 200mm ──►◄─── 400mm ──►◄── 200mm ──╫──►
      ║            ▲              ▲            ║
      ║         bearing        bearing         ║
      ║         mount L        mount R         ║
      ║                                        ║
      ◄──────────────── 1000mm ────────────────►
                     total axle length
```

## Rear Axle Shaft

| Parameter | Value |
|---|---|
| Material | EN8 (BS 970 080M40) / AISI 1045 |
| Diameter | 30 mm |
| Length | 1000 mm |
| Surface finish | Ground and polished |
| Keyways | 3 locations (see below) |
| Hardness | As-supplied (~220-260 HB), no heat treatment needed |

### Keyway Specifications

| Keyway Location | Distance from Left End | Purpose | Width | Depth | Length |
|---|---|---|---|---|---|
| KW1 | 300 mm | Left wheel hub | 8 mm | 4 mm | 30 mm |
| KW2 | 400 mm | Sprocket carrier | 8 mm | 4 mm | 30 mm |
| KW3 | 700 mm | Right wheel hub / brake disc | 8 mm | 4 mm | 30 mm |

Keys: 8mm x 7mm x 25mm parallel key, mild steel (standard DIN 6885).

### Fabrication

1. **Purchase** 30mm EN8 ground bar, 1050mm length (50mm extra for facing)
2. **Face** both ends on lathe to 1000mm final length
3. **Cut keyways**: Use milling machine with 8mm end mill, or file by hand using a keyway file and guide
4. **Deburr** all keyway edges
5. **Check** straightness: roll axle on flat surface, maximum runout 0.3mm

## Axle Bearings

| Parameter | Value |
|---|---|
| Type | UCP206 pillow block bearing |
| Bore | 30 mm |
| Bolt pattern | 2x M12 holes, 121mm center-to-center |
| Base dimensions | 165mm x 52mm |
| Dynamic load rating | 19.5 kN |
| Quantity | 2 |

UCP206 pillow blocks are standard industrial bearings, widely available in Pakistan at bearing shops. They include a UC206 insert bearing with grub screws for shaft locking, mounted in a cast iron housing.

**Alternative**: If pillow blocks are too bulky, use UCF206 (4-bolt flange bearing, 30mm bore) with a custom mounting plate.

### Bearing Mounting

The pillow blocks bolt to the 6mm bearing mount plates welded to the frame at N22 and N23.

| Parameter | Value |
|---|---|
| Mount plate bolt pattern | 2x M12 on 121mm spacing |
| Bolt | M12 x 40mm, grade 8.8 |
| Nut | M12 nyloc |
| Washers | M12 flat, under bolt head and nut |

### Bearing Position on Axle

| Bearing | Distance from Left End | Purpose |
|---|---|---|
| Left bearing | 200 mm | Main support |
| Right bearing | 600 mm | Main support |

Bearing spacing: 400mm (matches frame bearing mount spacing at N22-N23).

## Rear Wheel Hubs

| Parameter | Value |
|---|---|
| Type | Keyed hub with grub screws |
| Bore | 30 mm with 8mm keyway |
| Flange OD | 80 mm |
| Bolt pattern | 3x M8 on 58mm PCD (match rear rims) |
| Length | 60 mm |
| Material | Mild steel |
| Quantity | 2 |

### Fabricated Hub

1. **Chuck** 80mm round bar in lathe
2. **Face** to 60mm length
3. **Bore** center to 30mm
4. **Cut** 8mm keyway in bore (broach or file)
5. **Drill and tap** 2x M8 grub screw holes at 90° to keyway
6. **Drill** 3x M8 wheel stud holes on 58mm PCD at 120° spacing
7. **Deburr** all edges

### Hub Positioning on Axle

| Hub | Distance from Left End | Notes |
|---|---|---|
| Left hub | 50-100mm | Sets left wheel position, adjustable |
| Right hub | 850-900mm | Sets right wheel position, adjustable |

Final position sets the rear track width to 1200mm (center-to-center of tires).

## Sprocket Carrier

The rear drive sprocket is mounted on a separate carrier that keys to the axle, allowing easy sprocket changes.

| Parameter | Value |
|---|---|
| Bore | 30 mm with 8mm keyway |
| Flange OD | 100 mm |
| Bolt pattern | 4x M6 on 80mm PCD |
| Material | Mild steel |
| Location on axle | 400mm from left end (at KW2) |

The sprocket bolts to this carrier. Different sprockets can be swapped by removing 4 bolts.

### Fabrication

1. **Turn** from 100mm round bar, 15mm thick disc
2. **Bore** center to 30mm with 8mm keyway
3. **Drill** 4x M6 clearance holes on 80mm PCD
4. **Drill and tap** 2x M8 grub screw holes

## Brake Disc Mount

The brake disc is mounted on the right hub or on a dedicated disc carrier at KW3.

**Option A**: Mount disc directly to right wheel hub (drill additional holes in hub flange).

**Option B**: Dedicated disc carrier (same design as sprocket carrier but at KW3 position).

Recommended: Option A (simpler, fewer parts). Drill 4x M6 holes in the right hub flange on a separate PCD from the wheel studs.

| Parameter | Value |
|---|---|
| Disc mount PCD | 66mm (inside the wheel stud PCD) |
| Bolt pattern | 4x M6 countersunk |
| Disc thickness | 4mm |
| Disc OD | 200mm |

## Alignment Procedure

After assembling the axle with bearings, hubs, sprocket carrier, and brake disc:

1. **Install** axle through both pillow blocks loosely (don't tighten grub screws)
2. **Measure** from frame centerline to each hub face — should be equal
3. **Check** axle is perpendicular to frame centerline:
   - Measure from left front spindle mount to left hub: record distance
   - Measure from right front spindle mount to right hub: record distance
   - Both measurements should be equal ±2mm
4. **Tighten** bearing grub screws
5. **Spin** axle by hand — should rotate freely with no tight spots
6. **Lock** hub grub screws and install keys

## Fasteners for Rear Axle

| Fastener | Size | Grade | Qty | Location |
|---|---|---|---|---|
| Bearing mount bolts | M12 x 40mm | 8.8 | 4 | Pillow block to frame |
| Bearing mount nyloc | M12 | 8 | 4 | Pillow block to frame |
| Bearing mount washers | M12 flat | — | 8 | Under heads and nuts |
| Hub grub screws | M8 x 10mm | 12.9 | 4 | Wheel hub locking (2 per hub) |
| Sprocket carrier grubs | M8 x 10mm | 12.9 | 2 | Sprocket carrier locking |
| Sprocket bolts | M6 x 20mm | 8.8 | 4 | Sprocket to carrier |
| Sprocket nyloc | M6 | 8 | 4 | Sprocket to carrier |
| Brake disc bolts | M6 x 16mm CSK | 8.8 | 4 | Disc to hub |
| Parallel keys | 8x7x25mm | — | 3 | KW1, KW2, KW3 |
| Wheel studs/bolts | M8 x 35mm | 10.9 | 6 | Wheel to hub (3 per side) |
