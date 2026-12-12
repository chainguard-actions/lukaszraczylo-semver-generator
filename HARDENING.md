<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.78

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.78** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.76"`. Whoever controls that tag can change the image this action runs. Pin it to a digest, e.g. ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.76.

Locations:

- `action.yml:39`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.76@sha256:fb05361bd6e0d100a9eb1c8b879fa07d396390db6508f97db1f1c311236e8d67, keeping the docker:// scheme and tag inline.

