# dshrefine

Two plugins for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).
**Split view** shows several conversations side by side. **Rewind** continues from any earlier
message in a new conversation.

Checked on DeepSeek Harness 0.2.1-rc.1 (web) and 0.2.1-rc.2 (desktop).

| Plugin | What it does |
| --- | --- |
| [`bundles/split`](bundles/split) | Up to 8 conversations in one window. A new pane lets you pick its project and mode. |
| [`bundles/refine`](bundles/refine) | A rewind button in every conversation header, and a prompt that has the agent run long commands in the background. |

## Install

Requires Bun 1.4. Build first:

```sh
bun install
bun run build
```

Then link the plugins you want into a profile, here `web`, and restart that profile:

```sh
dsh plugin --profile web add link:$PWD/bundles/split
dsh plugin --profile web add link:$PWD/bundles/refine
```

The desktop app manages its own profile: add the two directories through its plugin manager
(local directory), then reload the window.

If [dsh-split](https://github.com/lepetitprince716-prog/dsh-split) is installed, remove it before you
add the split view from here. Both save their layout under the same key.

## Features

### Split view

- Drag a session row or a pane header to place it, and drag the dividers or move them with the
  keyboard. When the window is too small for all panes, it shows one at a time.
- A new pane opens the normal new-session page: choose a project and an agent mode, then send the
  first message. It starts with the project of the pane it split from.
- A pane without a session shows a picker: open an existing conversation or start a new one in the
  same directory.
- The layout is saved in the browser (`localStorage` key `dsh-split.layout`).
- To save memory, a pane that has not been focused for 20 minutes and is not working goes to sleep.
  Click it to wake it.
- Decorative motion pauses while the window is in the background. Set
  `localStorage["dsh-split.quiet"] = "1"` to pause it all the time.

### Rewind

- A rewind button sits in the conversation header and in each split pane header.
- It lists your messages in the conversation, newest first, up to the latest 60.
- Pick one and a new conversation continues from just before that message. The original stays as it
  is. If the agent is still answering, that answer is stopped first.
- The interface is in English and Simplified Chinese.

### Long commands

`bundles/refine` also adds a prompt section. It asks the agent to start anything likely to run longer
than about 10 seconds, such as an install, a build or a server, in the background and to keep working
while it runs.

To move slow commands to the background automatically, apply
[`extras/fast-background.patch.yml`](extras/fast-background.patch.yml). It lowers the time a command
may run in the foreground to 30 seconds.

## Development

```sh
bun run typecheck   # tsc for the kit and both bundles
bun test            # unit tests (layout tree, geometry, storage, drop planning, UI kit)
bun run build       # dist/index.js and dist/client.js for both bundles
python3 tools/privacy_scan.py --tracked   # secrets and personal data; CI runs it too
bun scripts/dev-instance.ts up --build    # macOS: throwaway dsh web on a free port under /private/tmp
bun scripts/dev-instance.ts down          # prints the command that stops it
```

`scripts/dev-instance.ts` creates an isolated `DSH_HOME`, links both bundles into a fresh `web`
profile, starts `dsh web` on a free port and prints the URL. It accepts `--port <n>` (keep the origin
for `localStorage` state) and `--patch <file>` (extra profile patch, for example a fake model).

```
packages/ui            component kit (buttons, overlays, diff view, tokens)
bundles/split          split view
bundles/refine         rewind and the long-command prompt
extras/                optional profile patches
scripts/               dev instance helper
```

## Known limits

- Rewinding always creates a new conversation. It does not shorten the original.
- A profile without an agent-preset registry shows no mode choice in a new pane, as on the main
  new-session page.
- Rewind adds two routes to the harness web server. They require a custom header that a form on
  another site cannot set, but they have no authentication of their own. Keep the server on the
  loopback interface.

## License

MIT. Third-party attribution is in [`NOTICE`](NOTICE).
