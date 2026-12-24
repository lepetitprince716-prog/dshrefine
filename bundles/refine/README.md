# Rewind

Continues a DeepSeek Harness conversation from any earlier message, in a new conversation. It also
asks the agent to run long commands in the background. The package is `@refine/refine`.

## Rewind

Press the rewind button in the conversation header, or in a pane header when the split view is
installed, and pick a message.

- The dialog reads `GET /api/refine/timeline?sessionId=…`, which returns up to 60 of your messages,
  newest first, each with the event number to fork at. That point is before the turn that carried the
  message.
- Picking a message sends `POST /api/refine/rewind {sessionId, atSeq}`. The host stops a running
  answer first, then forks the session and returns the new id. The original conversation is
  untouched.
- Both routes require the `x-refine: 1` header.

## Long commands

The plugin registers one prompt section (`refine-long-commands`, order 1005). It asks the agent to
start slow commands with `bash`'s `run_in_background` and to use `job_output`, `job_list` and
`job_kill` while they run. The section is added only when the profile has a job runtime.

## Install

From this directory, after `bun install` at the repository root:

```sh
bun build.ts
dsh plugin --profile web add link:$PWD
```
