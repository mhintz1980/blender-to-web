# Brief: 60_exhaust (the colour story)

Build parts/60_exhaust.py per parts.json -> 60_exhaust. The collector ring is this engine's
heat-tinted nozzle: a welded steel torus that goes from straw near the tailpipe through purple
to a blue-black crown at the stubs. It is the first thing the eye finds after the red cut faces.

Must have:
- stubs 9: at 0 + 40k, tube r 0.028, swept bends (radius 0.04) from 30_cylinders' port bosses
  (r 0.60, x 0.155) back and in to the ring (r 0.56, x 0.19).
- collector: r 0.515..0.605, x 0.165..0.255, welded from two half-rings (the seam reads), with a
  heat gradient hottest at each stub (kit.worn_metal tint, or heat_blued from the file's
  materials block). Soot dusts the underside.
- tailpipe: from the ring at 270 deg, x 0.21, angled 25 deg down and aft to x 0.39, r 0.645,
  tube r 0.045..0.055, a cone of darker steel; the inside goes black.
- straps 2: flat steel_dark bars from the rear ring rim (r 0.27..0.29, x 0.19) to the collector
  at 140 and 320 deg, x 0.17..0.20, each with two bolts.

Keep clear: the bulkhead plate stands at x 0.40 (r 0.46) — your tailpipe passes outside it at
r 0.56..0.645 and between the legs (y +/- 0.35); the hanger straps sit at x 0.17..0.20 only,
where nothing else lives.

Report: counts (stubs 9, ring 2 halves, tailpipe 1, straps 2) and the [report] line.
