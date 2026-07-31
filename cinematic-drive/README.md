# Rev'd Up — cinematic scroll site

A one-page brand film landing page. Dark, warm, video-led: four full-screen
scroll scenes built from the uploaded footage, with big display typography and
mask-based reveals.

The site takes its name from the shop sign in the footage itself — the
storefront in scene 1 reads **Rev'd Up**, which is also the scene 4 headline,
so the film closes on its own wordmark.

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
    ├── 04-drive.mp4        # Scene 4 — "Rev'd Up."
    └── *.jpg               # poster frame pulled from each clip
```

The `.jpg` posters are single frames extracted from their clips
(`ffmpeg -ss 0.3 -i clip.mp4 -frames:v 1 -vf scale=1024:-2`). Regenerate them
with that command if the footage is ever recut.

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

## "Enter the Drive"

Both CTAs — the one in the hero and the one in the outro — carry `data-drive`.
Clicking either wakes the scene 4 clip (assigning its `src`/`poster` if it
hasn't loaded yet), smooth-scrolls to the point where that scene is fully
revealed rather than its top edge, and restarts the drive from frame zero. The
scroll flies through the whole film to get there, which is the intent.

They are still real `<a href="#scene-4">` links, so they work without
JavaScript, and the jump is instant rather than animated under
`prefers-reduced-motion`.

## Loading behaviour

* Video elements are absolutely positioned inside a fixed-size frame, so the
  layout can never shift while media loads.
* Each video carries a `poster` — a real frame from its own clip — so a scene
  is never an empty box, and the still holds if the video is slow.
* Only the hero video and poster load up front. Scenes 2–4 get their `src` and
  `poster` from `data-` attributes via an `IntersectionObserver` about one
  screen before they arrive.
* Off-screen videos are paused so only one clip is ever decoding.
* An opening curtain holds until the hero can paint, with a 2.5s timeout so a
  slow or failed load never traps the page.
* If a video fails to decode entirely, the poster frame stays on screen — the
  scene still reads as a picture, not a gradient.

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

Copy is anchored to the lower third of each frame with a strong bottom scrim,
because the footage is bright golden-hour desert — the top of every shot is sky
and signage, and burying that under a dark wash wastes the picture. The scrim
stops are the `.frame::after` gradients (with a heavier variant under the
768px breakpoint, where copy stacks into more lines).

The clips carry an AAC audio track. Everything is muted, since browsers require
that for autoplay, but a click on "Enter the Drive." is a user gesture and
could legitimately unmute the drive if you ever want the exhaust note.
