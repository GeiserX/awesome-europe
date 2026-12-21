# Maintenance guide

> **This file is maintained exclusively by @GeiserX.** PRs modifying it will not be accepted.

Guidelines for maintainers of this list. This guide is shared across the awesome lists ecosystem (awesome-spain + regional lists + awesome-europe). Following it ensures all repositories maintain the same quality, format, and inclusion criteria, so the collection works as a coherent whole.

## Inclusion philosophy

The fundamental criterion is: **we accept software that specifically supports Europe, not software simply made by someone from Europe.**

A repository is included because it interacts with institutions, services, infrastructure, regulations, or data specific to Europe. It is not enough for the author to be European or reside here. A generic JS framework created by a European developer does not belong in this list. A client for an EU institution API or an integration with European public services does.

- **Yes:** Client for EU open data portals, GDPR compliance tools, integration with European public transport APIs, EU VAT validation.
- **No:** Generic libraries created by European teams, generic software whose author simply lives in Europe.

See `AGENTS.md` (if present) for detailed criteria, edge cases, and prohibited topics.

## Reviewing PRs

1. For new entries, check the **minimum to get in** as of the day the PR opens. A project needs 5 stars, 3 months of history and a commit on the default branch in the last 12 months. Official bodies are exempt only from the stars and 3 months of history. Reject dumps. If the project falls short, close the PR without further review (see `CLAUDE.md`).
2. Verify the project **specifically supports Europe** (not simply that the author is European).
3. Check the PR includes the **URL of the European service or institution** the project supports.
4. Check format: simple entry, alphabetical order, description starting with uppercase and ending with a period.
5. **CI must be green** before merging: awesome-lint-extra (format and order) + `links-changed` (lychee over the links the PR adds or changes).
6. Badges are auto-generated. Contributors only submit:
   ```markdown
   - [Name](https://github.com/owner/repo) - Brief description starting with uppercase and ending with period.
   ```
7. After merging, run the badge pipeline (if available) and push:
   ```bash
   bash scripts/gather-metadata.sh
   python3 scripts/transform-readme.py
   ```

## Adding entries as maintainer

1. Apply the same minimum as for a new entry in a PR, counting back 12 months from the day you add it. Add the simple entry in the correct section, in alphabetical order.
2. Run the badge pipeline (if the repo has the scripts):
   ```bash
   bash scripts/gather-metadata.sh
   python3 scripts/transform-readme.py
   ```
3. Commit and push. Verify CI is green.
4. If the project owner hasn't been notified, open a courtesy issue on their repo:
   - Title: `Listed in awesome-europe`
   - Body: brief message explaining the inclusion and offering to remove if preferred.
   - **One issue per owner** — never open multiple issues for repos from the same user/org.

## Removing entries and DELETED.md

Each repository has (or should have) a `DELETED.md` file. It is a fundamental part of maintenance: it records all projects that were once listed and later removed, along with the reason. Its purpose is:

- **Prevent re-additions:** if someone proposes a previously removed project, the reason for removal can be checked.
- **Preserve history:** it documents past decisions for future maintainers.
- **Record reasoning:** each entry carries enough context to understand the removal.

Entries are never simply deleted from the README. They are moved to `DELETED.md` in the corresponding section:

| Reason | Section in DELETED.md |
|--------|-----------------------|
| Repo archived/read-only | Archived |
| Repo deleted (a renamed repo stays: update its link) | Missing or renamed repos |
| Author confirmed abandonment and it no longer works | Abandoned |
| Does not meet inclusion criteria | Removed for not being Europe-specific |
| Superseded by another project | Replaced (link successor) |
| Broken, inactive for 12 months with no applicable exception, or serving a retired system | Removed in review (say why and how it was checked) |

If the repo doesn't have a `DELETED.md` yet, create it with the sections above the first time a project is removed.

## Periodic maintenance

- **Weekly:** a check shared by every list goes through all the README links each Monday from Spain (many official sites do not answer GitHub's runners) and keeps one open "Dead links" issue with the ones that still fail on a second pass five minutes later. Fix those links. A dead link alone does not show that the project is broken. If a link cannot be fixed, review its entry against "Staying in" in `CLAUDE.md`. If it must go, it joins a removal proposal, which Sergio approves before it moves to `DELETED.md`. The issue closes itself on the next clean run.
- **Quarterly:** List archived entries and those with no commit on the default branch in the last 12 months. Apply "Staying in" in `CLAUDE.md`. Remove archived, read-only, missing, broken or superseded entries and those serving retired systems. Keep other inactive entries only in these two cases.
  - An official body publishes the software and it still serves a live system.
  - The project is widely used (roughly 100 or more stars, or real downloads or dependents on its package registry), you have verified that it works today and no maintained entry in the list does the same job.

  Explain each exception in the PR. When in doubt, remove the entry. Get Sergio's approval before touching `DELETED.md`. Refresh badges (`gather-metadata.sh` + `transform-readme.py`). Check for recently archived repos.

  ```bash
  grep -oE 'https://github\.com/[^/)]+/[^/)]+' README.md | sort -u | while read url; do
    repo="${url#https://github.com/}"
    archived=$(gh api "repos/$repo" --jq '.archived') || { echo "ERROR: could not query $repo" >&2; continue; }
    [ "$archived" = "true" ] && echo "ARCHIVED: $repo"
  done
  ```
  Add the archived repos to the same proposal; they move to `DELETED.md` once it is approved. A newer entry found broken, serving a retired system or superseded by a maintained entry joins a proposal as soon as it is found.

## Tools

- **awesome-lint-extra** — Custom linter. Validates format, alphabetical order, badges, and descriptions. Runs as GitHub Action (`GeiserX/awesome-lint-extra@main`) and standalone (`python3 lint.py`). Configuration in `.awesomerc.json`.
- **transform-readme.py** — Generates shields.io badges and institution/service tags from `scripts/metadata.json`.
- **gather-metadata.sh** — Fetches metadata (stars, language, license, branch) from the GitHub API for each listed repo.
- **lychee** — Link checker. `links-changed.yml` checks only the README lines a PR adds or changes, through the `links-changed` action in awesome-lint-extra, and it does block the merge: 403 and 429 pass (bot blocks), any other error or timeout fails if it repeats on a second pass a minute later. The weekly check of the whole README runs outside this repo, never fails on a dead link, and opens or updates the "Dead links" issue. Hosts that always block the checker go in `.lycheeignore`.

## Format rules

- Description must **not start with the project name**.
- One line per entry, no line breaks.
- Descriptions in **English**.
- **Alphabetical order** within each section/subsection (case-insensitive).
- New categories: preferably with at least 3 projects.

## Prohibited content

Projects related to: pornography, NSFW, gambling, lotteries, religion, partisan politics.

## Outreach

- Open notification issues on listed projects' repos (one per owner).
- Post in relevant European developer communities after reaching critical mass.
