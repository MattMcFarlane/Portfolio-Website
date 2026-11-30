# Matthew McFarlane — Portfolio

A static React, TypeScript, Vite, and Tailwind CSS portfolio. React Router provides project pages; Cloudflare Pages serves the built files without a backend.

## Getting started

Install Node.js (a current LTS version), then run:

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. Run `npm run typecheck` to check TypeScript, `npm run build` for a production build, and `npm run preview` to preview that build locally.

## Personalize

Edit `src/data.ts` to add the LinkedIn and GitHub profile URLs and each project’s live demo URL. Add the public fraud project repository URL there too. Values are `null` until supplied, so placeholder links do not navigate anywhere. The travel repository is private and has no GitHub link. Update project purpose, implementation, and challenges in the same file; the latter entries explicitly identify missing details. Replace or add screenshots in `screenshots/` and update imports and descriptions in `src/data.ts`. Add additional screenshots to the project page when available. Update the contact availability note in `src/main.tsx` when profile URLs are supplied.

## Deploy to Cloudflare Pages

1. Push this directory to a GitHub repository.
2. In Cloudflare, create a Pages project and connect that repository. Choose the production branch.
3. Set the build command to `npm run build` and the build output directory to `dist`. No environment variables or server functions are needed.
4. Choose `matthewmcfarlane` as the project name if available and deploy. Cloudflare assigns the corresponding `pages.dev` domain. A custom domain can be attached later through the Pages project settings.

`public/_redirects` supplies the single-page app fallback for direct project URLs and refreshes. The application does not contact the linked projects until a visitor explicitly follows a configured link. No analytics, polling, or third-party runtime requests are included.

## Structure

- `src/data.ts` — editable project, experience, and URL data.
- `src/main.tsx` — navigation, theme selector, reusable content components, home page, and project routes.
- `src/style.css` — theme tokens, responsive layouts, and accessibility styles.
- `screenshots/` — supplied project screenshots, bundled by Vite.
- `public/` — favicon and Cloudflare Pages route fallback.
