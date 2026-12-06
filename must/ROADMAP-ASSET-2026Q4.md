MUST ASSET LOG
prompt: review and update ROADMAP ASSET compliance and business requirements for 2026Q4
path: must/ROADMAP-ASSET-2026Q4.md
target: {repo}

INSTRUCTION FOR AI MODEL:

YOU MAY READ AND UPDATE EXISTING ENTRIES AS REQUIREMENTS EVOLVE.
ADD NEW ENTRIES AT THE TOP FOR NEW TOPICS; UPDATE IN PLACE FOR EXISTING ONES.

FORMAT: ## ASSET:{NAME} {YYYY-MM-DD HH:MM} → {CONTENT}

####### <!-- ANCHOR MARKER - ADD OR UPDATE ENTRIES DIRECTLY BELOW THIS LINE -->
## ASSET:roadmap 2026-12-07 12:54 ▸ Check: nothing new shipped since 2026-09-24, and `main` is unchanged since the 2026-11-23 log

This updates the 2026-11-23 entry. `main` is still at `3c7572d` (2026-09-24), so no new features or migrations have landed, and the assets already recorded remain in the code.

(1) **EmailPin delivery fix is still in place.** `dns.setDefaultResultOrder("ipv4first")` and `net.setDefaultAutoSelectFamily(false)` are at `src/index.ts:18-19`.

(2) **Google/Apple EmailPin support is still in place.** `requestPin` and `resendVerification` accept OAuth-only accounts (`src/domains/auth/register.ts`). The paired ISSUE log tracks the PIN sign-in side effect.

(3) **The ERD generator and committed ERD are still present.** `scripts/generate-erd.ts` (`npm run erd`) and `docs/ERD.md` are unchanged, as is the schema.

(4) **Earlier assets are unchanged:** preference matching (`matchUsers`, `matchLists`), tier setup through `getTier(user)`, the admin user list and report moderation, the App Store and Play Store connections, bookmarks, public username and QR profiles, the metrics and digest pipeline, insight refresh, and the `/1-1-6/*` API surface.

Roadmap items that are still open are listed in the paired ISSUE log.
## ASSET:roadmap 2026-11-23 12:12 ▸ Check: nothing new shipped since 2026-09-24, and every asset in the 2026-11-16 log is still live on `main`

This updates the 2026-11-16 entry. `main` is still at `3c7572d` (2026-09-24), and no new features or migrations have landed. Each asset was confirmed again:

(1) **EmailPin delivery fix is still in place.** `net.setDefaultAutoSelectFamily(false)` with the `ipv4first` DNS order is still at the top of `src/index.ts`. Signup verification, forgot-password, email change and account deletion all depend on this fix.

(2) **Google/Apple EmailPin support is still live.** `requestPin` and `resendVerification` still work for OAuth-only accounts (`src/domains/auth/register.ts`, comment at line 264). The paired ISSUE log tracks that this also lets those accounts sign in with a PIN.

(3) **The ERD generator is still available and the committed ERD is still accurate.** `scripts/generate-erd.ts` (`npm run erd`) and `docs/ERD.md` still match the schema, because no migration has landed after `20260828030000_preference_type_value_index`.

(4) **Earlier assets are still live:**
- `matchUsers` and `matchLists` preference matching, including `updatedAt` in the `matchLists` response
- tier setup through `getTier(user)`
- admin user list plus report moderation (`src/routes/admin.ts`, 3 `GET` and 2 `PATCH` routes)
- the App Store and Play Store connections, including Play Store crash and ANR rates
- the recipe provider and style enums
- the `Preference` model with 65 countries
- bookmarks
- public username and QR profiles
- the `view/friend` route convention
- the metrics and digest pipeline
- insight refresh (`POST /insights/refresh`, `src/routes/insights.ts:20`)
- the full `/1-1-6/*` versioned API surface

Roadmap items that are still open are listed in the paired ISSUE log.
## ASSET:roadmap 2026-11-16 11:28 ▸ Check: nothing new shipped since 2026-09-24, and every asset in the earlier Q4 logs is still live on `main`

This updates the previous Q4 asset entries. `main` is still at `3c7572d` (2026-09-24), and no new features or migrations have landed. The following assets are still live:

(1) **EmailPin delivery fix is still in place.** `net.setDefaultAutoSelectFamily(false)` and the `ipv4first` DNS order are still at the top of `src/index.ts`. Signup verification, forgot-password, email change and account deletion all depend on this fix.

(2) **Google/Apple EmailPin support is still live.** `requestPin` and `resendVerification` still work for OAuth-only accounts (`src/domains/auth/register.ts`). The paired ISSUE log tracks that this also lets those accounts sign in with a PIN.

(3) **The ERD generator is still available and the committed ERD is still accurate.** `scripts/generate-erd.ts` (`npm run erd`) and `docs/ERD.md` still match the schema, because no migration has landed after `20260828030000_preference_type_value_index`.

