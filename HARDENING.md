<!-- markdownlint-disable -->

# Hardening Report: abarichello--godot-ci/4.7.2-stable

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **abarichello--godot-ci/4.7.2-stable** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image is 'docker://barichello/godot-ci', which has no tag and no digest, so it resolves to the mutable ':latest' tag. Whoever controls that tag can change the image this action runs. Pin it to a SHA256 digest, e.g. 'docker://barichello/godot-ci@sha256:<digest> # <tag>'.

Locations:

- `action.yml:9`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f15d33f..537dd0e 100644
--- a/action.yml
+++ b/action.yml
@@ -6,4 +6,4 @@ branding:
   icon: git-merge
 runs: 
   using: 'docker'
-  image: 'docker://barichello/godot-ci'
+  image: 'docker://barichello/godot-ci:latest@sha256:cdcca31e9194fd59a68a63f4b1b9c3981716819c520cd6f7966c5d72ca7246bd'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://barichello/godot-ci:latest@sha256:cdcca31e9194fd59a68a63f4b1b9c3981716819c520cd6f7966c5d72ca7246bd and kept the docker:// scheme. This digest is the one that ':latest' points to right now, and it matches the previous harden's patch. There is no '4.7.2-stable' image tag on Docker Hub (the lookup returned 404), so 'latest' is the tag upstream's untagged reference actually uses.

