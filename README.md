# Anatomy Lab (3D) — drop-in package

Male body (2,234 structures) and female body (1,220 structures): 3,454 named 3D structures in total, with systems, search, group isolation ("dissect" a structure piece by piece), hide, X-ray, explode, fly-to, structure descriptions, and simplified breathing and heartbeat animations.

## Files (12 files, all in ONE folder, none above 25 MB)
- `index.html` — the whole viewer. No external scripts or CDN.
- `atlas.json`, `atlas-female.json`, `systems.json` — structure lists, topic groups, descriptions.
- `body-a.bin.gz`, `body-b.bin.gz`, `female-a.bin.gz`, `female-b.bin.gz` — mesh data (about 69 MB in total; one body loads at a time, about 33–36 MB).
- `embed-example.html` — a tiny page that embeds the lab and listens to its events.
- `ATTRIBUTION.md`, `LICENSE-code-MIT.txt`, `README.md`.

## Features
- 3,454 named structures (male 2,234, female 1,220), 19 body systems, search, tap-to-select, isolate a group, hide a piece, X-ray, explode, fly-to, name labels.
- Section tool: sagittal, coronal or transverse cut with a slider and a flip-side button.
- Learn tab: topics grouped by system (taken from the source ontology groups), each with Show topic, Study (step through every structure, mark "Got it") and Quiz (up to 10 questions: identify the highlighted structure, or tap a named structure in 3D).
- Progress (learned structures, best quiz score, mastered topics at 80% or more) is stored in the browser (localStorage), per body.
- Simplified breathing and heartbeat animations.
- All features were written independently for this project. No models, text, quiz questions or code from any third-party app were used.

## Hosting (phone only, GitHub Pages)
1. In your GitHub repository choose **Add file → Upload files**, select all files from this folder (12 files; each is under 25 MB), commit.
2. Settings → Pages → deploy from the branch. Your lab opens at `https://<user>.github.io/<repo>/index.html`.
3. The page must be opened through `https://` (a local file opened from the Files app will not work, because browsers block loading the data files that way).

## Adding it to your study app
Add a section that shows this page in an iframe:
`<iframe src="https://<user>.github.io/<repo>/index.html" title="3D Anatomy Lab" style="width:100%;height:100vh;border:0" allow="fullscreen"></iframe>`
Or copy the folder into your app's static/public directory and point the iframe at it.
Needs WebGL 2 and gzip decompression in the browser (Chrome 80+, Safari 16.4+, Firefox 113+).

## Embedding API (postMessage)
Messages you can send to the iframe: `{target:"anatomy-lab",type:"select",name:"Heart"}` (structure name or id), `{target:"anatomy-lab",type:"edition",value:"female"}`, `{target:"anatomy-lab",type:"system",id:"skeletal",on:false}`.
Events the lab sends to the parent window: `{source:"anatomy-lab",type:"ready",edition,count}`, `{source:"anatomy-lab",type:"selected",id,name,system}`, `{source:"anatomy-lab",type:"quiz-finished",edition,topic,score,total,percent}`. Check `event.origin` on your side before trusting them. See `embed-example.html`.

## Licences (summary, not legal advice)
- Male body: BodyParts3D, CC BY 4.0. The licensor's page (updated 2025-02-27) says CC BY 4.0 and allows distributing derivative works; some old source files still carry a legacy CC BY-SA 2.1 Japan notice. Keep a copy of the licence page with your records and ask a lawyer before a commercial launch.
- Female body: Human Reference Atlas 3D Reference Organ Set (CC BY 4.0) plus lower-limb muscle data (CC BY 4.0).
- Viewer data pipeline and explanation texts: Human Atlas project by ashemag, MIT licence.
- The in-app **Credits** panel must stay visible. Do not remove it.
- Educational use only. Not for diagnosis or clinical decisions.

## Known limits
- The open datasets contain no solid lung meshes (lungs appear as bronchial trees). The breathing animation moves airways, ribs and diaphragm (male only); it is a simplified mechanical animation, not a physiological simulation.
- No cell, tissue or organelle models are included; these need a separate dataset.
- Topics are the groups that come with the source data, not a hand-written MBBS syllabus. Chapter-wise notes would need original writing.
- Some organs are low-polygon (for example each testis is about 200 triangles), because the source data is simplified.
