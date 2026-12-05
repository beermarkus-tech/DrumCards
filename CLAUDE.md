# Drum Cards – notes for Claude

- Plain static PWA, no build step: `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`. Hosted on GitHub Pages from `main` (root).
- The owner wants work done directly on `main` and pushed there.
- Every release: raise `BUILD` in `index.html` by 1 (it names the offline cache via `sw.js?build=N`), push, wait for the
  "pages build and deployment" run to succeed, and tell the user the new build number.
- Keep `docs/Drum_Cards_App_Specification.md` in step with features.
