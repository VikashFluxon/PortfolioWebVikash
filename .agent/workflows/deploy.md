---
description: How to deploy the portfolio website to production
---

# Deploying Your Portfolio

Since this is a static site built with Vite, deployment is very simple. We recommended using **Netlify** or **Vercel** for free, high-performance hosting.

## Option 1: Drag & Drop (Easiest - Netlify)

1. **Build the project** in your terminal:
   ```bash
   // turbo
   npm run build
   ```
   This creates a `dist` folder in your project directory containing the production-ready website.

2. **Go to Netlify**:
   - Open [app.netlify.com](https://app.netlify.com) and log in.
   - Go to "Sites" -> "Add new site" -> "Deploy manually".

3. **Upload**:
   - Drag and drop the `dist` folder from your project into the Netlify drop zone.
   - It will deploy instantly!

## Option 2: Automated (Recommended - GitHub + Vercel/Netlify)

1. **Push your code to GitHub**:
   - Create a new repository on GitHub.
   - Push your current code to it.

2. **Connect to Vercel/Netlify**:
   - Go to [Vercel](https://vercel.com) or [Netlify](https://netlify.com).
   - Click "Add New Project" / "Import from Git".
   - Select your GitHub repository.
   - **Build Settings** (Usually detected automatically):
     - Framework: Vite
     - Build Command: `npm run build`
     - Output Directory: `dist`
   - Click **Deploy**.

## Updating the Site

- **Option 1**: Re-run `npm run build` and drag the new `dist` folder to Netlify.
- **Option 2**: Just push your changes to GitHub. Vercel/Netlify will automatically rebuild and deploy the new version.
