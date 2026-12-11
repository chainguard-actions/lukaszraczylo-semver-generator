<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.76

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.76** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action in action.yml points to its image by a version tag that can be changed, not by a SHA digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.74"`. Anyone who can push to that tag can change the image this action runs. Pin it to a digest instead, e.g. `docker://ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.74`.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image in action.yml to its digest and kept the docker:// scheme and the tag inline: docker://ghcr.io/lukaszraczylo/semver-generator:1.18.74@sha256:dc91a5c599ccd7a0422ae58bd22e252b196db6975706b42f0ee53e4656db3f76. The digest came from a registry lookup. Not tested.

