SHOULD ASSET LOG
prompt: review and update ARCHITECTURE ASSET decisions for 2026Q4
path: should/ARCHITECTURE-ASSET-2026Q4.md
target: {repo}

INSTRUCTION FOR AI MODEL:

YOU MAY READ AND UPDATE EXISTING ENTRIES AS THE SYSTEM EVOLVES.
ADD NEW ENTRIES AT THE TOP FOR NEW TOPICS; UPDATE IN PLACE FOR EXISTING ONES.

FORMAT: ## ASSET:{NAME} {YYYY-MM-DD HH:MM} → {CONTENT}

####### <!-- ANCHOR MARKER - ADD OR UPDATE ENTRIES DIRECTLY BELOW THIS LINE -->
## ASSET:ARCHITECTURE 2026-12-07 13:00 ▸ No architecture change at `3c7572d` (73 days); records the dual mounting of routes, including the ops bot, and a minimal recovery procedure that has not yet been run

**Context.** `toifood/ts-toifood-back` `main` is unchanged at `3c7572d` (2026-09-24T23:42Z). The baseline stands: 20 Prisma models, 15 of them created by a migration, 94 migrations ending at `20260828030000_preference_type_value_index`, no CI, and a single Mac mini behind a Cloudflare Tunnel.

**Routing.** `src/index.ts` serves the API under `/1-1-6/...` and again on legacy unprefixed paths. This includes the Google Chat ops bot, at `/1-1-6/api/chat` and `/chat`. Any router-level change reaches both, while a change made at one mount does not. CORS is restricted to an allow-list, but that only limits browsers and does not authenticate direct callers. The versioned system paths `/1-1-6/system/stats` and `/1-1-6/system/app-config` redirect to the unversioned `/stats` and `/app-config`.

**Migration state.** No progress this quarter. Replaying the migrations on an empty database still cannot produce the full schema, as recorded on 2026-10-12.

**Recovery state.** Code is recoverable from git. The data, the DDL for `UserInsight`, `RecipeReview`, `Property`, `Draft` and `Notification`, the production `.env` and the metric files under `would/` are still treated as host-only, because no backup procedure is documented.

**Proposed minimum recovery procedure (not yet run or tested).**

```bash
pg_dump -h localhost -U toifood -Fc -f toifood-$(date +%F).dump toifood
pg_dump -h localhost -U toifood --schema-only -f toifood-schema-$(date +%F).sql toifood
```

Copy both files and the production `.env` to encrypted storage off the Mac mini. Do not commit them to git. To prove the backup works, restore it into an empty scratch database with `pg_restore --no-owner -d <scratch_db> <dump file>` and compare row counts with production. Until that restore succeeds, treat the project as having no verified backup.
## ASSET:ARCHITECTURE 2026-11-23 12:27 ▸ No architecture change since the 2026-11-16 entry: code still frozen at `3c7572d` (60 days), so the Q4 baseline (20 models, 94 migrations, single Mac mini plus Cloudflare Tunnel) is unchanged

**Context.** `toifood/ts-toifood-back` `main` is still at `3c7572d` (2026-09-24T23:42Z). The latest commits are the Happy Eyeballs fix, the generated Mermaid ERD and the forced IPv4 DNS order. This check covered the commit history, the migration count (94) and the CI directory (none) only.

**State recorded as still current.**
- Schema: 20 models in `prisma/schema.prisma`, with `User` as the hub. Only 15 are created by a migration.
- Migrations: 94 folders, ending at `20260828030000_preference_type_value_index`. Nothing new has landed in more than 12 weeks.
- Deployment: a single Mac mini M4 running the API (PM2 `toifood-back`, `:3000`) and PostgreSQL (`:5432`), behind a Cloudflare Tunnel to `toifood.co.nz`.
- Tooling: no CI, and the schema can still only be rebuilt from the live database, not from the migrations.

