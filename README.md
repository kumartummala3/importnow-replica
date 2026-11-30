# ImportNow – concept replica

Static site (HTML/CSS/JS + Three.js from cdnjs). No build step.

- Home: hero with 3D globe, route ticker, services, scroll-driven 3D port scene, hubs, licence, trips, stories, guides, FAQ, quote form (opens WhatsApp)
- Blog: `#/blog` (category filter, search, pagination) and `#/post/<slug>`

Run locally: `npx serve .` then open the URL. Deploy: import the repo on Vercel (framework: Other).

Built with Claude (layout/code from screenshots of the reference) and reviewed/edited manually.

## Textures
`earth_*` textures (next to index.html) come from the three.js examples (planets textures, r128). If they fail to load, the globe falls back to a generated dot-map. Open the site through a local server (not by double-clicking the file) so the textures can load.
