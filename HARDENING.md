<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.100

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.100** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag rather than a SHA digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.98"`. Whoever controls that tag can change the image it points to, so a different image could run with no change to action.yml. Pin it to a digest instead, e.g. `docker://ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.98`.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.98@sha256:d5614800e66c6b69978f58063f8f571b82a7d87fa2cbfd65c163c8b9a5f941b6, keeping the docker:// scheme and the tag inline.

