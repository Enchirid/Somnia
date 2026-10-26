# Somnia Repository — Initial migration checkpoint

**Repository:** https://github.com/Enchirid/Somnia  
**Permission context:** the owner states Adam Knight's developers authorized the separate copy and adaptation.  
**Execution:** GitHub only; no Supabase service or credentials have been accessed or changed.

## Source and branch state

- `upstream-master` — original source and history, baseline commit `a49a0de83ec304b4ced7e27e710b5d8d9b8a8ded` (reference, unchanged).
- `master` — complete imported automation and custom-extension source, plus Somnia-specific configuration, documentation and manifest generator updates.
- `builds` — copy of the original published catalog's nine root files. `plugins.json` and `provenance.json` remain byte-identical to the imported snapshot. The manifest and README were rebranded for Somnia.
- `health-history` — eight provider-health and source-quality evidence files copied from the upstream health branch.
- `main` — staging bootstrap and a read-only verification workflow; **currently the GitHub default branch**.

## Verified integration facts

- 547 imported plugin records; all 547 `internalName`/name identities unique.
- 36 active and 2 inactive source records retained.
- `master/repo.json` and `builds/repo.json` identify **Somnia Repository** and point to this repo's published `builds/plugins.json`.
- The public raw manifest URL resolved through the GitHub connector:
  `https://raw.githubusercontent.com/Enchirid/Somnia/master/repo.json`
- Original third-party binary URLs, plugin identities, and verification metadata are deliberately unchanged. This is a self-hosted **catalog index** and automation source, not a mirror of every third-party compiled binary.
- The source generator `tools/merge_upstreams.py` now generates Somnia-branded `repo.json` metadata and uses Somnia's published catalog URL. Its security-anchored original pinned recovery source has not been blindly rewritten.
- The inherited guarded publication and integrity tooling remains present. The health workflow repo condition and build-history target were updated to `Enchirid/Somnia`.

## Verification and activation gates (NOT YET COMPLETED)

1. Visit **Actions** and confirm **Verify Somnia imported source and complete catalog** completes successfully. Its work is read-only. The connector does not currently expose a workflow-run listing, so its successful execution could not be independently confirmed here.
2. Inspect the imported workflow code and GitHub Actions permissions before permitting automatic writes. Existing upstream workflows may depend on original service-specific history, tags, secrets or ancillary branches.
3. Only after checks pass, change the repository's default branch from `main` to `master` in GitHub Settings. Scheduled `master` workflows only become active on the default branch.
4. Manually run/observe the **Update Aggregated Repository** workflow and confirm that it passes the integrity gates and publishes new `builds` artifacts without deleting previously verified plugins.
5. Independently audit the `custom-build.yml` pipeline: it still contains some upstream-specific branding and references to the `custom-builds` branch. Do not assume that custom binary rebuilding is ready simply because the full published catalog was copied.
6. Confirm the Somnia Android app can add the raw manifest and install permitted sample extensions. Do not bulk install 547 unreviewed packages.

## Known constraints

- This migration is a separate GitHub repository, **not a GitHub fork**.
- It preserves original project and contributor history in `upstream-master` and retains required third-party attributions.
- A full catalog is not equivalent to owning all original extension source code.
- Imported package URLs still depend on upstream package hosting; these must not be changed until alternative binaries are independently verified.
- Somnia's `shortcode` config says `somnia`, but a global shortcode alias has not been registered; **use the full manifest URL**.
- Automation code is present; full workflow runs, scheduled publication, runtime health checks, and end-to-end Android installation have not yet been verified.

**Release readiness:** initial migration staged and catalog accessible; automated production activation pending.
