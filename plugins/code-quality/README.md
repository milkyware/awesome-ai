# Code Quality Plugin

**Review branch changes and triage bot pull request reviews with structured, gated workflows.**

## Skills

| Skill               | Purpose                                                               | Output                                                                     |
| ------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `code-review`       | Read-only pre-PR review of the current Git branch                     | Findings, testing and scope summary, and a merge verdict                   |
| `static-checks`     | Canonical formatter and linter invocations with a task-resolved scope | Check results, triaged findings, and exact commands for briefs and reports |
| `triage-bot-review` | Read-only grading of open bot review threads and comments on a PR     | Per-comment grade and verdict, evidence, and draft replies                 |

All skills enforce the repository [writing standards](../../README.md#writing-standards).

## Install

The plugin is published from the awesome-ai marketplace as an APM package. Register the marketplace once, then install the plugin for your harness.

```bash
apm marketplace add milkyware/awesome-ai
```

Use one target per project; APM reconciles the active target and removes deployments for targets that are no longer selected.

```bash
# GitHub Copilot CLI
apm install code-quality@awesome-ai --target copilot

# Claude Code
apm install code-quality@awesome-ai --target claude

# OpenCode
apm install code-quality@awesome-ai --target opencode
```

For a reproducible install, pin the plugin to its release tag:

```bash
apm install code-quality@awesome-ai#code-quality-v0.0.1 --target copilot
```

Replace the tag with the latest release for this plugin, then commit `apm.yml` and `apm.lock.yaml` and use `apm install --frozen` in CI. See [Reproducible installs](../../README.md#reproducible-installs).

## Usage

### Review a branch

Ask the agent to review the current branch. The skill will:

1. Read applicable repository guidance, including `AGENTS.md` and instruction files.
2. Establish the project technology context from repository evidence.
3. Determine the branch, base, merge base, and diff.
4. Confirm the inferred branch goal with you where it is unclear.
5. Report findings by severity, testing gaps, scope assessment, and a merge verdict.

**Output:** A concise review with findings, a testing summary, a scope assessment, and one of: Ready for merge, Ready after minor changes, Further review required, or Not ready for merge.

Invoke the skill from your agent's skill picker, or use `/skills code-review` in GitHub Copilot CLI.

### Triage bot review comments

Ask the agent to triage the bot comments on a pull request, for example `Triage the open bot comments on PR 123`. The skill collects open review threads and conversation comments from bot authors, verifies each claim against the diff and the head commit, then grades it and recommends a verdict.

**Output:** A summary table with one row per comment, then per comment: the quoted comment, grade and reason, evidence, and either the concrete fix with a draft reply, the decline with a draft reply, or the question to resolve. The skill is read-only. It never edits files, replies, resolves threads or pushes.

The default threshold is `Should and above`, so only Must and Should items are recommended for action. Pass `Must only` or `Could and above` to change it. Name bots to narrow the scope, for example `only the Gemini and Copilot comments`.

Invoke the skill from your agent's skill picker, or use `/skills triage-bot-review` in GitHub Copilot CLI.

## Shell permissions

`triage-bot-review` runs four read-only prefixes: `gh pr view`, `gh pr diff`, `gh api graphql --paginate` and `git rev-parse HEAD`. Pre-approve those rather than `gh` or `gh api`, which also permit merging, closing, commenting and any GraphQL mutation.

The skill ships a per-harness recipe in [`references/permissions.md`](./.apm/skills/triage-bot-review/references/permissions.md). OpenCode is verified on the stated version. The Claude Code syntax is documented but its precedence is unverified. GitHub Copilot CLI cannot pre-approve these reads: its shell rules name only the tool and its first subcommand, so `shell(gh pr)` also allows `gh pr merge`, and no deny rule can narrow `gh api` without also blocking the queries. Leave `gh` prompting there.

A permission pattern is not a read-only guarantee. It narrows what runs unattended; the read-only behaviour comes from the skill, which runs only the shipped query files.

## Troubleshooting

**Q: The skill is not appearing in `/skills`.**

A: Reload skills with `/skills reload` or restart the CLI.

**Q: The agent cannot read `references/threads.graphql`.**

A: The `gh api graphql` command needs the absolute path of the installed skill directory, the directory that contains `SKILL.md`. The skill receives that path as its base directory, so ask the agent to use it rather than a repository-relative path.

**Q: A thread is reported as a limitation rather than assessed.**

A: The query fetches the first 100 comments in each thread. A thread with more comments is reported as incomplete instead of fetching the remainder, because that would need a command outside the read-only vocabulary.

## Contributing

Report issues and suggest improvements in the [awesome-ai repository](https://github.com/milkyware/awesome-ai/issues). Reference the plugin and skill, and include the context or output that triggered the issue.

## License

This plugin is licensed under the MIT License. See the [awesome-ai repository LICENCE](../../LICENCE) for details.

## Related resources

- [awesome-ai repository](https://github.com/milkyware/awesome-ai)
