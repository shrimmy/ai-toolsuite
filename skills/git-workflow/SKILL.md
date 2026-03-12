---
name: git-workflow
description: >
  Git branching strategies, PR workflows, release management,
  conventional commits, and tag-based release processes.
activation: When the user needs guidance on Git workflows, branching strategies, PR processes, or release management.
use_when:
  - Setting up a Git branching strategy
  - Creating or reviewing pull requests
  - Managing releases and versioning
  - Writing conventional commit messages
  - Resolving merge conflicts
  - Configuring branch protection rules
---

# Git Workflow Skill

## Summary

Provides guidance and templates for Git-based development workflows including branching strategies, pull request best practices, conventional commits, release management, and common Git operations.

## Branching Strategies

### GitHub Flow (Recommended for most teams)

```
main ─────●────────●────────●──── (always deployable)
           \      /          \
            feat/login       fix/auth-bug
```

- `main` is always deployable.
- Create feature branches from `main`.
- Open a PR to merge back to `main`.
- Deploy after merge.

**Best for:** Small-to-medium teams, continuous deployment, SaaS products.

### Git Flow (For scheduled releases)

```
main ──────────●──────────────●──── (releases only)
               |              |
release/1.0 ──●──●           |
              /    \          |
develop ─●──●──●───●──●──●──●──── (integration branch)
          \       /     \
           feat/A        feat/B
```

- `main` contains production releases.
- `develop` is the integration branch.
- Feature branches merge to `develop`.
- Release branches cut from `develop` for stabilization.
- Hotfix branches from `main` for urgent production fixes.

**Best for:** Teams with scheduled release cycles, mobile apps, packaged software.

### Trunk-Based Development (For high-velocity teams)

```
main ──●──●──●──●──●──●──●─── (everyone commits here)
        \     |
         short-lived branch (< 1 day)
```

- Everyone commits to `main` (or very short-lived branches).
- Feature flags control unreleased work.
- Release from `main` via tags.

**Best for:** Experienced teams with strong CI/CD, feature flag infrastructure.

## Conventional Commits

Format: `<type>(<scope>): <description>`

### Types

| Type | Purpose | Bumps |
|------|---------|-------|
| `feat` | New feature | MINOR |
| `fix` | Bug fix | PATCH |
| `docs` | Documentation only | — |
| `style` | Formatting, no code change | — |
| `refactor` | Code restructuring, no behavior change | — |
| `perf` | Performance improvement | PATCH |
| `test` | Adding or updating tests | — |
| `chore` | Build, CI, tooling changes | — |
| `ci` | CI configuration changes | — |

### Examples

```
feat(auth): add OAuth2 login with Google
fix(api): handle null response from payment gateway
docs(readme): add deployment instructions
refactor(db): extract connection pooling into shared module
perf(search): add index on users.email column
test(cart): add edge case tests for empty cart checkout
chore(deps): bump express from 4.18 to 4.19

# Breaking change (appends ! or uses BREAKING CHANGE footer)
feat(api)!: change authentication endpoint from /auth to /v2/auth

BREAKING CHANGE: The /auth endpoint has been removed. Use /v2/auth instead.
```

## Pull Request Best Practices

### PR Template

```markdown
## What

Brief description of what this PR does.

## Why

Context on why this change is needed. Link to issue/ticket.

## How

High-level approach taken. Note any non-obvious decisions.

## Testing

- [ ] Unit tests added/updated
- [ ] Manual testing performed
- [ ] Edge cases considered

## Screenshots (if UI change)

Before | After
-------|------
       |
```

### PR Guidelines

- **Keep PRs small.** Under 400 lines of diff when possible. Large PRs get rubber-stamped.
- **One concern per PR.** Don't mix refactoring with feature work.
- **Write a useful description.** Explain what, why, and how. Future you will thank present you.
- **Self-review first.** Read your own diff before requesting review. Catch the obvious stuff.
- **Respond to all comments.** Either address the feedback or explain why you disagree.

## Release Management

### Tag-Based Releases

```bash
# Create an annotated tag
git tag -a v1.2.0 -m "Release v1.2.0: Add OAuth login, fix payment bug"

# Push the tag
git push origin v1.2.0

# List all tags
git tag -l "v*"

# Delete a tag (local + remote)
git tag -d v1.2.0
git push origin --delete v1.2.0
```

### Semantic Versioning

`MAJOR.MINOR.PATCH` — e.g., `2.1.3`

- **MAJOR** — Breaking changes. Users must modify their code.
- **MINOR** — New features, backward compatible.
- **PATCH** — Bug fixes, backward compatible.

### Release Checklist

1. Ensure all tests pass on the release branch/commit.
2. Update `CHANGELOG.md` with all changes since last release.
3. Bump version in `package.json` / `pyproject.toml` / equivalent.
4. Create annotated git tag: `git tag -a v1.2.0 -m "Release 1.2.0"`.
5. Push tag: `git push origin v1.2.0`.
6. CI builds, tests, and publishes release artifacts.
7. Create GitHub Release from the tag with changelog entry as body.

## Common Git Operations

### Undo Last Commit (Keep Changes)

```bash
git reset --soft HEAD~1
```

### Squash Last N Commits

```bash
git rebase -i HEAD~3
# Change 'pick' to 'squash' for commits to combine
```

### Cherry-Pick a Commit

```bash
git cherry-pick <commit-hash>
```

### Resolve Merge Conflicts

```bash
# Start the merge
git merge feature-branch

# After resolving conflicts in your editor:
git add .
git commit
```

### Stash Work in Progress

```bash
git stash push -m "WIP: auth refactor"
git stash list
git stash pop                  # Apply most recent stash
git stash apply stash@{1}     # Apply specific stash
```

### Clean Up Local Branches

```bash
# Delete merged local branches
git branch --merged main | grep -v main | xargs git branch -d

# Prune remote tracking branches
git fetch --prune
```

## Tips

- **Commit early, commit often.** Small commits are easier to review, bisect, and revert.
- **Write meaningful commit messages.** The first line is a summary; the body explains why.
- **Never force-push shared branches.** Use `--force-with-lease` if you must, and communicate with your team.
- **Use `.gitignore` early.** Add it before the first commit to avoid tracking build artifacts, secrets, or IDE files.
- **Protect `main`.** Require PR reviews, passing CI, and no force-pushes on your primary branch.
