# HomeCal — Supabase-connected MVP

This version connects the static HomeCal site to Supabase Authentication and the database schema created in the Supabase SQL Editor.

## Before deploying\nRun `SUPABASE_FOLLOWUP.sql` once in the Supabase SQL Editor. It adds the age field used by the profile screen and grants the authenticated role table privileges; RLS policies still control which rows each user can access.\n\n## Deploy
1. Replace the existing `index.html` in the root of the `cgrasmick/HomeCAL` GitHub repository with this file.
2. GitHub Pages will redeploy automatically.
3. Open `https://cgrasmick.github.io/HomeCAL/`.

## First-time household setup
1. Sign in using the Supabase account created for the first household member.
2. Create the household. The app displays an invite code.
3. Copy that code and share it privately with the second household member.
4. The second member signs in and joins using that invite code.
5. Each person completes their own Profile tab. Cody's starting weight should be entered as 226 lb, current weight 226 lb, and goal weight 200 lb.

## Important security notes
- The Supabase URL and `sb_publishable_` key are public client configuration. Never place a Supabase secret key or service-role key in this repository.
- Row Level Security is required and was enabled by the initial SQL setup. Test each account separately before entering sensitive data.
- The first household member creates the household; the second joins with the invite code. Share the invite code privately.
- This MVP does not yet include the AI Nutrition Assistant, restaurant nutrition search, barcode/photo recognition, or saved-meal editor.
- Supabase's default email delivery is intended for limited testing. Configure a proper SMTP provider before relying on email delivery for regular use.
- The browser uses Supabase sessions; sign out on shared/public devices.
