# JARVIS OMG — Open Mechanical Go-Kart

A complete, open-source engineering blueprint for building a street-style go-kart from scratch. Inspired by the geometry and stance of professional Tony Kart racing chassis, but designed entirely for fabrication in a small workshop using common tools and locally available materials.

**This is not a parts catalog for an existing kart. Every component is designed from raw steel, plate, and bar stock.**

---

## Key Specifications

| Parameter | Value |
|---|---|
| Overall Length | 1800 mm |
| Overall Width | 1300 mm |
| Wheelbase | 1050 mm |
| Front Track | 1100 mm |
| Rear Track | 1200 mm |
| Ground Clearance | 50 mm (street setup) |
| Frame Material | Mild steel ERW tube (IS 1239) |
| Main Tube | 32 mm OD x 2 mm wall |
| Rear Axle | 30 mm, EN8 (1045) steel |
| Engine | Honda GX200 / 212cc clone |
| Drive | #420 chain |
| Brakes | Hydraulic rear disc |
| Target Weight | ~75 kg (without driver) |
| Top Speed | ~55-65 km/h |

---

## What You Need

### Tools
- MIG or stick welder (minimum 160A)
- Manual or hydraulic tube bender (for 25-32mm tube)
- Drill press
- Angle grinder with cutting and grinding discs
- Basic lathe (for spindle and hub work)
- Tape measure, square, spirit level
- Welding clamps and flat work surface

### Budget Estimate
Approximately **PKR 80,000 - 120,000** for all materials excluding engine. Engine (Honda GX200 or 212cc clone) adds PKR 25,000 - 45,000.

### Skill Level
Intermediate fabrication skills. You should be comfortable with:
- MIG/stick welding on thin-wall tube
- Reading engineering drawings
- Basic lathe operation
- Using a tube bender

---

## Documentation

### Master Blueprint
- [BLUEPRINT.md](BLUEPRINT.md) — Master document with full assembly sequence

### Engineering Sections
| # | Section | Description |
|---|---|---|
| 01 | [Specifications](docs/01-specifications.md) | Dimensions, weight, CG, performance targets |
| 02 | [Chassis Design](docs/02-chassis-design.md) | Every tube specified with diagrams |
| 03 | [Frame Fabrication](docs/03-frame-fabrication.md) | Step-by-step welding and bending |
| 04 | [Steering System](docs/04-steering-system.md) | Ackermann geometry, tie rods, column |
| 05 | [Front Spindles](docs/05-front-spindles.md) | Custom spindle and kingpin fabrication |
| 06 | [Rear Axle](docs/06-rear-axle.md) | Live axle, bearings, hubs |
| 07 | [Engine Mount](docs/07-engine-mount.md) | Universal mount for GX200/212cc |
| 08 | [Chain Drive](docs/08-chain-drive.md) | Sprockets, chain, tensioner |
| 09 | [Brake System](docs/09-brake-system.md) | Hydraulic rear disc brake |
| 10 | [Pedals & Controls](docs/10-pedals-controls.md) | Throttle, brake pedal, kill switch |
| 11 | [Seat System](docs/11-seat-system.md) | Seat mounts and adjustment |
| 12 | [Floor Pan](docs/12-floor-pan.md) | Sheet metal floor |
| 13 | [Body & Bumpers](docs/13-body-bumpers.md) | Front/rear/side bumpers |
| 14 | [Graphics & Livery](docs/14-graphics-livery.md) | Green + black paint scheme |
| 15 | [Teardown Guide](docs/15-teardown-guide.md) | Full disassembly sequence |
| 16 | [3D Model Views](docs/16-3d-model-views.md) | ASCII diagrams and labeled views |

### Data Files
| File | Description |
|---|---|
| [parts-list.csv](data/parts-list.csv) | Complete BOM with PKR cost estimates |
| [fastener-database.csv](data/fastener-database.csv) | Every bolt, nut, washer with location |
| [tube-cut-list.csv](data/tube-cut-list.csv) | All tubes: size, length, bends |

### Diagrams
| File | Description |
|---|---|
| [Diagram Conventions](diagrams/README.md) | ASCII diagram legend |

---

## Safety Disclaimer

This is an engineering reference document. Building and operating a go-kart involves inherent risks including but not limited to injury or death. The builder assumes all responsibility for:

- Structural integrity of all welds and joints
- Proper brake function testing before operation
- Wearing appropriate safety gear (helmet, gloves, eye protection)
- Compliance with local traffic and vehicle regulations
- Ensuring the kart is not operated on public roads unless legally permitted

This design has not been certified by any regulatory body. Build and ride at your own risk.

---

## License

This project is open source. You are free to use, modify, and distribute these plans for personal and educational purposes.
