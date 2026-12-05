# Lily Bouquet

A 24-second ASCII animation of a 3D flower bouquet, drawn entirely in text. Lilies grow from the stem, open one by one, throw sparks, and shed petals while "FOR YOU <3" types out under a field of stars. The source code that draws it scrolls by in a panel underneath.

It is one HTML file with no dependencies and no build step.

![Lily Bouquet preview](preview.png)

## Run it

Open `lily_bouquet.html` in any modern browser.

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/lily_bouquet.html
```

## Controls

| Input | Action |
| --- | --- |
| Click / tap, or `Space` | Pause and resume |
| `R` | Restart from 0s |
| `?t=12` in the URL | Freeze on a single moment (seconds, 0 to 24) |

If your system is set to reduce motion, the page opens paused on the finished bouquet. Click to play.

## What's in the bouquet

- **5 lilies** (white, pink, apricot): six pointed tepals that curl back at the tips, spotted throats, stamens and a pistil.
- **9 tulips**: egg-shaped cups that start closed and flare open, in red, yellow, purple and orange.
- **16 baby's-breath sprigs**: thin forked stems ending in tiny white blossoms, filling the gaps.
- **Leaves, ribbon and cut stems** gathered at the waist.
- **Effects**: sparks as each flower opens, 16 tumbling petals, 460 twinkling stars with a few flares, and a typed message.

## How it works

Nothing is a pre-drawn image. Every frame is built from math:

1. **Geometry.** Each flower part is generated as a cloud of 3D points with a colour and a surface normal. A lily tepal, for example, is a curved ribbon: the code walks up its centre line, then sweeps across it, wrapping it round the axis when closed and laying it back when open.
2. **Animation.** One `open` value (0 to 1) per flower reshapes the geometry from bud to bloom. Stems grow along curves, petals fall under simple physics, and the whole bouquet sways.
3. **Rendering.** The points are rotated, projected with light perspective, and dropped into a grid of character cells with a z-buffer, so the nearest point wins each cell.
4. **Characters.** Light and surface angle pick a character from a ramp of sparse to dense glyphs. The colour comes from the point. A silhouette pass draws dim `/ \ | -` lines around the edge.
5. **Source panel.** The scrolling code is the real source, read back from the functions with `Function.prototype.toString()`, so it always matches what is running.

## Customize it

All the main settings are constants near the top of the script.

| What | Where |
| --- | --- |
| Where each lily sits, and its size | `LAYOUT` |
| Lily colours | `PAL` and `KINDS` |
| Tulip positions and colours | `TULIPS` and `TPAL` |
| Number of baby's-breath sprigs | `SPRIGS` |
| The typed message and when it starts | `MESSAGE`, `T_MSG` |
| Loop length | `DURATION` |
| ASCII detail (smaller cells = finer) | `CW`, `CH` |
| Sway and camera angle | `yaw()`, `PITCH` |
| Characters used for shading | `RAMP` |

Want a different flower? Add a function that emits points the way `tulip()` does, then call it from `lily()` for your new type.

## Browser notes

- Works in current Chrome, Edge, Firefox and Safari.
- The page uses the JetBrains Mono font from Google Fonts. Offline, it falls back to your system's monospace font and still works.
- Rendering is done on a 2D canvas and runs at about 30 fps on a typical laptop.

## Credits

Inspired by an ASCII rose-bouquet animation by @dwcminh.ascii. This project is an independent rebuild with new lily, tulip and baby's-breath geometry, written from scratch.

## License

Add your license here (for example, MIT).
