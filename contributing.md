# Contributing

Thanks for your interest in contributing. This list grows thanks to the community.

## Guidelines

### Adding a project

- Make sure the project is **open source** with a public repository.
- The project must be **fully usable for free**. Open-source components that act as the free tier of a commercial API or hosted service selling the same capability (open-core funnels) are not accepted, even under a permissive license. Vendor-backed libraries are welcome when the vendor's business is elsewhere and the library is a complete give-away.
- The project must provide **support specifically for Europe**: EU institutions, regulations, standards or cross-border infrastructure. The EU-27 and the EEA are in scope; Switzerland and the UK only when the software targets them alongside the EU. Single-country software belongs in a country list.
- The repository must have **at least 5 stars and 3 months of history**. Only software from official bodies is exempt from these two requirements.
- When you open a PR to add a project, it must have **a commit on the default branch in the last 12 months**. We close PRs that fall short without further review. You can submit the project again once it meets the minimum.
- We don't accept projects with only one or two commits on the same day or copies of another site's data without the code that builds it.
- The project must **work today** and not be archived. If it consumes a European service or API, it must still work against it; if it consumes none (a validator, a parser, a dataset), its logic or data must still be correct.
- **What gets removed**. We remove archived, read-only or missing repositories, projects that no longer work and those that serve retired systems, even if official. If a maintained entry in the list does the same job, the old entry moves to `DELETED.md` with a link to its successor.
- We remove projects with no commit on the default branch in the last 12 months. Only projects already on the list can qualify for either of the following exceptions.
  - An official body publishes the software and it still serves a live system.
  - The project is widely used (roughly 100 or more stars, or real downloads or dependents on its package registry), we have verified that it works today and no maintained entry in the list does the same job.

  When in doubt, we remove the entry.
- Each entry must follow the format: `- [Name](URL) - Brief description starting with a capital letter and ending with a period.`
- Add the entry in **alphabetical order** within the corresponding category.
- Check for **duplicates** and typos.
- Descriptions must be **concise and objective** (one sentence).

### Creating a new category

- Preferably with at least **3 projects** to justify it.
- Add the new category to the **table of contents** in the appropriate order.

### Entry format

```markdown
- [Name](https://github.com/owner/repo) [![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square&label=⭐)](https://github.com/owner/repo/stargazers) [![Last Commit](https://img.shields.io/github/last-commit/owner/repo?style=flat-square)](https://github.com/owner/repo/commits/main) [![Language](https://img.shields.io/github/languages/top/owner/repo?style=flat-square)](https://github.com/owner/repo) [![License](https://img.shields.io/github/license/owner/repo?style=flat-square)](https://github.com/owner/repo/blob/main/LICENSE) [![GDPR](https://img.shields.io/badge/GDPR-003399?style=flat-square)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) ([Demo](https://example.com)) - Description starting with a capital letter and ending with a period.
```

Each entry includes (in this order):
- **Star badge** (required): `[![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square&label=⭐)](https://github.com/owner/repo/stargazers)`, auto-updating.
- **Last Commit badge** (required): `[![Last Commit](https://img.shields.io/github/last-commit/owner/repo?style=flat-square)](https://github.com/owner/repo/commits/main)`, auto-updating.
- **Language badge** (required): `[![Language](https://img.shields.io/github/languages/top/owner/repo?style=flat-square)](https://github.com/owner/repo)`, auto-updating.
- **License badge** (required): `[![License](https://img.shields.io/github/license/owner/repo?style=flat-square)](https://github.com/owner/repo/blob/main/LICENSE)`, auto-updating.
- **EU regulation badges** (required): Blue badges (`#003399`) for each EU regulation/standard. E.g. `[![GDPR](https://img.shields.io/badge/GDPR-003399?style=flat-square)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)`, linking the official page of the regulation. Common tags: `GDPR`, `eIDAS`, `EN16931`, `PSD2`, `VAT`, `AMLD`, `NIS2`, `DORA`, `CRA`, `AI Act`, `DSA`, `DMA`, `INSPIRE`, `Copernicus`, `FIWARE`, `CERN`, `Peppol`, `SEPA`, `CSIRT`, `EAA`, `ITS`, `Data Spaces`, `Open Data`, `eProcurement`, `CAP`, `EHDS`.
- **Demo link** (optional): `([Demo](url))`, only if a live interactive instance is available (not a marketing page or docs).
- **Description** (required): One sentence, starts with a capital letter, ends with a period. Placed at the end after the ` - ` separator.

Maintainers generate the badges with the scripts in `scripts/`; a pull request may submit the plain `- [Name](URL) - Description.` line and let the pipeline add them.

Additional rules:
- Description **must not start with the project name**.
- Maximum one line per entry.
- Descriptions should be in **English**.
- CI runs [awesome-lint-extra](https://github.com/GeiserX/awesome-lint-extra) to validate format, badges, alphabetical order, and EU tags.

### Pull requests

1. Fork the repository.
2. Create a descriptive branch (`add-project-x` or `new-category-y`).
3. Make changes following the guidelines above.
4. Submit a pull request using the provided template.
5. **Include in the PR description the URL of the EU regulation, institution, or standard** the software supports (e.g., eur-lex.europa.eu, eurostat.ec.europa.eu). This helps verify the project is relevant for Europe.

### Reporting issues

If you find broken links, archived projects, projects that stopped working, or incorrect information, open an issue describing the problem.

## Code of conduct

Be respectful and constructive. Contributions should be made in good faith and aimed at improving the list for the entire community.
