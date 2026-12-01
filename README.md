# Monocore Docs

Static documentation site for the Monocore design system.

Single-file SPA. Pages include:

- Architecture
- Cold Start Pipeline
- Card — Component Spec
- Card — Design Spec
- Semantic Surface System
- Nested Elements
- Spec Completeness
- Source Libraries
- Flex mapping — radius, spacing and core colors (`index.html#flex-mapping`)

The Flex mapping page is a proposed migration reference, not an approved token
replacement. It retains exact-match gaps, Mobile/Web spacing differences,
Light/Dark alpha differences and L1/L2 color overrides.

## Local viewing

Open `index.html` directly in a browser, or serve the folder:

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

## GitHub Pages

After pushing this repo to GitHub, enable Pages under **Settings → Pages → Build and deployment**, source: `Deploy from a branch`, branch: `main` / `/ (root)`. The site will be served at `https://<user>.github.io/<repo>/`.
