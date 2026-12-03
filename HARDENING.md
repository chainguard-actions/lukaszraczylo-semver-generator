<!-- markdownlint-disable -->

# Hardening Report: lukaszraczylo--semver-generator/v1.18.63

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lukaszraczylo--semver-generator/v1.18.63** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a docker action whose runs.image uses a mutable tag instead of a SHA256 digest: `image: "docker://ghcr.io/lukaszraczylo/semver-generator:1.18.61"`. Whoever controls that registry tag can change the image the action runs. Pin it to a digest instead, e.g. ghcr.io/lukaszraczylo/semver-generator@sha256:<digest> # 1.18.61.

Locations:

- `action.yml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/lukaszraczylo/semver-generator:1.18.61@sha256:8c5dce74980eb18a2756868824790e6766ec2b402734e207732f15e9dc8e0ce6. I got the digest with lookup_container_digest. The docker:// scheme and the 1.18.61 tag are still in the reference. I didn't run the action after the change.

