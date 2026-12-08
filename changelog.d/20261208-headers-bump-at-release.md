### Changed

#### File-header versions are bumped only at release

The shared instructions (general-coding, CLAUDE.md, merge-conflict and rebase prompts) now say not to bump file-header `version:`/`last-edited:` lines in normal PRs: new files start at 1.0.0 and existing headers get one bump when a release is cut. On a header merge conflict, agents take the base branch's side. A version line every PR rewrote was a merge conflict between any two PRs touching the same file. This repo's TODO collector also stops bumping TODO.md's header (`bump_version = false`).
