# Commands

The complete command vocabulary for this skill. Run each string as one command, with no pipe, `&&`, `;`, command substitution, redirect, wrapper or alias. Copy it whole and substitute only the placeholders below. This shape keeps each command matchable by a single shell permission prefix.

## Vocabulary

| Purpose                | Command                                                                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Resolve the PR         | `gh pr view --json number,url`                                                                                                           |
| PR metadata            | `gh pr view <number> --repo <owner>/<repo> --json number,url,title,body,baseRefName,headRefName,headRefOid,state`                        |
| Changed files and diff | `gh pr diff <number> --repo <owner>/<repo>`                                                                                              |
| Review threads         | `gh api graphql --paginate --slurp -f owner=<owner> -f repo=<repo> -F number=<number> -F query=@<skill-dir>/references/threads.graphql`  |
| Conversation comments  | `gh api graphql --paginate --slurp -f owner=<owner> -f repo=<repo> -F number=<number> -F query=@<skill-dir>/references/comments.graphql` |
| Head commit            | `git rev-parse HEAD`                                                                                                                     |

The resolution command reads the pull request for the current branch; use it only when no number was supplied.

## Placeholders

- `<owner>` and `<repo>` match `[A-Za-z0-9._-]+`. `<number>` is an integer. Validate them before use.
- `<skill-dir>` is the base directory your harness reports with this skill, the directory that contains `SKILL.md`. If no base directory is reported, ask for the installed path. Use an absolute path with the native separator, for example `C:\Users\me\.opencode\skills\triage-bot-review` or `/home/me/.opencode/skills/triage-bot-review`.
- Quote the query argument for your shell: `-F "query=@<path>"` in PowerShell, verified on Windows, and `-F 'query=@<path>'` in a POSIX shell. A path containing a space needs the quotes in every shell.
- `-f` passes a raw string and `-F` passes a typed value. Pass owner, repository and number as GraphQL variables this way; never interpolate them into the command or the query text.
- Keep the `--json` field list in the metadata command. Removing a field removes a value the report needs.

## Reading the response

- Metadata and the PR resolution return JSON, so read the top-level keys.
- `--paginate` combined with `--slurp` returns an array with one element per page. Concatenate `data.repository.pullRequest.reviewThreads.nodes` across elements, or `.comments.nodes` for the comments query.
- Each thread carries `id`, `isResolved`, `isOutdated`, `path`, `line`, `startLine`, `originalLine`, `originalStartLine`, `diffSide` and `comments.nodes`. `line` is null when the thread is outdated or attached to a file, so fall back to `originalLine` and `originalStartLine`.
- Each comment carries `id`, `url`, `body`, `isMinimized`, `minimizedReason`, `createdAt` and `author` with `__typename` and `login`.

## Pagination and limits

- The queries request `first: 100` on the outer connection and on each thread's comments. `--paginate` follows `pageInfo.endCursor` through the query's `$endCursor` until `hasNextPage` is false.
- The thread query reports `comments.pageInfo.hasNextPage`. When it is true, list that thread under limitations; do not compose a `node(id:)` query to fetch the remainder.
- Do not merge the two queries into one document: `--paginate` follows a single connection, so a combined query would silently stop at the first page.
- A busy pull request can return up to 100 threads with 100 comments each. Say so when the response is unwieldy, rather than working from a silent subset.

## Why the shape is fixed

- One command per line, with the query read from a file, keeps the shell text free of newlines and quoting, so a single prefix rule such as `gh api graphql --paginate *` covers it.
- `--jq` is absent by design: it adds quoting surface and removes data the assessment needs.
- Read files with your file-read tool rather than `git show <oid>:<path>`, which would put pull-request-derived text into the command.
- The queries are the only GraphQL documents the skill executes. They are `query` operations; a `mutation` is never run.

## Read-only proof

`gh pr view`, `gh pr diff`, `gh api graphql` and `git rev-parse` only read. The skill never writes, replies, resolves a thread, requests a review, re-runs a bot or pushes. When a step needs a command outside this vocabulary, stop and report it rather than composing one.

## Failures

Report an authentication failure, an unavailable head commit, a truncated diff or incomplete pagination as a limitation. Never substitute a broader command to work around it.
