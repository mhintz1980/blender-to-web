# Brief: 80_stand (the workshop)

Build parts/80_stand.py per parts.json -> 80_stand. World space (floor z = 0 = root z -1.06).
A welded test-stand cradle that has been painted, chipped, welded again and stencilled: the
engine must look bolted to it with real load paths, and the floor under it must hold up too
(the set will add the floor).

Must have:
- bulkhead: dished steel plate at x 0.40..0.46 root space (world x the same), r 0.06..0.46,
  centre hole r 0.06, paint_dark, with a stiffening rim and 8 through-bolts on its aft face.
- arms 4: 0.06 x 0.06 box beams from the case mount bosses (r 0.31, x 0.17, angles 20, 100,
  220, 300) aft and out to the bulkhead face at r 0.40, x 0.40; each with two bolted clevis ends.
  The arms pass through the harness ring's gaps (20-degree gaps centred on the same angles) —
  keep to the angles exactly.
- legs 2: vertical 0.08 square posts at y +/- 0.35, z -1.00..-0.44, bolted to the bulkhead's
  lower half; braces 4: 0.05 tubes from each post at z -0.75 diagonally to the rails at x -0.25
  and 0.45.
- rails 2: 100 x 50 box rails at y +/- 0.35, x -0.30..0.50, z -1.06..-1.00; casters 4 at y
  +/- 0.35, x -0.22 and 0.42, r 0.05, rubber wheels with steel forks.
- hazard_plates 2: chequer plates 0.18 x 0.12, hazard_yellow, on the bulkhead's aft face at y
  +/- 0.20, z -0.10; data_plate 1: brass, blank, at y 0, z 0.25 on the same face.

Keep clear: the engine's tailpipe passes below and behind at r 0.56..0.645, x to 0.39, y 0 —
your posts stand at y +/- 0.35 and the tailpipe passes between them; the collector ring reaches
r 0.605 forward of the bulkhead. Chipped paint at the bolt heads and leg feet, a weld spatter
line along one rail.

Report: counts (arms 4, posts 2, braces 4, rails 2, casters 4, plates 3) and the [report] line.
