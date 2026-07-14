# @kud/pr-comments

A surface-agnostic GitHub PR review-comments client. It fetches the conversation and review threads on a pull request, replies to a thread, and resolves or unresolves threads — all by shelling out to the `gh` CLI, so it inherits your existing GitHub authentication for free.

This is the shared core behind a standalone Ink CLI, the `~/my` inbox, and a future `@kud/pr-comments-ink`. It exists to stop the same GraphQL query and REST calls being hand-rolled in three places.

## Requirements

The [GitHub CLI](https://cli.github.com) (`gh`) must be installed and authenticated (`gh auth login`). Every call in this package shells out to `gh api` / `gh api graphql` — there is no token handling or octokit dependency here.

## Install

```bash
npm install @kud/pr-comments
```

## Usage

```ts
import {
  fetchPrComments,
  replyToThread,
  resolveThread,
  unresolveThread,
} from "@kud/pr-comments"

const { headRef, conversation, threads } = await fetchPrComments(
  "kud",
  "pr-comments",
  42,
)

for (const thread of threads) {
  if (thread.isResolved) continue

  console.log(thread.path, thread.line, thread.comments.at(-1)?.body)
}

const firstComment = threads[0]?.comments[0]

if (firstComment?.databaseId) {
  await replyToThread({
    repo: "kud/pr-comments",
    pull: 42,
    inReplyTo: firstComment.databaseId,
    body: "Fixed in the latest push, thanks!",
  })

  await resolveThread(threads[0].id)
}
```

## API

### `fetchPrComments(owner, name, number)`

Fetches the head ref, top-level conversation comments, and review threads (with their nested comments) for a pull request. Returns a `Promise<PrComments>`:

```ts
type Comment = {
  author: string
  body: string
  databaseId?: number
  url?: string
  path?: string | null
  diffHunk?: string
  createdAt?: string
}

type ReviewThread = {
  id: string
  path: string | null
  line: number | null
  originalLine: number | null
  isResolved: boolean
  isOutdated: boolean
  comments: Comment[]
}

type PrComments = {
  headRef: string
  conversation: Comment[]
  threads: ReviewThread[]
}
```

Comment bodies are trimmed, and a deleted/anonymised author resolves to `"ghost"` rather than throwing.

### `replyToThread({ repo, pull, inReplyTo, body })`

Posts a reply to an existing review comment via `POST /repos/{repo}/pulls/{pull}/comments`. `inReplyTo` is the target comment's `databaseId` (not its GraphQL node id).

### `resolveThread(threadId)` / `unresolveThread(threadId)`

Resolve or unresolve a review thread by its GraphQL node id (`ReviewThread.id`). Both return the resulting `isResolved` state.

## Development

```bash
npm install
npm run typecheck
npm run build
npm test
```
