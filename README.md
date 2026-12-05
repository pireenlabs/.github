# Pireen Labs — Organization Defaults & Engineering Standards

This repository is the central configuration hub for **Pireen Labs** (`@Pireen-Labs`). GitHub automatically inherits community health files, templates, and starter workflows from this repository across all repositories in the organization.

## Structure

| Path | Purpose |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) | Public organization profile rendered at [github.com/Pireen-Labs](https://github.com/Pireen-Labs) |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Default contribution workflow and PR standards |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Community behavior standards |
| [`SECURITY.md`](SECURITY.md) | Private vulnerability disclosure policy |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask questions and get help |
| [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/) | Default bug report, feature request, and issue chooser config |
| [`pull_request_template.md`](pull_request_template.md) | Default pull request checklist |
| [`workflow-templates/`](workflow-templates/) | Organization starter CI workflows shown in **Actions → New workflow** |
| [`.github/workflows/`](.github/workflows/) | Reusable CI workflows (`workflow_call`) and repo validation |
| [`templates/`](templates/) | Drop-in configs (`dependabot.yml`, `CODEOWNERS`) for new repositories |

## Using Reusable CI Workflows

New repositories can reuse our centralized CI pipelines instead of duplicating workflow logic:

**Node / TypeScript / Web / Mobile (React Native / Expo):**
```yaml
name: CI
on: [push, pull_request]
jobs:
  ci:
    uses: Pireen-Labs/.github/.github/workflows/reusable-node-ci.yml@main
```

**Python / ML:**
```yaml
name: CI
on: [push, pull_request]
jobs:
  ci:
    uses: Pireen-Labs/.github/.github/workflows/reusable-python-ci.yml@main
```

## Recommended Policies for Every New Repo

1. **Branch protection / Rulesets on `main`:** Require pull requests, at least 1 review (when collaborating), passing CI checks, and block force pushes.
2. **Dependabot:** Copy [`templates/dependabot.yml`](templates/dependabot.yml) to `.github/dependabot.yml` in the new repo.
3. **Secret scanning & Push protection:** Keep enabled in repository **Settings → Code security** so secrets are never committed.
4. **Overriding defaults:** Any repository can override an organization default by adding its own local file with the same path.
