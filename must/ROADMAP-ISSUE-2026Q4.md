MUST ISSUE LOG
prompt: review and update ROADMAP ISSUE compliance and business requirements for 2026Q4
path: must/ROADMAP-ISSUE-2026Q4.md
target: {repo}

INSTRUCTION FOR AI MODEL:

YOU MAY READ AND UPDATE EXISTING ENTRIES AS REQUIREMENTS EVOLVE.
ADD NEW ENTRIES AT THE TOP FOR NEW TOPICS; UPDATE IN PLACE FOR EXISTING ONES.

FORMAT: ## ISSUE:{NAME} {YYYY-MM-DD HH:MM} → {CONTENT}

####### <!-- ANCHOR MARKER - ADD OR UPDATE ENTRIES DIRECTLY BELOW THIS LINE -->
## ISSUE:roadmap 2026-12-07 12:54 ▸ Check: no commits on `main` since 2026-09-24 (10+ weeks), and all 8 ROADMAP gaps from 2026-11-23 are still open

This updates the 2026-11-23 entry. The newest commit on `main` is still `3c7572d` (2026-09-24), and there are no open pull requests. Each item below was checked again against the current `main`. There is no 2026-11-30 entry in this log.

(1) **Still open: an emailed PIN works as a sign-in for OAuth-only accounts.** In `src/domains/auth/register.ts`, `requestPin` and `resendVerification` are still not gated on `passwordHash` (comments at lines 264 and 282). `verifyPin` still issues a session through `signToken(user.id)` (line 252) and records `metric: { event: "login", method: "pin" }` (line 256).

(2) **Still open: nothing keeps the ERD up to date.** The repo still has no `.github/` directory, so no workflow runs `npm run erd` (`scripts/generate-erd.ts`).

