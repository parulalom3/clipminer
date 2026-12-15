# ClipMiner AI Team Edition

## Deploy
1. Create a Supabase project. Run `supabase/schema.sql` in SQL Editor once. Disable public signups in Authentication settings. Create the first user in Authentication > Users, then run `insert into public.members(id,email,role) select id,email,'admin' from auth.users where email='YOUR_ADMIN_EMAIL';` replacing the email.
2. Copy `.env.example` to `.env.local` and populate values from Supabase and your AI provider accounts. Never commit secrets. Both providers are selectable; configure both keys to use both. Model IDs are configurable.
3. Run `npm install`, `npm test`, `npm run dev`. Open http://localhost:3000. Test login, short transcript analysis with both providers, team creation, assignment and exports.
4. Push this directory to a private GitHub repository. Import it in Vercel, choose Next.js, set the environment variables from `.env.example` (including public variables at build time), and deploy. Use a commercial-appropriate plan and confirm function duration limits. Configure the deployed site URL in Supabase Auth.
5. Admin creates approved team accounts with unique temporary passwords; distribute credentials securely. Members can change their password while signed in; forgotten-password reset is not implemented.

## Scope and limitations
Two overlapping passes detect short and long content. Exact transcript cue IDs determine boundaries; scores and packaging are AI suggestions. JSON accepts arrays or `{segments:[{start,end,text}]}` with numeric seconds; TXT requires SRT-style timestamps. No untimed text or visual analysis. Analysis runs sequentially from the browser, which must remain open; failed jobs must be restarted. No durable background queue, cost quota, cross-project duplicate detection, PDF/Premiere export, password reset UI, or production security audit yet. CSV and JSON exports and copyable editing reports are included. Admin usage is successful request count, not actual billing. All approved members share the same workspace. Obtain academy permission before uploading internal material. Provider calls and full deployment require live credentials and have not been tested here.
