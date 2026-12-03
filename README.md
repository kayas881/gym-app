# Gymnos

[![CI](https://github.com/kayas881/gym-app/actions/workflows/ci.yml/badge.svg)](https://github.com/kayas881/gym-app/actions/workflows/ci.yml)

**Site:** [gymnos.tech](https://gymnos.tech)  
**Demo:** [YouTube short](https://www.youtube.com/shorts/v1MzwtwfV60)

Gymnos is a gym-ops app for a small Indian gym that was running memberships off handwritten receipts. The owner needed to know who was a member, when they expired, and who still owed fees. Members needed a place to check their status and payment history, request a renewal, get announcements, and raise complaints. The gym records cash and UPI payments made directly to it.

Android builds go out as an APK from the site / GitHub Releases.

![gymnos.tech — product page and APK download](docs/screenshots/landing.png)

## Gym operations on main, workouts on the hackathon branch

The default branch contains the gym-management app. The workout copilot is on [`hackathon/gymnos-in-session-copilot`](https://github.com/kayas881/gym-app/tree/hackathon/gymnos-in-session-copilot), built during the Meta Global AI Developer Hackathon (26 October–4 November 2026). [Compare the branches](https://github.com/kayas881/gym-app/compare/main...hackathon/gymnos-in-session-copilot) or start with the [feature commit](https://github.com/kayas881/gym-app/commit/b5488e2). The source branch of the APK currently linked from the site has not been verified here.

### How a set is logged

Tap the mic, say “bench press, eighty kilos, eight reps, two RIR,” then tap again. The [recording hook](https://github.com/kayas881/gym-app/blob/hackathon/gymnos-in-session-copilot/hooks/usePushToTalkWorkout.ts) builds a WAV and sends it to the transcription Edge Function, which calls Meta Muse Voice Transcribe. For a workout set, a second Edge Function passes the transcript to Muse Spark to fill an editable draft. The member can correct or discard it before anything is written. Spoken rest commands use the same transcription service. The phone handles the resulting timer command locally and skips set extraction.

[The save path](https://github.com/kayas881/gym-app/blob/hackathon/gymnos-in-session-copilot/lib/workout-session.ts) gives a confirmed set a client ID. The [database migration](https://github.com/kayas881/gym-app/blob/hackathon/gymnos-in-session-copilot/supabase/migrations/039_workout_sessions.sql) enforces uniqueness so retrying the same set does not add it again. Pending sets stay in memory during the app run and can be lost if the process closes before sync. Rest timers, personal records and next-session suggestions use saved data and rules. Live WebSocket audio is outside the current implementation.

![How a set is logged — tap, transcribe, confirm, save once](docs/screenshots/how-a-set-is-logged.png)

*Hackathon poster. For the exact rest-command and pending-save behavior, use the source description above.*

## Who uses it

| Role | What they do |
| --- | --- |
| Owner | Members, plans, dues, QR desk, announcements, receipts |
| Staff | Display the check-in QR, invite members, post announcements, and use staff chat |
| Member | View membership and payments, scan the QR, see attendance, and submit complaints |

Owner-created members can exist before they install the app. [Claim codes](supabase/migrations/038_member_claim_codes.sql) attach a later login to the existing record. [Installment payments](supabase/migrations/036_partial_payments_and_balance_due.sql) are ledger entries against the plan price captured at sale, so a later price edit does not recalculate an old balance.

## What’s in the product

- Memberships, plans, part-payments, outstanding dues
- Cash / UPI payment log and printable receipts
- QR check-in and a live front-desk attendance count
- Announcements aimed at morning or evening batches (so a night blast doesn’t wake the 6am crowd)
- Complaints, staff chat, push notifications
- IST dates end-to-end (`utils/date.ts`)

<p>
  <img src="docs/screenshots/members.png" alt="Member roster" width="49%" />
  <img src="docs/screenshots/payments.png" alt="Payments and receipts" width="49%" />
</p>
<p>
  <img src="docs/screenshots/attendance.png" alt="QR check-in" width="49%" />
  <img src="docs/screenshots/announcements.png" alt="Time-slot announcements" width="49%" />
</p>

## Stack

Expo SDK 57 · React Native · Expo Router · TypeScript  
Clerk for identity (third-party into Supabase)  
Supabase (Postgres, RLS, Storage, Edge Functions)  
EAS + GitHub Releases for the APK

Landing site is a separate repo: [kayas881/Gymnos-Landing-page](https://github.com/kayas881/Gymnos-Landing-page).

## Repo layout

```
app/(owner)    owner screens
app/(staff)    staff screens
app/(member)   member screens
app/(auth)     sign-in / gym setup
components/
hooks/
lib/           Clerk + Supabase clients
supabase/      migrations and Edge Functions
```

## Run locally

Use [Expo SDK 57](https://docs.expo.dev/versions/v57.0.0/), Node 22.13 or newer on a supported line, and a matching Android development build. `npm ci` uses the committed dependency lockfile.

```bash
npm ci
cp .env.example .env
npx expo start --dev-client
```

In PowerShell, run `Copy-Item .env.example .env` in place of `cp`. Set the Clerk publishable key, Supabase URL and Supabase anon key from [the template](.env.example). Use a separate development project with Clerk configured as a Supabase third-party auth provider. Use public client keys in the app. The [migration directory](supabase/migrations) records schema changes on the existing installation. A clean-room bootstrap from that directory has not been verified.

Install and open a compatible development client before starting Metro. The EAS [development profile](eas.json) enables the development client. A preview APK contains its own JS bundle and does not read the Metro bundle. Changing native dependencies requires a new development build.

For the workout code, check out the hackathon branch and install its lockfile separately. Its [branch README](https://github.com/kayas881/gym-app/tree/hackathon/gymnos-in-session-copilot#tests) lists the deterministic TypeScript tests and Edge Function configuration. Use the development client with that branch’s native dependencies and an isolated backend with the workout schema. Meta credentials belong in Edge Function secrets.

`npx tsc --noEmit` runs the same static check as [main’s CI job](.github/workflows/ci.yml). Running it does not exercise a device, the hosted database, or Meta APIs.

## License

See [LICENSE](LICENSE).
