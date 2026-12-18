# TexTally · GLB texture memory calculator and resizer

**[Studio pricing and walkthrough](https://textally.vaytrixa.in/) · [Example PDF report](https://textally.vaytrixa.in/sample.pdf) · [Open TexTally](https://textally.vaytrixa.in/free) · [Download the offline app](https://github.com/vaytrixa/textally/releases/latest/download/TexTally.html) · [Studio batch edition](#studio-batch-edition)**

A 0.19 MiB GLB can contain 28 MiB of textures in memory. Try the included knot model to see why. Set a 1024 px limit and its estimated texture footprint falls to 12 MiB. You can export both versions and compare them in your own scene.

[![TexTally with its original ribbed knot demo](preview.png)](https://vaytrixa.github.io/textally/)

[See the 30-file batch test and CSV](https://textally.vaytrixa.in/batch-glb-textures) · [Watch the 20-second introduction](https://github.com/vaytrixa/textally/releases/download/v1.2.0/TexTally-VAYTRIXA.mp4)

### Check an asset before shipping it

1. Drop in a GLB from Blender, a product configurator or an architectural walkthrough. Files stay in your browser.
2. Pick a maximum texture edge. Use **Inspect** to compare the original and resized image with a movable divider, then zoom in on fine detail. Uncheck any maps that need their original resolution.
3. Print a PDF report, save the CSV for review or export a separate GLB. Inspect the result in your target renderer before replacing anything.

The free edition processes one model at a time. Open the downloaded HTML in current desktop Chrome or Edge to work offline. No account, installation or cloud upload is needed.

### Studio batch edition

**₹7,999 in India or US$99 internationally, once per studio** for the offline Studio 1.x app. Select up to 30 GLBs (300 MiB total), adjust individual maps, then export a ZIP of models and a combined CSV. Useful for reviewing a product catalog or a project full of props before handoff.

[Download the 18-second Studio walkthrough (WebM)](https://github.com/vaytrixa/textally/releases/download/v1.0.0/TexTally-Studio-demo.webm) to see two models go from a combined estimate of 42 MiB to 18 MiB and export together.

[Request a Studio quote online](https://textally.vaytrixa.in/#order) or [request pricing by email](mailto:vaytrixa@gmail.com?subject=TexTally%20Studio%20quote) at **vaytrixa@gmail.com** with the subject **TexTally Studio** and your country. We'll confirm availability and billing details before purchase. Please keep client assets and payment details out of email and public issues.

### What the numbers mean

TexTally counts each embedded image once at four bytes per pixel with every mip level through 1 × 1. An uncompressed 4096² RGBA8 map with mipmaps costs approximately 85.33 MiB. JPEG quality affects the download size, while pixel dimensions drive this estimate. See the [Three.js texture guide](https://threejs.org/manual/pages/textures.html).

These are estimates. GPU compression, texture sharing, color spaces, skipped mipmaps and renderer choices can change actual usage. Mesh data and render targets are outside the estimate. A smaller texture can still make the GLB larger on disk.

### Compatibility

Use self-contained glTF 2.0 GLBs with one buffer and separate embedded PNG or JPEG images. Maximum 150 MiB per file, 128 images, 8192 px per edge and 34 megapixels per image. Large files need sufficient working memory. KTX2, WebP, Meshopt, external resources, shared image views and custom byte offsets are outside scope. Use [glTF Transform](https://gltf-transform.dev/) for broader pipeline processing.

The browser re-encodes selected resized maps. Review fine text, color profiles, alpha edges and normal maps. Keep originals. Report reproducible issues using synthetic assets only.

### Release checks

Chrome desktop tests cover local file processing, sample and malformed inputs, selective resizing, CSV export and narrow layouts. Sample exports passed the Khronos glTF Validator with unchanged non-image buffer views. The sample was generated with Three.js. See [Three.js license](THREE-LICENSE.txt).





