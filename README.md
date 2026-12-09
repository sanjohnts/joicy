# Joycy Louis · Business Development Officer, e-Mithram

A one-page website for people who want to open an e-Mithram franchise
(Janasevana Kendram / digital service centre) in Kerala.

## What's here

| Path | What it is |
| --- | --- |
| `joycy-bdo-single-file.html` | The finished website as **one file** (photo and brochure included). Double-click to open, or send it to anyone. |
| `my-react-app/` | The source code (React + Vite). Edit the site here. |
| `my-react-app/src/content.js` | **All the text on the site.** Change wording, phone number, services and FAQs here. |
| `my-react-app/public/` | Joycy's photo, the franchise brochure PDF and its cover image. |

## Editing and rebuilding

```bash
cd my-react-app
npm install            # first time only
npm run dev            # live preview at http://localhost:5173
npm run build:single   # regenerates ../joycy-bdo-single-file.html
```

After changing anything, run `npm run build:single` so the single-file version
stays up to date, then commit both.

## Hosting

The site is deployed on Vercel from the `sanjohnts/joicy` GitHub repo. The
Vercel project's **Root Directory is `my-react-app`**, so the Vercel config lives
in `my-react-app/vercel.json` (install with `npm ci`, build with
`npm run build`, serve `dist`). Keep that setting as it is: unlike the Aneesha
and Sanjohn sites, there is no `vercel.json` at the top of this repo. Every push
to `main` redeploys the site.
