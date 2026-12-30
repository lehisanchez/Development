# Changelog

Rules for developers and agents who keep the `CHANGELOG.md` of a Ruby on Rails 8 application. The format is [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). That page covers software projects in general; the parts below about migrations, configuration and deploys apply it to an app.

A changelog tells people what is different for them in each version, and why it matters. In a Rails app those people are:

- **Users**, who see pages, emails and notifications.
- **API clients**, who depend on endpoints, parameters and webhooks.
- **Operators**, who deploy the app and set its environment variables, credentials, database and job workers.

A change is finished when everything these people would notice has an entry under `Unreleased`, in the same pull request as the code. They treat the changelog as the full record, so one that lists only some changes can do as much harm as having none.

If the app has no changelog, create one with the preamble, an `Unreleased` section and its link. If it has one in another format, follow that and suggest the switch to the user separately.

## File format

`CHANGELOG.md` sits in the root of the repository. This is a complete file:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Export the appointments list as a CSV file.

## [2.0.0] - 2026-03-09

### Changed

- **Breaking:** The mail password is now read from `SMTP_PASSWORD`. Rename `SMTP_PASS` before deploying.

### Deprecated

- `GET /api/v1/bookings` will be removed in 3.0.0. Use `GET /api/v1/appointments` instead.

### Fixed

- Reminder emails are sent once. Version 1.0.1 sent them twice and was withdrawn.

## [1.0.1] - 2026-02-17 [YANKED]

### Fixed

- Reminder emails show the time in the reader's time zone.

## [1.0.0] - 2026-02-02

### Added

- Book, move and cancel appointments.

[unreleased]: https://github.com/OWNER/REPO/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/OWNER/REPO/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/OWNER/REPO/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/OWNER/REPO/releases/tag/v1.0.0
```

- The newest version comes first, and every released version has a section, including yanked ones.
- Dates are the release date as `YYYY-MM-DD`, the one order that no region reads differently.
- Change types appear in the order of the table below. Leave out a type that has no entries; readers take a missing heading to mean that nothing changed.
- Each version heading is a link, defined at the bottom of the file. It compares the version with the one before it, and the first version links to its tag. The URLs above are GitHub's; take the host, owner and repository from `git remote get-url origin`, and use that host's compare format.
- Until the first release there is no tag to compare with, so point `[unreleased]` at `https://github.com/OWNER/REPO/commits/HEAD`.
- The preamble names the versioning scheme. Change its last line if the app doesn't use Semantic Versioning.

## Choosing the type

| Type | Use it for | In a Rails app |
|---|---|---|
| `Added` | New features | A page, an email, an API endpoint or field, an optional setting |
| `Changed` | Changes in existing behavior | A new default, validation, permission or URL; a setting that is now required; a higher minimum Ruby or database version |
| `Deprecated` | Features that will be removed | An endpoint, parameter or environment variable that still works. Name its replacement and the version that removes it |
| `Removed` | Features that are gone | The same things, once they stop working. Name the replacement |
| `Fixed` | Bug fixes | Describe what people saw go wrong, not the cause in the code |
| `Security` | Vulnerabilities | A fix in the app, or a gem update that closes a hole the app was exposed to. Give the CVE number if there is one |

Deprecations, removals and breaking changes matter most, because people plan upgrades around them. Start an entry with `**Breaking:**` when someone has to act before or after upgrading, and say what to do. The marker is an addition to Keep a Changelog, which asks for breaking changes to be listed but doesn't say how.

These cases are easy to get wrong:

- **Bugs that were never released.** If a bug came in after the last release, nobody met it. Correct the feature's entry under `Unreleased` if it needs it, and add nothing to `Fixed`. The same goes for a feature that is added and dropped between two releases.
- **Migrations.** Describe what the migration makes possible, not the table or column. Add an entry for operators when it locks a large table, needs downtime, can't be reversed, or depends on a backfill or rake task they have to run.
- **Gem updates.** Most need no entry. Add one when the update closes a vulnerability, changes behavior, or raises a version that operators have to install.
- **Feature flags.** Add the entry when people can use the feature, not when its code is merged behind a flag.
- **Work with no visible effect.** Refactoring, tests, CI, linting and developer documentation get no entry. When you leave one out, say so in the pull request, so that a reviewer can tell it was a decision.

## Writing entries

Write from the reader's side: what they can now do, or what is different. Commit messages record steps in the code, so use them to check that nothing is missing, not as the text.

