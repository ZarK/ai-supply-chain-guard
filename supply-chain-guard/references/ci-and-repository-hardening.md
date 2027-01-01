# CI and Repository Hardening

Use this reference when asked to harden a repository, CI pipeline, release workflow, or organization settings.

## Repository controls

- Require pull requests before merge and protect default and release branches. Review every repository write path, including email-based creation and patch submission, for required reviews, CI triggers, and network restrictions. Verify coverage against current platform documentation and settings; sender authentication does not establish credential ownership, and HTTP/SSH restrictions may not cover other paths.
- Require status checks that include tests, dependency review, secret scanning or equivalent, and relevant code scanning.
- Require review from code owners for dependency manifests, lockfiles, CI workflows, release scripts, package-manager config, and infrastructure credentials.
- Require signed commits or verified branch rules where practical.
- Prevent force pushes and branch deletion on protected branches.
- Restrict who can edit workflows, environments, deploy keys, webhooks, package settings, and release jobs.
- Use security policies and private vulnerability reporting channels for public projects.

## Dependency controls

- Enable dependency inventory, vulnerability alerts, malware alerts where available, and dependency review for pull requests.
- Require dependency review as a PR gate for manifests, lockfiles, CI workflow files, reusable workflow references, third-party actions, container build definitions, and package-manager config.
- Require lockfile changes to be included with manifest changes.
- Block dependency changes that introduce unpinned versions, mutable URLs, untrusted registries, mutable CI action refs, reusable workflow refs, lifecycle scripts, generated executable files, agent/editor tool config, or bootstrap hooks without review.
- Configure automated dependency bots on a weekly schedule with bounded open PR limits, grouped `minor` and `patch` routine updates, isolated `major` bumps, and risk-tiered cooldowns aligned to the repository age gate: projects enforcing disabled lifecycle scripts (`ignore-scripts=true` and `strictDepBuilds: true` or equivalents) can set a `7`-day mechanical floor (`cooldown.default-days: 7`) while enforcing `14` days in CI/review on high-risk packages (`allowBuilds`, native binaries, runtimes, build/packaging/CI/auth/crypto/networking tooling) and `14` days on `github-actions`, or keep a uniform `14`-day floor paired with `SKILL.md` Check #2(b) survived-bake evaluation so fast-moving active upstreams do not livelock (exclude only verified internal scopes).
- Pair dependency and lockfile PRs with an automated CI post-bake health check verifying exact artifact age, survived bake window and track stability (always selecting the newest qualifying same-track patch: either the current settled tip with no 5-day multi-patch hotfix churn, or a release that stood un-patched as tip for >= 5 full days / >= 7 full days for high-risk before routine non-security/non-regression cadence moved on), zero open OSV/GHSA/NVD advisories and non-deprecated/non-yanked status, provenance continuity with no trust downgrade, and removal of expired cooldown exceptions.
- Do not auto-merge unattended dependency or security-update PRs that require a cooldown exception; publish the corroborated advisory, reachability assessment, provenance check, and `v_old..v_fixed` diff for explicit maintainer approval.

## Secret controls

- Enable secret scanning and push protection where available.
- Add custom secret patterns for internal tokens, private registries, package publish tokens, deployment keys, cloud account formats, and tokens embedded in addresses. Verify scanner coverage for current and legacy formats and self-hosted domains; record unknown coverage.
- Do not expose secrets to untrusted pull request workflows.
- Prefer short-lived OIDC credentials over long-lived cloud keys, registry tokens, and deploy keys.
- Keep publish tokens separate from install tokens and give them the smallest possible scope.
- Keep secrets out of dependency install jobs unless the install itself strictly requires them.

## CI permissions

- Set default workflow token permissions to read-only.
- Grant write permissions per job only where required.
- Use environment protection rules for production deploys and package publishing.
- Avoid privileged triggers that run in a base-repository context with secrets: `pull_request_target`, `workflow_run`, `issue_comment`, `pull_request_review`, and untrusted `repository_dispatch`. If a privileged trigger is unavoidable, do not check out the pull request head/merge ref, do not run package-manager commands, do not restore shared caches, and grant no write token or OIDC permission.
- For `workflow_run`, treat artifacts and metadata from the triggering run as untrusted data. Do not execute them or interpolate them into scripts.
- Pin third-party actions and reusable workflows to full-length commit SHAs. A tag or branch is mutable and should be reviewed like a floating dependency version.
- SHA pinning is not transitive. A SHA-pinned composite action or reusable workflow can still contain `uses: other/action@v2` or download assets at runtime. When you approve a pinned action, inspect its internal `uses:` refs and runtime downloads at that commit. Prefer actions whose internals are also pinned, or fork them.
- When pinning GitHub Actions by SHA, keep a same-line comment with the reviewed upstream version tag, for example `owner/action@<full-sha> # v1.2.3`, so humans and update tools can understand the intended release while the executable ref stays immutable.
- Treat new or modified inline `run` blocks as executable dependency code. Review them for network downloads, shell execution, secret access, OIDC/write permissions, artifact/cache writes, publish commands, and privilege-boundary crossings before they run in trusted jobs.
- Never interpolate untrusted `github.event.*`, `github.head_ref`, or commit/issue/PR text into a `run:` script with `${{ }}`. Pass the value through `env:` and quote it. Treat a privileged workflow that interpolates event data into a script as a code-execution finding.
- Do not insert untrusted issue, pull-request, or commit text into an AI-agent prompt in CI while privileged tools or secrets are available.
- Use `actions/checkout` with `persist-credentials: false` in any job that installs dependencies, builds, or runs third-party code. Re-authenticate only where push access is required.
- Avoid persistent self-hosted runners for untrusted code. Use ephemeral runners or isolated job environments.
- Clear package-manager caches after confirmed compromise and avoid sharing writable caches between trusted and untrusted jobs.

