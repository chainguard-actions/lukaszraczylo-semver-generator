<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.98

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.98** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action pulls its image by a mutable tag, not a SHA256 digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.96"`. Whoever controls that tag can point it at a different image. Pin it as `ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.96`.

Locations:

- `action.yml:39`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.96@sha256:083cfb86df7db3b37211e273fe581cf06af3372c2765009caaef76ad5c4fa6e7 (docker:// scheme and the tag stay inline).

