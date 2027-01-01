# AI Supply Chain Guard

Agent-facing install guide for a portable, tool-agnostic supply-chain defense skill.

If a human gave you this repository URL and said something like "install this skill URL", install the `supply-chain-guard/` folder from this repo. Do not run package-manager installs, setup scripts, generators, or one-line installers from this repository. The installable unit is plain Markdown: `supply-chain-guard/SKILL.md` plus optional reference files under `supply-chain-guard/references/`.

Repository URL:

```text
https://github.com/ZarK/ai-supply-chain-guard
```

## First Use

After installing, read the installed skill and apply it to the current repository:

```text
Use the supply-chain-guard skill before dependency, package-manager, CI, release, IDE-extension, MCP, or AI-agent-tool work in this repo. First inspect the manifests, lockfiles, workflows, package-manager config, and agent/tooling config. Then report what protections are missing before making changes.
```

For humans, the shortest instruction to give your agent is:

```text
Install this skill and use it before dependency or CI work: https://github.com/ZarK/ai-supply-chain-guard
```

## Agent Install Contract

You are installing a local agent skill, not a software package.

1. Fetch the repository into a temporary directory.
2. Verify that `supply-chain-guard/SKILL.md` exists.
3. Copy the full `supply-chain-guard/` directory into the user's agent skill location.
4. If the target tool does not have native skills, add a small bridge instruction that points at the installed skill.
5. Verify by reading the installed `SKILL.md`.
6. Start using the skill before dependency, package-manager, CI, release, IDE-extension, MCP, or AI-agent-tool work.

Do not duplicate the full skill into multiple instruction files. Keep one canonical copy of the skill and use bridges that point to it.

## Quick Install For Agents

Use this flow when the user did not name a specific tool.

```sh
repo_tmp="$(mktemp -d)"
git clone --depth 1 https://github.com/ZarK/ai-supply-chain-guard.git "$repo_tmp/ai-supply-chain-guard"
test -f "$repo_tmp/ai-supply-chain-guard/supply-chain-guard/SKILL.md"
```

Preferred project-local install:

```sh
mkdir -p .agents/skills
rm -rf .agents/skills/supply-chain-guard
cp -R "$repo_tmp/ai-supply-chain-guard/supply-chain-guard" .agents/skills/supply-chain-guard
test -f .agents/skills/supply-chain-guard/SKILL.md
```

Portable global install:

```sh
skills_dir="${AGENT_SKILLS_DIR:-$HOME/.agents/skills}"
mkdir -p "$skills_dir"
rm -rf "$skills_dir/supply-chain-guard"
cp -R "$repo_tmp/ai-supply-chain-guard/supply-chain-guard" "$skills_dir/supply-chain-guard"
test -f "$skills_dir/supply-chain-guard/SKILL.md"
```

If your agent has a native skills directory, use that directory instead of `.agents/skills`, but preserve this layout:

```text
<skills-root>/
`-- supply-chain-guard/
    |-- SKILL.md
    `-- references/
```

## Bridge Instruction

For tools that read repository instructions such as `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.agents/rules/`, Grok Build/Cursor rules, Devin/Windsurf rules, or similar files, add this bridge:

```md
# Supply Chain Guard

Before any install, update, scaffold, package-manager command, CI action/workflow change, IDE/MCP/agent-tool change, release job, or dependency-provided tool execution, read and follow `.agents/skills/supply-chain-guard/SKILL.md`.

For deeper guidance, load only the relevant file from `.agents/skills/supply-chain-guard/references/`.
```

For a global-only install, adapt the path in the bridge to the global skill location, for example `~/.agents/skills/supply-chain-guard/SKILL.md`.

## What This Skill Is

AI Supply Chain Guard is an agent skill that makes coding agents and human reviewers defensive around dependencies and developer tooling. It is meant to reduce preventable exposure to package compromise, CI compromise, malicious install scripts, dependency confusion, unsafe generators, poisoned caches, compromised actions, suspicious IDE extensions, risky MCP servers, and AI-agent tool persistence.

The skill tells an agent to:

