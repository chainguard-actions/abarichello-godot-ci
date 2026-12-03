<!-- markdownlint-disable -->

# Hardening Report: abarichello--godot-ci/4.6.3-stable

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **abarichello--godot-ci/4.6.3-stable** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image references a mutable Docker image with no tag or SHA digest, so it resolves to :latest: `image: 'docker://barichello/godot-ci'`. Pin it to a digest, e.g. docker://barichello/godot-ci@sha256:<64-hex-digest> # <tag>.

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

I pinned runs.image in action.yml to the current digest of the `:latest` tag, keeping the docker:// scheme and the tag in the reference: docker://barichello/godot-ci:latest@sha256:cdcca31e9194fd59a68a63f4b1b9c3981716819c520cd6f7966c5d72ca7246bd. Upstream used the untagged image, which means latest, so I kept that tag rather than switching to a version tag. The digest is different from the one the previous harden used (622e5ca8...) because `latest` has been pushed again since then. This one change covers both the unpinned image finding and the re-applied prior fix. Nothing has been run against the new image.

