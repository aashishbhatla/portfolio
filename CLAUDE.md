# Portfolio Project — Claude Context

## Project
Aashish Bhatla's personal portfolio website. Deployed at https://aashishbhatla.vercel.app.

## Stack
- Plain HTML/CSS/JS — no framework
- Hosted on Vercel (free Hobby plan), auto-deploys on push to `main`
- GitHub repo: https://github.com/aashishbhatla/portfolio
- Supabase for backend/database

## Supabase
- Project ref: `vmxbzldkdmicdiobaaxg`
- URL: `https://vmxbzldkdmicdiobaaxg.supabase.co`
- Keys are available as environment variables in every Claude Code session (set in `.claude/settings.local.json`)
  - `SUPABASE_URL`
  - `SUPABASE_ANON_KEY` — safe for frontend use
  - `SUPABASE_SERVICE_ROLE_KEY` — server/admin only, never expose in frontend
  - `SUPABASE_PROJECT_REF` — for CLI commands
- Use the Supabase REST API via `curl` with `$SUPABASE_ANON_KEY` or `$SUPABASE_SERVICE_ROLE_KEY`
- Use the Management API with a fresh PAT for schema changes (user must provide token; revoke after use)

## Deployment
Push to `main` → Vercel auto-deploys. No build step needed (static site).

```bash
git add <files> && git commit -m "message" && git push
```

## Key Files
- `index.html` — full single-page portfolio
- `styles.css` — Apple-inspired design system
- `script.js` — scroll animations, counter, mobile menu
- `assets/photo.png` — profile photo
- `.env.local` — Supabase keys (gitignored)
