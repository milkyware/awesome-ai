# Code Quality Plugin

**Review local branches and open pull requests, publish and reconcile review findings, triage bot review comments, and run canonical static checks.**

## Skills

| Skill                 | Purpose                                                               | Output                                                                                 |
| --------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `code-review`         | Read-only pre-PR review of the current Git branch                     | Findings, testing and scope summary, and a merge verdict                               |
| `review-pull-request` | Review an open pull request and publish findings to GitHub            | One maintained summary comment with linked inline review threads, reconciled on re-run |
| `static-checks`       | Canonical formatter and linter invocations with a task-resolved scope | Check results, triaged findings, and exact commands for briefs and reports             |
| `triage-bot-review`   | Read-only grading of open bot review threads and comments on a PR     | Per-comment grade and verdict, evidence, and draft replies                             |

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

### Review a pull request

Ask the agent to review an open pull request and publish the review, for example `Review PR 123 and post the review`. The skill reads the pull request at its head commit, assesses the diff against the pull request's stated goal and the repository instructions, then publishes the result to GitHub.

**Output:** one summary comment that stays in place across runs, and one inline review thread per finding, each linked from the summary. Findings are graded Critical, High, Medium, Low or Question, and the summary closes with a verdict.

A re-run reconciles the earlier findings instead of duplicating them. Addressed findings are answered and their threads resolved, findings whose lines moved are re-anchored, and withdrawn findings are answered and resolved. A re-run at an unchanged head commit stops without writing.

The skill writes to the pull request but never to the branch: it does not commit, push, approve or request changes. It publishes at most ten new threads in one run and lists the remainder in the summary.

### Triage bot review comments

Ask the agent to triage the bot comments on a pull request, for example `Triage the open bot comments on PR 123`. The skill collects open review threads and conversation comments from bot authors, verifies each claim against the diff and the head commit, then grades it and recommends a verdict.

**Output:** A summary table with one row per comment, then per comment: the quoted comment, grade and reason, evidence, and either the concrete fix with a draft reply, the decline with a draft reply, or the question to resolve. The skill is read-only. It never edits files, replies, resolves threads or pushes.

The default threshold is `Should and above`, so only Must and Should items are recommended for action. Pass `Must only` or `Could and above` to change it. Name bots to narrow the scope, for example `only the Gemini and Copilot comments`.

Invoke the skill from your agent's skill picker, or use `/skills triage-bot-review` in GitHub Copilot CLI.

## Shell permissions

`code-review`, `static-checks` and `triage-bot-review` are read-only. `triage-bot-review` runs only the four read-only prefixes in [`references/commands.md`](./.apm/skills/triage-bot-review/references/commands.md). Pre-approve those, never `gh` or `gh api`: the first permits `gh pr merge` and `gh pr close`, and the second permits any GraphQL mutation. GitHub Copilot CLI cannot isolate `gh pr view` from the others, because its shell rules name only the tool and its first subcommand, so leave `gh` prompting there.

`review-pull-request` writes. Its writes are `gh api --method POST repos/*`, `gh api --method PATCH repos/*` and `gh api graphql *`, which cover creating and updating comments, replying to threads and resolving them. Those prefixes are broad: pre-approving them grants write access to any repository endpoint the token can reach, and prefix matching cannot isolate the HTTP method when `--method` follows the path. Grant them only where the review may post.

A permission pattern is not a safety guarantee. It narrows what runs unattended; the behaviour comes from the skill, which runs only the shipped commands and query files.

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
