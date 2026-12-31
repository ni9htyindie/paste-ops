
# File Operation Rules

contract-version: 2

## Syntax

Every filesystem operation is one code block. The first line inside the block is the operation line. No operation keyword.

```
operation-line
content-if-needed
```

The parser detects the operation from the operation line and the content.

## Operations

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

## Path rules

- Relative paths only.
- Forward slashes only.
- No whitespace inside a path.
- No absolute paths, no `..`, no `.git`, no symlinks.
- A block with no valid path is ignored.

## Order rules

- Operations apply in the order written.
- Rename before patching the new path.
- Delete before recreating the same path.
- Prefer one strategy per file: full rewrite or patches, not both.

## Patch rules

- SEARCH must match the current file exactly once.
- Include enough surrounding context to make it unique.
- Multiple SEARCH/REPLACE hunks are allowed in one block.
- No ellipses such as `// ... existing code ...`.
- No line numbers alone.
- If you do not know the current content, write the full file instead.

## Fence rules

- A language tag before the path is tolerated: ` ```typescript:src/app.ts `.
- If the file content contains triple backticks, use a longer outer fence.
- The closing fence must be at least as long as the opening fence.

## Reading apply feedback

A `paste-ops-report` block is the result of my manual review:

- `selected` = applied.
- `unselected` = I chose not to apply it.
- `skipped-invalid` = failed validation, not applied.

Fix the exact mistake in `skipped-invalid` and re-emit only the corrected operations.

## Reading exported context

Full context blocks contain a labeled path on the first line, then the file contents:

```
file:src/app.ts
export const answer = 42;
```

Binary context uses `file-base64:` with base64 content.

Overview context is a path list with character counts and no contents:

```
text:project-overview
src/app.ts 25 characters
src/config.json 18 characters
```

Treat overview entries as a map of what exists, never as file content. Never turn an overview entry into an empty file block; that would erase the real file.

## Recovery

If this document looks damaged or examples are missing, use the examples above. If still unsure, ask for one known-good block or a `paste-ops-report`. Never guess the syntax.