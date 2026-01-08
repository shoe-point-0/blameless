# blameless

## PR reviewer co-author automation

This repo includes a reusable GitHub workflow at `.github/workflows/reusable-add-coauthor-on-approval.yml` that, when someone **approves** a PR, appends a `Co-authored-by: ...` trailer for that reviewer into the PR description.

Example caller workflow: `.github/workflows/add-coauthor-on-approval.yml`.

Notes:
- Git blame attribution comes from commit authorship; `Co-authored-by` trailers do not change blame. This workflow helps ensure reviewers are credited in the resulting merge/squash commit message (when that message includes the PR description).
- If you use **Squash and merge**, make sure the squash commit message includes the PR description (or at least the `Co-authored-by` lines).

### Reuse from another repo

```yaml
name: Add Co-Author On PR Approval
on:
  pull_request_review:
    types: [submitted]
jobs:
  add-coauthor:
    uses: OWNER/REPO/.github/workflows/reusable-add-coauthor-on-approval.yml@REF
    with:
      base_ref: main
    secrets:
      github_token: ${{ secrets.GITHUB_TOKEN }}
```
