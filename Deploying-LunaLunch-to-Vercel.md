# Deploying LunaLunch to Vercel

This guide explains how to deploy the LunaLunch React + Vite prototype to Vercel using either:

1. The **Vercel website (GitHub integration)**  
2. The **Vercel CLI from a VS Code terminal**

---

## Prerequisites

- A GitHub repository containing the LunaLunch code
- A Vercel account: https://vercel.com
- Node.js and npm installed locally (for CLI deployment)

LunaLunch is a **Vite + React** app. Build/output details:

- Build command: `npm run build`
- Output directory: `dist`

---

## Option 1 — Deploy via Vercel Website (GitHub Integration)

This is the simplest method once the repo is on GitHub.

### 1. Connect GitHub repo

1. Go to **https://vercel.com/dashboard** and log in.
2. Click **“Add New…” → Project”**.
3. Under **Import Git Repository**, click **“Continue with GitHub”**.
4. Authorize GitHub if prompted.
5. Find and select the `luna-lunch` repository.
6. Click **Import**.

### 2. Configure project settings

When Vercel asks for project settings:

- **Framework Preset:** `Vite`
- **Build Command:** `npm run build`  (default for Vite)
- **Output Directory:** `dist`        (default for Vite)
- **Install Command:** `npm install`  (default; leave as-is)

You generally do not need any environment variables for this prototype.

Click **Deploy**.

### 3. Wait for deployment

Vercel will:

- Install dependencies
- Run `npm run build`
- Upload the `dist` directory

Once complete, you’ll get a live URL like:

`https://lunalunch.vercel.app` (the exact subdomain may differ).

You can rename the project / domain from the Vercel dashboard under **Settings → Domains**.

---

## Option 2 — Deploy from VS Code using Vercel CLI

Use this if you want to deploy directly from your local machine.

### 1. Install dependencies and test locally

From the project root (where `package.json` lives):

```bash
npm install
npm run dev
