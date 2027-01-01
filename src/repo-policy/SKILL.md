---
name: repo-policy
description: Configure GitHub repository policy for protected main, PR merge methods, CI-required merges, and tag-triggered artifact releases.
---

# Repo Policy

Use this skill when creating a new GitHub repository, configuring remote repository settings, branch protection, rulesets, pull request merge methods, required status checks, or release artifact workflows.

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
- Report that protection is not enforced by GitHub. Stop for any unverified reason protection cannot be configured, including missing credentials or permissions; the exception is not a workaround for those failures.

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
