# data-deposit

A Claude skill for getting research data deposited, accessioned and cited, so a data availability statement names something real.

It's a timing problem more than a technical one. Journals want an accession in the submitted manuscript, repositories take days to weeks to release, and sequencing submissions get rejected over metadata that takes an afternoon to assemble. Starting the deposit once the manuscript is finished adds weeks to submission. So the skill is built around depositing while the paper is being written.

## What it does

1. Establishes the data type, size, ownership and what's already required by the journal, the funder and any reviewer request.
2. Picks a repository — a community repository for the data type where one exists, general-purpose only where none does.
3. Prepares the submission, since most delays come from metadata rather than data: the repository's template filled completely, sample names that match the manuscript, a README that makes columns and units unambiguous, a license.
4. Submits with a hold until publication and a reviewer link, then keeps track of the release actually happening.
5. Drafts the data availability statement, the code availability statement and the inputs to an NIH Data Management and Sharing Plan — three different things that get conflated.

Two places it stops rather than proceeding: human-subjects data, where consent coverage and identifiability decide whether open deposit is possible at all, and company-owned data, where release isn't the depositor's call alone. It also won't create accounts, accept submission terms or release a held dataset — those need the user's credentials and decision.

## Contents

- `SKILL.md`
- `references/repositories.md` — repositories by data type (GEO, SRA, BioProject/BioSample, dbGaP, PRIDE, MetaboLights, Metabolomics Workbench, imaging and structure archives, Zenodo, Dryad, Figshare, OSF), what each takes, and what to verify before submitting

## Requirements

- Web access, to check current submission guides
- Companion skills, not bundled: `lgtm`, `beep-boop-not`; `irb-consent` for the consent side of human-subjects data, `nih-grant-check` for the DMS Plan, `journal-fit` / `manuscript-prep` for the journal's own data policy

## A warning about the bundled reference

`references/repositories.md` was written from memory and is dated. Size limits, metadata requirements, embargo rules and submission routes change; confirm against each repository's own guide and record the URL and date.

## Status

Not yet run on a real deposit.

## License

Copyright (C) 2026 Stephen Decker

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).

You may use, modify and redistribute this, including commercially. Derivative
works must carry the same license and keep this notice, so the credit and the
freedoms travel together.