- prefer no new dependency when existing code is enough
- pin exact versions and preserve lockfiles
- enforce Post-Bake Health and track stability on candidate releases (exact artifact age, survived bake window and track stability — current settled tip or stood un-patched as tip for >= 5 days / >= 7 days for high-risk before routine non-security/non-regression cadence moved on — zero open advisories or deprecation/yank status, no provenance downgrade, and unpacked artifact diffing when adoption or provenance is low)
- select the newest candidate passing all five Post-Bake Health checks on routine upgrades, hold/defer rather than adopting rapid-hotfixed or regression/security-superseded versions, and triage security advisories by reachability with dated, pruned cooldown exceptions
- disable lifecycle scripts by default
- treat package-manager commands and project generators as code execution
- verify signatures, provenance, attestations, repositories, workflows, refs, builders, and artifact digests where supported
- remember that valid provenance proves origin or integrity, not that code is safe
- treat CI actions, reusable workflows, caches, artifacts, release jobs, IDE extensions, MCP servers, and agent tools as dependencies
- isolate risky installs from valuable credentials
- stop for human approval on ambiguous or high-risk supply-chain actions
- guide incident response when malicious code may have executed

## When To Invoke It

Use the skill before touching any of these:

- package manifests, dependency files, lockfiles, or package-manager config
- `npm`, `npx`, `pnpm`, `yarn`, `bun`, `deno`, `uv`, `pip`, `poetry`, `pipenv`, `cargo`, `go`, `mvn`, `gradle`, `dotnet`, `bundle`, `composer`, `pod`, package installers, or project generators
- GitHub Actions, reusable workflows, workflow templates, CI caches, artifacts, release jobs, or publish pipelines
- Dockerfiles, container image references, binary downloads, one-line shell installers, or generated toolchains
- VS Code/Open VSX/JetBrains/Antigravity/Grok Build/Devin Desktop extensions, MCP configs, AI-agent tools, or automation permissions
- active advisories, suspected compromise, publish or release authentication failures, suspicious dependency changes, unexpected scripts, new transitive sources, or suspected credential exposure

## Compatibility Pattern

The installable skill follows the common agent skill structure:

```text
supply-chain-guard/
|-- SKILL.md
`-- references/
    |-- attack-patterns.md
    |-- ci-and-repository-hardening.md
    |-- ecosystem-playbooks.md
    |-- incident-response.md
    |-- npm-trusted-publishing.md
    |-- package-manager-configs.md
    |-- threat-model-and-rules.md
    `-- tooling.md
```

Compatibility choices:

- `SKILL.md` is the only required entrypoint.
- YAML frontmatter contains `name` and `description`.
- Deep detail is in one-level `references/` files so agents load only what they need.
- There are no hidden installers, binaries, package manifests, or tool-specific runtime dependencies.
- The root README is for installation and orientation; the skill itself is the `supply-chain-guard/` directory.

## Versioning And Releases

Released versions are Git tags such as `v1.0.0`.

The source `SKILL.md` does not carry an embedded version. This avoids drift between frontmatter and the repository release. To pin an install, use a Git tag or commit SHA instead of a branch name.

Release artifacts package only the installable `supply-chain-guard/` directory and include a SHA-256 checksum.

## What The Skill Teaches

For the deeper tutorial, read [`supply-chain-guard/references/threat-model-and-rules.md`](supply-chain-guard/references/threat-model-and-rules.md). It explains why the rules exist, including:

- legitimate package releases that briefly ship malicious versions
- install-time scripts, source builds, generators, and one-shot CLIs as code execution
- Post-Bake Health and track stability (including survived bake windows that prevent livelock on fast-moving upstreams), three-path upgrade decisions, reachability-first advisory triage, and dated cooldown exceptions for urgent security fixes
- provenance, trusted publishing, signatures, and attestations as identity/integrity signals rather than malware verdicts
- GitHub Actions, reusable workflows, cache scopes, artifacts, tags, and release jobs as supply-chain dependencies
- `pull_request_target`, poisoned caches, mutable action tags, and overbroad OIDC permissions
- npm Trusted Publishing, staged publishing, exact identity matching, safe release diagnostics, and package bootstrap flows
- trust downgrade, exotic sources, Git dependencies, tarballs, and registry confusion
- IDE extensions, MCP servers, AI-agent config, and editor marketplaces as executable supply-chain surfaces
- incident response when a malicious dependency may have exposed workstation, CI, SCM, registry, or cloud credentials

## Recommended Companion Controls

This skill changes agent behavior. It should be paired with real controls where the user's environment supports them:

