# Brief: 40_induction (the quiet plumbing)

Build parts/40_induction.py per parts.json -> 40_induction. Aluminium plumbing round the rear of
the case. It should read as cast ductwork with bolted joints, not as torus primitives.

Must have:
- ring: r 0.32..0.34, x 0.11..0.15, two bolted halves with joints at 90 and 270 deg, alu_worn,
  held by three strap brackets at 0, 120, 240 deg (steel_dark) reaching to the rear ring rim
  (r 0.27..0.29).
- pipes 9: from the ring outward at angles 20 + 40k, r 0.33..0.42, x 0.09..0.13, tube r 0.022,
  swept bends (radius 0.05), ending on 30_cylinders' intake bosses. Vary each pipe slightly: one
  with a patched clamp, one with a casting mark.
- dish: round carburetor air dish on the deck aft face at 335 deg, r 0.10..0.24, x 0.26..0.33,
  alu_worn, with a flange and its bolts.
- connector: one curved pipe (tube r 0.028) from the dish rim (335 deg, r 0.24, x 0.26) to the
  ring at 340 deg, r 0.34, x 0.15.

Keep clear: the fuel pump sits at 295 deg on the same deck face — centres are 0.130 m apart and
only 0.010 m of that is clearance: hold the dish exactly at r 0.10..0.24 and no wider. The stand
arms pass at r 0.31 outward of your ring; nothing of yours crosses r 0.46.

Report: counts (pipes 9, brackets 3, halves 2) and the [report] line.
