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
- Indonesian-only: locale is forced to `id` in `lib/app/app.dart`, `id_ID` formatting is initialized in `main.dart`. Do not add other locales or English UI strings.
- `test/copy_test.dart` enforces ARB copy rules: no `!`, no emoji, no leading/trailing whitespace.

## Architecture quirks

- `lib/main.dart` opens the DB before `runApp` to read the saved theme, then overrides `databaseProvider` + `initialThemeModeProvider`. Tests must do the same override with `AppDatabase.forTesting(NativeDatabase.memory())` (see `test/db/database_test.dart`, `test/support/held_stream.dart` for held loading streams).
- Widget import: `package:material_ui/material_ui.dart` everywhere — do not introduce `package:flutter/material.dart` imports.
- Providers in `lib/app/providers.dart` are thin Riverpod `StreamProvider`s over DAOs in `lib/core/db/daos/`. Put queries/validation in DAOs, not widgets.
- Router (`lib/app/router.dart`): 5-branch `StatefulShellRoute` (`/home`, `/wallets`, `/analytics`, `/subscriptions`, `/debts`); form/detail/settings routes live outside the shell and parse path/query params leniently (fallback `0`/`null`).
- Layout: `lib/app/` (app, router, theme, providers), `lib/core/` (db, money, dates, models, widgets), `lib/features/<feature>/` screens, `lib/l10n/`.

## Money & data invariants

- Amounts are `int` rupiah — never `double`. Parse/format only via `lib/core/money/rupiah.dart` (`formatRupiah`, `parseRupiah`, `maxTransactionAmount`).
- Business dates are `YYYY-MM-DD` text keys (`lib/core/dates/date_keys.dart`: `dateKey`, `parseDateKey`, `monthStartKey`/`monthEndKeyExclusive` for lexicographic SQL range checks). Only `createdAt`/`updatedAt` are `DateTime` columns.
- Balances are derived, never stored: opening + income − expenses + incoming transfers − (outgoing transfers + fees), computed in `WalletDao.watchBalances`/`currentBalance`.
- Transfers are neither income nor expense, but transfer fees count as expenses (added in `analytics_dao.dart`; system category "Biaya Transfer", seeded in `database.dart`). System categories (`isSystem`) are rejected for manual transactions.
- Debt entries/payments do not affect wallets until explicitly committed via a linked transaction (`principalTransactionId`/`transactionId`, unique).
- Schema is version 1 with `onCreate`-only migration (+ `PRAGMA foreign_keys = ON`; category seeding happens only in `onCreate`). Any schema change must bump `schemaVersion`, add `onUpgrade`, and regenerate Drift code.
- DAO validation throws `DomainError(ErrorCodes.*)` (`lib/core/db/errors.dart`). Add a case in `errorMessage()` in `lib/core/widgets/common.dart` or the user sees the generic "save failed" message.

## Offline constraint

- No `INTERNET` permission in main/debug/profile manifests (`android/app/src/*/AndroidManifest.xml`); no network, telemetry, notifications, or background jobs. Do not add HTTP dependencies or permissions.
- `fvm flutter run` hot reload needs `INTERNET` temporarily in `android/app/src/debug/AndroidManifest.xml` — remove it before committing; the release manifest never declares it.

## Lint

- `analysis_options.yaml`: strict casts/inference/raw-types, plus single quotes, `prefer_final_locals`, `always_declare_return_types`, `directives_ordering`, `sort_child_properties_last`, `unawaited_futures`. Run `fvm flutter analyze` instead of guessing style.

## OpenSpec, git, releases

- Specs live in `openspec/specs/`; active changes in `openspec/changes/<name>/` (check for one and follow its `tasks.md` ordering before implementing features). `openspec/changes/archive/` is history — do not edit it.
- Check `git status` before editing: the tree may hold in-progress OpenSpec work. Do not reset/revert unrelated changes, do not amend/rewrite history, and never add Claude/Anthropic attribution to commit messages or PR bodies. Branch: `main`.
- Releases are tag-driven: push `v<major>.<minor>.<patch>` → `.github/workflows/release.yml` derives version from the tag and publishes split APKs + AAB. Signing uses gitignored `android/key.properties` + `upload-keystore.jks` (see `android/.gitignore`); if the `ANDROID_*` secrets are unset, artifacts come out debug-signed.
