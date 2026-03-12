---
name: skill-creator
description: >
  Meta-skill for authoring new SKILL.md files.
  Template generation, frontmatter validation, and best practices for writing effective skills.
activation: When the user wants to create a new skill, write a SKILL.md file, or learn the skill authoring format.
use_when:
  - Creating a new skill definition
  - Writing or editing a SKILL.md file
  - Generating a skill template
  - Understanding the SKILL.md format and best practices
---

# Skill Creator Skill

## Summary

A meta-skill that helps you create well-structured, effective `SKILL.md` files following the standard format recognized by GitHub Copilot CLI, Claude Code, Codex CLI, and the Agent Skills Marketplace.

## SKILL.md Format

Every skill is a single `SKILL.md` file inside a named directory:

```
skills/
└── my-skill/
    └── SKILL.md
```

### Required Structure

```markdown
---
name: my-skill
description: >
  One-to-three sentence description of what this skill does
  and when it's useful.
activation: When the user needs to [primary use case].
use_when:
  - First trigger scenario
  - Second trigger scenario
  - Third trigger scenario
---

# Skill Title

## Summary
Brief overview paragraph.

## Procedure
Step-by-step instructions.

## Tips
Practical advice and gotchas.
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier. Lowercase, hyphenated. Must match the directory name. |
| `description` | Yes | What the skill does. 1–3 sentences. Used for discovery and ranking. |
| `activation` | Yes | Natural language condition for when the skill should activate. |
| `use_when` | Yes | Array of specific trigger scenarios. Helps the AI decide when to invoke the skill. |

## Procedure: Creating a New Skill

### Step 1 — Choose a Name

Pick a concise, descriptive, hyphenated name:

- **Good:** `webapp-testing`, `git-workflow`, `api-design`
- **Bad:** `my_cool_skill`, `TestingStuff`, `skill1`

### Step 2 — Write the Frontmatter

```yaml
---
name: api-design
description: >
  Guidance for designing RESTful and GraphQL APIs.
  Covers endpoint naming, versioning, error handling, and documentation.
activation: When the user is designing or reviewing an API.
use_when:
  - Designing REST API endpoints
  - Structuring GraphQL schemas
  - Defining error response formats
  - Planning API versioning strategies
---
```

**Tips for good frontmatter:**

- `description` should be specific enough to differentiate from other skills. Avoid vague statements like "helps with coding."
- `activation` should be a single, clear condition.
- `use_when` should list 3–6 concrete scenarios. These are the triggers the AI uses to decide whether to invoke the skill.

### Step 3 — Write the Body

Follow the **progressive disclosure** pattern:

1. **Summary** — One paragraph: what, who, when.
2. **Prerequisites** — Tools, versions, or setup required (if any).
3. **Procedure** — Numbered steps with code examples. This is the core of the skill.
4. **Tips** — Practical advice, common pitfalls, and best practices.
5. **Common Issues** *(optional)* — Table of problems and solutions.

### Step 4 — Add Code Examples

Every procedure step should include a runnable code example:

```markdown
### 3. Configure Authentication

```javascript
// middleware/auth.js
const jwt = require('jsonwebtoken');

function authenticate(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'Token required' });

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch (err) {
    res.status(401).json({ error: 'Invalid token' });
  }
}
`` `
```

### Step 5 — Validate

Verify your skill has:

- [ ] Valid YAML frontmatter (no syntax errors)
- [ ] All four required fields (`name`, `description`, `activation`, `use_when`)
- [ ] `name` matches the directory name
- [ ] Summary section explaining the skill's purpose
- [ ] Procedure with numbered, actionable steps
- [ ] Code examples with language tags for syntax highlighting
- [ ] No broken markdown (check heading levels, code fences, lists)

## Skill Template

Use this template to create a new skill:

```markdown
---
name: SKILL_NAME
description: >
  DESCRIPTION
activation: ACTIVATION_CONDITION
use_when:
  - SCENARIO_1
  - SCENARIO_2
  - SCENARIO_3
---

# SKILL_TITLE

## Summary

OVERVIEW

## Prerequisites

- REQUIREMENT_1
- REQUIREMENT_2

## Procedure

### 1. FIRST_STEP

EXPLANATION

`` `LANGUAGE
CODE_EXAMPLE
`` `

### 2. SECOND_STEP

EXPLANATION

`` `LANGUAGE
CODE_EXAMPLE
`` `

## Tips

- TIP_1
- TIP_2
- TIP_3

## Common Issues

| Problem | Solution |
|---------|----------|
| ISSUE_1 | FIX_1 |
| ISSUE_2 | FIX_2 |
```

## Tips

- **Be specific over general.** A skill that's great at one thing is more useful than one that's mediocre at many things.
- **Write for the AI, not just humans.** The `use_when` triggers and `activation` condition are how the AI decides to invoke your skill. Make them precise.
- **Test activation.** After creating a skill, test that it activates correctly by asking questions that should trigger it.
- **Keep skills focused.** If a skill covers too many topics, split it into multiple skills.
- **Update, don't duplicate.** If an existing skill partially covers your topic, extend it rather than creating a near-duplicate.
- **Use real-world examples.** Abstract examples are less useful than concrete, copy-paste-ready code.
