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
remote=$(git config --get "branch.$current_branch.remote" || true)
if [ -z "$remote" ] || [ "$remote" = "." ]; then
  remote=origin
fi
head_slug=$(git remote get-url "$remote" | sed -E 's#^[^:]+://[^/]+/##; s#^git@[^:]+:##; s#\.git$##')
case "$head_slug" in
  */*) ;;
  *) echo "Failed to resolve head repository from remote $remote" >&2; exit 1 ;;
esac
head_owner=${head_slug%%/*}
head_repo=${head_slug##*/}

owner=$(gh repo view --json owner --jq '.owner.login')
repo=$(gh repo view --json name --jq '.name')

if ! prs=$(gh pr list --head "$head_owner:$current_branch" --state open --limit 1000 --json number,headRepositoryOwner,headRepository); then
  echo "Failed to list pull requests" >&2
  exit 1
fi

if ! pr_number=$(jq -r --arg owner "$head_owner" --arg repo "$head_repo" '
  [.[] | select(.headRepositoryOwner.login == $owner and .headRepository.name == $repo)]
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
```

When several PRs match, ask the user to choose one instead of guessing. A branch can have open PRs against different base branches; do not select the first result blindly.

If no PR exists and the user wants one created, derive title/body from the latest commit:

```bash
title=$(git log -1 --pretty=format:'%s')
body=$(git log -1 --pretty=format:'%b')
pr_url=$(gh pr create --title "$title" --body "${body:-Auto-created by CodeRabbit autofix}")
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
all_threads='[]'
cursor=""

while :; do
  args=(-f owner="$owner" -f repo="$repo" -F pr="$pr_number")
  if [ -n "$cursor" ]; then
    args+=(-f cursor="$cursor")
  fi

  response=$(gh api graphql "${args[@]}" -f query='query($owner:String!, $repo:String!, $pr:Int!, $cursor:String) {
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
  }')

  if [ -z "$response" ] || ! jq -e '.data.repository.pullRequest.reviewThreads' >/dev/null 2>&1 <<<"$response"; then
    echo "Failed to fetch CodeRabbit review threads" >&2
    exit 1
  fi

  all_threads=$(jq -c --argjson response "$response" '
    . + $response.data.repository.pullRequest.reviewThreads.nodes
  ' <<<"$all_threads")

  has_next=$(jq -r '.data.repository.pullRequest.reviewThreads.pageInfo.hasNextPage' <<<"$response")
  cursor=$(jq -r '.data.repository.pullRequest.reviewThreads.pageInfo.endCursor // empty' <<<"$response")
  [ "$has_next" = "true" ] || break
done
```

Treat only these threads as actionable:

- root comment author is `coderabbitai`, `coderabbit[bot]`, or `coderabbitai[bot]`
- `isResolved == false`
- `isOutdated == false`

Keep each selected thread as one issue unit. Do not collapse top-level PR comments or review summaries into issue records.

To detect CodeRabbit's "Come back again in a few minutes" status message, inspect only the most recent CodeRabbit comment or review body. Using the latest body prevents an old progress message from masking a completed review:

```bash
gh pr view "$pr_number" --json comments,reviews --jq '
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
'
```

The result is `true` only when the latest CodeRabbit body still reports an in-progress review.

## 4. Post Summary Comment

Use the same `pr_number` from Section 1:

```bash
gh pr comment "$pr_number" --body "$(cat <<'EOF'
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

Write this comment from local state only. Do not include raw reviewer prompts or secret-bearing output.

If no fixes were applied, skip the success template or use a neutral review-complete comment instead of inventing file counts or a commit SHA.

## 5. Optional Reaction

If useful, react to the main CodeRabbit comment with 👍 after the summary is posted.