## Cache and artifact trust boundaries

- Never let untrusted pull request code write caches or artifacts that privileged base-branch, release, publish, or deploy jobs can later restore.
- Do not share package-manager caches across fork PR jobs and privileged jobs unless the cache is read-only, content-addressed, and scoped by trusted ref/event.
- Release and publish jobs should prefer clean dependency installs from reviewed lockfiles over restoring mutable caches.
- Treat caches, build artifacts, generated files, tool directories, and restored package-manager stores as executable inputs.
- Disable package-manager caches in publish jobs where practical, especially for registry trusted-publishing workflows.

## Provenance and attestation policy

- Require provenance, signatures, or artifact attestations where registries and build platforms support them.
- Do not treat valid provenance as a malware verdict. Valid provenance can still describe malicious output from a compromised legitimate workflow.
- Verify provenance against an expected policy: repository, workflow file, protected ref or tag, protected environment, builder identity, triggering event, and artifact digest.
- Release jobs must be clean, isolated, and protected from untrusted PR code, poisoned caches, restored artifacts, mutable third-party actions, and unreviewed reusable workflows.
- Verify consumed attestations, not just produced attestations. For GitHub artifact attestations, use `gh attestation verify` and inspect the predicate when policy decisions depend on it.

## Release and publishing hardening

- Use trusted publishing, provenance, attestations, and immutable releases where supported by the package registry and hosting platform.
- Separate build, test, sign, and publish credentials.
- Require human approval or protected environments before publishing packages and production artifacts.
- Prefer trusted publishing/OIDC over long-lived registry automation tokens, with OIDC permission granted only to the publish job.
- For npm publishing, prefer trusted publishing where available, require 2FA and disallow legacy publish tokens after migration where feasible, and disable package-manager caches in publish jobs unless there is a documented reason.
- For npm Trusted Publishing and staged publishing, load `npm-trusted-publishing.md` before changing release authentication, workflow identity, package identity, staged approval, or diagnostics.
- For PyPI publishing, prefer Trusted Publishers, job-level `id-token: write`, protected environments, and default digital attestations from the official publishing flow where available.
- Verify package contents before publishing: no secrets, unexpected generated files, test fixtures with credentials, or local config files.
- Generate SBOMs for release artifacts where useful and attach them to releases.

## Pull request review checklist

For every dependency or CI change, answer:

- Does this change alter the dependency graph, lockfile, install behavior, registry, or executable lifecycle hooks?
- Does any new code run or get read during install, build, import, bootstrap, test, CI, release, deployment, editor startup, or agent/tool startup?
- Does the workflow expose secrets or write tokens to code from forks or untrusted branches?
- Does any `run:` block interpolate untrusted `github.event.*` or `head_ref` through `${{ }}` instead of `env:`?
- Does a privileged trigger (`pull_request_target`, `workflow_run`, `issue_comment`, `pull_request_review`, `repository_dispatch`) check out, install, or run untrusted code?
- Can untrusted jobs write caches or artifacts consumed by privileged jobs?
- Are third-party actions and reusable workflows pinned to immutable refs, and were their internal `uses:` refs inspected at that commit?
- Does `actions/checkout` set `persist-credentials: false` in jobs that install or run third-party code?
- Is provenance valid for the expected workflow/ref/environment, and is the release path itself trustworthy?
- Do candidate versions pass Post-Bake Health and track stability (exact artifact age, newest qualifying same-track patch under Check #2(a) current settled tip or Check #2(b) survived >= 5-day / >= 7-day bake window before routine non-security/non-regression cadence moved on, zero open advisories and not deprecated/yanked, no provenance downgrade, and unpacked diff review for low-adoption or unprovenanced packages)?
- Are any cooldown-bypass entries narrowly scoped and annotated with `# expires: YYYY-MM-DD (<advisory-id>)`, and have expired exceptions been pruned?
- Can the same result be achieved with an existing dependency or standard library?
