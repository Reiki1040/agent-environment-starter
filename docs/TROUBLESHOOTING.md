# 困ったとき・元に戻す

症状の表から探す。**直らないときに、保護の設定を消したり緩めたりしない。** 作業をそこで止め、表示された文を控えて、リポジトリの管理者に尋ねる。控えた内容には、メールアドレスや鍵を含めない。

## すぐに止める場合

| 見えたもの | 意味 | 行うこと |
|---|---|---|
| 読み取りの確認で、「保護あり」の下に `DUMMY` と出た | 保護が働いていない | AIを終了し、[信頼と設定](GUIDE.md#3-作業を始める前の確認) を見直す |
| Codexの `/status` で `Approve for me` | 別のAIが人の代わりに承認する | 終了し、`.codex/config.toml` がひな形どおりかを、[3章B](GUIDE.md#3-作業を始める前の確認) の2の方法で見る |
| Claude Codeの `/sandbox` で `No sandbox` | 隔離が無効 | 終了し、`.claude/settings.json` を見る |
| `API Usage Billing` | 従量課金になっている | 終了し、[課金](GUIDE.md#7-課金を防ぐ) を確かめる |
| 頼んでいないファイルが消えた、または変わった | 作業の範囲を超えた可能性がある | 統合しない。`git status` と `git diff` を控える |

## 導入とプロジェクト

| 症状 | 原因と対処 |
|---|---|
| `command not found: claude`(`codex` も) | ターミナルを開き直す。直らなければ `ls ~/.local/bin` で名前があるか確かめる。あれば、下の「PATHを足す」を行う |
| `git clone` で `Username for` と聞かれる、または `Repository not found` | URLが違う可能性がある。公開のリポジトリなので、ログインは要らない。何も入力せず `Ctrl+C` で止め、`Reiki1040/agent-environment-starter` のつづりを確かめる |
| `Please tell me who you are`、または名前が出ない | 下の [Gitの名前](#gitの名前) を設定する |
| AIのコミットが `couldn't set 'refs/heads/main'` で失敗する | `git branch --show-current` が `main` なら、`main` への直接のコミットを止める保護。`git switch -c work/task` で作業ブランチに移る。ほかのブランチなら原因は別なので、出た文を控えて止める |
| `git switch` が `would be overwritten` で止まる | Gitで管理していないファイルを、上書きしないように止めている。何も変わっていない。出た名前のファイルを、プロジェクトの外の新しいフォルダへ移してから、やり直す |
| 既にあるプロジェクトにコピーした後、6つのファイルがそろわない | `失敗:` と出ていれば、そこで止める。出ていなければ、元からあったファイルやフォルダが残っている。[設定を合わせる手順](EXISTING-PROJECT.md#4-既にあった設定を合わせる2で名前が出た場合だけ) を行う |

**PATHを足す**(macOS)

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zprofile
```

**PATHを足す**(WSL2のUbuntu)

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile
```

### Gitの名前

Gitのコミットには、名前とメールアドレスが残る。片方だけが未設定なら、その行だけを実行する。GitHubを使っているなら、Settings → Emails に出ている `noreply` のアドレスにすると、実際のメールアドレスが履歴に残らない。使っていなければ、履歴に残ってもよいアドレスを書く。`--global` は、このPCのすべてのプロジェクトに適用される。1つのプロジェクトだけに設定するなら、そのプロジェクトの中で `--global` を外して行う。

```sh
git config --global user.name "表示する名前"
git config --global user.email "メールアドレス"
```

## AIの動作

| 症状 | 原因と対処 |
|---|---|
| Codexが `AGENTS.md` や `.codex/` の設定に従わない | フォルダを信頼していない可能性がある。Codexを起動し直し、フォルダを信頼してから、[3章B](GUIDE.md#3-作業を始める前の確認) をやり直す |
| Codexがログアウトした | APIキーでログインしていたなら、ひな形による動作。ひな形は契約のログインだけを使う。契約で使うなら、`codex login` でログインし直す |
| Codexが下の階層の `AGENTS.md` を読めない | [下の階層の規約を見る](EXISTING-PROJECT.md#5-下の階層の規約を見る) の書き換えを行う |
| Codexが `glob` に関するエラーで起動しない | `.codex/config.toml` を書き換えた可能性がある。ひな形と `diff` で比べる |
| `git push`、`npm install` などが失敗する | AIが実行するコマンドの外部通信は、Pushも含めて、隔離で止めている。AIの提供元との通信とWeb検索は別の経路で、この隔離では止まらない(Web検索は、`deepseek` の専用設定でだけ切っている)。必要なコマンドは、人が自分のターミナルで行う。そこでも失敗するなら、保護ではなく、認証やネットワークなど別の原因を調べる |
| AIがホームの中の `nvm` や `pyenv` を使えない | Codexのコマンドは、ホームの中では、開いているプロジェクトとGitの設定(`~/.gitconfig`、`~/.config/git/`)しか読めない。テストは人が動かす |
| MCPが残っている(Claude Codeの `/mcp` が0件でない、`codex doctor` の `MCP servers` が0でなく、`disabled servers` とも同じ数でない) | **切れるまで、AIに作業を頼まない。** MCPは隔離の外で動く。[3章](GUIDE.md#3-作業を始める前の確認) の方法で、このプロジェクトだけ切る。切れなければ、そのCLIを使わない |
| 利用上限に達した | 追加で買わず、利用上限が解除されるのを待つ。急ぐなら [別のAIに引き継ぐ](GUIDE.md#6-別のaiに引き継ぐ) |
| Codexの画面を閉じると、作業も止まる | ひな形が、Codexの常駐サーバー(画面を閉じても動き続けるプログラム)を自動で起動しないため。下の [Codexの常駐サーバー](#codexの常駐サーバー) を見る |

### Codexの常駐サーバー

Codexは、そのままでは、画面を開くと常駐サーバーと更新を確認するプロセスを起動し、画面を閉じても残す。確認した版(macOS、0.180.0)では、合わせて約150〜180MBのメモリと、370MBのディスクを使った。ひな形は、この自動起動を止める(`.codex/config.toml` の `daemon_auto_start = false`)。

- **使えなくなること：** 画面を閉じても続く作業など、常駐サーバーに頼る機能は、自動では使えない。長い作業の間は、画面を開いたままにする。
- **変わらないこと：** 画面での作業と、`codex resume --last` による会話の再開。
- **止まらないもの：** ひな形のないフォルダで開いたCodexの分と、既に動いている常駐サーバー。

既に動いている常駐サーバーを止めたいときは、ほかのプロジェクトでCodexの作業が動いていないかを確かめてから、次を実行する。更新を確認するプロセスは、このコマンドでは止まらない。

```sh
codex app-server daemon stop
```

## Windows(WSL2)

公式の資料に基づくもので、実機では試していない。

| 症状 | 原因と対処 |
|---|---|
| `wsl --install` で説明だけが出る | WSLは導入済み。PowerShellで `wsl --list --online` を実行して名前を確認し、`wsl --install -d Ubuntu-22.04` を実行する |
| 導入が `0.0%` で止まる | PowerShellで `wsl --install --web-download -d Ubuntu-22.04` を実行する |
| 仮想化や `Virtual Machine Platform` のエラー | [Microsoftの対処](https://learn.microsoft.com/ja-jp/windows/wsl/troubleshooting) に従う。PCの設定(BIOS)の変更が必要になることがある |
| `Sandboxing requires WSL2`、`Exec format error` | WSL1になっている。[控えを作ってから変換する](setup/wsl.md#0-どこから始めるか) |
| Claude Codeの `/sandbox` に `Dependencies` だけが出る | 何が足りないかが示される。`sudo apt install bubblewrap socat` を実行した後、Claude Codeを起動し直す |
| `bwrap` があるのに、`setting up uid map: Permission denied` などと出る | Ubuntu 24.04以降のAppArmorの制限による。`bwrap` だけを許す方法は、[Claude Codeの手順](https://code.claude.com/docs/en/sandbox-troubleshooting#apparmor-restriction-stops-bubblewrap) と [Codexの手順](https://learn.chatgpt.com/docs/sandboxing) にある。PC全体の制限は外さない。22.04では通常不要 |
| `command -v claude` が `/mnt/` で始まる | Windows版が見えている。Ubuntuの中に入れ直す |
| Claude Codeのログイン時に、ブラウザーが開かない、または `localhost` のエラーになる | `c` を押してURLをコピーし、Windowsのブラウザーで開く。表示された文字列をUbuntuの `Paste code here` に貼る。貼れなければ、右クリックで貼り付けるか、`Shift+Insert` を押す |
| Codexのログインが戻ってこない | ChatGPTのセキュリティ設定でデバイスコードでのログインを有効にしてから、`codex login --device-auth` を実行する |
| 動作が遅い、またはリンクが壊れる | プロジェクトが `/mnt/c/` などのWindows側のドライブにある。Ubuntuのホームの下にcloneし直す |

## 前の版に戻す

更新後の確認に失敗したときに使う。失敗したCLIだけを、版を指定して入れ直す(macOSかUbuntuのターミナル)。1つ目がClaude Code、2つ目がCodex。

```sh
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.358
```

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh -s -- --release 0.180.0
```

`claude --version` と `codex --version` で版を確かめ、[3章](GUIDE.md#3-作業を始める前の確認) をやり直す。Claude Codeは、その後また自動で更新される。直るまでの間だけ自動更新を止めるなら、`DISABLE_AUTOUPDATER=1 claude` で起動する。npmやHomebrewで入れたものは、その道具で戻す。

## 元に戻す

必要なところまで行えばよい。**消す前に、残したい作業がないかを見る。**

### 1. プロジェクトから外す

**1. 候補を出す。** プロジェクトの中で行う(ターミナル)。

```sh
git switch --no-overwrite-ignore main && git status -sb && git log --format='%h %s' | grep -E '^[0-9a-f]+ chore: (add|update) AI environment template \([0-9a-f]+\)$'
```

変更が残っていれば、先に自分の作業の分だけをコミットする。`??` で出た個人用の設定や履歴は、コミットせずに残してよい。

候補は、新しい順に出る。**いちばん下だけが `add` で、その上がすべて `update` のときだけ、先へ進む。** `add` がない、2つ以上ある、エラーが出た、または自分で文を変えて入れた覚えがあるなら、止めて管理者に尋ねる。

**2. 中身を確かめる。** 括弧の中に、出た行の先頭の番号を、上から順にすべて、空白で区切って書く(`add` だけなら1つ)。

```sh
C=(def5678 abc1234)
git show --name-status --format='%n== %h %s' "${C[@]}"
```

- **ひな形と関係のない名前や、覚えのない変更があれば、止める。**
- 行の先頭が `D` の名前(`AGENTS.override.md` など)は、次の操作で元に戻る。今も同じ名前のファイルがあれば上書きされるので、先にプロジェクトの外へ移す。

**3. 打ち消す。** 2で確かめた番号だけを、同じ画面で打ち消す。履歴は残る。

```sh
git switch -c work/remove-template && git revert --no-edit "${C[@]}" && echo 打ち消した
```

- `打ち消した` と出た：下の「確かめて、統合する」へ進む。
- `CONFLICT` と出た：ひな形のファイルを、後から書き換えている。`git revert --abort` で戻し、「手で外す」を行う。
- ほかのエラー：止める。

**手で外す**(`CONFLICT` と出た場合だけ)。同じ画面で、2で確かめたコミットが足したファイルのうち、**ほかのコミットで一度も変えていないものだけ**を一覧にする。

```sh
L=$(git show --diff-filter=A --name-only --format= "${C[@]}" | grep -vxE 'AGENTS.md|CLAUDE.md' | while read -r f; do
  [ -n "$(git ls-files -- "$f")" ] && [ -z "$(git log --format=%h -- "$f" | grep -vxF "$(printf '%s\n' "${C[@]}")")" ] && echo "$f"
done); echo "$L"
```

自分で足したファイルがないことを確かめてから、一覧のファイルだけを消す。**Skillのフォルダごと消さない。** 後から足した自分のファイルも消えるため。

```sh
echo "$L" | git rm -q --pathspec-from-file=- && git status -s
```

一覧に出なかったものは、消さずに、エディターで直す。

| 残ったファイル | 行うこと |
|---|---|
| ひな形より前からあったもの | ひな形から足した行だけを外す |
| 導入の後に、自分で変えたもの | 残したい内容がなければ、`git rm 名前` で1つずつ消す |
| 判断できないもの | 残す |

導入のときに外した `AGENTS.override.md` などが要るなら、`add` の番号を使い、`git restore --source=abc1234^ 名前` で戻す。今も同じ名前のファイルがあれば上書きされるので、先にプロジェクトの外へ移す。終わったら、変えたファイルだけをコミットする。

**確かめて、統合する。** 打ち消したコミットの全体を、`main` と比べる。

```sh
git diff --name-status main...HEAD
git diff main...HEAD
```

- 行の先頭が `D` のものは、消えたファイル。**自分で足した規約、設定、Skill、作業のファイルがあれば、統合しない。**
- 導入の前からあったファイルは、元の内容に戻っている。後から自分で足した行があれば、残っている。
- `AGENTS.md` が `D` で、そこに書いた自分の規約を残したいなら、次で戻してコミットする。

  ```sh
  git restore --source=main AGENTS.md CLAUDE.md && git add AGENTS.md CLAUDE.md && git commit -m "docs: keep my rules"
  ```

**判断できなければ、統合しない。** `main` には、まだ何も起きていない。

**外すと、保護もなくなる。** その後、そのフォルダでAIを使うと、個人設定だけで動く。

### 2. herdrを外す

[herdrの文書の5](optional/herdr.md#5-外す) を見る。

### 3. CLIを外す

ほかのプロジェクトでも使っているなら、CLIを外さない。入れた方法によって、消し方が違う。まず、どこに入ったかを見る。入れていないCLIの分は、エラーが出てよい。

```sh
ls -l "$(command -v claude)" "$(command -v codex)"
```

| 場所(矢印の先) | 消し方 |
|---|---|
| `~/.local/share/claude/` | `rm ~/.local/bin/claude` と `rm -r ~/.local/share/claude` を実行する([公式](https://code.claude.com/docs/en/setup#uninstall-claude-code)) |
| `~/.codex/packages/standalone/` | 先に `codex logout` を実行する。次に、`rm ~/.local/bin/codex` と `rm -r ~/.codex/packages/standalone` を実行する。公式の削除手順は見つからず、導入スクリプトが置く場所をもとに書いた |
| `node_modules/@openai/codex` | `npm uninstall -g @openai/codex` |
| `Caskroom`、`Cellar` | `brew uninstall` に `brew list` で表示された名前を付ける |

設定、ログイン、会話の履歴は、`~/.claude/`、`~/.claude.json`、`~/.codex/` に残る。**消すと、ほかのプロジェクトの設定と履歴も失う。** 入れ直すつもりなら残す。

### 4. WSL2を外す

**`wsl --unregister` は、Ubuntuの中のファイルをすべて消し、元に戻せない。** ほかの用途で使っていれば、この操作を行わない。必要なものはWindows側に写し、Pushしていないコミットがないかを確かめてから、[Microsoftの説明](https://learn.microsoft.com/ja-jp/windows/wsl/basic-commands) に従う。

「元に戻す」の章では、1の「プロジェクトから外す」だけを、使い捨てのフォルダで試した。2から4の手順は、公式の資料とファイルの配置をもとに書いたもので、実行していない。
