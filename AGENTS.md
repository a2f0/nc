# Noise Connoisseur

Noise player (`ios/` SwiftUI/WidgetKit, `android/` Compose/Glance, desktop `web/` TS/AudioWorklet);
no shared code, strings from `l10n/`. Docs: [README](README.md),
[development](docs/development.md), [architecture](docs/architecture.md),
[localization](docs/localization.md), [releasing](docs/releasing.md),
[readiness](docs/readiness.md), [upgrades](docs/dependency-upgrades.md).

## Setup and validation

Setup: `mise install`, `bundle install`, `bun install`, Playwright Chromium, `bun run hooks:install`,
`sh scripts/dev/ensureGradleWrapper.sh` (native builds need Xcode/Android SDK;
[setup](docs/development.md#setup)).

Pre-push (`pushGate`) is static-only; run covering tests/builds before pushing. `bun run check`
(`scripts/testing/check.json`) is a run group matching CI locally (run directly); CI
(`CI gate`) is authoritative (`bun run agent-tool pr logs --head <commit>`). Verify behavior in
simulator, emulator, or `bun run web:dev`; `bun run screenshots` runs Android's minified R8
release build (debug builds hide release-only crashes). Capture via `capture-artifacts` and
check `bun run agent-tool screenshots status` before listing uploads.

## Output capture

Run Bun tests via `bun run agent-tool bun test --log` and noisy finite commands via
`bun run --silent agent:run --label <name> -- <cmd>`; inspect
`bun run --silent agent:logs <log>` for warnings/timings/artifacts on exit 0. Run
`bun run check` (never wrap run groups), reviews, version prep, audits, previews, and
interactive tools/servers directly; push timings: `bun run agent-tool runs list --head <commit>`.

## Disk space

Never stop/wait/ask on low disk or `ENOSPC`: run `bun run agent-tool space --ensure 20 --apply` before heavy builds/tests or on `ENOSPC` (same for subagents); if still short, follow `space-cleanup`.

## Conventions

- **Git:** `<type>/<name>` branches; Conventional Commits/PR titles <=50 chars, lowercase, no
  period, signed, no `Co-authored-by`.
- **Native quality (enforced):** compiler warnings are errors; Android Lint
  (`android/app/lint.xml`) + Slack Compose + detekt (`android/app/detekt.yml`) + ktlint
  (`.editorconfig`); SwiftFormat (`.swiftformat`) + SwiftLint (`.swiftlint.yml`) + strict
  memory safety. Fix findings; suppress narrowly with reason
  ([details](docs/development.md#native-code-quality)).
- **No binaries in Git:** brand/store images generate from `assets/brand/*.svg` via
  `agent-tool.json` `images` (gitignored; never edit PNGs); Gradle wrapper jar regenerates.
- **Secrets:** `.secrets/prod/` via gitignored `.secrets` -> `../matrix-secrets/nc`
  ([releasing](docs/releasing.md#stores)); never copy or commit.
- **Grayscale only:** zero color across apps, icon, web, and store graphics/screenshots (black,
  white, `R=G=B` grays only — no Material baseline/dynamic, iOS blue-tinted system/accent, or
  colored browser focus/selection). Palettes: `android/app/src/main/java/net/a2f0/nc/ui/Colors.kt`
  (`ColorsTest`), `ios/Shared/Gray.swift`, `web/styles.css`; icon: `assets/brand/*.svg`.
- **Localization (codegen only):** put strings in `l10n/strings.ts` with translator comments;
  `bun run l10n` generates `strings.xml` and `Localizable.xcstrings` (never edit them). Use
  `R.string.*`, `localizedText(...)` / `LanguageSettings.string(...)` /
  `LocalizedStringResource("key")` (App Intents), and `t()` (`web/src/l10n.ts`;
  [localization](docs/localization.md)).
- **Parity & playback state:** keep all 3 platforms in step (web has no widget; noise parity
  checked by `web/test/noiseGenerator.test.ts`). Playback state
  ([architecture](docs/architecture.md#playback-state)): web `PlayerState`
  (`web/src/noisePlayer.ts`), Android sealed `ServiceState` (`playback/ServiceState.kt`), iOS
  `PlayerState.handling(_:)` (`ios/Shared/NoisePlayer.swift`); run effects around one dispatch.

## Shipping

Use `ship-pr` (independent reviewer, `CI gate`), `update-dependencies`
([upgrades](docs/dependency-upgrades.md)), and `app-store-readiness`
([readiness](docs/readiness.md#shared-with-balebase), shared with `a2f0/balebase`). Run
`bun run agents:sync` after bumping `@a2f0/agent-tool` or `permissions.executables`; never edit
managed skills or permission rules.

**Versions:** root `package.json` is the web About-sheet version, bumped one patch past base
per shipped change (`bun run agent-tool versions prepare "$BASE_OID"` after integration/repairs
and before review; `versions resolve-conflicts` + `git commit --no-edit`; `versions check "$BASE_OID"`
before merge). Mobile versions: `ios/Config/Base.xcconfig`, `android/app/build.gradle.kts`.
Deploy web manually: `bun run web:deploy` (`nc.a2f0.net`).
