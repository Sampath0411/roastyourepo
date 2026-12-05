# RoastMyRepo

Paste a GitHub repo. Get roasted. Then get the truth.

A React + Vite + TypeScript app with a serverless-style backend. The roast is the hook; the audit underneath is the reason people come back.

## Run locally

```bash
npm install
cp .env.example .env      # fill in the keys you have
npm run dev               # http://localhost:5173
```

The dev command starts an Express server with Vite middleware, so the frontend and `/api/*` routes live on the same origin.

```bash
npm run build             # typecheck + production frontend bundle
npm start                 # serve dist + API locally
npm run typecheck
```

Keys are optional: with no `GROQ_API_KEY` / `GEMINI_API_KEY` the app uses the deterministic template roast built from real signals; with no Supabase key it uses an in-memory store. A `GITHUB_TOKEN` is recommended (raises the GitHub API limit from 60 to 5000 requests/hour).

## Deploy to Vercel

- Framework preset: Vite.
- `api/roast.ts`, `api/result/[id].ts` and `api/health.ts` are the serverless functions.
- Set the same environment variables in the Vercel dashboard.
- `vercel.json` rewrites non-API routes to `index.html` for the SPA router.

## Supabase

Run [`supabase/schema.sql`](supabase/schema.sql) in the SQL editor. It creates the `roasts` table and RLS policies for unlisted-by-id access. Results are deleted with the "Delete this result" button on every result page.

## How it works

1. Parse and validate `owner/repo`.
2. Fetch repo metadata, the recursive tree and a capped sample of source files (40 files / 300 KB), plus recent commit messages.
3. Run the deterministic signals engine, which computes the 0–100 score and verdict.
4. Send signals, a README excerpt and a few snippets to Groq (Gemini fallback, template last resort) for the roast, receipt notes and fixes. AI never changes the score.
5. Save the result and return a short permalink.

Caching is keyed by `repo + latest commit SHA + level` for 24 hours. Re-roasting bypasses the cache.

## Safety

Roasts target code, structure and habits only — never the person. Every line must reference a real finding. The audit always comes last. Result links are unlisted, and code is never stored or executed.
"# roastyourepo" 
"# roastyourepo" 
"# roastyourepo" 
