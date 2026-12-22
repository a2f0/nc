# Noise Connoisseur

Player for white, pink, and brown noise, a fan, and ocean waves, native on `ios/` (SwiftUI,
WidgetKit) and `android/` (Jetpack Compose, Glance), plus a desktop web version in `web/`
(TypeScript, AudioWorklet). There is no shared code between them; their strings come from
`l10n/`. See [README.md](README.md) for setup and normal commands,
[development](docs/development.md) for repository layout, [architecture](docs/architecture.md)
for app behavior, and [releasing](docs/releasing.md) for publishing.

## Setup

```sh
mise install && bundle install && bun install
bun x --no-install playwright install --with-deps chromium
bun run hooks:install
sh scripts/dev/ensureGradleWrapper.sh
```

Existing clones migrating from the old hook installer must inspect their installed
hooks, then run `bun run hooks:install --adopt` once; see [development](docs/development.md#git-hooks).

## Validation

Pre-push is agent-tool's push gate: the shared trust guards on the pushed commits, then
the quick static checks that `pushGate` in `agent-tool.json` declares (ShellCheck,
RuboCop, ktlint, SwiftFormat and SwiftLint, localization, module graph, web types). It runs
no tests or builds. Before pushing, run the tests and builds that cover your change; CI runs
everything and is the authority. When a CI job fails, read it with
`bun run agent-tool pr logs --head <commit>` and push a reviewed fix. See
[development](docs/development.md#git-hooks).

`bun run check` (`scripts/testing/check.json`) runs CI's checks locally, native builds
included. The group records each command, source fingerprint, and private log; run it
directly to keep its structured receipt visible.

Run individual pieces while iterating:

```sh
bun run lint:scripts                                  # ShellCheck
bun run lint:kotlin                                   # ktlint (bun run format:kotlin fixes)
bun run lint:swift                                    # SwiftFormat and SwiftLint (bun run format:swift fixes)
bundle exec rubocop                                   # Ruby: fastlane lanes and helpers, scripts
bun run lint:binary-files --all                       # no binary files
bun run lint:module-graph                             # import cycles and layers (docs/development.md)
bun run agents:check                                  # shared skills and permission rules are current
bun run lint:push-gate                                # pre-push is canonical; its steps run no tests
bun run l10n:check                                    # translations, generated strings, store listings
bun run test                                          # fastlane, web, localization, and workflow tests
bun run web:check && bun run web:build                # web typecheck and build
bun run web:deploy:preview                            # web deploy config
(cd android && ./gradlew assembleDebug lintDebug testDebugUnitTest detektMain detektTest checkReleaseKeepRules)
xcodebuild -quiet -project ios/NoiseConnoisseur.xcodeproj -scheme NoiseConnoisseur \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
sh scripts/testing/testIosPlayback.sh                 # iOS player lifecycle on an isolated simulator
sh scripts/testing/testIosAudio.sh                    # iOS renderer, rendered offline on macOS
```

Changes to app behavior should also be checked in a simulator, emulator, or browser
(`bun run web:dev`); `bun run screenshots` drives the mobile apps end to end. On
Android it runs the minified (R8) release build: debug builds aren't minified, so they can
hide release-only crashes. Take and check screenshots with the `take-screenshots` skill, which
captures into the store every clone shares, and check its `status` before a listing upload.

## Output capture

Run Bun tests through `bun run agent-tool bun test --log [-- args...]`, for example
`bun run agent-tool bun test --log -- fastlane web l10n scripts/testing`, and other finite,
noisy commands, such as installs, builds, linters, package scripts, and Git commands that
run hooks, including pushes through the pre-push gate, through
`bun run --silent agent:run --label <name> -- <command> [args...]`, for example
`bun run --silent agent:run --label web-build -- bun run web:build`. Each keeps complete
output in a private log, preserves the exit status, and prints a compact receipt, with a
bounded excerpt of the log on failure. Read more with
`bun run --silent agent:logs <log-path>`, raising `--tail-lines` or `--max-bytes` as
needed, or with a targeted search of the log. A zero exit does not rule out warnings:
inspect required warnings, timings, and artifacts before accepting a check. Run reviews,
version preparation, audits, infrastructure previews, and run-group checks directly so
their results stay visible, and run interactive tools and servers directly too. Never
narrow a suite or silence warnings to reduce output.

`bun run check` is a run group: do not wrap it, or any other standalone group invocation,
in another capture command. A captured push includes the push gate's report in the push
log; inspect it there, or its per-step timings with `agent-tool runs list --head <commit>`.

## Disk space

Never stop, wait, or ask because the disk is low or full. Before each heavy
build or test suite, and whenever a command fails with `No space left on
device`, run `bun run agent-tool space --ensure 20 --apply` and continue. It
removes only regenerable caches and build output, so it needs no approval,
whatever a saved memory about deleting says; give subagents the same rule. When
it is not enough, follow the `space-cleanup` skill.

## Conventions

- Branches: `<type>/<name>`, e.g. `feat/sleep-timer`. Commits and PR titles: Conventional
  Commits, at most 50 characters, lowercase subject. Commits are signed and carry no
  `Co-authored-by` trailers.
- Native code quality is enforced, not advisory: compiler warnings are errors on both
  platforms; Android Lint runs every check (`android/app/lint.xml`) with Slack's Compose
  rules, plus detekt (`android/app/detekt.yml`) and ktlint (`.editorconfig`); Swift has
  SwiftFormat (`.swiftformat`), SwiftLint (`.swiftlint.yml`), and strict memory safety. Fix a
  finding rather than suppressing it. When a rule can't apply, suppress it as narrowly as
  possible, at the line or in the config, with the reason beside it. See
  [development](docs/development.md#native-code-quality).
- No binary files in Git. Icons and launch images are generated from `assets/brand/*.svg`
  as the `images` section of `agent-tool.json` declares, and gitignored; edit the SVGs or
  that section, never the PNGs. The Gradle wrapper jar is regenerated.
- Store credentials live in `.secrets/prod/`; `.secrets` is a gitignored symlink to
  `../matrix-secrets/nc`, managed and backed up from a2f0/matrix (see
  [releasing](docs/releasing.md)). Never copy secrets into the repository.
- Grayscale only: nothing in the apps, the app icon, the website, or the store graphics and
  screenshots has color. Use black, white, and grays with equal red, green, and blue, and
  don't fall back on system or theme colors that carry a hue: Material's baseline and dynamic
  (wallpaper) colors, iOS's slightly blue label, fill, and separator colors, a colored accent,
  or the browser's focus and selection colors. The palettes are
  `android/app/src/main/java/net/a2f0/nc/ui/Colors.kt` (`ColorsTest` checks every role),
  `ios/Shared/Gray.swift`, and `web/styles.css`; the icon is `assets/brand/*.svg`.
- Strings: every user-facing string is in `l10n/strings.ts`, with a comment for translators,
  and `bun run l10n` writes each platform's string files from it and the translations; never
  edit `strings.xml` or `Localizable.xcstrings` directly. Use `R.string.*` on Android, the
  generated symbols on iOS (`localizedText(.volume)` or `LanguageSettings.string(.volume)`,
  or `LocalizedStringResource("key")` in App Intents' metadata), and `t()` from
  `web/src/l10n.ts` on the web. See [localization](docs/localization.md).
- Keep the apps' behavior in step: a feature or fix on one platform usually needs the same
  change on the others. The web app has no widget, and its noise generator must keep
  matching the native ones (`web/test/noiseGenerator.test.ts` compares it with iOS output).

## State machines

Make implicit state machines explicit when you write or change code: one closed
state type (a discriminated union, enum, or sealed type) carrying each state's
data, typed events, and one pure transition function, with effects run on
entering a state and async work tagged so only the current request can finish.
Follow the `explicit-state-machines` skill for what to convert, what to leave
alone, and how to prove behavior did not change; `agent-tool state-machines`
lists leads. Reviews flag new implicit machines.

Here, machines cluster in playback, one per platform, documented in
[architecture](docs/architecture.md#playback-state): web `PlayerState` (tag `status`) and
`transition` in `web/src/noisePlayer.ts`, Android sealed `ServiceState` and `ServiceState.on`
in `playback/ServiceState.kt`, iOS enum `PlayerState.handling(_:)` in `ios/Shared/NoisePlayer.swift`.
The player runs effects around one dispatch; keep the three in step like other behavior.

## Shipping

Use the `update-dependencies` skill for dependency upgrades, including runtime,
native, and CI pins. Follow its compatibility, audit, and infrastructure-preview
gates before running setup, hooks, or workflows with the proposed versions.
Read [dependency maintenance](docs/dependency-upgrades.md) and keep reusable
procedures and active constraints there, updating entries in place and removing
resolved ones. Put run-specific inventories, audits, validation, previews, and
held groups in the upgrade PR. Keep README focused on setup and normal usage
with a short maintenance link, without upgrade reports or duplicated agent
instructions.

Use the `ship-pr` skill with `agent-tool` (`bun run agent-tool ...`). Review with an agent
other than the one that wrote the change. The required check is `CI gate`. `bun run agents:sync`
updates the shared skills and the generated harness permission rules (`.claude/settings.json`,
`.codex/rules/agent-tool.rules`, `.agent-tool-permissions.json`) after an `@a2f0/agent-tool`
upgrade or a change to `permissions.executables` in `agent-tool.json`; don't edit them by hand.
Use agent-tool's managed `app-store-readiness` skill for an iOS, Android, and web
pre-release assessment, and record candidate findings and prerequisites in the release PR.
The readiness lanes supply its evidence; their libraries are shared with balebase (see
[readiness](docs/readiness.md#shared-with-balebase)).

Versions: the root `package.json` version is the website's version, shown in its About sheet.
Every shipped change moves it one patch past the base. After each base integration or repair
and before each review, run `bun run agent-tool versions prepare "$BASE_OID"`, which commits
the bumped `package.json` and `bun.lock`. Resolve a conflict confined to version fields with
`bun run agent-tool versions resolve-conflicts`, then `git commit --no-edit`. Before merging,
`bun run agent-tool versions check "$BASE_OID"` must pass against the live base. The mobile
apps' versions are separate, in `ios/Config/Base.xcconfig` and `android/app/build.gradle.kts`. Merging doesn't deploy the web app; `bun run web:deploy` publishes it to
`nc.a2f0.net` (see [releasing](docs/releasing.md)).
