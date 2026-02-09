# Deploying to Vercel

Steps to deploy this Next.js ChatKit app to Vercel:

1. Push your repository to GitHub, GitLab, or Bitbucket and connect it in the Vercel dashboard.
2. In the Vercel project settings → Environment Variables, add the following variables:
   - `OPENAI_API_KEY` (Value: your OpenAI API key) — **Add as a secret**
   - `NEXT_PUBLIC_CHATKIT_WORKFLOW_ID` (Value: your ChatKit workflow id)
   - `CHATKIT_API_BASE` (optional, default: `https://api.openai.com`)
3. Set the Environment for each variable (Preview/Production) as needed.
4. Build & Deploy: Vercel will run `npm run build` automatically. The default Next.js builder is configured in `vercel.json`.

Notes
- The server-side API route requires `OPENAI_API_KEY` to be set in Vercel; keep it secret.
- Client-visible variables must start with `NEXT_PUBLIC_` (we use `NEXT_PUBLIC_CHATKIT_WORKFLOW_ID`).
- Local development: copy `.env.example` to `.env` and fill values.
- If you need Windows-friendly dev, update the `dev` script in `package.json` (current uses `unset` which is POSIX-only).

Troubleshooting
- If session creation fails, check `OPENAI_API_KEY` and `CHATKIT_API_BASE` values.
- Ensure `app/api/create-session/route.ts` runs on the Edge runtime (already set via `export const runtime = "edge"`).
