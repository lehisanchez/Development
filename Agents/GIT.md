# Git workflow

Rules for developers and agents who work on a Ruby on Rails 8 application with [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/). Commit messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

GitFlow suits an app with planned, versioned releases. Its author recommends something simpler, such as GitHub flow, for a web app that deploys continuously. If the repository has no `develop` branch, follow the workflow it already has, and suggest a switch to the user separately.

## What agents may do

Without asking: create a branch, commit to it, push it, and open or update its pull request.

Only after a person says so, each time: merge a pull request, start a release, create or push a tag, deploy, change repository settings, delete a remote branch that isn't yours, or rewrite commits that are already pushed. These reach other people or production, and most can't be fully undone.

A change is finished when its pull request is open against the right branch, its checks pass, and its description says what changed and how it was tested.

## Branches

| Branch | Holds | Starts from | Merges into | Method |
|---|---|---|---|---|
| `main` | Released code. Every merge is a release and gets a tag | | | |
| `develop` | Finished work for the next release | `main`, once | | |
| `feature/<name>` | One change of any kind: feature, fix or chore | `develop` | `develop` | Squash |
| `release/<version>` | The last fixes before a release | `develop` | `main` | Merge commit |
| `hotfix/<version>` | An urgent fix to what is in production | `main` | `main` | Merge commit |
| `backmerge/<version>` | A finished release or hotfix, on its way back | The new tag | `develop` | Merge commit |

- `main` and `develop` change only through pull requests. `develop` reaches `main` only through a release branch.
- Name features in a few lowercase words joined by hyphens: `feature/export-orders-csv`. Versions have no prefix in branch names and a `v` in tags: `release/1.4.0`, `v1.4.0`.
- The merge method matters. Squashing gives each feature one commit that is easy to read and revert. Squashing a release, hotfix or backmerge hides from git that `main` and `develop` share those commits, and the next release then conflicts with itself.
- Use plain git to finish branches. `git flow feature finish` and its siblings merge and tag locally, which skips the pull request.

## Features

```sh
git fetch origin
git switch -c feature/export-orders-csv --no-track origin/develop
# commit
git push -u origin HEAD
gh pr create --base develop --title "feat(orders): add CSV export" --body-file <file>
```

- Always pass `--base`. Without it, `gh` targets the repository's default branch, which is often `main`.
- If you started work on `develop` or `main` by mistake, `git switch -c feature/<name>` takes uncommitted changes along.
- Before committing, read `git status` and stage files by path. Leave out changes you didn't make, and mention them to the user.
- Before opening the pull request, run `bin/ci` if the app has it, otherwise the tests and linters that its CI workflow runs. Add the changelog entry that [changelog.md](changelog.md) asks for.
- To catch up with `develop`, run `git fetch origin` and `git merge origin/develop`. The merge commits disappear in the squash, so there is no need to rebase and force-push.
- Keep each branch to one change and merge it within a few days. Long-lived branches are where GitFlow's conflicts come from. Hide unfinished work behind a feature flag if it has to be merged.

Two things surprise people after a squash:

- **`git branch -d` refuses to delete the branch**, because its commits aren't on `develop`. Check that the pull request is merged with `gh pr view <branch> --json state`, then use `git branch -D`.
- **A branch that started from another feature branch conflicts with itself.** Start every feature from `develop`. If a branch already depends on another, move it once the first is merged: `git rebase --onto origin/develop feature/first feature/second`. This rewrites pushed commits, so ask first, then push with `--force-with-lease`.

## Commit messages

```text
<type>[(scope)][!]: <description>

[body: why the change was needed, and anything the diff doesn't show]

[footers, such as "Refs: #123" or "BREAKING CHANGE: ..."]
```

| Type | Use it for | Changelog |
|---|---|---|
| `feat` | Something new or different for users, API clients or operators | `Added`, `Changed`, `Deprecated` or `Removed` |
| `fix` | A bug or vulnerability | `Fixed` or `Security`, if it was ever released |
| `perf` | Faster, with the same behavior | `Changed`, if people would notice |
| `refactor`, `style`, `test`, `docs`, `ci` | What the name says, with no change in behavior | None |
| `build` | Gems, JavaScript packages, Dockerfile | Usually none |
| `chore` | Anything else, such as `chore(release): 1.4.0` | None |

- Write the description as a command in lowercase, without a final period: `fix(profiles): show the page for people without a photo`. Aim for 72 characters or fewer in the first line.
- The scope is optional. It is a noun for a part of the app, such as `orders`, `api` or `mailers`. Reuse the scopes that `git log` already shows.
- Mark a breaking change with `!` before the colon, and add a `BREAKING CHANGE:` footer that says what to do. The footer's token must be in capitals. It is breaking if a user, API client or operator has to act, which is also when the changelog entry starts with `**Breaking:**`.
- **The pull request title is the message that lasts.** A squash turns it into the commit on `develop`, so it follows this format, and its breaking-change footer goes at the end of the pull request description. If one title can't cover the work, split the pull request.
- Commits on release and hotfix branches reach `main` as they are, so each of them follows the format too. Merge commits keep the message that git or GitHub writes.
- To undo a change, run `git revert <sha>` and reword the message to `revert: <original description>` with a `Refs: <sha>` footer.

## Releases