| Commit | Entry |
|---|---|
| Add `archived_at` to projects | **Added:** Archive a project to hide it from the project list without deleting it. |
| Fix nil error in `ProfilesController#show` | **Fixed:** The profile page opens for people who have no photo. |
| Fix N+1 on orders index | **Changed:** The orders page loads faster for accounts with many orders. |
| Add `NOT NULL` to `users.phone` | **Changed:** A phone number is now required to sign up. |
| Bump rack | **Security:** Updated Rack to stop oversized form uploads from exhausting memory (CVE-YYYY-NNNNN). |

- Give each change one bullet, in full sentences. Several commits often make one entry, and one pull request can need several.
- Name things as the reader knows them: the label on the page for users, the path or variable in backticks for API clients and operators.
- Claim only what you have checked. Write "loads faster" if you measured it.
- Link the pull request or issue at the end if the file already does so.
- In `Security` entries, say who was affected and what to do, and leave out the steps to exploit it. If the fix isn't deployed yet, ask the user before describing the flaw in a public repository.
- Keep personal data, customer names, internal host names and secrets out. The file is often more widely read than the code.

## Versions

Rails gives an app no version number, and Kamal names each deploy after its git commit, so the version exists only as a git tag and a changelog heading. If the app also keeps it in a file or a setting, update that in the same commit.

Follow the scheme that the existing tags use. In Semantic Versioning, an app's public interface is whatever its users, API clients and operators rely on:

| Bump | When `Unreleased` has |
|---|---|
| Major | Anything marked `**Breaking:**`, which covers most removals |
| Minor | No breaking changes, but any type other than `Fixed` and `Security` |
| Patch | Only `Fixed` and `Security` |

Before 1.0.0, a breaking change bumps the minor version.

If the app has no tags, let the user choose the scheme. Semantic Versioning suits an app with API clients or several installations. Calendar versions such as `2026.3.0` suit one that deploys on every merge. Entries under `Unreleased` don't depend on that choice, so write them in the meantime.

## Releasing

Release when the user asks for it. The version and date tell people what is running, so they are the user's call.

1. Compare `Unreleased` with `git log --oneline "$(git describe --tags --abbrev=0)"..HEAD`, and add what is missing. Before the first tag, read the whole log.
2. Choose the version from the table above, and tell the user which entries decided it.
3. Add `## [X.Y.Z] - YYYY-MM-DD` directly below `## [Unreleased]`, so that the entries move under the new version and `Unreleased` is left empty.
4. At the bottom, point `[unreleased]` at the new tag and add a link for the new version.
5. Commit, then tag the release `vX.Y.Z`, matching the prefix of earlier tags. In [GitFlow](git.md#releases) the tag goes on the merge commit in `main`, not on this commit. The links work once the tag is pushed.

If the project publishes GitHub Releases, copy their text from this file. Releases exist only on GitHub, so `CHANGELOG.md` stays the source.

## Correcting the file

- **Yanked versions.** When a release is withdrawn for a serious bug or a security problem, keep its section and add `[YANKED]` after the date. Say in the next version what was wrong.
- **Mistakes in old versions.** Correct them, above all a breaking change that wasn't listed. Put the entry under the version that shipped the change, not under `Unreleased`.
- **Merge conflicts in `Unreleased`.** Keep the entries from both sides, under one heading for each type.
- **Branches that outlive a release.** After a merge or rebase, check that the branch's entries are still under `Unreleased`. Git can leave them, without a conflict, in the version that was just released.

## Verify

1. **Coverage:** go through the diff for routes, views, mailers, API responses, environment variables, credentials, migrations and `Gemfile.lock`. Each difference that a user, API client or operator would notice has an entry.
2. **Placement:** `git diff` on `CHANGELOG.md` shows new lines only under `Unreleased`, unless you are releasing or correcting an old version.
3. **Format:** this prints every version heading that is malformed or has no link, and nothing when the file is correct:

   ```sh
   ruby -e '
     text = File.read("CHANGELOG.md")
     links = text.scan(/^\[(.+?)\]:/).flatten.map(&:downcase)
     text.scan(/^## .*$/) do |heading|
       valid = heading =~ /\A## \[(Unreleased)\]\z/ ||
               heading =~ /\A## \[(.+?)\] - \d{4}-\d\d-\d\d( \[YANKED\])?\z/
       puts heading unless valid && links.include?($1.downcase)
     end
   '
   ```
4. **Wording:** read each new entry as someone who has never seen the code. It says what changed for them and, where they have to act, what to do.
