# Codex status line

A one line footer for Codex CLI that shows your folder, branch, model, context, tokens, and usage limits.
It is a copy paste config change. It is optional and it is not part of your grade.

Example of what the line looks like (typed by hand, not a screenshot):

```
~/project (main) gpt-5.2-codex medium | context 42% | tokens 18.2k | 5h left 63% | week left 81%
```

The exact wording and spacing on your machine may differ. The order of items is what matters.

## What each item shows

- `current-dir`: the folder you are working in.
- `git-branch`: the git branch of that folder, if it is a git repository.
- `model-with-reasoning`: the model you are talking to and its reasoning effort.
- `context-used`: how much of this conversation's context window is used.
- `used-tokens`: tokens used in this session so far.
- `five-hour-limit`: how much of your rolling 5 hour usage limit is left.
- `weekly-limit`: how much of your rolling weekly usage limit is left.

`status_line_use_colors = true` is the second setting. In Codex's own wording, it uses
"theme colors for the model, branch, and other status line details."

Some items hide themselves when there is nothing to show yet, in Codex's own wording:
the branch is "omitted when unavailable," context is "omitted when unknown," the two
limits are "omitted when unavailable," and the token count is "omitted when zero." This
is expected and not a sign that something is broken.

## Way 1: let Codex do it

Open Codex and paste this prompt:

```
Find my Codex CLI config file (normally ~/.codex/config.toml, or $CODEX_HOME/config.toml
if that variable is set). First make a dated backup copy of it next to the original,
for example config.toml.bak.2026-12-03. Then open the config file and look for a [tui]
section.
- If a [tui] section exists, add or update only these two keys inside it, and leave
  every other key in that section and in the rest of the file exactly as is:
  status_line = ["current-dir", "git-branch", "model-with-reasoning", "context-used",
  "used-tokens", "five-hour-limit", "weekly-limit"]
  status_line_use_colors = true
- If no [tui] section exists, add one new [tui] section with just those two keys.
- Do not create a second [tui] section.
Show me the full diff of what changed, then tell me to restart Codex for it to take effect.
```

Read the diff before you accept it. Restart Codex afterward.

## Way 2: by hand

1. Close Codex.
2. Open your Codex config file in a text editor.
   - Mac: `~/.codex/config.toml`
   - Windows: Codex's own docs say user config lives at `~/.codex/config.toml`; they do not
     give a separate Windows path. On Windows that normally resolves under your user profile
     folder. Not tested by us, confirm it on your own machine.
3. Make a backup copy of the file first.
4. Find or add a `[tui]` section and add these two lines inside it:
   ```toml
   status_line = ["current-dir", "git-branch", "model-with-reasoning", "context-used", "used-tokens", "five-hour-limit", "weekly-limit"]
   status_line_use_colors = true
   ```
5. Save the file.
6. Restart Codex.

## Changing it later inside Codex

Codex 0.164 has a built-in command for this: type `/statusline` inside Codex, use the
picker to toggle and reorder items, then confirm. Codex saves the choice to the same
`status_line` setting in `config.toml`. Source: OpenAI's own Codex developer commands
page, https://learn.chatgpt.com/docs/developer-commands?surface=cli.

## Changing the order or removing an item

- Reorder: rearrange the strings inside the `status_line = [...]` list, or use `/statusline`
  inside Codex (see above).
- Remove an item: delete its string from the list, or use `/statusline` to toggle it off.
- Undo everything: restore your backup copy, or delete the two lines you added.

## Status

Tested on Codex CLI 0.164.0 on macOS, 3 December 2026.
Codex's own documentation does not state a minimum version for this setting.
If the status line does not appear on your machine, update Codex and try again.

## License

MIT, see `LICENSE`.
