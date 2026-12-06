# Brief: 10_crankcase (the painted backbone)

Build parts/10_crankcase.py per parts.json -> 10_crankcase. To the viewer this is the engine's
backbone: five painted rings and a drum that the whole machine hangs off. It must read as cast
and painted, not as tubes stuck together.

Must have:
- front_cover: conical lathe, x -0.26..-0.17, r 0.10 at the front to 0.29 at the joint; centre
  boss bored r 0.062 for the prop shaft; gunmetal.
- cover_bolts: 12 at r 0.24, angles 15 + 30k, x -0.19..-0.17, heads proud.
- ring_front x -0.17..-0.05 and ring_rear x 0.11..0.19, r 0.27..0.29, engine_green; through_bolts:
  18 at r 0.28, angles 20 + 40k, two banks (x -0.16..-0.06 and x 0.12..0.18).
- ring_drum: x -0.05..0.11, r 0.28..0.30, engine_green, with the nine pads: each 24 degrees wide
  at 0 + 40k, r 0.30..0.33. The pads are yours: cylinders land on them.
- mount_bosses: 4 at r 0.32, x 0.15..0.19, angles 20, 100, 220, 300 (uneven on purpose).
- rear_deck: conical drum x 0.19..0.26, r 0.29 down to 0.10, gunmetal, with pads on its aft face
  (x 0.26) at r 0.19: magnetos 65 and 245 deg, oil pump 155, fuel pump 295, tach 20, carb 335.
  You build the pads only; the parts bolt to them.

Keep clear: the drum's inner bore r 0.28 is where 20_crank's rods swing (to r 0.185); the front
cover bore r 0.062 carries the shaft (r 0.055); the induction ring passes at r 0.32..0.34 behind
the rear ring (x 0.11..0.15) — brackets from the rim hold it, three at 0, 120, 240 deg.

Report: counts (pads 9, bolts 18 + 12, bosses 4, pads on the deck 5) and the [report] line.
