# David Borrull · VFX Compositor

Digital compositor for live-action film and TV, working in **Nuke**. I also build pipeline tools
that bring **ComfyUI**, **Gaussian splatting** and **Blender** into a compositing workflow, so AI
and 3D results come back to the comp as proper scene-linear EXRs, aligned with the shot camera.

Based in Spain · English / Español

[LinkedIn](https://www.linkedin.com/in/davidborrull) ·
[Nukepedia](https://www.nukepedia.com/tools/python/render/comfybridge/)
<!-- Add when ready: · [Website](https://...) · [IMDb](https://www.imdb.com/name/...) · [Vimeo reel](https://vimeo.com/...) -->

---

## Tools

| Tool | What it does |
|---|---|
| **[ComfyBridge](https://github.com/dborrull/nuke-comfybridge)** | Run ComfyUI workflows on your plates from inside Nuke. Workflow library with parameters as knobs, colour round-trip through the Viewer transform, results back as EXR. Local ComfyUI or Comfy Cloud. Also on [Nukepedia](https://www.nukepedia.com/tools/python/render/comfybridge/). |
| **[DBS_SceneProjection](https://github.com/dborrull/DBS_SceneProjection)** | Nuke gizmo: from one frame of a plate, builds a projection camera and fitted geometry (floor, walls, objects as primitives or relief meshes) and wires the projection setup, in USD or classic 3D. MoGe 2 + SAM 3 through ComfyUI, Blender for the fit. |
| **[DBS_SplatTrain](https://github.com/dborrull/DBS_SplatTrain)** | Train a Gaussian splat from a shot already tracked in Nuke and bring it back aligned with the track camera (Nuke 17 splat nodes). Trains with Postshot, Spirula or Brush. Includes DBS_SplatMatte for splat mattes. |
| **[ComfyUI-EXR-Inspector](https://github.com/dborrull/ComfyUI-EXR-Inspector)** | EXR A/B inspection and QC inside ComfyUI: wipe, difference, exact float values, false colour, data layers (depth, normals, vectors), multilayer EXRs. |

All tools are MIT licensed and tested on Windows. Bugs and requests: open an issue in each repo.

## Stack

Nuke · ComfyUI · Python · Blender · USD · OpenEXR / OCIO · Gaussian splatting (Postshot, Spirula, Brush)

---

*Made by David Borrull, VFX compositor. Not to be confused with the animator and illustrator of the same name.*
