# Life-Neurons
# Neuron life

Inspired by biological neurons and Conway's Game of Life. Six overlapping color-coded clusters fire in pulsing bursts, and you can draw reinforced pathways between them to guide signals across the grid. Append `#original` to the URL to switch to a classic wave-and-synapse mode.

## Features

* **Clustered bursts (default mode):** Six soft-blended neuron clusters (`#ff5c8d`, `#4cc3e0`, `#f0b83c`, `#63cf86`, `#a98bff`, `#ff8f5a`) over a `#210b18` dark wine background.
* **Reinforced trails:** Drag across neurons to strengthen directional connections so firing bursts propagate along the path; trail endpoints trigger delayed bursts once nearby neurons recover.
* **Original wave mode (`#original`):** Disables cluster pulses and trails, renders all 8 Moore neighbors with synapse lines connecting firing neurons to prior-step neighbors, and adds spontaneous background sparks.
* **Accessibility & ergonomics:** Respects `prefers-reduced-motion`, pauses automatically when `document.hidden`, caps canvas scaling at `devicePixelRatio <= 2`, and provides `44px` touch-friendly controls.

## Quick Start

Save the HTML file (for example as `index.html`) and open it directly in any modern browser—no build step, bundler, or external dependencies are required.

* **Cluster mode:** Open `index.html`
* **Original mode:** Open `index.html#original`

## Controls

| Action | Cluster Mode | Original Mode (`#original`) |
| --- | --- | --- |
| **Stimulate / burst** | Tap or click (without dragging) to fire a radius-2 disc | Click or drag to fire a neuron and its 8 neighbors |
| **Reinforce trail** | Drag at least 3 cells to draw a directional trail; release to mark an endpoint | N/A |
| **Toggle cluster pulse** | Click buttons `1`–`6` in the footer or press keys `1`–`6` | Hidden |
| **Erase trails** | Toggle **Erase**, then drag over trails to remove reinforcement | Hidden |
| **Clear all trails** | Click **Clear trails** | Hidden |
| **Pause / resume** | Click **Pause** / **Play** or press `Space` (outside focused buttons) | Same |
| **Restart** | Click **Restart** or press `R` | Same |

## How It Works

* **States & firing rule:** Each cell stores a state in `Uint8Array`: `0` (resting), `1` (firing), and `2+` (recovering up to each cell's per-neuron `rest` threshold of `5–7`). A resting cell fires on the next tick if at least `THRESHOLD` (`2`) heard neighbors were firing (`1`).
* **Wiring (`wire`):** In cluster mode, neighbors do not wrap around edges. A cell hears same-cluster neighbors once, and reinforced directional neighbors twice (`[j, j]`) when the dot product with `trail[i]` is `>= -0.01`.
* **Burst timing:** `SPIKES = 3`, `GAP = 12`, `PERIOD = 80`, and `DELAY = 9`. Active cluster pulses repeat on `PERIOD + m * 6` ticks; trail endpoints wait `DELAY` ticks after detecting a wave (`old[e.back]` in `3..6`) before firing.
* **Simulation loop:** Advances every `80ms` via `setInterval`, pre-warming 40 steps on `restart()`.

## Limitations & Notes

* **Viewport coupling:** Grid dimensions derive from `innerWidth / 9` and `height / 9` (accounting for the `<footer>` height in cluster mode). Resizing in `#original` restarts the simulation.
* **No persistence:** Trails, pulses, and cell states live only in memory and reset on reload or restart.
* **Font fallback:** References `Figtree` with a fallback to `system-ui, sans-serif`.
