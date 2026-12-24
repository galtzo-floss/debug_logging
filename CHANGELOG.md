# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

- kettle-jem-template-20261025-001 - Duel performance regression guards: the
  Perf workflow compares each pull request, each push to main, and, on a
  schedule, the last release, and `rake duel` compares local changes, with
  the benchmarks in `duel/`.
- kettle-jem-template-20261214-001 - Templating now adds new template defaults to `patterns` and `license_eye.dependency_licenses` in `.structuredmerge/kettle-jem.yml`, keeps project-added items, and drops only items the template itself removed (tracked under `config_defaults` in `.structuredmerge/kettle-jem.lock`). Empty `.github/FUNDING.yml` platform values (`open_collective`, `ko_fi`, `liberapay`, `buy_me_a_coffee`) are filled from configured funding values; existing values are never overwritten.

### Changed

- [kc] kettle-jem/template: updated 56 project files since the last release:
  - code and tests (1)
  - configuration (2)
  - dependencies (23)
  - documentation (2)
  - other (8)
  - workflows (20)

- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

- kettle-jem-template-20261215-001 - Default CI platforms to Linux for projects without a platform selection; macOS and Windows can be enabled in kettle-jem configuration.
- kettle-jem-template-20261216-002 - Duel performance regression guards are now enabled by default for `full`-profile gems (opt out with `workflows.duel: false`), seeding a starter `duel/boot_duel.rb` (`duel_process` using `code:` for Duel 0.4.0+) when no `duel/**/*_duel.rb` benchmarks exist yet; existing projects with custom `duel_process` benchmarks should rename `ruby:` to `code:` for Duel 0.4.0.

### Deprecated

### Removed

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

- kettle-jem-template-20261210-001 - Updated `.github/workflows/perf.yml` to pass HEAD's exact version-file Ruby (`steps.baseline.outputs.head_ruby`) to `setup-ruby-flash`, preventing Duel `c.ruby = :version_file` mismatches from floating minor caches or `mise.toml` task lines.

- kettle-jem-template-20261216-001 - `README.md` templating removes a stale duplicate `## 🦷 FLOSS Funding` section (with its dangling `OPENCOLLECTIVE-ORGANIZATIONS:END` marker and duplicate `[kettle-readme-backers]` reference) left by kettle-jem 8.0.0, and separates headings glued to a closing HTML tag so they are recognized.
- kettle-jem-template-20261217-001 - Copyright notices (`LICENSE.md` and related files) collapse author name aliases from kettle-jem's packaged defaults even when this project's `.structuredmerge/kettle-jem.yml` predates them, removing duplicate holder lines for the same person.
- kettle-jem-template-20261222-001 - `.gitignore` now ignores `Gemfile.local.lock` unanchored at any depth so local-path Bundler lockfiles in standalone gems and monorepo subgems are not accidentally committed.
- kettle-jem-template-20261223-001 - Ignore Combustion internal application test logs.

### Security

## [4.1.8] - 2026-12-05

- TAG: [v4.1.8][4.1.8t]
- COVERAGE: 97.46% -- 730/749 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 21.99% documented

### Changed

- [kc] kettle-jem/template: updated 67 project files since the last release:
  - code and tests (2)
  - configuration (1)
  - dependencies (22)
  - documentation (3)
  - other (6)
  - workflows (33)
- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.
- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false` and `Jitujoshi71/soft-fail`) so macOS runner starvation does not turn the Current MRI badge red.

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

## [4.1.7] - 2026-11-15

- TAG: [v4.1.7][4.1.7t]
- COVERAGE: 97.46% -- 730/749 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 21.99% documented

### Changed

- [kc] kettle-jem/prepare: updated 8 project files:
  - dependencies (8)

- [kc] kettle-jem/template: updated 11 project files:
  - code and tests (1)
  - dependencies (3)
  - documentation (1)
  - other (1)
  - workflows (5)

## [4.1.6] - 2026-11-09

- TAG: [v4.1.6][4.1.6t]
- COVERAGE: 97.46% -- 730/749 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 21.99% documented

### Changed

- [kc] kettle-jem/prepare: updated 31 project files:
  - configuration (2)
  - dependencies (29)
- [kc] kettle-jem/template: updated 49 project files:
  - code and tests (5)
  - dependencies (5)
  - documentation (3)
  - other (7)
  - workflows (29)

## [4.1.5] - 2026-10-01

- TAG: [v4.1.5][4.1.5t]
- COVERAGE: 97.46% -- 730/749 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 21.99% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 19 project files:
  - dependencies (19)
- [kc] kettle-jem/template: updated 29 project files:
  - code and tests (3)
  - dependencies (2)
  - other (3)
  - workflows (21)

## [4.1.4] - 2026-09-11

- TAG: [v4.1.4][4.1.4t]
- COVERAGE: 97.46% -- 729/748 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 21.99% documented

### Changed

- [kc] kettle-jem/prepare: updated 8 project files:
  - dependencies (8)

- [kc] kettle-jem/template: updated 4 project files:
  - code and tests (1)
  - dependencies (2)
  - other (1)

## [4.1.3] - 2026-08-13

- TAG: [v4.1.3][4.1.3t]
- COVERAGE: 97.46% -- 729/748 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 21.99% documented

### Changed

- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

- [kc] kettle-jem/prepare: updated 11 project files:
  - dependencies (11)

- [kc] kettle-jem/template: updated 7 project files:
  - code and tests (1)
  - configuration (1)
  - dependencies (1)
  - documentation (1)
  - other (3)

### Fixed

- Remove duplicate loading of the version file from the public entrypoint.

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

## [4.1.2] - 2026-07-31

- TAG: [v4.1.2][4.1.2t]
- COVERAGE: 97.46% -- 730/749 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 21.99% documented

### Added

- Documentation linting now has its generated `yard-lint` dependency and severity config available in the local bundle.

- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.

- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

### Fixed

- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.

- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.

- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.

- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.

- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so packaged template assets are included
  even when the gemspec is loaded from another working directory.

- Benchmark log specs now accept TruffleRuby invocation IDs whose time-derived
  suffix has no decimal component.

## [4.1.1] - 2026-07-25

- TAG: [v4.1.1][4.1.1t]
- COVERAGE: 97.46% -- 730/749 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 20.94% documented

### Changed

- kettle-jem-template-20260716-002 - Generated gemspec manifests now ship fewer
  repository-only files by default to reduce downstream distro packaging churn.
- kettle-jem-template-20260720-002 - Generated development Gemfiles now use the
  released `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260720-003 - Generated StructuredMerge Git diff driver
  config now uses the installed `smorg-rb` Ruby driver name.
- kettle-jem-template-20260720-005 - Generated README Support & Community rows
  now include a RubyForum help badge.
- kettle-jem-template-20260725-001 - Generated JRuby and TruffleRuby workflow
  files now run when pull request head branches start with `feature/release`,
  so release CI monitoring does not report intentionally skipped engine
  workflows as failures.

- kettle-jem-template-20260725-002 - Generated gemspec templates now include
  `anonymous_loader` as a development dependency, and version specs use it to
  execute generated `version.rb` files for coverage without redefining package
  constants. Managed version specs are removed when `version_gem` is disabled
  or incompatible with the project's runtime Ruby floor.

## [4.1.0] - 2026-07-02

- TAG: [v4.1.0][4.1.0t]
- COVERAGE: 97.46% -- 730/749 lines in 28 files
- BRANCH COVERAGE: 86.34% -- 177/205 branches in 28 files
- 20.94% documented

### Added

- Ruby keyword option support for `logged`, `notified`, `i_logged`, and
  `i_notified`, while preserving legacy last-hash configuration and payload
  handling.

## [4.0.5] - 2026-07-02

- TAG: [v4.0.5][4.0.5t]
- COVERAGE: 97.45% -- 726/745 lines in 28 files
- BRANCH COVERAGE: 86.07% -- 173/201 branches in 28 files
- 20.94% documented

### Added

- Added support for JRuby 10.1 and TruffleRuby 34.0.

### Changed

- Retemplated project metadata and CI/development automation with `kettle-jem` v7.0.0.

### Fixed

- Package configured license files in gem release file lists.