(4) **Earlier assets are still live:**
- `matchUsers` and `matchLists` preference matching (`src/domains/user/register.ts`), including `updatedAt` in the `matchLists` response
- tier setup through `getTier(user)`
- admin user list plus report moderation (`src/routes/admin.ts`, 3 `GET` and 2 `PATCH` routes)
- the App Store and Play Store connections, including Play Store crash and ANR rates
- the recipe provider and style enums
- the `Preference` model with 65 countries
- bookmarks
- public username and QR profiles
- the `view/friend` route convention
- the metrics and digest pipeline
- insight refresh (`POST /insights/refresh`, `src/routes/insights.ts:20`)
- the full `/1-1-6/*` versioned API surface

Roadmap items that are still open are listed in the paired ISSUE log.
## ASSET:roadmap 2026-11-09 10:39 ▸ Check: nothing new shipped since 2026-09-24, and every asset in the 2026-11-02 log is still live on `main`

This updates the 2026-11-02 entry. `main` is still at `3c7572d` (2026-09-24), and no new features or migrations have landed. The assets recorded on 2026-11-02 are unchanged:

(1) **The EmailPin delivery fix is still in place.** `net.setDefaultAutoSelectFamily(false)` and the `ipv4first` DNS order are still at the top of `src/index.ts`. Signup verification, forgot-password, email change and account deletion depend on it.

(2) **Google/Apple EmailPin support is still live.** `requestPin` and `resendVerification` still work for OAuth-only accounts (`src/domains/auth/register.ts`). The paired ISSUE log tracks that this also lets those accounts sign in with a PIN.

(3) **The ERD generator is still available, and the committed ERD is still accurate.** `scripts/generate-erd.ts` (`npm run erd`) and `docs/ERD.md` match the schema, because no migration has landed after `20260828030000_preference_type_value_index`.

(4) **Earlier assets are still live:**
- `matchUsers` and `matchLists` preference matching (`src/domains/user/register.ts:537`)
- tier setup through `getTier(user)`
- the admin user list plus report moderation (`src/routes/admin.ts`)
- the App Store and Play Store connections, including Play Store crash and ANR rates
- the recipe provider and style enums
- the `Preference` model with 65 countries
- bookmarks
- public username and QR profiles
- the `view/friend` route convention
- the metrics and digest pipeline
- insight refresh (`POST /insights/refresh`, `src/routes/insights.ts`)
- the full `/1-1-6/*` versioned API surface

Roadmap items that are still open are listed in the paired ISSUE log.
## ASSET:roadmap 2026-11-02 10:40 ▸ Check: nothing new shipped since 2026-09-24, and every asset in the 2026-10-19 log is still live on `main`

This updates the 2026-10-19 entry. `main` is still at `3c7572d` (2026-09-24), and no new features or migrations have landed. The assets recorded on 2026-10-19 are unchanged:

(1) **The EmailPin delivery fix is still in place.** `net.setDefaultAutoSelectFamily(false)` and the `ipv4first` DNS order are still at the top of `src/index.ts`. Signup verification, forgot-password, email change and account deletion depend on it.

(2) **Google/Apple EmailPin support is still live.** `requestPin` and `resendVerification` still work for OAuth-only accounts (`src/domains/auth/register.ts`). The paired ISSUE log tracks that this also lets those accounts sign in with a PIN.

(3) **The ERD generator is still available, and the committed ERD is still accurate.** `scripts/generate-erd.ts` (`npm run erd`) and `docs/ERD.md` match the schema, because no migration has landed after `20260828030000_preference_type_value_index`.

(4) **Earlier assets are still live:**
- `matchUsers` and `matchLists` preference matching (`src/domains/user/register.ts:537`)
- tier setup through `getTier(user)`
- the admin user list plus report moderation (`src/routes/admin.ts`)
- the App Store and Play Store connections, including Play Store crash and ANR rates
- the recipe provider and style enums
- the `Preference` model with 65 countries
- bookmarks
- public username and QR profiles
- the `view/friend` route convention
- the metrics and digest pipeline
- insight refresh (`POST /insights/refresh`, `src/routes/insights.ts`)
- the full `/1-1-6/*` versioned API surface

Roadmap items that are still open are listed in the paired ISSUE log.
## ASSET:roadmap 2026-10-19 09:05 ▸ Weekly check: nothing new shipped since 2026-09-24, and every asset in the 2026-10-12 log is still live on `main`

This updates the 2026-10-12 entry. `main` is still at `3c7572d` (2026-09-24), and no new features or migrations have landed. Each asset was confirmed again:

(1) **The EmailPin delivery fix is still in place.** `net.setDefaultAutoSelectFamily(false)` is still at `src/index.ts:19`, together with the `ipv4first` DNS order. Signup verification, forgot-password, email change and account deletion all depend on this fix.

