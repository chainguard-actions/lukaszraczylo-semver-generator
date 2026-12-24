<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.86

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.86** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image points to a tag that can be changed, not a SHA digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.84"`. To fix it, pin the image by digest, e.g. `docker://ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.84`.

Locations:

- `action.yml:39`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to its digest while keeping the docker:// scheme and the tag inline: docker://ghcr.io/lukaszraczylo/semver-generator:1.18.84@sha256:61f7a23746fe18ce5aea9527f880039300fdf6392a7df89a3e3953d7e2329322. The digest came from lookup_container_digest.

