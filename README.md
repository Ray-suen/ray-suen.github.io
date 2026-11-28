# Ray Hung Suen — Personal Portfolio

A static, single-page portfolio: hero, résumé, eight professional project case studies, academic projects and contact. Plain HTML and CSS with no JavaScript, no dependencies and no build step.

## Layout

```
dist/                  Deployed site (what you edit and publish)
  index.html           All page content
  tokens.css           Design tokens: colors, spacing, type scale, motion
  base.css             Reset and element defaults
  site.css             Page components (loads tokens.css, then base.css)
  assets/              WebP diagrams, résumé logos, hero and about photos
source/                Original images, never deployed
  diagrams/            Project before/after workflow diagrams
  resume/              Employer and school logos
  photos/              Full-size personal photos (hero background, About me)
.openai/hosting.json   Hosting config (serves dist/)
```

## Preview locally

```bash
python3 -m http.server -d dist 8000
```

Then open http://localhost:8000.

## Add a project

1. Put the before/after diagrams in `source/diagrams/` as PNG.
2. Convert them to WebP into `dist/assets/projects/` (see below).
3. In `dist/index.html`, copy an existing `<article class="case-study">` block inside `#portfolio`, then update the id, title, description, tech line, captions, image paths, sizes and alt text.
4. Update the project count in the section intro if it changes.

## Convert images

Deployed images are WebP (quality 90) to keep the page light; the PNGs in `source/` stay as the lossless originals. Personal photos work the same way: keep the full-size original in `source/photos/` and publish a resized JPEG to `dist/assets/` (`portrait.jpg` for the hero background, `about.jpg` for the About me section).

```bash
python3 - <<'EOF'
from PIL import Image
import glob, os
for p in glob.glob("source/diagrams/*.png"):
    out = os.path.join("dist/assets/projects", os.path.basename(p)[:-4] + ".webp")
    Image.open(p).save(out, "WEBP", quality=90, method=6)
EOF
```

Requires Python 3 with Pillow. Check that `width` and `height` in the `<img>` tags still match the image dimensions.

## Cache busting

CSS is versioned by query string (`site.css?v=N` in `index.html`, plus the `@import` lines in `site.css`). Bump the number of any stylesheet you change.

## Deploy

Publish the contents of `dist/` as a static site. Nothing else needs to be built or uploaded.
