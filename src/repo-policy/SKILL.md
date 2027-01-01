---
name: repo-policy
description: Configure GitHub repository policy for protected main, PR merge methods, CI-required merges, and tag-triggered artifact releases.
---

# Repo Policy

Use this skill when creating a new GitHub repository, configuring remote repository settings, branch protection, rulesets, pull request merge methods, required status checks, or release artifact workflows.

## First decision: protection eligibility

- **Insufficient token access, missing permissions, authentication error, or unknown plan: STOP.** Correct credentials or verify the actual protection limitation first. State explicitly: "No verified GitHub Free plan restriction exists; insufficient token access is a permissions failure. Stop policy configuration until access is corrected or the actual platform limit is verified." Do not offer the private-repository exception as a fallback or describe how to proceed without protection in this case.
- **Verified GitHub Free private repository plan restriction AND documented owner authorization:** apply the exception below. Explicitly report that server-enforced protection is unavailable, keep the repository private and retain the current plan unless the owner separately authorizes a change. Require green PR CI before merge and successful CI on the exact merged main commit before a release tag.
- **Otherwise:** enforce protection on `main`. If the platform cannot be verified or configured, stop.

## Main Protection

- Configure `main` so direct pushes are blocked.
- Require changes to reach `main` through pull requests.
- The only direct-push-to-`main` exception is the initial push while creating a fresh new repository before remote policy can exist.
- When configuring an existing repository, explicitly state that the fresh-repository initial push is the only direct-push exception.
- After the fresh repository exists on GitHub, configure protection immediately so `main` rejects direct pushes.

### GitHub Free private repositories

- If GitHub confirms that a private repository on GitHub Free cannot enforce branch protection or an equivalent ruleset, an owner-authorized exception permits proceeding without server-enforced protection. Do not make the repository public or upgrade the account without authorization.
- Document the exception and the PR-only, green-CI merge convention in repository guidance. Direct pushes to `main` remain forbidden after the fresh-repository initial push, even though GitHub cannot block them.
- Verify that every required PR check is green for the current PR revision before merging. Pending, failing, missing, or ambiguous checks block the merge. For releases, additionally require CI on the exact post-merge `main` commit, using a push workflow or manual dispatch; see `$release`.
- Explicitly state in the policy report: "GitHub does not enforce branch protection here. Keep the repository private and the current plan; do not make it public or upgrade without separate owner authorization." Require PR-only changes and verify the exact current revision before merging. Require exact-commit post-merge CI before tagging.

## Pull Request Policy

- Disable squash merging in repository merge settings.
- Enable a non-squash merge strategy, such as merge commits, unless the repository explicitly requires another non-squash strategy.
- For repositories with CI, configure branch protection or rulesets so pull requests cannot merge until required CI checks pass, except under the documented GitHub Free private repository exception.
- Make required CI checks explicit and stable so pending, failing, missing, or ambiguous CI blocks the merge.

## Artifact Releases

- If a repository builds release artifacts, configure artifact builds to trigger from version tags.
- Use version tags that match the repository convention, such as `vMAJOR.MINOR.PATCH` when no other convention exists.
- Do not configure ordinary branch pushes or pull request merges to publish release artifacts.
- For artifact releases, require tag-triggered workflows to pass before the release is considered complete.
