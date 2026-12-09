# herdr-drover

![Herdr と Rex に同じ分割の blog タブが並び、herdr-rex to-rex で移した Rex 側のエージェントが codex resume と claude --resume で同じ会話を再開する図](docs/overview-ja.png)

[Herdr](https://herdr.dev/) のワークスペースを、分割とコーディングエージェントの会話ごと Rex のセッションとして開き直す。CLI のコマンド名は `herdr-rex`。逆方向は Rex のセッションから Herdr のワークスペースを作る。元のワークスペースは開いたままにする。既定では同じ Mac 上で転送し、[リモートマシン](#リモートマシンで開き直す)も指定できる。

## 使い方

Herdr と Rex を起動し、このリポジトリで `cargo install --path .` を実行する。Rex CLI は PATH、macOS の Rex.app の順に探す。別のバイナリを選ぶ場合は `REX_BIN` を指定する。

```sh
herdr-rex list herdr
herdr-rex to-rex w1 --dry-run
herdr-rex to-rex w1

herdr-rex list rex
herdr-rex to-herdr project --name project-review
```

成功すると転送先の ID が表示される。Rex ではサイドバー、Herdr ではワークスペース一覧から開ける。`--dry-run` は作成予定のタブ・ペイン・ディレクトリ・エージェントを JSON で表示する。同名の転送先がある場合は `--name` で新しい名前を指定する。

## Herdr TUI から Rex に移動する

dotfiles の Herdr TUI では、対象のワークスペースで **Ctrl+Q → Ctrl+X** を押すと Rex に移動できる。初回は転送先を作り、2回目からは同じ Rex セッションを前面に出す。Rex 側で名前を変えても追跡できる。セッションを閉じた後は、次に押したときに作り直す。

## リモートマシンで開き直す

`--machine` に Herdr の保存済み SSH マシン（`herdr machine list` のラベルまたは ID）、`--rex-server` に Rex のホスト（`rex hosts list` のラベルまたはアドレス）を渡す。各オプションは対応する側のコマンドだけを切り替えるため、両方を同じマシンに向けると、そのマシンの作業ディレクトリと会話のまま開き直せる。

```sh
herdr-rex --machine remote list herdr
herdr-rex --machine remote --rex-server remote to-rex w3 --dry-run
herdr-rex --machine remote --rex-server remote to-rex w3
```

作業ディレクトリは転送先のマシンで解決する。転送先がローカルのときだけ、作成前にこの Mac 上の存在を確かめる。リモートの転送先では、存在しないディレクトリは転送先の作成時に失敗する。`--machine` は `--herdr-session` と同時に使えない。`open-in-rex` はローカルの Herdr TUI と Rex.app を対象にするため、リモートには `to-rex` を使う。Codex の会話記録はこの Mac のものしか読まないため、`--machine` では Herdr が記録した会話 ID だけを使う。

## すべてのワークスペースをまとめて開き直す

`scripts/sync-to-rex.sh` は、この Mac の Herdr にあるワークスペースをすべて Rex に開き直す。リモートでは、Herdr の保存済みマシンのうち有効で、SSH の接続先が Rex のホストにもあるものを対象にする。マシン名はスクリプトに書かず、`herdr machine list --json` と `rex hosts list --json` の接続先を突き合わせて選ぶ。コピー先ごとに並列で実行する。

```sh
scripts/sync-to-rex.sh --dry-run            # 作成予定を確かめる
scripts/sync-to-rex.sh                      # Rex にないワークスペースだけ作る
scripts/sync-to-rex.sh --replace            # 同名の Rex セッションを閉じて作り直す
```

同名の Rex セッションがあるワークスペースは、既定ではスキップする。`--replace` はそのセッションを閉じ、中で動いているプログラムも終了させてから作り直す。各ワークスペースの結果を `local: created ...` のように 1 行ずつ表示し、失敗が 1 つでもあれば終了コード 1 を返す。`herdr`、`herdr-rex`、`jq` と Rex CLI（`REX_BIN`、PATH 上の `rex`、Rex.app の順）を使う。Rex のタブ名は Herdr のタブ名を引き継ぐため、名前は Herdr 側で整える。

## エージェントに頼むときのプロンプト

Claude Code や Codex に作業を頼むときは、次の文面をそのまま渡せる。エージェントは Herdr と Rex を操作できる端末で動かす。

すべてのワークスペースを開き直す:

```text
herdr-drover の scripts/sync-to-rex.sh で、Herdr のワークスペースをすべて Rex に開き直してください。
1. まず --dry-run を実行し、作成・スキップ・失敗の予定を報告してください。
2. 失敗がなければ、オプションなしで実行してください。--replace は既存の Rex セッションと中のプログラムを終了させるので、私が指示したときだけ使ってください。
3. 作成した各セッションで、分割の形が Herdr と同じか、エージェントのペインが会話の選択画面やログイン画面で止まっていないかを確認してください。
4. 番号や略語だけで中身が分からないタブ名があれば、そのタブで主に使っているリポジトリ名を候補として挙げてください。名前は Herdr 側で変えます。
マシン名はファイルやコマンドに書き込まず、herdr machine list と rex hosts list から選んでください。
```

1つのワークスペースを開き直す:

```text
herdr-rex で Herdr のワークスペース「<ワークスペース名>」を Rex に開き直してください。
先に to-rex --dry-run の計画（タブ、分割、作業ディレクトリ、再開する会話 ID）を見せてから作成してください。
作成後は、Rex の分割が Herdr と同じか、各エージェントが元の会話を再開しているかを画面で確認して報告してください。
```

エージェントは通常の承認ありモードで起動する。元のペインで使っていた起動オプション（承認確認を省くオプションなど）は引き継がない。

## エージェントを再開する

Codex と Claude Code に対応する。Herdr が記録した会話 ID、または Rex が信頼して再開対象に選んだレコードから、`codex resume <UUID>` または `claude --resume <UUID>` を起動する。Herdr が Codex の会話 ID を記録していない場合は、端末タイトルのスレッド名（`<スレッド名> | <プロジェクト>`）と作業ディレクトリを、この Mac の `$CODEX_HOME`（既定は `~/.codex`）にある `session_index.jsonl` と会話記録に照らして特定する。同じ名前とディレクトリの会話が複数あれば、最後に更新された会話を選んでその旨を表示する。特定できない場合は、選択画面ではなく新しい会話でエージェントを起動する。保存済みの会話にアクセスできるアカウントとプロファイルが必要になる。元の会話で実行中のターンは元の端末で続くため、同じ会話への入力は片側で行う。

1つのエージェントだけ開くには `--pane` にペインの完全な ID を渡す。会話 ID が分かっている場合は `--resume-id` で直接指定できる。名前付きの Herdr セッションを使う場合は `--herdr-session` を付ける。

```sh
herdr pane list --workspace w1
herdr-rex to-rex w1 --pane 'w1:p1' --name review
rex block ls -s project --short=false
herdr-rex to-herdr project --pane "$block_id" --resume-id "$conversation_id"
```

## 引き継ぐ範囲

- タブの名前、各タブのペイン数、作業ディレクトリを引き継ぐ。Herdr から Rex へは、`herdr pane layout` が示す分割の方向・入れ子・比率を再現する。Rex から Herdr へは、追加ペインを右に分割して配置する。フローティング表示とスクロールバックは転送対象外。
- エディタや開発サーバーが動いていたペインには、その作業ディレクトリで新しいシェルを開く。エージェントの再開には会話 ID を使い、元の起動オプションや入力中のプロンプトは再送しない。
- Rex が再開対象に記録した `CODEX_HOME` または `CLAUDE_CONFIG_DIR` は、そのエージェントの Herdr ペインへ渡す。Herdr から Rex へは転送先の標準プロファイルを使う。
- 途中で失敗した場合は作成済みの転送先 ID を表示する。その ID で状態を確認できる。同時実行時は転送先のマシンと名前ごとにローカルのロックを取る。

## 開発

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-targets
shellcheck -s sh scripts/sync-to-rex.sh tests/manager.sh
```

テストは `tests/manager.sh` を Herdr と Rex の代わりに置き、実際のセッションに触れずに転送とスクリプトの動作を確かめる。スクリプトのテストには `jq` が必要。

冒頭の図は `docs/overview.html` をヘッドレス Chrome で 1600×900、倍率 2 で撮った `docs/overview-ja.png`。英語版の `docs/overview-en.png` は URL に `?lang=en` を付けて撮る。

## ライセンス

Friend License (MIT-equivalent)。詳しくは [LICENSE](LICENSE) を参照。
