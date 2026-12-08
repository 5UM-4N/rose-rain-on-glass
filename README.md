# Rose · Rain on Glass

An interactive, single-file HTML5 Canvas visual experience featuring a procedurally rendered rose behind rain-streaked glass.

## Visual Layers & Architecture

- **`#scene` (Canvas):** Primary procedural rose & stem rendering on a deep radial dark-crimson backdrop (`#1c0710` → `#040103`).
- **`#bloom` (Canvas):** Soft screen-blended glow layer (`filter: blur(26px) saturate(1.35)`, `mix-blend-mode: screen`) for atmospheric lighting.
- **`#water` (Canvas):** Real-time rain droplets and glass refraction/streak simulation layered over the scene.
- **`#vignette` (Overlay):** Subtle radial vignette and diagonal glass specular highlight.
- **`#hint`:** Minimalist auto-fading interaction hint (`11s` fade).

## Files

- `index.html` / `rose-next-level.html` — Self-contained interactive HTML/CSS/JS experience.

## Run Locally

Open `index.html` (or `rose-next-level.html`) directly in any modern browser.
