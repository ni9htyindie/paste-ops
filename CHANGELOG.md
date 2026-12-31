# Changelog

All notable changes to Paste Ops are documented here.

## v0.8.1

### Changed

- Path list shortcut moved from `Ctrl+Alt+L` to `Ctrl+Alt+F` so all Paste Ops shortcuts are reachable with one hand.

## v0.8.0

### Added

- `Paste Ops: Copy Files as Context from Path List` command (`Ctrl+Alt+L` / `Cmd+Alt+L`).
- Paste a plain list of file paths and get the same context preview and copy modes as Explorer selection.
- Path list parser tolerates bullets, numbering, headings, quotes, backticks, fences, backslashes, `file:` labels, and trailing character-count annotations.
- Overview output can be pasted straight back to fetch the full contents of those files.
- Directories in the list are expanded recursively.
- Unresolved paths are reported in a `Paste Ops Context` output channel.

## v0.7.0

### Changed

- Copy selected overview now emits a flat path list with per-file character counts instead of a folder tree.
- Removed the tree renderer (`buildOverviewTree`) entirely.
- Rewrote README to document the unified operation syntax and current feature set.
- Replaced the outdated legacy-syntax rules file with `file-management-rules.md`.

### Removed

- `LLM_RULES.md` (superseded by `file-management-rules.md`).

## v0.6.1

### Changed

- Context export now places the file path as the **first line inside** the code block instead of in the fence info string.
- This ensures LLMs always see the file path regardless of how the UI renders the fence.
- Fence length is dynamically calculated based on the full body content (including the path header), so nested code blocks are handled correctly.

## v0.6.0

### Fixed

- SEARCH matching is now whitespace-forgiving: tries exact match, then trailing-whitespace-normalized, then indentation-normalized.
- Parser now forgives LLM typos in patch opening markers (e.g. `<<<<<<< REPLACE` instead of `<<<<<<< SEARCH`).
- Prevented misclassification of typo'd patch blocks as full file overwrites.

## v0.5.8

### Fixed

- Parser now forgives LLM typos in patch opening markers (e.g. `<<<<<<< REPLACE` instead of `<<<<<<< SEARCH`).
- Prevented a critical bug where a typo'd patch block would be misclassified as a full file overwrite, destroying the file in memory and causing all subsequent patches to the same file to fail.

## v0.5.7

### Fixed

- Parser now correctly strips and evaluates file paths wrapped in 4, 5, or more backticks.
- The content scanner no longer blindly skips lines starting with backticks; it extracts the text inside them.
- Backticks are now explicitly treated as invalid characters in raw path segments.
- Improved nested fence tracking to correctly handle multiple sequential nested code blocks of any length.

## v0.5.3

### Fixed

- Files containing nested code blocks (like markdown files with code examples) are no longer truncated.
- The parser now tracks nested fences and only treats bare ``` as a closing fence when not inside a nested fence.

## v0.5.2

### Fixed

- Language tags in fence info (e.g. ` ```typescript:path/file.ts`, ` ```JSON:config.json`) are now automatically stripped.
- The parser no longer mistakes language tags with colons (like `typescript:`) for Windows drive letters.

## v0.5.1

### Fixed

- Bash/shell code blocks like `npx --yes @vscode/vsce package` are no longer misdetected as file operations.
- Path detection now requires no whitespace inside a single path, while still allowing `old -> new` rename syntax.

## v0.5

### Added

- Parser now recovers common LLM drift patterns instead of silently ignoring them.
- Recovered patterns include `lang:path`, `lang path`, and preceding lines like `File 3: path` or `### path`.
- Recovered operations are always treated as `file:` (never patch/rename/delete) for safety.
- Recovered operations appear with a yellow `RECOVERED` badge and a reason note in the preview.
- Users can uncheck recovered operations individually if the recovery is wrong.

### Changed

- Parser no longer strictly drops code blocks that lack a recognized operation header if the file path can be safely inferred.

## v0.4

### Added

- Second context copy button: **Copy selected overview**.
- Content-free project tree exported as a `text:project-overview` block.
- Overview file count, folder count, characters, and estimated tokens.
- Live overview metrics that update as selection changes.

### Changed

- Context preview now offers two copy modes: full contents and overview only.
- Overview mode includes no file contents and is not an applyable operation.

## v0.3 - 2026-10-14

Changes since v0.1.

### Added

- MIT `LICENSE` file to remove packaging license warnings.
- Finalized `package.json` metadata for personal GitHub releases.
- `LLM_RULES.md` as a copy-paste prompt contract for LLMs.
- Expanded `README.md` with usage, operation format, safety, and context export docs.
- Selective apply with per-operation checkboxes.
- Select all / select none controls in the review panel.
- Operation grouping by affected file.
- Inline colored diff in the review panel.
- Native VS Code diff viewer through `Open Diff`.
- Dependency annotations between operations.
- Visual dependency warnings when a required earlier operation is unchecked.
- Apply-choice clipboard report before writing.
- Final applied clipboard report after successful writing.
- Separate `context.js` module for file context export.
- `Paste Ops: Copy Files as Context` command.
- Explorer right-click support for context export.
- `Ctrl+Alt+C` shortcut when the Explorer is focused.
- Folder expansion for selected folders.
- Per-file exclusion in the context preview.
- Character, estimated token, and byte metrics per file and total.
- Binary file export as `file-base64:` context blocks.
- Automatic longer fence selection for files containing backticks.
- Hunk-only inline diff rendering instead of whole-file inline diff.
- Direct patch-hunk preview using the operation's SEARCH/REPLACE data.
- Myers diff support for full-file changes when practical.
- Prefix/suffix fallback diff for very large or complex full-file rewrites.
- `changelog` metadata in `package.json`.

### Changed

- Review panel no longer accepts all or cancels all; operations can be applied selectively.
- Inline diff now shows only changed regions with a small amount of surrounding context.
- Large full-file diffs are collapsed in the inline preview while `Open Diff` still shows the full diff.
- Context selection now relies on the VS Code Explorer instead of a separate dropdown picker.
- `Ctrl+Alt+C` now reads the current Explorer selection, including a fallback for keyboard-only use.
- Clipboard behavior during apply now provides feedback to the LLM before and after execution.
- Documentation now describes the complete loop: LLM response -> review -> apply -> report -> context handoff.

### Removed

- Plain before/after text preview in the operation review panel.
- Redundant QuickPick dropdown file selector for context export.
- Artificial context size limits; users now see real metrics and decide.

### Fixed

- Missing license warning during `vsce package`.
- Context shortcut not recognizing Explorer selection in some cases.
- Inline diff becoming noisy for large files with small changes.