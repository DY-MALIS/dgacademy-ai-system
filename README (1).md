# DGACADEMY AI WorkHub — Prototype

Internal company operating system prototype for DGACADEMY: Dashboard, Documents, AI Knowledge Search, Tasks & Workflow, Student/Customer CRM, Courses & Classes, Payments & Finance, AI Content Creator, Reports & Analytics, Staff & HR, Calendar, Notifications, Settings, and Audit Logs — bilingual (English / Khmer), light & dark mode.

## What's real in this build

- **Real AI** — the AI Assistant and AI Knowledge Search call Claude directly, grounded in the live company data in the app. This only works when opened inside Anthropic's Claude environment (the API call is proxied there, no key needed). On Vercel/GitHub Pages/any other host, AI features will show a graceful "couldn't reach the AI" message instead of working — there's no way around this without a real backend holding a secret API key.
- **Real login check** — sign-in verifies email + password against accounts in Staff & HR. New staff added there (with an email + password) can log in with their own credentials. Still client-side only — not real security, just real functional verification (anyone who views the page source can see the stored data).
- **Google Sign-In (dormant)** — the UI and integration code are ready. To activate, open `index.html`, find `const GOOGLE_CLIENT_ID = '';` near the top of the script, and paste in a Client ID from Google Cloud Console. Until then, clicking the button logs in with a demo account instantly instead of a real Google check.
- **Persistent storage that adapts automatically:**
  - Inside Claude: uses `window.storage` — leads/tasks/payments/documents/etc. are *shared* live for everyone who opens the same Claude link. Theme/language stay personal per person.
  - Standalone (Vercel, GitHub Pages, opened as a local file): automatically falls back to the browser's `localStorage`. Data persists across reloads **on that one browser/device**, but does **not** sync between different people or different devices — there's no server tying them together.
- **File storage** — uploads under 800KB are stored (as base64) and can be viewed/downloaded. Larger files save as metadata only. This cap exists because of shared-storage size limits; it does not change when running standalone.
- **Dependency-free charts** — hand-built SVG, no CDN, always render even fully offline.

## What genuinely cannot be fixed without a real backend

These are architectural limits of a single static HTML file — not bugs:
1. **True multi-user shared data on Vercel/any static host** — requires a real database and server.
2. **Production-grade authentication** — requires server-side password hashing/verification; anything done purely in the browser is inherently visible in the page source.
3. **AI working outside Claude's environment** — requires a backend holding a secret Anthropic API key, since browser JS can never safely hold a secret.

If you need these for real production use, the next step is a real backend project (e.g. Next.js + PostgreSQL + proper auth) — best done with a real codebase and deployment pipeline (e.g. via Claude Code), not a single static file.

## Demo login

- `admin@dgacademy.edu.kh` / `admin123` (Super Admin) — or click "Use demo login" on the sign-in page
- Add more staff logins from the Staff & HR page inside the app (email/password auto-suggested from the name you type)

## Deploy to Vercel

1. Push this repo to GitHub (see below)
2. Go to https://vercel.com/new
3. Click **Import Git Repository**, select this repo
4. Framework preset: **Other** (static `index.html`, no build step)
5. Click **Deploy**

## Push this repo to GitHub

```bash
git init
git add .
git commit -m "Initial commit: DGACADEMY AI WorkHub prototype"
git branch -M main
git remote add origin https://github.com/<your-username>/dgacademy-ai-workhub.git
git push -u origin main
```
