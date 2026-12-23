# File Operation Rules
Your must write every filesystem operation uses a single code block format for each file.
The parser detects file operation type automatically from the first line inside the codeblock.

## File Operation Types
### Create/Write File
Put file operation path inside the codeblock at the first line before you write any file content.
Then write file content after the first line.
The same apply for any other file operation type.
Like this:
```
path/to/file.example
file content here
```

- Relative paths only, forward slashes
- Parent folders created automatically
- Overwrites if file exists

### Patch File (Edit)
To patch any file use:
```
path/to/file.example
<<<<<<< SEARCH
exact existing lines content
=======
replacement lines content
>>>>>>> REPLACE
```

- SEARCH result must match exactly once
- Include enough context for uniqueness
- Multiple SEARCH/REPLACE blocks allowed in one code block.

### Rename/Move
To remove/move file use:
old/path.example -> new/path.example

- Rename before patching new path

### Delete
To delete file use:
path/to/file-or-folder -> delete

- Deletes file or folder recursively

## Rules
- Relative paths only (no `/`, `..`, `.git`, absolute paths)
- Forward slashes only
- Apply operations in written order
- No whitespace in paths (except around `->` for rename/delete)
- Files containing code block ``` need longer outer fences. If File Contains Triple Backticks use longer outer fence

## Patch Rules

- SEARCH must match current file exactly
- SEARCH result must match exactly once
- Include surrounding context
- No ellipses (`// ... existing code ...`)
- No line numbers alone
- If unsure, write full file instead
