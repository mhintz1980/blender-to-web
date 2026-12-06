# Flat-view prompts (views/)

The exact prompts used for the generated views of the picked concept c1. All at 1152x864,
same scale, plain background, orthographic, no text. If the images are missing (they ship with
the chat deliverable; this file regenerates them with any image generator the skill allows).

Shared base prompt (identical in all):

> Orthographic engineering concept view, perfectly flat-on, no perspective, of a fictional 1940s
> nine-cylinder air-cooled radial piston aero engine with two museum cutaway cylinders with
> signal-red section faces, matte gray-green stacked-ring crankcase, nine bare steel finned
> cylinder barrels, aluminium heads with two rocker covers each, black braided ignition leads to
> eighteen spark plugs, heat-blued steel exhaust collector ring behind the cylinders, polished
> propeller hub and spinner, on a welded steel truss test stand with black casters and yellow
> hazard plates. Whole object fully in frame, plain light gray background, evenly lit, no
> shadows, no text, no logos

| File | The view asked for |
|---|---|
| hero.png | a copy of the picked concept, concepts/c1.png |
| front.png | seen exactly from the front: the nine cylinders in a star pattern around the crankcase, propeller spinner in the center, exhaust collector ring visible behind the cylinders |
| side.png | seen exactly from the side, full profile: propeller spinner at the left, crankcase rings, cylinders pointing up and down in a row, collector ring and accessory case at the right, test stand legs below |
| top.png | seen exactly from above: the engine seen as a star of nine cylinders around the central crankcase, truss stand legs around it |
| rear.png | seen exactly from behind: the round accessory case with two magnetos, braided ignition harness ring, heat-blued exhaust collector ring, and the vertical stand bulkhead behind it |
| closeup_cylinders.png | close-up macro view of the cylinder head cluster: aluminium heads with cooling fins, two rocker covers per head, brass spark plugs and black braided ignition leads, signal-red cutaway section face on one cylinder, worn metal texture |
| closeup_ignition.png | close-up macro view of the ignition harness: braided black leads with brass terminals, metal clips holding leads in pairs on the cylinder shrouds, ring harness with rubber boots, worn engine metal around |
| closeup_exhaust_stand.png | close-up macro view of the heat-blued steel exhaust collector ring with iridescent blue-purple-orange gradient, welded seams, one exhaust stub, and below it the welded steel truss stand legs with a small yellow hazard plate |

These views are pictures of proportions, not drawings with dimensions: where a picture disagrees
with `parts.json`, the file wins (the reason the file exists).
