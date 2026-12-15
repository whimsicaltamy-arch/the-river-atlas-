# The River Atlas — first working version

Static site, no build step. Open `index.html` through any local server (e.g. `npx serve .`) or drop the contents into your repo's `public/` or root.

## Replacing assets
Environment images live in `assets/river/` (same file names you listed). They are placeholders made from your two river references, tinted for the five project worlds. Replace any file with the same name and nothing else changes:
okeanos, hippocrene, source-pool, river-channel, confluence, project-worlds/{dumbo,kavach,myo-relief,medicare,lume}.webp

Portfolio crops live in `assets/portfolio/<project>/`. They are cut from the compressed PDF; replace them with your original renders and sketches (same names).

## Where things are
All scenes, content and effects are in `index.html` (the `PR` array holds the project content, taken from your portfolio text).
