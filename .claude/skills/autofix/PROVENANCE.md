# Provenance

- Upstream repository: https://github.com/coderabbitai/skills
- Upstream package version: `1.2.2`, reported by the official installer at retrieval.
- Installation method: `npx skills add coderabbitai/skills` (project-scoped, `--copy`, `autofix` and `code-review` for codex and claude-code).
- Retrieval date: 2026-11-30
- Immutable upstream identity: annotated tag `v1.2.2`, tag object `6d89abbf1411893ef6bfe188f3c20eb9242f45d1`, peeled commit `0b18e5b7c498f614cd5a496215525535a4338d96`. These exact object IDs supersede the installer's version-only identity. No upstream signature verification is claimed.
- Pristine-source verification: `UPSTREAM-SHA256SUMS.txt` pins the upstream files at that commit. From this skill directory, set `upstream_root` to a checkout detached at that exact commit, then run `(cd "$upstream_root" && sha256sum -c "$OLDPWD/UPSTREAM-SHA256SUMS.txt")` (or `shasum -a 256 -c` with the same arguments). The manifest paths intentionally resolve from the upstream repository root, not the installed skill directory.
- Import comparison: `SKILL.md` and `github.md` in import commit `ee19efb` match the pinned pristine hashes.
- Local hardening: authoritative history is `git log -- .agents/skills/autofix`; the complete installed-source patch chain is available with `git diff ee19efb..HEAD -- .agents/skills/autofix`. The SDD ledger under `.superpowers/` is a local, gitignored working record and is not needed to reproduce or verify the installed state.
- Mirror: `.claude/skills/autofix/` is byte-identical to this directory, including this file and both checksum manifests.
- Installed-state verification from a fresh clone: run `sha256sum -c SHASUMS256.txt` (or `shasum -a 256 -c SHASUMS256.txt`) in this directory. `SHASUMS256.txt` covers local installed files, including `UPSTREAM-SHA256SUMS.txt`; it does not mislabel hardened files as pristine upstream bytes.

| File | SHA-256 |
|---|---|
| `SKILL.md` | `ff4e0f8bfcbc0e50364c25351bd8c048a72251c2c52d3c13f158aabafc35e91f` |
| `github.md` | `7b131297e9f3842e845f0c5dd0fff095f6ec2cecc74ab98a0931911b04b42fbe` |
| `UPSTREAM-SHA256SUMS.txt` | `7d346e64d4cae9e1920eafc5c96098ad16556432b67e9a3368893489afa6b762` |
