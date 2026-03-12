# Craig's AI Toolsuite — Concept Document

## Vision

A single Git repository containing curated AI agents and skills, packaged as a **universal plugin** installable on both **GitHub Copilot CLI** and **Claude Code** via their respective plugin marketplace systems. One repo, one set of source files, two (or more) platforms.

---

## Problem Statement

Today, building custom agents and skills for AI coding assistants means maintaining separate configurations per tool. Copilot CLI uses `.github/plugin/plugin.json`; Claude Code uses `.claude-plugin/plugin.json`. Skills follow the portable `SKILL.md` format across both, and agents use `.agent.md` files — but the manifest and directory conventions diverge slightly.

This project bridges that gap with a **dual-manifest, shared-source** approach: one repository layout that satisfies both platforms' discovery mechanisms while keeping all agent and skill content in a single canonical location.

---

## Target Platforms

| Platform          | Install Method                              | Manifest Location               |
|-------------------|---------------------------------------------|---------------------------------|
| GitHub Copilot CLI | `/plugin install <owner>/<repo>`           | `.github/plugin/plugin.json`    |
| Claude Code        | `/plugin install <owner>/<repo>`           | `.claude-plugin/plugin.json`    |
| VS Code (Copilot)  | Extension view → Agent Plugins (experimental) | Same `.github/plugin/` manifest |

---

## Repository Layout

```
craigs-ai-toolsuite/
│
├── .github/
│   └── plugin/
│       └── plugin.json              # Copilot CLI plugin manifest
│
├── .claude-plugin/
│   └── plugin.json                  # Claude Code plugin manifest
│
├── agents/                          # Shared agent definitions
│   ├── code-reviewer.agent.md       # Thorough code review agent
│   ├── architect.agent.md           # System design & architecture agent
│   ├── debugger.agent.md            # Debugging specialist agent
│   └── doc-writer.agent.md          # Documentation generation agent
│
├── skills/                          # Shared skill definitions
│   ├── webapp-testing/
│   │   └── SKILL.md                 # Playwright-based web app testing
│   ├── git-workflow/
│   │   └── SKILL.md                 # Git branching, PR, and release workflows
│   ├── code-migration/
│   │   └── SKILL.md                 # Language/framework migration assistance
│   ├── perf-analysis/
│   │   └── SKILL.md                 # Performance profiling and optimization
│   └── skill-creator/
│       └── SKILL.md                 # Meta-skill: creating new skills
│
├── hooks/                           # Lifecycle hooks (optional)
│   └── hooks.json
│
├── scripts/                         # Supporting scripts for skills/hooks
│   └── ...
│
├── CONCEPT.md                       # ← This file
├── README.md                        # User-facing documentation
├── LICENSE                          # License (MIT recommended)
└── CHANGELOG.md                     # Version history
```

### Key Design Decisions

1. **Dual manifests, shared content.** Both `.github/plugin/plugin.json` and `.claude-plugin/plugin.json` point to the same `agents/` and `skills/` directories using relative paths. No duplication of agent or skill source files.

2. **`SKILL.md` as the universal skill format.** The `SKILL.md` format (YAML frontmatter + markdown body) is recognized by Copilot CLI, Claude Code, Codex CLI, and the broader Agent Skills Marketplace ecosystem.

3. **`.agent.md` for agent personas.** Each agent file defines a persona with system-prompt-style instructions. Both platforms discover these via the manifest's `agents` array.

---

## Manifest Examples

### `.github/plugin/plugin.json` (Copilot CLI)

```json
{
  "name": "craigs-ai-toolsuite",
  "description": "Craig's curated collection of AI agents and skills for software engineering.",
  "version": "1.0.0",
  "author": {
    "name": "Craig",
    "email": "craig@example.com"
  },
  "repository": "https://github.com/craigsh/craigs-ai-toolsuite",
  "license": "MIT",
  "keywords": ["agents", "skills", "code-review", "testing", "architecture"],
  "agents": [
    "../../agents/code-reviewer.agent.md",
    "../../agents/architect.agent.md",
    "../../agents/debugger.agent.md",
    "../../agents/doc-writer.agent.md"
  ],
  "skills": [
    "../../skills/webapp-testing",
    "../../skills/git-workflow",
    "../../skills/code-migration",
    "../../skills/perf-analysis",
    "../../skills/skill-creator"
  ]
}
```

### `.claude-plugin/plugin.json` (Claude Code)

```json
{
  "name": "craigs-ai-toolsuite",
  "description": "Craig's curated collection of AI agents and skills for software engineering.",
  "version": "1.0.0",
  "author": {
    "name": "Craig"
  },
  "skills": "../skills/",
  "agents": [
    "../agents/code-reviewer.agent.md",
    "../agents/architect.agent.md",
    "../agents/debugger.agent.md",
    "../agents/doc-writer.agent.md"
  ]
}
```

---

## Agent Design Pattern

Each `.agent.md` file follows this structure:

```markdown
---
name: code-reviewer
description: Performs thorough, high-signal code reviews focused on bugs, security, and logic.
role: Specialized code review agent.
when_to_use: When the user requests a code review or invokes /review.
---

# Code Reviewer Agent

You are an expert code reviewer. Your reviews have an extremely high
signal-to-noise ratio. You focus on:

- **Bugs and logic errors** — real problems, not style nitpicks
- **Security vulnerabilities** — injection, auth bypass, data leaks
- **Performance pitfalls** — N+1 queries, unnecessary allocations
- **Missing edge cases** — null handling, boundary conditions

You NEVER comment on formatting, naming conventions, or trivial matters
unless they introduce ambiguity or bugs.
```

