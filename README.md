# herdr-drover

![A Herdr tab and a Rex tab with the same splits. After herdr-drover to-rex, the Rex agent panes resume the same conversations with codex resume and claude --resume.](docs/overview-en.png)

herdr-drover reopens [Herdr](https://herdr.dev/) workspaces as Rex sessions, keeping their split layout and coding-agent conversations. It also works the other way, creating a Herdr workspace from a Rex session. The original stays open. Transfers run on this Mac by default, and [remote machines](#remote-machines) are supported.

## Usage

Start Herdr and Rex, then give Claude Code or Codex the prompt below. The agent reads this repository and uses whatever method works in its environment. Run the agent in a terminal that can control Herdr and Rex.

```text
Using https://github.com/nwiizo/herdr-drover as a reference, reopen my Herdr workspaces in Rex with their splits and agent conversations.
```

For a single workspace, name it:

```text
Using https://github.com/nwiizo/herdr-drover as a reference, reopen the Herdr workspace "<workspace name>" in Rex.
```

Agents reopened in Rex start in the normal mode that asks for approval. Launch options from the original pane, such as flags that skip approval prompts, are not carried over.

## Commands

Run `cargo install --path .` in this repository to install `herdr-drover`. It looks for the Rex CLI on PATH, then in Rex.app on macOS. Set `REX_BIN` to use another binary.

```sh
herdr-drover list herdr
herdr-drover to-rex w1 --dry-run
herdr-drover to-rex w1

herdr-drover list rex
herdr-drover to-herdr project --name project-review
```

A successful transfer prints the destination ID. Open it from the sidebar in Rex or the workspace list in Herdr. `--dry-run` prints the planned tabs, panes, directories, and agents as JSON. If a destination with the same name exists, choose another name with `--name`.

## Remote machines

Pass a saved Herdr SSH machine (a label or ID from `herdr machine list`) to `--machine`, and a Rex host (a label or address from `rex hosts list`) to `--rex-server`. Each option switches only the commands for its own side, so pointing both at the same machine reopens the workspace there with that machine's directories and conversations.

```sh
herdr-drover --machine remote list herdr
herdr-drover --machine remote --rex-server remote to-rex w3 --dry-run
herdr-drover --machine remote --rex-server remote to-rex w3
```

Working directories are resolved on the destination machine. Only a local destination has its directories checked on this Mac before anything is created; on a remote destination, a missing directory makes creation fail. `--machine` cannot be combined with `--herdr-session`. Codex records are read only from this Mac, so with `--machine` only the conversation IDs that Herdr recorded are used.

## Reopen every workspace

`scripts/sync-to-rex.sh` reopens every workspace in this Mac's Herdr as a Rex session. On remote machines, it covers each enabled saved Herdr machine whose SSH target is also a Rex host. The script contains no machine names; it matches the targets from `herdr machine list --json` against `rex hosts list --json`. Each destination runs in parallel.

```sh
scripts/sync-to-rex.sh --dry-run   # show what would be created
scripts/sync-to-rex.sh             # create only the workspaces missing from Rex
scripts/sync-to-rex.sh --replace   # close same-named Rex sessions and create them again
```

A workspace with the same name as an existing Rex session is skipped by default. `--replace` closes that session, ending the programs running in it, and then creates it again. The script prints one line per workspace, such as `local: created ...`, and exits with status 1 if any workspace failed. It needs `herdr`, `herdr-drover`, `jq`, and the Rex CLI (`REX_BIN`, `rex` on PATH, then Rex.app). Rex tabs take their names from Herdr, so rename tabs in Herdr.

## Resuming agents

Codex and Claude Code are supported. herdr-drover starts `codex resume <UUID>` or `claude --resume <UUID>` from the conversation ID that Herdr recorded, or from a record that Rex trusts for resuming. When Herdr has no Codex conversation ID, it matches the thread name in the terminal title (`<thread> | <project>`) and the working directory against `session_index.jsonl` and the session records in this Mac's `$CODEX_HOME` (`~/.codex` by default). If several conversations share that name and directory, it picks the most recently updated one and prints a note. If none matches, the agent starts a new conversation rather than stopping at a picker. The account and profile must have access to the saved conversation. A turn still running in the original conversation continues in the original terminal, so type into the conversation from one side only.

To open a single agent, pass its full pane ID with `--pane`. If you know the conversation ID, pass it with `--resume-id`. For a named Herdr session, add `--herdr-session`.

```sh
herdr pane list --workspace w1
herdr-drover to-rex w1 --pane 'w1:p1' --name review
rex block ls -s project --short=false
herdr-drover to-herdr project --pane "$block_id" --resume-id "$conversation_id"
```

## What carries over

- Tab names, the number of panes in each tab, and working directories. From Herdr to Rex, the split direction, nesting, and ratio reported by `herdr pane layout` are reproduced. From Rex to Herdr, additional panes are split to the right. Floating panes and scrollback are not transferred.
- A pane that ran an editor or a development server gets a new shell in its working directory. Agents resume by conversation ID; their original launch options and unsent prompt text are not sent again.
- A `CODEX_HOME` or `CLAUDE_CONFIG_DIR` that Rex recorded for resuming is passed to the agent's Herdr pane. From Herdr to Rex, the destination's default profile is used.
- If a transfer fails partway, the ID of the destination created so far is printed so you can inspect it. Concurrent transfers take a local lock per destination machine and name, kept in `$XDG_STATE_HOME/herdr-drover` (`~/.local/state/herdr-drover` by default).

## Development

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-targets
shellcheck -s sh scripts/sync-to-rex.sh tests/manager.sh
```

The tests put `tests/manager.sh` in place of Herdr and Rex, so they exercise transfers and the script without touching real sessions. The script tests need `jq`.

The overview image is `docs/overview.html` captured with headless Chrome at 1600×900 and a device scale factor of 2. Add `?lang=en` to the URL for `docs/overview-en.png`; without it, the page renders the Japanese `docs/overview-ja.png`.

## License

Friend License (MIT-equivalent). See [LICENSE](LICENSE).
