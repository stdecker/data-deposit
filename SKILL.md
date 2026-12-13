---
name: data-deposit
description: Get research data deposited and cited properly - pick the right repository, prepare the submission with its required metadata, get accessions before a manuscript goes out, and write the data availability statement, code availability statement and NIH Data Management and Sharing Plan that reference them. Use whenever the user mentions depositing data, a data availability statement, an accession number, GEO, SRA, BioProject, PRIDE, MetaboLights, Zenodo, Dryad, Figshare, a DOI for a dataset, FAIR data, data sharing requirements, or asks where to put a dataset, what a journal or funder requires for data sharing, or how to make code citable - including when a reviewer or editor has asked for data to be made available.
---

# data-deposit

Get datasets and code deposited, accessioned and cited, so the data availability statement names something real.

Follow `lgtm` and `beep-boop-not`.

The reason this is worth its own skill is timing. Journals increasingly want an accession in the submitted manuscript, repositories take days to weeks to release, and sequencing submissions get rejected over metadata that takes an afternoon to assemble. Starting the deposit when the manuscript is otherwise finished adds weeks. So the useful move is to deposit while the paper is being written, not after.

## Step 1: What's being deposited, and what's required of it

Establish:

- **Data type and size.** This decides the repository more than anything else does.
- **Human subjects involved?** If yes, stop and sort this out first: consent language, identifiability, HIPAA, and whether the data belong in a controlled-access repository (dbGaP) rather than an open one. A deposit that the consent didn't cover is not fixable after the fact. Check the consent form before the repository — `irb-consent` covers what to look for.
- **Who owns it.** Company data has release decisions attached that aren't the user's alone to make. Raise it rather than assuming an industry dataset can be deposited.
- **What already requires something**: the journal's policy, the funder's terms, an institutional policy, and anything a reviewer has specifically asked for.

A journal's data policy is part of its author guidelines, so if a `journal-fit` profile exists for the target journal in `~/.claude/journal-profiles/`, the requirement may already be recorded there. If not, fetch the policy and add it.

## Step 2: Pick the repository

The rule of thumb: a community repository for the data type if one exists, a general-purpose repository if not. Reviewers and curators expect sequencing data in the sequence archives, not in Zenodo, and a general-purpose deposit of data that has a community home reads as avoidance.

`references/repositories.md` lists the ones that come up for this kind of work, what each takes, and what they need from you. Check it, then confirm against the repository's current submission guide, since requirements and size limits change.

Where a funder or journal names a repository, use that one.

## Step 3: Prepare the submission

Most rejections and delays come from metadata, not data. Assemble before uploading:

- The required metadata template for that repository, filled completely — sample attributes, organism and strain, tissue, sex, age, treatment groups, library and platform details for sequencing, instrument and acquisition parameters for mass spectrometry.
- Sample names consistent with the manuscript. If the paper says "XLAS-C1570S, 12 mo, n = 8", a reader should be able to find those eight samples in the deposit by name. Mismatched naming between paper and repository is a common and avoidable complaint.
- A README describing files, units, column meanings and anything a reader would otherwise guess wrong. Processed data with unlabeled columns is not usable data.
- Raw and processed data, where the repository takes both.
- A license. CC0 or CC BY for data unless something specifically argues against it; a code license separately.

Sex, strain and age as sample attributes are worth getting right rather than leaving blank — they're searchable, and for NIH-funded work they connect to the sex-as-a-biological-variable requirement.

## Step 4: Hold and release

Submit, record the accession, and set the release to hold until publication where the repository allows it. Many reviewers can see held records through a private link, which is what the journal usually wants.

Keep a note of the accession, the private reviewer link, the release date and the submitting account. Then make sure the release actually happens — a dataset still private a month after publication is a correction waiting to be requested, and nothing reminds you automatically.

## Step 5: Write the statements

Three different things, often confused:

**Data availability statement.** Name the repository, the accession, and how to reach it. Say where each dataset is if there's more than one. If some data can't be shared, say which and why in the same breath, rather than leaving a general sentence that implies everything is available. Avoid "available on request" where the journal accepts anything stronger — editors increasingly reject it, and it ages badly as people change institutions.

**Code availability statement.** Repository and version. For code, a GitHub repository alone isn't citable or permanent; archiving a release to Zenodo gives it a DOI that points at a fixed state, which is what a Methods section should cite.

**NIH Data Management and Sharing Plan.** A different document with its own structure, written at application time and covering data types, standards, preservation, access and oversight. `nih-grant-check` checks it as part of an application; this skill supplies the repository and metadata decisions it has to state.

Match the journal's required wording or template where it has one — several publishers specify the form, and `manuscript-prep`'s profile for the journal should record it.

## Output

The repository recommendation with the reason, what's needed to submit and what's still missing, then the accession and dates once there is one, then the drafted statements. Keep anything the user has to do themselves — account creation, agreeing to terms, release approval — in a short separate list, since those need their credentials and their decision.

Don't create repository accounts, agree to submission terms, or release a held dataset. Those are the user's to do.
