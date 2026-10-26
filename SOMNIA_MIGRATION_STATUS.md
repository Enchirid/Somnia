# Somnia Repository — migration and recovery status

**Repository:** https://github.com/Enchirid/Somnia  
**Status:** source/catalog migration complete at the Git-data level; CI execution and Android runtime acceptance **NOT yet verified**.  
**Independence:** separate public GitHub repository (not GitHub fork); source origin and third-party attribution preserved under permission represented by the Somnia owner.

## Imported branches

- `upstream-master`: original Adam Knight `master` commit `a49a0de83ec304b4ced7e27e710b5d8d9b8a8ded`, unchanged Git history
- `master`: adapted Somnia source, automated catalog and custom provider scripts, verification safeguards
- `builds`: published **547 entries**, all unique, including original byte-identical `plugins.json` and `provenance.json`; Somnia-branded `repo.json`
- `health-history`: imported original provider health and quality reports
- `custom-builds-upstream`: byte-identical 18-file custom-build tree from upstream
- `custom-builds`: **18 files**, including **15 unchanged compiled .cs3/.jar assets**; Somnia-branded README and manifests, six custom-provider URLs changed to point to the byte-identical Somnia-hosted artifacts
- `main`: still the default staging branch. Read-only verification and smoke-test workflow definitions reside here.

## Published manifest URLs

Full extension catalog:
`https://raw.githubusercontent.com/Enchirid/Somnia/master/repo.json`

Six separately compiled custom providers:
`https://raw.githubusercontent.com/Enchirid/Somnia/custom-builds/repo.json`

The main catalog still uses original third-party package download URLs and SHA-256 hashes. Somnia does not claim to own these extensions.

## Somnia-specific source changes

- GitHub-hosted `sources.json` indexes for `local-pinned-recovery`, `manual-recovery`, and `adam-custom`; stable source IDs preserved for existing security approvals
- Strict local-file allowlist in `tools/merge_upstreams.py` changed to the exact Somnia-owned pinned-recovery location, without loosening immutable-binary validation
- `build.gradle.kts` local repository fallback updated to Somnia
- Custom-provider and full-catalog manifest generators now emit Somnia URLs, not Adam Knight's
- Generated README eliminates unregistered shortcode claims and upstream-only companion service links
- Original compiled binaries and third-party plugin identity/hash fields are not rewritten

## Fail-closed publication gate

Write-capable workflows now require the GitHub Actions repository variable
`SOMNIA_ENABLE_PUBLICATION = true`. This variable is **not set**. Do **not** set it until verification passes.

This gate protects the main aggregator, custom builds, health-history writer, scheduled backstop, issue sync, integrity issue resolution, and manual release process. A legacy one-time branch cleanup action also retains its original-repository-only condition and cannot execute on Somnia.

## Unverified / outstanding

1. **GitHub Actions are not launching:** GitHub API still lists only the original failed importer run, despite web-editor commits, enabled workflows and manual dispatch attempts. The failed importer reported a GitHub App token without workflow-writing permission; that does **not** by itself prove the reason newer workflows have zero runs.
2. **Actions Policies / Policy insights:** owner must inspect the repository administrative pages. Current connected GitHub tool does not expose these settings or a workflow-dispatch action. If no restriction is found, contact GitHub Support with the no-run evidence.
3. **Run read-only verification:** `.github/workflows/verify-somnia-import.yml` on `main` checks original source syntax, 547-entry catalog, 36 configured feeds, manifest URLs, health snapshot, six custom packages, byte sizes and SHA-256.
4. **Verify guarded aggregator in staging:** do not authorize production writes until read-only verification and scheduled behavior are observed.
5. **Confirm Android end-to-end behavior:** add Somnia manifest, load packages, install a permitted sample extension, and verify content/playback separately. Static reachability is not a guarantee of provider uptime.
6. **Enable live publishing deliberately:** only after all tests pass, change default branch from `main` to `master`; separately set the opt-in publication variable to `true` with understanding that scheduled workflows will then be allowed to write.
7. **Runtime regression and 1:1 parity:** scheduled pipeline and custom plugin compilation have not yet passed on Somnia. They remain unverified until GitHub Actions runs successfully.

**No Supabase work was performed.** Somnia's future app update checker remains deferred.
