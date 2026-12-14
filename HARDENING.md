<!-- markdownlint-disable -->

# Hardening Report: tj-actions--branch-names/v9.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tj-actions--branch-names/v9.0.2** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'current_branch' writes workflow-controlled values to $GITHUB_OUTPUT without the `printf '%s' ... | tr -d '\n\r'` step. HEAD_REF_BRANCH and REF_BRANCH come from steps.branch.outputs, which are built from github.head_ref / github.ref. Offending lines: `echo "current_branch=$HEAD_REF_BRANCH" >> "$GITHUB_OUTPUT"` and `echo "current_branch=$REF_BRANCH" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:105`

### github-env-injection (severity: high)

Step 'default' writes DEFAULT_BRANCH (from github.event.repository.default_branch) to $GITHUB_OUTPUT without the `printf '%s' ... | tr -d '\n\r'` step. Offending line: `echo "default_branch=$DEFAULT_BRANCH" >> "$GITHUB_OUTPUT"` (it appears in both branches of the if).

Locations:

- `action.yml:121`

### github-env-injection (severity: high)

Step 'branch' writes BASE_REF, HEAD_REF and REF_BRANCH to $GITHUB_OUTPUT using `printf "base_ref_branch=%s\n" "$BASE_REF" >> "$GITHUB_OUTPUT"` and similar lines. These values come from github.base_ref / github.head_ref / github.ref / github.event.base_ref and from inputs.strip_*_prefix. They pass through `printf "%q"`, which escapes newlines in practice, but the check's required `printf '%s' ... | tr -d '\n\r'` step is not applied right before the writes.

Locations:

- `action.yml:82`
- `action.yml:93`

### github-env-injection (severity: high)

Step 'tag' writes TAG, which is derived from github.ref and inputs.strip_tag_prefix, to $GITHUB_OUTPUT using `printf "tag=%s\n" "$TAG" >> "$GITHUB_OUTPUT"`. The value passes through `printf "%q"`, but the check's required `printf '%s' ... | tr -d '\n\r'` step is not applied right before the write.

Locations:

- `action.yml:142`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed all four github-env-injection findings in action.yml. Every value written to $GITHUB_OUTPUT now goes through `printf '%s' "$VAR" | tr -d '\n\r'` first, then the cleaned SAFE_* variable is written. This covers base_ref_branch, head_ref_branch and ref_branch in the 'branch' step (both paths of its if), current_branch, default_branch and tag. The cleaning is a separate assignment, not wrapped around another command, so failures still stop the step. Nothing else changed: the existing printf %q escaping, prefix stripping and slash replacement work as before, and the default-branch comparison still uses the original values. I haven't run the action or the analysis again after the edit.

