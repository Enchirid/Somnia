# Somnia Custom Providers

The `custom-builds` branch hosts compiled custom extensions originally imported from [Adam Knight Mega Repo](https://github.com/admknight/CloudstreamExtensions), with permission reported by the Somnia repository owner.

**Six custom-provider entries** are published in [plugins.json](https://github.com/Enchirid/Somnia/blob/custom-builds/plugins.json). Their initial package bytes were copied without modification, with every imported Git blob SHA verified equal to the original.

**Repository URL:**
```text
https://raw.githubusercontent.com/Enchirid/Somnia/custom-builds/repo.json
```

- `plugins.json`: package identities, versions, integrity metadata and Somnia-hosted .cs3 links
- `repo.json`: Somnia custom-provider manifest
- `*.cs3` and `*.jar`: copied compiled extension packages
- `custom-builds-upstream`: immutable original imported snapshot

Building future versions uses `.github/workflows/custom-build.yml` on the `master` branch. **A successful GitHub Actions build has not yet been verified in Somnia**, so do not treat future automatic publication as active.

The original extension projects and their authors retain any applicable rights. This repository does not host videos or guarantee upstream provider availability.
