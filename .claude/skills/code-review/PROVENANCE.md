# Provenance

- Upstream repository: https://github.com/coderabbitai/skills
- Upstream package version: `1.2.2`, reported by the official installer at retrieval.
- Installation method: `npx skills add coderabbitai/skills` (project-scoped, `--copy`, `autofix` and `code-review` for codex and claude-code).
- Retrieval date: 2026-11-30
- Upstream tag/commit: not exposed by the installer; `1.2.2` is the only upstream identity available.
- Local hardening: the authoritative history is the git commits touching this directory (`git log -- .agents/skills/code-review`), starting with the upstream import `ee19efb`. The SDD ledger under `.superpowers/` is a local working record and is gitignored; it is not needed to reproduce or verify the installed state.
- Mirror: `.claude/skills/code-review/` is byte-identical to this directory, including this file and `SHASUMS256.txt`.
- Verification from a fresh clone: run `sha256sum -c SHASUMS256.txt` (or `shasum -a 256 -c SHASUMS256.txt`) in this directory.

| File | SHA-256 |
|---|---|
| `SKILL.md` | `ba7e5388270dc1e7a481be430ae4b6048e125c55c71817a96ce183f4ae2edfef` |
| `references/antigravity-sandbox.md` | `0257c35bec23402d50656c32dbbbb95067ddeaabed9785b5c3b2754d050b5488` |
| `references/auth-recovery.md` | `76e9f515ce15e023e2f35de1ca2552f2a6d21ff7e282d722c8501faaa9cc3971` |
| `references/cli-workflows.md` | `99971ad66b4a42b415b3c4864d89185035c38fd408b5e22029d9451acc925ddc` |
| `references/local-review-card.md` | `61e6df9d7722f82148288831b1b84646a8f1e62c90ad8a1cada88a9f393199d0` |
