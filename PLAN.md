# Plan: Implement Craig's AI Toolsuite

## TL;DR

Scaffold a dual-platform AI plugin repository containing curated agents and skills, installable on both GitHub Copilot CLI and Claude Code. The repo uses two small manifest files pointing to shared `agents/` and `skills/` directories. Phase 1 delivers 4 agents, 3 skills, manifests, README, LICENSE, and a CI sync check.

---

## Phase 1 — Scaffolding & Manifests

1. Create `.github/plugin/plugin.json` — Copilot CLI manifest, referencing agents and skills via relative paths (`../../agents/...`, `../../skills/...`) as specified in CONCEPT.md.
2. Create `.claude-plugin/plugin.json` — Claude Code manifest, referencing the same content via `../agents/...` and `../skills/...` paths.
3. Create `README.md` — user-facing docs covering installation (both platforms), available agents/skills, local dev workflow, and contributing guidelines.
4. Create `LICENSE` — MIT license file.
5. Create `CHANGELOG.md` — initial v1.0.0 entry.

*Steps 1–5 are independent and can run in parallel.*

---

## Phase 2 — Core Agents (v1.0)

Create four agent files in `agents/`, each following the `.agent.md` pattern (YAML frontmatter with name, description, role, when_to_use + markdown body with persona instructions):

6. `agents/code-reviewer.agent.md` — High-signal code review focused on bugs, security, logic, performance, and edge cases. Explicitly ignores formatting/style nitpicks.
7. `agents/architect.agent.md` — System design & architecture agent. Trade-off analysis, component diagrams, technology selection guidance.
8. `agents/debugger.agent.md` — Root-cause analysis specialist. Systematic hypothesis-driven debugging, log analysis, reproduction steps.
9. `agents/doc-writer.agent.md` — Documentation generation agent. API docs, READMEs, inline docs, consistent tone and structure.

*Steps 6–9 are independent and can run in parallel. They depend on the `agents/` directory existing (trivially created with step 6).*

---

## Phase 3 — Core Skills (v1.0)

Create three skill directories in `skills/`, each with a `SKILL.md` following the YAML frontmatter + progressive disclosure pattern:

10. `skills/webapp-testing/SKILL.md` — Playwright-based browser testing. Screenshot capture, DOM inspection, browser log analysis, headless CI support.
11. `skills/git-workflow/SKILL.md` — Git branching strategies, PR workflows, release management, conventional commits, tag-based releases.
12. `skills/skill-creator/SKILL.md` — Meta-skill for authoring new SKILL.md files. Template generation, frontmatter validation, best practices.

*Steps 10–12 are independent and can run in parallel.*

---

## Phase 4 — CI & Quality

13. Create `.github/workflows/validate-manifests.yml` — CI workflow that validates both manifests exist, are valid JSON, and reference the same set of agents/skills (sync check mentioned in CONCEPT.md cross-platform notes).
14. Create `.github/workflows/lint-skills.yml` *(optional, parallel with 13)* — Validate that every `SKILL.md` has required YAML frontmatter fields (name, description, activation/use_when).

---

## Relevant Files

- `.github/plugin/plugin.json` — Copilot CLI manifest; create per CONCEPT.md example, listing all 4 agents and 3 skills with `../../` relative paths.
- `.claude-plugin/plugin.json` — Claude Code manifest; create per CONCEPT.md example, using `../` relative paths and directory-level skills reference.
- `agents/code-reviewer.agent.md` — Follow agent design pattern from CONCEPT.md (YAML frontmatter: name, description, role, when_to_use).
- `agents/architect.agent.md` — Same pattern, architecture focus.
- `agents/debugger.agent.md` — Same pattern, debugging focus.
- `agents/doc-writer.agent.md` — Same pattern, documentation focus.
- `skills/webapp-testing/SKILL.md` — Follow skill design pattern from CONCEPT.md (YAML frontmatter: name, description, activation, use_when).
- `skills/git-workflow/SKILL.md` — Same pattern, git workflow focus.
- `skills/skill-creator/SKILL.md` — Same pattern, meta skill-authoring focus.
- `README.md` — Installation, usage, agent/skill catalog, contributing.
- `LICENSE` — MIT license.
- `CHANGELOG.md` — Version history starting at v1.0.0.
- `.github/workflows/validate-manifests.yml` — CI manifest sync validation.

---

## Verification

1. **JSON validity** — Run `python -m json.tool` (or equivalent) on both `plugin.json` files to confirm valid JSON.
2. **Path resolution** — From each manifest's directory, verify every relative path resolves to an existing file/directory.
3. **Manifest sync** — Confirm both manifests reference the exact same set of agents and skills (accounting for path prefix differences).
4. **YAML frontmatter** — Verify each `.agent.md` and `SKILL.md` has valid YAML frontmatter with required fields.
5. **Local install test (Copilot CLI)** — Run `/plugin install ./` and verify `/skills` and `/agent` list the expected items.
6. **Local install test (Claude Code)** — Run `/plugin install ./` and verify `/skills` lists namespaced skills.
7. **README completeness** — Confirm README covers installation for both platforms, lists all agents/skills, and includes local dev instructions.

---

## Decisions

- **Scope: Phase 1 only.** This plan covers v1.0 (4 agents, 3 skills). Phase 2 skills (code-migration, perf-analysis) and agents (security-audit, test-generator, api-designer) are deferred to a future plan.
- **No hooks/scripts yet.** The `hooks/` and `scripts/` directories from CONCEPT.md are Phase 3 and excluded from this plan.
- **MIT license** as recommended in CONCEPT.md.
- **CI validates manifest sync** to catch drift between the two platform manifests.
- **Agent content is opinionated.** Each agent will have substantive system-prompt-style instructions (not just stubs), following the code-reviewer example in CONCEPT.md.

---

## Further Considerations

1. **Skill depth vs. breadth** — Should v1.0 skills be fully fleshed out with detailed procedures, tips, and examples, or minimal viable versions to ship faster? *Recommendation: Fully fleshed out — the value proposition is curated quality.*
2. **Author metadata** — The CONCEPT.md uses placeholder email `craig@example.com`. This should be updated to real contact info before publishing.
3. **Claude Code `skills` field** — CONCEPT.md shows `"skills": "../skills/"` (directory reference) vs Copilot's explicit array. Confirm Claude Code supports directory-level discovery, or switch to explicit array for safety.
