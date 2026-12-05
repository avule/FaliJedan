# FaliJedan

Web app for organizing recreational sports sessions. An organizer posts a session with a fixed capacity, players sign up, and when someone drops out the spot is handed to the first person on the waitlist automatically.

The name is Serbian for *"one short"* — which is the whole problem. Most recreational sports need an exact headcount, so a booked court with one player missing is a cancelled session. Organizing through group chats solves neither reach (the invite only reaches people already in the group) nor reliability (saying you'll come isn't binding and leaves no record). FaliJedan adds both: a public feed of sessions by city and sport, plus attendance tracking with a reliability score and automatic sanctions.

## Stack

| Library | Version | Role |
|---|---|---|
| Next.js | `^16.2.6` | App Router, server rendering, server actions |
| React | `^19.2.6` | components |
| TypeScript | `^5.6.3` | static typing (`strict`) |
| Supabase | `@supabase/ssr ^0.10.3`, `supabase-js ^2.106.0` | PostgreSQL, Auth, Storage, Realtime |
| Tailwind CSS | `^3.4.13` | styling |
| Zod | `^3.23.8` | input validation in server actions |
| Leaflet | `^1.9.4` + `react-leaflet ^5.0.0` | session map (OpenStreetMap tiles) |
| Vitest | `^4.1.9` | unit tests |

## Architecture

The client talks to the database using a **publicly visible anon key**. That is the starting assumption behind the whole model: any request the UI can make can also be made without it, so a check in client code carries no security value.

Three rules follow, and they are applied consistently:

**1. Writes go through `SECURITY DEFINER` RPCs only.** There is no RLS policy permitting writes on `applications` or `appearances` — direct modification is impossible. Everything is changed by database functions (`apply_to_slot`, `withdraw_from_slot`, `approve_application`, `kick_from_slot`, `confirm_appearances`) that check their preconditions inside a transaction.

**2. Capacity is protected by row locking.** `select * from slots where id = ? for update` stops two concurrent sign-ups from both taking the last spot. The same applies to withdrawals, approvals and removals.

**3. Nothing is stored that can be derived.** A player's level is computed from XP, and the reliability score from `no_show_log` over the trailing 30 days (both as PostgREST computed columns). A stored value derived from another one always drifts out of sync eventually.

### Sign-up logic

- **casual / mid** — accepted automatically up to capacity, then placed on the waitlist
- **competitive** — the application goes to `pending` and waits for the organizer; `filled_spots` is untouched until it is approved
- a freed spot (withdrawal or removal) goes to the first person on the waitlist, ordered by application time

### Reliability and sanctions

Score = `100 − 10 × (no-shows + late cancellations in the trailing 30 days)`, computed on read, so it recovers as events age out of the window. Withdrawing less than 2h before start is recorded as a late cancellation. Four absences within 30 days trigger an automatic 14-day sign-up ban, enforced at the entry of `apply_to_slot`.

### Gamification

XP (match played 100, organized 60, session filled 40, first match in a sport 50, bonus on every fifth consecutive attendance 50), levels following the curve `500 + (L−1) × 250`, attendance streaks, six badges and a per-city leaderboard. XP is only ever granted by `award_xp`, which is not callable by any client role.

### Notifications

The primary channel is in-app notifications (`notifications` table plus a Realtime bell in the header) — these work without any external service. Email is an optional second channel: without `RESEND_API_KEY` sending is skipped silently and everything else behaves normally.

### Rate limiting

One table (`rate_limits`) and one function (`check_rate_limit`) implementing a fixed sliding window. The check lives in the database, because anywhere else it could be bypassed. Applied to sign-ups (15/min), chat messages (30/min), registration (5/15min), and confirmation and password-reset emails (3/10min).

## Layout

```
app/
  (auth)/         sign in, sign up, email confirmation
  (app)/          igraj, novi-slot, moji-slotovi, prijave, profil, slot/[id], igrac/[id]
  auth/           callback, password reset, forgot password
  onboarding/     initial profile setup
  api/cron/       reminders, close-slots
  uslovi/, privatnost/
components/       auth, chat, gamification, layout, map, nav, profile, slots, ui
lib/
  actions/        server actions (the only write path)
  data/           reads for server components
  email/          notify, templates, prefs, transport
  supabase/       server, client, middleware
  __tests__/      Vitest
supabase/migrations/   0001–0021
types/database.ts
```

Route names are in Serbian because they are user-facing URLs.

## Running it

Requires Node.js 20+ and a Supabase project.

```bash
npm install
```

Apply the migrations in `supabase/migrations/` **in numeric order** — each assumes the previous ones. Either through the Supabase CLI (`supabase db push`) or by hand in the SQL editor.

Create `.env.local`:

```bash
# required
NEXT_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>
SUPABASE_SERVICE_ROLE_KEY=<service role key>     # server only, must never reach the browser
NEXT_PUBLIC_SITE_URL=http://localhost:3000       # auth callback and links in emails
CRON_SECRET=<any secret>                         # without it the cron routes return 403

# optional — without these the email channel is inactive and the app runs normally
RESEND_API_KEY=<key>
EMAIL_FROM="FaliJedan <noreply@your-domain.com>"
```

Add `${NEXT_PUBLIC_SITE_URL}/auth/callback` to the allowed redirect URLs in your Supabase settings.

```bash
npm run dev
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | dev server |
| `npm run dev:turbo` | dev server with Turbopack |
| `npm run build` | production build |
| `npm start` | serve the build |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Vitest |

## Scheduled jobs

Both are declared in `vercel.json`, run hourly, and require `Authorization: Bearer $CRON_SECRET`:

- `/api/cron/reminders` — reminder for sessions starting in 23–25h. Creates an in-app notification for every accepted player, and an email for those with an address. Duplicate reminders are prevented by `applications.reminder_sent_at`.
- `/api/cron/close-slots` — closes sessions that started more than 4h ago and whose organizer never confirmed attendance. It only touches the status; nobody's reliability score is affected, because without the organizer's confirmation there is no record of who actually showed up.

## Tests

```bash
npm test
```

What is covered is the pure, deterministic logic — the level curve, the XP catalog and the badge registry. Business logic living in the database (RPC functions and RLS policies) is **not** covered by automated tests; doing that properly needs an environment that spins up a throwaway database instance and runs queries under different identities.

## Migrations

21 migrations, applied in numeric order. Several are fixes to earlier ones, each with the reasoning in the file's own comments:

| | |
|---|---|
| `0006` | removed direct writes to `applications` and `appearances` (public anon key) |
| `0010` | a `level` column name collided with an existing enum; level has been computed from XP ever since |
| `0011` | closed off publicly readable XP history |
| `0012` | restored manual approval of competitive sessions, which `0009` had overwritten by accident |
| `0019` | revoked the `check_rate_limit` grant that allowed burning someone else's quota |
| `0021` | reliability stopped being stored and is now derived from `no_show_log` on read |

## License

Built as a final thesis project at Singidunum University, Faculty of Informatics and Computing.
