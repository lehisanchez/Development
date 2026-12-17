# Conventional Commits for this project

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
- The body is optional. It starts one blank line after the header. Use it to explain *what* and *why*, not *how*.
- Footers are optional. They start one blank line after the body and use git-trailer format:
  `Token: value` or `Token #value`. Use hyphens instead of spaces in tokens (`Reviewed-by`, `Refs`).
  The only exception is `BREAKING CHANGE`.
- `BREAKING CHANGE` MUST be uppercase. `BREAKING-CHANGE` is an accepted synonym.

---

## 2. Types

| Type       | Use for                                                        | SemVer effect |
|------------|----------------------------------------------------------------|---------------|
| `feat`     | New user-facing or API-facing capability                       | MINOR         |
| `fix`      | Bug fix                                                        | PATCH         |
| `perf`     | Performance improvement (N+1 fixes, caching, indexes)          | none          |
| `refactor` | Code change with no behavior change                            | none          |
| `test`     | Adding or fixing specs/tests only                              | none          |
| `docs`     | README, AGENTS.md, API docs                                    | none          |
| `style`    | Formatting only (RuboCop autocorrect, whitespace)              | none          |
| `build`    | Gemfile/Gemfile.lock, package.json, Dockerfile, asset pipeline | none          |
| `ci`       | GitHub Actions, CircleCI, other CI config                      | none          |
| `chore`    | Maintenance that fits nothing above (rake tasks, .gitignore)   | none          |
| `revert`   | Reverting a previous commit (see §6)                           | depends       |

Any type with `!` or a `BREAKING CHANGE:` footer triggers a **MAJOR** bump.

---

## 3. Rails Scopes

Use a scope when the change is contained to one area. Prefer these scopes:

| Scope         | Covers                                                    |
|---------------|-----------------------------------------------------------|
| `models`      | `app/models`, concerns used by models, validations        |
| `controllers` | `app/controllers`, strong params, filters                 |
| `views`       | `app/views`, layouts, partials, view components           |
| `helpers`     | `app/helpers`                                             |
| `jobs`        | `app/jobs`, Active Job / Sidekiq / Solid Queue workers    |
| `mailers`     | `app/mailers` and mailer views                            |
| `channels`    | Action Cable                                              |
| `db`          | Migrations, `db/schema.rb`, `db/structure.sql`, seeds     |
| `routes`      | `config/routes.rb`                                        |
| `api`         | API controllers, serializers, versioned endpoints         |
| `auth`        | Authentication / authorization (Devise, Pundit, etc.)     |
| `assets`      | JS, CSS, Stimulus, Turbo, importmap, jsbundling           |
| `config`      | `config/` (environments, initializers, credentials setup) |
| `deps`        | Gem or npm dependency changes (with `build`)              |
| `specs`       | Test suite infrastructure (with `test`)                   |

A feature/domain name (e.g. `billing`, `checkout`, `users`) is also acceptable and often clearer than a
layer name when a change spans several layers of one feature. Be consistent within a PR.

---

## 4. Breaking Changes in a Rails App

Mark a commit as breaking (`!` and/or `BREAKING CHANGE:` footer) when it:

- Removes or renames a public route, path helper, or API endpoint.
- Changes an API response shape, status code, or required request params.
- Drops or renames a database column/table that external consumers, reports or other services read.
- Requires a manual deploy step (new required ENV var or credential, data backfill, irreversible migration).
- Raises the minimum Ruby or Rails version, or removes support for one.
- Changes behavior that integrators or users depend on (webhook payloads, background job arguments
  already enqueued in production).

Always use a footer when a breaking change needs explanation or migration steps:

```
feat(api)!: remove v1 orders endpoint

BREAKING CHANGE: GET /api/v1/orders is removed. Clients must use
GET /api/v2/orders, which paginates with cursor-based params.
```

---

## 5. Examples

```
feat(models): add soft delete to Project
```

```
fix(controllers): permit :time_zone in UsersController#user_params
```

```
perf(db): add composite index on orders (account_id, created_at)
```

```
fix(jobs): retry InvoiceSyncJob on Net::ReadTimeout

The Stripe API intermittently times out under load. Retry with
exponential backoff up to 5 attempts instead of failing immediately.

Refs: #482
```

```
feat(db)!: rename users.name to users.full_name

BREAKING CHANGE: requires running the backfill rake task
`users:backfill_full_name` before deploying the web tier.
```

```
build(deps): bump rails from 7.2.1 to 8.0.0
```

```
test(models): add specs for Order#refundable?
```

```
style: apply rubocop autocorrect
```

---

## 6. Agent Workflow Rules

1. **One logical change per commit.** If a change fits more than one type, split it into separate commits.
   - Keep migrations in their own `feat(db)` / `fix(db)` commit when practical, together with the
     regenerated `db/schema.rb`.
   - Commit `Gemfile` and `Gemfile.lock` together in one `build(deps)` commit.
   - Don't mix RuboCop-only formatting (`style`) with behavior changes.
2. **Choose the type by the effect on users/consumers,** not by which files changed. A bug fix that
   touches a migration is still `fix(db)`.
3. **Tests that accompany a change go in the same commit** as that change. Use `test:` only when the
   commit contains tests alone.
4. **Before committing**, run the project's checks (e.g. `bin/rails test` or `bundle exec rspec`,
   `bundle exec rubocop`) and commit only when they pass.
5. **Reverts:** the spec does not define reverts. Use this convention:
   ```
   revert: let us never again speak of the noodle incident

   Refs: 676104e, a215868
   ```
6. **Wrong type before release:** fix it with an interactive rebase on the unpublished branch. Never
   rewrite history that has already been pushed to a shared branch without approval.
7. **Squash merges:** if PRs are squash-merged, the PR title becomes the commit header and MUST follow
   this format. Write PR titles accordingly.
8. **Reference issues in footers**, not in the header: `Refs: #123`, `Closes: #123`.
9. **Pre-1.0 development:** treat the app as if it were already released. Apply the same rules.
10. **Custom extensions** to this convention (new types or tokens) must be documented in this file.

---

## 7. Tooling (set up if missing; do not add without being asked)

- **Commit linting:** `commitlint` with `@commitlint/config-conventional`, run from a `commit-msg`
  hook via **lefthook** or **overcommit**. Configure allowed scopes from §3.
- **CI check:** lint commit messages / PR titles on every pull request.
- **Releases and changelog:** **release-please** (Ruby release type, `simple` or `ruby`) or
  `conventional-changelog`. These read the commit history to:
  - generate `CHANGELOG.md`,
  - bump the version (e.g. in `config/initializers/version.rb` or a `VERSION` file),
  - create the git tag and release.
- Commits with non-standard types are not invalid; release tools simply ignore them. Prefer the types in §2.

---

## 8. Quick Checklist

- [ ] Header matches `type(scope)!: description`
- [ ] Type is from §2; scope from §3 or a feature name
- [ ] Description is imperative, lowercase, ≤ 72 chars, no period
- [ ] Blank line before body and before footers
- [ ] Breaking change flagged with `!` and/or uppercase `BREAKING CHANGE:` footer
- [ ] One logical change; tests and lockfiles included where relevant
- [ ] Test suite and RuboCop pass
