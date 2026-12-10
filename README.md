# Mom on Channel 9 — mom.riedling.net

Single-page site that plays a WCPO-TV (Channel 9, Cincinnati) "HomeTown" feature segment, restored from a VHS recording. Hosted on GitHub Pages from this repository. No server-side code or build step.

## Hosting

**GitHub Pages**
- Type: GitHub Pages, deploy from branch
- Branch / folder: `main` / `(root)`
- Custom domain: `mom.riedling.net` (set by the `CNAME` file)
- HTTPS: Enforce HTTPS on
- Jekyll: disabled (`.nojekyll` present)

**DNS**
- Type: CNAME record at the `riedling.net` registrar
- Name: `mom`
- Value: `riedling11.github.io`

**CNAME**
- Type: text file, repo root
- Content: `mom.riedling.net`

**robots.txt**
- Type: text file, repo root
- Content: `User-agent: *` / `Disallow: /`
- Purpose: keeps the site out of search engines. Anyone with the link can still watch.

## Page

**index.html**
- Type: static HTML with inline CSS, no script
- Layout: title, subtitle ("WCPO 9 Cincinnati · Hometown feature · late 1990s"), then one video card, max 1000px wide. Light and dark themes follow the visitor's system setting.
- Player: `<video controls preload="metadata" playsinline poster="media/poster.jpg">` with `<source src="media/hometown.mp4" type="video/mp4">`, a 4:3 frame, and a download link.

## Media

**Video**
- File: `media/hometown.mp4`
- Length: 3:43
- Format: H.264 (CRF 20) + AAC 192 kbps stereo, 48 kHz, MP4 with `faststart`
- Resolution: 960×720, square pixels (4:3)
- Size: about 91 MB (GitHub's per-file limit is 100 MB)
- Seeking: GitHub Pages supports HTTP range requests

**Picture processing applied to the VHS capture** (718×480 source, 8:9 pixel aspect):
```
crop=706:470:6:4,
hqdn3d=2:6:4:8,
colorlevels=rimin=0.06:gimin=0.06:bimin=0.06,
eq=contrast=1.05:saturation=1.18:gamma=0.98,
scale=960:720:flags=lanczos,
unsharp=5:5:0.7:5:5:0.0,
setsar=1,
format=yuv420p
```
- `crop` removes the tape head-switching noise along the bottom and the left edge
- `hqdn3d` reduces VHS noise, stronger on color than on brightness
- `colorlevels` + `eq` restore black level, contrast and saturation lost on tape
- `scale` + `setsar` convert to square-pixel 4:3 at 960×720

**Audio processing**
```
highpass=f=70,
lowpass=f=13000,
afftdn=nf=-35,
loudnorm=I=-16:TP=-1.5:LRA=11 (two-pass, linear)
```
- `highpass` removes low rumble and hum; `lowpass` trims tape hiss; `afftdn` applies light noise reduction
- `loudnorm` raises the level from about −27 LUFS to −16 LUFS (standard streaming loudness), peaks held at or below −1.5 dBTP

**Poster**
- File: `media/poster.jpg`, the "HomeTown / 9 WCPO" title card at 0:02.5 of the processed video

## Broadcast date

The segment carries the ABC-era WCPO logo. WCPO became an ABC affiliate on June 3, 1996 (CBS before that), and that logo design was used until 2002. "HomeTown" was a 1990s WCPO feature series, so the segment most likely aired between mid-1996 and 1999.

## Changing content

**Replace the video** (for example, with a better transfer of the original tape)
1. Encode as H.264/AAC MP4 with `-movflags +faststart`, under 100 MB.
2. Save it over `media/hometown.mp4` (or under a new name and update the `<source>` and download link in `index.html`).
3. Update the running time in `index.html` if it changed, and regenerate `media/poster.jpg` if desired.

Commits to `main` publish automatically, usually within a minute.
