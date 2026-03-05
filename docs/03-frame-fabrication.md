# 03 — Frame Fabrication

## Tools Required

| Tool | Minimum Spec | Purpose |
|---|---|---|
| MIG welder | 160A, 0.8mm wire | Primary frame welding |
| Stick welder (alt) | 160A, 2.5mm rod (E6013) | Alternative to MIG |
| Tube bender | Manual hydraulic, 25-32mm dies | Bending frame tubes |
| Angle grinder | 115mm or 125mm | Cutting, grinding, deburring |
| Drill press | 13mm chuck minimum | Drilling mount holes |
| Tape measure | 5m steel tape | Measuring |
| Steel square | 300mm | Checking 90° angles |
| Spirit level | 600mm | Checking flatness |
| Welding clamps | Minimum 8 pieces | Holding tubes during tack |
| Flat surface | Min 2000 x 1500mm | Frame jig |

## Step 1: Prepare the Jig Surface

You need a flat, level surface to build the frame on. Options:

**Option A — Steel table (best)**
- 2000 x 1500 x 6mm steel plate on legs
- Check flatness with spirit level and straightedge
- Tolerance: no more than 2mm deviation over full length

**Option B — Concrete floor (acceptable)**
- Mark out the frame outline on a clean concrete floor
- Use chalk lines snapped to exact dimensions
- Check floor is level with spirit level

**Option C — Angle iron jig (budget)**
- Weld a rectangular frame from 50x50mm angle iron: 2000mm x 1500mm
- Level it on adjustable feet
- Clamp frame tubes to the angle iron

### Mark Out Reference Lines

On your jig surface, mark these lines with chalk or scriber:

1. **Centerline (Y=0)**: Full length of jig, this is the kart centerline
2. **Rear axle line (X=0)**: Perpendicular to centerline
3. **Front axle line (X=1050)**: Parallel to rear axle line, 1050mm forward
4. **Left side rail (Y=-550)**: Parallel to centerline
5. **Right side rail (Y=550)**: Parallel to centerline

Verify: diagonal measurements from corner to corner must be equal (±1mm).

## Step 2: Cut All Tubes

Refer to [tube-cut-list.csv](../data/tube-cut-list.csv) for the complete cutting list.

### Cutting Order

Cut all tubes of the same diameter together to avoid changing grinder setups.

**32mm tubes first:**
1. Side rails: M1, M2, M3, M4, M5, M6
2. Inner rails: M7, M8, M9, M10, M11, M12, M13, M14
3. Front hoop: F1-F5 (one long piece, ~1800mm)
4. Rear structure: R1, R2, R3, R4, R5

**28mm tubes second:**
1. Cross tubes: C1 through C12
2. Engine mount rails: E1, E2, E3

### Cutting Tips
- Use angle grinder with 1mm cutting disc
- Mark cut line all the way around the tube using a tube wrapper or tape
- Cut 2mm long, then grind to exact length
- Deburr all cut ends inside and out
- For tube-to-tube joints, cope (fish-mouth) the end to fit around the mating tube. Use a hole saw on the drill press or grind by hand

## Step 3: Bend Tubes

### Bending Order

Bend all tubes before starting assembly. Refer to chassis design for bend angles.

| Tube | Bend Angle | Bend Location | Bend Radius |
|---|---|---|---|
| M7 | 15° | 150mm from front end | 90mm (3x OD) |
| M8 | 15° | 150mm from front end | 90mm (3x OD) |
| R1 | 25° | 80mm from bottom end | 90mm |
| R2 | 25° | 80mm from bottom end | 90mm |
| R4 | 15° | 200mm from rear end | 90mm |
| R5 | 15° | 200mm from rear end | 90mm |
| F5 (front hoop) | Continuous arc, R=400mm | Full length | 400mm |

### Bending Tips
- Always bend before cutting to final length (bending changes effective length)
- Mark the bend start point and the desired angle on the tube
- For mild steel ERW tube, minimum bend radius = 3x tube OD
- 32mm tube minimum bend radius = 96mm (use 100mm)
- If tube wrinkles on the inside of the bend, your radius is too tight or the tube wall is too thin
- Sand-fill method: fill tube with dry sand, cap both ends, then bend. This prevents collapse on tight bends
- Spring-back: mild steel springs back about 3-5°. Overbend slightly and check with protractor

## Step 4: Tack Welding — Frame Assembly

**Critical: tack weld everything first. Do NOT run full beads until the entire frame is tacked and verified.**

### Tack Welding Sequence

