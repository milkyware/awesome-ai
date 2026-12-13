# Commands

The complete command vocabulary for this skill. Run each string as one command, with no pipe, `&&`, `;`, command substitution, redirect, wrapper or alias. Copy it whole and substitute only the placeholders below. This shape keeps each command matchable by a single shell permission prefix.

## Vocabulary

| Purpose                  | Command                                                                                                                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Resolve the pull request | `gh pr view --json number,url`                                                                                                                                                                   |
| Viewer login             | `gh api user`                                                                                                                                                                                    |
| Pull request metadata    | `gh pr view <number> --repo <owner>/<repo> --json number,url,title,body,state,isDraft,baseRefName,headRefName,headRefOid,author`                                                                 |
| Changed files and diff   | `gh pr diff <number> --repo <owner>/<repo>`                                                                                                                                                      |
| Instructions directory   | `gh api -X GET repos/<owner>/<repo>/contents/.github/instructions -f ref=<sha>`                                                                                                                  |
| File at the head commit  | `gh api -X GET repos/<owner>/<repo>/contents/<path> -H "Accept: application/vnd.github.raw" -f ref=<sha>`                                                                                        |
| Conversation comments    | `gh api graphql --paginate --slurp -f owner=<owner> -f repo=<repo> -F number=<number> -F query=@<skill-dir>/references/comments.graphql`                                                         |
| Review threads           | `gh api graphql --paginate --slurp -f owner=<owner> -f repo=<repo> -F number=<number> -F query=@<skill-dir>/references/threads.graphql`                                                          |
| Create a thread          | `gh api --method POST repos/<owner>/<repo>/pulls/<number>/comments -F commit_id=<sha> -f path=<path> -F line=<line> -f side=RIGHT -F "body=@<payload>"`                                          |
| Create a ranged thread   | `gh api --method POST repos/<owner>/<repo>/pulls/<number>/comments -F commit_id=<sha> -f path=<path> -F start_line=<line> -F line=<line> -f start_side=RIGHT -f side=RIGHT -F "body=@<payload>"` |
| Reply to a thread        | `gh api --method POST repos/<owner>/<repo>/pulls/<number>/comments/<comment-id>/replies -F "body=@<payload>"`                                                                                    |
| Resolve a thread         | `gh api graphql -F query=@<skill-dir>/references/mutations.graphql -f threadId=<thread-id>`                                                                                                      |
| Create the summary       | `gh api --method POST repos/<owner>/<repo>/issues/<number>/comments -F "body=@<payload>"`                                                                                                        |
| Update the summary       | `gh api --method PATCH repos/<owner>/<repo>/issues/comments/<comment-id> -F "body=@<payload>"`                                                                                                   |

The resolution command reads the pull request for the current branch; use it only when no number was supplied.

## Placeholders

- `<owner>` and `<repo>` match `[A-Za-z0-9._-]+`. `<number>` and `<line>` are integers, and `<line>` is at least 1. `<sha>` is a 40-character hex commit ID. Validate them before use. `<path>` is repository-relative and comes from the diff.
- `<comment-id>` and `<thread-id>` come only from a response. Never compose either.
- `<skill-dir>` is the base directory your harness reports with this skill, the directory that contains `SKILL.md`. If no base directory is reported, ask for the installed path. Use an absolute path with the native separator, for example `C:\Users\me\.opencode\skills\review-pull-request` or `/home/me/.opencode/skills/review-pull-request`.
- `<payload>` is an absolute path to a file that holds one comment body. Pass it with `-F`, never `-f`: only `-F` reads the file, and `-f` sends the literal text `@<path>`. Quote the argument for your shell: `-F "body=@<path>"` in PowerShell, verified on Windows, and `-F 'body=@<path>'` in a POSIX shell. A path containing a space needs the quotes in every shell.
- Quote the query argument the same way: `-F "query=@<path>"` in PowerShell, `-F 'query=@<path>'` in a POSIX shell.
- `-f` sends a raw string and `-F` sends a typed value; `-F` also resolves `@<path>` and `@-` to a file or standard input. Pass owner, repository, number, line, sha and every identifier as parameters; never interpolate them into the command or into the query text.
- A body always begins with the marker, so `-F` never mistakes it for a number, a boolean or a JSON document.
- Keep the `--json` field list in the metadata command. Removing a field removes a value the run needs.

