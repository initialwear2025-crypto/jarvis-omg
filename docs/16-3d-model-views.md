# 16 — 3D Model Views & Diagrams

## Overview

This section provides ASCII art diagrams of the completed kart from multiple viewing angles, with labeled components. These diagrams serve as visual reference during fabrication and assembly.

For full 3D CAD modeling, use free software such as:
- **FreeCAD** (open source, recommended)
- **OnShape** (browser-based, free for public projects)
- **Fusion 360** (free for personal use)

Import the dimensions from [02-chassis-design.md](02-chassis-design.md) to create a parametric 3D model.

---

## Isometric View — Complete Kart

```
                         steering wheel
                              │
                         ┌────┴────┐
                         │  ○   ○  │
                         └────┬────┘
                              │ column
                              │
        front bumper          │           rear bumper
       ╭══════════╮     ┌────┴────────────────┐    ╭════╮
      ╱            ╲   ╱                       ╲  ╱      ╲
     │   ┌──────────┤─┤─────────────────────────┤┤────┐   │
     │   │  FRAME   │ │     seat                ││    │   │
     │   │          │ │   ┌──────┐   engine     ││    │   │
     │   │  front   │ │   │ ████ │   ┌─────┐   ││    │   │
     │   │  end     │ │   │ ████ │   │ GX  │   ││    │   │
     │   │          │ │   │ ████ │   │ 200 │   ││    │   │
     │   │          │ │   └──────┘   └──┬──┘   ││    │   │
     │   └──────────┤─┤────────────────┤┤──────┤┤────┘   │
      ╲            ╱   ╲       chain   ╱╲axle ╱  ╲      ╱
       ╰══════════╯     └─────════════╯  ╰══╯    ╰════╯
      ○              ○                  ○              ○
    front L        front R           rear L          rear R
    wheel          wheel             wheel           wheel

    Overall: 1800mm long x 1300mm wide x 550mm tall
```

## Top View — Labeled Components

```
                            FRONT
                              │
    ┌─────────────────────────┼─────────────────────────┐
    │         ╭═══front bumper (25mm tube)═══╮          │
    │        ╱│                               │╲         │
    │       ╱ │     ┌──────────────────┐      │ ╲        │
    │      │  │     │  front cross     │      │  │       │
    │  [L] │  ├─────┤  tubes (28mm)   ├──────┤  │ [R]   │
    │ nerf │  │     └────────┬─────────┘     │  │ nerf  │
    │  bar │  │              │ steering      │  │  bar  │
    │      │  │              │ column        │  │       │
    │      │  │     ┌────────┴─────────┐     │  │       │
    │      │  ├─────┤  waist cross     ├──────┤  │       │
    │      │  │     │  tube (28mm)     │      │  │       │
    │      │  │     └──────────────────┘     │  │       │
    │      │  │     ┌──────────────────┐     │  │       │
    │      │  │     │                  │      │  │       │
    │      │  ├─────┤   SEAT AREA     ├──────┤  │       │
    │      │  │     │                  │      │  │       │
    │      │  │     │  (seat rails     │      │  │       │
    │      │  │     │   32mm tube)     │      │  │       │
    │      │  │     └──────────────────┘     │  │       │
    │      │  │     ┌──────────────────┐     │  │       │
    │      │  ├─────┤  rear cross tube ├──────┤  │       │
    │      │  │     └─────┬──────┬─────┘     │  │       │
    │      │  │           │      │            │  │       │
    │      │  │        ┌──┴──────┴──┐         │  │       │
    │  [L] │  │        │ bearing    │         │  │ [R]   │
    │ side │  │        │ mounts     │         │  │ side  │
    │ rail │  │        └──┬──────┬──┘         │  │ rail  │
    │      │  │     ┌─────┤engine├─────┐      │  │       │
    │      │  │     │     │mount │     │      │  │       │
    │      │  │     │     │plate │     │      │  │       │
    │      │  │     └─────┴──────┴─────┘      │  │       │
    │       ╲ │                               │ ╱        │
    │        ╲│    ╭═══rear bumper═══╮       │╱         │
    │         ╰═══╯                  ╰═══════╯          │
    └─────────────────────────┼─────────────────────────┘
                              │
                            REAR

    Legend:
    ═══  25mm bumper tube
    ───  32mm main frame tube
    ├──  28mm cross tube
    [ ]  nerf bar
```

