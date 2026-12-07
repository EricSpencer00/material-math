# material math

Procedural textures usually ship as image files, so every new look costs a download. material-math generates stone, metal and torus textures as SVG from a kind and a seed, in the browser, so one line of code produces the same texture every time.

- **Six materials.** `basalt`, `terracotta`, `limestone`, `copper`, `sandstone` and a `torus`.
- **Same seed, same SVG.** A kind and seed reproduce the same output, in the browser or on disk.
- **Lock colours.** Fix the material and the shadow, midtone and highlight colours; randomize the rest.
- **Embed anywhere.** An image-only iframe, or prebuilt SVG files in `assets/`.
- **No image files.** Everything is generated locally, including in embedded views.

[Open the generator](https://ericspencer.us/material-math/)

- Generator: `/?kind=basalt&seed=42`
- Image-only embed: `/embed.html?kind=copper&seed=42`
- Prebuilt files: `/assets/basalt.svg`, `/assets/terracotta.svg`, `/assets/limestone.svg`, `/assets/copper.svg`, `/assets/torus.svg`, `/assets/torus-static.svg`

Paths above are relative to the project root, `https://ericspencer.us/material-math/`. The Embed button produces the full iframe snippet. The same kind and seed reproduce the same SVG. Available kinds: `basalt`, `terracotta`, `limestone`, `copper`, `torus`, `sandstone`, `slate`, `jade`, `travertine`, `bronze`, `silver`. Seeds vary lighting, grain, strata geometry and torus proportions; each kind accepts all 4,294,967,296 unsigned 32-bit seeds.

## Local development

Node 22 or newer:

```sh
npm start
npm test
npm run build
```

Open http://localhost:4317. `src/engine.mjs` is the shared browser-compatible math engine; `src/build.mjs` only writes its output to disk. All randomization runs locally, including in embedded views.

## Artwork

Seeded noise, displaced contours, microrelief lighting, shadows and layered mineral color generate stone and metal. A depth-sorted parametric mesh generates the torus. The torus honors reduced-motion preferences at generation time; the static prebuilt companion contains no animation. SVG filters rasterize at the viewer's chosen resolution and may differ across renderers. These are procedural material studies, not full physically based light transport.

See [technique and primary sources](docs/TECHNIQUE.md). Original procedural artwork, without embedded photographs or copied logos.

[Eric Spencer](https://ericspencer.us/)

## Lock a choice

On the start screen, **don't randomize** opens material selection and three color pickers (shadows, midtones, highlights). Lock material and colors independently; Randomize still varies geometry, lighting and texture. The locks remain active for subsequent generations. Custom colors are included in share URLs, embeds and downloaded SVGs. Escape returns to these controls.
