# Meridian R-9 "Cormorant": how a pass is decided

Written by the lead **before the first round**, and not changed to fit a result. If the bar has
to move, the owner moves it, and the log says when and why.

## The bar

Put beside the reference shot (the repo's engine render, for level of finish only), a viewer
puts both in the same league. If there is no reference: a museum-display visitor would believe
this is a photograph of a real engine on a real test stand.

Feel decides. Numbers steer fixes; they do not decide.

## The feel

A workshop machine, twenty years into a test-cell life, heavy and used. Dark room, one strong
key and a cool rim; the metal reads gunmetal and steel, not grey plastic. The colour story is
discipline: gray-green case, bare-steel barrels with burnt oil, aluminium heads, and two signs
of what it is — the heat-blued exhaust ring and the signal-red cutaway faces. The big moment is
the crank turning: the piston rises behind the red window, the rods swing, and it should feel
like weight, not like a slider. Nothing sparkles except the spinner.

## Check A: is it built right? (against our own numbers)

Source of truth: `parts.json`. Run by `tools/assembly_check.py` and by a fresh inspector who
built nothing, **on the files that are actually rendered** (run it again after any late change:
late fixes break neighbours).

| # | Test | Pass |
|---|---|---|
| A1 | Every section inside its envelope | `[part] ... envelope OK` for all |
| A2 | Counts (the ones `parts.json` gives) | exact: 9 barrels, 9 heads, 18 rocker covers, 18 plugs, 18 leads, 18 pushrod tubes, 9 stubs, 9 pipes, 36 hold studs, 4 arms, 303 separate parts |
| A3 | Assembly | no open attachment, no floating object, no overlap between sections that do not attach |
| A4 | Moving parts | with `POSES=t1,t2` (crank at 0 and 180 deg) no piston, rod or pin leaves its barrel or crosses the drum inner face r 0.28 |
| A5 | Our own design | an inspector lists five clear differences from the reference's design; nothing traced |
| A6 | This object's cues | the two cutaway faces are signal red; the collector ring is heat-blued with the gradient hottest at the stubs; cylinder 1 points straight up |

## Check B: the blind check (this is the pass)

Two fresh judges. They built nothing, saw no earlier round, and are not told which side is ours.
Each gets only the files `tools/blind_sheet.py` wrote, and the feel paragraph above:
- large pairs at 4 s, 12 s (the push-in is at the cutaway then) and 20 s
- the fast moment, frame by frame: 6 s to 8 s, the crank catching
- **the whole shot**, every second at 4 frames a second (a pass judged on a handful of stills is
  not a pass on the shot)

Each answers, in this order:
1. Gut read, before looking closely: which looks like the more expensive piece of work, and by
   how much? (same league / a step apart / not close)
2. Overall, 1-10 for A and for B.
3. Which is the professional's, and how sure (0-100%)?
4. The three things that give the weaker one away, most damaging first, each as something a
   builder can act on.
5. The criteria below, 1-10 for A and B.
6. Second by second: where does each one go dead, break or drop in quality?

| # | Criterion | What it is really asking |
|---|---|---|
| B1 | Detail | Do the fins, bolts and leads reward the push-in, or go plain when the camera gets near? |
| B2 | Materials | Used, heavy and real, or clean and plastic? |
| B3 | Light | Moody and readable, or just murky? |
| B4 | Motion | Does the crank turning through weight, or is it a slider? Does the piston read behind the red window? |
| B5 | Air and lens | Does it feel shot through a camera? |
| B6 | Set | Does the stand and floor hold up, or does only the engine look finished? |
| B7 | The moment | Does the catch at 6-8 s hit? |

**Pass:** both judges say "same league" or better for ours, **and** rate ours within 1 point of
the reference overall, **and** no criterion has ours more than 2 points under. A judge who picks
ours as the professional's, or is under 65% sure which is which, counts as a pass from that
judge. With **no reference**, the pass rule is: both judges 7 or more overall and no criterion
under 6, and the same three-weakest-things report.

**If scores stall for two rounds, change the approach, not the bar.** Look at what is in the
frame before tuning anything.

## What this check cannot do, and who covers it

- Judges read frames, not a playing video, and they cannot hear. The owner watches it play and
  listens.
- Judges tend to be generous, and the test can leak (file names, session names). Name nothing
  "ours", and tell judges to ignore hints.
- If the reference is a compressed download and ours is a clean render, the test leans our way
  even after the shared JPEG pass. Say so in every report of a pass.
- **A pass means "ready to show the owner", not "approved".** Their eyes are the last word.

## Guide numbers (not a gate)

The reference (the repo engine render, for finish only): dark background, key from upper left,
rim from behind; no pixel reads brighter than about 0.9; the object fills about 60% of the
frame's height at the opening. Our draft frames should sit near these, not exactly on them.

## The loops

1. **Look first:** the stand-in, the set, the light and the camera at two or three moments,
   before any detail. The lead and one inspector agree the mood is there.
2. **Section loop (each builder):** preview beside the flat view and the reference, three fix
   rounds at most.
3. **Round loop (the lead):** draft frames of the whole shot, blind sheets, two fresh judges,
   fix what gives it away, repeat.
4. **Final:** every frame at final quality, then Check A and Check B once more on the result.

Every round goes in `BUILD-LOG.md` with the sheets, the answers, the numbers and what changed.
Clock times come from the `date` command, never from memory.