## Side View — Labeled Components

```
    Z(mm)
     │
  550├         ┌─┐ steering wheel (280mm dia)
     │         │ │
  450├         │ │ steering column (25° angle)
     │         │╱
  350├         ╱     seat backrest
     │        ╱│    ┌────┐
  250├       ╱ │    │████│         ┌──────┐
     │      │  │    │████│         │engine│
  200├      │  │    │████│  axle   │ GX   │
     │     N9  │    └────┘  ┌─○─┐ │ 200  │
  150├      │  │            │   │ └──┬───┘
     │      │  │            │   │    │
  100├──────┤──┴────────────┤───┤────┤──────
     │ front│  frame rail   │brg│    │mount
   80├═hoop═╪══(32mm,Z=80)═╪═══╪════╪══════
     │      │               │   │    │
   50├──────┼───floor pan───┼───┼────┼──────
     │      │               │   │    │
    0├══════╧═══════════════╧═○═╧════╧══════  ground
     │      │               │               │
     │   X=1050          X=200            X=0
     │  (front axle)    (bearing)      (rear axle)
     │
     └──────────────────────────────────────── X(mm)

    Wheelbase: 1050mm
    Ground clearance: 50mm (street setup)
    Frame rail height: 80mm
    Axle centerline: 185mm
```

## Rear View — Labeled Components

```
                    Y(mm)
                      │
    ◄── 600mm ──►     │     ◄── 600mm ──►
                      │
    ┌─────────────────┼─────────────────┐
    │                 │                 │    Z=185 (axle CL)
    │    ┌────────────┼────────────────┐│
    │    │   bearing   │    bearing    ││
    │    │   mount L   │    mount R    ││
    │    │    ┌─○──────┼──────○─┐     ││
    │    │    │ ║      │      ║ │     ││
    │    │    │ ║ axle (30mm) ║ │     ││
    │    │    │ ║      │      ║ │     ││
    │    └────┤─╫──────┼──────╫─┤─────┘│
    │         │ ║      │   disc ║      │
    │    side │ ║      │    ◐ ◑ ║      │ side
    │    rail │ ║      │ caliper║      │ rail
    ├═════════╪═╫══════╪═══════╫═╪═════┤  Z=80 (frame)
    │         │ ║      │      ║ │      │
    │         │ ╠══════╪══════╣ │      │  rear bumper
    │    ┌────┘ ║      │      ║ └────┐ │
    │    │   ┌──╫──┐   │   ┌──╫──┐   │ │
    │    │   │  ║  │   │   │  ║  │   │ │
    │    │   │ tire │   │   │ tire │   │ │
    │    │   │  ║  │   │   │  ║  │   │ │
    │    │   │  ║  │   │   │  ║  │   │ │
    │    │   └──╫──┘   │   └──╫──┘   │ │
    └────┘      ║      │      ║      └─┘  Z=0 (ground)
                ║      │      ║
    ◄───────── 1200mm rear track ─────────►
```

## Exploded View — Front End Assembly

