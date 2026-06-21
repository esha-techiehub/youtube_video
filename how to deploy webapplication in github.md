# 🚀 Deploy Your Web Application for Free with GitHub Pages

> A complete, end-to-end guide to hosting any static web application on GitHub — **100% free**, no credit card required. Perfect for portfolios, interview prep sites, landing pages, and frontend projects.

---

## 📖 What is GitHub Pages?

**GitHub Pages** is a free static site hosting service built into every GitHub account. Push your code to a repository, enable Pages, and GitHub publishes your site at:

```text
https://<your-username>.github.io/<repository-name>/
```

### ✅ What You Get for Free

| Feature | Details |
|---------|---------|
| **Cost** | $0 — free on public repositories |
| **HTTPS** | Automatic SSL certificate |
| **Custom Domain** | Connect your own domain (e.g. `myportfolio.com`) |
| **Bandwidth** | Soft limit of ~100 GB/month (more than enough for personal sites) |
| **Builds** | GitHub Actions can build React, Vue, Vite, and more before deploy |

### ⚠️ What GitHub Pages Does NOT Support

- Backend servers (Node.js, Python Flask, etc.)
- Databases (MongoDB, PostgreSQL, etc.)
- Server-side rendering at runtime

> **Workaround:** Deploy the frontend on GitHub Pages and use free backend services like [Supabase](https://supabase.com), [Firebase](https://firebase.google.com), or [Render](https://render.com) for APIs.

---

## 🛠️ Prerequisites

Before you start, make sure you have:

1. **A GitHub account** — [Sign up free](https://github.com/signup)
2. **Git installed** — [Download Git](https://git-scm.com/downloads)
3. **A web project** ready to deploy (HTML/CSS/JS, React, Vue, etc.)
4. **Basic terminal knowledge** (copy-paste commands is enough)

Verify Git is installed:

```bash
git --version
```

---

## 🗺️ End-to-End Deployment Flow

```text
┌─────────────────┐
│  Build your     │
│  web app locally│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create GitHub  │
│  repository     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push code to   │
│  GitHub         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enable GitHub  │
│  Pages          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Your site is   │
│  LIVE 🎉        │
└─────────────────┘
```

---

## 📂 Method 1: Deploy a Plain HTML/CSS/JS Site

Best for: simple websites, portfolios built with vanilla HTML, CSS, and JavaScript.

### Step 1 — Prepare Your Project

Your folder should look like this:

```text
my-website/
├── index.html        ← required (homepage)
├── style.css
├── script.js
└── assets/
    └── logo.png
```

> **Important:** `index.html` must be at the **root** of the branch you deploy from (usually `main`).

### Step 2 — Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Enter a repository name (e.g. `my-portfolio`)
3. Set visibility to **Public** (required for free Pages on personal accounts)
4. Click **Create repository**

### Step 3 — Push Your Code

Open a terminal in your project folder and run:

```bash
git init
git add .
git commit -m "Initial commit — portfolio website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repository-name>.git
git push -u origin main
```

Replace `<your-username>` and `<repository-name>` with your actual values.

### Step 4 — Enable GitHub Pages

1. Open your repository on GitHub
2. Go to **Settings** → **Pages** (left sidebar)
3. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` → `/ (root)` → **Save**
4. Wait 1–3 minutes for the first deploy

### Step 5 — Visit Your Live Site

Your site will be available at:

```text
https://<your-username>.github.io/<repository-name>/
```

Example:

```text
https://johndoe.github.io/my-portfolio/
```

---

## ⚛️ Method 2: Deploy a React / Vite / Vue App

Best for: modern single-page applications built with React, Vite, Vue, or similar frameworks.

These apps need a **build step** before deployment. GitHub Actions handles this automatically.

### Step 1 — Configure Base Path (Critical for SPAs)

If your repo is **not** named `<username>.github.io`, you must set the base path so assets load correctly.

**Vite (`vite.config.js`):**

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/<repository-name>/',  // e.g. '/my-portfolio/'
})
```

**Create React App (`package.json`):**

```json
{
  "homepage": "https://<your-username>.github.io/<repository-name>"
}
```

**Vue CLI (`vue.config.js`):**

```js
module.exports = {
  publicPath: process.env.NODE_ENV === 'production'
    ? '/<repository-name>/'
    : '/'
}
```

> Skip this step if your repository is named exactly `<your-username>.github.io` — that repo deploys to the root URL.

### Step 2 — Add a GitHub Actions Workflow

Create this file in your project:

```text
.github/workflows/deploy.yml
```

**For Vite / React:**

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

> Change `path: dist` to `path: build` if you use Create React App.

### Step 3 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit with GitHub Pages workflow"
git branch -M main
git remote add origin https://github.com/<your-username>/<repository-name>.git
git push -u origin main
```

### Step 4 — Enable GitHub Pages (GitHub Actions Source)

1. Go to **Settings** → **Pages**
2. Under **Build and deployment**:
   - **Source:** **GitHub Actions**
3. After the workflow runs successfully, your site goes live automatically on every push to `main`

### Step 5 — Verify the Build

1. Go to the **Actions** tab in your repository
2. Click the latest **Deploy to GitHub Pages** workflow run
3. Confirm all steps show green checkmarks
4. Open the live URL from the deployment summary

---

## 🌐 Method 3: User/Organization Site (Root Domain)

If you want your site at `https://<your-username>.github.io/` (without a repo name in the URL):

1. Create a repository named exactly: `<your-username>.github.io`
2. Push your site to the `main` branch
3. Enable Pages from the `main` branch (root)
4. No base path configuration needed

```text
Repository name:  johndoe.github.io
Live URL:         https://johndoe.github.io/
```

---

## 🔗 Connect a Custom Domain (Optional)

Want `www.myportfolio.com` instead of the GitHub URL?

### Step 1 — Add a CNAME File

Create a file named `CNAME` (no extension) in your publish root:

```text
www.myportfolio.com
```

For React/Vite, place it in the `public/` folder so it gets copied to the build output.

### Step 2 — Configure DNS at Your Domain Provider

Add these records (exact values depend on your provider):

| Type | Name | Value |
|------|------|-------|
| CNAME | `www` | `<your-username>.github.io` |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

### Step 3 — Enable in GitHub

1. **Settings** → **Pages** → **Custom domain**
2. Enter your domain (e.g. `www.myportfolio.com`)
3. Check **Enforce HTTPS** once DNS propagates (can take up to 24 hours)

---

## 🔄 Updating Your Live Site

Every time you push changes to the deployed branch, GitHub redeploys automatically.

```bash
# Make your changes locally, then:
git add .
git commit -m "Update homepage content"
git push
```

For GitHub Actions workflows, check the **Actions** tab to confirm the new deployment succeeded.

---

## 🐛 Common Issues & Fixes

### Blank page after deploy (React/Vite/Vue)

**Cause:** Wrong `base` or `homepage` path.

**Fix:** Set `base: '/<repository-name>/'` in Vite config (or equivalent) and rebuild.

---

### 404 on page refresh (SPA routing)

**Cause:** GitHub Pages doesn't natively support client-side routers.

**Fix:** Add a `404.html` that redirects to `index.html`, or switch to hash-based routing (`/#/about` instead of `/about`).

Example `public/404.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Redirecting…</title>
    <script>
      sessionStorage.setItem('redirect', location.pathname + location.search);
      location.replace(location.origin + '/<repository-name>/');
    </script>
  </head>
  <body></body>
</html>
```

Add this to your `index.html` `<body>`:

```html
<script>
  const redirect = sessionStorage.getItem('redirect');
  if (redirect) {
    sessionStorage.removeItem('redirect');
    history.replaceState(null, '', redirect);
  }
</script>
```

---

### CSS/JS/images not loading

**Cause:** Absolute paths like `/style.css` break on project Pages URLs.

**Fix:** Use relative paths (`./style.css`) or configure the correct `base` path in your build tool.

---

### GitHub Actions workflow failing

**Check:**
1. **Actions** tab → click the failed run → read the error log
2. Confirm `npm run build` works locally first
3. Ensure Node version in the workflow matches your project
4. Verify the artifact `path` matches your output folder (`dist` or `build`)

---

### Site not updating after push

**Fix:**
1. Hard-refresh the browser (`Ctrl + Shift + R`)
2. Check **Settings → Pages** for the latest deployment timestamp
3. Clear browser cache or try an incognito window

---

## 📋 Quick Reference Checklist

Use this before every deployment:

- [ ] `index.html` exists at the publish root
- [ ] All asset paths are relative or use the correct `base` URL
- [ ] Repository is **Public** (for free hosting)
- [ ] GitHub Pages is enabled in **Settings → Pages**
- [ ] For SPAs: GitHub Actions workflow is in `.github/workflows/`
- [ ] For SPAs: `base` / `homepage` matches your repository name
- [ ] First deploy completed (check Actions tab or Pages settings)
- [ ] Live URL loads correctly in an incognito window

---

## 🆓 Other Free Hosting Alternatives

If GitHub Pages doesn't fit your needs:

| Platform | Best For | URL |
|----------|----------|-----|
| **GitHub Pages** | Static sites, portfolios, docs | `username.github.io/repo` |
| **Netlify** | Drag-and-drop deploy, forms, serverless functions | `yoursite.netlify.app` |
| **Vercel** | Next.js, React, automatic previews | `yoursite.vercel.app` |
| **Cloudflare Pages** | Fast global CDN, JAMstack apps | `yoursite.pages.dev` |
| **Render** | Full-stack apps with backend + database | `yoursite.onrender.com` |

For interview prep and portfolio projects, **GitHub Pages is the best starting point** — it keeps your code and live site in one place, looks great on a resume, and costs nothing.

---

## 🎯 Final Thoughts

Deploying to GitHub Pages takes less than 10 minutes once you understand the flow:

1. **Build** your site locally
2. **Push** to a public GitHub repository
3. **Enable** Pages in repository settings
4. **Share** your live URL

Every project you deploy becomes proof of work you can show in interviews, on LinkedIn, and on your resume. Start with a simple HTML page, then graduate to React with GitHub Actions — the process is the same.

⭐ **Push your code. Enable Pages. Go live. It's that simple.**

---

## 📚 Related Guides

- [Mastering the GitHub Code Tab](./github_code_navigationbar_1.md)
- [AI in Software Development Life Cycle (SDLC)](./AI_in_SDLC.md)

---

## 📬 Need Help?

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Community Discussions](https://github.com/orgs/community/discussions)
- [GitHub Pages Troubleshooting](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites)
