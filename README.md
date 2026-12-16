# Nithin SA · Liquid Glass Pro V12.0

This checkout ships the prebuilt portfolio in `dist/`. Netlify serves that folder directly, with no npm build step. The original React/Vite source and the contact function are not included; the source and setup instructions below apply only to a full source checkout.

A prerendered engineering portfolio with a Netlify contact function for [www.nithinsa.in](https://www.nithinsa.in/). React renders the full document during the Vite build. The browser loads CSS, local variable fonts, responsive images and a small module for navigation and scroll reveals. A separate viewer module loads only on pages with previews.

Each section is an independent anchor inside `main`. Content starts visible. `src/reveals.ts` uses Intersection Observer to trigger a single appearance per element. `src/styles/motion.css` defines the timing, smooth navigation and pointer-specific feedback. Reduced motion turns off the transitions, animations and smooth scrolling.

## Appearance and controls

The portfolio, document viewers, message form and optional verification widget use a single bright appearance, including on devices set to dark mode. The opening fades from charcoal edges to silver glass, reveals the wordmark and slides apart to show the portrait. It runs for 1.8 seconds once per tab session. [Replay the opening locally](http://127.0.0.1:4173/?intro=1) to review the timing in `src/styles/opening.css`. A key press, click, tap or scroll dismisses it. Direct section links and reduced motion skip it. Reduced transparency uses solid surfaces.

The viewer supports +, − and 0 for zoom, arrow keys for page changes at normal zoom, and Escape to close. For a multi-page preview, keep the first page in the current fields and put any additional page objects in an optional `pages` array with the same image fields. Keep them in the same approved public folder. The current documents each have one page.

## Run locally

Use Node 24 and npm from the project root.

```sh
npm ci
npm run dev
```

Use [the development server](http://127.0.0.1:4173/) while editing. Run it from this folder. The old `client/` application has been removed. Vite uses the root `index.html`, renders `src/App.tsx` through `vite.config.ts` and loads `src/main.ts` for interactions. Changes to build-time React components reload the Vite configuration.

The [build preview](http://127.0.0.1:4399/) serves the latest `dist/` created by `npm run build`. Run `npm run preview` to start it. Both servers use fixed loopback ports and stop on a port conflict. Development responses disable storage and the preview revalidates cached responses. The page includes a `portfolio-version` meta tag from package.json. There is no service worker. The production build fingerprints CSS and JavaScript. Images use stable paths with revalidation.

The Vite servers display the form. Use Netlify Dev to serve the endpoint. Run `npm run build` followed by `npm run test:netlify` to test the whole submission flow locally with a mock provider and no credentials. See [CONTACT.md](CONTACT.md).

## Verify and build

```sh
npx playwright install chromium firefox webkit
npm run check
npm audit
npm run lighthouse
npm run preview
```

- `npm run check` runs ESLint, Prettier checks, Vitest, the production build and Playwright. Use `npm run format` to apply formatting.
- `npm run build` checks strict TypeScript, generates `dist/`, validates preview dimensions and the published file list, confirms private PDFs are excluded, verifies internal links, and prints compressed bundle sizes.
- `npm run test:e2e` starts its own server on port 4411 against the last build. Set `LOCAL_CHROME=1` to include an installed Google Chrome. Full-page screenshots and document views are saved under `reports/v12/light/`.
- `npm run lighthouse` uses installed Chrome and the last build to generate mobile and desktop lab reports for the bright design in `reports/v12/`.
- GitHub Actions validates pushes and pull requests. It has no deploy step.

## Edit the portfolio

- Open [portfolio.json](portfolio.json) in the project root to edit the profile, hero, navigation labels, education, experience, skills, projects, certifications, gallery, contact message and SEO details. Keep the property names and edit the values. Use full HTTPS links for LinkedIn, GitHub, LeetCode, SkillRack, X and Instagram. Empty profile URLs are hidden. Save and refresh the [development page](http://127.0.0.1:4173/). Run `npm run build` to update the build preview.
- In [Contact](http://127.0.0.1:4173/#contact), **Send Message** opens the full name, email address, subject and message fields. The form submits directly to a Netlify function. The visible email address remains an optional email link. The server recipient is independent of the public profile. Follow the [Resend and Netlify setup guide](CONTACT.md) to enable sending.
- The three home shortcuts have no numbers. The hero uses `profile.location` and shows local time in India, refreshed every minute while the page is visible. The social card omits the clock.
- Edit the five illustrated [Works](http://127.0.0.1:4173/#works) categories in the `works` array. Change each `title` and `description` as needed. The IDs `web`, `app`, `portfolio`, `dashboard` and `ai` select the illustrations in `src/sections/Works.tsx`. Keep résumé projects in the separate `projects` groups.
- To add a project, copy an existing object in `projects.academic.items` or `projects.hackathon.items`. The site numbers the project cards automatically. Choose an icon from `solar`, `alarm`, `scan`, `fan`, `health` or `bus`. Only include a stack, status, images, documentation preview or HTTPS links when verified. Project images and documentation previews belong in `public/projects/`. A documentation preview enables the View Project action.
- Add a credential to `certifications` with its verified title and any known issuer, issue date, category and credential ID. Add `preview` only for an approved image in `public/certificates/previews/`. Preserve certificate colors, signatures, stamps and verification codes. Gallery entries go in `gallery`, with optimized photos in `public/gallery/`. The Gallery section shows a short message until approved photos are available.
- Use `Preview` for each preview. Include a root-relative `src`, meaningful `alt`, and actual pixel `width` and `height`. Use a metadata-free WebP, AVIF, PNG or JPG with a simple filename. Keep source documents in `private/documents/`; only optimized visual previews belong in `public/`. Résumé, certificate and internship previews use the integrated zoomable, fullscreen viewer without download, print or share controls. Credentials without a preview keep a disabled `View` button until a preview is added. Public images can still be saved or captured by browser or operating-system features.
- Keep the source photograph in the ignored `private/portrait.jpg`. Adjust the crop in `scripts/portrait.mjs` and the matching CSS mask in `public/images/silhouette.svg` when changing the photo. The sculpted backdrop uses a lightweight `public/images/liquid-halo.svg` behind the original photo. Pearl and silver reflections and the feathered lower edge are defined in `src/styles/intro.css`. Run `npm run portrait`, then `npm run build`, `npm run social` and `npm run build` again to refresh the social card. Use `public/brand/nithin-sa.svg` for the full wordmark and `public/favicon.svg` for the small symbol.
- Review the résumé preview before release. The original résumé PDF stays in `private/documents/` and is not copied into the public build. Update `profile.resumePreview` in `portfolio.json` to point to a readable image preview in `public/documents/previews/`.

## Netlify

The existing domain remains https://www.nithinsa.in. Use the repository root as the base, Node 24, `npm run build` as the build command and `dist` as the publish directory. The root `netlify.toml` configures the canonical redirect, headers and caching. Keep automatic publishing disabled until explicitly approved. Review a draft deploy before authorizing a production release. Never publish the workspace root, private files, recovery archives or reports.

## Local recovery

Where present, `.recovery/` contains a private Git bundle of the previous site, a separate tar archive and checksums. Run `shasum -a 256 -c .recovery/SHA256SUMS` from the root to check them. Restore to a separate private directory with `git clone .recovery/before-v9.bundle .recovery/restored`. The old dependency tree can be regenerated from its lockfile.

## Deployment and rollback

After release approval, configure the existing Netlify site using the environment variables described in [CONTACT.md](CONTACT.md). Use the repository root, Node 24, build command `npm run build`, publish directory `dist` and functions directory `netlify/functions`. From a checkout linked to the correct Netlify site, run `npx --yes netlify-cli@27.29.0 deploy --build` for a draft. Verify the draft’s contact function, bright appearance and document previews. After production approval, run `npx --yes netlify-cli@27.29.0 deploy --build --prod`.

To roll back a deployment, choose the previous successful production deployment in the existing site's Deploys list and select **Publish Deploy**. To recover the local pre-V12 source, run `shasum -a 256 -c .recovery/pre-v12.sha256`, then extract `.recovery/pre-v12.tar` into a new private working directory. Reinstall dependencies there using its lockfile.
# PortfolioNithin
