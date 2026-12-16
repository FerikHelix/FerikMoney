# FerikMoney — agent notes

Android-only, offline-first personal finance app (no backend/account). Indonesian UI, integer rupiah (IDR). Flutter pinned to 3.50.1 in `.fvmrc`. Full product docs: `README.md`.

## Commands — always via FVM

- Use `fvm flutter` / `fvm dart` locally, never bare `flutter`/`dart` (CI installs 3.50.1 itself).
- Verify in CI order (`.github/workflows/ci.yml`): `fvm flutter pub get` → `fvm dart run build_runner build` → `fvm flutter gen-l10n` → `fvm flutter analyze` → `fvm flutter test`.
- Focused tests: `fvm flutter test test/db`, one file `fvm flutter test test/db/database_test.dart`, one case `fvm flutter test test/db/database_test.dart --plain-name "<name>"`.
- Builds: `fvm flutter build apk --debug` | `--release --split-per-abi` | `fvm flutter build appbundle --release`. Package: `com.ferik.ferik_money`.

## Generated code is committed — never hand-edit it

- Drift (`*.g.dart` under `lib/core/db/`): after changing `tables.dart` or any DAO run `fvm dart run build_runner build`. A new DAO must be added to `@DriftDatabase(daos: [...])` in `database.dart` and use a `part '*.g.dart';` directive.
- Localization: edit only `lib/l10n/app_id.arb`, then run `fvm flutter gen-l10n`. Generated `app_localizations*.dart` is committed. Both generated sets are excluded in `analysis_options.yaml`.
- Indonesian-only: locale is forced to `id` in `lib/app/app.dart`, `id_ID` formatting is initialized in `lib/main.dart`. Do not add other locales or English UI strings.
- `test/copy_test.dart` enforces ARB copy rules: no `!`, no emoji, no leading/trailing whitespace.

## Architecture quirks

- Entry point: `lib/main.dart` initializes `id_ID` date formatting and runs `ProviderScope(child: FerikMoneyApp())`. `FerikMoneyApp` watches `themeModeProvider` (a stream from the `settings` table via `SettingsDao`, key `theme_mode`) and defaults to `ThemeMode.system`.
- Widget tests: override `databaseProvider` with `AppDatabase.forTesting(NativeDatabase.memory())`, await a query such as `db.customSelect('SELECT 1').get()` so `onCreate` seeding runs, and call `initializeDateFormatting('id_ID')` in `setUpAll` when pumping localized UI (see `test/app_flow_test.dart`).
- Widget import: `package:material_ui/material_ui.dart` everywhere — do not introduce `package:flutter/material.dart` imports.
- Providers in `lib/app/providers.dart` are thin Riverpod `StreamProvider`s over DAOs in `lib/core/db/daos/`. Put queries/validation in DAOs, not widgets.
- Router (`lib/app/router.dart`): 5-branch `StatefulShellRoute` (`/home`, `/wallets`, `/analytics`, `/subscriptions`, `/debts`); form/detail/settings routes live outside the shell and parse path/query params leniently (fallback `0`/`null`). Transaction form also accepts prefill query params (`type`, `subscriptionId`, `amount`, `walletId`, `categoryId`).
- Theme selection lives in `lib/features/settings/settings_screen.dart`; category management in `lib/features/transactions/category_management_screen.dart`; routes `/settings` and `/transactions/categories`.
- Layout: `lib/app/` (app, router, theme, providers), `lib/core/` (db, money, dates, models, widgets), `lib/features/<feature>/` screens, `lib/l10n/`.

## Money & data invariants

- Amounts are `int` rupiah — never `double`. Parse/format only via `lib/core/money/rupiah.dart` (`formatRupiah`, `parseRupiah`, `maxTransactionAmount = 999999999999`). The amount input formatter allows at most 12 digits.
- Business dates are `YYYY-MM-DD` text keys (`lib/core/dates/date_keys.dart`: `dateKey`, `parseDateKey`, `monthStartKey`/`monthEndKeyExclusive` for lexicographic SQL range checks, `isAfterToday` for validation). Only `createdAt`/`updatedAt` are `DateTime` columns.
- DAOs reject future transaction/payment dates (`ErrorCodes.futureDate`) and amounts over `maxTransactionAmount`.
- Balances are derived, never stored: opening + income − expenses + incoming transfers − (outgoing transfers + fees), computed in `WalletDao.watchBalances`/`currentBalance`.
- Archived wallets are excluded from active balance queries but remain in history/reports. The last active wallet cannot be archived (`lastWallet`); wallets with transactions/transfers cannot be deleted (`walletHasHistory`).
- Transfers are neither income nor expense, but transfer fees count as expenses in analytics summary, expense breakdown, and six-month trend, attributed to the source wallet when filtering.
- Subscription due dates clamp to the month length (`lib/core/dates/subscription_due.dart`); subscriptions seed their first due date from creation date and advance only via `completeCycle`.
- Debt entries/payments do not affect wallets until explicitly committed via a linked transaction (`principalTransactionId`/`transactionId`, unique). Principal commit: utang creates income, piutang creates expense. Payment: utang creates expense, piutang creates income. Create/payment/commit run in DB transactions.
- Default categories are seeded in `database.dart` on create only (13 categories, including system "Biaya Transfer"). `renameCategory`/`archiveCategory` ignore system categories (`isSystem`).
- Schema is version 1 with `onCreate`-only migration (+ `PRAGMA foreign_keys = ON` in `beforeOpen`; category seeding happens only in `onCreate`). Any schema change must bump `schemaVersion`, add `onUpgrade`, and regenerate Drift code.
- DAO validation throws `DomainError(ErrorCodes.*)` (`lib/core/db/errors.dart`). Add a case in `errorMessage()` in `lib/core/widgets/common.dart` or the user sees the generic "save failed" message.

## Offline constraint

- No `INTERNET` permission in main/debug/profile manifests (`android/app/src/*/AndroidManifest.xml`); no network, telemetry, notifications, or background jobs. Do not add HTTP dependencies or permissions.
- `fvm flutter run` hot reload needs `INTERNET` temporarily in `android/app/src/debug/AndroidManifest.xml` — remove it before committing; the release manifest never declares it.

## Lint

- `analysis_options.yaml`: strict casts/inference/raw-types, plus single quotes, `prefer_final_locals`, `always_declare_return_types`, `directives_ordering`, `sort_child_properties_last`, `unawaited_futures`. Run `fvm flutter analyze` instead of guessing style.

## OpenSpec, git, releases

- Specs live in `openspec/specs/`; active changes in `openspec/changes/<name>/` (check for one and follow its `tasks.md` ordering before implementing features). `openspec/changes/archive/` is history — do not edit it. OpenSpec instruction files under `.agents/skills/` are managed by `openspec update` — do not hand-edit them.
- Check `git status` before editing: the tree may hold in-progress OpenSpec work. Do not reset/revert unrelated changes, do not amend/rewrite history, and never add Claude/Anthropic attribution to commit messages or PR bodies. Branch: `main`.
- Releases are tag-driven: push `v<major>.<minor>.<patch>` → `.github/workflows/release.yml` derives version from the tag and publishes split APKs + AAB. Signing uses gitignored `android/key.properties` + `upload-keystore.jks` (see `android/.gitignore`); if the `ANDROID_*` secrets are unset, artifacts come out debug-signed.
