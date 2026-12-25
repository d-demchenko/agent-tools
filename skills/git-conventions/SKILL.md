---
name: git-conventions
description: Rules for git commit messages, commit contents, and branch names. Use this skill every time you create, amend, squash, split, or reword a commit, suggest a commit message, or create or rename a branch, even if the user only says "commit this", "закоммить", "сделай коммит", or "создай ветку" and does not mention conventions.
---

# Git conventions

If the repository explicitly defines its own rules (CLAUDE.md, CONTRIBUTING, commitlint config), they take precedence over these.

## Commits

### Format

```
<type>(<scope>)[!]: <description>

<body>
```

Only the type and description are required. A blank line separates the body from the header.

### Header

The whole line is at most 72 characters, including the type, scope, and punctuation.

- **Type**: one of the types listed below.
- **Scope** (optional): the part of the project affected, such as a module or package. Use one short lowercase word. Omit it when the change does not belong to a single part.
- **`[!]`** (optional): written literally, brackets included, right before the colon when the change is breaking, meaning that people who use the code must change something on their side after updating.
- **Description**: what the commit does. Use the imperative mood, start with a lowercase letter, and do not end with a period.

Name the specific change: `fix(cart): keep discount after quantity change`, not `fix: fix bug`.

If the header exceeds 72 characters, first cut unnecessary words, then move details to the body. If it lists several unrelated changes, split the commit.

### Types

| Type | Use for |
| --- | --- |
| `feat` | a new feature |
| `fix` | a bug fix |
| `refactor` | a code change that keeps behavior the same |
| `perf` | a speed or resource usage improvement |
| `docs` | documentation only |
| `test` | tests only |
| `style` | formatting only |
| `build` | build system and dependencies |
| `ci` | CI configuration |
| `chore` | maintenance that fits no other type |
| `revert` | reverting an earlier commit |

Choose the type by the purpose of the change, not by the files it touches: a bug fix that comes with a test is a `fix`.

### Body

By default, write no body. Add one when at least one of these is true:

- the header does not convey the substance of all the changes;
- the changes are large enough that the header alone does not explain them.

Say what changed and why. Do not walk through the diff file by file or repeat the header, since the reader already has both. A short list works well for several distinct changes. Wrap lines at about 72 characters.

If the header has `[!]` but does not make clear what breaks and what to do about it, explain that in the body.

### Language

Write the description and body in the language used in the repository's history, or in English if there is no history. Types are always in English.

### Examples

The header is enough:

```
fix(auth): reject expired refresh tokens
```

```
docs: add local setup instructions
```

A body is needed:

```
feat(export): add CSV export for orders

Managers copied orders into spreadsheets by hand. The export uses the
filters currently applied to the list.

- Stream rows so that large exports do not run out of memory
- Limit access to users with the manager role
```

A breaking change:

```
feat(api)[!]: return order amounts in cents

Fractional amounts caused rounding errors in clients. The `amount` field
is now an integer number of cents; clients must divide it by 100 before
display.
```

### Workflow

1. Look at `git status`, the diff, and recent commits.
2. Decide whether this is one logical change. Put unrelated changes in separate commits so that each can be reviewed and reverted on its own.
3. Stage only the files that belong to the commit, naming them explicitly. Leave unrelated changes alone and tell the user about them.
4. Decide whether to create a new commit or amend the last one (see below).
5. Write the header, check its length, and decide whether a body is needed.

### Amending

To keep the history clean, amend the last commit instead of adding a new one when the changes are related to it and make no sense as a separate commit: a missed file, a typo, a fix to code that the commit itself introduced. If the changes stand on their own, create a new commit.

After amending, check that the message still describes the whole commit, and update it if not.

If the commit has already been pushed, update the remote branch with `git push --force-with-lease`. Unlike `--force`, it refuses to overwrite commits that someone else has pushed in the meantime. If it is rejected, look at what changed on the remote and tell the user instead of forcing the push.

## Branches

### Naming

```
<type>/<description>
<type>/<issue-id>-<description>
```

- Use the same types as for commits.
- Write the description as 2–5 lowercase English words joined with hyphens.
- Include the issue ID when it is known, exactly as the tracker writes it. Do not invent one.

Examples: `feat/order-csv-export`, `fix/SHOP-142-expired-refresh-token`.

### Working with branches

- Keep one task per branch.
- Create a new branch from the up-to-date default branch unless the user names another base. The local copy may be behind, so if there is a remote, run `git fetch` first and branch from the remote version: `git switch --no-track -c <branch> origin/<default>`. Uncommitted changes move to the new branch with you. If git refuses because they conflict with newer commits, branch from the current commit and tell the user.
- Do not commit directly to the default branch unless the user asked for it; create a branch first. The first commit in an empty repository is an exception.
- Amending and force pushing are fine in a task branch, as described in "Amending". Do not force push to the default branch unless the user asks, because other people's work is based on it.
- Do not delete branches unless the user asks.
