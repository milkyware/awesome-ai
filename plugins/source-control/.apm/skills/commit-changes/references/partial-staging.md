# Partial Staging

Stage selected lines of a file with `git apply --cached`, so a file that carries two logical changes still produces two commits. The grouping contract in the skill applies unchanged: hunks are the staging mechanism, never the grouping key.

## Requirements

- A patch holds exactly the bytes `git diff` produced. Write it with the file-write tool, never by piping or quoting through the shell, and keep LF line endings. A patch normalised to CRLF fails to apply.
- Under `core.autocrlf=true` the index stores LF blobs and `git diff` emits LF, so the working tree may be CRLF while the patch stays LF. A patch that fails to apply on a CRLF checkout is usually encoded wrongly, not out of date; rewrite it rather than forcing the apply.
- Whole hunks only. Select and reorder hunks, never hand-edit hunk content or context lines. Altered context fails the check at best and corrupts the stage at worst. Two concerns that share a line cannot be separated, so they are one commit.
- Rebuild the patch for each commit. Hunks already staged disappear from `git diff`, and a patch that already applied fails `--check`.

## Procedure

1. Save the unstaged diff for one file:

   ```bash
   git diff --output=<patch> -- <file>
   ```

   Add `-U1` or `-U0` before `--output` when shared context merges changes that belong to different commits. `-U0` splits adjacent changes into separate hunks, at the cost of needing `--unidiff-zero` on apply.

2. Extract the hunks the commit owns into their own patch file. A patch is the four header lines (`diff --git`, `index`, `---`, `+++`) followed by the selected hunks, byte for byte and in their original order.

3. Check before applying: `git apply --cached --check <patch>`. A failure means the patch is stale or malformed; rerun the diff and rebuild. Never repair it by editing context lines.

4. Apply to the index only: `git apply --cached <patch>`, adding `--unidiff-zero` when the patch came from `-U0`. The working tree is untouched and the rest of the file stays unstaged.

5. Verify that `git diff --cached -- <file>` shows exactly the lines the message will describe. When it shows anything else, reverse the patch with `git apply --cached -R <patch>` and rebuild.

## New files, binaries and renames

- A new file is one hunk, so it is staged whole with `git add -- <file>`. `git add -N <file>` only makes it visible to `git diff` when a patch has to include it.
- Binary files have no hunks and are staged whole, and only when the commit owns the file.
- A rename or a mode change lives in the patch header, so both are staged whole.

## Why not `git add -p`

`git add -p` is the interactive form of this procedure. Scripting its answers breaks silently once hunk boundaries shift, and an agent cannot answer its prompts at all. The patch route names its input explicitly, is checked before it applies and is reversible, which makes it the only supported form.

## Worked example

A file whose line 2 carries a defect fix and whose line 13 carries an unrelated formatting sweep produces two commits. The diff contains two hunks:

```bash
git diff --output=full.patch -- file.txt
git diff -U0 --output=full.patch -- file.txt   # when the changes sit close together
```

The header plus the first hunk is written to `h1.patch`, then:

```bash
git apply --cached --check h1.patch   # exit 0 when the patch is current
git apply --cached h1.patch
git diff --cached -- file.txt         # shows the line 2 change and nothing else
git commit -F -                       # fix: correct line 2
git add -- file.txt                   # the rest of the file is now one change
git commit -F -                       # style: uppercase line 13
```

Reversing a stage that picked the wrong hunk leaves the index as it was:

```bash
git apply --cached -R h1.patch
```

With adjacent changes, `-U3` merges both edits into one hunk, so `-U0` separates them and `--unidiff-zero` applies the selection:

```bash
git diff -U0 --output=full.patch -- file.txt
# select one hunk into h2.patch
git apply --cached --check --unidiff-zero h2.patch
git apply --cached --unidiff-zero h2.patch
```

Both routes keep the unselected lines in the working tree, so the next commit starts from a fresh diff.
