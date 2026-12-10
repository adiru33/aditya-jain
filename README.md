# Aditya Jain · Engineering Portfolio

Aditya Jain’s engineering portfolio covers Ruby on Rails, Shopify, and applied AI with Python. [View the live portfolio](https://adiru33.github.io/aditya-jain/)

## Stack

- **React 19 and TypeScript** for the page components and portfolio content.
- **Vite and pnpm** for local development and production builds. The build pre-renders the page to static HTML in `dist/`.
- **CSS and Lucide React** for responsive layouts and icons.
- **GitHub Actions and GitHub Pages** for automatic builds and hosting.

## Run locally

Use Node.js 24 and pnpm 11.25.0 to match the deployment workflow. If pnpm is missing, install it with `npm install -g pnpm@11.25.0`.

```bash
git clone https://github.com/adiru33/aditya-jain.git
cd aditya-jain
pnpm install --frozen-lockfile
pnpm dev
```

Open the local URL printed by Vite. Run `pnpm build` to check TypeScript and generate the production site. Run `pnpm preview` to check that build locally.

## Edit the portfolio

| To change | Edit |
| --- | --- |
| Projects, case studies, skills, certifications, and profile links | [`src/content.ts`](src/content.ts) |
| Intro wording and page sections | [`src/App.tsx`](src/App.tsx) |
| Fonts, colors, spacing, and mobile layout | [`src/styles.css`](src/styles.css) |
| Downloadable résumé | Replace `public/assets/Aditya_Jain_Resume.pdf` using the same filename. |
| Profile photo | Replace `public/assets/aditya-jain.jpeg` using the same filename. |

## Publish changes to GitHub Pages

1. Run `pnpm build` locally after editing.
2. Commit the files you edited and push to `main`. This example stages `src/content.ts`.

   ```bash
   git add src/content.ts
   git commit -m "Update portfolio content"
   git push origin main
   ```

3. Check **Deploy portfolio to GitHub Pages** in the repository’s Actions tab. When it succeeds, refresh the live site. [Deployment runs](https://github.com/adiru33/aditya-jain/actions/workflows/deploy-pages.yml)

The repository’s **Settings → Pages** source is set to **GitHub Actions**. [Workflow configuration](.github/workflows/deploy-pages.yml)

## Fonts

The portfolio uses self-hosted IBM Plex Sans with Inter as a fallback. Both SIL Open Font Licenses are in `public/assets/fonts/`.