**Recovery state.** Unchanged. Code can be restored from git. The live PostgreSQL on the Mac mini is still the only complete copy of the data and of the DDL for `UserInsight`, `RecipeReview`, `Property`, `Draft` and `Notification`, and no backup procedure is documented. The flat metric files under `would/` and the production `.env` are also host-only.
## ASSET:ARCHITECTURE 2026-11-16 11:40 ▸ No architecture change since the 2026-11-09 entry: code still frozen at `3c7572d`, so the Q4 baseline (20 models, 94 migrations, single Mac mini plus Cloudflare Tunnel) is unchanged

**Context.** `toifood/ts-toifood-back` `main` is still at `3c7572d` (2026-09-24T23:42Z), 53 days old. The latest five commits are unchanged: the Happy Eyeballs fix, the generated Mermaid ERD, the forced IPv4 DNS order, on-demand `EmailPin` verification for Google and Apple accounts, and `updatedAt` on the `matchLists` response.

**State recorded as still current.**
- Schema: 20 models in `prisma/schema.prisma`, with `User` as the hub.
- Migrations: 94 folders, ending at `20260828030000_preference_type_value_index`. Nothing new has landed in more than 11 weeks.
- Deployment: a single Mac mini M4 running the API (PM2 `toifood-back`, `:3000`) and PostgreSQL (`:5432`) under `jayreck`, with Ollama under `jayagent`, behind a Cloudflare Tunnel to `toifood.co.nz`.
- Tooling: no CI (there is no `.github` directory), and the schema can still only be rebuilt from the live database, not from the migrations.

**Recovery state.** Unchanged. Code can be restored from git. The live PostgreSQL on the Mac mini is still the only complete copy of the data and of the DDL for `UserInsight`, `RecipeReview`, `Property`, `Draft` and `Notification`, and no backup procedure is documented.
## ASSET:ARCHITECTURE 2026-11-09 10:52 ▸ No architecture change since the 2026-11-02 entry: code still frozen at `3c7572d`, so the Q4 baseline (20 models, 94 migrations, single Mac mini plus Cloudflare Tunnel) is unchanged

The baseline recorded on 2026-10-05, with the corrections of 2026-10-12 and the additions of 2026-10-19, still describes the repo exactly. There are 20 Prisma models, of which only 15 are created by a migration, and 94 migrations ending at `20260828030000`. Hosting is still a single Mac mini behind a Cloudflare Tunnel, routing is `/1-1-6` plus legacy routes, and the Mermaid ERD is still generated from the Prisma DMMF (`153dc28`). EmailPin verification for Google and Apple accounts and the IPv4-first DNS fix (`e117fa3`, `d75b29b`, `3c7572d`) remain the most recent behavioural changes. No recovery procedure has been added: there is still no backup script, no CI, and no migration replay check.
## ASSET:ARCHITECTURE 2026-11-02 10:53 ▸ No architecture change since the 2026-10-19 additions: code still frozen at `3c7572d`, so the Q4 baseline (20 models, 94 migrations, single Mac mini plus Cloudflare Tunnel) is unchanged

**Current state.** `toifood/ts-toifood-back` `main` is still at `3c7572d` (2026-09-24T23:42Z), with no commits in the 39 days since. The following descriptions are therefore still accurate:
- The 2026-10-05 baseline: 20 models, a single Mac mini behind a Cloudflare Tunnel, `/1-1-6` plus legacy routing, and a generated ERD.
- The 2026-10-12 corrections: 94 migrations, of which only 15 of the 20 models are created by a migration.
- The 2026-10-19 additions: no CI or migration tooling, a test harness that runs against a pre-existing shared Postgres, and PIN sign-in being intentional.

**Confidence.** This check covered the commit history only, not a fresh read of the source. Treat the earlier entries as current until a new commit lands on `main`. When one does, re-verify the file and line references in the 2026-10-05, 2026-10-12 and 2026-10-19 entries before relying on them.

