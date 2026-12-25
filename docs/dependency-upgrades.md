# Dependency maintenance

Use the managed `update-dependencies` skill and the repository's
[setup, validation, and shipping guidance](../AGENTS.md).

## Compatibility and release boundaries

Inventory packages, the Ruby bundle, every `.mise.toml` tool, Android's version
catalog and Gradle wrapper, and CI action pins. Ruby is pinned in `.ruby-version`,
which the Gemfile and CI read; keep `.mise.toml`'s ruby equal to it. Check upstream
compatibility matrices and migrations together, then run `bun run check` and
audit resolved dependencies. Keep intentional minimum OS versions and supported toolchains
explicit. Bun owns `bun.lock`; Bundler owns `Gemfile.lock`.

`mise.lock` is committed beside `.mise.toml`; refresh it with `mise lock <tool>` for each
tool that changes there. CI's mise action installs with `--locked`, so every job's tools
need entries for its runner's platform. Every workflow's mise-action `version` must read the
lockfile's `lockfile_version` (format 4 needs mise 2026.11.1 or later): move those pins
before the lock's format. Locking Ruby 4.0.10 needs mise 2026.12.16; 2026.11.8 rejects its
attestations.

Select Ruby and isolate `GEM_HOME`, `GEM_PATH`, `BUNDLE_PATH`,
`BUNDLE_APP_CONFIG`, and `BUNDLE_USER_HOME` before any gem or bundle write;
selecting the Ruby executable alone does not isolate an inherited bundle.
Keep these paths in this checkout or its task runtime and verify `gem env home`
and `bundle config get path` in the command environment. Preserve frozen installs
for validation. After changing Ruby, install the locked native extensions under
that Ruby rather than reusing extensions compiled by another runtime.
On macOS, verify that `clang` resolves to Xcode rather than another toolchain.
If invoking Xcode's compiler directly, set `SDKROOT` from
`xcrun --sdk macosx --show-sdk-path` for the bundle installation command only;
otherwise native extension probes can fail to find standard headers. Do not carry
that macOS SDK selection into iOS builds or change the global Xcode selection.

