<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Agent Guide: OpenHands

## Scope

This repository packages OpenHands as the Exordos `openhands` element.
The build fetches the pinned upstream archive.

## Source of truth

- `exordos/elementizer.json` records the upstream source and Elementizer plan.
- `exordos/exordos.yaml` describes the local build.
- `exordos/manifests/` holds deployment manifests.
- `exordos/images/` holds image build and runtime scripts.

When updating upstream, verify the release and keep the source URL, version,
manifests, and scripts consistent. Create or move release tags only when
requested. Keep generated artifacts and credentials out of commits.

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
