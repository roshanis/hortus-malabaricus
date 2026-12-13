# Hortus Malabaricus

A browsable edition of Hendrik van Rheede's Hortus Malabaricus (1678-1693): 713 plants from 784 plates, and every page of all 12 volumes.

Page scans load straight from the Biodiversity Heritage Library's open data (Missouri Botanical Garden copy, public domain). Modern photos are from Wikimedia Commons, each linked to its source.

## Deploy on Vercel

This is a static site. There is no build step.

Option 1, from GitHub:
1. Push this folder to a GitHub repository.
2. In Vercel, choose Add New > Project and import that repository.
3. Framework preset: Other. Build command: none. Output directory: the repository root.
4. Deploy.

Option 2, from your computer:
1. Install the Vercel CLI: `npm i -g vercel`
2. In this folder, run `vercel` and follow the prompts, then `vercel --prod`.

## Files

- index.html: the whole site
- data/plates.json: every plant and plate, with names and how sure each identification is
- data/pages.json: every page of the book, by volume
- data/curated.json: the 51 plants with checked names in four languages and modern photos
- img/: modern photos and plate crops for those 51 plants