**Recovery state.** No backup or restore procedure exists yet (`pg_dump` and `backup` appear 0 times in `README.md` and `scripts/macmini-setup.sh`). The only recoverable artefacts are the 94 migrations, which cannot rebuild the full schema, and `docs/ERD.md`, which is generated from the Prisma schema. The first recovery asset to create is a schema-only plus full `pg_dump`, as set out in the 2026-10-19 revised order.
## ASSET:ARCHITECTURE 2026-10-19 09:24 ▸ Additions to the 2026-10-05/10-12 baseline: no CI or migration tooling exists, the test harness runs against a pre-existing shared Postgres, PIN sign-in is intentional, and the code is still frozen at `3c7572d`

**Context.** `toifood/ts-toifood-back` `main` is unchanged at `3c7572d` (2026-09-24). No commits for 25 days. The 2026-10-05 baseline (code layout, deployment/runtime, auth, docs) and the 2026-10-12 corrections (94 migrations; 15 of 20 models created by migrations; 10 tables created then dropped; 5 never created) were all re-checked today against a full tarball and still hold. This entry only adds facts those entries didn't cover.

**Build and verification tooling (new section).**
- **CI:** none. There is no `.github/` and no other pipeline config. Deploys and checks are manual on the Mac mini.
- **npm scripts:** `test` (`vitest run`), `test:watch`, `erd` (`ts-node scripts/generate-erd.ts`). There is no script for `prisma migrate`, seeding or backup.
- **Test harness:** `vitest.config.ts` runs with `fileParallelism: false` and hardcoded env: `DATABASE_URL=…localhost:5432/toifood_test`, `JWT_SECRET=test-secret-key`, `REDIS_URL=redis://localhost:6379`. The setup file `src/__tests__/helpers/db.ts` truncates 12 models in one `$transaction` (`recipeReport`, `userReport`, `bookmark`, `follow`, `savedListItem`, `savedList`, `userInsight`, `preference`, `pantryItem`, `recipe`, `emailPin`, `user`) before each test. The test schema has to exist already; nothing builds it from migrations.
- **Test suites present:** among others `emailPin`, `bookmarks`, `reports`, `users`, `recipes`, `lists`, `follows`, `reviews` (`src/__tests__/*.test.ts`).

**Credentials and environments.**
- **Production:** `scripts/macmini-setup.sh:78` writes `DATABASE_URL=postgresql://toifood:…@localhost:5432/toifood`.
- **Test:** `.env.test` and `vitest.config.ts` use the same `toifood` role on the same `:5432` cluster, with database `toifood_test`.
- `.env.example` uses placeholder `user:password@…/toifood`.
- So production and test are separated only by database name, not by role or host. See ISSUE item 8.

**Auth, clarified.** EmailPin is intentionally a **sign-in** method, not only a verification step. `verifyPin` (`src/domains/auth/register.ts:231`) sets `emailVerifiedAt` if it is empty and always returns `signToken(user.id)` with metric `{ event: "login", method: "pin" }`. `requestPin` (`:268`) is the "Forgot Password" entry point and, per its comment (`:261-267`), is deliberately open to google/apple accounts. The resulting sign-in methods are password (bcrypt 12), Google IdP, Apple IdP and EmailPin. All four issue the same JWT.

**Ops surface, unchanged but detailed.** The `/chat` bot (`src/routes/chat.ts`) offers three commands:
- `!status`: PM2 status.
- `!logs`: `pm2 logs toifood-back --lines 20 --nostream 2>&1`, with blank lines filtered out.
- `!metrics`: counts today's lines in `would/RECIPE-METRIC.csv` and `would/DISCOVER-METRIC.csv` under `process.cwd()`. Those metrics are flat files on the host disk, so they are another piece of host-only state with no backup.

**Recovery state (extended).**
- Code can be restored from git.
- The schema cannot be replayed from migrations (stops at `20260530000000`).
- There is no CI that would catch drift.
- Host-only state that would be lost with the Mac mini:
  - the PostgreSQL data, plus the DDL for the 5 tables no migration creates
  - `would/*-METRIC.csv`
  - PM2 logs
  - the production `.env`
