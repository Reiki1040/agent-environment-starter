# macOSで導入する

PCごとに1回だけ行う。終わったら [練習用のプロジェクトを作る](../GUIDE.md#2-新しいプロジェクトを作る1回だけ)。

| 確認できていること | まだのこと |
|---|---|
| Apple SiliconのMac(M2)、macOS 26.6.2で、この構成が動く | 何も入っていないMacで、この手順を最初から通すこと。Intel Macでの確認 |

コマンドは、すべて**ターミナル**(macOS付属のものでよい)に、1つの枠ずつ貼り付けて実行する。結果が「正しい結果」と違ったら、先へ進まず [困ったとき](../TROUBLESHOOTING.md) を見る。

## 0. いま入っているものを見る

```sh
git --version; claude --version; codex --version
```

版が表示されたものは導入済みなので、その手順を飛ばす。`command not found` と表示されたもののうち、使うものだけを入れる。Claude CodeとCodexは片方だけでよい。

## 1. Gitを用意する

**Git**(ない場合だけ)。画面の案内に従って操作し、終わるまで待つ。

```sh
xcode-select --install
```

**Gitの名前**。空の項目があれば、その項目だけを [設定する](../TROUBLESHOOTING.md#gitの名前)。設定しないと、コミットにPCの名前が残ることがある。

```sh
echo "名前: $(git config --global user.name)"; echo "メール: $(git config --global user.email)"
```

## 2. Claude CodeとCodexを入れる

使うものだけを入れる。以後の手順でも、使わないCLIのコマンドは飛ばす。[保護を確かめた版](../GUIDE.md#8-cliを更新したとき) を入れるため、下のコマンドでは版を指定している。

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

Claude Codeは自動で更新されるので、後で版の数字が変わる。そのときは [CLIを更新したとき](../GUIDE.md#8-cliを更新したとき) に従う。

## 3. 契約のアカウントでログインする

**既にAPIキーでログインしているなら、この先へ進まず止める。** ひな形を入れると、Codexの保存済みAPIキーが消えることがある。

まず、追加の支払いが起きない契約の状態かどうかを [確かめる](../GUIDE.md#7-課金を防ぐ)。次に、使うCLIの今のログイン状態を確認する。1行目がClaude Code、2行目がCodex。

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

`~/ray` に取得する。GitHubのアカウントやログインは要らない。

```sh
git clone https://github.com/Reiki1040/agent-environment-starter.git ~/ray && ls ~/ray/template/AGENTS.md
```

正しい結果：最後に、`AGENTS.md` で終わる場所が1行出る。

**`already exists` と出たら**、`~/ray` が既にある。消さずに、取得元と未コミットの変更を見る。

```sh
git -C ~/ray remote get-url origin && git -C ~/ray status -sb
```

- 1行目に `Reiki1040/agent-environment-starter` があり、3行目以降に何も出ない：取得済み。`git -C ~/ray switch main && git -C ~/ray pull --ff-only` で新しくする。
- 1行目が別のURLか、Gitのフォルダでなかった：`~/ray` には触れない。別の場所に取得し、以後の `~/ray` をその場所に読み替える。
- 3行目以降に変更が出た、または新しくするコマンドが失敗した：消したり戻したりせず、止めて管理者に尋ねる。

## 次に行うこと

いきなり大事なプロジェクトに入れず、まずは [練習用のプロジェクトを作る](../GUIDE.md#2-新しいプロジェクトを作る1回だけ)。複数のAIを1つの画面で見たくなったら、後から [herdr](../optional/herdr.md) を入れられる。
