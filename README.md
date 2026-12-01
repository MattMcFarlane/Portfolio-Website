# Matthew McFarlane — Portfolio

A static React, TypeScript, Vite, and Tailwind CSS portfolio. React Router provides project pages, and Cloudflare Workers serves the built files as static assets.

## Getting started

Install Node.js (a current LTS version), then run:

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. Run `npm run typecheck` to check TypeScript, `npm run build` for a production build, and `npm run preview` to preview that build locally.

## Personalize

Edit `src/data.ts` to update the LinkedIn and GitHub profile URLs, project demo URLs, and project repository URLs. Set a URL to `null` when it is unavailable. Update project purpose, implementation, and challenges in the same file; the latter entries explicitly identify missing details. Replace or add screenshots in `screenshots/` and update imports and descriptions in `src/data.ts`. Add additional screenshots to the project page when available.

## Deploy to Cloudflare Workers

Connect the GitHub repository to the `portfolio-website` Worker and use `main` as the production branch. Set the build command to `npm run build` and the deploy command to `npx wrangler deploy`.

`wrangler.jsonc` serves `dist/` and configures the single-page application fallback for direct project URLs and refreshes. The application does not contact the linked projects until a visitor explicitly follows a configured link. No analytics, polling, or third-party runtime requests are included.

## Structure

- `src/data.ts` — editable project, experience, and URL data.
- `src/main.tsx` — navigation, theme selector, reusable content components, home page, and project routes.
- `src/style.css` — theme tokens, responsive layouts, and accessibility styles.
- `screenshots/` — supplied project screenshots, bundled by Vite.
- `public/` — favicon.
- `wrangler.jsonc` — Cloudflare Workers static asset and routing configuration.
