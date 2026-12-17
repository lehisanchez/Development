# GitFlow Workflow
 
Source: [GitKraken — Git Flow](https://www.gitkraken.com/learn/git/git-flow), based on Vincent Driessen's 2010 model. CLI commands below are standard git / git-flow (AVH) usage added for agents; the source page describes the GitKraken Desktop UI.
 
## When to apply this document
 
Apply these rules to any task that creates, names, merges, or deletes branches, prepares a release, ships a production fix, or opens a pull request in a repository that uses Git Flow.
 
**First, confirm the repo uses Git Flow.** Signs: a long-lived `develop` branch, branches prefixed `feature/`, `release/`, `hotfix/`, or a `[gitflow ...]` section in `.git/config`. If the repo uses a different model (GitHub Flow, GitLab Flow, trunk-based), follow that model instead and don't introduce Git Flow branches without being asked.
 
### Trigger words
 
If a prompt contains any of these words or close variants, read this file and follow it.
 
**Branching terms**
branch, new branch, create branch, branch off, branching strategy, branching model, branch naming, git flow, gitflow, git-flow, GitFlow, develop branch, dev branch, main, master, feature branch, release branch, hotfix branch, support branch, long-lived branch, topic branch
 
**Workflow terms**
start a feature, finish a feature, merge, merge into, merge back, rebase onto develop, pull request, PR, merge request, MR, code review, integrate, open a PR against, target branch, base branch
 
**Release / production terms**
release, cut a release, release candidate, prepare release, ship to production, deploy to prod, production fix, hotfix, emergency fix, patch production, tag, version tag, git tag, bump version, backport, multiple versions, LTS, maintenance release
 
**Model comparison terms**
GitHub Flow, GitLab Flow, trunk-based development, trunk, which branching strategy
 
## Branch types
 
| Branch | Lifetime | Branches from | Merges into | Purpose |
|---|---|---|---|---|
| `main` | Permanent | — | — | Production-ready code only. Every merge is a release and is tagged. |
| `develop` | Permanent | `main` (once, at init) | — | Integration branch for completed features awaiting release. |
| `feature/*` | Temporary | `develop` | `develop` | New features and non-urgent changes. Most common branch type. |
| `release/*` | Temporary | `develop` | `main` **and** `develop` | Prepare a release: version bump, changelog, last fixes. No new features. |
| `hotfix/*` | Temporary | `main` | `main` **and** `develop` (or the active `release/*`) | Urgent production fix. |
 
Some repos still use `master` instead of `main`. Use whatever the repo uses.
 
## Naming conventions
 
Default prefixes unless the repo configures others (check `git config --get-regexp gitflow`):
 
- `feature/<short-kebab-description>` — e.g. `feature/teams-view`, `feature/123-oauth-login`
- `release/<version>` — e.g. `release/2.1.0`
- `hotfix/<version>` — e.g. `hotfix/2.0.1`
- Version tags: `v<version>` — e.g. `v2.1.0` (match the repo's existing tag style)
 
Rules: lowercase, kebab-case, include an issue ID if the team does, no spaces.
 
## Hard rules
 
1. **Never commit directly to `main` or `develop`.** All work goes through a supporting branch and a merge/PR.
2. **Every merge to `main` is a release** and must be tagged with its version.
3. **Release and hotfix branches merge into both `main` and `develop`.** Forgetting the merge back to `develop` loses the fix in the next release.
4. **No new features on `release/*`.** Only bug fixes, version bumps, docs, and release metadata.
5. **Hotfixes branch from `main`, never from `develop`** (develop contains unreleased work).
6. If a `release/*` branch exists when a hotfix finishes, merge the hotfix into that release branch instead of (or in addition to) `develop`.
7. Delete supporting branches after they are finished and merged.
8. Use `--no-ff` merges to keep the branch history visible, unless the repo convention is to rebase/squash.
9. Never force-push `main` or `develop`.
 
## Workflows
 
### Initialize (once per repo)
```bash
git flow init -d            # with git-flow CLI, accept defaults
# or, plain git:
git checkout -b develop main
git push -u origin develop
```
 
### Feature
```bash
# start
git checkout develop && git pull
git checkout -b feature/my-feature        # or: git flow feature start my-feature
 
# work, commit, push, open PR targeting develop
 
# finish (if merging locally rather than via PR)
git checkout develop && git pull
git merge --no-ff feature/my-feature      # or: git flow feature finish my-feature
git push origin develop
git branch -d feature/my-feature
git push origin --delete feature/my-feature
```
- PR base branch: **`develop`**.
- Keep features short-lived; regularly merge or rebase from `develop` to reduce conflicts.
 
### Release
```bash
# start
git checkout develop && git pull
git checkout -b release/1.2.0             # or: git flow release start 1.2.0
 
# bump version in manifests, finalize CHANGELOG, fix release-only bugs
 
# finish
git checkout main && git pull
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release 1.2.0"
git checkout develop && git pull
git merge --no-ff release/1.2.0
git push origin main develop --tags
git branch -d release/1.2.0
git push origin --delete release/1.2.0
# or: git flow release finish 1.2.0 && git push origin main develop --tags
```
 
### Hotfix
```bash
# start
git checkout main && git pull
git checkout -b hotfix/1.2.1              # or: git flow hotfix start 1.2.1
 
# fix, bump patch version, update CHANGELOG
 
# finish
git checkout main
git merge --no-ff hotfix/1.2.1
git tag -a v1.2.1 -m "Hotfix 1.2.1"
git checkout develop                      # or the active release/* branch
git merge --no-ff hotfix/1.2.1
git push origin main develop --tags
git branch -d hotfix/1.2.1
git push origin --delete hotfix/1.2.1
# or: git flow hotfix finish 1.2.1
```
 
## Choosing the right branch for a task
 
| Task | Branch from | Branch name | PR / merge target |
|---|---|---|---|
| New feature, refactor, non-urgent bug | `develop` | `feature/...` | `develop` |
| Preparing a version for production | `develop` | `release/x.y.z` | `main` + `develop` |
| Bug found during release QA | `release/x.y.z` | commit directly on release branch (or short branch off it) | `release/x.y.z` |
| Production is broken | `main` | `hotfix/x.y.z` | `main` + `develop`/active release |
 
## When Git Flow fits (and when it doesn't)
 
**Good fit**
- Software that ships versioned releases and must support multiple versions in the field (libraries, desktop/mobile apps, on-prem products).
- Teams that need a structured, predictable test-and-release process.
 
**Poor fit**
- Continuously delivered web apps with a single production version.
- Small/simple products where extra branches slow delivery.
- Teams practicing CI/CD — long-lived branches make continuous integration harder.
 
**Alternatives** (don't switch models unless asked; mention them if the user asks which to use)
- **GitHub Flow:** single `main` + short-lived feature branches; suits small teams and continuously deployed web apps. Lacks a dedicated develop branch.
- **GitLab Flow:** adds environment branches (e.g., `pre-production`, `production`) or release branches to GitHub Flow.
- **Trunk-based development:** everyone integrates into one trunk very frequently, often behind feature flags.
 
## Agent checklist
- [ ] Confirmed the repo actually uses Git Flow
- [ ] Branched from the correct base (`develop` for features/releases, `main` for hotfixes)
- [ ] Branch named with the correct prefix and convention
- [ ] No direct commits to `main` or `develop`
- [ ] PR targets the correct base branch
- [ ] Release/hotfix: version bumped, changelog updated, tag created on `main`
- [ ] Release/hotfix merged back into `develop` (or active release branch)
- [ ] Finished branches deleted locally and on remote
- [ ] No force-push to shared permanent branches
- [ ] Destructive or shared-history operations (push to `main`, tagging, deleting remote branches) confirmed with the user before running
 
