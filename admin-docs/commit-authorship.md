<!--
SPDX-FileCopyrightText: 2026 The P4 Language Consortium

SPDX-License-Identifier: Apache-2.0
-->

# Require human authorship across P4 repositories

The [workflow](../.github/workflows/commit-authorship.yml) checks each commit
introduced by a pull request or merge group. It checks the Git author and
lines beginning with `Author:`, `Co-authored-by:`, `Signed-off-by:`,
`Reviewed-by:`, or `Acked-by:` in the commit message. It reports the commit
ID and the field to correct. It matches
known tool names and addresses, so it cannot establish who actually wrote a
change. A bare name like `Claude` can also refer to a person. Review these
matches before enforcing the rule.

The [P4 policy](../AIPOLICY.md) permits AI assistance. First-time contributors
must disclose it, for example with `Assisted-by: Claude` or a sentence in the
PR description. Preserve human co-authors and DCO sign-offs.

## Rollout

1. Merge the workflow into `p4lang/.github` on `main`. Review changes to this
   file carefully: the ruleset follows that branch across the organization.
2. As an organization owner, create the [branch ruleset](commit-authorship.json)
   once with a token that can manage organization rulesets:

   ```sh
   gh api --method POST orgs/p4lang/rulesets --input admin-docs/commit-authorship.json
   ```

   Or use [organization rulesets](https://github.com/organizations/p4lang/settings/rules):
   **New branch ruleset → Evaluate → All repositories → Default branch →
   Require workflows to pass before merging**. Select `p4lang/.github` and
   `.github/workflows/commit-authorship.yml` on `main`. Allow branch creation
   so that new repositories can initialize. No per-repository files are needed.
3. Check **Rule Insights** and the Actions logs. Verify a fork PR, a human
   author with an AI disclosure, and an earlier commit with a tool co-author.
   To run the workflow for an existing PR, push a commit or reopen the PR.
4. Before switching to **Active**, confirm that each target accepts changes
   through PRs. Required workflows block direct updates, including automated
   releases and upstream syncs. Exclude repositories that need direct pushes.
   For a staged rollout, narrow the rule to `p4c` before activation, then
   expand it as maintainers confirm readiness. Switch back to **Evaluate**
   to stop blocking merges.

The workflow checks the commits available at run time. A maintainer can
still edit the final squash message after CI passes. To cover that message
or repositories that allow direct pushes, use a separate **Restrict commit
metadata** rule for known tool author emails and trailers. GitHub's
native rule cannot inspect the Git author name.

See GitHub's [ruleset workflow requirements](https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-workflows-to-pass-before-merging).
