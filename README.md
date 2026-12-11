# Kingdom Kids Academy LLC — Thackerville, Oklahoma

Complete, editable React + TypeScript + Vite website. The design uses custom CSS illustrations and **does not depict actual staff, children, or premises**.

## Local development

Requires Node.js 20+ (Node 22 recommended).

```bash
npm install
npm run dev
npm run build
npm run preview
```

The production build outputs to `dist/`.

## Deploy on Vercel

1. Upload the **contents of this project folder** to a GitHub repository (keep `package.json`, `vercel.json`, `vite.config.ts`, and `index.html` at repository root).
2. Import that GitHub repository into Vercel.
3. Framework preset: **Vite**; install command: `npm install`; build command: `npm run build`; output directory: `dist`.
4. The included `vercel.json` sets these defaults and handles SPA fallback.
5. Any new GitHub commit on the production branch triggers a new deployment if connected.

**Do not upload only the source ZIP into Vercel's static deployment page.** Vercel builds the source through its Git integration or CLI. If deploying already-built static output, use `dist/`.

## Edit business details

Change `content/site.json`. The site imports this data for contact links, hours, license, and Facebook. Keep only verified claims on public pages. If verification changes, update the audit too.

- `facebookUrl`: currently points to a page from the spreadsheet, **not independently verified as controlled by this exact business**.
- `showDirector`: kept `false` due to a disagreement between state record and spreadsheet. Director is intentionally not rendered.
- `capacity` is the **licensed capacity**, not available seats.

## Validation / project structure

- `src/main.tsx` — all website sections, navigation, responsive menu, FAQs
- `src/styles.css` — bespoke design and responsive styles
- `content/site.json` — editable provider information
- `public/favicon.svg` — original simple house mark
- `audit/UNVERIFIED-ITEMS-AUDIT.md` — separate business verification report
- `vercel.json` and `.gitignore` — standard deployment files

Do not reuse images or claims from other providers.
