<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.72

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.72** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action references a mutable image tag instead of a SHA digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.70"`. Pin to `ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.70`.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.70@sha256:f351a727568d88290b9dae49d6b24bffb608baf17a754002e20db2d58144887e, keeping the docker:// scheme and the inline tag.

