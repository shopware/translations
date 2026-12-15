# Shopware 6 Translations

Contains all translation files, automatically extracted from [crowdin](https://translate.shopware.com/) for [Shopware 6](https://github.com/shopware/shopware).

## Schedule

The translations are updated automatically via a defined schedule containing multiple workflows. The schedule is defined as follows:
| Workflow                                                     | Frequency                 |
|:-------------------------------------------------------------|:--------------------------|
| Collect translations and push new snippets                   | Every day at 18:00 CET    |
| Upload files to Crowdin                                      | Every day at 20:00 CET    |
| Download translations from Crowdin                           | Every day at 22:00 CET    |
| Pull supported languages to SwagLanguagePack                 | Every day at 00:00 CET    |
| Release new SwagLanguagePack version, if it contains changes | Every Friday at 08:30 CET |
| Publish the translations archive as a release                | Every change on `main`    |
| Publish a milestone archive for each new Shopware release    | Every day at 06:30 UTC    |

## Translations archive

Every change to `translations/` or `crowdin-metadata.json` on `main` creates a release with two files, so Shopware can download all locales in one request.

| File               | Content                                                                                                                                      |
|:-------------------|:---------------------------------------------------------------------------------------------------------------------------------------------|
| `translations.zip` | The `translations/` folder and `crowdin-metadata.json`, unchanged and at the archive's root                                                  |
| `manifest.json`    | `commit` and `committedAt` of the source commit, `archive.file`, `archive.sha256` and `archive.size` of the zip, and the number of `locales` |

The newest archive is always at https://github.com/shopware/translations/releases/latest/download/translations.zip, and its manifest at https://github.com/shopware/translations/releases/latest/download/manifest.json. Shopware reads both, so renaming a file or field, or moving the folders inside the zip, breaks every Shopware version that uses them. A release is only published when the archive holds files for at least 30 locales. Only a release built from the current head of `main` becomes the latest one. Releases are tagged with the commit date and the short commit hash, for example `2026-11-10-89e860b`.

### Milestone archives

The archives above always follow Shopware's `trunk`, so they can contain snippets that an older Shopware version does not understand, for example a renamed placeholder.
The "Publish milestone archive" workflow therefore publishes one additional release per Shopware release, tagged with the Shopware version, for example `v6.7.16.2`.
It holds the same two files, and its `manifest.json` also names the `shopwareVersion`.

`trunk` moves on to the next version as soon as a release branch is cut.
A milestone is therefore built from the last commit on `main` before the first `trunk` commit that followed the cut, not from the state at the release date.
A milestone never becomes the latest release.

The workflow runs daily and covers the Shopware releases of the last 7 days that have no milestone yet.
To add milestones for older versions, run it manually with a comma separated list of versions.
Use the dry-run option to build and verify the archives without publishing them.
Versions older than 6.7.2.0 are skipped, because `crowdin-metadata.json` did not exist before.

Each release line also has an alias that follows its newest milestone, for example `v6.7` for the newest `v6.7.x.y`.
Unlike a milestone, an alias is updated in place whenever a newer milestone of its line is published.
It keeps following its line after the next line started, so `v6.7` still receives the 6.7 releases once 6.8 exists.

A milestone's manifest is at `https://github.com/shopware/translations/releases/download/v<version>/manifest.json`.

## Crowdin-generated pull requests

As shown above, every day at 22:00 CET, the translations are downloaded from Crowdin and pushed to this repository. This is done by a GitHub action, which creates a pull request with the changes. The pull request is then reviewed and merged by a maintainer.

Important things to know, when reviewing the pull request:
- Inspect snippets containing HTML. Crowdin tends to pull content of an HTML block out of the block, which can lead to a broken state in the software. Especially right-to-left languages like arabic tend to have this issue.
- Inspect `de-DE` and `en-GB` changes. Since those are the base of the crowdin translations, normally some action is required if those languages appear in the merge request. You have to check crowdin and accept the correct snippet suggest for that key, since it will probably mean that a snippet was changed but not approved, which has to be done manually.

With those two steps in mind, it's okay for maintainers to merge the pull request without a review by others.

## Uploading a branch's translations to Crowdin

Translation fixes that arrive as a pull request against this repository would be overwritten by the next Crowdin download, because Crowdin is the source of truth. Instead of rejecting such a pull request and entering the strings in Crowdin by hand, run the "Crowdin Upload PR Translations" workflow manually with the name of the branch. It takes every translation file the branch changes against main (en-GB sources are skipped), reduces it to the changed strings, uploads them to Crowdin and approves them. Use the dry-run option to preview the files first.

If a pull request was merged by accident, git can no longer tell its changes apart from main. Enter its pull request number instead of a branch; the changed files are then read from the GitHub API.
