# Meridian R-9 "Cormorant": rules for builders

The object is a fictional nine-cylinder air-cooled radial piston engine on a welded workshop
test stand, with two museum display cutaway cylinders, built for a 24-second film and a model
that will go to the web. The bar: beside the reference (refs/, level of finish only), a viewer
puts both in the same league. `SCORE.md` decides how a pass is counted; `parts.json` is the
source of truth for every number here.

This file is called RULES.md, not CLAUDE.md or AGENTS.md, on purpose: those names load
themselves into every agent in the folder, and the blind judges must not read this.

## Files
- `parts.json`: every part with size, position, material, attachments and counts. **The source
  of truth.** Where a picture or a brief disagrees with it, it wins.
- `shot.json`: the shot's size, length and timing curves (the crank's speed and the camera).
- `views/`: the picked concept and its flat views. For design and level of detail.
- `refs/`: the reference for level of finish and mood, if there is one. **Never trace it and
  never copy its design.** If it is someone else's work it stays on this machine: it is not
  uploaded, not packed, not shown in any output.
- `kit.py`, `build.py`: shared. Read both docstrings first. Do not edit them. If the kit lacks
  something, write it in your own part and tell the lead.
- `parts/NN_name.py`: one file per section, with `build(ctx)` inside. **Write only your own file.**

## Run
```
python tools/bl.py --log logs/<yours>_r1.log -- --parts <NN> --views q_front,side --out previews/<NN>/r1
python tools/bl.py --log logs/<yours>_ctx.log -- --parts 10,20,<NN> --views q_front --out previews/<NN>/ctx
```
`tools/bl.py` finds Blender, waits for its turn on the GPU, writes Blender's output to the log
and prints the lines that matter. Never start Blender's window, never touch its preferences or
add-ons, never use a different Blender from the one the lead named. Parts numbered 00-09 run
only when listed in `--parts`; 80-99 only with `--mode shot`.

## Rules
1. **Script-built.** No downloads, no image textures, no asset files. Everything is geometry and
   procedural shaders, so the whole scene rebuilds from this folder's Python on any machine.
2. **Numbers first.** Take every size, position and count from `parts.json`. Stay inside your
   envelope and off your neighbours (their numbers are in the same file; the `interfaces` block
   has the exact numbers where sections meet). End `build(ctx)` with `ctx.kit.report(ctx.part)`
   and read what it prints.
3. **Root space.** Build in the object's own space as `kit.py` describes it (axis X, x 0 at the
   cylinder plane, angles from +Z), then `kit.adopt(objs)`. The stand (80) is world space
   (floor z = 0 = root z -1.06).
4. **Current Blender API.** `bpy.data` and `bmesh`, not `bpy.ops` (rendering and saving are done
   by build.py). Find nodes by `type`, not by display name. If unsure whether a name exists in
   this Blender version, test it in a tiny run; never guess.
5. **Detail is the job.** The camera ends about 0.9 m from the barrel window of cylinder 3
   (80 deg): fin edges, spark plug terminals, the red cut faces and the piston moving behind
   them must all read there. At the opening distance (2.4 m) what reads is silhouette, bolt
   circles and the colour story. No large plain surface: flanges, bolt circles, split lines,
   ribs, brackets, clips, fittings, seams. Bevel hard edges (`kit.bevel`) so they catch light.
   Repeat with `kit.radial` (shared mesh data); `kit.join` small repeated bits to keep the
   object count sane.
6. **Used and real.** Materials from `kit.mat(key)`; add your own with
   `kit.worn_metal("NN_name", ...)`. Nothing clean, nothing uniformly one colour: this engine is
   twenty years into a test-cell life — burnt oil down the barrels, grime in the fin roots,
   wiped edges on the handles and covers.
7. **Nothing floats.** Every piece is held by something: a bracket, a clamp, a weld, a bolt.
   If the brief does not say what holds it, add what would.
8. **Look at every preview you render.** Open the image. Put it beside the matching flat view
   (design) and the reference (finish). Say what is wrong in plain terms, fix it, render again.
   **Three fix rounds at most** after your first complete version, then stop and report.
9. **You do not pass your own work.** Builders rate their own work about two points too high.
   Report facts: what is there, counts, the `[report]` lines, triangles, seconds per preview,
   what you know is still weak.
10. **Cost.** Keep your part's preview under about 40 seconds. Ask for few, useful previews:
    every builder's renders wait in one queue for the one GPU. Volumes (smoke, haze) only as
    bounded boxes, never a world volume.
11. **Frame-only.** Anything that moves is a function of the frame number (curves in
    `shot.json`, `kit.curve`, `kit.key_each_frame`): no simulations, no caches. The crank angle
    is `kit.curve("crank", frame)`; every piston, rod and the pin follow it as parts.json's
    piston note gives. This is what lets any frame render on any machine.
12. **Names other parts rely on:** root `CORMORANT`; `20_crank_assembly` leaves the pin axis
    per frame in `ctx.shared['crank_pin']` and each wrist position in `ctx.shared['wrist_k']`
    (k = 1..9); `10_crankcase` builds the four mount bosses; nobody else writes those keys.
    `POSES=t1,t2` for the assembly check means the crank at 0 deg and 180 deg.

## Report back (to the lead)
Your file; the `[report]` lines; counts against `parts.json`; preview paths per round and what
changed between them; seconds per preview; anything you changed from the brief and why; what is
weakest.
