# Mock images for the prototype demo

Because Luma's API is currently unreachable, the prototype demo uses pre-sourced placeholder images. The "generate" button still fires a real API call (so the moment Luma's API is back, real generations work) — but if the call fails, the demo falls back to the next image in this folder so the user flow still demonstrates end-to-end.

## What to put here

Pick **one demo scenario** and source 3 images for it:

1. `original.jpg` — the starting image (whatever the user "first generated")
2. `refined-1.jpg` — a believable refinement of `original.jpg` (one element changed; rest preserved)
3. `refined-2.jpg` — a further refinement of `refined-1.jpg`

The three images should look like a coherent refinement chain — same composition, same subject, with **visibly small changes** between them. The "small change → preserved everything else" feeling is the entire point your video is demonstrating.

## Suggested scenarios (pick one)

| Scenario | Original | Refined-1 | Refined-2 |
|---|---|---|---|
| Tabletop product | Ceramic bowl on wooden table | Glass bowl on same table | Glass bowl with morning light |
| Interior | Modern living room | Same room, warmer lighting | Same room, plants added |
| Landscape | Mountain at dawn | Same mountain, sunset palette | Sunset + softer fog |
| Character portrait | Person, neutral background | Same person, garden background | Same person, garden + golden hour |

Any of these maps cleanly to your "Smart Select → small change" hero interaction.

## Where to source

Pick what's fastest for you:

- **Unsplash** (https://unsplash.com) — royalty-free, high quality. Search the scenario and use the photographer's variations.
- **Pexels** / **Pixabay** — same.
- **Other AI tool** you have access to (Midjourney, DALL-E, Stable Diffusion via Krea, etc.) — generate a base and use that tool's variation feature.
- **Photoshop / Pixelmator / even Preview** — start with one source image and lightly edit two variations yourself. This is actually the most controlled option for the "small change → big change" story.

## File format

- JPEG or PNG, no preference
- 16:9 aspect ratio works best with the default Forma canvas card sizing
- ~1280×720 minimum, ~1920×1080 ideal (you'll be screen-recording at 1080p+)
- Keep file size under 1 MB each — browser-loaded, no point being larger

## Region definitions (for the fake Smart Select)

For each image, define 2–3 invisible click regions in the code. Suggested format:

```json
{
  "original.jpg": {
    "regions": [
      { "label": "bowl",     "polygon": [[120, 340], [410, 340], [410, 560], [120, 560]] },
      { "label": "table",    "polygon": [[0, 560], [1280, 560], [1280, 720], [0, 720]] },
      { "label": "background","polygon": [[0, 0], [1280, 0], [1280, 340], [0, 340]] }
    ]
  }
}
```

Coordinates are in image pixels. Use a simple point-in-polygon test in JS. The "bowl" region click triggers "make it ceramic" → swaps to `refined-1.jpg`. The next refine swaps to `refined-2.jpg`.

For the video, you only need **one click path to work cleanly**. Hardcode that path and don't worry about exhaustive coverage.
