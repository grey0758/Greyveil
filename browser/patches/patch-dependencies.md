# Patch Dependencies

Quick reference for the shared infrastructure patches build on. `scripts/patch.py`
applies every `patches/**/*.patch` in order of file name, so the
`playwright/0-*` and `playwright/1-*` patches go first and the rest follow
alphabetically. Each patch is generated against a tree with every earlier one
applied, and many hunks use an earlier patch's lines as context, so they apply
only in that order. The dependencies below are the ones a patch needs to
compile.

## Backports

These patches carry upstream Firefox changes that `browser/upstream.sh`'s
version does not have yet. Drop each one when the Firefox it moves to ships
the change.

None at present. Firefox 159 ships the startup import of the bundled OneCRL
list ([Bug 2084311](https://bugzilla.mozilla.org/show_bug.cgi?id=2084311)),
which `remote-security-settings.patch` carried for 158.0.1.

## Playwright

Everything else is written against a tree that already has
`playwright/0-playwright.patch` and `playwright/1-leak-fixes.patch` applied.
