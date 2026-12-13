# CLAUDE.md — Qompass/Docs

Read `AGENTS.md` in this repo first — it is the primary instruction file.
This file only adds Claude Code notes specific to this repository.

## What this repo is

Docs is Qompass AI's documentation repo. As checked out it is thin: apart
from org metadata (`CITATION.cff`, `.zenodo.json`, `LICENSE`) and the
README, the only content subtree is `tuned/`. There is no docs generator,
site config, or build file in evidence at the root.

## Claude Code notes

- Do not assume a static-site pipeline exists here; if a task needs
  rendered output, first establish where the docs actually live (start
  with `tuned/`) and what, if anything, builds them.
- The README's quick start points at the dotfiles repo, not at anything
  in this tree — treat it as org boilerplate, not as this repo's usage.
- `.ai/memory/current.md` records this as a hygiene-programme mirror repo:
  not actively developed, synced periodically. Do not push code changes
  without the Owner's explicit direction.
- Licence is Apache-2.0 (SPDX); keep `LICENSE` byte-identical to the
  canonical text except the filled copyright line.
