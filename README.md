<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Exordos OpenHands

Exordos element wrapper for OpenHands.

- Element name: `openhands`
- Verified element build: `1.48.0`
- Upstream archive: https://github.com/OpenHands/OpenHands/archive/refs/tags/v1.48.0.tar.gz

The pinned source and Elementizer plan are recorded in
`exordos/elementizer.json`. The build fetches the upstream application source.

## Build locally

Run from the repository root with the Exordos CLI and a public SSH key:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

Build artifacts go under `output/`.

## Versioning and releases

The Exordos CLI derives the element version from Git. A release tag on
`HEAD` sets the version. Without a release tag it generates a development
version.

## GitHub Actions

`.github/workflows/exordos-element.yml` uses the shared Exordos CI workflow.
It runs on pushes to branches other than `master`, on tags, and by manual
dispatch. Tag builds are marked as `latest`. Configure `PUSH_CFG` as a
repository secret for publishing.