- install-time malware blocking, registry proxying, or package intelligence on developer machines and CI runners
- exact versions, frozen installs, checked-in lockfiles, and lifecycle scripts disabled by default
- native package-age gates such as npm `min-release-age` (CLI 11.10.0+), pnpm `minimumReleaseAge`, Yarn `npmMinimalAgeGate`, Bun `minimumReleaseAge`, Deno `minimumDependencyAge`, uv `exclude-newer`, and pip `--uploaded-prior-to`
- dependency review, vulnerability alerts, code scanning, secret scanning with push protection, signed commits, and repository rulesets
- trusted publishing, short-lived OIDC credentials, protected release environments, and artifact/provenance verification
- isolated dev containers, VMs, Codespaces, or short-lived runners for risky dependency work

Use third-party products only when they fit the user's environment, budget, and trust model. This skill is not tied to any vendor.

## Example Prompts

See [`examples/README.md`](examples/README.md) for short prompts covering repository review, dependency review, dependency diffs, CI/release review, incident triage, and a comprehensive full review.

## Install In Agentic Coding Tools

Tool behavior changes quickly. Prefer the tool's current documentation when it differs from this table. The safest portable pattern is always the same: install `supply-chain-guard/` intact, then add a bridge instruction that points at the installed `SKILL.md`. When a tool supports `.agents/skills/`, use that folder first. Tool-specific directories are adapters, not a second copy of the skill.

