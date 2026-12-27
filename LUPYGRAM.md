# LupyGram

Fork of [Nagram X Turbo](https://github.com/temporaryna/NagramXTurbo)
(GPL-3.0), which syncs the official Telegram Android source.
Attribution: Nagram X Turbo, Nagram X, AyuGram, Nekogram, Telegram.
Licence: GPL-3.0 — source must be published when the APK is distributed.
Not affiliated with Telegram. Own api_id/api_hash required
(my.telegram.org); never build with upstream/official api_id or keystore.

## Rebrand diff (keep minimal for easy upstream merges)

- `gradle.properties`: `APP_PACKAGE=com.naqibb.lupygram`, signing
  passwords replaced with placeholders (CI secrets only).
- `BuildVars.java`: `CHECK_UPDATES=false`, official api_id/hash
  defaults neutralised (BuildConfig secret overrides).
- `NaConfig.kt`: auto-update channel default OFF.
- `strings.xml`: AppName = LupyGram.
- Neon-pink theme `lupygram.attheme` registered in `Theme.java`.
- `TMessagesProj_App/build.gradle`: signing from CI keystore env.
- Workflows: `lupygram.yml` (manual build), `upstream-sync.yml`.

Defaults verified in code: Ghost Mode off (normal packets sent),
Save Deleted Messages / Edit History master toggles off, Download
Speed Boost off, Local Premium off. Premium Elements are cosmetic
local items only; real Telegram Premium is server-side.

## Ikut alur sumber rasmi / sentiasa up to date

Upstream chain: Telegram official -> Nagram X Turbo -> LupyGram.
Keep the GitHub fork relationship so upstream sync stays one merge.

- `upstream-sync.yml`: scheduled weekly + manual. Fetches
  `temporaryna/NagramXTurbo` dev, reports how many commits behind,
  tries a merge into a `sync/upstream-<date>` branch and opens a PR
  with a conflict report. It never merges to dev and never releases
  automatically — a human reviews, builds, and tests on a second
  account first.
- Version lag at fork time (2026-12-28): source synced to Telegram
  13.4.6 (commit 3db4d8f, 2026-12-17); latest published upstream APK
  was 13.2.2-T116 (2026-12-05). Record lag here after each sync:
  upstream commit, Telegram version, date merged, test result.
- Keep the rebrand diff above small and in the same files so merges
  stay clean. New LupyGram features go in new files where possible.
- Disable upstream workflows in the fork (pr, publish-update,
  staging, verify-api-id) — only lupygram + upstream-sync run.

## Build

Manual `lupygram.yml` only. Required secrets: `APP_ID`, `APP_HASH`
(own, from my.telegram.org), `RELEASE_KEYSTORE_BASE64`, `ALIAS_NAME`,
`ALIAS_PASS`, `KEYSTORE_PASS`. Optional `GOOGLE_SERVICES_JSON_BASE64`
(Firebase push). Test on a second account before the main account.
