# Brief: 30_cylinders (nine times the machine)

Build parts/30_cylinders.py per parts.json -> 30_cylinders. The star of the engine: nine
identical-looking assemblies that must not be identical. This is where the camera pushes in.

Must have (all at 0 + 40k; cylinder 1 at 0 deg, up; cyl 3 at 80, cyl 6 at 200):
- barrels 9: lathe with 23 fin rings, r 0.30..0.58 (OD to 0.57), bore r 0.0775 from r 0.30 to
  0.575, x -0.05..0.11, steel_bare. Burnt-oil staining down the lower cylinders (gravity), a
  brighter wiped patch on the two the crew grabs.
- flanges 9: r 0.30..0.335, x -0.06..0.10; hold_studs 36 (4 per flange at r 0.325, local
  angles +/- 8 and +/- 2.5 deg).
- heads 9: r 0.58..0.66, x -0.055..0.115, 12 fins, combustion face at r 0.575, alu_worn.
- rocker_covers 18: two per head at r 0.63, x -0.04 and +0.10, each 0.05 x 0.05 x 0.03.
- plugs 18: one per rocker cover, r 0.615, x -0.05 and +0.105, angled 20 deg outward, brass.
- pushrod_tubes 18: two per cylinder at the cylinder angle, fore and aft of the barrel band:
  x -0.075 and +0.135, r 0.29..0.58, tube r 0.016, steel_dark.
- baffles 9: stamped sheet shroud r 0.33..0.45, x 0.00..0.08, steel_dark, oil-stained; the
  ignition leads clip onto them (9 clips are 50_ignition's).
- intake_bosses 9 at r 0.42, x 0.09..0.13, angles 20 + 40k; port_bosses 9 at r 0.60, x
  0.115..0.155, angles 0 + 40k. You build both; neighbours' pipes and stubs land on them.
- The cutaways (paint_signal on every cut face): cylinder 3's barrel window, outer face, r
  0.42..0.56, x 0.00..0.08; cylinder 6's head: both rocker covers windowed. The piston moving
  behind cylinder 3's window is 20_crank's — build your barrel around the space, nothing of it.

Keep clear: the pads (24 deg wide each) are 10_crankcase's; the leads run at your cylinder angle
+/- 6 deg on the baffles; the exhaust stubs sit at your port angles x 0.14..0.19.

Report: counts (9 of everything twice: 18 covers, 18 plugs, 18 tubes, 36 studs), the [report]
line, and which cylinder got which stain variation.
