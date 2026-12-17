# Changelog Guidance (Keep a Changelog 1.1.0)
 
Source: [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)
 
## When to apply this document
 
Apply these rules whenever a task creates, edits, or reviews a changelog, prepares a release, or makes a change users would notice. Any user-facing change should come with a changelog entry under `[Unreleased]` in the same change set.
 
### Trigger words
 
If a prompt contains any of these words or close variants, read this file and follow it.
 
**Changelog terms**
changelog, change log, CHANGELOG.md, CHANGES, HISTORY, NEWS, RELEASES, release notes, what's new, what changed, patch notes, version history, Keep a Changelog, Unreleased section
 
**Release terms**
release, cut a release, prepare release, ship, publish, tag, git tag, version bump, bump version, bump to, new version, major/minor/patch release, semver, SemVer, semantic versioning, pre-release, release candidate, RC, beta, hotfix, backport, yank, yanked, npm publish, cargo publish, PyPI upload, gem push, GitHub release
 
**Change-type terms (implies an entry is needed)**
added, new feature, feature, changed, breaking change, BREAKING, deprecate, deprecated, deprecation, removed, drop support, fixed, bug fix, bugfix, fix, security fix, vulnerability, CVE, patch, migration, upgrade notes
 
## Guiding principles
 
1. Changelogs are for **humans**, not machines.
2. Every version gets an entry.
3. Changes of the same type are grouped together.
4. Versions and sections are linkable.
5. Latest version comes first (reverse chronological).
6. Every version shows its release date.
7. State whether the project follows [Semantic Versioning](https://semver.org/).
 
## File
 
- Name: `CHANGELOG.md` in the repository root.
- Markdown.
- If a differently named file exists (HISTORY, NEWS, RELEASES), keep using it unless told to rename.
 
## Types of changes
 
Use only these section headings, in this order, and omit empty ones:
 
| Heading | Use for |
|---|---|
| `### Added` | New features |
| `### Changed` | Changes to existing functionality |
| `### Deprecated` | Features that will be removed in a future release |
| `### Removed` | Features removed in this release |
| `### Fixed` | Bug fixes |
| `### Security` | Vulnerability fixes |
 
## Required structure
 
```markdown
# Changelog
 
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
 
## [Unreleased]
 
### Added
- Short description of a new feature.
 
## [1.2.0] - 2026-12-01
 
### Added
- ...
 
### Fixed
- ...
 
## [1.1.0] - 2026-10-15 [YANKED]
 
### Changed
- ...
 
## [1.0.0] - 2026-08-01
 
### Added
- Initial release.
 
[unreleased]: https://github.com/OWNER/REPO/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/OWNER/REPO/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/OWNER/REPO/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/OWNER/REPO/releases/tag/v1.0.0
```
 
### Rules
- **Version heading:** `## [X.Y.Z] - YYYY-MM-DD`
- **Dates:** ISO 8601 (`YYYY-MM-DD`) only. Never regional formats.
- **Unreleased:** keep `## [Unreleased]` at the top at all times, even when empty.
- **Yanked releases:** keep them; append ` [YANKED]` after the date.
- **Links:** every version heading links to a compare view against the previous version. Define link references at the bottom of the file. `[unreleased]` compares the latest tag to `HEAD`. The first version links to its tag.
- Match the repository's actual tag format (`v1.2.0` vs `1.2.0`) and host URL pattern (GitHub, GitLab, etc.).
 
## Writing entries
 
**Do**
- Describe the change's effect on users, not the implementation.
- Start each entry with a verb or clear noun phrase; one change per bullet.
- Be specific: name the command, option, API, or behavior affected.
- Mark breaking changes clearly (e.g., prefix with `**BREAKING:**`) and say what users must do.
- Record every deprecation and removal so users can upgrade in stages.
- Reference issues/PRs where helpful (`(#123)`).
- Credit external contributors if the project does so.
- Keep entries consistent: if one notable change is logged, all notable changes are logged.
 
**Don't**
- Paste `git log` output or commit messages. No merge commits, no "fix typo", no "WIP".
- Log internal-only changes users can't observe (refactors, CI tweaks, test-only changes, dependency bumps with no user effect) unless the project convention includes them.
- Invent custom section names.
- Leave out deprecations, removals, or breaking changes.
- Reorder or rewrite released history except to correct or improve it.
 
| ❌ Bad | ✅ Good |
|---|---|
| `Merge branch 'feat/x'` | — (omit) |
| `Refactored auth module` | — (omit unless behavior changed) |
| `Fixed bug` | `Fixed crash when config file is empty (#412).` |
| `Updated API` | `**BREAKING:** \`getUser()\` now returns a Promise. Await the call.` |
| `New flag` | `Added \`--dry-run\` flag to \`deploy\` to preview changes without applying them.` |
 
## Agent workflow
 
### On any user-facing code change
1. Open `CHANGELOG.md` (create it with the header above if missing and the user wants one).
2. Add an entry under `## [Unreleased]` in the right type section. Create the section if needed, keeping the order Added → Changed → Deprecated → Removed → Fixed → Security.
3. Do not create a version heading — that happens at release time.
 
### When preparing a release
1. Determine the version from the changes (SemVer: Removed/breaking Changed → major; Added/Deprecated → minor; Fixed/Security only → patch). Confirm with the user if ambiguous.
2. Rename `## [Unreleased]` contents into a new `## [X.Y.Z] - YYYY-MM-DD` section using today's date.
3. Insert a fresh empty `## [Unreleased]` above it.
4. Update link references: point `[unreleased]` at `vX.Y.Z...HEAD`; add `[X.Y.Z]` comparing the previous tag to `vX.Y.Z`.
5. Remove empty type sections from the new version.
6. Keep the version number consistent with package manifests and tags.
 
### When yanking a release
- Do not delete its section. Append ` [YANKED]` to its heading and, if helpful, add a note on why and which version to use instead.
 
### When fixing an existing changelog
- Rewriting is allowed to improve clarity, add missing releases, or add forgotten breaking-change notes. Don't change version numbers or dates unless they are wrong.
 
## Generated vs. curated
 
- Don't generate the changelog by dumping commit history. Tools that draft from conventional commits or PR labels are fine as a starting point, but the output must be edited into human-readable entries that follow this format.
- GitHub/GitLab release notes may mirror the changelog, but `CHANGELOG.md` in the repo is the source of truth.
 
## Review checklist
- [ ] File is `CHANGELOG.md` with the standard header and SemVer statement
- [ ] `## [Unreleased]` exists at the top
- [ ] Versions in reverse chronological order, each with an ISO 8601 date
- [ ] Only the six standard type headings, in order, no empty sections
- [ ] Entries written for users, specific, one change per bullet
- [ ] Breaking changes, deprecations, and removals called out
- [ ] No raw commit messages or internal-only noise
- [ ] Yanked versions retained and marked `[YANKED]`
- [ ] Compare links defined at the bottom for every version and Unreleased
- [ ] Version matches manifest and git tag
 
