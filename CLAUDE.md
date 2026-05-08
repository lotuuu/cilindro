# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page three.js visualization that renders Estadio Presidente Perón ("El Cilindro", Racing Club's stadium in Avellaneda) as a real-time wireframe drawing. The "wireframe" look is **not** geometry edges — it's edge-detection post-processing on a normal+depth buffer.

## Running

No build system. Just serve the directory over HTTP and open `index.html`:

```
python3 -m http.server 8000
# then open http://localhost:8000/
```

A static file server is required because the page uses ES modules and fetches `model.dae` via `ColladaLoader`. Opening `index.html` directly with `file://` will fail.

## Files

- `index.html` — everything (markup, CSS, ES module JS) in one file
- `model.dae` — 17 MB Collada export of the stadium
- `model/` — texture/material files referenced by `model.dae`. Note: textures are **intentionally not used** at runtime; the loader silently substitutes empty textures (see "Texture suppression" below). Keeping the folder around just prevents 404 spam during load.

Three.js (v0.160.0) is loaded from unpkg via an importmap — there are no `node_modules` and no package manager.

## Architecture

The visual is produced by a 4-pass render pipeline, not by line geometry:

1. **Pass 1 — Normal + depth capture.** `scene.overrideMaterial = MeshNormalMaterial`, render to `normalTarget` (an RGBA target with an attached `DepthTexture`). World-space normals end up in the color buffer; real depth ends up in the depth texture.
2. **Pass 2 — Sobel + temporal accumulate.** A fullscreen quad runs the shader in `edgeMaterial`: Sobel on the depth buffer (silhouettes, normalized by depth so distant edges don't bloom) and Sobel on the normals (creases). Output is `max(depthEdge, normalEdge) * fg`, blended with the previous frame via `persistence` to latch sub-pixel-jitter edges and damp flicker. Writes to a ping-pong target.
3. **Pass 3 — Blit** accumulated edges to the screen.
4. **Pass 4 — Overlay scene.** The ground grid, plot boundary, and corner ticks live in a *separate* scene (`overlayScene`) rendered with `autoClear = false`. They're not part of `scene` because the `MeshNormalMaterial` override in pass 1 would distort `LineBasicMaterial` lines.

The two render targets `edgePrev` / `edgeCurr` are swapped each frame to feed temporal accumulation.

### Tuning the wireframe look

The three uniforms in `edgeMaterial` (around `index.html:538`) are the primary knobs:

- `depthBias` — how loud silhouettes are
- `normalBias` — how loud creases are
- `persistence` — temporal retention (higher = longer trails / more stable, lower = sharper but flickier)

`camera.near` is deliberately set to `1` (not `0.1`) for depth precision in the Sobel pass.

### Model post-processing on load

After `ColladaLoader` returns, the code does three non-obvious things:

1. **Flatten hierarchy.** Every mesh's world transform is decomposed into local position/quaternion/scale (`m.matrixWorld.decompose(...)`), then re-parented under a fresh `stadium` group. This discards the original Collada hierarchy so subsequent centering/scaling acts on a flat list of meshes.
2. **Center on XZ, sit on ground (Y).** Computed from the bounding box.
3. **Normalize size.** Scaled so `max(width, depth) === targetFootprint` (220 units). All other camera/control values (e.g. `controls.target.set(0, finalH * 0.35, 0)`) assume this normalized size — changing `targetFootprint` cascades.

### Texture suppression

`textureLoader.load` is monkey-patched (`index.html:428`) so failed texture loads silently resolve with an empty texture instead of erroring. This keeps the console clean during the Collada load. It also means **textures are effectively not rendered** — only the geometry matters, since pass 1 overrides materials anyway. If you ever want textured output, you'll need to remove this patch *and* drop the `overrideMaterial` step.

### Resize gotcha

The resize handler (`index.html:709`) recreates `normalTarget` but **does not** recreate `edgePrev` / `edgeCurr`. If you change resolution-dependent behavior, recreate all three.
