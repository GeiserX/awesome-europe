# CLAUDE.md — awesome-europe

## Purpose

A curated list of open source software that provides **support specifically for Europe** — its institutions, regulations, standards, and cross-border infrastructure. All content in English. The focus is pan-European: software must target a significant portion of European countries, not just one or two.

## Scope

- **EU-27 member states** and **EEA countries** (Norway, Iceland, Liechtenstein) are in scope.
- **Switzerland and UK** — include only if the software explicitly targets them alongside EU/EEA countries for EU regulation compliance.
- **EU candidate countries** (Ukraine, Serbia, Montenegro, etc.) are **not** in scope.

## Inclusion criteria

### Include

- Software that interacts with **EU/EEA institutions** (European Commission, ECB, Eurostat, EBA, ESMA, ENISA, ERA, EFSA, EEA, Europol, Eurojust, ESA, Eurocontrol, EUIPO, EPO, EMA, etc.).
- Implementations of **EU regulations and directives**:
  - Data protection: GDPR, ePrivacy
  - Digital identity: eIDAS, EU Digital Identity Wallet
  - Digital regulation: DSA, DMA, EU Data Act, Data Governance Act, EU AI Act
  - Financial: PSD2, MiFID II, MiCA, DORA, EMIR, AMLD, SEPA
  - Cybersecurity: NIS2, Cyber Resilience Act, EU Cybersecurity Act
  - Sustainability: EU Taxonomy, CSRD, SFDR, CBAM, EU Deforestation Regulation
  - Product safety: CE marking, MDR, IVDR, REACH, CLP, RoHS, WEEE
  - Accessibility: European Accessibility Act, EN 301 549
  - Transport: ETCS, eCall, EETS, U-space
  - Energy: EU ETS, REMIT
  - Procurement: eForms, ESPD, TED
  - Labor: Posted Workers Directive, Pay Transparency Directive
  - Migration: Schengen, ETIAS, EU Blue Card