- Avoid runtime warnings from ActiveSupport loading, method decoration, and
  invocation ID formatting, and update the SimpleCov test setup for the current
  filtering API.

## [4.0.4] - 2026-06-14

- TAG: [v4.0.4][4.0.4t]
- COVERAGE: 97.41% -- 716/735 lines in 28 files
- BRANCH COVERAGE: 87.83% -- 166/189 branches in 28 files
- 20.94% documented

### Changed

- Raised generated `version_gem` and `appraisal2` dependency floors to
  `version_gem` >= 1.1.10 and `appraisal2` >= 3.0.9.
- Refreshed generated project metadata, support documentation, workflow pins,
  and dependency floors from the latest `kettle-jem` template, including the
  `yard-fence` 0.9.4 documentation floor and resilient templating bootstrap.
- Updated generated OpenCollective funding metadata to use the
  `galtzo-floss` collective.

### Fixed

- Restored `docs/CNAME` so the generated documentation site keeps its custom domain.
- Fixed the TruffleRuby 23.1 CI setup bundle by applying the same JSON
  constraint before Appraisal runs.

## [4.0.3] - 2026-05-28

- TAG: [v4.0.3][4.0.3t]
- COVERAGE: 97.41% -- 716/735 lines in 28 files
- BRANCH COVERAGE: 87.83% -- 166/189 branches in 28 files
- 20.94% documented

### Added

- `DebugLogging::VERSION` as the traditional top-level version constant, in
  addition to `DebugLogging::Version::VERSION`.
- Ruby 4 compatibility coverage for log output that includes Ruby's updated
  symbol-key `Hash#inspect` formatting.
- RBS signature coverage for the version constants.

### Changed

- Refreshed published README, project metadata, funding links, support links,
  and documentation links.
- Updated repository links for the move to `galtzo-floss/debug_logging`.
- Updated gem packaging metadata so generated docs, signatures, certificates,
  and executable support files are consistently included where applicable.
- Gem signing now skips cleanly when `SKIP_GEM_SIGNING` is set or no matching
  local certificate is present, improving builds for downstream packagers.

### Fixed

- Restored the `colorize` runtime dependency so fresh installs include the
  colorization support used by debug logging output.

- Stabilized logged hash argument and payload rendering across supported Ruby
  versions.

### Removed

- Removed the GPL-licensed `colorize` runtime dependency while preserving the
  existing colorization callback behavior.

## [4.0.2] ([tag][4.0.2t]) - 2024-05-12

- TAG: [v4.0.2][4.0.2t]

### Added

- More documentation

### Changed

- DRY logic for `DebugLogging::ClassLogger` & `DebugLogging::InstanceLogger` via `LambDart`
- Refactored test suite; increased test coverage to 97%
- Refactored ActiveSupport::Notification integration (DRY)

### Fixed

- Add undeclared runtime dependency `version_gem`
- `DebugLogging::Hooks` integration via `extend`
- `DebugLogging::ClassNotifier` support for method signatures with kwargs
- `error_handler_proc` support for method signatures with kwargs

## [4.0.1] ([tag][4.0.1t]) - 2024-03-01

- TAG: [v4.0.1][4.0.1t]

### Added

- Support for all Numeric types to be used as monotonic timestamps for ActiveSupport::Notifications
- `time_formatter_proc` - used to format timestamp added to beginning of log lines
- `add_timestamp` - Add timestamp to front of each log line

### Changed

- `DebugLogging::ArgumentPrinter.debug_time_to_s` => `DebugLogging::ArgumentPrinter.debug_event_time_to_s`

### Fixed

### Removed

## [4.0.0] ([tag][4.0.0t]) - 2024-02-28

- TAG: [v4.0.0][4.0.0t]

### Added

- Class method DSL:
    - `logged`
- Instance method DSL:
    - `i_logged`

### Changed

- Class method DSL renamed:
  - `notifies` => `notified`
- Instance method DSL renamed:
  - `i_notifies` => `i_notified`
- Disambiguated class method log output send message separator:
  - `.` => `::`, because `.` is ambiguous; same call syntax used for instance method calls

### Fixed

- Per method config for every decorated method

### Removed

