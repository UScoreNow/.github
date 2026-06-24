# Contributing to UScoreNow

These guidelines apply to **every repository owned by the UScoreNow organization**.
They define how we branch, commit, open pull requests, and ship releases.

> Language policy at a glance:
> - **Pull request** titles, descriptions and comments: **Spanish**.
> - **Branch names**: **English**.
> - **Code comments**: **English**.
> - **Commit messages**: **English** (Conventional Commits).
> - Everything else: **English** takes precedence over Spanish.

---

## Branching model

Two long-lived branches:

- **`main`** - production. Always releasable. Receives merges **only from `dev`** via PR.
  Merging into `main` triggers an automated release.
- **`dev`** - integration. Receives all day-to-day work via PR.

Short-lived working branches, created **from `dev`** and merged **back into `dev`** through a PR:

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feature/` | New functionality | `feature/user-onboarding` |
| `fix/` | Bug fix | `fix/login-redirect-loop` |
| `refactor/` | Code change without behavior change | `refactor/extract-auth-service` |
| `update/` | Dependency bumps, config, chores, content | `update/bump-astro-5` |

Rules:

- Branch names are in **English**, lowercase, words separated by hyphens (`kebab-case`).
- Never commit directly to `main` or `dev`; both are protected.
- Keep working branches focused and short-lived. One topic per branch.

### Flow

```
feature/* ─┐
fix/*      ├─ PR ─▶ dev ─ PR ─▶ main ─▶ automated release
refactor/* │
update/*  ─┘
```

---

## Commit messages: Conventional Commits

All commit messages are written in **English** and follow the
[Conventional Commits](https://www.conventionalcommits.org/) specification.
This is what drives automated versioning and the changelog.

### Format

```
<type>(<optional scope>): <short description>

<optional body>

<optional footer(s)>
```

- Use the **imperative mood** in the description ("add", not "added"/"adds").
- Keep the subject line under ~72 characters, no trailing period.

### Types

| Type | Use for | Version impact |
| --- | --- | --- |
| `feat` | A new feature | minor (`0.x.0`) |
| `fix` | A bug fix | patch (`0.0.x`) |
| `refactor` | Code change that neither fixes a bug nor adds a feature | patch |
| `perf` | Performance improvement | patch |
| `docs` | Documentation only | none |
| `style` | Formatting, whitespace, no code change | none |
| `test` | Adding or fixing tests | none |
| `build` | Build system or dependencies | none |
| `ci` | CI configuration | none |
| `chore` | Maintenance, tooling, no production code change | none |
| `revert` | Reverts a previous commit | patch |

### Breaking changes

Append `!` after the type/scope **and/or** add a `BREAKING CHANGE:` footer.
This produces a major version bump (`x.0.0`).

```
feat(api)!: drop support for v1 auth tokens

BREAKING CHANGE: clients must migrate to Bearer pat_ tokens.
```

### Examples

```
feat(auth): add password reset flow
fix(player): prevent crash when score is null
refactor(db): extract query builder into its own module
perf(list): memoize row rendering
docs(readme): add local setup instructions
update(deps): bump supabase-js to v2.45
chore(release): 1.4.0
```

---

## Pull requests

PRs are how every change reaches `dev`, and how `dev` reaches `main`.

- **Title and description are written in Spanish.** Be explicit about the *what*
  and the *why*, not just the *how*.
- Reference related issues (`Closes #12`).
- Keep PRs scoped to a single topic; split unrelated changes.
- The PR title should still summarize the change clearly; the underlying commits
  follow Conventional Commits (English).

### Suggested PR description template (Spanish)

```markdown
## Qué
Breve resumen de los cambios.

## Por qué
Motivo o problema que resuelve.

## Cómo probarlo
Pasos para verificar el cambio.

## Notas
Cualquier consideración adicional (breaking changes, migraciones, etc.).
```

---

## Code comments

Code comments are written in **English**, regardless of the PR language.
Comment intent and non-obvious decisions, not what the code already says.

---

## Releases

Releases are automated with
[release-please](https://github.com/googleapis/release-please-action):

1. Work merges into `dev` via PR.
2. `dev` is merged into `main` via PR.
3. On push to `main`, release-please opens (or updates) a **release PR** that
   bumps the version and updates `CHANGELOG.md` based on the Conventional Commits
   since the last release.
4. Merging that release PR creates the **git tag** and the **GitHub Release**.

Because versioning is derived from commit messages, **writing correct
Conventional Commits is required** - it is what determines the next version.

---

## Branch protection

`main` and `dev` are protected:

- No direct pushes; changes land through pull requests.
- **No approvals are required** (single-maintainer setup for now).

---

## TL;DR

1. Branch off `dev` using `feature|fix|refactor|update/<name>` (English).
2. Commit in English using Conventional Commits.
3. Open a PR into `dev` with a Spanish title and description.
4. Periodically merge `dev` into `main` via PR to cut an automated release.
