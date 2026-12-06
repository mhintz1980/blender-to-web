# Meridian R-9 "Cormorant" — the lead package (everything but the Blender build)

An original, fictional **nine-cylinder air-cooled radial piston engine** on a welded workshop
test stand, with two museum-style cutaway cylinders — the subject this project builds in
Blender and takes to the web. It is the sibling of the repo's jet engine: same league of
complexity (**303 separate parts** across **8 sections**; the repo's engine: 252 across 7),
built from the same method — rings, tubes, plates, a 40-degree polar array, one controller
driving a real mechanism (crank -> master rod -> 8 link rods -> 9 pistons, visible through a
signal-red cutaway window, the analogue of the nozzle's 18 petals).

This folder completes the skill's **steps 1-4** — the non-Blender portions — following the
repo's own formats (parts-file reference, prompts, the beacon example, kit.py):

| Skill step | Here | Where |
|---|---|---|
| 1. Gallery | 8 concepts, one big idea changed each, pick recommended | `concepts/` (+ `prompts.md`, `gallery.png`) |
| 2. Flat views | hero, front, side, top, rear + 3 close-ups, ortho, same scale | `views/` |
| 3. The parts file | full `parts.json`: stations, envelopes, items with counts and angles, interfaces with who-builds-what, materials block | `parts.json` |
| 4. Inspection | the skill's `envelope_check.py` (0 problems) + an arithmetic parts inspection (7 findings found and fixed -> v2 READY) | `review/parts-check.md`, `review/parts-v1.json` |
| 5. Rules / pass rule | RULES.md and SCORE.md filled in, pass rule written before round 1 | `RULES.md`, `SCORE.md` |
| (bonus) shot draft, briefs | a 24 s shot.json draft and all eight section briefs | `shot.json`, `briefs/` |
| Log | what was done, when, spend | `BUILD-LOG.md` |

## How to use it (on the machine with Blender)

```sh
python skills/blender-by-parts/scripts/new_project.py ~/cormorant
cd ~/cormorant
cp <this folder>/parts.json shot.json RULES.md SCORE.md BUILD-LOG.md .
cp <this folder>/briefs/*.md briefs/
cp -r <this folder>/concepts views review .      # images and the inspector report
```

Write the full path of your Blender into `blender_path.txt`. If you keep a finish reference
(the repo's engine render is a good one: `docs/img/engine.jpg`), copy it into `refs/` yourself —
the skill keeps references on-machine only. Then paste this to your lead session:

```
Use the blender-by-parts skill.

Build: the Meridian R-9 "Cormorant" per the package already in this project folder — parts.json,
RULES.md, SCORE.md, briefs/ and views/ are written and inspected; do not rewrite them unless a
check says so.
It is for: a 24-second film per shot.json, then a model that will go to the web.
Level of finish: refs/engine.jpg if present (finish and mood only, never its design); else
product-photo quality.
Project folder: ./cormorant
Blender: on PATH

You are the lead. You do not model. Steps 1-4 of the skill are done (see BUILD-LOG.md): the
gallery is picked, the flat views exist, parts.json is at v2 and passed the arithmetic
inspection. Run one FRESH local parts-inspector on it anyway (nobody marks their own work),
apply any fixes, then continue from the look pass: one look builder on the stand-in, then all
eight section builders at once, the assembly check, the blind rounds, final frames.

Stop and show me: the inspector's verdict, the look pass, the first real part previews, each
blind round, and the projected cost of the final render before renting anything.
Nothing is published, posted, pushed or deployed.
```

## What the design is, in one paragraph

Nine finned barrels at 40-degree steps round a five-ring painted crankcase; aluminium heads with
twin rocker covers and two brass spark plugs each; eighteen braided ignition leads clipped in
pairs onto stamped baffles, fed by two magnetos through a four-segment harness ring; nine
induction pipes from a split ring to the barrels' trailing sides; nine exhaust stubs into a
heat-blued collector ring with a downturned tailpipe; small pumps on the rear deck; the whole
engine bolted through four uneven mount angles (20, 100, 220, 300 deg — even 90-degree steps
cannot miss a 40-degree cylinder array) to a dished bulkhead on castored legs. Cylinder 3 (80 deg)
has a signal-red barrel window showing the piston and rod working; cylinder 6 (200 deg) has
windowed rocker covers. Engine diameter 1.32 m, crank axis at 1.06 m, on the stand.

## Honest notes

- **Images.** The 15 generated PNGs (concepts c1-c8, gallery sheet, views) are binary and ship
  with the chat deliverable (`radial-engine.zip`), not through this branch. Drop them in:
  `concepts/` gets c1..c8.png + gallery.png, `views/` gets the seven views (names in
  `views/prompts.md`) — or drag-and-drop them via the GitHub web UI, or regenerate them from the
  exact prompts in `concepts/prompts.md` and `views/prompts.md` with any image generator the
  skill allows. Nothing downstream depends on them being regenerated: `parts.json` is the source
  of truth, not the pictures.
- The flat views are generated images: proportions, not drawings with dimensions. Where any
  picture disagrees with `parts.json`, **the file wins** (that rule is why the file exists).
- The arithmetic inspection here was run by scripts written by the same hand that wrote the
  file. The skill's rule — nobody marks their own work — is why the handoff prompt above asks
  your local agent to run its own fresh parts inspector first.
- The counts that matter to Check A are in SCORE.md; every one of them traces to an item in
  parts.json (303 separate parts: 48 case, 29 crank, 144 cylinders, 15 induction, 26 ignition,
  13 exhaust, 8 accessories, 20 stand).
- If the owner picks a different concept from the gallery (c2 fully dressed, c5 supercharged,
  ...), steps 2-4 must be redone for that variant; this package is built for c1.
