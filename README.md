# Scroll Cinema 🎬

A free, lightweight, dependency-free template for building **scroll-scrubbed video pages** — the effect where video plays frame-by-frame in perfect sync with the user's scroll (like Apple product pages), without the lag most implementations suffer from.

## Why not `video.currentTime`?

Most scroll-video demos seek a raw `<video>` element on scroll. That's slow and janky on a lot of browsers/devices, because repeated seeking forces heavy re-decoding.

This template preloads the video as an **image sequence** instead and swaps the visible frame based on scroll position. Frame switching is instant and buttery smooth on every device.

## Project structure

```
scroll-video-site/
├── index.html          # the entire site — HTML, CSS, JS in one file
├── assets/
│   ├── video.mp4         # source video (only needed to regenerate frames)
│   └── frames/            # extracted frame sequence (frame_0001.jpg ...)
├── LICENSE
└── README.md
```

## Use it with your own video

1. Drop your video at `assets/video.mp4`.
2. Extract frames with ffmpeg:

```bash
ffmpeg -i assets/video.mp4 -vf "fps=6,scale=720:-1" -q:v 4 assets/frames/frame_%04d.jpg
```

   - `fps=6` extracts 6 frames per second of video. Higher = smoother scrubbing, more storage.
   - `scale=720:-1` caps frame width at 720px, plenty for most screens.

3. In `index.html`, set `FRAME_COUNT` (near the bottom of the file) to match the number of files in `assets/frames`:

```js
const FRAME_COUNT = 251; // number of frame_XXXX.jpg files
```

4. Control scrub speed by changing the `.scroll-track` height — bigger number = slower, longer scrub:

```css
.scroll-track { height: 1400vh; }
```

5. Edit the `.caption` blocks and their `data-range="start,end"` (0 to 1) to place captions at specific points in the video.

## Stack

- Vanilla HTML/CSS/JS — no build step, no framework
- [GSAP](https://gsap.com) + ScrollTrigger for the content-reveal animations (optional — the core scroll-video effect works without it)
- [Inter](https://rsms.me/inter/) for typography

## Deploy

Any static host works: GitHub Pages, Netlify, Vercel, Cloudflare Pages, or a plain file server.

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <YOUR_REPO_URL>
git push -u origin main
# then enable GitHub Pages on the main branch in repo settings
```

## License

MIT — free to use, modify, and redistribute in any project.
