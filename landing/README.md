# Nova landing page

Static landing page for Nova, the AI operating layer for growth in home services.

- Single file: `index.html`. No build step. Space Grotesk is embedded as a base64 woff2 so typography works offline with no external font request.
- Fully responsive (desktop, tablet, mobile) and honors `prefers-reduced-motion`.
- Dark theme locked page-wide, single amber accent, pill buttons / 16px containers.

## Imagery

Photo slots currently point at `picsum.photos` seeded placeholders, rendered through a
grayscale + amber duotone treatment so any photo reads on-brand. Each slot has a designed
gradient fallback if the network image is unavailable. Replace with real brand photography
(marked with `TODO` comments in the HTML):

1. Hero main: technician or crew on site, portrait, ~900x1125
2. Hero inset: service trucks or neighborhood street, ~720x480
3. Platform feature cell: rooftop or job-site wide shot, ~1200x1000

## Preview

```bash
open landing/index.html        # macOS
xdg-open landing/index.html    # Linux
```

Deploy by serving `landing/` from any static host (Vercel, Netlify, S3, GitHub Pages).
