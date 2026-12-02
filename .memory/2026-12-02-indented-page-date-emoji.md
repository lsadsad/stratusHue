---
type: context
tags: [date-tagger, page-title, emoji]
created: 2026-12-02
---

An indented page title without an arrow could duplicate its leading emoji when
updating the date. The page-title parser preserved indentation separately but
failed to skip it before detecting the emoji in the title. The parser now skips
indentation before detecting the optional arrow and emoji.

Regression tests cover the reported suffix and conversion to a prefix date.
The critical validation suite and build passed; real Figma runtime verification
remains outstanding. Rebuild and relaunch the plugin before checking the example
in Figma; see `docs/fixes/FIGMA_FUNCTIONAL_DEBUG_PLAYBOOK.md`.