**Stage 1 — Side rails and rear cross tube**
1. Place M5 (left rear side rail) on jig at Y=-550
2. Place M6 (right rear side rail) on jig at Y=550
3. Place C12 (rear cross tube) connecting N19 to N20
4. Place C10 and C11 (rear left/right cross tubes)
5. Tack all joints. Check: both side rails parallel, cross tube perpendicular, diagonal measurement equal.

**Stage 2 — Extend side rails forward**
6. Place M3 and M4 (mid side rails)
7. Place C6 and C7 (seat area cross tubes)
8. Tack. Check diagonals.

**Stage 3 — Inner rails (seat area)**
9. Place M11, M12 (seat inner rails)
10. Place M9, M10 (waist rails)
11. Place C8, C9 (seat cross tubes)
12. Place C5 (waist cross tube)
13. Tack. Check symmetry — measure from centerline to each inner rail.

**Stage 4 — Front side rails**
14. Place M1, M2 (front side rails)
15. Place C3, C4 (steering cross tubes through N9)
16. Tack.

**Stage 5 — Front inner rails**
17. Place M7, M8 (inner rails with 15° bend)
18. Place C1, C2 (front cross braces)
19. Tack.

**Stage 6 — Front hoop**
20. Fit the bent front hoop (F5 + F1-F4 assembly)
21. This is the hardest fit — the hoop connects N1-N2-N3-N4-N5-N6
22. Tack at each node. Adjust until front hoop is symmetrical.

**Stage 7 — Rear bearing structure**
23. Place R1, R2 (bearing mount uprights)
24. Place R3 (bearing cross tube)
25. Place R4, R5 (diagonal braces)
26. Tack all joints.
27. **Critical check**: Insert the rear axle through both bearing mount plates. The axle must spin freely and sit parallel to the ground. Adjust before final welding.

**Stage 8 — Engine mount rails**
28. Place E1, E2 (engine mount rails extending rearward)
29. Place E3 (engine mount cross tube)
30. Tack.

## Step 5: Alignment Verification

Before final welding, verify ALL of the following:

### Flatness Check
- Place the frame on the flat jig
- All main rail tubes (Z=80) must touch the surface
- Maximum gap allowed: 1.5mm at any point

### Diagonal Check
- Measure diagonals at multiple points:
  - N3 to N21 vs N4 to N18 (must be equal ±2mm)
  - N7 to N15 vs N8 to N12 (must be equal ±2mm)
  - N1 to N21 vs N2 to N18 (must be equal ±2mm)

### Rear Axle Alignment
- Insert 30mm bar through both bearing mount holes
- Bar must be perpendicular to centerline (±0.5mm over 400mm span)
- Bar must be parallel to ground (±0.5mm height difference left to right)

### Front Spindle Mount Check
- Hold a straightedge across the front spindle mount points
- Must be perpendicular to centerline

## Step 6: Final Welding

Once alignment is verified:

### Welding Specification
- **MIG**: 0.8mm wire, 18-20V, 120-140A, CO2 or 75/25 Ar/CO2 gas
- **Stick**: 2.5mm E6013 rod, 80-90A
- **Joint prep**: Clean all joints with grinder. Remove mill scale in weld zone
- **Bead**: Full penetration fillet weld, minimum 3mm throat
- **Sequence**: Alternate sides to control distortion. Weld left side, then right side, then left again

### Welding Order
1. Main structural joints first (side rails to cross tubes)
2. Inner rail joints
3. Front hoop joints
4. Rear bearing structure
5. Engine mount rails
6. Gussets (last — they reinforce existing joints)

### Between Each Weld Pass
- Check for distortion — place frame on flat surface
- If frame has lifted or twisted, clamp it flat before continuing
- Allow cooling between passes on the same joint

## Step 7: Post-Weld

1. **Grind all welds smooth** on visible surfaces. Leave full bead on structural joints underneath
2. **Drill all mounting holes** — seat tabs, bearing mount plates, bumper mounts
3. **Wire brush** the entire frame to remove splatter
4. **Check alignment** one final time with axle and straightedge
5. **Apply zinc primer** within 4 hours of grinding to prevent flash rust

## Common Mistakes

| Mistake | Prevention |
|---|---|
| Frame twisted | Check diagonals after every 4 tack welds |
| Tubes not flat | Use jig surface, clamp everything down |
| Rear axle not straight | Use actual axle as alignment fixture |
| Burn-through on thin tube | Reduce amperage, use stitch welding technique |
| Front hoop asymmetric | Make a cardboard template of the hoop shape first |
| Seat rails not level | Check with spirit level during tacking |
