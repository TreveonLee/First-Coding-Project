# Octane / Roast — cinematic scroll site

A one-page brand film landing page. Dark, warm, video-led: four full-screen
scroll scenes built from the uploaded footage, with big display typography and
mask-based reveals.

## Run it

The page loads video from `media/`, so open it over HTTP rather than
double-clicking the file (browsers block some media over `file://`):

```bash
cd cinematic-drive
python3 -m http.server 8000
# then open http://localhost:8000
```

## Structure

```
cinematic-drive/
├── index.html          # the whole site — HTML, CSS and JS in one file
└── media/
    ├── 01-storefront.mp4   # Scene 1 — "Start Slow."
    ├── 02-passing.mp4      # Scene 2 — "Then Arrive Loud."
    ├── 03-challenger.mp4   # Scene 3 — the coffee-person quote
    └── 04-drive.mp4        # Scene 4 — "Rev'd Up."
```

## How the scroll works

Each scene is a tall block containing a `position: sticky` viewport-height
stage. A single rAF-throttled scroll listener writes three custom properties
per scene — `--p` (raw progress), `--enter`, `--exit` — and every animation is
pure CSS driven off those. Nothing is animated with JS style writes per frame,
so it stays smooth on mobile.

The reveals are deliberately restrained: a `clip-path` inset opening the video
frame, a small scale settle, per-line mask reveals on the type, and opacity.
No parallax scroll-jacking, no scrub-seeking the video (which stutters badly on
phones) — the clips simply autoplay muted on loop while their scene is on
screen.

## Loading behaviour

* Video elements are absolutely positioned inside a fixed-size frame, so the
  layout can never shift while media loads.
* The frame sits on a warm gradient placeholder; each video fades in only after
  `loadeddata`.
* Only the hero video loads up front. Scenes 2–4 get their `src` from
  `data-src` via an `IntersectionObserver` about one screen before they arrive.
* Off-screen videos are paused so only one clip is ever decoding.
* An opening curtain holds until the hero can paint, with a 2.5s timeout so a
  slow or failed load never traps the page.
* If a video fails entirely, the placeholder stays and the type still reads.

## Accessibility / fallbacks

* `prefers-reduced-motion` disables the scroll transforms and swaps looping
  playback for paused video with native controls.
* Without JavaScript all copy renders at full opacity and the hero still plays.
* Videos are muted and carry `aria-label` descriptions; the CTA and chapter
  index are real focusable links with a visible focus ring.

## Changing the content

Headlines, chapter labels and supporting copy live in the `<section>` markup —
each headline line is a `<span class="line"><span>…</span></span>` pair, which
is what the mask reveal animates. Colours and the scene scroll length are
tokens at the top of the stylesheet (`--amber`, `--cream`, `--scene-h`).

The "Octane / Roast" wordmark is a placeholder name, and the final
**Enter the Drive.** button currently returns to the top of the film — point its
`href` at a real destination when there is one.
