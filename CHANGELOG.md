# Changelog

This project uses Git tags and GitHub releases as the source of truth for released versions.

## Unreleased

## v2.0.1 - 2027-01-01

- Replace the rigid un-superseded-tip rule in Post-Bake Health Check #2 with **Survived bake window and track stability** to eliminate livelock on fast-moving active upstreams: pass the newest qualifying version on the target `major.minor` track when it is either (a) the current settled tip with no 5-day multi-patch hotfix churn, or (b) a release older than the age gate that stood un-patched as tip for at least 5 full days (7 full days for high-risk dependencies) before routine maintenance moved on, with OSV/GHSA/NVD and changelog/diff confirmation that newer still-baking patches do not fix a security issue or consumer-affecting regression; continue holding rapid-hotfixed (`< 5 days`, `< 7 days` for high-risk), regression/security-superseded, and stale intermediate candidates.
- Clarify risk-tiered package-manager and dependency-bot cooldown configuration to prevent livelock: projects enforcing disabled lifecycle scripts (`ignore-scripts=true` and `strictDepBuilds: true` or equivalents) can pair a 7-day mechanical floor with a 14-day CI/review gate on high-risk surfaces, or keep a 14-day mechanical floor paired with Check #2(b) survived-bake evaluation.
- Update read-only npm, PyPI, and crates.io verification recipes in `ecosystem-playbooks.md` to compute `lifespan_as_tip_days` (`t(V_next) - t(V)`), candidate artifact age, recent 5-day same-track patch churn, and newer same-track patch ages with fail-closed timestamp parsing and shell safety hardening.

## v2.0.0 - 2027-01-01

- Breaking behavioral update to age-gated resolution: replace unconditional fallback to older package versions with **Post-Bake Health and Quiescence** checks (exact artifact age, un-superseded track tip with no active hotfix churn, zero open OSV/GHSA/NVD advisories and not deprecated or yanked, provenance continuity with no trust downgrade, and unpacked artifact diffing when community adoption or provenance is low).
- Split dependency decisions into three explicit paths: routine upgrades hold at the current locked version when the target track's tip is still baking or churning rather than stepping backward onto superseded intermediate releases; security advisories triage reachability first, defer unreachable dev-only churn, or require provenance-and-diff-verified dated cooldown exceptions (with explicit non-bypass escalation and no auto-merge for unattended issue/PR workflows) rather than partial vulnerable upgrades; new dependencies select only settled, advisory-free tips.
- Require expiry dates and advisory IDs (`# expires: YYYY-MM-DD (<advisory-id>)`) on narrow cooldown-bypass entries (`minimumReleaseAgeExclude`, `exclude-newer-package`, `npmPreapprovedPackages`, and equivalents) and prune expired exceptions once versions pass the global age gate.
- Add read-only post-bake verification recipes across ecosystems (JavaScript/TypeScript, Python, Rust, and GitHub Actions), add grouped and cooldown-aligned dependency-bot configuration (including hardening this repository's `.github/dependabot.yml`), and refresh the agent and harness installation matrix (adding Google Antigravity, OpenClaw, and Pi; consolidating overlapping Grok Build/Cursor, Devin/Windsurf, and GitHub Copilot surfaces; upgrading native skill paths; and removing discontinued or superseded entries including Roo Code, Qodo IDE plugin, SWE-agent, and Grok Bot).

## v1.6.0 - 2026-10-08

- Stop affected tool use and dependent actions after unexpected MCP or agent configuration changes, or tool metadata that redirects authority, including already-loaded tools and changes after approval. Treat intake addresses that embed authentication tokens as credentials, cover alternate repository write paths, and extend incident response to credential exposure without code execution. Sources: [Socket](https://socket.dev/blog/sandworm-mode-npm-worm-ai-toolchain-poisoning), [Aikido](https://www.aikido.dev/blog/gitlab-email-push-to-main).
- Require containment before credential changes when a payload can react to revocation. Cover known reactive families with unknown behavior, automated changes, and escalation when persistence cannot be neutralized. Keep immediate revocation when the payload cannot detect credential changes. Sources: [Socket](https://socket.dev/blog/tensorlake-compromise), [Aikido](https://www.aikido.dev/blog/tensorlake-npm-package-compromised).

## v1.5.0 - 2026-08-30

- Check the source, publisher, domain, exact artifact, age, and integrity before recommending a software download or install command. Require source approval before showing a runnable command in chat.
- Treat restored agent skills, hooks, MCP definitions, permissions, and configuration as persistence surfaces. Review them before they load.
- Update the pinned checkout action to v7.0.1 and setup-node action to v7.0.0. Exclude a source that blocks CI clients from the external-link check.
- Pass manual release tags through an environment variable before validation. Do not persist checkout credentials in release jobs.

## v1.4.1 - 2026-08-13

- Refresh the agentic install matrix. Document Grok Bot and Grok Build. Update tool paths against current vendor docs.

## v1.4.0 - 2026-08-13

- Harden first-pass installs: Yarn Berry script suppression, Python wheels-only for unreviewed trees, and a Gradle lock command that actually resolves configurations.
- Require user approval and OSV/GHSA/NVD corroboration for age-gate exceptions. Age-check the selected artifact upload time, not Git commit or tag time.
- Treat READMEs, registry text, changelogs, advisories, and install output as untrusted. Confirm canonicity when a package name comes from the model.
- Add GitHub Actions expression-injection checks. Rotate incident credentials from a clean machine and revoke sessions.
- Document npm 12 `allowScripts` / `allow-git` / `allow-remote`, runtime and framework advisory handling, and replace social-post citations with Tenet Agentjacking and Aikido PromptPwnd.

## v1.3.0 - 2026-08-12

- Add the named surface review in SKILL.md for Package installs, Provenance is not safety, GitHub Actions / CI, IDE extensions, MCP / agent tools, Credential blast radius, and Agent skill / IDE config install path, and keep the detailed checks in the reference files under those names.
- Treat alerts, logs, telemetry, and support content as untrusted instructions and add response guidance for alert-sourced command execution.
- Expand attack and incident guidance for chained CI/cache/release compromise, install-time propagation, trusted-platform exfiltration, and editor/agent configuration persistence without embedding package IOC lists.
- Add prompts for alert-triggered fixes, package-manager selection, and the named surface review.
- Prefer the pinned JS package manager policy for new or unpinned projects with explicit reviewed migration.
- Update CI GitHub Actions for link checking and markdown lint.

## v1.2.0 - 2026-05-25

- Add repository ownership and release automation.
- Add staged publishing review guidance.
