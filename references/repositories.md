# Repositories by data type

**Written from memory on 2026-12-11 and not verified against the repositories' current submission guides.** Size limits, metadata requirements, embargo rules and submission routes all change. Confirm against the repository's own guide before relying on anything here, and record the URL and date when you do. To find a repository for a data type not listed, use FAIRsharing (`https://fairsharing.org`) or re3data (`https://re3data.org`), or the NIH generalist repository list.

## Sequencing and expression

| Repository | Takes | Notes |
|---|---|---|
| **GEO** (NCBI) | Processed functional genomics — RNA-seq, microarray, ChIP-seq, scRNA-seq | Entry point for most transcriptomics. Raw reads are forwarded to SRA, so one submission usually covers both. Needs a metadata spreadsheet and processed data matrices. Returns a GSE accession; supports hold-until-published with a reviewer token |
| **SRA** (NCBI) | Raw sequence reads | Requires a BioProject and a BioSample per sample first. Submit the original basecalls, not trimmed files, unless there's a reason |
| **BioProject / BioSample** | The study and sample records everything else hangs off | Create these first. Sample attributes — organism, strain, sex, tissue, age, treatment — are where submissions stall |
| **dbGaP** | Controlled-access human genomic and phenotype data | Institutional approval and a data access committee. Months, not weeks. Needed when consent and identifiability rule out open deposit |
| **ENA / ArrayExpress / BioStudies** (EBI) | European equivalents | Data are exchanged with NCBI; pick one side and don't double-deposit |

## Proteomics and metabolomics

| Repository | Takes | Notes |
|---|---|---|
| **PRIDE** (via ProteomeXchange) | Mass spec proteomics, raw and processed | The expected home. Returns a PXD accession |
| **MetaboLights** (EBI) | Metabolomics, raw and processed, with study metadata | Curated; expect curator questions |
| **Metabolomics Workbench** (NIH) | Metabolomics | The NIH-side alternative; returns a study ID |

## Imaging and structures

- **BioImage Archive** (EBI) for raw biological imaging; **IDR** for image data with analysis
- **EMPIAR** for cryo-EM raw data, **PDB** for structures
- Histology and microscopy with no community home usually ends up in a general-purpose repository with a thorough README

## Clinical and physiological

- **ClinicalTrials.gov** results posting, where the study is registered — a legal requirement for applicable trials, separate from any data deposit
- **PhysioNet** for waveform and physiological signal data
- **OpenNeuro** for neuroimaging (BIDS format)
- Human subjects data generally: check consent and identifiability before choosing anything open

## General purpose

| Repository | Notes |
|---|---|
| **Zenodo** | DOI per deposit, versioned, 50 GB per record by default with more on request, free. Integrates with GitHub so a release is archived and gets its own DOI — the standard way to make analysis code citable |
| **Dryad** | Curated, DOI, aimed at data underlying publications; charges a fee, often covered by institutional membership |
| **Figshare** | DOI, fast, light curation. Some publishers host their own Figshare instance for supplementary data |
| **OSF** | Project-level hosting with components and preregistration; useful when data, code and materials belong together |

Use one of these when there's no community repository for the data type — not as a way around one that exists.

## Other things worth depositing

- **protocols.io** for methods, citable with a DOI, and useful where a Methods section can't hold the detail
- **Addgene** for plasmids
- **MGI** for mouse strain records and nomenclature; a new line described in a paper should have correct nomenclature and a strain record, which reviewers of model papers do check
- **GitHub + Zenodo** for analysis code: GitHub for the working repository, a tagged release archived to Zenodo for the citation

## What to verify per repository before submitting

- Current metadata template and required sample attributes
- Size limits and upload route (web, FTP, Aspera, command-line tool)
- Whether hold-until-published is supported, and how a reviewer link is generated
- Expected turnaround from submission to accession, and to release
- License options
- Whether the target journal or funder names this repository or another one
