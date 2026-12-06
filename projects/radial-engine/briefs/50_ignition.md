# Brief: 50_ignition (the wiring loom)

Build parts/50_ignition.py per parts.json -> 50_ignition. Eighteen braided leads with brass ends
are this engine's eyelashes. They must sag, cross and clip like a real loom, not fan out in a
perfect spray.

Must have:
- magnetos 2: at 65 and 245 deg on the deck pads, r 0.19, bodies r 0.075, x 0.26..0.34,
  gunmetal, with end caps and a drive dog each; a data ring on each cap.
- harness_ring: four arc segments at r 0.34, x 0.30..0.34, tube r 0.02, with 20-degree gaps
  centred on the stand-arm angles 20, 100, 220, 300 (the arms pass through the gaps: segment arcs
  are 60, 100, 60, 60 degrees). gunmetal; rubber connector blocks at the segment ends.
- magneto_stubs 2: tube r 0.014 from each magneto's rear cap (x 0.34) curving out to the ring at
  r 0.34, x 0.32.
- leads 18: braided (kit braid), tube r 0.006, from the ring out along each cylinder's shroud at
  the cylinder angle +/- 6 deg to the two plugs (r 0.615, x -0.05 and +0.105); brass terminals
  both ends, rubber boots at the plugs. Run them in pairs, clipped together by 9 clips on the
  baffles. Each pair bows a little differently; one pair is newer and darker than the rest.

Keep clear: the stand arms pass through your gaps at 20, 100, 220, 300 deg — the gaps are there
for exactly that. The exhaust stubs sit at the cylinder angles from x 0.14 out: your leads hold
+/- 6 deg of offset at r 0.52..0.56 where the stubs live (0.059 m clearance — keep it).

Report: counts (magnetos 2, segments 4, stubs 2, leads 18, clips 9) and the [report] line.
