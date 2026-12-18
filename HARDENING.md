<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.80

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.80** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a tag that can be changed, not to a SHA digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.78"`. Whoever controls that tag can repoint it to a different image. To fix it, pin the image by digest, e.g. `docker://ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.78`.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.78@sha256:d3321207903cc0285791507e96a25151ff656a26884c7e8efece94d37aa53c8a, keeping the docker:// scheme and the tag inline.

