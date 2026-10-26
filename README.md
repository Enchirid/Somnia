# Somnia Repository

The initial migration from Adam Knight's extension aggregator has been staged in this independently owned repository, using permission arranged by the owner.

**Imported and verified via GitHub file reads:**
- Original complete source and Git history on [`upstream-master`](https://github.com/Enchirid/Somnia/tree/upstream-master)
- Adapted Somnia code on [`master`](https://github.com/Enchirid/Somnia/tree/master)
- Published [`builds` catalog](https://github.com/Enchirid/Somnia/tree/builds): **547 entries** and their original integrity/provenance metadata
- Provider history snapshot on `health-history`
- Repository-owned [`repo.json`](https://raw.githubusercontent.com/Enchirid/Somnia/master/repo.json)

**Start here:** [Somnia source README](https://github.com/Enchirid/Somnia/blob/master/README.md) and [migration status](https://github.com/Enchirid/Somnia/blob/master/SOMNIA_MIGRATION_STATUS.md).

The GitHub Actions [read-only verification](https://github.com/Enchirid/Somnia/actions/workflows/verify-somnia-import.yml) is configured. Its run result has not been independently verified through the connected GitHub API.

## Enable scheduled automation after verification

The default branch is still `main`, which keeps the imported publication workflows dormant.

After the verification job passes and the workflows have been reviewed, set **Settings → General → Default branch → `master`**. This will allow the imported scheduled GitHub Actions on `master` to operate. Confirm the first guarded catalog publish before depending on automatic updates.

No Supabase connection or modification was made. The original code is retained on `upstream-master` for attribution and comparison.
Verification trigger