Start a release when the user asks for one and everything planned for it is on `develop`. Work for later releases waits until the release branch exists.

1. Choose the version and update `CHANGELOG.md` as [changelog.md](changelog.md) describes, on a new branch:

   ```sh
   git fetch origin
   git switch -c release/1.4.0 --no-track origin/develop
   git commit -m "chore(release): 1.4.0" CHANGELOG.md
   git push -u origin HEAD
   gh pr create --base main --title "chore(release): 1.4.0" --body-file <file>
   ```

2. Test the branch, on staging if the app has it. It takes only bug fixes, documentation and release details. New features go to `develop` and wait.
3. Once a person approves, merge with a merge commit, then tag the result:

   ```sh
   gh pr merge release/1.4.0 --merge
   git fetch origin
   git tag -a v1.4.0 -m "Release 1.4.0" origin/main
   git push origin v1.4.0
   ```

4. Deploy the tag. Kamal builds the commit that is checked out, so switch to it first: `git switch --detach v1.4.0`.
5. [Merge back](#merging-back) into `develop` the same day. Until then `develop` lacks the fixes made on the release branch, and the next release would bring the bugs back.

## Hotfixes

A hotfix is for a problem in production that can't wait for the next release. Anything else is a feature branch.

1. Branch from `main`, using the next patch version: `git switch -c hotfix/1.4.1 --no-track origin/main`.
2. Commit the smallest fix that works, a test that fails without it, and a `CHANGELOG.md` section for the version.
3. Open a pull request with `--base main`. From there, follow steps 3 to 5 of a release.

If a release branch is open, merge the hotfix back into that branch instead of `develop`. It reaches `develop` when the release does. Merge it into `develop` as well if work there needs the fix sooner.

## Merging back

Start from the tag, not from the release or hotfix branch. The tag sits on the merge commit in `main`, and `git describe` on `develop` finds the new version only if that commit is merged too.

```sh
git switch -c backmerge/1.4.0 --no-track v1.4.0
git merge origin/develop
# resolve conflicts, run the tests
git push -u origin HEAD
gh pr create --base develop --title "chore(release): merge 1.4.0 back into develop" --body-file <file>
```

Check `CHANGELOG.md` even when git reports no conflict. Entries that were added to `develop` during the release can land under the version that was just released; move them back to `Unreleased`.

Merge the pull request with a merge commit. Then delete the release or hotfix branch and the backmerge branch.

## Conflicts in Rails files

Read both sides before resolving, and keep the intent of each. If the two changes disagree about behavior, ask the user which one wins. Rebuild these files instead of editing them by hand:

- **`db/schema.rb`:** take the version from the branch you are merging in, run `bin/rails db:migrate`, and commit the result. It should differ from the other side only by your own migrations.
- **`Gemfile.lock`:** resolve `Gemfile` first, take the other branch's lockfile, and run `bundle install`.
- **`config/credentials.yml.enc`:** encrypted text can't be merged. Take the other branch's file and add your values again with `bin/rails credentials:edit`. `bin/rails credentials:diff --enroll` makes `git diff` show the decrypted values, so keep that output out of pull requests and logs.

When merging `develop` into your branch, `git checkout --theirs <file>` takes the version from `develop`. During a rebase the sides are swapped, and `--ours` does.

Two habits prevent most schema trouble:

- The development database keeps the tables of every branch you have migrated, and `db:migrate` writes all of them to `db/schema.rb`. Before committing, check that its diff holds only your changes. Rolling a migration back before you switch branches avoids the problem.
- Once a migration is on `develop`, other databases have run it. Correct it with a new migration, not by editing the old one.

## Keeping secrets out

Rails ignores `config/*.key` and `.env*`. `.kamal/secrets` is meant to be committed, so it may hold only references to a password manager or environment variables, never the values.

If a secret is committed, tell the user at once so that they can replace it. Removing it from the history isn't enough after a push, because others may already have a copy.

## Repository setup

Check these once per repository, and propose what is missing to the user:

- **Protection:** `main` and `develop` require a pull request with passing checks, and refuse force-pushes and deletion. Leave "Require linear history" off, because it blocks merge commits.
- **Merge methods:** allow merge commits on `main`, and both squash and merge commits on `develop`.
- **Squash message:** by default, GitHub uses the commit message instead of the pull request title when a branch has one commit. `gh repo edit --enable-squash-merge --squash-merge-commit-message pr-title-description` makes it use the title and description every time.
- **CI:** the workflow that Rails generates runs on every pull request, but on pushes only to the default branch. List both `main` and `develop` under `push: branches:`.
- **Dependabot:** it opens pull requests against the default branch. Set `target-branch: develop` for each entry in `.github/dependabot.yml`. Security updates ignore that setting, so while `main` is the default branch, move those to `develop` or treat them as hotfixes.

## Verify

Before you report the work as done:

1. `git status` shows nothing of yours uncommitted, and `git log --oneline @{u}..` shows nothing unpushed.
2. `gh pr view --json baseRefName,title,url` shows the right base branch and a title in the commit format.
3. `gh pr diff --name-only` lists only files that belong to the change.
4. `gh pr checks` passes. If a check fails or is still running, say so.
5. After a release or hotfix is merged back, `git fetch origin && git describe --tags --abbrev=0 origin/develop` prints the new version.
