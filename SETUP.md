# AxenProfile — setup and deployment

This is the starter project for **AxenProfile.com**. It contains a polished Next.js UI, badge collection, redemption flow, demo admin code generator, profile preview, and a Supabase integration starting point.

## Important before launch

The UI is a prototype. Until you finish the backend setup, demo profiles and badge codes are stored in the browser's local storage; they are not shared across devices and the demo admin page is not secure. **Do not present demo authentication, admin code generation, or badge ownership as production-secure.** The included SQL is a starting schema, not a complete production backend.

## 1. Run locally

1. Install Node.js LTS.
2. Extract this folder.
3. Open a terminal in this folder and run `npm install`.
4. Copy `.env.example` to `.env.local`.
5. Run `npm run dev`, then open `http://localhost:3000`.

The site can be previewed without Supabase. Authentication will explain that configuration is needed.

## 2. Real email / Google / Apple login

1. Create a Supabase project at https://supabase.com.
2. In Project Settings → API, copy the Project URL and anon/publishable key into `.env.local`.
3. In Authentication → URL Configuration, set the site URL to your Vercel deployment and add `http://localhost:3000/auth/callback` plus your production `/auth/callback` URL to the redirect allow-list.
4. Enable email/password. Configure Google OAuth credentials from Google Cloud Console if you want Google login.
5. Configure Apple Sign In credentials in Apple Developer and Supabase before enabling Apple login.
6. Run `database/schema.sql` in the Supabase SQL Editor.

The schema enables row-level security. Add production-safe server-side logic (RPC or Edge Functions) for issuing/redeeming hashed, expiring, limited-use badge codes and admin-only badge awards. Never place service-role secrets in `NEXT_PUBLIC_*` variables or client-side code. Do not rely on a hidden admin URL as access control.

## 3. Push to GitHub

Create a repository named `axenprofile`, then from this folder run:

```bash
git init
git add .
git commit -m "Initial AxenProfile website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/axenprofile.git
git push -u origin main
```

If you prefer the existing `axon-ai` repository, use that repository only if you intend to replace/add to the existing Axon AI project. A separate repository is safer for this new website.

## 4. Deploy on Vercel

1. Sign in at https://vercel.com.
2. Add New → Project → import your `axenprofile` GitHub repository.
3. Keep the framework preset as Next.js.
4. Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` under Project Settings → Environment Variables.
5. Deploy. Every push to `main` can trigger a new deployment.

## 5. Connect axenprofile.com

You previously used a community DNS/managed-DNS service for `axondev.fs.kg`; the notes from the prior setup identify it as DNS Community. That is not necessarily a registrar where you can purchase `axenprofile.com`. First confirm the domain is registered to you through a registrar that supports `.com`. Then in Vercel → Project → Settings → Domains, add `axenprofile.com` and follow the exact DNS records Vercel displays at your registrar. Do not guess A/CNAME values; use the values shown by Vercel. Add `www.axenprofile.com` too if desired.

## Pages included

- `/` landing page
- `/signup` and `/login`
- `/dashboard`
- `/badges`
- `/redeem`
- `/admin` (demo only until server-side authorization is added)
- `/profile-settings`
- `/:username` profile preview

## Folder structure

The archive intentionally includes 50+ organized folders for routes, components, features, database, assets, hooks, types, tests and docs. Several are starter placeholders reserved for future modules; they are not hundreds of separate implemented features.