(3) **Still open: there is no way to grant a paid tier.** `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency. The two `PATCH` routes in `src/routes/admin.ts` (lines 54 and 76) moderate reports, and `premiumSince` and `premiumUntil` are only read.

(4) **Still open: matching depends on (3).** `matchUsers` still only joins candidates with `u2.role IN ('super_pro', 'admin')` (`src/domains/user/register.ts:552`). With no in-app way to reach those roles, only users promoted by hand can appear as matches.

(5) **Still open: users can't mute or block.** `Follow.mutedAt` is never referenced in `src/domains/follow/register.ts`, and `blockedAt` is only read (lines 96, 290, 313, 368).

(6) **Still open: two Play Store metrics are always `null`.** `src/modules/playstore/register.ts:54-55` still hardcodes `installs30d` and `activeDevices30d`.

(7) **Still open: the route version doesn't match `minVersion`.** Routes are still mounted under `/1-1-6/*` (starting at `src/index.ts:78`), while the `/app-config` fallback is `"1.1.9"` (`src/index.ts:153`).

(8) **Still open: suggestions can't be accepted or dismissed one at a time.** `src/routes/insights.ts` still has only `GET /`, `GET /view/system` and `POST /refresh`.

(1) and (3) are still the most important: (1) is a live authentication path, and (3) blocks both revenue and matching (4).
## ISSUE:roadmap 2026-11-23 12:12 ▸ Check: still no commits on `main` since 2026-09-24 (8+ weeks), and all 8 ROADMAP gaps from 2026-11-16 are still open

This updates the 2026-11-16 entry. The newest commit on `main` is still `3c7572d` (2026-09-24). No migration has landed since `20260828030000_preference_type_value_index`. Each item below was checked again against the current `main`, and the line numbers are confirmed.

(1) **Still open: an emailed PIN works as a sign-in for OAuth-only accounts.** In `src/domains/auth/register.ts`, `requestPin` and `resendVerification` are still "no longer gated on passwordHash" (comment at line 264). `verifyPin` still issues a session through `signToken(user.id)` (line 252) and records `metric: { event: "login", method: "pin" }` (line 256). There is still no authenticated "verify my email" endpoint.

(2) **Still open: nothing keeps the ERD up to date.** The repo still has no `.github/` directory, and no migration hook runs `npm run erd` (`scripts/generate-erd.ts`).

(3) **Still open: there is no way to grant a paid tier.** `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency, and there is no billing or webhook route. `src/routes/admin.ts` still has 3 `GET` routes (lines 10, 43, 65) and 2 `PATCH` routes (lines 54, 76), and both `PATCH` routes moderate reports. `premiumSince` and `premiumUntil` are only selected (line 19) and never written.

(4) **Still open: matching returns nobody, because of (3).** `matchUsers` (`src/domains/user/register.ts`) still only joins candidates with `u2.role IN ('super_pro', 'admin')` (line 552).

(5) **Still open: users can't mute or block.** `Follow.mutedAt` is never referenced in `src/domains/follow/register.ts`. `blockedAt` is still only read (lines 96, 290, 313, 368) and never written.

(6) **Still open: two Play Store metrics are always `null`.** `src/modules/playstore/register.ts:54-55` still hardcodes `installs30d` and `activeDevices30d` to `null`.

(7) **Still open: the route version doesn't match `minVersion`.** Routes are still mounted under `/1-1-6/*` (starting at `src/index.ts:77`), while the `/app-config` `minVersion` fallback is `"1.1.9"` (`src/index.ts:153`).

(8) **Still open: suggestions can't be accepted or dismissed one at a time.** `src/routes/insights.ts` still has only `GET /` (line 8), `GET /view/system` (line 14) and `POST /refresh` (line 20).

Nothing has changed for 8+ weeks. (1) and (3) are still the most important: (1) is a live authentication path, and (3) blocks both revenue and matching (4).
## ISSUE:roadmap 2026-11-16 11:28 ▸ Check: still no commits on `main` since 2026-09-24 (7+ weeks), and all 8 ROADMAP gaps from 2026-11-09 are still open

This updates the 2026-11-09 entry. The newest commit on `main` is still `3c7572d` (2026-09-24, the Happy Eyeballs / EmailPin IPv4 fix). Each item below was checked again against the current `main`.

(1) **Still open: an emailed PIN works as a sign-in for OAuth-only accounts.** In `src/domains/auth/register.ts`, `verifyPin` still issues a session through `signToken(user.id)` (line 252) and records `metric: { event: "login", method: "pin" }` (line 256). `requestPin` and `resendVerification` are still not gated on `passwordHash`. There is still no authenticated "verify my email" endpoint.

(2) **Still open: nothing keeps the ERD up to date.** The repo still has no `.github/` directory (the contents API returns 404), and no migration hook runs `npm run erd` (`scripts/generate-erd.ts`).

(3) **Still open: there is no way to grant a paid tier.** `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency, and there is no billing or webhook route. `src/routes/admin.ts` still has 3 `GET` routes (lines 10, 43, 65) and 2 `PATCH` routes (lines 54, 76), and both `PATCH` routes moderate reports. `role`, `premiumSince` and `premiumUntil` are still never written.

(4) **Still open: matching returns nobody, because of (3).** `matchUsers` (`src/domains/user/register.ts`) still restricts candidates to `u2.role IN ('super_pro', 'admin')` (line 552).

(5) **Still open: users can't mute or block.** `Follow.mutedAt` is never referenced in `src/domains/follow/register.ts`. `blockedAt` is still only read (lines 96, 290, 313, 368) and never written.

(6) **Still open: two Play Store metrics are always `null`.** `src/modules/playstore/register.ts` still hardcodes `installs30d` and `activeDevices30d` to `null`, because the data needs a Play Console BigQuery export.

(7) **Still open: the route version doesn't match `minVersion`.** Routes are still mounted under `/1-1-6/*` (starting at `src/index.ts:77`), while the `/app-config` `minVersion` fallback is `"1.1.9"`.

(8) **Still open: suggestions can't be accepted or dismissed one at a time.** `src/routes/insights.ts` still has only `GET /` (line 8), `GET /view/system` (line 14) and `POST /refresh` (line 20).

Nothing has changed for more than 7 weeks. (1) and (3) are still the most important: (1) is a live authentication path, and (3) blocks both revenue and matching (4).
## ISSUE:roadmap 2026-11-09 10:39 ▸ Check: still no commits on `main` since 2026-09-24 (6+ weeks), and all 8 ROADMAP gaps from 2026-11-02 are still open

This updates the 2026-11-02 entry. The newest commit on `main` is still `3c7572d` (2026-09-24, "disable Happy Eyeballs so EmailPin's ipv4first DNS fix actually holds"). The newest migration is still `20260828030000_preference_type_value_index`. `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency, and the repo still has no `.github/` directory (only `docs/ERD.md` exists under the docs and workflow paths). Because the code is unchanged, the file and line references from 2026-11-02 still apply.

(1) **Still open: an emailed PIN works as a sign-in for OAuth-only accounts.** `requestPin` and `resendVerification` in `src/domains/auth/register.ts` are still not gated on `passwordHash`, and `verifyPin` still issues a session through `signToken(user.id)` with `metric: { event: "login", method: "pin" }`. There is still no authenticated "verify my email" endpoint.

(2) **Still open: nothing keeps the ERD up to date.** No workflow or migration hook runs `npm run erd` (`scripts/generate-erd.ts`). `docs/ERD.md` is accurate today only because no migration has landed.

(3) **Still open: there is no way to grant a paid tier.** There is no billing or webhook route. The `PATCH` routes in `src/routes/admin.ts` only moderate reports, and `role`, `premiumSince` and `premiumUntil` are never written.

(4) **Still open: matching returns nobody, because of (3).** `matchUsers` (`src/domains/user/register.ts:537`) only returns candidates with `u2.role IN ('super_pro', 'admin')`.

(5) **Still open: users can't mute or block.** `Follow.mutedAt` is never referenced in `src/domains/follow/register.ts`, and `blockedAt` is only read, never written.

(6) **Still open: two Play Store metrics are always `null`.** `src/modules/playstore/register.ts:54-55` hardcodes `installs30d` and `activeDevices30d` to `null`.

(7) **Still open: the route version doesn't match `minVersion`.** Routes are mounted under `/1-1-6/*` while the `/app-config` `minVersion` fallback is `"1.1.9"` (`src/index.ts`).

(8) **Still open: suggestions can't be accepted or dismissed one at a time.** `src/routes/insights.ts` still has only `GET /`, `GET /view/system` and `POST /refresh`.

Nothing has changed for more than 6 weeks, so this is the sixth check in a row with no movement. (1) and (3) are still the most important: (1) is a live authentication path, and (3) blocks both revenue and matching (4).
## ISSUE:roadmap 2026-11-02 10:40 ▸ Check: still no commits on `main` since 2026-09-24 (5+ weeks), and all 8 ROADMAP gaps from 2026-10-19 are still open

This updates the 2026-10-19 entry. The newest commit on `main` is still `3c7572d` (2026-09-24, "disable Happy Eyeballs so EmailPin's ipv4first DNS fix actually holds"). No migration has landed since `20260828030000_preference_type_value_index`. `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency. Because the code is unchanged, the file and line references from 2026-10-19 still apply.

(1) **Still open: an emailed PIN works as a sign-in for OAuth-only accounts.** `requestPin` and `resendVerification` in `src/domains/auth/register.ts` are still not gated on `passwordHash`. `verifyPin` still issues a session through `signToken(user.id)` and records `metric: { event: "login", method: "pin" }`. There is still no authenticated "verify my email" endpoint.

(2) **Still open: nothing keeps the ERD up to date.** The repo has no `.github/` workflow and no migration hook runs `npm run erd` (`scripts/generate-erd.ts`).

(3) **Still open: there is no way to grant a paid tier.** There is no billing or webhook route. The `PATCH` routes in `src/routes/admin.ts` only moderate reports, and `role`, `premiumSince` and `premiumUntil` are never written.

(4) **Still open: matching returns nobody, because of (3).** `matchUsers` (`src/domains/user/register.ts:537`) only returns candidates with `u2.role IN ('super_pro', 'admin')`.

(5) **Still open: users can't mute or block.** `Follow.mutedAt` is never referenced in `src/domains/follow/register.ts`, and `blockedAt` is only read, never written.

(6) **Still open: two Play Store metrics are always `null`.** `src/modules/playstore/register.ts:54-55` hardcodes `installs30d` and `activeDevices30d` to `null`.

(7) **Still open: the route version doesn't match `minVersion`.** Routes are mounted under `/1-1-6/*` while the `/app-config` `minVersion` fallback is `"1.1.9"` (`src/index.ts`).

(8) **Still open: suggestions can't be accepted or dismissed one at a time.** `src/routes/insights.ts` still has only `GET /`, `GET /view/system` and `POST /refresh`.

Nothing has changed for more than 5 weeks, so this is the fifth check in a row with no movement. (1) and (3) are still the most important: (1) is a live authentication path, and (3) blocks both revenue and matching (4). The 2026-10-26 weekly check was not logged.
## ISSUE:roadmap 2026-10-19 09:05 ▸ Weekly check: still no commits on `main` since 2026-09-24, and all 8 ROADMAP gaps from 2026-10-12 are still open

This updates the 2026-10-12 entry. The newest commit on `main` is still `3c7572d` (2026-09-24, "disable Happy Eyeballs so EmailPin's ipv4first DNS fix actually holds"). The newest migration is still `20260828030000_preference_type_value_index`. Each item below was checked again against the current `main`, and every cited line number still matches.

(1) **Still open: an emailed PIN works as a sign-in for OAuth-only accounts.** In `src/domains/auth/register.ts`, `requestPin` and `resendVerification` are still "no longer gated on passwordHash" (comments at lines 264 and 282). `verifyPin` still issues a session through `signToken(user.id)` (line 252) and records `metric: { event: "login", method: "pin" }` (line 256). There is still no authenticated "verify my email" endpoint.

(2) **Still open: nothing keeps the ERD up to date.** The repo still has no `.github/` directory (the contents API returns 404), and no migration hook runs `npm run erd` (`scripts/generate-erd.ts`).

(3) **Still open: there is no way to grant a paid tier.** `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency, and there is no billing or webhook route. `src/routes/admin.ts` still has 3 `GET` routes (lines 10, 43, 65) and 2 `PATCH` routes (lines 54, 76), and both `PATCH` routes moderate reports. `role`, `premiumSince` and `premiumUntil` are still never written.

(4) **Still open: matching returns nobody, because of (3).** `matchUsers` (`src/domains/user/register.ts:537`) still only returns candidates with `u2.role IN ('super_pro', 'admin')` (line 552).

(5) **Still open: users can't mute or block.** `Follow.mutedAt` is never referenced in `src/domains/follow/register.ts`. `blockedAt` is still only read (lines 96, 290, 313, 368) and never written.

(6) **Still open: two Play Store metrics are always `null`.** `src/modules/playstore/register.ts:54-55` still hardcodes `installs30d` and `activeDevices30d` to `null`.

(7) **Still open: the route version doesn't match `minVersion`.** Routes are still mounted under `/1-1-6/*` (starting at `src/index.ts:77`), while the `/app-config` `minVersion` fallback is `"1.1.9"` (`src/index.ts:153`).

(8) **Still open: suggestions can't be accepted or dismissed one at a time.** `src/routes/insights.ts` still has only `GET /` (line 8), `GET /view/system` (line 14) and `POST /refresh` (line 20).

Nothing has changed for 3.5 weeks, which makes this the third weekly check in a row with no change. (1) and (3) are still the most important: (1) is a live authentication path, and (3) blocks both revenue and matching (4).
## ISSUE:roadmap 2026-10-12 10:27 ▸ Weekly check: still no commits on `main` since 2026-09-24, and all 8 ROADMAP gaps from 2026-10-05 are still open

This updates the 2026-10-05 entry. The newest commit on `main` is still `3c7572d` (2026-09-24, the Happy Eyeballs / EmailPin IPv4 fix), and no migration has landed since `20260828030000_preference_type_value_index`. Each item below was checked again against the current `main`, and the line numbers are confirmed.

(1) **Still open: an emailed PIN works as a sign-in for OAuth-only accounts.** `src/domains/auth/register.ts` still says `requestPin`/`resendVerification` are "no longer gated on passwordHash" (comments at lines 264 and 282). `verifyPin` still issues a session through `signToken(user.id)` (line 252) and records `metric: { event: "login", method: "pin" }` (line 256). Google-only and Apple-only accounts can still be signed into with only an email address and an emailed 6-digit code. There is still no authenticated "verify my email" endpoint that would remove the need for an unauthenticated PIN login.

(2) **Still open: nothing keeps the ERD up to date.** The repo still has no `.github/` directory (contents API returns 404), and no migration hook runs `npm run erd` (`scripts/generate-erd.ts`). `docs/ERD.md` is accurate today only because no migration has landed.

(3) **Still open: there is no way to grant a paid tier.** `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency, and there is no billing or webhook route. The two `PATCH` routes in `src/routes/admin.ts` (lines 54 and 76) both moderate reports. `role`, `premiumSince` and `premiumUntil` are only selected (lines 18-19) and never written.

(4) **Still open: matching returns nobody, because of (3).** `matchUsers` (`src/domains/user/register.ts:537`) still only returns candidates with `u2.role IN ('super_pro', 'admin')` (line 552). Since no real user can reach those roles, `GET /users/view/self/matches` returns an empty list.

(5) **Still open: users can't mute or block.** `Follow.mutedAt` is never referenced in `src/domains/follow/register.ts`. `blockedAt` is only read, as a filter or field (lines 96, 290, 313, 368), and never written.

(6) **Still open: two Play Store metrics are always `null`.** `src/modules/playstore/register.ts:54-55` still hardcodes `installs30d` and `activeDevices30d` to `null`, because the data needs a Play Console BigQuery export.

(7) **Still open: the route version doesn't match `minVersion`.** Routes are still mounted under `/1-1-6/*` (`src/index.ts:77-98`), while the `/app-config` `minVersion` fallback is `"1.1.9"` (`src/index.ts:153`).

(8) **Still open: suggestions can't be accepted or dismissed one at a time.** `src/routes/insights.ts` still has only `GET /` (line 8), `GET /view/system` (line 14) and `POST /refresh` (line 20).

There has been no change for 2.5 weeks. (1) and (3) are still the most important. (1) is a live authentication path. (3) blocks both revenue and matching (4).
## ISSUE:roadmap 2026-10-05 09:50 ▸ 2026Q4 opening check: no commits on `main` since 2026-09-24, and all 8 ROADMAP gaps from the 2026-09-28 log are still open

This is the first ROADMAP log for 2026Q4. The newest commit on `main` is still `3c7572d` (2026-09-24), which the 2026-09-28 log already covered. No migration has landed since `20260828030000_preference_type_value_index`. Every open item was checked again against the current `main`.

(1) **Carried, still open: an emailed PIN works as a sign-in for OAuth-only accounts.** `requestPin` and `resendVerification` (`src/domains/auth/register.ts`) still don't check `passwordHash`. `verifyPin` still calls `signToken(user.id)` and records `metric: { event: "login", method: "pin" }`. That gives any Google-only or Apple-only account a third sign-in method, an emailed 6-digit code, which anyone can start from an unauthenticated endpoint with only the email address. There is still no authenticated "verify my email" endpoint, and no test covers what `verify-pin` returns for an OAuth account.

(2) **Carried, still open: the ERD will fall out of date.** `docs/ERD.md` is committed, but nothing regenerates it automatically. The repo has no `.github/` workflows, and no migration hook runs `npm run erd` (`scripts/generate-erd.ts`).

(3) **Carried, still open: there is still no way to grant a paid tier.** `package.json` still has no Stripe, RevenueCat, IAP or receipt-verification dependency, and there is no billing or webhook route. `src/routes/admin.ts` has two `PATCH` routes (lines 54 and 76), and both moderate reports. `role`, `premiumSince` and `premiumUntil` are only selected (lines 18-19) and never written, so a user's tier can only be changed by editing the database directly.

(4) **Carried, still open.** `matchUsers` (`src/domains/user/register.ts:537`) still only returns candidates whose role is `super_pro` or `admin` (line 552). Because of (3), no real user can reach those roles, so `GET /users/view/self/matches` returns nothing unless someone is promoted by hand.

(5) **Carried, still open.** `Follow.mutedAt` and `Follow.blockedAt` exist only in the schema. `src/domains/follow/register.ts` only reads `blockedAt` (lines 96, 290, 313, 368). Nothing ever writes either field, so users still can't mute or block anyone.

(6) **Carried, still open.** `src/modules/playstore/register.ts:54-55` still hardcodes `installs30d` and `activeDevices30d` to `null`.

(7) **Carried, still open: the route version doesn't match `minVersion`.** Routes are still mounted under `/1-1-6/*` (`src/index.ts:77-98`), while the `/app-config` `minVersion` fallback is `"1.1.9"` (`src/index.ts:153`).

(8) **Carried, still open.** `src/routes/insights.ts` still has only `GET /`, `GET /view/system` and `POST /refresh`. There is still no way to accept or dismiss a single suggestion.

Nothing has moved since the end of Q3. Items (1) and (3) are the most important at the start of the quarter: (1) is an authentication path that has already shipped, and (3) blocks both monetization and the matching feature.