- Support for `include DebugLogging::InstanceLogger.new(...)`
- Support for `include DebugLogging::InstanceNotifier.new(...)`

## [3.1.9] ([tag][3.1.9t]) - 2023-10-31

- TAG: [v3.1.9][3.1.9t]

### Fixed

- Maximum Ruby version is 2.7. Versions 3.x are not compatible with Ruby >= 3

## [3.1.8] ([tag][3.1.8t]) - 2020-12-19

- TAG: [v3.1.8][3.1.8t]

## [3.1.7] ([tag][3.1.7t]) - 2020-12-19

- TAG: [v3.1.7][3.1.7t]

## [3.1.6] ([tag][3.1.6t]) - tagged, but unreleased

- TAG: [v3.1.6][3.1.6t]

## [3.1.5] ([tag][3.1.5t]) - 2020-12-18

- TAG: [v3.1.5][3.1.5t]

## [3.1.4] ([tag][3.1.4t]) - 2020-12-18

- TAG: [v3.1.4][3.1.4t]

## [3.1.3] ([tag][3.1.3t]) - 2020-12-18

- TAG: [v3.1.3][3.1.3t]

## [3.1.2] ([tag][3.1.2t]) - 2020-12-10

- TAG: [v3.1.2][3.1.2t]

## [3.1.1] ([tag][3.1.1t]) - 2020-12-09

- TAG: [v3.1.1][3.1.1t]

## [3.1.0] ([tag][3.1.0t]) - 2020-10-24

- TAG: [v3.1.0][3.1.0t]

## [3.0.0] ([tag][3.0.0t]) - 2020-10-07

- TAG: [v3.0.0][3.0.0t]

## [2.0.0] ([tag][2.0.0t]) - 2020-10-06

- TAG: [v2.0.0][2.0.0t]

## [1.0.17] ([tag][1.0.17t]) - 2018-09-10

- TAG: [v1.0.17][1.0.17t]

## [1.0.16] ([tag][1.0.16t]) - 2018-01-16

- TAG: [v1.0.16][1.0.16t]

## [1.0.15] ([tag][1.0.15t]) - 2017-10-17

- TAG: [v1.0.15][1.0.15t]

## [1.0.14] ([tag][1.0.14t]) - 2017-10-09

- TAG: [v1.0.14][1.0.14t]

## [1.0.13] ([tag][1.0.13t]) - 2017-10-08

- TAG: [v1.0.13][1.0.13t]

## [1.0.12] ([tag][1.0.12t]) - 2017-10-08

- TAG: [v1.0.12][1.0.12t]

## [1.0.11] ([tag][1.0.11t]) - 2017-10-06

- TAG: [v1.0.11][1.0.11t]

## [1.0.10] ([tag][1.0.10t]) - 2017-09-26

- TAG: [v1.0.10][1.0.10t]

## [1.0.9] ([tag][1.0.9t]) - 2017-09-06

- TAG: [v1.0.9][1.0.9t]

## [1.0.8] ([tag][1.0.8t]) - 2017-09-06

- TAG: [v1.0.8][1.0.8t]

## [1.0.7] ([tag][1.0.7t]) - 2017-09-06

- TAG: [v1.0.7][1.0.7t]

## [1.0.6] ([tag][1.0.6t]) - 2017-09-05

- TAG: [v1.0.6][1.0.6t]

## [1.0.5] ([tag][1.0.5t]) - 2017-03-31

- TAG: [v1.0.5][1.0.5t]

## [1.0.4] ([tag][1.0.4t]) - 2017-03-31

- TAG: [v1.0.4][1.0.4t]

## [1.0.3] ([tag][1.0.3t]) - 2017-03-31

- TAG: [v1.0.3][1.0.3t]

## [1.0.2] ([tag][1.0.2t]) - 2017-03-30

- TAG: [v1.0.2][1.0.2t]

## [1.0.1] ([tag][1.0.1t]) - 2017-03-29

- TAG: [v1.0.1][1.0.1t]

## [1.0.0] ([tag][1.0.0t]) - 2017-03-26

- TAG: [v1.0.0][1.0.0t]

## [0.1.0] ([tag][0.1.0t]) - 2017-03-25

- TAG: [v0.1.0][0.1.0t]

