# Avishouray Raj – Portfolio

Static site, no build step.

## Deploy to Vercel
**Option A (GitHub):** push `index.html` + `vercel.json` to a repo → vercel.com/new → import it → Framework Preset: **Other** → Deploy.
**Option B (CLI):** `npm i -g vercel` then run `vercel --prod` in this folder.

## Edit content
Everything lives in the `CONFIG` object near the bottom of `index.html`.
To show your photo by default, paste an image data URI into `photo`.
