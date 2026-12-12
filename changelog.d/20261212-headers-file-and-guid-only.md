### Changed

#### File headers carry only `file` and `guid`

Replaces the 2026-12-08 "bump only at release" rule. The shared instructions (general-coding, python, CLAUDE.md, the agents, the merge-conflict and rebase prompts) now say a header has exactly two fields, `file:` and `guid:`, with no `version:` or `last-edited:` line. Git history is the version record, since history is linear. The version and date lines are removed from every file in this repo and from the header templates in the scaffolding scripts.

### Removed

- `scripts/update_workflow_versions.py`, whose only job was rewriting header versions; the header-version bumps in `propagate_ci_fixes.py` and `update_instructions_ignore_blocks.py`; and `assemble_todo.py`'s `bump_version` option, with the `todo.ini` key.
