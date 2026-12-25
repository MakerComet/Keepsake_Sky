# Keepsake Sky (WebXR lite)

*A place that keeps what people let go of.*

Hold a light. Let it go. It becomes a star, and it is still there for whoever comes next.

**The whole experience is one file: `index.html`.**

- **On a computer:** double-click it. Press and hold a light to pick it up, let go to release it, drag the dark to look around.
- **On a Quest 3:** the file has to be on a web address that starts with `https://`, because browsers only allow VR on secure pages. Open that address in the Quest browser and press **Enter VR**. Trigger or pinch holds a light. The thumbstick turns you a little at a time.

## Leaving your stars for someone
When all four constellations are full, the page offers **Copy a link to this sky**. Whoever opens that link finds your stars overhead. The link only holds the order you released the lights in.

## Safety
No accounts, tracking, servers or downloads. The page is locked so that only its own script can run and it cannot contact other sites. Finished skies are saved in the visitor's own browser.

## Looking inside (folder `source`)
- `src/sky.js`: the constellations and their notes. The easiest place to start changing things.
- `src/sound.js`: how the bells, hum and sea are made.
- `src/world.js`: island, water, sky.
- `src/main.js`: the story and the hands. Feel settings are at the top.

To rebuild after a change, open a terminal in `source`, run `npm ci`, then `npm run build`. The new page appears in `dist`.