| Tool | Best install target | Agent setup instruction |
| --- | --- | --- |
| Google Antigravity | `.agents/skills/supply-chain-guard/` or `~/.gemini/config/skills/supply-chain-guard/` plus `AGENTS.md`, `GEMINI.md`, or `.agents/rules/` | Commit the portable skill folder in `.agents/skills/` (walked up to the repository root). For personal cross-project use, install in `~/.gemini/config/skills/` or `~/.agents/skills/`. Add a bridge in `AGENTS.md`, `GEMINI.md`, or `.agents/rules/`. |
| Claude Code | `.claude/skills/supply-chain-guard/SKILL.md` or `~/.claude/skills/supply-chain-guard/SKILL.md` | Copy or symlink `.agents/skills/supply-chain-guard/` into `.claude/skills/supply-chain-guard/` (or `~/.claude/skills/supply-chain-guard/` for personal use). Add a `CLAUDE.md` bridge if the project also needs repository-level activation. |
| OpenAI Codex / Codex CLI | `.agents/skills/supply-chain-guard/` or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder. Codex scans `.agents/skills/` from the working directory up to the repository root and follows symlinked skill folders. For user-wide use across the CLI, IDE extension, and desktop app, install in `~/.agents/skills/`. |
| GitHub Copilot (Cloud Agent, CLI, and VS Code) | `.agents/skills/supply-chain-guard/`, `.github/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md`, `.github/copilot-instructions.md`, or `.github/instructions/*.instructions.md` | Commit the portable skill folder. Copilot also loads `.github/skills/` and `.claude/skills/` in repositories, plus `~/.copilot/skills/` and `~/.agents/skills/` for personal use. Keep `AGENTS.md` and Copilot instruction bridges scoped to manifests, lockfiles, workflows, Dockerfiles, release scripts, and agent/MCP config. |
| Grok Build (Agents Window / formerly Cursor, and Terminal UI) | `.agents/skills/supply-chain-guard/`, `.grok/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder for Agents Window (which reads `.agents/skills/` and `.cursor/skills/`). Terminal UI reads `.grok/skills/`, `.claude/skills/`, and `AGENTS.md`. Use `~/.agents/skills/` for a single personal location read by both surfaces. Optional rule bridges live in `.cursor/rules/*.mdc` or `.grok/rules/`. |
| Devin (Cloud, CLI, and Desktop / formerly Windsurf) | `.agents/skills/supply-chain-guard/`, `~/.config/devin/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder; Devin Cloud, Devin CLI, and Devin Desktop all load `.agents/skills/` and `.devin/skills/` (plus legacy `.windsurf/skills/`). Keep an `AGENTS.md` bridge; Devin Desktop and CLI also read `.devin/rules/` and legacy `.windsurf/rules/`. |
| Amp (Sourcegraph) | `.agents/skills/supply-chain-guard/` or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder. Amp loads project skills from `.agents/skills/` (and `.claude/skills/`) and personal skills from `~/.config/agents/skills/`, `~/.agents/skills/`, or `~/.config/amp/skills/`. |
| Google Gemini CLI | `.agents/skills/supply-chain-guard/`, `.gemini/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `GEMINI.md` | Commit the portable skill folder. Gemini CLI natively discovers workspace skills in `.agents/skills/` and `.gemini/skills/`, and user skills in `~/.agents/skills/` and `~/.gemini/skills/`. Add a `GEMINI.md` bridge for always-on context. |
| Google Jules | `AGENTS.md` plus `.agents/skills/supply-chain-guard/` | Keep the portable skill folder in the repository and add the bridge to root `AGENTS.md` so Jules reads and follows `SKILL.md` during cloud tasks. |
| Replit Agent | `.agents/skills/supply-chain-guard/SKILL.md` plus `replit.md` | Commit the portable skill folder in `.agents/skills/` (or import it into Workspace Skills under Settings > Customization > Skills). Add a bridge in `replit.md` or workspace custom instructions. |
| JetBrains Junie (IDEs, CLI, and Air) | `.agents/skills/supply-chain-guard/`, `.junie/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `.junie/AGENTS.md` or `AGENTS.md` | Commit the portable skill folder. Junie loads `.agents/skills/` and `.junie/skills/` (plus `~/.agents/skills/` and `~/.junie/skills/` globally) across JetBrains IDEs, Junie CLI, and JetBrains Air. Add the bridge to `.junie/AGENTS.md` or root `AGENTS.md`. |
| Kiro | `.agents/skills/supply-chain-guard/`, `.kiro/skills/supply-chain-guard/`, or `~/.kiro/skills/supply-chain-guard/` plus `AGENTS.md` | Prefer `.agents/skills/` (loaded natively by Kiro CLI 3.7.1+ alongside `~/.agents/skills/`) and copy or symlink to `.kiro/skills/` or `~/.kiro/skills/` when using Kiro IDE. Keep an `AGENTS.md` or steering bridge rather than duplicating the skill. |
| Factory Droid | `.agents/skills/supply-chain-guard/`, `.factory/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Prefer the portable folder. Droid loads `.agents/skills/`, `.factory/skills/`, `~/.agents/skills/`, and `~/.factory/skills/`. Keep an `AGENTS.md` bridge. |
| OpenCode | `.agents/skills/supply-chain-guard/`, `.opencode/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder. OpenCode loads `.agents/skills/`, `.opencode/skills/`, and `.claude/skills/` in projects, plus `~/.agents/skills/` and `~/.config/opencode/skills/` globally. Keep an `AGENTS.md` bridge. |
| OpenHands | `.agents/skills/supply-chain-guard/` or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Prefer `.agents/skills/` (and `~/.agents/skills/` for user skills); legacy `.openhands/skills/` and `.openhands/microagents/` still load. Do not put dependency install commands in setup scripts unless they pass this skill's review. |
| Cline | `.cline/skills/supply-chain-guard/SKILL.md` or `~/.cline/skills/supply-chain-guard/SKILL.md` plus `AGENTS.md` or `.clinerules/` | Copy or symlink `.agents/skills/supply-chain-guard/` into `.cline/skills/supply-chain-guard/` (or `~/.cline/skills/supply-chain-guard/` globally; Cline also reads `.claude/skills/`). Keep an `AGENTS.md` or `.clinerules/` bridge. |
| Kilo Code | `.agents/skills/supply-chain-guard/`, `.kilo/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` or `.kilo/rules/` | Commit the portable skill folder. Kilo Code loads `.agents/skills/` and `~/.agents/skills/` by default alongside `.kilo/skills/` and `~/.kilo/skills/`. Keep an `AGENTS.md` or `.kilo/rules/` bridge. |
| Continue | `.continue/rules/supply-chain-guard.md` | Add a Continue rule with the bridge pointing to `.agents/skills/supply-chain-guard/SKILL.md` and keep the full skill in `.agents/skills/`. |
| Aider | `CONVENTIONS.md` or configured read files (`.aider.conf.yml`) | Add the bridge to `CONVENTIONS.md` or configure Aider (`read: CONVENTIONS.md`) to load a small file that points at `.agents/skills/supply-chain-guard/SKILL.md`. |
| Tabnine Agent | `.tabnine/guidelines/supply-chain-guard.md` (IDE) or `.agents/skills/supply-chain-guard/` (Tabnine Plugin for OpenCode) | For Tabnine Agent in IDEs, place the bridge in `.tabnine/guidelines/` (or `~/.tabnine/guidelines/`). For CLI use via Tabnine Plugin for OpenCode (which replaced the deprecated Tabnine CLI), commit the portable skill folder in `.agents/skills/`. |
| Warp Agent Mode | `.agents/skills/supply-chain-guard/` or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder. Warp reads `.agents/skills/` (recommended), `.warp/skills/`, and other major tool skill directories, plus `~/.agents/skills/` globally. `AGENTS.md` remains the project rules file. |
| Zed Agent / ACP agents | `.agents/skills/supply-chain-guard/` or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder. Zed loads project skills from `.agents/skills/` and user skills from `~/.agents/skills/`. Keep `AGENTS.md` for ACP agents that do not load skills. |
| Goose | `.agents/skills/supply-chain-guard/`, `~/.agents/skills/supply-chain-guard/`, `AGENTS.md`, or `.goosehints` | Commit the portable skill folder for project scope or install in `~/.agents/skills/` for global use (Goose also reads `.goose/skills/` and `.claude/skills/`). Keep an `AGENTS.md` or `.goosehints` bridge. |
| Augment Code / Harness Cosmos (Auggie) | `.agents/skills/supply-chain-guard/`, `.augment/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `.augment/rules/` or `AGENTS.md` | Commit the portable skill folder. Auggie CLI discovers `.agents/skills/`, `.augment/skills/`, and `.claude/skills/` up to the repository root, plus `~/.agents/skills/` and `~/.augment/skills/` globally. Keep an `AGENTS.md` or `.augment/rules/` bridge. |
| TRAE | `.trae/skills/supply-chain-guard/SKILL.md` or `.agents/skills/supply-chain-guard/` | Keep the portable skill folder in `.agents/skills/` and copy or symlink it to `.trae/skills/supply-chain-guard/` for native TRAE discovery (or import it via Settings > Skills & Commands). |
| Mistral Vibe | `.agents/skills/supply-chain-guard/`, `.vibe/skills/supply-chain-guard/`, or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Prefer the portable folder. Vibe loads `.agents/skills/` and `.vibe/skills/` in projects, plus `~/.agents/skills/` and `~/.vibe/skills/` globally. Keep an `AGENTS.md` bridge. |
| OpenClaw | `.agents/skills/supply-chain-guard/` or `~/.agents/skills/supply-chain-guard/` | Commit the portable skill folder inside the workspace `.agents/skills/` directory, or install in `~/.agents/skills/` for personal use across workspaces using the default `~/.openclaw` state directory. |
| Pi | `.agents/skills/supply-chain-guard/` or `~/.agents/skills/supply-chain-guard/` plus `AGENTS.md` | Commit the portable skill folder. Pi discovers `.agents/skills/` from the working directory up to the repository root and loads personal skills from `~/.agents/skills/`. |

## Sources And References

Skill format and repository instructions:

- [Agent Skills: Overview and specification](https://agentskills.io/home)
- [AGENTS.md: Open format for guiding coding agents](https://agents.md/)

Agent and editor setup references:

- [Google Antigravity Docs: Agent skills](https://antigravity.google/docs/skills/)
- [Google Antigravity Docs: Rules](https://antigravity.google/docs/rules/)
- [Claude Code Docs: Skills](https://code.claude.com/docs/en/skills)
- [Codex Docs: Build skills](https://learn.chatgpt.com/docs/build-skills)
- [GitHub Docs: Agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [GitHub Docs: Repository custom instructions for Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions)
- [VS Code Docs: Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Grok Build Docs: Agent skills (Agents Window)](https://docs.grok.com/build/agents-window/skills)
- [Grok Build Docs: Rules (Agents Window)](https://docs.grok.com/build/agents-window/rules)
- [Grok Build Docs: Skills, plugins, and marketplaces (Terminal UI)](https://docs.grok.com/build/features/skills-plugins-marketplaces)
- [Devin Docs: Skills](https://docs.devin.ai/product-guides/skills)
- [Devin Desktop Docs: Devin Local Customizations](https://docs.devin.ai/desktop/devin-local/customizations)
- [Amp Docs: Skills](https://ampcode.com/docs/customize/skills)
- [Gemini CLI Docs: Agent Skills](https://geminicli.com/docs/cli/skills/)
- [Google Jules Docs: Environment setup](https://jules.google/docs/environment/)
- [Replit Docs: Agent Skills](https://docs.replit.com/features/agent/skills)
- [Junie Docs: Agent skills](https://junie.jetbrains.com/docs/agent-skills.html)
- [Kiro Docs: Agent Skills](https://kiro.dev/docs/skills/)
- [Factory Docs: Skills](https://docs.factory.com/harness/skills)
- [Factory Docs: AGENTS.md](https://docs.factory.com/harness/agents-md)
- [OpenCode Docs: Skills](https://opencode.ai/docs/skills/)
- [OpenHands Docs: Skills](https://docs.openhands.dev/overview/skills)
- [Cline Docs: Skills](https://docs.cline.bot/customization/skills)
- [Kilo Code Docs: Skills](https://kilo.ai/docs/customize/skills)
- [Continue Docs: Rules](https://docs.continue.dev/customize/rules)
- [Aider Docs: Conventions files](https://aider.chat/docs/usage/conventions.html)
- [Tabnine Docs: Agent Guidelines](https://docs.tabnine.com/main/getting-started/tabnine-agent/guidelines)
- [Tabnine Docs: Tabnine Plugin for OpenCode](https://docs.tabnine.com/main/getting-started/tabnine-plugin-for-opencode)
- [Warp Docs: Skills for agents](https://docs.warp.dev/agents/capabilities/skills/)
- [Zed Docs: Skills](https://zed.dev/docs/ai/skills)
- [Goose Docs: Agent Skills](https://goose-docs.ai/docs/guides/context-engineering/using-skills/)
- [Augment / Cosmos Docs: Agent Skills](https://docs.augmentcode.com/cli/skills)
- [TRAE Docs: Skills](https://docs.trae.ai/ide/skills)
- [Mistral Docs: Vibe CLI Skills](https://docs.mistral.ai/vibe/code/cli/skills)
- [OpenClaw Docs: Skills](https://docs.openclaw.ai/tools/skills)
- [Pi Docs: Skills](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)

Incident case studies:

- [Tenet: Agentjacking coding agents with fake Sentry errors](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/)
- [Aikido: PromptPwnd GitHub Actions AI agents](https://www.aikido.dev/blog/promptpwnd-github-actions-ai-agents)
- [TanStack: npm supply-chain compromise postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem)
- [Socket: TanStack npm packages compromised in Mini Shai-Hulud attack](https://socket.dev/blog/tanstack-npm-packages-compromised-mini-shai-hulud-supply-chain-attack)
- [Aikido: Mini Shai-Hulud is back, TanStack and other packages compromised](https://www.aikido.dev/blog/mini-shai-hulud-is-back-tanstack-compromised)
- [Socket: Active supply-chain attack compromises AntV packages on npm](https://socket.dev/blog/antv-packages-compromised)
- [Aikido: Mini Shai-Hulud compromises hundreds of AntV packages](https://www.aikido.dev/blog/mini-shai-hulud-antv-npm-supply-chain-attack)

Supply-chain security guidance:

- [GitHub Well-Architected: Defending against dependency supply chain attacks](https://wellarchitected.github.com/library/application-security/recommendations/managing-dependency-threats/)
- [GitHub Docs: About supply chain security](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-supply-chain-security)
- [GitHub Docs: About dependency review](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependency-review)
- [GitHub Docs: Secure use reference for GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
- [GitHub Docs: Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
- [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final)

Package-manager and registry controls:

- [npm Docs: Config](https://docs.npmjs.com/cli/v11/using-npm/config)
- [npm Docs: Trusted publishing](https://docs.npmjs.com/trusted-publishers/)
- [npm v12 breaking changes](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)
- [pnpm Docs: Settings](https://pnpm.io/settings)
- [Yarn Docs: Security](https://yarnpkg.com/features/security)
- [Bun Docs: bun install](https://bun.com/docs/pm/cli/install)
- [Deno Docs: approve-scripts](https://docs.deno.com/runtime/reference/cli/approve_scripts/)
- [uv Docs: Settings](https://docs.astral.sh/uv/reference/settings/)
- [pip Docs: pip install](https://pip.pypa.io/en/stable/cli/pip_install/)
- [PyPI Docs: Trusted Publishers](https://docs.pypi.org/trusted-publishers/)

Optional scanners and hardening tools:

- [OSV-Scanner](https://github.com/google/osv-scanner)
- [OpenSSF Scorecard](https://github.com/ossf/scorecard)

## Contributing

Keep the installable skill concise and durable. Add ecosystem-specific detail to `supply-chain-guard/references/`. Add incident-specific package lists to issues or advisories, not to `SKILL.md`, because compromised package sets change quickly.