The iOS and Android implementations have separate native toolchains, so validate
both platform builds when updating coupled native dependencies. The web version
has its own TypeScript build and Worker configuration. Its package version and
the mobile versions follow the separate policies in [AGENTS.md](../AGENTS.md#shipping).

A Wrangler bundle dry run checks the build; upgrading its deployment group also
requires verifying the existing account, Worker, routes, and resource bindings.
Store lanes and `web:deploy` are separate release operations. Never deploy merely
to establish that an upgrade is safe; follow the skill's preview gates before
any separately authorized release.

Playwright's browser revision is tied to its package version. After changing that
pin, reinstall Chromium with `bun x --no-install playwright install --with-deps chromium`
and run the web integration cases against the actual production and preview builds.

## Android toolchain and release validation

Keep the Kotlin Compose compiler aligned with the Kotlin compiler selected by
AGP's [built-in Kotlin support](https://developer.android.com/build/migrate-to-built-in-kotlin).
Check the [AGP compatibility table](https://developer.android.com/build/releases/agp-9-4-0-release-notes)
and [Gradle compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html)
before changing Gradle or the build JDK. The build uses a maintained Temurin LTS
release; Java source/bytecode compatibility remains 17, `minSdk` remains API 26,
`targetSdk` remains 37, and `compileSdk` uses Android SDK 37.2
(`release(37) { minorApiLevel = 2 }` in `android/app/build.gradle.kts`) for
Compose BOM 2026.12.00's minor-SDK dependencies. Regenerate both wrapper scripts with the selected Gradle
and verify the distribution SHA-256; the wrapper jar stays gitignored.

Keep Java on Temurin 25.0.5+8, which `mise.lock` pins by checksum, while Adoptium
investigates [compromised bot accounts](https://github.com/adoptium/infrastructure/issues/4634).
Don't take another Temurin build or query `api.adoptium.net` until Adoptium says which
releases are safe. Lock other tools by name (`mise lock <tool>`), and check that the Java
entries in `mise.lock` did not change.

Android Lint's version follows AGP, and Slack's compose-lints is built against a specific
Lint version, so move them together. Keep AGP on the 9.4 line while
[compose-lints 1.6.1](https://github.com/slackhq/compose-lints/blob/1.6.1/gradle/libs.versions.toml)
is built and tested against Lint 32.4.1; AGP 9.5 moves Lint to 32.5.0. Revisit with
upstream compatibility evidence and the full Android lint, detekt, build, unit, and
minified playback gates, not merely the AGP minimum Gradle/JDK table.

Detekt's [compatibility table](https://detekt.dev/docs/introduction/compatibility/)
lists its build/test combination, not enforced version equality: its Gradle plugin uses
compile-only Kotlin/AGP dependencies. A newer combination still needs real
analysis/build verification; do not call it upstream-tested solely because resolution
succeeds. Detekt stays on its 2.0 prereleases (built for Kotlin 2.5
and AGP 9) because its stable 1.23 line predates both; take 2.0.0 once it's released. ktlint,
SwiftFormat, and SwiftLint are pinned in `.mise.toml`. A new release, or a new Xcode with
its warnings now errors, can add findings: run `bun run format:kotlin`, `bun run format:swift`,
and the Gradle analysis, and fix them in the upgrade.

Preserve the explicit WorkManager constraint: Glance's older transitive request
can select Room keep rules that let R8 strip a required database constructor.
Revisit only when Glance itself selects a safe WorkManager/Room graph. Validate
with the minified release build and `scripts/testing/takeAndroidScreenshots.sh`, which
installs it using the local debug key and exercises startup and playback. A debug
build alone does not cover this regression.

## Deployment compatibility

The `nc.a2f0.net` custom domain belongs to Terraform in
[a2f0/a2f0.net](https://github.com/a2f0/a2f0.net); Wrangler's configuration omits
routes so it does not take over their management. Verify the authenticated
Terraform plan preserves the existing domain ID, account, hostname, and Worker
service, alongside Wrangler's read-only live Worker version and bindings checks.
Revisit this division only with a reviewed ownership migration and a complete
non-destructive preview.

Keep `upload_source_maps: false` to preserve the existing Worker upload policy.
[Wrangler 4.150](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.150.0)
changed the default; enabling upload later needs an explicit decision about the
source content sent to Cloudflare. This setting does not remove `.map` files
already emitted by the static website build.

Fastlane and its release SDK dependencies are one store-tool group; RuboCop only
lints and isn't part of it. The lanes register identifiers, create and renew profiles,
modify signing keychains, and publish store builds and listings, and nothing previews
those effects without making them. Never run a store lane to test an upgrade. Hold the
group for ordinary releases. A security fix for code the lanes reach may still move it,
after these checks; put their results in the PR and say that no store action ran:

- Read the release's changes to every action and library the lanes use.
- Run the fastlane tests, whose fakes never reach `security`, Apple, or Google, in a
  sandbox that blocks the network, `/usr/bin/security`, the keychains, and `.secrets`.
- In the same sandbox, load every lane without running it, and check that the options
  the lanes pass still exist.
- Test the fix itself with fake credentials in a temporary home folder.

The `Gemfile` constrains three gems:

- **fastlane below 2.242.0.** From there `create_keychain` and `delete_keychain` call the
  `security` gem instead of the shell. The tests here replace both actions, but a check that
  runs the real ones must also stub `Security::Command.run`, or it changes the machine's
  default keychain. 2.241.2 is the minimum: older versions leave the Apple ID session and
  App Store Connect keys readable by the machine's other accounts
  ([GHSA-m67f-ghvw-j7qp](https://github.com/fastlane/fastlane/security/advisories/GHSA-m67f-ghvw-j7qp)).
- **psych at 5.5.4 or later.** fastlane and RuboCop load it without depending on it, so
  without this line they get the copy inside Ruby, which `Gemfile.lock` does not show. Ruby
  4.0.10's copy, 5.3.1, has [YAML advisories](https://github.com/ruby/psych/security/advisories).
  Remove the line once the pinned Ruby bundles a fixed psych.
- **rexml at 3.4.4.** From 3.4.5, CFPropertyList 3.0.8 crashes when it writes a plist.
  Remove the pin when a newer CFPropertyList fixes that.

Update gems by name with `bundle lock --conservative --update <gem>...`, never all at once.
`bun audit` does not read `Gemfile.lock`, so check its gems against the
[Ruby advisory database](https://github.com/rubysec/ruby-advisory-db). That check misses any
gem that comes with Ruby and is not in the lock.

`bun audit` can pass while Wrangler and its Miniflare still pin affected packages: 4.177.0
brings undici 8.13.1 and ws 8.23.1, and their maintainers list fixes in 8.14.1
([undici](https://github.com/nodejs/undici/security/advisories)) and 8.23.4
([ws](https://github.com/websockets/ws/security/advisories)). Only development and deployment
tooling loads them, never the deployed site. Don't override those exact pins; take the next
Wrangler that moves them.

Re-audit both complete graphs on every upgrade. An override, mocked lane test, or
successful bundle alone cannot establish store/deployment safety.

## Recording an upgrade

Put each run's version inventory, audit findings, migrations, warnings, validation,
previews, and held groups in its PR. Keep only reusable procedures and active
constraints here. Link evidence for each exception and state its removal or
revisit condition; update entries in place and remove resolved ones. Do not append
a dated upgrade journal. Historical audits are not fresh results. Keep credentials,
private logs, state, and plan contents out of public reports.
