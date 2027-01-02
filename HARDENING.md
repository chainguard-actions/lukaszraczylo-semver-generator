<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.102

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.102** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.100"`. Whoever controls that registry tag can swap the image. Pin it to a digest, e.g. `docker://ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.100`.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.100@sha256:833f4091fbcd9c83b6296c6dc5b46494fdf18113223d1a93fb2afef406b13ae5, keeping the docker:// scheme and the tag inline.

