WAYFOLD GAMES — how to put this site online (free)

What's inside
  index.html          Main page (Word Rain brand site + links to everything)
  word-rain/          Word Rain game (Korean, Japanese, Spanish, 100 words each)
  word-chain/         Word Chain daily puzzle (60 days of puzzles)
  make-10/            Make 10 daily number puzzle (447 checked puzzles)
  rate/               Freelance Rate Calculator
  arcade/             Language Arcade: 12 vocabulary minigames (2D, 2.5D, 3D, word, audio, sorting, story)

All links between pages are relative, so the folder works anywhere as long as
you upload it with this structure unchanged. No server code, no database.

Option A — GitHub Pages (whole site, free, your own link)
  1. Sign in at github.com and create a new public repository, e.g. "wayfold-games".
  2. Click "uploading an existing file" and drag in EVERYTHING inside this folder
     (index.html and the four folders), then click "Commit changes".
  3. Open Settings > Pages. Under "Build and deployment", choose
     "Deploy from a branch", branch "main", folder "/ (root)", and Save.
  4. After a minute or two the page shows your site address. Open it and check
     every game from the main page.

Option B — itch.io (each game as its own page)
  1. Zip ONE game folder at a time (e.g. the contents of word-rain/).
  2. On itch.io create a new project, set "Kind of project" to HTML,
     upload the zip and tick "This file will be played in the browser".
  3. Paste the description from the "Word Rain 판매·홍보 키트" doc.
  Note: the "All games" links inside each game point to ../index.html and will
  not work on itch.io. Ask Claude for itch.io versions if you go this way.

Before you announce anything
  - Play each game once on your phone.
  - Korean, Japanese and Spanish words still need a native-speaker check.
  - Post only from the Wayfold page.

Credits
  Language Arcade picture cards: OpenMoji (https://openmoji.org), CC BY-SA 4.0,
  recoloured by Wayfold. The recoloured pictures are shared under the same
  licence. 3D: three.js (MIT), loaded from cdnjs. Fonts: Instrument Serif,
  Manrope, Noto Sans (SIL Open Font License).