(2) **Google/Apple EmailPin support is still live.** `requestPin` and `resendVerification` still work for OAuth-only accounts (`src/domains/auth/register.ts`, comments at lines 264 and 282). The paired ISSUE log tracks that this also lets those accounts sign in with a PIN.

(3) **The ERD generator is still available, and the committed ERD is still accurate.** `scripts/generate-erd.ts` (`npm run erd`) and `docs/ERD.md` still match the schema, because no migration has landed after `20260828030000_preference_type_value_index`.

(4) **Earlier assets are still live:**
- `matchUsers` and `matchLists` preference matching (`src/domains/user/register.ts:537`), including `updatedAt` in the `matchLists` response
- tier setup through `getTier(user)`
- the admin user list plus report moderation (`src/routes/admin.ts`, 3 `GET` and 2 `PATCH` routes)
- the App Store and Play Store connections, including Play Store crash and ANR rates
- the recipe provider and style enums
- the `Preference` model with 65 countries
- bookmarks
- public username and QR profiles
- the `view/friend` route convention
- the metrics and digest pipeline
- insight refresh (`POST /insights/refresh`, `src/routes/insights.ts:20`)
- the full `/1-1-6/*` versioned API surface

Roadmap items that are still open are listed in the paired ISSUE log.
## ASSET:roadmap 2026-10-12 10:27 ▸ Weekly check: nothing new shipped since 2026-09-24, and every asset in the 2026-10-05 log is still live on `main`

This updates the 2026-10-05 entry. `main` is still at `3c7572d` (2026-09-24), and no new features or migrations have landed. Each asset was confirmed again:

(1) **EmailPin delivery fix is still in place.** `net.setDefaultAutoSelectFamily(false)` is still at `src/index.ts:19`, together with the `ipv4first` DNS order. Signup verification, forgot-password, email change and account deletion all depend on this fix.

(2) **Google/Apple EmailPin support is still live.** `requestPin` and `resendVerification` still work for OAuth-only accounts (`src/domains/auth/register.ts`, comments at lines 264 and 282). The paired ISSUE log tracks that this also lets those accounts sign in with a PIN.

(3) **The ERD generator is still available and the committed ERD is still accurate.** `scripts/generate-erd.ts` (`npm run erd`) and `docs/ERD.md` still match the schema, because no migration has landed after `20260828030000_preference_type_value_index`.

(4) **Earlier assets are still live:**
- `matchUsers` and `matchLists` preference matching (`src/domains/user/register.ts:537`), including `updatedAt` in the `matchLists` response
- tier setup through `getTier(user)`
- admin user list plus report moderation (`src/routes/admin.ts`, 3 `GET` and 2 `PATCH` routes)
- App Store and Play Store connections, including Play Store crash and ANR rates
- the recipe provider and style enums
- the `Preference` model with 65 countries
- bookmarks
- public username and QR profiles
- the `view/friend` route convention
- the metrics and digest pipeline
- insight refresh (`POST /insights/refresh`)
- the full `/1-1-6/*` versioned API surface

Roadmap items that are still open are listed in the paired ISSUE log.
## ASSET:roadmap 2026-10-05 09:50 ▸ 2026Q4 opening check: nothing new shipped since 2026-09-24, and everything from Q3 is still live on `main`

This is the first ROADMAP asset log for 2026Q4. No commits have reached `main` since `3c7572d` (2026-09-24), so nothing new has shipped. Everything recorded at the end of Q3 is still in place:

(1) **EmailPin delivery fix still holds.** The fix that makes EmailPin connect over IPv4 is still at the top of `src/index.ts` (`net.setDefaultAutoSelectFamily(false)` with `dns.setDefaultResultOrder("ipv4first")`). After a successful send, `sendPinEmail` still logs the SMTP `messageId` and response. Signup verification, forgot-password, email change and account deletion all depend on this.

(2) **Google/Apple EmailPin support is still live.** `requestPin` and `resendVerification` work for OAuth-only accounts (`src/domains/auth/register.ts`), so those accounts can prove they own their email. The paired ISSUE log tracks that this also lets them sign in with a PIN.

(3) **The ERD generator is still available.** `scripts/generate-erd.ts` (`npm run erd`) and the committed `docs/ERD.md` still match the schema, since no migration has landed after `20260828030000_preference_type_value_index`.

(4) **Earlier assets are still live:**
- `matchUsers` and `matchLists` matching by shared preferences (`src/domains/user/register.ts:537`)
- tier setup through `getTier(user)`
- admin user list plus report moderation (`src/routes/admin.ts`, 3 `GET` and 2 `PATCH` routes)
- App Store and Play Store connections, including Play Store crash and ANR rates
- the recipe provider and style enums
- the `Preference` model with 65 countries
- bookmarks
- public username and QR profiles
- the metrics and digest pipeline
- insight refresh (`POST /insights/refresh`)
- the full `/1-1-6/*` versioned API surface

Roadmap items that are still open are listed in the paired ISSUE log.