```
                    steering wheel
                    ┌───○───┐
                    │  hub  │............  3x M5 bolts
                    └───┬───┘
                        :
                        :  steering shaft (20mm, 400mm long)
                        :
                   ┌────┼────┐
                   │ bearing │............  6204-2RS (x2)
                   │ housing │
                   └────┼────┘
                        :
                ┌───────┼───────┐
                │  cross piece  │.........  welded to shaft
                └──┬────┼────┬──┘
                   :    :    :
              tie rod L : tie rod R.......  M8 rod-ends (x4)
                   :    :    :
           ┌───────┘    :    └───────┐
           :            :            :
      ┌────┴────┐  ┌────┴────┐ ┌────┴────┐
      │steering │  │  frame  │ │steering │
      │ arm L   │  │ kingpin │ │ arm R   │
      └────┬────┘  │  tabs   │ └────┬────┘
           :       └─────────┘      :
      ┌────┴────┐              ┌────┴────┐
      │C-bracket│              │C-bracket│
      │   L     │              │   R     │..  M12 kingpin bolts
      └────┬────┘              └────┬────┘    bronze bushings
           :                        :
      ┌────┴────┐              ┌────┴────┐
      │stub axle│              │stub axle│..  17mm EN8
      └────┬────┘              └────┬────┘
           :                        :
      ┌────┴────┐              ┌────┴────┐
      │  hub +  │              │  hub +  │..  6203-2RS bearings
      │bearings │              │bearings │    castle nut + cotter
      └────┬────┘              └────┬────┘
           :                        :
      ┌────┴────┐              ┌────┴────┐
      │  wheel  │              │  wheel  │..  3x M8 wheel bolts
      │ + tire  │              │ + tire  │
      └─────────┘              └─────────┘
```

## Exploded View — Rear End Assembly

```
                    ┌─────────────────┐
                    │  engine + plate  │.....  4x M8 engine bolts
                    │                 │        4x M10 plate bolts
                    └────────┬────────┘
                             :
                     engine sprocket (10T)....  keyed to output shaft
                             :
                        ┌────┴────┐
                        │  chain  │..........  #420, 88 links
                        └────┬────┘              + master link
                             :
    left hub         rear sprocket (65T)         right hub
    ┌──────┐     ┌───────┴───────┐     ┌──────┐
    │  ○   │     │  sprocket     │     │  ○   │
    │ hub  │     │  carrier      │     │ hub  │...  keyed + grubs
    └──┬───┘     └───────┬───────┘     └──┬───┘
       :                 :      brake disc :
       :                 :        ┌────┐   :
       :                 :        │ ◐  │...:..  4x M6 CSK
       :                 :        └──┬─┘   :
       :                 :           :     :
    ═══╪═════════════════╪═══════════╪═════╪═══  AXLE (30mm x 1000mm)
       :                 :           :     :
    ┌──┴───┐         ┌───┴───┐   ┌──┴──┐ ┌┴────┐
    │bear. │         │bear.  │   │calip│ │bear. │
    │UCP206│         │UCP206 │   │mount│ │plate │
    └──┬───┘         └───┬───┘   └──┬──┘ └┬────┘
       :                 :          :     :
    ───┴────frame────────┴──────────┴─────┴───  FRAME
         4x M12 bearing mount bolts
```

## Dimension Reference Overlay

```
    ◄────────────────── 1800mm total length ──────────────────►

    ◄── 375mm ──►◄────── 1050mm wheelbase ──────►◄── 375mm ──►
    │            │                                │            │
    bumper    front axle                      rear axle     bumper
    front        CL                              CL         rear

                 ◄─── 1100mm front track ───►
              ◄──────── 1200mm rear track ────────►
              ◄──────── 1300mm overall width ────────►
```

## Free CAD Software Guide

To create a proper 3D model from these blueprints:

### FreeCAD (Recommended — Free, Open Source)

1. Download from freecad.org
2. Use Part Design workbench for solid parts (hubs, brackets)
3. Use Part workbench for tube frame (create circles, extrude, boolean)
4. Import node coordinates from chassis design as sketch points
5. Connect nodes with tube profiles using Sweep or Pipe tool

### OnShape (Browser-Based, Free)

1. Sign up at onshape.com (free for public projects)
2. Use Sweep feature for tube frame members
3. Create assemblies to combine all parts
4. Share link for collaboration

### Key Modeling Tips

- Model the frame as individual tube bodies, then combine
- Use the node coordinates from Section 02 as 3D sketch points
- Create each tube as a swept circle along a line between nodes
- Add bends using the Fillet feature on tube paths
- Model brackets and plates as extruded sketches
