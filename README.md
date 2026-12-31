README.md
# Paste Ops

Paste Ops turns an LLM response into reviewed filesystem changes, and exports workspace files back out as LLM context.

Copy a response, run Paste Ops, review the operations, select what to apply, then apply. Nothing is written until you confirm.

## Features

- Unified operation syntax: the path alone declares the operation.
- Detects create, patch, rename/move, delete, and empty-folder operations automatically.
- Tolerates language tags in fences (` ```typescript:src/app.ts `).
- Tolerates patch marker typos (`<<<<<<< REPLACE` instead of `<<<<<<< SEARCH`).
- Whitespace-forgiving patch matching (exact, trailing newline, trailing whitespace, indentation).
- Handles nested code fences of any length without truncating files.
- Ignores code blocks that contain no valid path.
- Skips invalid blocks instead of aborting the whole response.
- Dry-runs everything in memory before writing.
- Groups operations by file, shows inline colored diff, and opens the native VS Code diff.
- Per-operation checkboxes with dependency warnings.
- Copies an apply report to the clipboard before and after applying.
- Exports selected Explorer files as full context blocks or as a content-free path list.
- Respects `.gitignore` (root and nested) via Git itself before reading any file.

## Commands

| Command | Shortcut |
| --- | --- |
| `Paste Ops: Apply File Operations from Clipboard` | `Ctrl+Alt+V` / `Cmd+Alt+V` |
| `Paste Ops: Copy Files as Context` | `Ctrl+Alt+C` when Explorer is focused |
| `Paste Ops: Copy Files as Context from Path List` | `Ctrl+Alt+F` / `Cmd+Alt+F` |

Both are also available from the Explorer right-click menu.

## Operation syntax

Every operation is a code block whose first line is a path. No operation keyword is required.

Create or overwrite a file:

```
src/config.json
{
  "debug": true
}
```

Patch an existing file:

```
src/main.js
<<<<<<< SEARCH
const debug = false;
=======
const debug = true;
>>>>>>> REPLACE
```

Rename or move:

```
src/old.js -> src/new.js
```

Delete a file or folder:

```
tmp/cache -> delete
```

Create an empty folder:

```
public/uploads/
```

Rules:

- Relative paths only, forward slashes, no whitespace inside a path.
- Operations apply in the order written.
- A block with no valid path is ignored.
- If file content contains triple backticks, use a longer outer fence.

## Context export

Select files or folders in the Explorer, then run `Paste Ops: Copy Files as Context`.

Ignored files are filtered out before any file is read, using `git check-ignore` when Git is available, with a built-in `.gitignore` parser as fallback.

The preview shows per-file and total characters, estimated tokens, and bytes. There is no size limit; you decide.

Two copy modes:

**Copy selected file blocks** — full contents, path on the first line inside each block:

```
file:src/app.ts
export const answer = 42;
```

**Copy selected overview** — paths and character counts only, no contents:

```
text:project-overview
src/app.ts 25 characters
src/config.json 18 characters
```

Binary files are exported as `file-base64:` blocks in full mode.

### From a path list

Copy a plain list of paths, then run `Paste Ops: Copy Files as Context from Path List`:
Context blocks are for reading. Operation blocks use a bare path; exported context blocks carry a `file:` label so the LLM can identify them.

## Apply reports

Clicking Apply copies your selection to the clipboard first, then replaces it with the final report on success.

```
paste-ops-report
state: applied
workspace: my-project

selected:
- #1 file src/app.ts

unselected:
- #2 delete tmp/log.txt

skipped-invalid:
- none
```

Paste this back to the LLM so it knows what was actually applied.

## LLM contract

Give the LLM the rules in `file-management-rules.md`.

## Safety

Paste Ops dry-runs first, previews before writing, re-validates the selected subset, and checks that files did not change during review. It refuses absolute paths, `..`, `.git`, and symlink targets.

Use Git or backups before applying large changes.

## Development

Open this folder in VS Code and press `F5`.

Package and install:

```bash
npx --yes @vscode/vsce package -o paste-ops.vsix --allow-missing-repository
code --install-extension paste-ops.vsix --force
```

## Changelog

See `CHANGELOG.md`.