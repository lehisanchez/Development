# Conventional Commits
 
This repository follows **Conventional Commits 1.0.0** (https://www.conventionalcommits.org/en/v1.0.0/).
Every commit an agent creates MUST follow these rules. Commit history drives changelog generation and
semantic version bumps, so malformed messages break the release process.
 
---
 
## 1. Commit Message Format
 
```
<type>[optional scope][!]: <description>
 
[optional body]
 
[optional footer(s)]
```
 
Rules:
 
- The header is `type`, optional `(scope)`, optional `!`, then `: ` (colon + one space), then the description.
- The description is a short imperative summary: `add`, `fix`, `remove` — not `added` / `fixes`.
- Lowercase the type, scope and description start. Keep the header ≤ 72 characters. No trailing period.
- The body is optional. It starts one blank line after the header. Explain *what* and *why*, not *how*.
- Footers are optional. They start one blank line after the body and use git-trailer format:
  `Token: value` or `Token #value`. Use hyphens instead of spaces in tokens (`Reviewed-by`, `Refs`).
  The only exception is `BREAKING CHANGE`.
- `BREAKING CHANGE` MUST be uppercase. `BREAKING-CHANGE` is an accepted synonym.
- Types, scopes and other footer tokens are case-insensitive, but use lowercase consistently.
 
---
 
## 2. Types
 
| Type       | Use for                                                    | SemVer effect |
|------------|------------------------------------------------------------|---------------|
| `feat`     | New capability for users or API consumers                  | MINOR         |
| `fix`      | Bug fix                                                    | PATCH         |
| `perf`     | Performance improvement with no behavior change            | none          |
| `refactor` | Code restructuring with no behavior change                 | none          |
| `test`     | Adding or fixing tests only                                | none          |
| `docs`     | Documentation only (README, guides, code comments)         | none          |
| `style`    | Formatting only (linter autofix, whitespace, semicolons)   | none          |
| `build`    | Build system, packaging, dependencies, lockfiles           | none          |
| `ci`       | CI/CD pipeline configuration                               | none          |
| `chore`    | Maintenance that fits nothing above                        | none          |
| `revert`   | Reverting a previous commit (see §6)                       | depends       |
 
Any type with `!` or a `BREAKING CHANGE:` footer triggers a **MAJOR** bump.
 
---
 
## 3. Scopes
 
A scope is a noun in parentheses naming the part of the codebase affected: `feat(parser): ...`.
 
- Use a scope when the change is contained to one area. Omit it for cross-cutting changes.
- Derive scopes from the project's structure: module, package, service, layer or feature
  (e.g. `api`, `cli`, `ui`, `auth`, `db`, `parser`, `deps`, `config`).
- In a monorepo, use the package or app name as the scope (`fix(web-client): ...`).
- Reuse scopes already present in `git log` before inventing new ones. If the project defines an
  allowed-scope list (commitlint config, CONTRIBUTING.md), use only those.
 
---
 
## 4. Breaking Changes
 
Mark a commit as breaking (`!` and/or a `BREAKING CHANGE:` footer) when consumers must change something
to keep working. Common cases:
 
- Removing or renaming a public function, class, CLI flag, endpoint, or config key.
- Changing function signatures, return types, response shapes, status codes, or default behavior.
- Changing a database schema, file format, or message/event payload that others read.
- Adding a required environment variable, config value, or manual migration step.
- Dropping support for a runtime, language, OS, or platform version.
 
Use a footer whenever the break needs explanation or migration steps:
 
```
feat(api)!: remove v1 orders endpoint
 
BREAKING CHANGE: GET /api/v1/orders is removed. Clients must use
GET /api/v2/orders, which uses cursor-based pagination.
```
 
---
 
## 5. Examples
 
```
feat(auth): add OAuth login with GitHub
```
 
```
fix(parser): handle empty input without throwing
```
 
```
perf(search): cache compiled regex patterns
```
 
```
fix(worker): retry sync on network timeout
 
The upstream API intermittently times out under load. Retry with
exponential backoff up to 5 attempts instead of failing immediately.
 
Refs: #482
```
 
```
refactor!: drop support for Node 18
 
BREAKING CHANGE: Node 20 or later is now required.
```
 
```
build(deps): bump lodash from 4.17.20 to 4.17.21
```
 
```
docs: correct spelling in CHANGELOG
```
 
```
ci: cache dependencies in test workflow
```
 
---
 
## 6. Agent Workflow Rules
 
1. **One logical change per commit.** If a change fits more than one type, split it into separate commits.
   - Keep dependency manifests and lockfiles together in one commit.
   - Commit generated artifacts (schemas, snapshots, bindings) with the change that produced them.
   - Don't mix formatting-only changes (`style`) with behavior changes.
2. **Pick the type by the effect on users/consumers,** not by which files changed.
3. **Tests that accompany a change go in the same commit** as that change. Use `test:` only when the
   commit contains tests alone.
4. **Before committing**, run the project's test, lint and build commands and commit only when they pass.
5. **Reverts:** the spec does not define reverts. Use this convention:
   ```
   revert: let us never again speak of the noodle incident
 
   Refs: 676104e, a215868
   ```
6. **Wrong type before release:** fix it with an interactive rebase on the unpublished branch. Never
   rewrite history already pushed to a shared branch without approval.
7. **Squash merges:** if PRs are squash-merged, the PR title becomes the commit header and MUST follow
   this format. Write PR titles accordingly.
8. **Reference issues in footers**, not in the header: `Refs: #123`, `Closes: #123`.
9. **Pre-1.0 development:** treat the project as if it were already released. Apply the same rules.
10. **Custom extensions** to this convention (new types or footer tokens) must be documented in this file.
 
---
 
## 7. Tooling (set up if missing; do not add without being asked)
 
- **Commit linting:** `commitlint` with `@commitlint/config-conventional`, run from a `commit-msg` hook
  (husky, lefthook, pre-commit, or overcommit, depending on the ecosystem).
- **CI check:** lint commit messages and/or PR titles on every pull request.
- **Releases and changelog:** release-please, semantic-release, or conventional-changelog. These read
  commit history to generate `CHANGELOG.md`, bump the version, and create tags and releases.
- Commits with non-standard types are not invalid; release tools simply ignore them. Prefer the types in §2.
 
---
 
## 8. Quick Checklist
 
- [ ] Header matches `type(scope)!: description`
- [ ] Type is from §2; scope follows §3
- [ ] Description is imperative, lowercase, ≤ 72 chars, no period
- [ ] Blank line before body and before footers
- [ ] Breaking change flagged with `!` and/or uppercase `BREAKING CHANGE:` footer
- [ ] One logical change; tests and lockfiles included where relevant
- [ ] Tests, linters and build pass
 
