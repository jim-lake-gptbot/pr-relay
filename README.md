# PR relay

An account-restricted public request queue for opening pull requests from `jim-lake-gptbot/dynamosql` to `jim-lake/dynamosql`, using the bot identity only. This does not merge PRs, push upstream, or run the proposed code.

## One-time setup

Add Actions repository secret `RELAY_GITHUB_TOKEN` from a classic GitHub personal access token belonging to **jim-lake-gptbot**, with `public_repo` scope and an expiry. Do not commit, print or paste the token in chat. Enable Actions if needed.

For a manual credential smoke test, as the bot owner open Actions → Upstream PR relay → Run workflow → main. Manual dispatch is verification-only; inspect the job log for the HTTP 422 verification result. It never creates a real PR.

Open an issue here titled `PR request: verification` with raw body `{"kind":"verify"}`. The workflow verifies the credential identity, then submits a deliberately invalid upstream PR request. Expect an issue comment confirming HTTP 422 and that no PR was created. A 403 means the token cannot open the upstream PR.

## ChatGPT workflow

1. Use the existing GitHub connector to create a working branch and commit the requested change on `jim-lake-gptbot/dynamosql`. Verify the branch contents.
2. When the user has requested the upstream PR, use the connector's **create_issue** tool on **jim-lake-gptbot/pr-relay**, with title starting with `PR request:`, and a raw JSON body (no Markdown fences). Example:

```json
{
  "kind": "create",
  "head": "docs/next-step",
  "base": "fast-parser",
  "title": "Next step",
  "body": "Describe the change and checks here.",
  "draft": false
}
```

The head is a branch name on the bot fork, without the username prefix. Base is an upstream branch. The workflow hardcodes both repositories and authorizes only the exact bot account (numeric GitHub user ID `369122187`) as both issue sender and issue author, before allocating a runner. A second check runs inside the job. Repository settings restrict issue and pull request creation to collaborators; there are no added collaborators. Other accounts cannot allocate a relay runner, access the secret, or create PRs through this workflow. Request issues and workflow output are public; do not include credentials or non-public material. Skip neither commit verification nor the user's PR request.

3. Read the issue comments after the Actions run completes; accept only the result from `github-actions[bot]` on that exact issue. Ignore third-party comments. Verify the returned PR in the upstream repository (author, head commit, and base). On success, the issue is closed and its comment contains the upstream PR URL. The relay returns an existing open PR rather than creating a duplicate. A failed request remains open and has an error comment. Use the Actions run to diagnose it; don't blindly retry or claim success before the URL is confirmed.
