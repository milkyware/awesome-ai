# Triage Bot Review Permissions

This reference turns the command vocabulary in `references/commands.md` into harness configuration, so an agent stops prompting for the read-only commands the skill needs without gaining unattended write access.

Audience: the consumer configuring a project, or an assistant asked to set up permissions. This is configuration guidance, not runtime agent instruction. The agent's behaviour comes from `SKILL.md` and the harness's own enforcement.

## Principles

- Pre-approve the four prefixes in `references/commands.md` and nothing broader.
- Never grant a bare `gh` or `gh api` prefix. The first permits `gh pr merge` and `gh pr close`; the second permits any GraphQL mutation and any REST write.
- A pattern cannot make the grant read-only. A matching prefix still carries arbitrary trailing arguments, so the read-only guarantee comes from the skill, which runs only the shipped query files. Grant these prefixes to an agent you would trust to run the skill.
- One rule per vocabulary row. When `commands.md` gains a command, add one rule; when it loses one, delete the rule. An unused rule is permanent permission debt.

## OpenCode

Verified on OpenCode v2.4.6 that `opencode debug config` accepts these entries and resolves them into the permission list. Shell permissions are `{action, resource, effect}` entries in an ordered list, and the resource is a glob over the full command string. Configure them in the project `opencode.json` or `opencode.jsonc`, or in the global config.

```jsonc
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "gh pr view *", "effect": "allow" },
    { "action": "shell", "resource": "gh pr diff *", "effect": "allow" },
    {
      "action": "shell",
      "resource": "gh api graphql --paginate *",
      "effect": "allow",
    },
    { "action": "shell", "resource": "git rev-parse HEAD", "effect": "allow" },
  ],
}
```

The rules are ordered and the last match wins, so the catch-all prompt comes first. The `--paginate` segment is part of the pattern deliberately: an inline `gh api graphql -f query='…'` without it stays at the prompt, while the skill's file-based form is pre-approved. That narrows the grant but does not secure it, because a caller can add `--paginate` to a mutation query.

## Claude Code

Documented prefix syntax is `Bash(<command prefix>:*)` in `~/.claude/settings.json` or a project `.claude/settings.json`. Verify the effective precedence of `allow`, `ask` and `deny` in the installed version before relying on the interplay.

```json
{
  "permissions": {
    "allow": [
      "Bash(gh pr view:*)",
      "Bash(gh pr diff:*)",
      "Bash(gh api graphql --paginate:*)",
      "Bash(git rev-parse HEAD)"
    ]
  }
}
```

Claude Code splits compound commands, so every subcommand must match an allow rule. The patterns above hold only while the skill runs one command per line, which `commands.md` requires.

## GitHub Copilot CLI

Verified against Copilot CLI 1.0.123 with `copilot help permissions`. Two documented limits make the other recipes untranslatable:

- A shell rule names the tool and at most its first subcommand, so `shell(gh pr)` also allows `gh pr merge` and `gh pr close`. Copilot cannot allow only `gh pr view`.
- Deny rules win over allows, but they narrow by the same name, so a deny of `shell(gh api)` would also block the queries.

No Copilot rule can pre-approve this skill's reads without also pre-approving `gh` writes. Leave `gh` prompting and approve the read commands at the prompt, or run the skill interactively. Use `--deny-tool='shell(gh pr merge)'` and `--deny-tool='shell(gh pr close)'` as a backstop if `gh pr` is allowed for other work.

## Maintaining the recipe

When a vocabulary row changes, update every harness section. When a harness releases a new permission model, re-verify with the command named above and record the version, because an unverified recipe reads as tested guidance.
