# Awesome AI

[![skills.sh](https://img.shields.io/badge/skills.sh-grey?logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiI+PHBhdGggZmlsbD0iI2ZmZmZmZiIgZmlsbC1ydWxlPSJldmVub2RkIiBjbGlwLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik04IDFMMTYgMTVIMEw4IDFaIi8%2BPC9zdmc%2B&style=flat)](https://skills.sh/milkyware/awesome-ai)

A curated collection of reusable skills for AI-assisted software delivery and architecture design. Skills are authored with Microsoft Agent Package Manager (APM) and distributed to GitHub Copilot CLI, Claude Code, OpenCode, and skills.sh.

## Plugins

| Plugin                                                       | Description                                                                                                                                      | Skills / agents                                                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| [`agent-workflow`](./plugins/agent-workflow/README.md)       | Human-supervised design and delivery through bounded, verified tasks                                                                             | `architect` with supporting sub-agents: `orchestrator`, `researcher`, `implementer`, `reviewer` |
| [`architecture-docs`](./plugins/architecture-docs/README.md) | Architecture Decision Records (ADRs), High-Level Design (HLD) documents, and `ARCHITECTURE.md` guides                                            | `generate-adr`, `generate-hld`, `generate-architecture-md`                                      |
| [`code-quality`](./plugins/code-quality/README.md)           | Review local branches and open pull requests, publish and reconcile review findings, triage bot review comments, and run canonical static checks | `code-review`, `review-pull-request`, `static-checks`, `triage-bot-review`                      |
| [`delivery`](./plugins/delivery/README.md)                   | Implementation-ready plans, delivery-ready Jira tickets, and GitHub issues                                                                       | `implementation-plan`, `create-jira-ticket`, `create-github-issue`                              |
| [`devops`](./plugins/devops/README.md)                       | Azure Pipelines to GitHub Actions conversion and release-please onboarding                                                                       | `convert-az-pipeline`, `onboard-release-please`                                                 |
| [`source-control`](./plugins/source-control/README.md)       | Branch naming, Conventional Commits discipline, and reviewable pull requests                                                                     | `create-branch`, `commit-changes`, `create-pull-request`                                        |

`agent-workflow` ships an `architect` agent with supporting sub-agents rather than skills. Each plugin README documents installation for its supported harnesses, what it provides, and usage guidance.

## Install

### skills.sh

Install every skill in the repository with skills.sh:

```bash
npx skills add milkyware/awesome-ai
```

### APM

Register the marketplace once, then install the plugins you need with an explicit target:

```bash
apm marketplace add milkyware/awesome-ai
apm install architecture-docs@awesome-ai --target <target>
apm install code-quality@awesome-ai --target <target>
apm install delivery@awesome-ai --target <target>
apm install devops@awesome-ai --target <target>
apm install agent-workflow@awesome-ai --target <target>
apm install source-control@awesome-ai --target <target>
```

`<target>` is `copilot`, `claude`, or `opencode`. Use the same target for every install in a project; APM reconciles the active target and removes deployments for targets that are no longer selected. The `agent-workflow` plugin declares `copilot` and `opencode` targets.

### Reproducible installs

Pin each package to its release tag, then commit `apm.yml` and `apm.lock.yaml` and use `apm install --frozen` in CI:

```bash
apm marketplace add milkyware/awesome-ai
apm install architecture-docs@awesome-ai#architecture-docs-v0.0.7 --target copilot
apm install --frozen --target copilot
```

Replace the tag and target with the release you need. APM records the resolved commit in `apm.lock.yaml`; `--frozen` refuses to install when the lockfile is missing or out of sync.

Pin each package by its own release tag. A repository-level ref freezes the catalog file but does not pin local package sources, so package tags remain necessary.

## Repository layout

- `apm.yml` – Marketplace manifest
- `.claude-plugin/marketplace.json` – Generated marketplace catalog
- `plugins/<name>/apm.yml` – Plugin manifest and version
- `plugins/<name>/.apm/skills/` – Skill definitions
- `plugins/<name>/.apm/agents/` – Agent definitions
- `plugins/<name>/README.md` – Plugin installation and usage
- `.github/workflows/` – Release, marketplace generation, and validation automation

Do not edit `.claude-plugin/marketplace.json` by hand. Run `apm pack` from the repository root to regenerate it.

## Writing standards

All repository content follows these writing standards:

- Concise, neutral language without marketing tone or storytelling.
- Information-dense paragraphs with one architectural concern each.
- UK English spelling and terminology.
- Fact-based statements with no speculation or fabricated information.
- Consistent terminology within and across documents.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for issue and pull request guidance.

## License

This repository is licensed under the MIT License. See [LICENCE](./LICENCE) for details.
