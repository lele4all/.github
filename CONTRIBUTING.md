# Contributing to LeLe

Thank you for your interest in LeLe (Let's Learn). This guide applies to every repository in the
[lele4all](https://github.com/lele4all) organization unless a repository provides its own.

## Current contribution model

LeLe has one primary maintainer with limited weekly time. To keep the project sustainable:

| Contribution | Status |
| --- | --- |
| Questions and ideas in [Discussions](https://github.com/lele4all/lele-playground/discussions) | ✅ Welcome |
| Issues (errors, broken links, content suggestions) | ✅ Welcome |
| Pull requests from external contributors | ✅ Welcome since the first milestone (2026-12-20) |

The reasoning is recorded in
[ADR-0008](https://github.com/lele4all/lele-playground/blob/main/docs/adr/0008-contribution-model.md).

## Reporting a problem or suggesting content

1. Search existing issues and discussions first.
2. Open an issue using one of the provided forms.
3. Be specific: link the file, describe what you expected, and what you found.

For security problems, **do not open a public issue**. Follow [SECURITY.md](SECURITY.md).

## Opening a pull request

1. **Small fixes** (typos, broken links, a wrong command or output): open a pull request directly.
2. **New lessons, exercises, topics, or structural changes:** open an issue or a discussion first and wait for
   the maintainer to agree on scope. This avoids work that cannot be merged.
3. Fork the repository and create a short-lived branch from `main`.
4. Keep each pull request focused on one change. Fill in every section of the pull request template.
5. Run every command you add or change, and paste the relevant output in the *Validation* section.
6. Make sure the `docs-quality` checks pass, and any other workflow the repository runs on your change.

Reviews are best effort. The maintainer aims to give a first response within about one week.
Pull requests are merged with **squash merge**, so the pull request title becomes the commit message:
write it as a [Conventional Commit](https://www.conventionalcommits.org/).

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
