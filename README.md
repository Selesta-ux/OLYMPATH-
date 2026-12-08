# OLYMPATH— deployable static web app

This is a static, mobile-friendly MVP. It can be hosted on GitHub Pages, Vercel, or Netlify.

## Publish on GitHub Pages
1. Create a GitHub account and a new public repository named `olympath`.
2. Upload `index.html` to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment choose `Deploy from a branch`.
5. Select `main` and `/ (root)`, then Save.
6. Wait for the deployment. GitHub will show the public URL.

## Publish on Vercel
1. Create a GitHub repository and upload `index.html`.
2. Sign in to Vercel with GitHub.
3. Add New → Project, import the repository, and deploy.
4. No build command is required for this static version.

## Important limitations
- This MVP is a front-end demonstration. Profile answers are stored in the browser's localStorage on that device.
- The OLY chat is a demo, not a connected AI model.
- Real accounts, cloud database, multi-device sync, and live AI require a backend (for example Supabase + a server-side AI API).
- Never put private API keys in `index.html` or any public repository.
