# Provenance

- Upstream repository: https://github.com/coderabbitai/skills
- Upstream package version: `1.2.2`, reported by the official installer at retrieval.
- Installation method: `npx skills add coderabbitai/skills` (project-scoped, `--copy`, `autofix` and `code-review` for codex and claude-code).
- Retrieval date: 2026-11-30
- Immutable upstream identity: annotated tag `v1.2.2`, tag object `6d89abbf1411893ef6bfe188f3c20eb9242f45d1`, peeled commit `0b18e5b7c498f614cd5a496215525535a4338d96`. These exact object IDs supersede the installer's version-only identity. No upstream signature verification is claimed.
- Pristine-source verification: `UPSTREAM-SHA256SUMS.txt` pins the four upstream files at that commit. From this skill directory, set `upstream_root` to a checkout detached at that exact commit, then run `(cd "$upstream_root" && sha256sum -c "$OLDPWD/UPSTREAM-SHA256SUMS.txt")` (or `shasum -a 256 -c` with the same arguments). The manifest paths intentionally resolve from the upstream repository root, not the installed skill directory.
- Import comparison: `references/antigravity-sandbox.md` and `references/cli-workflows.md` in import commit `ee19efb` match the pinned pristine hashes. The imported `SKILL.md` already differed (import SHA-256 `c843a5b3664e8f615b3361e3972fd16cd663617c143819544e2a7ff14176c59a`), as did `references/auth-recovery.md` (import SHA-256 `76e9f515ce15e023e2f35de1ca2552f2a6d21ff7e282d722c8501faaa9cc3971`); neither is labeled pristine. `references/local-review-card.md` is local-only and has no upstream digest.
- Local hardening: authoritative history is `git log -- .agents/skills/code-review`; the complete installed-source patch chain is available with `git diff ee19efb..HEAD -- .agents/skills/code-review`. The SDD ledger under `.superpowers/` is a local, gitignored working record and is not needed to reproduce or verify the installed state.
- Mirror: `.claude/skills/code-review/` is byte-identical to this directory, including this file and both checksum manifests.
- Installed-state verification from a fresh clone: run `sha256sum -c SHASUMS256.txt` (or `shasum -a 256 -c SHASUMS256.txt`) in this directory. `SHASUMS256.txt` covers local installed files, including `UPSTREAM-SHA256SUMS.txt`; it does not mislabel hardened files as pristine upstream bytes.

| File | SHA-256 |
|---|---|
| `SKILL.md` | `5da6d20f3feec3f5fc14a6c03f3f47450171debe35a7ae2530349c1700760e6d` |
| `UPSTREAM-SHA256SUMS.txt` | `3a35623407a6a74a8ac43d57498d5d7605119bce8c178f5698b6140e47536dec` |
| `references/antigravity-sandbox.md` | `0257c35bec23402d50656c32dbbbb95067ddeaabed9785b5c3b2754d050b5488` |
| `references/auth-recovery.md` | `76e9f515ce15e023e2f35de1ca2552f2a6d21ff7e282d722c8501faaa9cc3971` |
| `references/cli-workflows.md` | `99971ad66b4a42b415b3c4864d89185035c38fd408b5e22029d9451acc925ddc` |
| `references/local-review-card.md` | `61e6df9d7722f82148288831b1b84646a8f1e62c90ad8a1cada88a9f393199d0` |
| `references/security-helpers.md` | `337df79bd6929bd22617e5c333091a56afa224e1cb6dac06559354238527efd2` |
