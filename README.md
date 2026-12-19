<div align="center">

<a href="https://refract.dongha.ca"><img src="assets/demo.webp" width="560" alt="Logos turned into glass prisms, each splitting a beam of light into a rainbow"></a>

# Refract

**Turn any SVG into a liquid glass prism.**

A beam of white light bends through your logo's real outline and splits into a rainbow, live in the browser.<br>
WebGL2, zero dependencies.

[**Try it →**](https://refract.dongha.ca) &nbsp;·&nbsp; [Embed it](#embed) &nbsp;·&nbsp; [How it works](#how-it-works) &nbsp;·&nbsp; [Watch with sound](assets/refract-demo.mp4)

</div>

## Features

- **Any logo.** Drop in an SVG or PNG, type a word, or start from a sample. Shape the glass with **Thickness** and **Roundness**.
- **Real optics.** White light is traced at 56 wavelengths through glass modelled on dense flint (SCHOTT SF2), with the colour spread widened 3× so the rainbow reads at this size. Shine it as a **Beam**, or under soft **Studio** light. (The [playground](https://refract.dongha.ca) also has a dark theme.)
- **Steer it.** Hover moves the light, drag spins the logo, double-click resets.
- **Camera** (`K`). Pick an aspect (Free, 1:1, 4:5, 9:16, 16:9) and a resolution (1080p, 2K, 4K). **Photo** renders a PNG offline, framed exactly like the viewfinder. **Video** records up to 60 seconds of your steering, lets you trim it, then re-renders every frame offline to a smooth 30 or 60 fps MP4.
- **Export.** A 2× PNG, or a 3D model:
  - **GLB** for Blender or three.js: 0.2 m wide, with a glass material (transmission, IOR, volume, dispersion).
  - **STL** for 3D printing: watertight, lying flat, 100 mm on its longest side.

  Both are meshed from the exact shape on screen. Shift-click either one for a finer mesh.

Shortcuts: `H` hides the interface, `Space` pauses, `K` opens the camera, `Esc` steps back.

## Embed

`<refract-logo>` is one file with no dependencies. Load it from jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/gh/donghaxkim/refract@99b0c87334ceb77e59266d7047eff47f259fdc4f/dist/refract-logo.js"></script>

<refract-logo sample="meta" thickness="55" roundness="50" background="#f1eee6"
              style="display:block;height:480px"></refract-logo>
```

The [playground](https://refract.dongha.ca) writes this snippet for whatever logo and settings are on screen.

<details>
<summary><b>Attributes, behaviour and React</b></summary>

<br>

| Attribute | Values |
|---|---|
| `src` | SVG or PNG URL (needs CORS if it's on another origin) |
| `text`, `font` | A word to render instead of an image |
| `sample` | `meta`, `x`, `vercel` |
| `light` | `beam` \| `studio` |
| `thickness`, `roundness` | 0–100, on the playground's scales (defaults 55 and 50) |
| `background` | Your page colour, so the glass has something to bend and the render melts into the page. Avoid pure `#fff`: the beam can't be brighter than white. |
| `interactive` | `"false"` turns off hover and drag |
| `poster`, `alt` | Fallback image and text |

- **Events:** `ready` and `error` (with `detail.phase`).
- **Loading:** it loads lazily near the viewport and pauses offscreen and in hidden tabs.
- **Fallbacks:** it shows a still frame for reduced motion, and the poster (or a static logo) without WebGL2.
- **Limits:** each instance uses one WebGL context, and browsers allow about 16 per page.
- **React:** `refract-logo/react` exports `<RefractLogo>`, which maps props to attributes, forwards `onReady` and `onError`, and is safe to import during server rendering. The package isn't on npm yet. Until it is, use the script tag above.

A working example is in `dist/embed-demo.html` (serve it over http).

</details>

## Develop

Open `dist/index.html` in a browser. The whole app is one self-contained file.

```bash
npm run build         # app (dist/index.html) + embed (dist/refract-logo*.js)
npm run build:app     # just the app
npm run build:embed   # just the component
```

| File | What it does |
|---|---|
| `src/engine.js` | Renderer: 3D beam tracer, raymarched glass, themes, export |
| `src/sdf.js` | SVG / PNG / text → signed distance field (Web Worker) |
| `src/mesh.js` | Distance field → watertight mesh, GLB and STL writers (Web Worker) |
| `src/camera.js` | Camera mode: viewfinder, shutter, recording, trimmer |
| `src/samples.js` | The built-in sample marks |
| `src/ui.html`, `ui.css`, `ui.js` | The interface |
| `src/embed/` | `<refract-logo>`, the React wrapper and the demo page |
| `build.mjs` | Combines everything into `dist/index.html` |

MP4 export loads [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) from jsDelivr on demand. Nothing else is external.

## How it works

The logo is never turned into a mesh. Its distance field is extruded into a rounded solid inside the shader and raymarched. The beam is traced on the CPU through that same solid at 56 wavelengths and drawn as continuous spectral ribbons. Nothing in the image is random, so it never looks noisy.

The full story is in [PROCESS.md](PROCESS.md).

## Credits

- Inspired by the prism hero on [vgpu.sh](https://vgpu.sh). The beam's finite-width slicing, per-ray spectral density and pointer mapping are adapted from [vercel-labs/vgpu](https://github.com/vercel-labs/vgpu) (MIT, © 2025 Vercel, Inc.).
- Camera mode's UX is adapted from [3dsvg](https://github.com/renatoworks/3dsvg) by Renato Costa (MIT).
