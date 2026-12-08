# 3D Slice Animation — Pure CSS

A runnable reconstruction of the uploaded 13.1-second video.

## What the video shows
- Intro text: “Wait… THIS 3D SLICE ANIMATION IS PURE CSS?”
- A staggered arrangement of vertical image slices forming a 3D stepped visual.
- Dark black/red background, orange glow, perspective, side depth and floor reflection.
- Closing text: “Comment ‘SLICE’ for the source code” and “FOLLOW FOR MORE PURE CSS ANIMATIONS”.

## Implementation
- HTML provides ten slice panels and a mirrored reflection.
- CSS handles perspective, 3D transforms, slice heights, lighting, floor grid, reflection and subtle animation.
- No JavaScript is used.
- `assets/city-art.svg` is the local illustration used as the image source across the slices.

## Run
No dependencies or build step:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000

## Source extraction note
The source-code panels in the video are too small and low-resolution to transcribe reliably. This is a complete, original CSS-only recreation of the visible effect, not a byte-for-byte copy of the creator's source. The exact original image asset is not available, so a locally included SVG illustration is used instead.
