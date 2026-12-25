polywright works on its own. These plugins either call it or are called by it. For each one, this page covers what passes between them, an example, and when the pair is worth having.

## pixelwright

[pixelwright](https://github.com/m4bwav/pixelwright): `pw.py directions` renders a unit in every facing; `pxw.py rendersheet` makes the pixel art sheet.

**Handoff.** A folder with the renders and `directions.json` (canvas, scale, pivot, facings, part colours).

**Example.** [A unit in every direction](Recipes#a-unit-in-every-direction).

**Use both when** a 2D game's unit has to turn or walk in eight facings and must stay the same unit.

## artwright

[artwright](https://github.com/m4bwav/artwright): Concept art and turnarounds go to artwright-judge, and renders are checked against artwright's coverage floor.

**Handoff.** polywright renders a turnaround or concept sheet and hands the folder and brief to artwright-judge. After rendering, coverage is checked against same-class neighbours with artwright's coverage floor and fixed by massing, props, then zoom.

**Example.** A hero prop: four turnaround views go to artwright, which flags a weak silhouette from the side before any retopology starts.

**Use both when** a model starts from images. Fixing a design at the image stage is cheaper.

## threewright

[threewright](https://github.com/m4bwav/threewright): Target `web-threejs`: polywright delivers GLB with meshopt or Draco, KTX2 textures and real size, and threewright loads and budgets it.

**Handoff.** The asset contract's `web-threejs` row sets the format. threewright's `tw glb` counts draw calls per node, and flipped faces that show as holes come back to polywright to fix.

**Example.** A scanned chair is cleaned, compressed and sized in polywright, then dropped into a threewright viewer that passes its perf budget.

**Use both when** the model ends up on a web page.

## cinewright

[cinewright](https://github.com/m4bwav/cinewright): Target `video-blockout`: blockout GLB or .blend, turntable and camera-path renders, and depth and normal passes for the video model. Shot planning stays with cinewright.

**Handoff.** cinewright-sets asks for a set or a crowd. polywright builds the blockout (`pw.py crowd` for armies), renders camera paths and the depth and normal passes, and cinewright feeds those to the video model.

**Example.** A battle shot: cinewright plans the camera, polywright places 400 figures with depth and pose passes, and the video model paints over a layout that holds still.

**Use both when** a shot needs real space and scale that a text prompt keeps losing.

## historywright

[historywright](https://github.com/m4bwav/historywright): A historywright research pack feeds polywright-references: references filtered by object date, non-commercial images kept out of commercial work, and views checked for anachronisms.

**Handoff.** historywright writes a pack with a reference index (per-image dates, licences, sources). polywright-references reads it, filters by the object's date and licence, and checks generated views against it.

**Example.** A 1640s musket: only period references are used, and a generated view with a later flintlock is caught.

**Use both when** the object is real and dated. Accuracy and licence come from sources, not the image model.

## grindwright

[grindwright](https://github.com/m4bwav/grindwright): grindwright's models-and-blockouts lane runs polywright and uses its render sheet as the gate.

**Handoff.** grindwright picks modelling work, polywright does it, and the render sheet is what the lane checks or shows the person.

**Example.** Overnight, three props are blocked out and their sheets wait for review in the morning.

**Use both when** a game needs many models over many sessions.

## fractalwright

[fractalwright](https://github.com/m4bwav/fractalwright): polywright meshes fractalwright's 3D fractals and fractal terrain for games and 3D print.
