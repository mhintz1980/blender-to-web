# Parts check: R-9 "Cormorant" — review/parts-check.md

Verdict on v1: **FIX FIRST**. Seven findings, all arithmetic, every fix a changed number.
Verdict on v2 (after the fixes below, same checks re-run): **READY**, 11 facts verified, 0 findings.

The checks were run by two scripts, no rendering: the skill's own `tools/envelope_check.py`
(the coarse pass: envelopes against envelopes, attachments meeting) and a custom arithmetic
check that mirrors the parts-inspector prompt (fit, clashes, contact, buildable, motion,
counts and symmetry, missing numbers). Because "nobody marks their own work", a **fresh local
parts-inspector agent should still re-check this file before any builder starts** — this report
is the baseline it checks against, not a substitute for it.

`review/parts-v1.json` is the file before the fixes.

## Findings, most serious first

1. **CLASH — stand arms x cylinder barrels (two passes to get right).**
   v1 put the arms at 45 + 90k. An arm at 45 deg sits 5 deg from the barrel at 40 deg:
   0.0349 m at r 0.40 where 0.107 m was needed (barrel half-width 0.0775 + arm half 0.03).
   First fix moved the arms to 20 + 90k — which the re-run rejected: an arm at 200 deg sits
   exactly on cylinder 6 (0.0000 m). Four arms at even 90-degree steps can never all avoid a
   40-degree cylinder array: a, a+90, a+180, a+270 mod 40 hits every residue class when
   a is a multiple of 10. Final fix: **uneven mount angles 20, 100, 220, 300 deg** — each in a
   mid-gap between cylinders, 20 deg of arc = 0.1389 m at r 0.40 > 0.107 needed. Real radial
   mounts are uneven for exactly this reason.
2. **CLASH — harness ring x stand arms.** The ring was a full circle at r 0.34, x 0.30..0.34;
   the arm beams occupy r 0.31..0.40 for x 0.17..0.40: overlap 0.040 m deep in both x and
   radius at all four arm angles. Fix: the ring is **four arc segments with 20-degree gaps
   centred on the arm angles** (segment arcs 60, 100, 60, 60 deg). Re-checked: all 18 leads and
   both magneto stubs land on an arc segment (4 + 6 + 4 + 4 leads per segment).
3. **CONTACT — the harness ring was joined to nothing.** No leads or conduits from the magnetos
   to the ring: a 0.34 m ring floating. Fix: two **magneto stub conduits** added (65 and 245 deg,
   from each magneto's rear cap to the ring).
4. **BUILDABLE — pushrod tubes ran through the barrels.** As written ("in the cylinder's
   x +/- 0.045 planes") the tubes occupy the cylinder angle from r 0.29 to 0.58 — inside the
   barrel. Fix: the two tubes per cylinder run at the cylinder angle but **fore and aft of the
   barrel band: x -0.075 and +0.135**.
5. **FIT — bounds.** y +/- 0.71 was 0.04 m wider than the widest part (cylinder tips r 0.67);
   fixed to +/- 0.68. The tailpipe surface reaches z -0.70, inside the z bounds.
6. **MISSING — stand legs and braces had no numbers.** Fixed: two vertical 0.08 m box posts at
   y +/- 0.35, z -1.00..-0.44; four 0.05 diagonal braces from each post to the rails.
7. **FIT (edge, accepted) — magneto inner edge.** The magnetos span r 0.115..0.265 against
   envelope r_min 0.115: on the limit, inside tolerance.

## Verified with numbers (v2)

- Arms x barrels: worst separation 20 deg -> 0.1389 m at r 0.40, need 0.107.
- Harness ring: arms pass through the 20-degree gaps at 20, 100, 220, 300; all 18 leads and both
  magneto stubs land on arc segments.
- Leads x exhaust stubs: lead at cylinder +/- 6 deg -> 0.0586 m at r 0.56, need 0.034: clear
  by 0.0246.
- Carb dish x fuel pump: 0.130 m between centres at r 0.19, need 0.120: clear by 0.010 m —
  **tight; the builders of 40 and 70 should hold it exactly**.
- Motion: piston crown sweeps r 0.395..0.505 inside the barrel (0.30..0.575); skirt bottom at
  BDC r 0.295, 0.005 into the pad mouth (the pad bore continues the barrel bore), 0.015 outside
  the drum inner face r 0.28. Master big end sweeps r 0.155; link rod eyes to r 0.185; drum inner
  r 0.28: clear by 0.095. Crown-to-combustion-face gap at TDC 0.070.
- Bends: exhaust stubs bend 0.04 > tube 0.028; intake pipes bend 0.05 > tube 0.022: both
  buildable.
- Counts: 9 cylinders / 18 plugs / 18 leads / 18 pushrod tubes / 9 stubs / 9 pipes / 4 arms,
  consistent with the 40-degree array; 303 separate parts in 8 sections (the repo's engine: 252
  in 7 sections).

## Numbers not checked, and why

- Fin counts and fin profile detail (23 barrel fins, 12 head fins) are a lathe profile, not
  individual positions; the builder sweeps them.
- Spark plug threads, magneto internals and baffle stamping are surface detail, not parts-file
  numbers.
- The camera never sees the crankshaft forward of the front cover bore; its exact journal
  profiles inside the case are the builder's.