- Initial release

[Unreleased]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.8...HEAD
[4.1.8]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.7...v4.1.8
[4.1.8t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.8
[4.1.7]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.6...v4.1.7
[4.1.7t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.7
[4.1.6]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.5...v4.1.6
[4.1.6t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.6
[4.1.5]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.4...v4.1.5
[4.1.5t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.5
[4.1.4]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.3...v4.1.4
[4.1.4t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.4
[4.1.3]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.2...v4.1.3
[4.1.3t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.3
[4.1.2]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.1...v4.1.2
[4.1.2t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.2
[4.1.1]: https://github.com/galtzo-floss/debug_logging/compare/v4.1.0...v4.1.1
[4.1.1t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.1
[4.1.0]: https://github.com/galtzo-floss/debug_logging/compare/v4.0.5...v4.1.0
[4.1.0t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.1.0
[4.0.5]: https://github.com/galtzo-floss/debug_logging/compare/v4.0.4...v4.0.5
[4.0.5t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.0.5
[4.0.4]: https://github.com/galtzo-floss/debug_logging/compare/v4.0.3...v4.0.4
[4.0.4t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.0.4
[4.0.3]: https://github.com/galtzo-floss/debug_logging/compare/v4.0.2...v4.0.3
[4.0.3t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.0.3
[4.0.2]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v4.0.1...v4.0.2
[4.0.2t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.0.2
[4.0.1]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v4.0.0...v4.0.1
[4.0.1t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.0.1
[4.0.0]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.9...v4.0.0
[4.0.0t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v4.0.0
[3.1.9]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.8...v3.1.9
[3.1.9t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.9
[3.1.8]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.7...v3.1.8
[3.1.8t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.8
[3.1.7]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.6...v3.1.7
[3.1.7t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.7
[3.1.6]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.5...v3.1.6
[3.1.6t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.6
[3.1.5]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.4...v3.1.5
[3.1.5t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.5
[3.1.4]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.3...v3.1.4
[3.1.4t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.4
[3.1.3]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.2...v3.1.3
[3.1.3t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.3
[3.1.2]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.1...v3.1.2
[3.1.2t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.2
[3.1.1]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.1.0...v3.1.1
[3.1.1t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.1
[3.1.0]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v3.0.0...v3.1.0
[3.1.0t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.1.0
[3.0.0]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v2.0.0...v3.0.0
[3.0.0t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v3.0.0
[2.0.0]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.17...v2.0.0
[2.0.0t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v2.0.0
[1.0.17]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.16...v1.0.17
[1.0.17t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.17
[1.0.16]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.15...v1.0.16
[1.0.16t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.16
[1.0.15]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.14...v1.0.15
[1.0.15t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.15
[1.0.14]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.13...v1.0.14
[1.0.14t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.14
[1.0.13]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.12...v1.0.13
[1.0.13t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.13
[1.0.12]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.11...v1.0.12
[1.0.12t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.12
[1.0.11]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.10...v1.0.11
[1.0.11t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.11
[1.0.10]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.9...v1.0.10
[1.0.10t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.10
[1.0.9]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.8...v1.0.9
[1.0.9t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.9
[1.0.8]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.7...v1.0.8
[1.0.8t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.8
[1.0.7]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.6...v1.0.7
[1.0.7t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.7
[1.0.6]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.5...v1.0.6
[1.0.6t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.6
[1.0.5]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.4...v1.0.5
[1.0.5t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.5
[1.0.4]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.3...v1.0.4
[1.0.4t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.4
[1.0.3]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.2...v1.0.3
[1.0.3t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.3
[1.0.2]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.1...v1.0.2
[1.0.2t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.2
[1.0.1]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v1.0.0...v1.0.1
[1.0.1t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.1
[1.0.0]: https://gitlab.com/galtzo-floss/debug_logging/-/compare/v0.1.0...v1.0.0
[1.0.0t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v1.0.0
[0.1.0]: https://github.com/galtzo-floss/debug_logging/compare/f648ea6832aa85232d320b4c4acc4a84e44a83d3...v0.1.0
[0.1.0t]: https://github.com/galtzo-floss/debug_logging/releases/tag/v0.1.0
