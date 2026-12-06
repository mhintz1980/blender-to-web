# Brief: 20_crank_assembly (the moving heart)

Build parts/20_crank_assembly.py per parts.json -> 20_crank_assembly. This is what the two
cutaway windows exist to show. When it turns it must feel like weight swinging, not a slider:
the rods overlap, the pin passes the light, the piston climbs behind the red window of cylinder 3.

Must have:
- crankshaft: front journal x -0.26..-0.06 (r 0.06), single throw: webs x -0.06..-0.02 and
  0.02..0.06 (r 0.135) with the pin (x -0.02..0.02, r 0.045) offset 0.055; rear journal
  x 0.06..0.18. Gunmetal webs, steel_bare journals.
- prop_shaft r 0.055 from x -0.44 through the cover bore; hub x -0.46..-0.40, r to 0.16,
  steel_bare; spinner x -0.54..-0.44, r 0.015..0.185, chrome; spinner_bolts 6 at r 0.175,
  angles 30 + 60k.
- master_rod: length 0.45 from the pin to cylinder 1's wrist (big end r 0.10, I-beam
  0.05 x 0.03); link_rods 8, length 0.41, on knuckle pins at r 0.10 round the master's big end
  at 40k (k = 2..9). Make each rod slightly different: casting flash on one, a brighter scuff
  on another.
- pistons 9, r 0.076, height 0.10, flat crown, three ring grooves; per frame each crown sits at
  r = e*cos(phi_k) + sqrt(L^2 - e^2*sin^2(phi_k)) with e 0.055, L 0.45 (cyl 1) or 0.41 (the
  rest), phi_k = kit.curve("crank", frame) - 40(k-1). Use kit.key_each_frame so every frame is a
  function of the frame number alone.
- ctx.shared: leave the pin axis per frame in ctx.shared['crank_pin'] and the wrist positions
  in ctx.shared['wrist_k'] (k = 1..9). Nothing else writes those keys.

Keep clear: the drum inner face is r 0.28 (your sweep reaches r 0.185); the front cover bore is
r 0.062 round your shaft.

Report: counts (rods 1 + 8, pistons 9, spinner bolts 6), the [report] line, and what the piston
sweep measured against the barrel numbers.