## ASSET:ARCHITECTURE 2026-10-12 10:43 ▸ Corrections to the 2026-10-05 baseline: there are 94 migrations (not 98), only 15 of the 20 models are created by a migration, and the code is still frozen at `3c7572d`

**Context.** `toifood/ts-toifood-back` `main` is unchanged at `3c7572d` (2026-09-24). The 2026-10-05 baseline is still accurate for the code layout, deployment and runtime, auth, and documentation sections. This entry only corrects the **Schema**, **Migrations**, and **Recovery state** sections, using a full download of every migration.

**Migrations (corrected).**
- There are **94** migration folders, not 98, plus `migration_lock.toml`. They run from `20260330025042_init` to `20260828030000_preference_type_value_index`.
- Two pairs share a timestamp prefix: `20260802000000_add_opened_at` / `_review_drop_stars`, and `20260731…` does not exist. Prisma orders these by full folder name, so they run in a fixed order.
- No migration has been added in more than 6 weeks.

**Table history reconstructed from the migrations:**
- **Created by migrations, still present (15):** `User`, `Follow`, `Review`, `ReviewCategoryRating`, `Recipe`, `RecipeReport`, `UserReport`, `Bookmark`, `SavedList`, `SavedListField`, `SavedListItem`, `Note`, `PantryItem`, `EmailPin`, and `Preference`. `Preference` was created as `DietaryPreference` and later renamed with `ALTER TABLE … RENAME TO "Preference"`.
- **Created by migrations, then dropped (10):**
  - `Favourite` (`20260414000000`)
  - `FlowStep` (`20260530000000`)
  - `Flow`, `UserFlowView` (`20260703000000`)
  - `EmailVerificationToken` (`20260713100000`)
  - `CookRecord` (`20260722100000`)
  - `RecipeNote` (`20260804010000`, replaced by `Note`)
  - `PasswordResetToken` (`20260806000000`, replaced by `EmailPin`)
  - `Agent` (`20260810000000`)
  - `Personality` (created `20260828010000`, dropped `20260828020000`; personality data went back into `User` columns)
- **In the schema but never created by a migration (5):** `UserInsight`, `RecipeReview`, `Property`, `Draft`, and `Notification`. The first three are later `ALTER`ed. See the ISSUE log for what this breaks.
- **Type renames:** `RecipeStyle → PreferenceStyle`, and `UserRole` was swapped out through `UserRole_old` for the super/pro roles (`20260728000000`).

**Design pattern this history shows.** Features are retired by dropping their table and folding the data into a successor, not by soft-delete:
- `RecipeNote → Note`
- `PasswordResetToken`/`EmailVerificationToken → EmailPin`
- `Flow*` → removed
- `Agent` → removed

Status enums were also replaced with boundary timestamps (`20260702000000_remove_insight_status`, `20260721110000_pendingat_to_requestedat`). This matches the lifecycle-timestamp convention recorded in the 2026-10-05 baseline.

**Recovery state (corrected).**
- Code can be restored from git.
- The schema **cannot** be rebuilt from migrations alone. Replaying them stops at `20260530000000`, and even past that point 5 tables would be missing.
- `docs/ERD.md` is generated from `Prisma.dmmf` and shows all 20 models, so it describes the intended schema, not one the migrations can produce.
- There is still no documented database backup.
- The live PostgreSQL on the Mac mini (`:5432`) is currently the only complete copy of both the data and the DDL for `UserInsight`, `RecipeReview`, `Property`, `Draft`, and `Notification`.
## ASSET:ARCHITECTURE 2026-10-05 10:08 ▸ Q4 opening baseline: architecture frozen at `3c7572d` with 20 models, migrations ending at `20260828030000`, single Mac mini plus Cloudflare Tunnel, `/1-1-6` plus legacy routing, and a generated ERD

