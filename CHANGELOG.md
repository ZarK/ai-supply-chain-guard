# Changelog

This project uses Git tags and GitHub releases as the source of truth for released versions.

## Unreleased

- Review bundled model chat templates and prompt configuration, including GGUF `tokenizer.chat_template`, `tokenizer_config.json`, and Ollama Modelfile `SYSTEM`, `TEMPLATE`, and `MESSAGE`, before a tool-enabled agent loads a model, and judge the content rather than the uploader. Sources: [JFrog](https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/). (#74)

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
