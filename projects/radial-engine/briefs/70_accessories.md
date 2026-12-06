# Brief: 70_accessories (the small hardware)

Build parts/70_accessories.py per parts.json -> 70_accessories. Small machines bolted to the
deck's aft face. They are seen mostly at the rear view and in the teardown: what matters is
variety of shape, and that nothing floats.

Must have:
- oil_pump: at 155 deg on its pad, r 0.19, body r 0.0725, x 0.26..0.33, gunmetal, with a cast
  body, a cover plate and four bolts; a little oil weep down its underside.
- oil_screen: at 155 deg stacked aft of the pump, r 0.19, body r 0.04, x 0.33..0.36, alu_worn,
  with a wing-nut clamp.
- fuel_pump: at 295 deg, r 0.19, body r 0.05, x 0.26..0.31, gunmetal, diaphragm cover aft.
- tach_drive: at 20 deg, r 0.22, body r 0.03, x 0.26..0.30, steel_bare, with a flexible shaft
  stub.
- jumpers 2: tube r 0.008 supply and return from the pump's rear to the screen's front, one
  clipped pair, steel_dark with brass ends.
- data_plates 2: brass, blank faces, at r 0.26, x 0.22..0.235, angles 90 and 270 deg on the deck
  rim. Engraving is a texture, not geometry: leave them blank.

Keep clear: the carb dish at 335 deg is 0.130 m centre-to-centre from your fuel pump and only
0.010 m of that is clearance — hold the pump at body r 0.05 exactly. The magnetos at 65 and 245
deg are 50_ignition's.

Report: counts (pumps 3, screen 1, jumpers 2, plates 2) and the [report] line.