**Context.** This is the first entry in the 2026Q4 log. It records the state as checked today so later Q4 entries can describe changes from it. `toifood/ts-toifood-back` `main` is at `3c7572d` (2026-09-24), with no commits since. The Q3 entries are now one quarter old, so the facts below were checked again against `main` today.

**Schema.** `prisma/schema.prisma` has 20 models: `User`, `Follow`, `Review`, `ReviewCategoryRating`, `Recipe`, `RecipeReport`, `UserReport`, `Bookmark`, `RecipeReview`, `SavedList`, `SavedListField`, `SavedListItem`, `Property`, `Note`, `Draft`, `Notification`, `Preference`, `PantryItem`, `UserInsight`, `EmailPin`. `User` is the hub, with `Recipe` and `SavedList` as secondary parents. Lifecycle state uses boundary timestamps (`requestedAt`/`openedAt`/`updatedAt` style) on `Follow`, `Review`, `Note`, `Draft`, `SavedListField`, and `UserInsight`, not status enums. Personality data lives in `User` columns again (`20260828020000_revert_personality_to_user_columns`).

**Migrations.** There are 98 migration folders, from `20260330025042_init` to `20260828030000_preference_type_value_index`. Nothing new has landed in more than 5 weeks. Late-Q3 work moved free-text categories to enums: `enum_to_string_categories`, then `add_recipe_style_enum`, `add_recipe_provider_enum`, `recipestyle_to_preferencestyle`, and `property_type_own_enum`. It also added the `(type, value)` index on `Preference`. See the ISSUE log for the gap between the schema and the migrations.

**Deployment and runtime.**
- Hosting: a single Mac mini M4 with two macOS accounts. `jayreck` runs the API (`:3000`, PM2 process `toifood-back`) and PostgreSQL (`:5432`). `jayagent` runs Ollama (`qwen2.5:7b`, `:11434`), reached only on `127.0.0.1`.
- Ingress: a Cloudflare Tunnel to `toifood.co.nz`, with `trust proxy = 1` set in `src/index.ts`.
- Outbound networking: forced to IPv4 at startup (`src/index.ts:18-19`) to fix Gmail SMTP EHOSTUNREACH.
- Ops access: the `/chat` Google Chat bot (`!status`, `!logs`, `!metrics`) and `src/slack-bot.ts`.

**Code layout.**
- `src/domains/*` holds the entity and business-logic domains: recipe, user, follow, review, report, bookmark, list, note, draft, insight, pantry, ingredient, emailpin, agent, auth.
- `src/modules/*` holds cross-cutting modules: rate, language, role, generate, cookie, email, emailpin, push, seo, ogimg, analysis, preference, idp, appstore, playstore, highlight, color, content, section, type, api.
- Each module exposes a single `register.ts`, plus optional `constants.ts`/`utils.ts`. Routes in `src/routes/*.ts` stay thin.
- `src/index.ts` mounts every route twice: under `/1-1-6/{auth, api/*, system/*}` and on the legacy unprefixed paths, so older mobile builds keep working.

**Auth.** Sign-in methods are password (bcrypt, cost 12), Google and Apple IdP (`src/modules/idp`, cached Apple keys), and EmailPin (`request-pin`/`verify-pin`), which is now open to OAuth-only accounts. The pieces that guard against brute force and account discovery: `authLimiter`, `issuePin`'s resend throttle, `checkEmailPinRateLimit`, and endpoints that always return 200.

**Documentation that exists.** `docs/ERD.md` is generated from `Prisma.dmmf` by `scripts/generate-erd.ts` via `npm run erd`. It is a Mermaid diagram that lists key fields only (PK/FK/UK). `scripts/macmini-setup.sh` sets up the host (Node 22). `README.md` covers topology, with stale sections listed in the ISSUE log.

**Recovery state.** Code can be restored from git. The schema can be partly rebuilt from migrations, but three declared models are missing from them (see the ISSUE log). There is no documented database backup or restore, so data recovery currently depends on the single host surviving.
