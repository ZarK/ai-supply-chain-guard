# Ecosystem Playbooks

Use this reference when a task touches a specific package manager, lockfile, project generator, or installer. Prefer the project's existing package manager and pinned version. Do not introduce a second manager for convenience.

## Universal flow

1. Detect manifests, lockfiles, toolchain pins, workspaces, and CI install commands.
2. Use frozen or locked install modes for existing dependencies.
3. Disable dependency lifecycle scripts by default when installing or refreshing dependencies.
4. Before adding or upgrading, query registry metadata and advisory databases for exact artifact upload time and digest, full same-track version timeline (checking both candidate age and `lifespan_as_tip = t(V_next) - t(V)` rather than blindly failing whenever `V != latest_patch`), open OSV/GHSA/NVD advisories, deprecation/yanked/abandoned status, adoption signal, source repository, integrity, signatures, and provenance.
5. Apply the three-path Post-Bake Health decision rules from `SKILL.md`: on routine upgrades, select the newest candidate on the target `major.minor` track passing all five checks (either the current settled tip under Check #2(a) or a release that stood un-patched as tip for >= 5 days / >= 7 days for high-risk before routine non-security/non-regression cadence moved on under Check #2(b)) and hold/defer rather than adopting rapid-hotfixed or regression/security-superseded releases; for security advisories, assess reachability first, defer unreachable dev-only churn, or verify provenance and `v_old..v_fixed` diffs and request a dated cooldown exception (without auto-merging in unattended PR/issue workflows) rather than settling on a still-vulnerable version; for new dependencies, select the newest release passing all five Post-Bake Health checks.
6. Use native age gates, script approvals, trust policy (`trustPolicy: no-downgrade`), and provenance checks where the pinned package-manager version supports them; unpack and diff the exact artifact in a disposable directory with scripts disabled when adoption or provenance is low; prune expired cooldown-bypass entries.
7. Review lockfile diffs for unexpected transitive additions, source changes, Git/tarball URLs, script-bearing packages, and registry changes.
8. Review dependency-controlled execution and influence surfaces that are new, changed, generated, or about to run or be read, including lifecycle scripts, import/bootstrap hooks, CI commands, generated files, nested manifests, and agent/editor/tool configuration.

## JavaScript and TypeScript

Detect: `package.json`, `package-lock.json`, `npm-shrinkwrap.json`, `pnpm-lock.yaml`, `yarn.lock`, `.yarnrc.yml`, `bun.lock`, `bun.lockb`, `deno.json`, `deno.lock`, `jsr.json`.

Safe existing installs:

- npm: `npm ci --ignore-scripts`
- pnpm: `pnpm install --frozen-lockfile --ignore-scripts`
- Yarn Classic: `yarn install --frozen-lockfile --ignore-scripts`
- Yarn Berry: `YARN_ENABLE_SCRIPTS=0 yarn install --immutable --immutable-cache --check-cache`. Berry has no `--ignore-scripts`. Use `YARN_ENABLE_SCRIPTS=0` or `--mode=skip-build`. Do not rely on a missing project `enableScripts: false`.
- Bun: `bun install --frozen-lockfile --ignore-scripts`
- Deno: use checked-in `deno.lock`; avoid lockfile refresh unless intentional.

Before adding packages:

- Query npm metadata for exact artifact age, survived bake window (`lifespan_as_tip_days = t(V_next) - t(V)`), recent same-track patch churn, deprecation status, provenance, and OSV advisories before install:

```sh
# Run pipe commands with set -euo pipefail (and construct OSV JSON with jq -n --arg in scripts)
# Candidate exact age, survived bake window (lifespan_as_tip_days), 5-day churn, and newer same-track patches
npm view "<pkg>" time dist-tags --json | jq -e --arg cand "<version>" '
  def parse_ts: sub("\\.[0-9]+"; "") | sub("\\+00:00$"; "Z") | fromdateiso8601;
  def semver:
    [capture("^(?<maj>[0-9]+)\\.(?<min>[0-9]+)\\.(?<pat>[0-9]+)(?:\\+[0-9A-Za-z.-]+)?$")]
    | first
    | if . == null then null else {maj: (.maj|tonumber), min: (.min|tonumber), pat: (.pat|tonumber)} end;
  ($cand | semver // error("unsupported candidate version: \($cand)")) as $c |
  ([ (.time // error("missing time metadata")) | to_entries[]
     | (.key | semver) as $v
     | select($v != null and $v.maj == $c.maj and $v.min == $c.min)
     | {version: .key, pat: $v.pat, published: .value, ts: (.value | if type == "string" then parse_ts else error("missing timestamp for \(.key)") end)}
   ] | sort_by(.pat)) as $track |
  ($track | map(select(.version == $cand)) | first // error("candidate not found")) as $self |
  ($track | map(select(.pat > $c.pat))) as $newer |
  (if ($newer | length) > 0 then ($newer | min_by(.ts)) else null end) as $next |
  {
    dist_tags: ."dist-tags",
    candidate: $cand,
    published: $self.published,
    age_days: (((now - $self.ts) / 86400 * 100 | floor) / 100),
    is_track_tip: ($newer | length == 0),
    next_patch: ($next.version // null),
    lifespan_as_tip_days: (if $next then ((($next.ts - $self.ts) / 86400 * 100 | floor) / 100) else null end),
    recent_track_patches_5d: ($track | map(select((now - .ts) < 432000)) | map(.version)),
    newer_patches: ($newer | map({version, published, age_days: (((now - .ts) / 86400 * 100 | floor) / 100)}))
  }
'

# Exact candidate deprecation status, tarball, integrity, attestations, repository, maintainers, and lifecycle scripts
npm view "<pkg>@<version>" deprecated dist.tarball dist.integrity dist.attestations repository maintainers scripts --json

# Registry provenance attestations (URL-encode '/' as '%2F' for scoped packages)
curl -fsSL --proto '=https' --proto-redir '=https' -- "https://registry.npmjs.org/-/npm/v1/attestations/<pkg>@<version>"

# OSV advisory query for the exact candidate version (in scripts, build JSON with jq -n --arg)
curl -fsSL --proto '=https' --proto-redir '=https' -X POST -H 'Content-Type: application/json' \
  -d '{"package":{"ecosystem":"npm","name":"<pkg>"},"version":"<version>"}' \
  -- https://api.osv.dev/v1/query

# Adoption-adjusted artifact download and SHA-512 verification in a disposable directory (zero script execution)
tmp="$(mktemp -d)" && (
  set -euo pipefail
  tarball_url="$(npm view "<pkg>@<version>" dist.tarball)"
  expected_integrity="$(npm view "<pkg>@<version>" dist.integrity)"
  case "$tarball_url" in https://*) ;; *) echo "Unexpected tarball URL" >&2; exit 1 ;; esac
  case "$expected_integrity" in sha512-*) ;; *) echo "Unexpected integrity format" >&2; exit 1 ;; esac
  curl -fsSL --proto '=https' --proto-redir '=https' -o "$tmp/pkg.tgz" -- "$tarball_url"
  actual_integrity="sha512-$(openssl dgst -sha512 -binary "$tmp/pkg.tgz" | openssl base64 -A)"
  test "$actual_integrity" = "$expected_integrity" || { echo "Integrity mismatch" >&2; exit 1; }
  # Inspect archive entries for unexpected symlinks, hardlinks, special files, or traversal paths before unpacking
  tar -tvzf "$tmp/pkg.tgz"
  printf 'Verified archive at: %s/pkg.tgz\n' "$tmp"
)

# Only after reviewing the archive listing above, unpack and diff with --no-dereference:
# mkdir -p "$tmp/unpacked" && tar -xzf "$tmp/pkg.tgz" -C "$tmp/unpacked"
# diff -ru --no-dereference "$prev_unpacked" "$tmp/unpacked"
```

- Interpret the npm timeline output under `SKILL.md` Checks #1 and #2: require `age_days >= 7` (`>= 14` for high-risk). The candidate passes Check #2 if either `is_track_tip == true` with no 5-day multi-patch hotfix churn in `recent_track_patches_5d`, or `lifespan_as_tip_days >= 5` (`>= 7` for high-risk), no patch in `newer_patches` already clears all five Post-Bake Health checks, and OSV/GHSA/NVD plus `V..tip` changelogs and source/commit diffs confirm the newer still-baking patches are routine maintenance rather than a security or consumer-affecting regression fix.
- Install exact versions only, for example `npm install --save-exact --ignore-scripts <pkg>@<version>`.
- Use native package-age gates where available: npm `min-release-age` (CLI 11.10.0+), pnpm `minimumReleaseAge`, Yarn `npmMinimalAgeGate`, Bun `minimumReleaseAge`, and Deno `minimumDependencyAge` / `--minimum-dependency-age`.
- Use native script approval where available: npm 12+ `allowScripts` / `npm approve-scripts`, pnpm `approve-builds` / `allowBuilds`, Deno `approve-scripts`, Yarn `enableScripts: false` plus per-package `dependenciesMeta`, and Bun `trustedDependencies` after review. On npm 12+, also review `allow-git` and `allow-remote`. Do not set them to `all` to make CI pass.
- Run provenance/signature checks where supported, such as `npm audit signatures`, but treat valid provenance as identity evidence rather than a safety verdict.
- Treat `npx`, `npm create`, `pnpm dlx`, `yarn dlx`, `bunx`, `deno run`, and generator templates as code execution. Pin exact package versions or immutable URLs before use.
- Inspect `scripts`, `bin`, entry points, loaders, package-manager plugins, framework auto-discovery metadata, `optionalDependencies`, `peerDependenciesMeta`, lifecycle hooks, and native binary download paths.
- Watch lockfiles for registry host changes, tarball URL changes, integrity changes without version changes, provenance subject changes, source/digest reference changes, retargeted Git tags, and newly introduced Git dependencies.
- Before install, look up provenance or attestations from the registry when published (`npm view` provenance fields, registry attestation APIs). "Expected" means the attestation repository and workflow match the registry metadata repository. Absent provenance raises review depth. Downgraded provenance blocks until the user approves.
- If you invented a package name, confirm it is the canonical package before install. Prefer names the codebase already uses.

## Python

Detect: `pyproject.toml`, `requirements*.txt`, `constraints*.txt`, `poetry.lock`, `uv.lock`, `Pipfile.lock`, `environment.yml`, `conda-lock.yml`, `hatch.toml`.

Safe existing installs:

- uv: `uv sync --locked` or `uv sync --frozen`
- pip for unreviewed trees: `pip install --only-binary=:all: --require-hashes -r requirements.txt`. `--require-hashes` alone still executes a correctly hashed sdist build backend.
- pip 26.1+ with upload-time metadata: add `--uploaded-prior-to=P7D` or `P14D` for high-risk surfaces.
- pip without hashes: install only in isolated environments and prefer adding hashes before broad changes.
- Poetry for unreviewed trees: `POETRY_INSTALLER_ONLY_BINARY=:all: poetry sync`. `poetry sync` without only-binary can execute an sdist build backend even when the lock is hashed.
- Pipenv for unreviewed trees: `PIP_ONLY_BINARY=:all: pipenv sync`. Same sdist-build caveat as pip. Prefer `pipenv sync` over `pipenv install` for existing locks.
- rye: unmaintained, no security updates. Flag it and recommend uv.
- Conda: use locked environment files where available; avoid unconstrained solves in privileged environments.

Before adding packages:

- Query PyPI JSON metadata for per-file `upload_time_iso_8601` (exact artifact age), same-track survived bake window (`release_lifespan_as_tip_days` and per-file `file_lifespan_as_tip_days`, measuring `t(V_next) - t(V)`), recent 5-day patch churn, file hashes, `yanked` status, PEP 740 provenance when published, and OSV advisories. A later wheel on an old version is a new artifact:

```sh
# Run curl|jq pipelines with set -euo pipefail (and construct OSV JSON with jq -n --arg in scripts)
# Exact per-file age, release/file lifespan_as_tip_days, yanked status, and SHA-256 digests
# Handles X.Y, X.Y.Z, 4-part X.Y.Z.W, and .postN (including .post0) tracks; surfaces other same-minor or epoch strings in unparsed_same_minor
curl -fsSL --proto '=https' --proto-redir '=https' -- "https://pypi.org/pypi/<pkg>/json" | jq -e --arg cand "<version>" '
  def parse_ts: sub("\\.[0-9]+"; "") | sub("\\+00:00$"; "Z") | fromdateiso8601;
  def ver:
    [capture("^(?<maj>[0-9]+)\\.(?<min>[0-9]+)(?:\\.(?<pat>[0-9]+))?(?:\\.(?<ext>[0-9]+))?(?:\\.post(?<post>[0-9]+))?$")]
    | first
    | if . == null then null
      else {maj: (.maj|tonumber), min: (.min|tonumber), ord: [((.pat // "0")|tonumber), ((.ext // "0")|tonumber), (if .post == null then -1 else (.post|tonumber) end)]}
      end;
  ($cand | ver // error("unsupported candidate version: \($cand)")) as $c |
  [ (.releases // error("missing releases metadata")) | to_entries[] | select((.value | length) > 0) ] as $nonempty |
  ([ $nonempty[]
     | (.key | ver) as $v
     | select($v != null and $v.maj == $c.maj and $v.min == $c.min)
     | {
         version: .key,
         ord: $v.ord,
         first_ts: (.value | map(.upload_time_iso_8601 | parse_ts) | min),
         latest_ts: (.value | map(.upload_time_iso_8601 | parse_ts) | max),
         any_yanked: (.value | any(.yanked)),
         raw_files: .value
       }
   ] | sort_by(.ord)) as $track |
  [ $nonempty[]
    | select((.key | ver) == null)
    | (.key | [capture("^(?:(?<epoch>[0-9]+)!)?(?<maj>[0-9]+)\\.(?<min>[0-9]+)(?:[^0-9]|$)")] | first) as $m
    | select($m != null and ($m.epoch != null or (($m.maj|tonumber) == $c.maj and ($m.min|tonumber) == $c.min)))
    | select((.key | test("^[0-9]+\\.[0-9]+(?:\\.[0-9]+)*(?:(?:a|b|rc)[0-9]+|\\.dev[0-9]+|(?:a|b|rc)[0-9]+\\.dev[0-9]+)$")) | not)
    | .key
  ] as $unparsed |
  ($track | map(select(.version == $cand)) | first // error("candidate not found or has no files")) as $self |
  ($track | map(select(.ord > $c.ord))) as $newer |
  (if ($newer | length) > 0 then ($newer | min_by(.first_ts)) else null end) as $next |
  {
    latest: .info.version,
    latest_yanked: .info.yanked,
    candidate: $cand,
    candidate_any_yanked: $self.any_yanked,
    is_track_tip: (($newer | length == 0) and ($unparsed | length == 0)),
    next_patch: ($next.version // null),
    release_lifespan_as_tip_days: (if $next then ((($next.first_ts - $self.first_ts) / 86400 * 100 | floor) / 100) else null end),
    recent_track_patches_5d: ($track | map(select((now - .first_ts) < 432000)) | map(.version)),
    unparsed_same_minor: $unparsed,
    files: ($self.raw_files | map(
      (.upload_time_iso_8601 | parse_ts) as $fts |
      {
        filename,
        upload_time_iso_8601,
        file_age_days: (((now - $fts) / 86400 * 100 | floor) / 100),
        file_lifespan_as_tip_days: (if $next then ((($next.first_ts - $fts) / 86400 * 100 | floor) / 100) else null end),
        yanked,
        yanked_reason,
        sha256: .digests.sha256
      }
    )),
    newer_patches: ($newer | map({
      version,
      any_yanked,
      first_upload_age_days: (((now - .first_ts) / 86400 * 100 | floor) / 100),
      newest_file_age_days: (((now - .latest_ts) / 86400 * 100 | floor) / 100)
    }))
  }
'

# PEP 740 provenance attestation for a specific file (when published)
curl -fsSL --proto '=https' --proto-redir '=https' -- "https://pypi.org/integrity/<pkg>/<version>/<filename>/provenance"

# OSV advisory query for the exact candidate version
curl -fsSL --proto '=https' --proto-redir '=https' -X POST -H 'Content-Type: application/json' \
  -d '{"package":{"ecosystem":"PyPI","name":"<pkg>"},"version":"<version>"}' \
  -- https://api.osv.dev/v1/query
```

- Interpret the PyPI output under `SKILL.md` Checks #1–#3: verify the exact selected wheel/sdist has `file_age_days >= 7` (`>= 14` for high-risk) and `yanked == false`, and inspect any entries in `unparsed_same_minor`. The candidate passes Check #2 if either `is_track_tip == true` (requiring empty `newer_patches` and empty `unparsed_same_minor`) with no 5-day multi-patch hotfix churn in `recent_track_patches_5d`, or the selected file has `file_lifespan_as_tip_days >= 5` (`>= 7` for high-risk) alongside `unparsed_same_minor == []`, no patch in `newer_patches` already clears all five Post-Bake Health checks, and OSV/GHSA/NVD plus `V..tip` changelogs and source/commit diffs confirm the newer still-baking patches are routine maintenance rather than a security or consumer-affecting regression fix.
- For low-adoption or unprovenanced Python packages, download the exact wheel (`pip download --no-deps --only-binary=:all: <pkg>==<version>`) into a disposable directory, verify its SHA-256 against PyPI metadata, inspect archive listings (`unzip -Z`) for symlinks or special files, unpack without running build backends, and diff with `--no-dereference` against the previously locked wheel or upstream tag.
- Pin exact versions with `==` in requirements or exact lock entries.
- Use uv `exclude-newer` / `exclude-newer-package` where appropriate, and map private indexes explicitly to reduce dependency-confusion risk.
- Avoid `setup.py` execution paths, arbitrary build backends, and source builds until reviewed. For unreviewed trees, require wheels only (`--only-binary=:all:` or the poetry/pipenv equivalent).
- Review entry points, plugins, import-time side effects, generated code hooks, startup modules, direct URLs, VCS refs, wheel/sdist changes, and index/source mapping changes.
- Prefer PyPI Trusted Publishers and digital attestations for publishing, but still verify the expected workflow identity and source path.
- Treat `pipx`, `uvx`, `python -m pip`, `poetry run`, and project scaffolding tools as code execution.

## Go

Detect: `go.mod`, `go.sum`, `go.work`, `vendor/`.

Safe existing installs:

- Prefer `go mod download` or normal test/build commands without changing `go.mod` or `go.sum`.
- Use `go mod verify` after dependency changes.
- Avoid broad `go get -u` or toolchain-wide updates.

Before adding modules:

- Pin semantic import versions explicitly, for example `go get example.com/module@v1.2.3`.
- Verify module path ownership, proxy/checksum behavior, `go.sum` changes, `replace` directives, repository tags, and resolved commits.
- Review `init` functions, blank imports, code generators, plugin registration, and build/test commands that can execute dependency code.
- Be cautious with private module configuration, `GONOSUMDB`, `GONOPROXY`, and `GOPRIVATE`; do not disable public checksum verification for public modules.

## Rust

Detect: `Cargo.toml`, `Cargo.lock`, `.cargo/config.toml`.

Safe existing installs:

- Prefer `cargo fetch --locked`, `cargo build --locked`, `cargo test --locked`.
- Avoid `cargo update` unless updating dependencies intentionally.

Before adding crates:

- Query crates.io metadata for exact artifact age (`created_at`), same-track survived bake window (`lifespan_as_tip_days = t(V_next) - t(V)`), recent 5-day patch churn, `yanked` status, `recent_downloads`, repository, owners, checksums, and OSV advisories:

```sh
# Run curl|jq pipelines with set -euo pipefail (and construct OSV JSON with jq -n --arg in scripts)
# Candidate exact age, survived bake window (lifespan_as_tip_days), yanked status, checksum, and adoption signal (include a descriptive User-Agent)
curl -fsSL --proto '=https' --proto-redir '=https' -A "supply-chain-review" -- "https://crates.io/api/v1/crates/<crate>" | jq -e --arg cand "<version>" '
  def parse_ts: sub("\\.[0-9]+"; "") | sub("\\+00:00$"; "Z") | fromdateiso8601;
  def semver:
    [capture("^(?<maj>[0-9]+)\\.(?<min>[0-9]+)\\.(?<pat>[0-9]+)(?:\\+[0-9A-Za-z.-]+)?$")]
    | first
    | if . == null then null else {maj: (.maj|tonumber), min: (.min|tonumber), pat: (.pat|tonumber)} end;
  ($cand | semver // error("unsupported candidate version: \($cand)")) as $c |
  ([ (.versions // error("missing versions metadata"))[]
     | (.num | semver) as $v
     | select($v != null and $v.maj == $c.maj and $v.min == $c.min)
     | {num, pat: $v.pat, created_at, ts: (.created_at | parse_ts), yanked, checksum, published_by: .published_by.login}
   ] | sort_by(.pat)) as $track |
  ($track | map(select(.num == $cand)) | first // error("candidate not found")) as $self |
  ($track | map(select(.pat > $c.pat))) as $newer |
  (if ($newer | length) > 0 then ($newer | min_by(.ts)) else null end) as $next |
  {
    crate: .crate.id,
    max_stable_version: .crate.max_stable_version,
    newest_version: .crate.newest_version,
    recent_downloads: .crate.recent_downloads,
    repository: .crate.repository,
    candidate: $cand,
    created_at: $self.created_at,
    age_days: (((now - $self.ts) / 86400 * 100 | floor) / 100),
    yanked: $self.yanked,
    checksum: $self.checksum,
    published_by: $self.published_by,
    is_track_tip: ($newer | length == 0),
    next_patch: ($next.num // null),
    lifespan_as_tip_days: (if $next then ((($next.ts - $self.ts) / 86400 * 100 | floor) / 100) else null end),
    recent_track_patches_5d: ($track | map(select((now - .ts) < 432000)) | map(.num)),
    newer_patches: ($newer | map({num, created_at, yanked, age_days: (((now - .ts) / 86400 * 100 | floor) / 100)}))
  }
'

# OSV advisory query for the exact candidate version
curl -fsSL --proto '=https' --proto-redir '=https' -X POST -H 'Content-Type: application/json' \
  -d '{"package":{"ecosystem":"crates.io","name":"<crate>"},"version":"<version>"}' \
  -- https://api.osv.dev/v1/query
```

- Interpret the crates.io output under `SKILL.md` Checks #1–#3: require `age_days >= 7` (`>= 14` for high-risk, including crates with `build.rs`, proc macros, or native links) and `yanked == false`. The candidate passes Check #2 if either `is_track_tip == true` with no 5-day multi-patch hotfix churn in `recent_track_patches_5d`, or `lifespan_as_tip_days >= 5` (`>= 7` for high-risk), no patch in `newer_patches` already clears all five Post-Bake Health checks, and OSV/GHSA/NVD plus `V..tip` changelogs and source/commit diffs confirm the newer still-baking patches are routine maintenance rather than a security or consumer-affecting regression fix.
- For low-adoption crates or crates with `build.rs` or proc macros, fetch the `.crate` archive into a disposable directory, verify its SHA-256 checksum against crates.io metadata, inspect archive entries (`tar -tvzf`) for unexpected symlinks or special files, unpack it without running Cargo builds, and diff with `--no-dereference` against the previously locked crate or upstream tag.
- Pin exact versions where risk is high and inspect feature expansion, source changes, checksums, and Git dependencies.
- Treat `build.rs`, proc macros, native linking, and downloaded binaries as high risk.
- Use `cargo vet` or `cargo crev` where the project already uses them.

## JVM: Maven and Gradle

Detect: `pom.xml`, `mvnw`, `.mvn/`, `build.gradle`, `build.gradle.kts`, `settings.gradle`, `gradle.lockfile`, `gradle/verification-metadata.xml`, `gradle/wrapper/gradle-wrapper.properties`.

Safe existing installs:

- Maven: prefer pinned plugin versions, repository governance, checksum fail-closed policy, and Maven Enforcer rules such as `banDynamicVersions`.
- Gradle: use dependency locking and dependency verification metadata for application builds. Write locks with `./gradlew dependencies --write-locks`. In a multi-project build, run that task per subproject. `./gradlew --write-locks` with no task writes nothing and exits 0.
- Do not update wrappers, plugins, or dependency ranges casually.

Before adding dependencies:

- Pin exact `group:artifact:version`; avoid dynamic versions such as `+`, `latest.release`, version ranges, and changing plugin portals without review.
- Review repositories in build files; avoid adding broad public mirrors or untrusted custom repositories.
- Treat Gradle plugins, Maven plugins, annotation processors, service loaders, framework auto-configuration, and generated-code hooks as executable code.

## .NET

Detect: `.csproj`, `.fsproj`, `.vbproj`, `Directory.Packages.props`, `packages.lock.json`, `NuGet.config`, `paket.dependencies`, `paket.lock`.

Safe existing installs:

- `dotnet restore --locked-mode` when lockfiles are present.
- Keep central package management versions exact.

Before adding packages:

- Pin exact versions and trusted package sources.
- Use Package Source Mapping when multiple feeds are configured.
- Review `NuGet.config` for unexpected feeds or embedded credentials.
- Treat analyzers, source generators, MSBuild targets, assembly/module initializers, startup hooks, and native assets as executable code.

## Ruby

Detect: `Gemfile`, `Gemfile.lock`, `.ruby-version`, `.tool-versions`.

Safe existing installs:

- `bundle config set --local deployment true`, `bundle config set --local frozen true`, then `bundle install`.
- Avoid `bundle update` unless intentionally updating.

Before adding gems:

- Pin exact versions when risk is high, check release age, source, authors, and native extensions.
- Review `post_install` hooks, Railties, initializers, plugins, generators, and gems that alter build, deployment, or framework startup behavior.

## PHP

Detect: `composer.json`, `composer.lock`.

Safe existing installs:

- `composer install --no-scripts --no-plugins` for first-pass dependency restoration.
- Run required trusted scripts/plugins only after review.
- Use `composer audit` and Composer policy/security blocking where available.

Before adding packages:

- Pin versions, review Packagist metadata, repository URLs, abandoned status, plugins, autoload changes, branch aliases, VCS/path repositories, and whether old tags or source references were retargeted.
- Before trusting a registry version that resolves through a Git tag, verify the tag commit is on the expected publisher repository, matches the expected tree, and was not retargeted to a fork.
- Treat Composer plugins, scripts, `autoload.files`, framework package discovery, service providers, and generated autoloaders as code execution. `--no-scripts --no-plugins` does not prevent code from running later when `vendor/autoload.php`, a framework, a test runner, or a CLI loads the dependency graph.

## CI actions, reusable workflows, and release automation

Detect: `.github/workflows/`, GitLab CI config, CircleCI config, Buildkite pipelines, reusable workflow references, third-party CI actions, release scripts, cache steps, artifact download/upload steps.

Safe defaults:

- Pin third-party actions and reusable workflows to immutable commit SHAs where the platform supports it. Verify tag-to-SHA resolution, default-branch ancestry, release timeline stability (exact release/asset age, survived bake window before routine follow-up releases, and absence of rapid hotfix churn), and exact tree diffs before updating a pinned action:

```sh
# Check release timeline, survived bake window, hotfix churn, and asset upload timestamps
gh api "repos/<owner>/<repo>/releases?per_page=10" \
  --jq '.[] | {tag_name, published_at, prerelease, draft, assets: [.assets[] | {name, updated_at, digest}]}'

# Resolve tag ref to its exact commit SHA (dereference annotated tags when object.type == "tag")
gh api "repos/<owner>/<repo>/git/ref/tags/<tag>" --jq '{ref, type: .object.type, sha: .object.sha}'
gh api "repos/<owner>/<repo>/git/tags/<annotated_tag_sha>" --jq '{tag, object: .object, verification}'

# Confirm <new_sha> is an ancestor of the repository's default branch (status must be "behind" or "identical" with ahead_by == 0)
default_branch="$(gh api "repos/<owner>/<repo>" --jq '.default_branch')"
gh api "repos/<owner>/<repo>/compare/${default_branch}...<new_sha>" \
  --jq '{status, ahead_by, behind_by}'

# Inspect the exact file diff from the currently pinned SHA to the candidate SHA
gh api "repos/<owner>/<repo>/compare/<old_sha>...<new_sha>" \
  --jq '{status, ahead_by, behind_by, files: [.files[] | {filename, status, additions, deletions}]}'
```

- Treat tag and branch references as mutable dependency versions.
- Treat new or modified CI `run` blocks as executable dependency code, especially in jobs with write tokens, secrets, OIDC, cache/artifact writes, publish steps, or deploy permissions.
- Avoid privileged triggers (`pull_request_target`, `workflow_run`, `issue_comment`, `pull_request_review`, untrusted `repository_dispatch`) for workflows that check out, install, build, cache, or run untrusted code.
- Never interpolate untrusted `github.event.*` or `github.head_ref` into a `run:` script. Pass the value through `env:` and quote it.
- Treat artifacts and metadata from a `workflow_run` triggering run as untrusted. Do not execute or interpolate them.
- Do not let untrusted pull request jobs write caches or artifacts that privileged release/deploy jobs later restore.
- Prefer clean release installs from reviewed lockfiles over restored mutable caches.
- Use OIDC/trusted publishing with protected environments and tightly scoped publish jobs, but do not treat valid provenance as proof the workflow was safe.

## IDE extensions, MCP servers, and AI-agent tooling

Detect: `.vscode/extensions.json`, `.vscode/settings.json`, Open VSX/VSIX manifests, JetBrains plugin config, browser extensions used for development, `.mcp.json`, `mcp.json`, `claude_desktop_config.json`, `.claude/`, `.cursor/`, `.windsurf/`, `.gitmodules`, `.devcontainer/`, `.envrc`, `mise.toml`, agent tool manifests, and local tool permission files.

Safe defaults:

- Treat extensions, MCP servers, and agent tools as executable dependencies with access to source files, shells, networks, credentials, or editors.
- Pin versions or immutable releases where supported.
- Review extension dependencies, extension packs, activation events, bundled JavaScript, hidden Unicode, native binaries, marketplace publisher changes, project instruction files, hook configs, and external configuration URLs.
- Review tool permissions for shell execution, filesystem access, network access, environment-variable access, and credential-store access.

## Models, datasets, and CDN scripts

Treat model and dataset pulls as code execution:

- Pin an immutable revision or digest. Do not follow a floating `main` or `latest` revision.
- Prefer safetensors over pickle-format weights. Pickle executes code on load.
- Do not set `trust_remote_code=True` without review. That flag runs repository code.
- Apply the same age and source-trust checks to the hub account as to a package publisher.

Treat third-party CDN `<script>` and stylesheet tags as remotely mutable executable code:

- Pin the URL to a version or content digest.
- Require Subresource Integrity (`integrity`) and `crossorigin`, or vendor the file into the repository.
- Treat a CDN domain-ownership change as a trust event.

## Git submodules, devcontainers, and activation hooks

Detect: `.gitmodules`, `.git/modules/`, `.devcontainer/`, `.devcontainer.json`, `devcontainer.json`, `.envrc`, `mise.toml`, `.mise.toml`, direnv and asdf/mise hook files.

- A submodule entry plus a build or test step imports arbitrary code with no package manifest. Pin the submodule to an immutable commit. Review it like a Git dependency.
- `postCreateCommand`, `postStartCommand`, and third-party devcontainer features run code, often as root, when the container is created or reopened. Review the definition before using a container for isolation.
- `.envrc`, mise, and similar activation hooks run on directory entry. Do not enter an untrusted clone with those hooks enabled.

## Runtime and framework advisories

When an advisory targets a language runtime, stdlib, or bundled extension:

- Check the exact runtime version and whether the extension or module is enabled.
- Audit the affected API surface in application code.
- Prefer OS or container package pins and vendor fixed versions.
- Disable unused extensions or modules.

When the advisory is a vendor framework or application security release:

- Identify affected major lines, exact fixed versions, and reachability/blast radius.
- Review application-config impact such as auth, middleware, and defaults.
- Defer unreachable or low-risk dev-only churn until a clean patched candidate clears Exact Artifact Age and Survived Bake Window / Track Stability; for reachable risk with no age-compliant clean fix, use the dated cooldown-exception path in `SKILL.md` with provenance/diff review and user or verified maintainer approval.
- Do not run a package-malware indicator hunt as the primary response.

## Containers and OS packages

Detect: `Dockerfile`, `Containerfile`, `docker-compose.yml`, Helm charts, Kustomize, `apk`, `apt`, `dnf`, `brew`, `choco`, `winget`, `scoop`, `nix`, `vcpkg`, `install.sh`.

Safe existing installs:

- Pin base images by digest where practical.
- Avoid `curl | sh`, `latest` tags, broad OS upgrades, and unverified binary downloads.
- Review added repositories, signing keys, install scripts, and downloaded archives.

Before adding images or system packages:

- Verify publisher, digest, signature/attestation where available, and release age.
- Treat package-manager repository additions and GPG key imports as trust-boundary changes.
