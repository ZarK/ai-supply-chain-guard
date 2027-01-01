# Tooling

Use this reference when the user asks what tools to run or install. Tools are optional layers; do not make any single provider mandatory.

## Install-time guards

Install-time guards sit between package-manager commands and registries to block known malicious packages and, in some cases, packages that are too new.

- Treat install-time blocking and package-age enforcement as design patterns, not as a recommendation for one provider.
- Options may include open-source registry proxies, hosted package intelligence platforms, endpoint controls, package-manager plugins, or organization-managed artifact repositories.
- Keep this skill's 7-day/14-day package-age policy at the agent decision layer unless the user explicitly chooses otherwise.
- Prefer pinned releases and reviewed installers in high-security environments. Do not pipe remote installer scripts into a shell without explicit approval.
- If naming a specific tool, explain why it fits the user's constraints and mention neutral alternatives when practical.

## Vulnerability and malware scanning

Use more than one data source when the risk justifies it:

- OSV-Scanner for lockfile and SBOM vulnerability scanning against OSV data.
- Platform-native dependency review, vulnerability alerts, and malware alerts where available.
- Registry-native audit tools such as `npm audit`, `npm audit signatures`, `pnpm audit`, `yarn npm audit`, `deno audit`, `pip-audit`, `cargo audit`, `cargo vet`, `bundle audit`, `composer audit`, `dotnet list package --vulnerable`, and ecosystem equivalents.
- Additional package intelligence tools when already available to the user.

Treat scanner output as input to review, not an automatic fix instruction. Do not run broad update commands just because a scanner reports a vulnerability.

## First-party trust and provenance checks

Query provenance before install when the registry publishes it. After install, use the verify command on the installed tree.

- npm: before install, `npm view <pkg>@<version> dist.integrity dist.tarball --json` and inspect attestations when present. After install, `npm audit signatures`.
- PyPI: before install, read the JSON API `files[]` entry for the selected wheel or sdist (`upload_time_iso_8601`, `digests`, provenance when present). Prefer Trusted Publishers and digital attestations for publishing.
- crates.io / Cargo: compare the lockfile checksum with the registry record for that exact version.
- Go: rely on the public checksum database for public modules. Do not set `GONOSUMDB` for them.
- Maven / Gradle: fetch published checksums or verification metadata for the exact coordinates before resolving a new version.
- GitHub artifacts: verify consumed attestations with `gh attestation verify` and inspect signer repository/workflow, ref, environment, and artifact digest against policy.
- JSR/Deno: prefer provenance-capable publishing and `deno audit` where applicable.
- Composer: use Composer's security blocking / policy configuration where available, in addition to `composer audit`.

"Expected" identity is the repository and workflow in the registry metadata, cross-checked against the project's documented source. Absent provenance raises review depth. Downgraded provenance blocks the change until the user approves it.

Valid provenance is not proof that the code is benign. It only tells you where and how the artifact claims to have been built.

## CI workflow scanners

- Use `zizmor` or an equivalent GitHub Actions security scanner to detect unsafe `pull_request_target`, template injection, excessive permissions, credential persistence, and confusable references.
- Use `actionlint` or an equivalent workflow linter for syntax and common workflow mistakes.
- Treat scanner output as review input, not an automatic fix instruction.

## Dependency-bot grouping and cooldown alignment

- Run routine dependency updates on a weekly schedule with a bounded open PR cap (for example `open-pull-requests-limit: 5`) so reviewers can inspect lockfile and provenance diffs carefully instead of rubber-stamping daily churn.
- Configure dependency-bot cooldowns to match the repository's risk-tiered package-age policy (`default-days: 7` when lifecycle scripts are disabled and 14 days is enforced in CI/review on high-risk packages, or `14` days globally / for GitHub Actions, auth, crypto, runtime, or build-tooling surfaces paired with `SKILL.md` Check #2(b) survived-bake evaluation so fast-moving upstreams do not livelock). Exempt only verified internal first-party scopes where rapid internal propagation is required; never exempt public third-party packages globally.
- Group routine `minor` and `patch` updates by ecosystem or risk tier (for example separating dev/lint tooling from production runtime dependencies) while keeping `major` bumps as isolated PRs for breaking-change and provenance review.
- Do not let automated update bots bypass `min-release-age`, `minimumReleaseAge`, `npmMinimalAgeGate`, `minimumDependencyAge`, `exclude-newer`, `--uploaded-prior-to`, or equivalent gates unless the PR is an approved, dated security-fix exception.
- Pair automated lockfile PRs with a CI post-bake health check covering exact artifact age, survived bake window and track stability (newest qualifying same-track patch: current settled tip with no 5-day multi-patch hotfix churn, or stood un-patched as tip for >= 5 full days / >= 7 full days for high-risk before routine non-security/non-regression cadence moved on), zero open OSV/GHSA/NVD advisories and non-deprecated/non-yanked status, provenance continuity without trust downgrade, and pruning of expired cooldown-bypass entries.
- Keep bot PRs small enough for meaningful lockfile and provenance review, and do not auto-merge PRs that introduce a cooldown exception.

## Project health signals

Use health and provenance signals to prioritize review:

- OpenSSF Scorecard for repository security posture signals.
- Maintainer and publisher history.
- Release cadence and recent ownership changes.
- Signed tags, signed commits, attestations, and trusted publishing.
- SBOMs and package provenance when provided by the project.

Low scores or missing signals are not proof of compromise, but they increase review depth.

## SBOM and artifact inspection

When asked for release or deployment hardening:

- Generate SBOMs with tools such as Syft, CycloneDX generators, package-manager-native export commands, or platform-native SBOM export.
- Scan containers and filesystems with tools such as Trivy, Grype, or equivalent scanners already used by the project.
- Compare SBOMs across releases to detect unexpected dependency additions.

## Running tools safely

- Prefer tools already pinned in the repo.
- If installing a scanner, apply this skill's dependency intake checklist to the scanner itself.
- Run scanners in isolated environments when they must inspect untrusted code.
- Preserve raw outputs for incident response, but avoid committing noisy reports unless the user asked for artifacts.
