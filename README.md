# Somnia Repository — Published Catalog

This branch stores Somnia's installer-facing extension index, including the full original catalog snapshot and accompanying provenance/integrity records.

**Catalog:** `plugins.json` — initially 547 extensions  
**Manifest:** `repo.json` — points to this repository's own `builds/plugins.json`  
**Integrity records:** `provenance.json`, `merge-report.json`, `release-diff.json`, `STATUS.md`

This snapshot originated from [Adam Knight Mega Repo](https://github.com/admknight/CloudstreamExtensions) under permission arranged by the Somnia repository owner. Plugin source and download URLs remain unchanged to preserve provenance, package verification, and extension compatibility.

Do not manually modify plugin identity, hash, or binary URL fields without verifying the corresponding package bytes. Updates are planned to be managed by GitHub Actions after workflow validation.
