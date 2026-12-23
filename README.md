# Bouquet Reveal Page

| The page on open | The bouquet |
| --- | --- |
| ![Tap gate](docs/shots/1-gate.jpg) | ![Bouquet](docs/shots/2-bloom.jpg) |

Phone width, from the running page.

A single page built for a phone screen: a quiet tap gate, then a bouquet of tulips blooms, with pause and restart controls. Everything is in one HTML file, no framework and no build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page: HTML, CSS and JS inline |
| `lale.mp4` | The bouquet animation, played as a looping video |
| `poster.jpg` | A frame from the animation, shown until the video starts |

## Audio

The original page played a licensed commercial track. **That audio is not included in this repo**, so the copy here is silent and the music controls are hidden. To use your own track, drop an audio file next to `index.html`, add an `<audio id="music" src="your-file.mp3" loop preload="auto"></audio>` element, and the existing play, fade, mute and seek handlers pick it up.

## Running it

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Opening `index.html` directly from disk also works in most browsers, though the video needs the server in some of them.

## Deploying

Any static host. Upload the folder as is (this was deployed as a Cloudflare Pages project):

```bash
npx wrangler pages deploy . --project-name bouquet-reveal
```

## Credits

The bouquet animation is "Lale Buketi" (tulip bouquet) by Halil Colak, halilcolak.com, rendered frame by frame from the author's published source. The author's on-screen HUD line was removed. The tap gate, the controls and the JavaScript are this project's own.
