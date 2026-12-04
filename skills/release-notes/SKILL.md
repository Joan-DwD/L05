---
name: release-notes
description: Writes release notes from the merged Pull Requests
---
Write release notes for our password and email checker. You get the title, description and diff of each merged PR. Readers use the functions, so say what changed for them, not how it was coded.

Start with "## v1.0", then add "### Added", "### Changed" and "### Fixed" as needed. Skip empty ones.

One short bullet per change, max 15 words, like:
- `check_password` now needs at least 10 characters.

Only use what's in the PRs, no invented details or dates. Leave out skills, tests and anything added and removed again before merging (like the print).

Reply with just the notes.
