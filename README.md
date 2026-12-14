# MatchFrame

**Find out which of your photos to lead with on a dating profile.** Upload 2–10 photos, pay once, and a panel of 100 AI personas with different ages, tastes and dating goals votes on them. You get a ranked report with the best first photo, the recommended order and practical tips, in your dashboard and by email.

**Live demo:** [project-8cqkg.vercel.app](https://project-8cqkg.vercel.app) · [Sample report](https://project-8cqkg.vercel.app/report/sample)

![MatchFrame landing page](docs/screenshots/landing.jpg)

## How it works

1. **Upload** 2–10 photos and choose the age range of the audience.
2. **Pay** through Stripe Checkout.
3. **Analyse.** When Stripe confirms the payment, the order is queued and the AI pipeline runs in the background:
   - a vision model scores each photo on quality, face clarity, lighting, first impression, trust, naturalness and warmth;
   - 100 personas vote for their favourite photo, in 5 batches of 20 to keep token use down, each with a short reason;
   - the votes are aggregated into a ranking with badges, and a final call writes the report text and next steps.
4. **Read the report** in the dashboard. A "report ready" email is sent through Resend.

The prompts only judge the photo itself, such as lighting, framing and expression. They never comment on race, ethnicity, religion, body shape or other sensitive traits.

![Sample report](docs/screenshots/sample-report.jpg)

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 14 (App Router), React, TypeScript, Tailwind CSS, dark mode |
| Auth, database, storage | Supabase: email and Google sign-in, Postgres with row-level security, a private photo bucket served through signed URLs |
| Payments | Stripe Checkout and signature-verified webhooks |
| AI | OpenAI vision model (`gpt-4o` by default), JSON-only structured responses |
| Email | Resend |
| Hosting | Vercel |

## Architecture

```text
upload ──► /api/photo-tests ──► Supabase (photo_tests, photos, private bucket)
                │
pay ────► /api/checkout ──► Stripe Checkout
                                  │
                   checkout.session.completed
                                  ▼
               /api/stripe/webhook  (verifies signature, marks the test "queued")
                                  │  waitUntil(...)
                                  ▼
                 lib/process-test.ts
                   analysePhotos → runVotingRounds → aggregateRanking → generateReportText
                                  │
                   saves reports, marks "completed", emails the user
```

- Processing runs after the webhook has already answered Stripe, using Vercel's `waitUntil`, with up to 5 minutes per run.
- `/api/cron/process` runs the same pipeline on demand. It needs `CRON_SECRET` and is useful for retrying a test that got stuck in `queued`.
- If any step fails, the test is marked `failed` instead of being left in `processing`.
- Row-level security means users only ever see their own tests and photos. The webhook and the pipeline use the service-role client.

## Running locally

Requirements: Node 20+, and accounts for Supabase, Stripe, OpenAI and Resend.

```bash
npm install
cp .env.example .env.local   # fill in the keys
npm run dev                  # http://localhost:3000
```

Apply the SQL in `supabase/migrations/` to your Supabase project. To receive Stripe webhooks locally, run:

```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

[RUN_AND_DEPLOY.md](RUN_AND_DEPLOY.md) has the full guide: every environment variable, Supabase auth and storage setup, Stripe products and webhooks, Vercel deployment and troubleshooting.

## Project layout

```text
app/                 pages (landing, upload, payment, dashboard, report, account) and API routes
components/          shared UI: upload flow, report view, photo frame, theme toggle
lib/ai-analysis.ts   the AI pipeline: analyse → vote → rank → write
lib/voter-personas.ts  the 100 voter personas
lib/process-test.ts  runs the pipeline for one paid test and stores the results
lib/supabase/        browser, server and admin Supabase clients
supabase/migrations/ database schema, row-level security and storage policies
docs/                product brief, technical notes and UI guide
```
