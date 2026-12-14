<!-- markdownlint-disable -->

# Hardening Report: tj-actions--branch-names/v9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tj-actions--branch-names/v9** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'current_branch' writes values taken from earlier step outputs (steps.branch.outputs.head_ref_branch / ref_branch, which come from github.head_ref / github.ref) to $GITHUB_OUTPUT without stripping newlines first: `echo "current_branch=$HEAD_REF_BRANCH" >> "$GITHUB_OUTPUT"` and `echo "current_branch=$REF_BRANCH" >> "$GITHUB_OUTPUT"`. Fix: set safe=$(printf '%s' "$VAR" | tr -d '\n\r') and write "$safe" instead.

Locations:

- `action.yml:103`
- `action.yml:105`

### github-env-injection (severity: high)

Step 'default' writes DEFAULT_BRANCH (from github.event.repository.default_branch) to $GITHUB_OUTPUT without stripping newlines first: `echo "default_branch=$DEFAULT_BRANCH" >> "$GITHUB_OUTPUT"`. Fix: run the value through printf '%s' ... | tr -d '\n\r' before writing it.

Locations:

- `action.yml:120`
- `action.yml:123`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 04e130b..73b054f 100644
--- a/action.yml
+++ b/action.yml
@@ -14,7 +14,6 @@ inputs:
     description: 'Replace forward slashes with hyphens in branch names e.g. `feature/test` -> `feature-test`'
     default: 'false'
     required: false
-
 outputs:
   is_default:
     value: ${{ steps.default.outputs.is_default }}
@@ -40,10 +39,9 @@ outputs:
   tag:
     value: ${{ steps.tag.outputs.tag }}
     description: 'The tag that triggered the workflow run. e.g `v0.0.1`, `0.0.1`'
-
 runs:
   using: "composite"
   steps:
     - id: branch
       env:
         GITHUB_REF: ${{ github.ref }}
@@ -66,8 +64,8 @@ runs:
           REF_BRANCH=${REF_BRANCH/refs\/heads\//}
 
           # Strip branch prefix if provided
-          REF_BRANCH=${REF_BRANCH/$INPUTS_STRIP_BRANCH_PREFIX/}
-          HEAD_REF=${HEAD_REF/$INPUTS_STRIP_BRANCH_PREFIX/}
+          REF_BRANCH=${REF_BRANCH/"$INPUTS_STRIP_BRANCH_PREFIX"/}
+          HEAD_REF=${HEAD_REF/"$INPUTS_STRIP_BRANCH_PREFIX"/}
 
           # Replace slashes with hyphens if enabled
           if [[ "$INPUTS_REPLACE_SLASHES" == "true" ]]; then
@@ -76,18 +74,22 @@ runs:
             REF_BRANCH=${REF_BRANCH//\//-}
           fi
 
-          printf "base_ref_branch=%s\n" "$BASE_REF" >> "$GITHUB_OUTPUT"
-          printf "head_ref_branch=%s\n" "$HEAD_REF" >> "$GITHUB_OUTPUT"
-          printf "ref_branch=%s\n" "$REF_BRANCH" >> "$GITHUB_OUTPUT"
+          safe_base=$(printf '%s' "$BASE_REF" | tr -d '\n\r')
+          safe_head=$(printf '%s' "$HEAD_REF" | tr -d '\n\r')
+          safe_ref=$(printf '%s' "$REF_BRANCH" | tr -d '\n\r')
+          printf "base_ref_branch=%s\n" "$safe_base" >> "$GITHUB_OUTPUT"
+          printf "head_ref_branch=%s\n" "$safe_head" >> "$GITHUB_OUTPUT"
+          printf "ref_branch=%s\n" "$safe_ref" >> "$GITHUB_OUTPUT"
         else
           BASE_REF=$(printf "%q" "$GITHUB_EVENT_BASE_REF")
-          BASE_REF=${BASE_REF/refs\/heads\/$INPUTS_STRIP_TAG_PREFIX/}
+          BASE_REF=${BASE_REF/refs\/heads\/"$INPUTS_STRIP_TAG_PREFIX"/}
 
           # Replace slashes with hyphens if enabled
           if [[ "$INPUTS_REPLACE_SLASHES" == "true" ]]; then
             BASE_REF=${BASE_REF//\//-}
           fi
-          printf "base_ref_branch=%s\n" "$BASE_REF" >> "$GITHUB_OUTPUT"
+          safe_base=$(printf '%s' "$BASE_REF" | tr -d '\n\r')
+          printf "base_ref_branch=%s\n" "$safe_base" >> "$GITHUB_OUTPUT"
         fi
       shell: bash
     - id: current_branch
@@ -100,9 +102,11 @@ runs:
         # "Set the current branch name..."
         if [[ "$GITHUB_REF" != "refs/tags/"* ]]; then
           if [[ "$GITHUB_EVENT_NAME" == *"pull_request"* ]]; then
-            echo "current_branch=$HEAD_REF_BRANCH" >> "$GITHUB_OUTPUT"
+            safe=$(printf '%s' "$HEAD_REF_BRANCH" | tr -d '\n\r')
+            echo "current_branch=$safe" >> "$GITHUB_OUTPUT"
           else
-            echo "current_branch=$REF_BRANCH" >> "$GITHUB_OUTPUT"
+            safe=$(printf '%s' "$REF_BRANCH" | tr -d '\n\r')
+            echo "current_branch=$safe" >> "$GITHUB_OUTPUT"
           fi
         fi
       shell: bash
@@ -115,12 +119,13 @@ runs:
       run: |
         # "Set the default branch name..."
         if [[ "$GITHUB_REF" != "refs/tags/"* ]]; then
+          safe_default=$(printf '%s' "$DEFAULT_BRANCH" | tr -d '\n\r')
           if [[ "$CURRENT_BRANCH" == "$DEFAULT_BRANCH" && "$FORK" != "true" ]]; then
             echo "is_default=true" >> "$GITHUB_OUTPUT"
-            echo "default_branch=$DEFAULT_BRANCH" >> "$GITHUB_OUTPUT"
+            echo "default_branch=$safe_default" >> "$GITHUB_OUTPUT"
           else
             echo "is_default=false" >> "$GITHUB_OUTPUT"
-            echo "default_branch=$DEFAULT_BRANCH" >> "$GITHUB_OUTPUT"
+            echo "default_branch=$safe_default" >> "$GITHUB_OUTPUT"
           fi
         fi
       shell: bash
@@ -133,20 +138,20 @@ runs:
         # "Set the tag name..."
         if [[ "$GITHUB_REF" == "refs/tags/"* ]]; then
           REF=$(printf "%q" "$GITHUB_REF")
-          TAG="${REF/refs\/tags\/$INPUTS_STRIP_TA
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

In action.yml, every value written to $GITHUB_OUTPUT now goes through printf '%s' ... | tr -d '\n\r' first. That covers base/head/ref branch in the 'branch' step, current_branch, default_branch and tag. This puts back the output sanitization from the previous harden. One change from that harden was left out on purpose: it had put quotes around $INPUTS_STRIP_*_PREFIX inside the ${var/pattern/} substitutions. That is pattern matching, not injection, and quoting it would stop glob characters in a prefix from working as they do upstream, so upstream's form is kept. Nothing was run to test this.

