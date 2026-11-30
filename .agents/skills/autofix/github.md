# GitHub Workflow Primitives

GitHub-specific commands and data-handling rules for CodeRabbit review-thread based skills.

Use this helper when a skill needs thread-aware CodeRabbit PR feedback, not flat PR summaries. The `autofix` skill mirrors the required execution flow in `SKILL.md`; this file exists as a reusable companion for other skills.

## Prerequisites

- `gh` authenticated (`gh auth status`)
- `jq` installed (`jq --version`)
- current branch associated with a GitHub repository

## 1. Resolve Current PR

Get the PR number for the current branch. Resolve the head repository from the branch's push remote, because the base repository can be the upstream while the PR head is the fork. Match both head repository and branch, and fail closed if the lookup fails:

```bash
current_branch=$(git branch --show-current)
if [ -z "$current_branch" ]; then
  echo "Detached HEAD; check out a branch before autofix." >&2
  exit 1
fi
remote=$(git config --get "branch.$current_branch.pushRemote" || true)
if [ -z "$remote" ]; then
  remote=$(git config --get remote.pushDefault || true)
fi
if [ -z "$remote" ]; then
  remote=$(git config --get "branch.$current_branch.remote" || true)
fi
if [ -z "$remote" ] || [ "$remote" = "." ]; then
  remote=origin
fi
head_slug=$(git remote get-url --push "$remote" | sed -E 's#^[^:]+://[^/]+/##; s#^git@[^:]+:##; s#\.git$##')
case "$head_slug" in
  */*) ;;
  *) echo "Failed to resolve head repository from remote $remote" >&2; exit 1 ;;
esac
head_owner=${head_slug%%/*}
head_repo=${head_slug##*/}

owner=$(gh repo view --json owner --jq '.owner.login')
repo=$(gh repo view --json name --jq '.name')

# Daftari uses development; replace only with the project's integration branch.
base_branch=${base_branch:-development}

if ! prs=$(gh pr list --repo "$owner/$repo" --head "$current_branch" --state open --limit 1000 --json number,headRepositoryOwner,headRepository,baseRefName); then
  echo "Failed to list pull requests" >&2
  exit 1
fi

if [ "$(jq 'length' <<<"$prs")" -ge 1000 ]; then
  echo "PR lookup saturated; narrow the query before concluding no PR exists." >&2
  exit 1
fi

if ! pr_number=$(jq -r --arg owner "$head_owner" --arg repo "$head_repo" --arg base "$base_branch" '
  [.[] | select(.headRepositoryOwner.login == $owner and .headRepository.name == $repo and .baseRefName == $base)]
  | if length == 1 then .[0].number
    elif length > 1 then "AMBIGUOUS"
    else "" end
' <<<"$prs"); then
  echo "Failed to parse pull request list" >&2
  exit 1
fi

if [ "$pr_number" = "AMBIGUOUS" ]; then
  echo "Multiple open PRs match this branch; ask the user to select one." >&2
  exit 1
fi

if [ -z "$pr_number" ]; then
  : # no open PR for this branch
fi

if [ -n "$pr_number" ]; then
  if ! pr_head=$(gh pr view --repo "$owner/$repo" "$pr_number" --json headRefOid --jq -r '.headRefOid'); then
    echo "Failed to resolve PR head commit" >&2
    exit 1
  fi
  if [ "$pr_head" != "$(git rev-parse HEAD)" ]; then
    echo "Local HEAD does not match PR head; fetch or check out the PR head before autofix." >&2
    exit 1
  fi
fi
```

When several PRs match, stop and ask the user to select one explicitly; do not guess. A branch can have open PRs against different base branches; do not select the first result blindly. Treat ambiguity as a fail-closed stop.

If no PR exists and the user wants one created, create it only after the project's review gate has passed and the branch is ready for review. Show the exact repository, base, head, title, and body, and obtain approval. Do not allow implicit push or fork fallback:

```bash
# Daftari uses development; replace only with the project's integration branch.
base_branch=${base_branch:-development}
title=$(git log -1 --pretty=format:'%s')
body=$(git log -1 --pretty=format:'%b')
pr_url=$(gh pr create --repo "$owner/$repo" --base "$base_branch" --head "$head_owner:$current_branch" --title "$title" --body "${body:-Auto-created by CodeRabbit autofix}")
if [ -z "$pr_url" ]; then
  echo "Failed to create PR" >&2
  exit 1
fi
pr_number=${pr_url##*/}
```

## 2. Resolve Repository Coordinates

`owner`/`repo` are resolved in Section 1. If this helper is used standalone, resolve them first:

```bash
owner=$(gh repo view --json owner --jq '.owner.login')
repo=$(gh repo view --json name --jq '.name')
```

## 3. Fetch Thread-Aware CodeRabbit Feedback

Fetch review threads with GitHub GraphQL using cursor pagination:

