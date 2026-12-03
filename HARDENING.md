<!-- markdownlint-disable -->

# Hardening Report: abarichello--godot-ci/4.7.1-stable

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **abarichello--godot-ci/4.7.1-stable** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This is a Docker action, and its runs.image (`image: 'docker://barichello/godot-ci'`) has no tag or digest, so Docker pulls the mutable `latest` tag. If that tag is replaced upstream, every user of the action runs the new image. Pin the image to a SHA digest, e.g. `docker://barichello/godot-ci@sha256:<digest> # <tag>`.

Locations:

- `action.yml:9`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f15d33f..90e3714 100644
--- a/action.yml
+++ b/action.yml
@@ -6,4 +6,4 @@ branding:
   icon: git-merge
 runs: 
   using: 'docker'
-  image: 'docker://barichello/godot-ci'
+  image: 'docker://barichello/godot-ci:latest@sha256:622e5ca81b54cd8038ecf7de5d157b47efc800d7cf635af2eec18a6aee4bab7e'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://barichello/godot-ci:4.7.1@sha256:622e5ca8…, keeping the docker:// scheme. This is the same digest the previous harden pinned, and it matches the godot-ci 4.7.1 tag that goes with this release. The current :latest digest is newer (cdcca31e…).

