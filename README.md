# HUB BOX

Bangladesh-focused shopping discovery and affiliate portal starter.

## Included
- Responsive Bengali-first homepage with English brand styling
- Seven supplied shopping partners
- Search and category filters
- Supabase email/password sign-up and login
- Supabase SQL schema for profiles, roles, and partner directory
- Admin role foundation for future partner management

## Important limitations
- The partner URLs currently point to ordinary merchant homepages, not affiliate tracking URLs. Replace them with your approved affiliate URLs before expecting commission.
- Checkout and payment happen on each merchant's own website. HUB BOX does not process orders.
- The current UI uses a starter partner list in the frontend. The SQL schema supports a database-backed partner directory; connect the admin management screen before production.
- Founder section currently displays the supplied name. Add the supplied logo and portrait files to `public/` and wire them into the header/founder area before deployment. This archive does not embed the uploaded image files.

## Setup
1. Install Node.js 20 or later.
2. Create a Supabase project.
3. Copy `.env.example` to `.env.local` and fill in the Supabase Project URL and anon/public key.
4. In Supabase SQL Editor, run `supabase/schema.sql`.
5. Create your first account from the site.
6. In Supabase Authentication > Users, copy that user's UUID. In SQL Editor run:
   `update public.profiles set role = 'admin' where id = 'YOUR-UUID';`
7. Install dependencies and run:
   `npm install`
   `npm run dev`
8. Open `http://localhost:3000`.

## Deploy
Deploy the project to Vercel or another Next.js host. Add the same two public Supabase environment variables in the hosting dashboard. Configure your production site URL in Supabase Authentication URL settings.

## Before public launch
- Add the actual logo and founder photo in `public/`.
- Replace each merchant homepage URL with the user's own approved affiliate tracking URL.
- Complete the admin partner CRUD interface and verify RLS policies.
- Add privacy policy, terms, contact details, analytics consent, and abuse protections.
- Test email verification, password reset, mobile layouts, and affiliate attribution.
