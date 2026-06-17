Deployment guide for Alectronics

Option A — GitHub Pages (recommended for simple static sites)

1. Create a GitHub repository and push this project to `main`.

   ```bash
   git init
   git add .
   git commit -m "Add Alectronics site"
   git branch -M main
   git remote add origin git@github.com:YOUR_USER/YOUR_REPO.git
   git push -u origin main
   ```

2. The included GitHub Actions workflow will run on push and publish the site to GitHub Pages.
   - The workflow publishes the repository root to Pages. If your site files are in a subfolder, set `publish_dir` in `.github/workflows/deploy.yml` (e.g., `./alectronics`).
   - A `CNAME` file is included with `alectronics.ng` so GitHub Pages will be configured for the custom domain.

3. Configure DNS at your domain registrar for the apex domain `alectronics.ng`:
   - Add four A records pointing to GitHub Pages IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - (Optional) Add a `www` CNAME record pointing to `YOUR_USER.github.io` or to the GitHub Pages domain for your repository.

4. Wait for DNS to propagate. GitHub will provision HTTPS automatically once DNS is correct.

Option B — Netlify or Vercel (easier custom domain management)

1. Sign in to Netlify (or Vercel) and create a new site from Git.
2. Connect your GitHub repo and select the branch (`main`). For Netlify set the build directory to `/` (no build step required for static HTML).
3. After deploy, set the custom domain `alectronics.ng` in the site settings. Netlify will provide DNS records instructions (often easier than apex records).

Notes and next steps
- You must own the domain `alectronics.ng` (purchase from a registrar). I cannot register domains on your behalf.
- After pushing to GitHub, if Pages does not automatically serve the site, go to repository Settings → Pages and select the published branch (`gh-pages` or the workflow will set it).
- If you'd like, I can:
  - Create a ready-to-push Git repository and prepare a commit message.
  - Configure the workflow to publish a specific subfolder (if your project is nested).
  - Generate Netlify-specific configuration or a simple script to zip and upload the site.