## Payload files

One file per comment, written to the harness temporary directory, outside the repository: `summary.md`, `t1.md`, `t2.md` and so on. Clear that directory at the start of a run.

The first line of every payload is the marker `<!-- awesome-ai-review sha=<sha> -->`. The summary's marker records the head commit reviewed; a reply repeats the marker but its SHA is not read.

Write the file as UTF-8 and post it unmodified. The summary's emoji verdict icons and `·` separators are safe here: the body never passes through a shell, so there is nothing to escape and no reason to fold them to ASCII.

Never pass a body inline: a comment contains newlines, backticks and quotes, and inlining any of them breaks the command. `-F` is the only form that reads a payload file; a body passed with `-f` reaches the API as the literal text `@<path>`. When a request needs more fields than fit comfortably on one line, write `<payload>.json` holding every field and pass `--input <payload>.json` instead:

- Thread: `{"commit_id": "<sha>", "path": "<path>", "line": <line>, "side": "RIGHT", "body": "<body>"}`
- Reply: `{"body": "<body>"}`
- Summary: `{"body": "<body>"}`

## Reading the response

- Metadata, the viewer and the create requests return JSON. Read the top-level keys.
- `--paginate` combined with `--slurp` returns an array with one element per page. Concatenate `data.repository.pullRequest.comments.nodes` or `data.repository.pullRequest.reviewThreads.nodes` across elements.
- Each thread carries `id`, `isResolved`, `isOutdated`, `path`, `line`, `startLine`, `originalLine`, `originalStartLine` and `comments.nodes`. `line` is null when the thread is outdated or attached to a file.
- Each comment carries `id`, `databaseId`, `url`, `body`, `isMinimized`, `minimizedReason`, `createdAt` and `author` with `__typename` and `login`.
- A created review thread returns `id` and `html_url`, which is the `#discussion_r` link the summary cites. A created or updated summary returns `id` and `html_url`; the `id` is the `<comment-id>` for later updates.
- A reply needs the `databaseId` of the thread's opening comment. A resolution needs the GraphQL thread `id`.
- `gh api user` fails for a GitHub App installation token, with a 403 under a CI workflow token. That is the expected condition in CI, not a failed run: record that the viewer login is unknown and identify your own comments by the marker alone.

## Pagination and limits

- Both queries request `first: 100` on the outer connection and on each thread's comments. `--paginate` follows `pageInfo.endCursor` through the query's `$endCursor` until `hasNextPage` is false.
- The thread query reports `comments.pageInfo.hasNextPage`. When it is true, list that thread under limitations; do not compose a `node(id:)` query to fetch the remainder.
- Do not merge the two queries into one document: `--paginate` follows a single connection, so a combined query would silently stop at the first page.
- A busy pull request can return up to 100 threads with 100 comments each. Say so when the response is unwieldy, rather than working from a silent subset.

## Why the shape is fixed

- One command per line, with the query read from a file, keeps the shell text free of newlines and quoting, so a single prefix rule such as `gh api graphql *` covers it.
- `--jq` is absent by design: it adds quoting surface and removes data the assessment needs.
- Bodies travel in files, so pull-request-derived text never enters a command line.
- Read files with the contents command, not `git show <oid>:<path>` or a working-tree read: the checkout is not the pull request.
- `-X GET` stays on both contents commands: passing any `-f` parameter switches `gh api` to POST, and the contents endpoint rejects that with a 404. Without the flag every head-file read fails and the diff becomes the only evidence.
- The queries are the only GraphQL documents the skill runs. They are `query` operations, plus the single `resolveReviewThread` mutation in `mutations.graphql`.

## Write scope

Five writes exist: create a thread, reply to a thread, resolve a thread, create the summary and update the summary. Each targets the pull request. None touches code, review state, review requests, labels or settings. When a step needs a write outside this list, stop and report it rather than composing one.

## Failures

Report an authentication failure, a missing file at the head commit, a rejected anchor, a minimised summary or incomplete pagination as a limitation. A rejected anchor — `422` because the line is outside the diff — moves that finding into the summary. Never substitute a broader command to work around a failure.
