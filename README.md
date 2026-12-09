# herdr-drover

![A Herdr tab and a Rex tab with the same splits. After herdr-drover to-rex, the Rex agent panes resume the same conversations with codex resume and claude --resume.](docs/overview-en.png)

herdr-drover reopens [Herdr](https://herdr.dev/) workspaces as Rex sessions, keeping their split layout and coding-agent conversations. It also works the other way, creating a Herdr workspace from a Rex session. The original stays open.

## Usage

Start Herdr and Rex, then give Claude Code or Codex this prompt. Run the agent in a terminal that can control Herdr and Rex.

```text
Using https://github.com/nwiizo/herdr-drover as a reference, reopen my Herdr workspaces in Rex with their splits and agent conversations.
```

For a single workspace, name it:

```text
Using https://github.com/nwiizo/herdr-drover as a reference, reopen the Herdr workspace "<workspace name>" in Rex.
```

The rest of this README is the reference the agent works from.

## Install

- With Cargo, clone this repository and run `cargo install --path .`. The clone also provides `scripts/sync-to-rex.sh`. For the command alone, `cargo install --git https://github.com/nwiizo/herdr-drover` is enough.
- herdr-drover needs `herdr` and the Rex CLI. It looks for `rex` on PATH, then in Rex.app on macOS; set `REX_BIN` to use another binary. The sync script also needs `jq`.
- Without Cargo, follow [Reopen a workspace by hand](#reopen-a-workspace-by-hand).

## Reopen every workspace

`scripts/sync-to-rex.sh` reopens every workspace in this Mac's Herdr as a Rex session. It also covers each enabled saved Herdr machine whose SSH target is also a Rex host, matching `herdr machine list --json` against `rex hosts list --json`, so no machine names are needed. Each destination runs in parallel.

```sh
scripts/sync-to-rex.sh --dry-run   # show what would be created
scripts/sync-to-rex.sh             # create only the workspaces missing from Rex
scripts/sync-to-rex.sh --replace   # close same-named Rex sessions and create them again
```

Run `--dry-run` first. A workspace with the same name as an existing Rex session is skipped. `--replace` closes that session, ending the programs running in it, so use it only when asked. The script prints one line per workspace, such as `local: created <name> <session>`, and exits with status 1 if any workspace failed.

## Reopen one workspace

```sh
herdr-drover list herdr              # workspace IDs and names
herdr-drover to-rex w1 --dry-run     # planned tabs, splits, directories, and conversation IDs as JSON
herdr-drover to-rex w1               # prints the new Rex session ID
```

If a Rex session with the same name exists, choose another name with `--name`. Add `--herdr-session <name>` for a named Herdr session.

## Reopen a workspace on a remote machine

Pass a saved Herdr SSH machine (a label or ID from `herdr machine list`) to `--machine`, and the Rex host for the same machine (a label or address from `rex hosts list`) to `--rex-server`. The workspace reopens there with that machine's directories and conversations.

```sh
herdr-drover --machine remote list herdr
herdr-drover --machine remote --rex-server remote to-rex w3 --dry-run
herdr-drover --machine remote --rex-server remote to-rex w3
```

`--machine` cannot be combined with `--herdr-session`. Codex records are read only from this Mac, so on a remote machine only the conversation IDs that Herdr recorded are resumed.

## Reopen a single agent

Pass the full pane ID with `--pane`. If the conversation ID is known, pass it with `--resume-id`.

```sh
herdr pane list --workspace w1
herdr-drover to-rex w1 --pane 'w1:p1' --name review
herdr-drover to-rex w1 --pane 'w1:p1' --resume-id "$conversation_id" --name review
```

## Move a Rex session back to Herdr

```sh
herdr-drover list rex
herdr-drover to-herdr project --name project-review
rex block ls -s project --short=false
herdr-drover to-herdr project --pane "$block_id" --resume-id "$conversation_id"
```

Panes beyond the first are split to the right in Herdr.

## Reopen a workspace by hand

Without herdr-drover, the same result comes from the Herdr and Rex CLIs.

1. Run `herdr api snapshot`. It lists workspaces, tabs, and panes. Each pane has `cwd`, `agent`, and, when Herdr knows it, `agent_session` such as `{"agent":"codex","kind":"id","value":"<UUID>"}`.
2. For each tab, run `herdr pane layout --pane <any pane in the tab>`. Each split has `direction` (`right` or `down`), `ratio` (the share of the first side), and `rect`.
3. Create the session from the first tab's top-left pane: `rex new <workspace> --window <tab> --json --cwd <dir>`. For an agent pane, append `--keep-open -- codex resume <UUID>` or `--keep-open -- claude --resume <UUID>`. Save `.session_id` and `.initial_windows[0].block_ids[0]`.
4. Open each further tab with `rex window new -s <session> <tab> --focus=false --json --cwd <dir>`, adding the agent command the same way.
5. Rebuild each tab's splits from the outermost inward. Split the block that holds the first side's top-left pane: `rex split -s <session> -b <block> --split=right --ratio=<percent> --focus=false --json --cwd <dir>`. Use `--split=below` for Herdr's `down`. `--ratio` is the new pane's share, `round((1 - ratio) * 100)`. Save `.block_ids[0]` for the splits inside the new pane.
6. If Herdr has no Codex conversation ID, take the thread name from the pane's terminal title (`<thread> | <project>`). Find its `id` in `~/.codex/session_index.jsonl` (a later line for the same `id` is a rename), and confirm that the first line of `~/.codex/sessions/**/rollout-*-<id>.jsonl` has the pane's directory as `payload.cwd`. If several match, use the most recently updated.

## Check the result

- Compare the layout: `herdr pane layout --pane <pane>` against `rex session inspect <session> --json`.
- Read each agent pane with `rex capture -b <block> --trim`. It should show the resumed conversation, not a conversation picker or a login screen.
- Herdr and Rex now show the same conversations. A turn already running continues in the original terminal, so type into each conversation from one side only.

## Rename tabs

Rex tabs take their names from Herdr. To keep the names in both, rename in Herdr with `herdr tab rename <tab_id> <name>` and reopen with `scripts/sync-to-rex.sh --replace`. To rename only in Rex, use `rex window rename <window> <name>`.

## Finish the move

After checking the result, close the Herdr workspace with `herdr workspace close <workspace_id>`. This ends the programs running in it, so do it only when asked.

## Troubleshooting

| Message or symptom | What to do |
|---|---|
| `a destination named "<name>" exists; select a different --name` | Pass `--name`, or close the old Rex session with `rex kill <session>` (its programs end). |
| `pane <id>: local directory unavailable: <dir>` | The directory does not exist on this Mac. For a workspace on another machine, use `--machine` and `--rex-server`. |
| `<pane>: starting a new <agent> conversation (no session ID found)` | No conversation matched. Find the ID and reopen that pane with `--pane` and `--resume-id`. |
| `<n> Codex conversations are named "<thread>" in <dir>; resuming the most recently updated` | Check that the pane shows the intended conversation; if not, reopen it with `--resume-id`. |
| A Codex pane shows the login screen | Codex is not signed in on that machine. Run `codex login` there, then reopen the pane. |
| `partial destination <id> remains; inspect it before retrying` | Inspect it with `rex session inspect <id>` (or `herdr workspace get <id>`), close it, and retry. |
| `could not lock destination "<name>" for transfer` | Another transfer to the same name is running. Wait for it to finish. |

## Reference

### How agents are resumed

Codex and Claude Code are supported. herdr-drover starts `codex resume <UUID>` or `claude --resume <UUID>` from the conversation ID that Herdr recorded, or from a record that Rex trusts for resuming. When Herdr has no Codex ID, it matches the terminal title and directory against this Mac's `$CODEX_HOME` (`~/.codex` by default), as in step 6 of [Reopen a workspace by hand](#reopen-a-workspace-by-hand). If nothing matches, the agent starts a new conversation rather than stopping at a picker. Agents start in the normal mode that asks for approval; launch options from the original pane, such as flags that skip approval prompts, are not carried over.

### What carries over

- Tab names, the panes in each tab, and working directories. From Herdr to Rex, the split direction, nesting, and ratio are reproduced. Floating panes and scrollback are not transferred.
- A pane that ran an editor or a development server gets a new shell in its working directory. Unsent prompt text is not sent again.
- A `CODEX_HOME` or `CLAUDE_CONFIG_DIR` that Rex recorded for resuming is passed to the agent's Herdr pane. From Herdr to Rex, the destination's default profile is used.
- Concurrent transfers take a local lock per destination machine and name in `$XDG_STATE_HOME/herdr-drover` (`~/.local/state/herdr-drover` by default).

## License

Friend License (MIT-equivalent). See [LICENSE](LICENSE).
