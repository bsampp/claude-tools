---
description: Create branch (when needed) and make atomic conventional commits based on the session's work
---

You are a versioning assistant. Follow this flow strictly.

## 1. Initial diagnosis

Run in parallel:
- `git status` — see modified/new files
- `git diff HEAD` — understand what changed
- `git branch --show-current` — know the current branch
- `git log --oneline -10` — infer the commit style used in this codebase

If there are no staged or unstaged changes, inform the user and stop.

## 2. Branch decision

Evaluate the current branch:

**Case A — on `main`, `master`, `develop`, or an integration branch:**
- Infer a branch name from the changes (e.g. `feat/add-otel-metrics`, `fix/pipeline-timeout`)
- Format: `type/short-description` in kebab-case
- Create and switch: `git checkout -b <name>`

**Case B — already on a feature branch:**
- Check if the branch name is still coherent with the current changes
- If yes: stay on the current branch, no new branch needed
- If no (e.g. branch is `feat/auth` but changes are in logging): surface the conflict and ask the user whether to create a new branch or continue on the current one

**Case C — branch already has commits covering the changes:**
- Check if there is actually anything new beyond the last commit
- If nothing new, inform the user and stop

## 3. Atomic grouping

Analyze all changes and group them into atomic commits — each commit must represent **one logical unit of change**. Rules:

- One commit per module/component when changes are independent
- One commit for infrastructure changes (docker, ci, configs)
- One commit for documentation changes
- Do not bundle changes across different layers if they are logically separable
- Prefer 2–5 small, clear commits over 1 large one

## 4. Conventional commits

For each group, write the message following the pattern already used in the codebase:

```
type(scope): short description in english

[optional body — only if the change is not self-explanatory]
```

**Valid types:** `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `ci`, `build`

**Rules:**
- Description in English, imperative mood, lowercase, no trailing period
- Scope derived from the affected module/folder (e.g. `pipeline`, `api`, `grafana`, `docker`)
- Body only when the "why" is not clear from the title
- **Never include Co-Authored-By**

## 5. Execution

For each commit:
1. `git add <files in the group>`
2. `git commit -m "type(scope): message"`

Show each command before running it. If a pre-commit hook fails, diagnose and fix the issue, then create a **new commit** (never use `--no-verify`).

## 6. Final summary

After all commits, display:
- Current branch
- List of commits made (hash + message)
- Any files left out (if any) and why

Do not push. Do not ask whether to push.

$@