- Tools for **EU-wide standards** (SEPA, Peppol, EN 16931, INSPIRE, CE marking, EBICS, etc.).
- Software for **pan-European data systems** (Eurostat, EU Open Data Portal, Copernicus, Galileo, ENTSO-E Transparency Platform, EUR-Lex, ECLI, EudraVigilance, RASFF, TED, VIES, TARIC, etc.).
- Cross-border **digital infrastructure** (CEF building blocks, X-Road, EBSI, eDelivery, eSignature, eTranslation, FIWARE, Once Only Technical System, etc.).
- **EU VAT, customs, and trade** tools (VIES, OSS/IOSS, TARIC, CN codes, EORI, Intrastat, EU customs systems).
- **Pan-European energy** systems (ENTSO-E, ACER, EU ETS, REMIT).
- **European financial infrastructure** (ECB APIs, TARGET2, T2S, TIPS, Euribor, ESTR, XBRL EU reporting, LEI).
- **EU procurement** (TED, eForms, ESPD, CPV codes, eSender).
- **EU democracy and governance** (European Parliament data, EU Transparency Register, European Citizens' Initiative, legislative tracking).
- **EU intellectual property** (EUIPO, EPO, Unitary Patent, EU trademark tools).
- **EU space and aviation** (ESA, Eurocontrol, SESAR, Galileo, EGNOS).
- **EU health and pharma** (EMA, EHDS, EudraVigilance, IDMP, EHIC, EU MDR/IVDR, EUDAMED).
- **EU sustainability and ESG** (EU Taxonomy, CSRD, SFDR, CBAM, Digital Product Passport, EU Green Bond Standard).
- **EU AML and compliance** (AMLD, EU sanctions screening, beneficial ownership, KYC/KYB EU, LEI, Travel Rule).
- **EU migration** (Schengen visa tools, ETIAS, EU Blue Card, residence permits).
- **EU labor and employment** (EURES, Europass, posted workers, pay transparency, European Qualifications Framework).
- **EU education and research** (ECTS, Erasmus+, Horizon Europe, CORDIS, OpenAIRE, EOSC, CERN tools).
- **Pan-European utility libraries** (IBAN validation, NUTS regions, European phone/address formats, EU postal codes, European holidays, euro currency tools).
- Software that explicitly targets **multiple European countries** as its primary scope.

### Do not include

- Software specific to a **single country** — that belongs in country-specific awesome lists (awesome-spain, awesome-germany, etc.).
- Software that targets only **2-3 countries** or a small regional cluster, unless implementing an EU-wide standard.
- **Global software** that happens to work in Europe among many other regions (e.g., generic payment processors, global tax tools, worldwide IBAN validators that aren't EU-focused).
- Software by European developers that has **no Europe-specific functionality** (generic JS frameworks, visualization libraries, etc.).
- **NATO or military** software.
- Software only tangentially related to Europe (e.g., a global mapping tool that includes European map tiles).
- **Archived or read-only** repositories. One already in the list goes through "Staying in".
- Repos where the **author explicitly states the project is broken, unmaintained, or deprecated** — treat as abandoned.
- Repos with **no meaningful README** or that are clearly test/experiment repos.
- **Open-core funnels**: repos whose open-source part exists as the free tier or marketing surface of a paid product or hosted service selling the same capability. Signals: a pricing page for a hosted version of what the repo does, development happening in a private repo with the public one as a synced snapshot, launch-day self-submission across multiple lists. The license being permissive and the code being substantial does not cure this — the list recommends community open source, not commercial funnels. Company-backed libraries remain fine when the vendor's business is elsewhere and the library is a complete give-away (e.g. pretix's drafthorse): the test is whether the vendor sells a paid version of the very thing the repo does. Precedent: Attestwire EN 16931, delisted Aug 2026 (see `DELETED.md`).

### Grey area — use judgement

- Projects that started as EU-specific but went global — include if European functionality remains a distinct, prominent feature.
- Software that covers EU + a few non-EU countries — include if the EU/EEA is the primary target.
- **Global tools with EU coverage**: if a tool supports multiple EU data sources/institutions BUT also has significant non-EU coverage (e.g., half its providers are non-European), it's a global tool — reject. The test: if the tool were stripped of all non-EU functionality, would it still be a coherent, substantial project? If yes and the EU part is dominant, include. If the EU providers are just a subset of a worldwide collection, reject.

## Quality standards

**Same quality bar as [awesome-spain](https://github.com/GeiserX/awesome-spain):**

- **No archived repos**: if a listed repo turns out to be archived, propose removing it; it moves to `DELETED.md` once Sergio approves (see "Staying in").
- **Nothing old left unchecked**. If there is no commit on the default branch in the last 12 months, propose removal unless one of the two exceptions in "Staying in" applies.
- **No broken repos**: if the repo README says "deprecated", "broken", "no longer maintained", "use X instead", or similar — do not include. If it is already listed, decide with "Staying in": "use X instead" with X maintained in the list counts as superseded, and "no longer maintained" alone does not show that the project is broken.
- **Minimum to get in**. A project needs 5 stars, 3 months of history and a commit on the default branch in the last 12 months. Official bodies are exempt only from the star and age minimums.
- **Verify every repo** before adding: check `archived`, `stargazers_count` and `created_at` via `gh api repos/owner/name`, and the date of the last commit on the default branch (not `pushed_at`).

## Entry format

```markdown
- [Name](https://github.com/owner/repo) ![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square&label=⭐) ![Last Commit](https://img.shields.io/github/last-commit/owner/repo?style=flat-square) ![Language](https://img.shields.io/github/languages/top/owner/repo?style=flat-square) ![License](https://img.shields.io/github/license/owner/repo?style=flat-square) ![GDPR](https://img.shields.io/badge/GDPR-003399?style=flat-square) ([Demo](https://example.com)) - Description starting with a capital letter and ending with a period.
```

Each entry includes (in this order):
- **Star badge** (required): `![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square&label=⭐)` — auto-updating.
- **Last Commit badge** (required): `![Last Commit](https://img.shields.io/github/last-commit/owner/repo?style=flat-square)` — auto-updating.
- **Language badge** (required): `![Language](https://img.shields.io/github/languages/top/owner/repo?style=flat-square)` — auto-updating.
- **License badge** (required): `![License](https://img.shields.io/github/license/owner/repo?style=flat-square)` — auto-updating.
- **EU regulation badges** (required): blue badges (`#003399`) manually assigned. E.g. `![GDPR](https://img.shields.io/badge/GDPR-003399?style=flat-square)`. Common: `GDPR`, `eIDAS`, `EN16931`, `PSD2`, `VAT`, `AMLD`, `NIS2`, `DORA`, `CRA`, `AI Act`, `DSA`, `DMA`, `INSPIRE`, `Copernicus`, `FIWARE`, `CERN`, `Peppol`, `SEPA`, `CSIRT`, `EAA`, `ITS`, `Data Spaces`, `Open Data`, `eProcurement`, `CAP`, `EHDS`.
- **Demo link** (optional): `([Demo](url))` — only live interactive instances, not marketing pages or docs.
- **Description** (required): one sentence at the end, starts with capital letter, ends with period. Must not start with the project name.

- Maximum one line per entry.
- Entries in **alphabetical order** (by display name, case-insensitive) within each section and subsection.
- Validate with [awesome-lint-extra](https://github.com/GeiserX/awesome-lint-extra): `python3 /path/to/lint.py` or via CI.
- The `scripts/transform-readme.py` script can auto-enrich entries using GitHub API metadata stored in `scripts/metadata.json`. Run `scripts/gather-metadata.sh` first to refresh metadata.

## Minimum to get in: direct rejection

The list collects software with a track record. Close a PR proposing a new entry without further review if **any** of the following applies on the day it opens.

- It has **fewer than 5 stars**.
- It is **less than 3 months old**. Count from the first commit; if the author moved it from another repository, count from the original.
- It has **no commit on the default branch in the last 12 months**.
- It is **a dump**: one or two commits on the same day, or a copy of another site's data without the code that builds it.

Software published by an official body (an EU institution, a national or regional government, a public agency) is exempt only from the 5 stars and 3 months of history. It still needs a commit on the default branch in the last 12 months.

For activity, check the default branch history for a commit dated between 12 months before the PR opened and the opening time, inclusive. Use the committer date. If the tip falls outside that window, check earlier commits before rejecting the submission. For a direct addition, count back from the time of addition.

```bash
gh api repos/<owner>/<repo> --jq '{stars: .stargazers_count, created: .created_at}'
# Date of the first commit: the last page of commits, one per page.
# Both calls read the same SHA, so a new commit cannot shift the last page.
# Stops with an error if a call fails, if there are more pages but no link to the last one, or if no date comes back,
# instead of reading page 1, which holds the newest commit.
# It reads only this repository's default branch, in commit-date order.
# If the project moved, or its history was rewritten or merges several repositories, find the first commit by hand, in the original if there is one.
(
  h=$(gh api "repos/<owner>/<repo>/commits?per_page=1" -i --jq '.[0].sha') || exit 1
  sha=$(printf '%s\n' "$h" | tail -n 1)
  n=$(printf '%s\n' "$h" | sed -n 's/.*[?&]page=\([0-9]*\)>; rel="last".*/\1/p')
  if [ -z "$n" ] && printf '%s\n' "$h" | grep -q 'rel="next"'; then
    echo "No link to the last page: the first commit cannot be found." >&2; exit 1
  fi
  d=$(gh api "repos/<owner>/<repo>/commits?sha=$sha&per_page=1&page=${n:-1}" --jq '.[0].commit.author.date // empty') || exit 1
  [ -n "$d" ] || { echo "No date came back: the first commit cannot be found." >&2; exit 1; }
  echo "$d"
)
```

Reply when closing, in a few lines and without asking for a star:

> Thanks for the proposal. I'm closing it because the repository doesn't meet the list's minimum yet: 5 stars and 3 months of history. It falls short on <stars, history or both>: today it has <N> stars and its first commit is from <date>. Once it meets the minimum, send it again and I'll take a look.

If there was no activity in the last 12 months when the PR opened, give the most recent commit date as of that day.

> Thanks for the proposal. I'm closing it because when you opened the PR on <date>, there had been no commit on the default branch in the last 12 months. The most recent one at that point was on <date>. If the project now meets the minimum, send it again and I'll take a look.

If the reason is that it copies another site's data without the code that builds it, say so instead:

> Thanks for the proposal. I'm closing it because the repository is a copy of data published elsewhere, without the code that builds it, and the list does not take copies of data without that code. If you publish that code, send it again and I'll take a look.

If the reason is that its whole history is one or two commits on the same day:

> Thanks for the proposal. I'm closing it because the repository's whole history is one or two commits made on the same day, and the list only takes projects with some track record. Once it has more history, send it again and I'll take a look.

## Verification before adding

If it passes the minimum, check:

- **Exists and is public**: the GitHub link works and the repo is not private.
- **Not archived or read-only**: if it is, the PR is closed without adding it anywhere; `DELETED.md` only records what was once in the list.
- **Works today**: if it **consumes a service** (an API, a portal, a site it scrapes), it still does. If it **consumes none** (a validator, a format, a dataset), its logic or data are still correct. Run it or check it against the official source before merging.
- **Not a duplicate**: cross-check with `README.md` and `DELETED.md`. If a maintained entry already does the same job, the new one must add something.
- **Minimum quality**: has documentation (README) and is not an empty or test repository.
- **Accurate description**: the language, scope and service tags match what the repository does.

## Staying in: what stays and what goes

Staying in requires a commit on the default branch in the last 12 months, with the two exceptions below. Nothing is removed without Sergio's approval.

- **Archived, read-only or missing**: always removed.
- **Broken**: removed, whatever its age. Show the failure: run the project, show that the service it consumes no longer answers as it expects or, for a dataset, check its data against the official source and point to where they differ.
- **Superseded**: if another maintained entry in the list does the same job, the old one is removed. It moves to `DELETED.md` with a link to its successor.
- **Serves a retired system**: removed even if official.
- **No commit on the default branch in the last 12 months**. Remove the entry. Check the last commit date on that branch because bot branches can refresh `pushed_at`. The only two exceptions apply when none of the removal rules above applies.
  - An **official body** publishes the software and it still serves a live system.
  - The project is **widely used** (roughly 100 or more stars, or real downloads or dependents on its package registry), you have verified that it works today and no maintained entry in the list does the same job. Run it or check the service or data it uses.

Look for a maintained successor before removing an inactive entry. If it meets the minimum to get in, replace the entry and link to its successor in `DELETED.md`. Explain each exception in the PR. When in doubt, remove the entry.

The review is quarterly. List archived entries and those with no commit on the default branch in the last 12 months. Check each against these criteria and show Sergio the proposed table before moving anything to `DELETED.md`. Propose removing broken or superseded entries and those serving retired systems as soon as you find them.

## Pull requests and contributions

- PRs should use the template in `.github/PULL_REQUEST_TEMPLATE.md`.
- **Required**: include in the PR the **URL of the EU regulation, institution, or standard** the software supports (e.g., eur-lex.europa.eu, eurostat.ec.europa.eu).
- Issue templates available for suggesting projects (`suggest-project.md`) and requesting removal (`remove-project.md`).

## Replying to a contributor's PR

Someone who adds their project to the list wants it to be seen. The more stars awesome-europe has, the higher it ranks on GitHub and the more people reach each entry, so starring the list also helps the contributor. Every reply to someone else's PR uses that:

- **Before replying, check whether they already starred it:**
  ```bash
  gh api --paginate repos/GeiserX/awesome-europe/stargazers --jq '.[].login' | grep -qix '<login>' && echo "already starred"
  ```
  If it prints nothing (or `gh` fails), use the conditional wording "if you haven't starred it yet".
- **Merged PR:** thank them and invite them to star the list, saying what they get out of it. If they already starred it, thank them for the star instead of asking.
  > Thanks, it's on the list! If you haven't starred awesome-europe yet ⭐, please do: the more stars the list has, the higher it ranks on GitHub and the more people find your project.
- **Closed for missing the minimum:** use the reply in "Minimum to get in". No need to review the code or data.
- **Closed without merging:** don't ask for a star by default; it reads as asking for something in exchange for a no. Ask only when it truly helps them: the entry moves to another of our lists, or you invite them back once the project meets the criteria.
- Reply in the language the author wrote in (English by default), in a few lines.

## Structure

- Sections with `##`, subsections with `###`.
- Table of contents at the top between `<!--lint disable/enable awesome-list-item-->` comments.
- At the end: Contributing section, Note, and Disclaimer (as bold paragraphs, not ## headings).

## Prohibited topics

No projects related to: pornography, NSFW content, gambling, religion, partisan politics.

## Outreach

- Notify repo owners by opening an issue titled "Listed on awesome-europe" with a brief English message offering to remove if preferred. Only 1 issue per organization/user — do not spam repos from the same owner.
- Post to European dev communities (Reddit r/europe, r/programming, Hacker News) after reaching critical mass.
- Submit PR to [sindresorhus/awesome](https://github.com/sindresorhus/awesome) after 30 days from repo creation.

---

*Generated by [LynxPrompt](https://lynxprompt.geiser.cloud) CLI*

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:6cd5cc61 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->

## Where the tracker syncs

This repo is public, so its tracker syncs only to the private remote named by `sync.remote` in `.beads/config.yaml`. The block above says sync uses "your git remote". Here that never means this GitHub repo. Don't add it as a Dolt remote and don't push `refs/dolt/*` to it.
