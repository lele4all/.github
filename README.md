# lele4all/.github

Organization-wide defaults for every repository in [lele4all](https://github.com/lele4all).

GitHub applies the files in this repository to any `lele-*` repository that does not define its own:

| File | Purpose |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Landing page shown on the organization profile |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute to any LeLe repository |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Community standards (Contributor Covenant 3.0) |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask questions |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Issue forms |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Pull request checklist |

This repository is the only exception to the `lele-` naming prefix, because GitHub requires the exact name `.github`.
See [ADR-0002](https://github.com/lele4all/lele-playground/blob/main/docs/adr/0002-hybrid-repository-strategy-and-naming.md).

## Reusable workflows

Workflows that more than two repositories need live here and are called with `workflow_call`.

| Workflow | Purpose |
| --- | --- |
| [`reusable-docs-quality.yml`](.github/workflows/reusable-docs-quality.yml) | Markdown lint and link check |
| [`reusable-trivy-config.yml`](.github/workflows/reusable-trivy-config.yml) | Misconfiguration scan with a pinned, checksum-verified Trivy CLI |

Call the docs checks from a repository that has `.markdownlint.jsonc` and `lychee.toml` at its root:

```yaml
jobs:
  docs:
    uses: lele4all/.github/.github/workflows/reusable-docs-quality.yml@main
```

Call the misconfiguration scan from a repository with Dockerfiles, Kubernetes manifests, Helm charts, or Terraform.
Deliberately insecure lesson examples go in that repository's `.trivyignore`, with a reason:

```yaml
jobs:
  trivy:
    uses: lele4all/.github/.github/workflows/reusable-trivy-config.yml@main
    with:
      skip-dirs: ".github"        # space-separated; default ".github"
      severity: "CRITICAL,HIGH"   # default
```

The reasoning, including why callers use `@main`, is recorded in
ADR-0010 in the [ecosystem decision records](https://github.com/lele4all/lele-playground/tree/main/docs/adr).

## License

Code is licensed under the [MIT License](LICENSE). Documentation is licensed under [CC BY 4.0](LICENSE-DOCS).