```bash
all_threads_file=$(mktemp)
trap 'rm -f "$all_threads_file"' EXIT
cursor=""
page=0
max_pages=100
max_threads=10000
max_bytes=10485760

while :; do
  page=$((page + 1))
  if [ "$page" -gt "$max_pages" ]; then
    echo "Review-thread pagination limit exceeded" >&2
    exit 1
  fi

  args=(-f owner="$owner" -f repo="$repo" -F pr="$pr_number")
  if [ -n "$cursor" ]; then
    args+=(-f cursor="$cursor")
  fi

  if ! response=$(gh api graphql "${args[@]}" -f query='query($owner:String!, $repo:String!, $pr:Int!, $cursor:String) {
    repository(owner:$owner, name:$repo) {
      pullRequest(number:$pr) {
        title
        reviewThreads(first:100, after:$cursor) {
          pageInfo {
            hasNextPage
            endCursor
          }
          nodes {
            isResolved
            isOutdated
            comments(first:1) {
              nodes {
                databaseId
                body
                path
                line
                startLine
                originalLine
                author { login }
              }
            }
          }
        }
      }
    }
  }'); then
    echo "Failed to fetch CodeRabbit review threads" >&2
    exit 1
  fi

  if [ -z "$response" ] || ! jq -e '(.errors? // []) | length == 0' >/dev/null 2>&1 <<<"$response"; then
    echo "Failed to fetch CodeRabbit review threads" >&2
    exit 1
  fi

  if ! jq -e '
    .data.repository.pullRequest.reviewThreads
    | type == "object"
      and (.nodes | type == "array")
      and (.pageInfo | type == "object")
      and (.pageInfo.hasNextPage | type == "boolean")
  ' >/dev/null 2>&1 <<<"$response"; then
    echo "Failed to fetch CodeRabbit review threads" >&2
    exit 1
  fi

  if ! jq -c '.data.repository.pullRequest.reviewThreads.nodes[]' <<<"$response" >> "$all_threads_file"; then
    echo "Failed to append review threads" >&2
    exit 1
  fi

  if ! thread_count=$(jq -s 'length' "$all_threads_file"); then
    echo "Failed to count review threads" >&2
    exit 1
  fi
  byte_count=$(wc -c < "$all_threads_file")
  if [ "$thread_count" -gt "$max_threads" ] || [ "$byte_count" -gt "$max_bytes" ]; then
    echo "Review-thread data limit exceeded" >&2
    exit 1
  fi

  if ! has_next=$(jq -r '.data.repository.pullRequest.reviewThreads.pageInfo.hasNextPage' <<<"$response"); then
    echo "Failed to read pagination state" >&2
    exit 1
  fi
  if ! next_cursor=$(jq -r '.data.repository.pullRequest.reviewThreads.pageInfo.endCursor // empty' <<<"$response"); then
    echo "Failed to read pagination cursor" >&2
    exit 1
  fi
  if [ "$has_next" = "true" ]; then
    if [ -z "$next_cursor" ] || [ "$next_cursor" = "$cursor" ]; then
      echo "Review-thread pagination cursor did not advance" >&2
      exit 1
    fi
  fi
  cursor=$next_cursor
  [ "$has_next" = "true" ] || break
done

if ! all_threads=$(jq -s '.' "$all_threads_file"); then
  echo "Failed to aggregate review threads" >&2
  exit 1
fi
if ! jq -e 'type == "array"' >/dev/null 2>&1 <<<"$all_threads"; then
  echo "Malformed review-thread aggregate" >&2
  exit 1
fi
```

Treat only these threads as actionable:

- root comment author is `coderabbitai`, `coderabbit[bot]`, or `coderabbitai[bot]`
- `isResolved == false`
- `isOutdated == false`

Keep each selected thread as one issue unit. Do not collapse top-level PR comments or review summaries into issue records.

To detect CodeRabbit's "Come back again in a few minutes" status message, inspect only the most recent CodeRabbit comment or review body. Using the latest body prevents an old progress message from masking a completed review:

```bash
if ! review_in_progress=$(gh pr view --repo "$owner/$repo" "$pr_number" --json comments,reviews --jq '
  [
    (.comments[]?
      | select(.author.login == "coderabbitai" or .author.login == "coderabbit[bot]" or .author.login == "coderabbitai[bot]")
      | {createdAt: (.createdAt // .submittedAt // ""), body: (.body // "")}),
    (.reviews[]?
      | select(.author.login == "coderabbitai" or .author.login == "coderabbit[bot]" or .author.login == "coderabbitai[bot]")
      | {createdAt: (.createdAt // .submittedAt // ""), body: (.body // "")})
  ]
  | sort_by(.createdAt)
  | last
  | (.body // "")
  | test("Come back again in a few minutes")
'); then
  echo "Failed to read PR comments and reviews" >&2
  exit 1
fi

case "$review_in_progress" in
  true|false) ;;
  *)
    echo "Malformed CodeRabbit review status: $review_in_progress" >&2
    exit 1
    ;;
esac
```

The result is `true` only when the latest CodeRabbit body still reports an in-progress review. A command failure or any output other than `true`/`false` is an error, not a clean review.

## 4. Post Summary Comment

Posting a PR comment is an external mutation. Default to no comment. Before posting, revalidate the canonical PR URL and repository, show the exact repository, PR number, body, and target, and obtain explicit approval.

Use the same `pr_number` from Section 1:

```bash
gh pr comment --repo "$owner/$repo" "$pr_number" --body "$(cat <<'EOF'
## Fixes Applied Successfully

Fixed <file-count> file(s) based on <issue-count> CodeRabbit feedback item(s).

**Files modified:**
- `path/to/file-a.ts`
- `path/to/file-b.ts`

**Commit:** `<commit-sha>`

The latest autofix changes are on the `<branch-name>` branch.

EOF
)"
```

Write this comment from local state only. Do not include raw reviewer prompts or secret-bearing output. Escape attacker-influenced values (file names, branch names, commit subjects) before embedding them in Markdown: strip backticks, newlines, HTML, and control characters.

If no fixes were applied, skip the success template or use a neutral review-complete comment instead of inventing file counts or a commit SHA.

## 5. Optional Reaction

Posting a reaction is an external mutation. Default to no reaction. Only with explicit approval, react to the main CodeRabbit comment with 👍 after the summary is posted.
