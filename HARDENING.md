<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.94

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.94** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's image is referenced by a mutable tag, not a SHA256 digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.92"`. Whoever controls the registry can re-push that tag and change the code the action runs. Pin it as ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.92.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.92@sha256:0d45c6585561305a3712253112582b1d2ca95e8163b8cac20a3af4d9944ec767, keeping the docker:// scheme and the tag inline.

