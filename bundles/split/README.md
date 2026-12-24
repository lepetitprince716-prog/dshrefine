# Split view

Shows up to 8 conversations side by side in DeepSeek Harness. The package is `@refine/split`.

## Use

- Drag a session from the left sidebar onto a pane edge to open it there, or onto the centre of a
  pane to replace what it shows. The session's menu also has "Open in split view".
- Press "Split view" in the conversation header to start a new conversation in a second pane, or
  drag the button to place an empty pane.
- Drag a pane header to move the pane. Double-click it to maximize or restore.
- Drag a divider to resize. Double-click it to even out the panes.
- Shortcuts, registered only when the binding is free: `Mod+Alt+\` split right, `Mod+Alt+-` split
  down, `Mod+Alt+N` new conversation beside, `Mod+Alt+Enter` maximize or restore, `Mod+Alt+W` close
  pane, `Mod+Alt+]` and `Mod+Alt+[` next and previous pane.

The project and mode buttons in a new pane set the project and mode of that pane's conversation until
you send the first message.

## Limits

- Panes keep at least 280 x 200 px. When the window is too small for all of them, one pane is shown
  behind a strip of pills.
- A pane that stays unfocused for 20 minutes and is not working goes to sleep to save memory, and
  reloads its conversation when you wake it.
- The layout is saved in the browser (`localStorage` key `dsh-split.layout`).

## For other plugins

Each pane header has a list slot, `dsh-split.pane.actions`. The rewind button uses it.

## Install

From this directory, after `bun install` at the repository root:

```sh
bun build.ts
dsh plugin --profile web add link:$PWD
```

## Attribution

`src/layout/tree.ts` and `src/client/focus.ts` adapt MIT code from rainfd/dsh-split-pane; layout
fitting follows herdr (Apache-2.0, rewritten). See `NOTICE` at the repository root.
