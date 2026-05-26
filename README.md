# Geometric Galaxy — HTML5 Canvas Graphics Pipeline Demo

**Unit:** Multimedia Applications  
**Student:** Muiyuro | Strathmore University

## Live Demo
> GitHub Pages link goes here after pushing to GitHub

## What it is
An interactive space scene built entirely with **HTML5 Canvas + CSS + JavaScript** — no external libraries.

## Graphics Pipeline Stages Demonstrated

| Stage | Where in code |
|-------|--------------|
| **Application Stage** | Scene-graph object definitions, delta-time simulation loop (`requestAnimationFrame`), user input handling (click + mousemove) |
| **Geometry Stage** | `rotate2D()`, `orbitalPos()`, `buildSpikeVertices()`, `localToWorld()` — all vertex/transform math before any draw calls |
| **Rasterization Stage** | All `ctx.*` draw calls — `arc`, `fillRect`, `lineTo`, radial/linear gradients that map geometry to pixels |

## Scene Objects (≥ 2 required)
1. **Sol** — sun with a rotating spike corona and pulsing glow
2. **Planet Alpha** — inner planet (cyan) with an orbiting moon
3. **Planet Beta** — outer gas-giant (violet) with elliptical rings
4. **Asteroid belt** — 70 asteroids between the two orbits
5. **Shooting stars** — auto-spawned + click-spawned, with gravity

## Interaction
- **Click** anywhere to launch a shooting star from that point
- **Move the mouse** to warp the background nebula cloud

## How to run locally
Just open `index.html` in any modern browser — no server needed.

## How to publish on GitHub Pages
1. Push this folder to a GitHub repository
2. Go to **Settings → Pages → Source: main branch / root**
3. GitHub will publish it at `https://<username>.github.io/<repo-name>/`
