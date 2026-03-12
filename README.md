# Craig's AI Toolsuite

A curated collection of AI agents and skills for software engineering, packaged as a **universal plugin** installable on both **GitHub Copilot CLI** and **Claude Code**.

One repo, one set of source files, two platforms.

---

## Installation

### GitHub Copilot CLI

```bash
/plugin install craigsh/craigs-ai-toolsuite
```

### Claude Code

```bash
/plugin install craigsh/craigs-ai-toolsuite
```

### Verification

After installation, verify the plugin is active:

```bash
# Copilot CLI
/skills          # Lists installed skills
/agent           # Lists installed agents

# Claude Code
/skills          # Lists skills namespaced as craigs-ai-toolsuite:<skill>
```

---

## Agents

| Agent | Description |
|-------|-------------|
| **code-reviewer** | High-signal code review focused on bugs, security, logic, and performance. Ignores style nitpicks. |
| **architect** | System design & architecture guidance. Trade-off analysis, component diagrams, technology selection. |
| **debugger** | Root-cause analysis specialist. Systematic hypothesis-driven debugging and log analysis. |
| **doc-writer** | Documentation generation. API docs, READMEs, inline docs with consistent tone and structure. |

## Skills

| Skill | Description |
|-------|-------------|
| **webapp-testing** | Playwright-based browser testing. Screenshot capture, DOM inspection, browser log analysis. |
| **git-workflow** | Git branching strategies, PR workflows, release management, conventional commits. |
| **skill-creator** | Meta-skill for authoring new SKILL.md files. Template generation and best practices. |

---

## Local Development

Both platforms support installing plugins from local paths:

```bash
# Copilot CLI
/plugin install ./path/to/craigs-ai-toolsuite

# Claude Code
/plugin install ./path/to/craigs-ai-toolsuite
```

### Repository Structure

```
craigs-ai-toolsuite/
├── .github/plugin/plugin.json      # Copilot CLI manifest
├── .claude-plugin/plugin.json      # Claude Code manifest
├── agents/                          # Shared agent definitions
│   ├── code-reviewer.agent.md
│   ├── architect.agent.md
│   ├── debugger.agent.md
│   └── doc-writer.agent.md
├── skills/                          # Shared skill definitions
│   ├── webapp-testing/SKILL.md
│   ├── git-workflow/SKILL.md
│   └── skill-creator/SKILL.md
├── README.md
├── LICENSE
└── CHANGELOG.md
```

### Adding a New Agent

1. Create `agents/<name>.agent.md` with YAML frontmatter (`name`, `description`, `role`, `when_to_use`) and a markdown body with persona instructions.
2. Add the relative path to both manifests:
   - `.github/plugin/plugin.json` → `"../../agents/<name>.agent.md"`
   - `.claude-plugin/plugin.json` → `"../agents/<name>.agent.md"`

### Adding a New Skill

1. Create `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`, `activation`, `use_when`) and a markdown body with procedure, tips, and examples.
2. Add the skill directory to `.github/plugin/plugin.json` → `"../../skills/<name>"`.
   - Claude Code discovers skills automatically via the `"../skills/"` directory reference.

---

## Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feat/my-new-agent`).
3. Add or modify agents/skills following the patterns above.
4. Ensure both manifests stay in sync (CI validates this).
5. Open a pull request.

---

## License

MIT — see [LICENSE](./LICENSE) for details.
