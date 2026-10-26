# Somnia Repository

**Somnia's independently maintained extension catalog**, hosted on GitHub.

[Add this catalog to a compatible Somnia / CloudStream extension manager](https://raw.githubusercontent.com/Enchirid/Somnia/refs/heads/master/repo.json)

## Installation

In the app's extension repository manager, use this full manifest URL:

```text
https://raw.githubusercontent.com/Enchirid/Somnia/refs/heads/master/repo.json
```

The manifest loads **547 entries in the imported starting catalog**. Adding a catalog does not automatically install every extension. Each extension still needs to be selected/installed as supported by the app.

## How it works

- `master` contains the automation, verified upstream configurations, custom provider source, and tests.
- `builds` contains the published catalog manifest and plugin index, plus provenance and integrity records.
- `upstream-master` preserves the original Adam Knight source baseline and Git history for reference.
- `main` is an initial staging/bootstrapping branch and is **not** the catalog's intended final default.
- GitHub Actions perform catalog preparation and integrity checks; scheduled publishing must not be considered active until the repository's default branch and required workflow branches are verified.

The imported catalog includes **all available items in its published snapshot**, not a curated subset. Extensions and streaming sites can fail or become unavailable independently of the repository.

## Origin and credits

With the upstream developers' permission as represented by the Somnia repository owner, the initial engine and full catalog were adapted from [Adam Knight Mega Repo](https://github.com/admknight/CloudstreamExtensions). Original package URLs, package identity, author attribution and integrity metadata are preserved where needed. Different extensions may have their own licenses and terms. The `upstream-master` branch retains the unmodified source reference.

**Somnia branding does not claim ownership of third-party extensions.**

## Safety

Updates must pass the inherited package verification and guarded publication procedures. Do not rewrite original pinned package URLs or hashes merely to remove an upstream name. The catalog is not a subscription entitlement or a guarantee of content availability.

This repository uses **GitHub**, not Supabase. It has no connection to Somnia's deferred Supabase-powered app updater.

## Development status

Source and catalog migration is in progress. Verify the GitHub Actions workflows on the Somnia branches before trusting automatic updates. To view the starting snapshot, see `builds/plugins.json`.
