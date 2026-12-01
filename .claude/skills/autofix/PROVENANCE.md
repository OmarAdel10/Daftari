# Provenance

- Upstream repository: https://github.com/coderabbitai/skills
- Upstream package version: `1.2.2`, reported by the official installer at retrieval.
- Installation method: `npx skills add coderabbitai/skills` (project-scoped, `--copy`, `autofix` and `code-review` for codex and claude-code).
- Retrieval date: 2026-11-30
- Upstream tag/commit: not exposed by the installer; `1.2.2` is the only upstream identity available.
- Local hardening: the authoritative history is the git commits touching this directory (`git log -- .agents/skills/autofix`), starting with the upstream import `ee19efb`. The SDD ledger under `.superpowers/` is a local working record and is gitignored; it is not needed to reproduce or verify the installed state.
- Mirror: `.claude/skills/autofix/` is byte-identical to this directory, including this file and `SHASUMS256.txt`.
- Verification from a fresh clone: run `sha256sum -c SHASUMS256.txt` (or `shasum -a 256 -c SHASUMS256.txt`) in this directory.

| File | SHA-256 |
|---|---|
| `SKILL.md` | `817f393dc08f7f73ec613008ea113b197b36cabe8c508a399c60bc48b57f792c` |
| `github.md` | `a398cb9c00357ff679775509b3aa81752708370b99e5e4cb4c9178b6176b69b8` |