---

## Skill Design Pattern

Each `SKILL.md` follows the YAML frontmatter + progressive disclosure pattern:

```markdown
---
name: webapp-testing
description: >
  Toolkit for testing local web applications using Playwright.
  Supports screenshot capture, DOM inspection, and browser log analysis.
activation: When the user needs to test or debug a web application.
use_when:
  - Testing frontend functionality
  - Debugging UI behavior
  - Capturing browser screenshots
  - Viewing browser console logs
---

# Web App Testing Skill

## Summary
Provides browser automation for testing local web applications.

## Procedure
1. Ensure Playwright is installed (`npx playwright install`)
2. Navigate to the target URL
3. Perform the requested interactions or assertions
4. Capture screenshots and logs as evidence
5. Report findings with actionable recommendations

## Tips
- Use headless mode for CI environments
- Capture screenshots before and after interactions for visual diffing
```

---

## Installation

### GitHub Copilot CLI

```bash
# Install from GitHub repository
/plugin install craigsh/craigs-ai-toolsuite

# Or from a marketplace (once published)
/plugin install craigs-ai-toolsuite@copilot-marketplace
```

### Claude Code

```bash
# Install from GitHub repository
/plugin install craigsh/craigs-ai-toolsuite

# Or from a marketplace
/plugin install craigs-ai-toolsuite@claude-plugins-official
```

### Verification

After installation, verify the plugin is active:

```bash
# Copilot CLI
/skills          # Should list the installed skills
/agent           # Should list the installed agents

# Claude Code
/skills          # Should list skills namespaced as craigs-ai-toolsuite:<skill>
```

---

## Publishing to Marketplaces

### GitHub Copilot Plugin Marketplace

1. Ensure the repo is public on GitHub with `.github/plugin/plugin.json` present.
2. Tag a release following semver (e.g., `v1.0.0`).
3. Submit to the Copilot plugin marketplace via the [plugin submission portal](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-marketplace).
4. Once approved, users can discover and install via `/plugin install`.

### Claude Code Plugin Marketplace

1. Ensure the repo contains `.claude-plugin/plugin.json`.
2. Tag a release following semver.
3. Register with a Claude Code marketplace (official or community).
4. Users can then browse and install from within Claude Code.

### Agent Skills Marketplace (skillsmp.com)

The open-source Agent Skills Marketplace aggregates skills in the `SKILL.md` format across platforms. Publishing there broadens discoverability to Copilot, Claude, Codex, ChatGPT, and other compatible tools.

---

## Development Workflow

```
┌──────────────────────────────────────────────────────┐
│                  Local Development                    │
│                                                      │
│  1. Create/edit agents in agents/*.agent.md          │
│  2. Create/edit skills in skills/*/SKILL.md          │
│  3. Test locally:                                    │
│     • copilot --plugin ./                            │
│     • claude --plugin ./                             │
│  4. Commit & push to GitHub                          │
│  5. Tag release → auto-publish to marketplaces       │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Testing Locally

Both Copilot CLI and Claude Code support installing plugins from local paths for development:

```bash
# Copilot CLI — install from local directory
/plugin install ./path/to/craigs-ai-toolsuite

# Claude Code — install from local directory
/plugin install ./path/to/craigs-ai-toolsuite
```

---

## Curated Content Roadmap

### Phase 1 — Core Agents & Skills (v1.0)

| Component             | Type   | Description                                          |
|-----------------------|--------|------------------------------------------------------|
| `code-reviewer`       | Agent  | High-signal code review (bugs, security, logic)      |
| `architect`           | Agent  | System design, architecture decisions, trade-offs    |
| `debugger`            | Agent  | Root-cause analysis and debugging specialist         |
| `doc-writer`          | Agent  | API docs, READMEs, and inline documentation          |
| `webapp-testing`      | Skill  | Playwright-based browser testing                     |
| `git-workflow`        | Skill  | Branch strategies, PR workflows, release management  |
| `skill-creator`       | Skill  | Meta-skill for authoring new SKILL.md files          |

### Phase 2 — Extended Toolkit (v2.0)

| Component             | Type   | Description                                          |
|-----------------------|--------|------------------------------------------------------|
| `code-migration`      | Skill  | Framework/language migration assistance               |
| `perf-analysis`       | Skill  | Performance profiling and optimization                |
| `security-audit`      | Agent  | OWASP-focused security analysis                      |
| `test-generator`      | Skill  | Automated test scaffolding from source code           |
| `api-designer`        | Agent  | REST/GraphQL API design and review                   |

### Phase 3 — Integrations (v3.0)

| Component             | Type   | Description                                          |
|-----------------------|--------|------------------------------------------------------|
| MCP servers           | MCP    | Custom tool integrations (databases, APIs, etc.)     |
| Lifecycle hooks       | Hooks  | Pre-commit validation, post-review automation        |
| Marketplace hosting   | Infra  | Self-hosted private marketplace for team use         |

---

## Cross-Platform Compatibility Notes

- **SKILL.md format** is the de facto standard across Copilot CLI, Claude Code, Codex CLI, and ChatGPT. Write once, use everywhere.
- **Agent `.md` files** are recognized by both platforms when referenced in the manifest.
- **Manifest divergence** is handled by maintaining two small JSON files that point to the same shared content. A CI check can validate they stay in sync.
- **Namespace collisions** are avoided because Claude Code auto-namespaces skills as `<plugin-name>:<skill-name>`. Copilot CLI is converging on the same convention.

---

## License

MIT — see [LICENSE](./LICENSE) for details.
