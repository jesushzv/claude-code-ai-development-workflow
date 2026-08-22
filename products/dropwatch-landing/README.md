# DropWatch — validation landing page

Single-page React app (Vite + TypeScript) built from the DropWatch validation
brief. Its only job: prove demand by capturing founding-user emails.

## Run

```sh
npm install
npm run dev        # local dev
npm run build      # production build → dist/
node scripts/qa-shots.mjs  # QA screenshots + og.png capture (needs Playwright chromium)
```

## Deployment

Vercel project `dropwatch-landing` (team `jesushzvs-projects`) is linked to
this repo with root directory `products/dropwatch-landing`. Every push gets a
preview deployment; merging to the default branch deploys production at
https://dropwatch-landing-jesushzvs-projects.vercel.app

## Lead capture

Signups POST to Supabase (`business-helper` project, table `dropwatch_leads`)
via the REST API with the publishable key. Stored per lead: email, source
(which CTA), tier (if a pricing button was clicked), timestamp.

Security model (see `supabase/migrations/20260822_dropwatch_leads.sql`):
RLS enabled; anon may INSERT only (email format enforced by check
constraint); SELECT/UPDATE/DELETE are revoked outright, so nothing can be
read or changed with the key shipped in the bundle. The publishable key is
public by design — no secrets live in this repo.

Every form carries a visually-hidden honeypot field; submissions that fill
it are silently dropped client-side.

Read leads (owner only, via Supabase dashboard / MCP):

```sql
select email, source, tier, created_at from dropwatch_leads order by created_at desc;
```
