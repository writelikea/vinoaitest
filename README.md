# Vino AI Studio — starter

## 1. Install
```bash
npm install
```

## 2. Environment
Copy `.env.example` to `.env.local` and fill in:
- Supabase project URL
- Supabase anon/public key
- AI provider API key (server-side only)

Never put a secret/service-role key in a `NEXT_PUBLIC_` variable or browser code.

## 3. Supabase
1. Create a Supabase project.
2. In Authentication → Providers, enable Google.
3. Configure Google OAuth credentials in Google Cloud Console.
4. Set the Supabase callback URL shown in Supabase Auth settings as an authorized redirect URI in Google.
5. Add your local and production site URLs to Supabase Auth URL Configuration.
6. Run `supabase/schema.sql` in Supabase SQL Editor.

## 4. Run
```bash
npm run dev
```
Open http://localhost:3000

## Included in this first foundation
- Next.js + TypeScript + Tailwind
- New responsive RTL dark interface
- Supabase browser/server clients
- Supabase Google OAuth flow
- Authenticated chat API with server-side AI key
- Database schema with row-level security for conversations/messages

## Next build steps
1. Persist conversations and message history in Supabase.
2. Add image generation provider and secure API route.
3. Add website generation workspace with sandboxed preview.
4. Add code workspace.
5. Add user-controlled memory with read/edit/delete controls.
6. Add rate limits, usage tracking, monitoring and production hardening.
