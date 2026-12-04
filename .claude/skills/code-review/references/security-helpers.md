# Shared Security Helpers

Canonical security helpers shared between `autofix` and `code-review` skills. Source this file in both skills to avoid duplication and ensure byte-identical behavior.

```bash
# Strip control characters and bidirectional overrides.
# Used for all untrusted output before display or logging.
render_safe_stream() {
  if command -v perl >/dev/null 2>&1; then
    perl -CS -pe 's/[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]//g; s/[\x{202A}-\x{202E}\x{2066}-\x{2069}]//g'
  else
    LC_ALL=C tr -d '\000-\010\013\014\016-\037\177'
  fi
}

# Canonical path resolution. Selects available tool at load time.
# Fails if neither realpath nor greadlink is available.
if command -v realpath >/dev/null 2>&1; then
  canonicalize() { realpath -e -- "$1"; }
elif command -v greadlink >/dev/null 2>&1; then
  canonicalize() { greadlink -f -- "$1"; }
else
  canonicalize() {
    echo "No canonicalization tool found; install realpath or greadlink." >&2
    return 1
  }
fi

# SHA-256 hashing. Selects available tool at load time.
if command -v sha256sum >/dev/null 2>&1; then
  hash_file() { sha256sum -- "$1"; }
elif command -v shasum >/dev/null 2>&1; then
  hash_file() { shasum -a 256 -- "$1"; }
else
  hash_file() {
    echo "No SHA-256 tool found; install sha256sum or shasum." >&2
    return 1
  }
fi

# Hardened secret scanner. Gitleaks is optional; regex fallback is mandatory.
# Byte-identical between autofix and code-review.
scan_secret_stream() {
  scan_tmp=$(mktemp) || return 1
  if ! cat > "$scan_tmp"; then
    echo "Failed to buffer content for scanning; content withheld." >&2
    rm -f -- "$scan_tmp"
    return 1
  fi

  if [ -n "${GITLEAKS_BIN:-}" ]; then
    if [ ! -x "$GITLEAKS_BIN" ]; then
      echo "Configured secret scanner is not executable; content withheld." >&2
      rm -f -- "$scan_tmp"
      return 1
    fi
    scan_dir=$(mktemp -d) || { rm -f -- "$scan_tmp"; return 1; }
    if ! cp -- "$scan_tmp" "$scan_dir/content"; then
      echo "Failed to prepare content for scanning." >&2
      rm -rf -- "$scan_dir" "$scan_tmp"
      return 1
    fi
    "$GITLEAKS_BIN" detect --no-git --redact --source "$scan_dir" >/dev/null 2>&1
    scan_status=$?
    rm -rf -- "$scan_dir" "$scan_tmp"
    case "$scan_status" in
      0) return 0 ;;
      1) echo "Secret-like content detected; content withheld." >&2; return 1 ;;
      *) echo "Secret scanner failed; content withheld." >&2; return 1 ;;
    esac
  fi

  LC_ALL=C grep -qiE '(-----BEGIN [A-Z ]*PRIVATE KEY-----|AKIA[0-9A-Z]{16}|ASIA[0-9A-Z]{16}|gh[pousr]_[A-Za-z0-9]{36,}|github_pat_[A-Za-z0-9_]{20,}|xox[baprs]-[A-Za-z0-9-]{10,}|sk-[A-Za-z0-9]{20,}|sk_(live|test)_[A-Za-z0-9]{16,}|SG\.[A-Za-z0-9_-]{20,}\.[A-Za-z0-9_-]{20,}|npm_[A-Za-z0-9]{36}|pypi-[A-Za-z0-9_-]{20,}|AIza[0-9A-Za-z_-]{35}|ya29\.[A-Za-z0-9_-]{20,}|cr-[A-Za-z0-9]{20,}|eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}|eyJ[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+|eyJ[A-Za-z0-9_-]*\.[A-Za-z0-9_-]*\.[A-Za-z0-9_-]*|Bearer\s+eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}|DefaultEndpointsProtocol=https;AccountName=[^;]+;AccountKey=[^;]+|SharedAccessKey=[^&;]+|AccountKey=[A-Za-z0-9+/=]{88}|SharedAccessSignature[^&;]*|sas_token=[^&;]+|GOOGLE_API_KEY[[:space:]]*[:=][[:space:]]*[^[:space:]]{20,}|"type":\s*"service_account".*"private_key":\s*"[^"]+"|"private_key_id":\s*"[^"]+"|"client_email":\s*"[^"]+@[^"]+\.iam\.gserviceaccount\.com"|(postgres|postgresql|mysql|mongodb|redis|amqp)://[^[:space:]/:@]+:[^[:space:]/@]+@|[A-Za-z0-9_]*(password|secret|token|api[_-]?key|private[_-]?key)[A-Za-z0-9_]*[[:space:]]*[:=][[:space:]]*[^[:space:]]{8,})' -- "$scan_tmp"
  scan_status=$?
  rm -f -- "$scan_tmp"
  case "$scan_status" in
    0) echo "Secret-like content detected; content withheld." >&2; return 1 ;;
    1) return 0 ;;
    *) echo "Secret scanner failed; content withheld." >&2; return 1 ;;
  esac
}

# Canonical path guard. Exact special files matched without trailing slash;
# credential directories match at any depth. Returns 0 (true) for credential-like paths.
is_credential_path() {
  credential_path_lower=$(printf '%s' "$1" | tr '[:upper:]' '[:lower:]') || return 0
  case "${credential_path_lower##*/}" in
    .env|.env.*|*.env|.npmrc|.pypirc|.netrc|.git-credentials|credentials|credentials.*|secrets|secrets.*|id_rsa*|id_ed25519*|*.pem|*.key|*.p12|*.pfx|*.kdbx) return 0 ;;
  esac
  case "/$credential_path_lower/" in
    */.ssh/*|*/.aws/*|*/.azure/*|*/.gcp/*|*/.gnupg/*|*/.config/gh/*) return 0 ;;
  esac
  case "/$credential_path_lower" in
    */.docker/config.json|*/.kube/config) return 0 ;;
  esac
  return 1
}
```

Usage in host skills:

```bash
# Source the shared helpers (adjust path as needed)
. "$(dirname "$0")/../code-review/references/security-helpers.md"
# or for autofix:
. "$(dirname "$0")/security-helpers.md"
```

The sourced helpers are available as shell functions: `render_safe_stream`, `canonicalize`, `hash_file`, `scan_secret_stream`, `is_credential_path`.