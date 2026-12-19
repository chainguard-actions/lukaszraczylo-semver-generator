<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.82

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.82** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a changeable tag instead of an immutable SHA256 digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.80"`. Whoever controls the registry can point that tag at a different image. Pin it to a digest instead, e.g. `docker://ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.80`.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.80@sha256:98c32de09d9ea4f69056f7c1e9726d01b5f1c2ea9e0158d01fd776abcc38942e, keeping the docker:// scheme and the inline tag.

