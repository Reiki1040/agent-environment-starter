# macOSで導入する

PCごとに1回だけ行う。終わったら [プロジェクトに入れる](../GUIDE.md#2-プロジェクトに入れる1回だけ) へ進む。

| 確認できていること | まだのこと |
|---|---|
| Apple SiliconのMac(M2)、macOS 26.6.2で、この構成が動く | 何も入っていないMacで、この手順を最初から通すこと。Intel Macでの確認 |

コマンドは、すべて**ターミナル**(macOS付属のものでよい)に、1つの枠ずつ貼り付けて実行する。結果が「正しい結果」と違ったら、先へ進まず [困ったとき](../TROUBLESHOOTING.md) を見る。

## 0. いま入っているものを見る

```sh
git --version; brew --version; gh --version; claude --version; codex --version; herdr --version
```

版が表示されたものは導入済みなので、その手順を飛ばす。`command not found` と表示されたもののうち、使うものだけを入れる。Claude CodeとCodexは片方だけでよく、herdrは任意。

## 1. 土台を入れる

**Git**(ない場合だけ)。画面の案内に従って操作し、終わるまで待つ。

```sh
xcode-select --install
```

**Homebrew**(ない場合だけ)。[公式ページ](https://brew.sh/ja/) に載っているコマンドを実行して入れ、最後に表示される `Next steps` のコマンドも実行する。

**GitHub CLI**。このリポジトリを取得するために使う。

```sh
brew install gh
```

**Gitの名前**。空の項目があれば、その項目だけを [設定する](../TROUBLESHOOTING.md#gitの名前)。設定しないと、コミットにPCの名前が残ることがある。

```sh
echo "名前: $(git config --global user.name)"; echo "メール: $(git config --global user.email)"
```

## 2. Claude CodeとCodexを入れる

使うものだけを入れる。以後の手順でも、使わないCLIのコマンドは飛ばす。[保護を確かめた版](../GUIDE.md#9-cliを更新したとき) を入れるため、下のコマンドでは版を指定している。

**Claude Code**([公式の手順](https://code.claude.com/docs/en/setup)) を入れる。

```sh
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.358
```

**Codex**([公式の手順](https://learn.chatgpt.com/docs/codex/cli)) を入れる。

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh -s -- --release 0.180.0
```

ターミナルを開き直し、次のコマンドで版を確かめる。

```sh
claude --version; codex --version
```

正しい結果：入れたCLIの行だけを見る。入れていないCLIは `command not found` でよい。

```text
2.1.358 (Claude Code)
codex-cli 0.180.0
```

Claude Codeは自動で更新されるので、後で版の数字が変わる。そのときは [CLIを更新したとき](../GUIDE.md#9-cliを更新したとき) に従う。

## 3. 契約のアカウントでログインする

**既にAPIキーでログインしているなら、この先へ進まず止める。** ひな形を入れると、Codexの保存済みAPIキーが消えることがある。

まず、追加の支払いが起きない契約の状態かどうかを [確かめる](../GUIDE.md#8-課金を防ぐ)。次に、使うCLIの今のログイン状態を確認する。1行目がClaude Code、2行目がCodex。

```sh
claude auth status
codex doctor | grep 'stored auth'
```

使うCLIが未ログインなら、次のコマンドでログインする。1つ目がClaude Code、2つ目がCodex。ブラウザーが開いたら、契約しているアカウントを選ぶ。

```sh
claude auth login --claudeai
```

```sh
codex login
```

次に、使うCLIの確認用コマンドをもう一度実行する。正しい結果：Claude Codeでは `"authMethod": "claude.ai"` が表示される。Codexでは `stored auth mode         chatgpt` が表示される。

## 4. このテンプレートを取得する

GitHubにログインし、`~/ray` に取得する。

```sh
gh auth login
```

```sh
gh repo clone Reiki1040/agent-environment-starter ~/ray
```

`already exists` と表示されたら、`~/ray` が既にある。消さずに、取得元、ブランチ、未コミットの変更を見る。表示されなければ、下の「版を確かめる」へ進む。

```sh
git -C ~/ray remote get-url origin && git -C ~/ray status -sb
```

1行目がこのリポジトリのURL(`Reiki1040/agent-environment-starter` を含む)で、3行目以降に何も出なければ、更新する。

```sh
git -C ~/ray fetch origin && git -C ~/ray switch main && git -C ~/ray pull --ff-only
```

- 別のリポジトリか、Gitのフォルダでなかった：`~/ray` には触れない。別の場所に取得し、以後の `~/ray` をその場所に読み替える。
- 3行目以降に変更が出た、または更新するコマンドが失敗した：消したり戻したりせず、止めて管理者に尋ねる。

**版を確かめる**

```sh
git -C ~/ray status -sb && git -C ~/ray log -1 --format='%h %cs %s' && ls ~/ray/template/AGENTS.md ~/ray/herdr/config.toml
```

正しい結果：1行目が `## main...origin/main` で、その下に変更が出ない。次の行の先頭にある短縮コミットID(英数字)が、GitHubに表示される最新のコミットIDの先頭部分と一致する。最後に、2つのファイル名が出る。

## 5. herdrを入れる(任意)

複数のAIを1つの画面で見るための道具。1つずつ使うなら要らず、後からでも入れられる。

```sh
brew install herdr
herdr --version
```

確認済みの版は0.9.5。違う版が表示されたら、[CLIを更新したとき](../GUIDE.md#9-cliを更新したとき) と同じようにする。

**起動する前に**設定ファイルを置く。置かないと、起動時に更新の確認で通信する。

```sh
ls ~/.config/herdr/config.toml
```

`No such file` と表示されたら、次のコマンドでコピーする。ファイルがあれば上書きせず、[原本](../../herdr/config.toml) と見比べ、同じ値にする。

```sh
mkdir -p ~/.config/herdr && cp -n ~/ray/herdr/config.toml ~/.config/herdr/config.toml
```

## 次に行うこと

いきなり大事なプロジェクトに入れず、まずは練習用のフォルダで [プロジェクトに入れる](../GUIDE.md#2-プロジェクトに入れる1回だけ) を試す。
