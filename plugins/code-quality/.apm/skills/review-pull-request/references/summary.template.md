# Summary Template

The fenced block is the comment. Everything outside it is instruction and is never posted.

```markdown
<!-- awesome-ai-review sha=<full-head-sha> -->

### <verdict-icon> <verdict>

<One paragraph tying the verdict to what the pull request set out to do.>

<details open>
<summary><strong><open-count> open · <resolved-count> resolved</strong></summary>

- <severity-icon> **<Severity>** — [<title>](thread-url) · `<path>:<line>` · <Outcome>
- ✅ **<Severity>** — [<title>](thread-url) · fixed in `<short-sha>`

</details>

<details>
<summary><strong>What changed in this PR</strong></summary>

<Three to five bullets describing the change, derived from the diff.>

| File     | Description            |
| -------- | ---------------------- |
| `<path>` | <what changed and why> |

</details>

<details>
<summary><strong><count> files not reviewed</strong></summary>

- `<path>`: <reason>

</details>

<sub>Reviewed `<short-sha>` · <timestamp> · <changed-file-count> files · <published-thread-count> threads published</sub>
```

## Fill in

- The marker's `<full-head-sha>` is the head commit this run reviewed. It is the repeat-run signal, so it must be the real 40-character ID.
- `<verdict>` and its icon: `🔴 Not ready for merge`, `🟠 Further review required`, `🟡 Ready after minor changes` or `🟢 Ready for merge`.
- Severity icons: `🔴 Critical`, `🟠 High`, `🟡 Medium`, `🔵 Low`, `❓ Question`.
- `<Outcome>` is what this run did with the finding: `Open`, `Open · unverified`, `Re-anchored`, `Withdrawn` or `Fixed in <short-sha>`.
- `<thread-url>` is the `html_url` returned when the thread was created, or the stored URL of a thread from an earlier run.
- Omit the files-not-reviewed block when nothing was skipped.
- `<timestamp>` is ISO 8601 in UTC, for example `2026-12-10T09:14Z`.

<!-- markdownlint-disable MD033 MD038 -->

- Findings without a thread — beyond the ten-thread limit, or rejected as outside the diff — are listed as `- <severity-icon> **<Severity>** — <title> · `<path>:<line>`` with no link.

<!-- markdownlint-restore -->

- Keep the counts honest: they are the reader's fastest check that the summary matches the threads.
