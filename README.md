# Aditya Jain · Engineering Portfolio

A static React and TypeScript portfolio with a Vite build, server-rendered HTML, and native disclosure controls for case studies. Site content is in `src/content.ts`, sections are in `src/App.tsx`, and visual styles are in `src/styles.css`. The portrait and résumé are in `public/assets`.

## Run locally

Use Node.js 22.12 or later and pnpm.

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Run `pnpm build` to check TypeScript and build the static website to `dist/`. Run `pnpm preview` to preview that build.

## Deploy on Vercel

1. Extract this source archive. Create an empty repository in your GitHub account, then run these commands from the extracted directory. Replace the repository URL with your own.

   ```bash
   git init -b main
   git add .
   git commit -m "Add engineering portfolio"
   git remote add origin https://github.com/YOUR-ACCOUNT/YOUR-REPO.git
   git push -u origin main
   ```

2. In Vercel, choose **Add New → Project**, import the repository, and select the **Vite** framework preset. Use the repository root, `pnpm run build` for the build command, and `dist` as the output directory. No environment variables or API keys are needed.
3. Deploy to obtain the Vercel URL. A personal portfolio can use [Vercel Hobby](https://vercel.com/docs/plans/hobby) subject to that plan’s usage terms.
4. For a domain you already own, add it under **Project → Settings → Domains** and enter the DNS records Vercel shows at your registrar. The domain registration is separate from hosting. [Vercel domain instructions](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
5. Edit the relevant content and push to the production branch to deploy the update. Update the résumé by replacing `public/assets/Aditya_Jain_Resume.pdf`.

The `dist/` output also works on a static host. [Vercel’s Vite guide](https://vercel.com/docs/frameworks/frontend/vite) covers platform-specific deployment settings.

## Fonts

The portfolio uses self-hosted IBM Plex Sans with Inter as a fallback. Both SIL Open Font Licenses are in `public/assets/fonts/`.
