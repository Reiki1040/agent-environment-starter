# herdrを使う(任意)

複数のAIを1つの画面で見るための道具。1つずつ使うなら要らず、後からでも入れられる。**使わないなら、この文書は読まなくてよい。**

保護を確かめた版は0.9.5(macOS)。違う版が表示されたら、[CLIを更新したとき](../GUIDE.md#8-cliを更新したとき) と同じようにする。

## 1. 入れる

### macOS

[Homebrew](https://brew.sh/ja/) を使う。なければ、公式ページに載っているコマンドを実行して入れ、最後に表示される `Next steps` のコマンドも実行する。

```sh
brew install herdr
herdr --version
```

### WSL2のUbuntu

**WSL2では、herdrのソケットの保護を確かめていない。使い捨てのフォルダでの検証だけに使う。**

確認済みの0.9.5を、公式の配布場所から取得する(Intel・AMDのPC用)。

```bash
T=$(mktemp -d) && cd "$T" &&
curl -fsSLO https://github.com/herdrdev/herdr/releases/download/v0.9.5/herdr-linux-x86_64 &&
echo "14d9e8bc8b4a9e0118d77c32266f76d461f09b40342eb23752960bd89f59929d  herdr-linux-x86_64" | sha256sum -c - && mkdir -p ~/.local/bin && install -m 755 herdr-linux-x86_64 ~/.local/bin/herdr
cd ~
```

`herdr-linux-x86_64: OK` と出れば正しい。`FAILED` なら入らないので、そこで止める。

## 2. 設定を置く

**起動する前に**置く。置かないと、起動時に更新の確認で通信する。

```sh
ls ~/.config/herdr/config.toml
```

`No such file` と表示されたら、次のコマンドでコピーする。ファイルがあれば上書きせず、[原本](../../herdr/config.toml) と見比べ、同じ値にする。

```sh
mkdir -p ~/.config/herdr && cp -n ~/ray/herdr/config.toml ~/.config/herdr/config.toml
```

## 3. 使っている間の条件

herdrは、ほかのプログラムからの操作を、ソケットという通信の窓口で受け付ける。ここに届くプログラムは、すべてのペイン(分割した画面の1つ1つ)を読み取り、操作できる。防いでいるのは両CLIの隔離なので、[いつもの条件](../GUIDE.md#4-使っている間の条件) に加えて、次をすべて守る。

| | 条件 | 守り方 |
|---|---|---|
| 1 | 隔離したCLIからソケットに接続させない | 両CLIの隔離で拒否される(macOS、確認済みの版) |
| 2 | ソケットのパスやフォルダへの権限を足さない | 運用 |
| 3 | [作業を始める前の確認](../GUIDE.md#3-作業を始める前の確認) が済んでいないCLIを、herdrの中で起動しない | 運用 |
| 4 | 機密を表示するペインを、同じherdrに置かない | 運用 |
| 5 | herdrの連携、プラグイン、AIにherdrを操作させるSkillを入れない | 運用 |

## 4. 操作

プロジェクトのフォルダで `herdr` を起動し、その中で `claude` か `codex` を起動する。操作するときは、`Ctrl+B` を押して離し、次のキーを押す。

| 操作 | 次のキー |
|---|---|
| プロジェクトを選ぶ | `W` → 矢印 → `Enter` |
| 左右に分割、上下に分割 | `V`、`-` |
| 新しいタブ、次のタブ | `C`、`N` |
| 画面を離れる(作業は続く) | `Q`。`herdr` で戻る |
| キーの一覧 | `?` |

herdrの画面を閉じてしまっても、AIは動き続けている。`herdr` で画面に戻る。

## 5. 外す

```sh
herdr server stop
```

herdrの中で動いているAIも終わる。次に、入れた方法に合わせてherdrを消す。

| 入れた方法 | コマンド |
|---|---|
| Homebrew(macOS) | `brew uninstall herdr` |
| このテンプレートのWSL2の手順 | `rm ~/.local/bin/herdr` |

設定、画面の配置、ログは `~/.config/herdr/` に残る。要らなければ、中を見てから消す。
