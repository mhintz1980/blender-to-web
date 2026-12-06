# BUILD-LOG: Meridian R-9 "Cormorant"

The lead's log. Clock times from `date`. This package covers skill steps 1-4 (gallery, flat
views, the parts file, the arithmetic inspection); the Blender build itself happens on the
owner's machine.

## 2026-12-06

- 00:07 - Explored the repo (mhintz1980/blender-to-web): README, both SKILL.md files,
  parts-file reference, prompts (lead, builder, parts-inspector), the beacon example
  (parts.json, shot.json, RULES.md, SCORE.md), kit.py in full.
- 00:16 - Chose the subject: an original, fictional nine-cylinder air-cooled radial engine on a
  welded test stand, with two museum cutaway cylinders — similar complexity to the repo's jet
  engine (303 separate parts here vs 252 there; 8 sections vs 7), peak measurability (rings,
  tubes, plates, a 40-degree polar array), a one-controller moving mechanism (crank, master rod,
  link rods, nine pistons) as the analogue of the nozzle's 18 petals.
- 00:17-00:21 - Step 1, gallery: eight concepts generated (concepts/c1..c8.png, prompts in
  concepts/prompts.md), one big idea changed per image, same camera/light/detail. Picked c1
  (two cutaways) — reasons in concepts/prompts.md. Owner may re-pick: the gallery stands.
- 00:22-00:26 - Step 2, flat views: hero (the pick), front, side, top, rear, three close-ups
  (cylinders, ignition, exhaust/stand) in views/. Contact sheet concepts/gallery.png.
- 00:28-00:33 - Step 3, the parts file: parts.json written from the design numbers (one real
  dimension: cylinder tips at r 0.66 -> 1.32 m engine diameter; stations along x; 8 sections,
  55 item lines, 303 separate parts; envelopes with r_min/r_max where sections nest; interfaces
  block with who-builds-what; materials block: engine_green, alu_worn, paint_signal,
  heat_blued, cast_iron).
- 00:30 - Coarse pass: the skill's envelope_check.py, 0 problems, 24 intended share-space pairs
  (nesting and bolted interfaces — each explained in the interfaces block).
- 00:31-00:35 - Step 4, arithmetic parts inspection: custom check script (fit, clashes, contact,
  buildable, motion, counts/symmetry, missing numbers) -> 7 findings on v1 (review/parts-v1.json):
  arms 5 deg off the barrels; harness ring crossing all four arms; the ring joined to nothing;
  pushrod tubes through the barrels; bounds wide; legs/braces without numbers; magneto edge on
  the envelope limit. Fixed -> v2. Second pass rejected the first fix (20+90k puts an arm
  exactly on cylinder 6): arms now at the uneven angles 20, 100, 220, 300. Third pass: READY, 11
  facts verified, 0 findings (review/parts-check.md).
- 00:36 - RULES.md and SCORE.md filled (pass rule written before any round, per the skill);
  shot.json drafted (24 s, 576 frames, crank/orbit/push curves); eight section briefs written.
- 00:37 - Package complete. What remains, on the owner's machine: pin Blender, run
  new_project.py, drop this package in, one fresh local parts-inspector pass (nobody marks
  their own work), the look pass, then the builders.

Spend so far: 15 image generations (8 concepts + 7 views, hero is a copy of the pick) on the
included image tool; no rented GPU, no rendering.
