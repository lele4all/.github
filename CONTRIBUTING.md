# Contributing to LeLe

Thank you for your interest in LeLe (Let's Learn). This guide applies to every repository in the
[lele4all](https://github.com/lele4all) organization unless a repository provides its own.

## Current contribution model

LeLe has one primary maintainer with limited weekly time. To keep the project sustainable:

| Contribution | Status |
| --- | --- |
| Questions and ideas in [Discussions](https://github.com/lele4all/lele-playground/discussions) | ✅ Welcome |
| Issues (errors, broken links, content suggestions) | ✅ Welcome |
| Pull requests from external contributors | ⏳ Accepted after the first milestone |

The reasoning is recorded in
[ADR-0008](https://github.com/lele4all/lele-playground/blob/main/docs/adr/0008-contribution-model.md).
This file will be updated when pull requests open.

## Reporting a problem or suggesting content

1. Search existing issues and discussions first.
2. Open an issue using one of the provided forms.
3. Be specific: link the file, describe what you expected, and what you found.

For security problems, **do not open a public issue**. Follow [SECURITY.md](SECURITY.md).

## Standards every contribution must follow

- All content and code documentation are written in **English**.
- Follow the [content style guide](https://github.com/lele4all/lele-playground/blob/main/docs/conventions/content-style-guide.md)
  and the [repository layout convention](https://github.com/lele4all/lele-playground/blob/main/docs/conventions/repository-layout.md).
- Prefer free, local environments (Docker Compose, LocalStack, Kind, Minikube).
  If real cloud resources are required, state the expected cost and include cleanup steps.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.
- Work on short-lived branches from `main` (trunk-based development).
- Significant technical decisions are documented as ADRs.

## AI-assisted contributions

AI tools are welcome. Contributors remain responsible for reviewing and validating every line they submit.
See `AGENTS.md` in each repository for instructions aimed at AI coding agents.

## Licensing of contributions

By contributing, you agree that code is licensed under the MIT License and educational content under
Creative Commons Attribution 4.0 International, as described in each repository's `LICENSE` and `LICENSE-DOCS`.
Credit third-party sources and respect their licenses.

## Code of Conduct

Everyone participating in LeLe follows the [Code of Conduct](CODE_OF_CONDUCT.md).
