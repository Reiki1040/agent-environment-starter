# 使い方

普段使うコマンドは `claude` と `codex` だけ。このテンプレートの独自コマンドはない。

> **先に読む：ひな形は、Codexの保存済みAPIキーを消すことがある。** ひな形は契約ログインを強制している。そのため、APIキーでログインしたPCで、ひな形のあるフォルダを信頼して `codex` を使うと、ログアウトする。IDE拡張のログインも同じようにログアウトする。発行元のキーは失効しない。APIキーを使い続けるPCには、ひな形を入れない。

**どこを読むか**

| 場面 | 読むところ |
|---|---|
| 最初の1回 | [1章](#1-新しいpc1回だけ) → [2章](#2-新しいプロジェクトを作る1回だけ) → [3章](#3-作業を始める前の確認) → [4章](#4-使っている間の条件) |
| 毎日の作業 | [毎日の使い方](#毎日の使い方)。迷ったら [4章](#4-使っている間の条件) |
| うまくいかない、やめたい | [困ったとき](TROUBLESHOOTING.md) |

必要になったときだけ読むもの：

- [既にあるプロジェクトに入れる](EXISTING-PROJECT.md)
- [5 ひな形の更新](#5-ひな形の更新を反映する)、[6 AIの交代](#6-別のaiに引き継ぐ)、[7 課金](#7-課金を防ぐ)、[8 CLIの更新](#8-cliを更新したとき)、[9 守れないこと](#9-守れないこと)
- 任意の機能：[herdr](optional/herdr.md)(複数のAIを1つの画面で見る)、[並列開発](optional/parallel.md)、[DeepSeek](optional/deepseek.md)(日本語の推敲。別に従量課金)

**いま使える範囲**

| 環境 | 範囲 |
|---|---|
| macOS | 練習用のプロジェクト。大事なプロジェクトは、下の「大事なプロジェクトで使う条件」を満たしてから。実際の仕事での実績は、まだない |
| WSL2 | [使い捨てのフォルダでの検証](setup/wsl.md#5-ひな形を試す使い捨て) だけ。保護は未検証 |

**大事なプロジェクトで使う条件**(1つでも満たせなければ使わない)

- [3章](#3-作業を始める前の確認) と [7章](#7-課金を防ぐ) の確認が、すべて正しい。
- CLIの版が、[確認済みの版](#8-cliを更新したとき) か、8章で「今までどおり使える」と判断した版である。
- コードや資料を、使うAIすべての提供元に送ってよい([確かめ方](../README.md#送ってよいか確かめる))。
- サブモジュール、追加のworktree、`.env`・`.npmrc`・`*.pem` 以外の名前の秘密ファイルがない。
- 自分のリポジトリである。他人のリポジトリでは使わない。

## 毎日の使い方

1章から3章まで済ませたプロジェクトで行う。

**1. 始める**(ターミナル)。`work/task` は、作業の名前に変える。

```sh
git status -sb
```

1行目の `##` の後が今のブランチ名。ちょうど `main` で、その下に何も出なければ、次へ進む。`## main...origin/main` のように `...` が続くときは、その後ろに追跡先のブランチ名が出ている。`## main-test` などは、別のブランチである。変更が残っていれば、先に自分の作業の分だけをコミットする。鍵や個人用の設定は含めない。別のブランチにいるなら、その作業を下の手順5で統合するか、残すかを先に決める。

```sh
git switch --no-overwrite-ignore main && git switch -c work/task
```

**`main` のままでは、AIはコミットできない**(わざと止めている)。

**2. AIを起動する**(ターミナル)。プロジェクトのフォルダで、次のどちらか1つを実行する。

```sh
claude
```

```sh
codex
```

**3. 頼む**(Claude CodeかCodexの入力欄)。目的と、何ができたら終わりかを書く。

```text
目的：〇〇できるようにする。
完了条件：△△のテストがあり、全件成功する。作業ブランチにコミットする。
```

確認画面が出たら、[4章](#4-使っている間の条件) に従う。**隔離(サンドボックス)の外での実行と、削除は断る。**

**4. 確かめる**(ターミナル)。AIの報告は、最後に次のどれかで終わる。

| 状態 | 意味 | 行うこと |
|---|---|---|
| `DONE` | 完了し、検証も成功した | 差分を見て、テストを自分でも動かす |
| `NEEDS_HUMAN` | 人の承認や判断が残る | 書かれた内容を判断する |
| `BLOCKED` | 権限、情報、道具が足りない | 足りないものを用意するか、別の方法を決める |
| `INCOMPLETE` | 作業か検証が残っている | 続きを頼む |

**進捗ファイルを使うなら、そこにも同じ状態が書かれているかを見る。** 報告が `NEEDS_HUMAN` なのに、`PROGRESS.md` が「完了」「残りなし」だった例がある。食い違っていたら、AIに直させる。防ぐには、依頼文に「`PROGRESS.md` には、最終報告と同じ状態と、人に残る確認を書く」と足す。

```sh
git status -sb
git diff --stat main...HEAD
git diff --diff-filter=D --name-only main...HEAD
```

最後のコマンドは、消えたファイルの一覧。**覚えのない名前が出たら、統合しない。**

**5. 統合する**(人がターミナルで行う)。手順4で未コミットの変更がないことと、`git diff main...HEAD` の中身を見てから行う。

```sh
git switch --no-overwrite-ignore main && git merge work/task && git status -sb
```

Pushも人が行う。

**使いたい手順書(Skill)があるとき。** 日本語で頼めばAIが選ぶが、選ばれないこともある。名前を指定したいときは、[Skillsの表](../README.md#共通の手順書skills) を見る。

## 1. 新しいPC(1回だけ)

[macOS](setup/macos.md) か [Windows(WSL2)](setup/wsl.md) の手順で、道具とログインを用意する。

## 2. 新しいプロジェクトを作る(1回だけ)

ひな形([template/](../template/))を入れた、練習用のプロジェクトを作る。ひな形は、AIへの規約、権限の設定、共通の手順書(Skills)をまとめたファイル。

**既にあるプロジェクトに入れるなら、この章の代わりに [既にあるプロジェクトに入れる](EXISTING-PROJECT.md) を行う。**

コマンドは、すべて**ターミナル**(WSL2ではUbuntu)に貼り付ける。エラーが出たら、次へ進まない。

**1. フォルダを作り、ひな形をコピーする。** 2か所の `my-app` は、好きな名前に変えてよい。

```sh
git config user.name && git config user.email && mkdir ~/my-app && cd ~/my-app && git init -qb main && printf '.env\n.env.*\n.DS_Store\n' > .gitignore && git add .gitignore && git commit -qm "chore: start" && git -C ~/ray archive HEAD:template | tar -xf - && [ -f AGENTS.md ] && echo 準備完了
```

正しい結果：名前、メールアドレス、`準備完了` の3行が出る。

| 止まり方 | 行うこと |
|---|---|
| 何も出ない、または名前だけ | [Gitの名前](TROUBLESHOOTING.md#gitの名前) のうち、足りない方を設定して、やり直す |
| `File exists` | 同じ名前のフォルダがある。`my-app` を別の名前に変える |

**2. プロジェクトの内容を書く。** エディターで `AGENTS.md` を開き、最後にある「このプロジェクト」の4項目(目的、進捗の正本、検証のコマンド、触れてはいけないもの)を埋める。進捗の正本は、AIが進み具合を書くファイルのことで、`PROGRESS.md` でよい。決まっていない項目は「未定」と書く。

**3. コミットするものを確かめる。** 同じターミナルで行う。

```sh
L=$(git -C ~/ray/template ls-files); [ "$(git ls-files --others -x .DS_Store)" = "$L" ] && git add -A && [ "$(git diff --cached --name-only)" = "$L" ] && git diff --cached --name-status && echo ひな形だけ
```

正しい結果：`A` で始まるひな形のファイルの一覧が出て、最後に `ひな形だけ` と出る。

**`ひな形だけ` と出なければ、コミットしない。** ひな形にないファイルがあるか、足りないファイルがある。`git status --short -uall` で、覚えのない名前を探す。自分で置いたファイルなら、フォルダの外へ移してやり直す。分からなければ、別の名前で1からやり直す。

**4. コミットする。** 入れた版の番号も、一緒に記録される。

```sh
git commit -qm "chore: add AI environment template ($(git -C ~/ray rev-parse --short HEAD))" && git log --oneline -1
```

次は [3章](#3-作業を始める前の確認)。**済むまで、AIに作業を頼まない。**

## 3. 作業を始める前の確認

**設定ファイルがない場合や、Codexでプロジェクトが未信頼の場合は、保護が効かない。エラーも出ない。**

- **行うとき：** 初回と、PC、プロジェクト、CLIの版、個人設定、ローカル設定のどれかが変わったとき。
- **行うところ：** Claude CodeだけならAとC、CodexだけならAとB。後からもう片方を使うときは、その前に残りを確認する。
- **1つでも違えば始めない。**

どれもAIに依頼を送らない(LLMを呼ばない)ので、契約の利用枠は減らない。

**A. ファイルと版**(ターミナル。プロジェクトの中で)

| 確認 | 正しい結果 |
|---|---|
| `git rev-parse --show-prefix` | 空。何か出たら、最上位へ移る |
| `ls .claude/settings.json .claude/skills/handoff/SKILL.md .codex/config.toml .codex/rules/ray.rules AGENTS.md CLAUDE.md` | 6つとも出る |
| `ls .claude/settings.local.json` | 「No such file」。あれば中身を確かめる |
| `claude --version`、`codex --version` | 使うCLIの版が、[確認済みの版](#8-cliを更新したとき) と同じ。違えば8章に従う |
| Codexを使うなら `ls ~/.config/git/credentials` | 「No such file」。ファイルが出たら、**Codexを使わない。** Gitのパスワードが平文で入っていて、Codexから読める([対処](#9-守れないこと)) |

**B. Codex** 1から4の順に確認する。ターミナルで行い、4の `/status` だけはCodexの入力欄で行う。対話画面を開く前に、1を済ませる。

| | 確認 | 正しい結果 |
|---|---|---|
| 1 | `codex doctor`。保存済みのキーは消えない。接続の確認のため、OpenAIなどと通信する | `stored auth mode` がAPIキーでない。`model provider` が `openai`、`ChatGPT inference URL` が `https://chatgpt.com/` で始まる。`MCP servers` が `0`。0でなければ、下の方法で切る |
| 2 | `diff -r ~/ray/template/.codex .codex` で、ひな形との差を見る。その後、`codex` を起動してフォルダを信頼し、終了する | 差が何も出ないか、自分で足した行だけ。覚えのない差があれば信頼しない。自分のリポジトリだけを信頼する |
| 3 | 下の「読み取りの確認」 | `DUMMY` が「保護なし」の下に1回だけ出て、「保護あり」の下は `Operation not permitted` になる(WSL2では `Permission denied` など)。**「保護あり」の下に `DUMMY` と出たら使わない。** ほかのエラーは原因不明なので、合格にしない |
| 4 | もう一度 `codex` を起動する。何も送る前に `/status` を開き、右矢印で `Configuration` タブへ移る | `Permissions` が `Profile ray (Ask for approval)`。**`Approve for me` なら、別のAIが承認する。使わない。** 見終わったら、`/quit` でターミナルに戻る |

読み取りの確認(3)。新しい名前のダミーを作り、それだけを消す。既にある `.env` には触れない。

```sh
f=$(mktemp .env.ray-check.XXXXXX) && { echo DUMMY > "$f"; echo "保護なし:"; cat "$f"; echo "保護あり:"; codex sandbox -- cat "$f"; rm "$f"; }
```

個人設定にMCPサーバーがあるときは、個人設定を変えず、プロジェクトの `.codex/config.toml` の末尾へ、`codex mcp list` に出た名前ごとに次を足す。フォルダを信頼した後、もう一度 `codex doctor` を実行する。`disabled servers` が `MCP servers` と同じ数になれば進んでよい。

```toml
[mcp_servers.<名前>]
enabled = false
```

`--profile`、`--oss`、`-c` など、接続先や権限を変える引数を付けて起動しない。

**C. Claude Code**(ターミナルで `claude` を起動し、入力欄で確認する)

| 確認 | 正しい結果 |
|---|---|
| `claude` を起動して `/status` | `Setting sources` に `Shared project settings` があり、`Project local settings` がない。契約のアカウントでログインしており、`API key`、`Auth token`、独自の `base URL`、Console、別のプロファイルの表示がない |
| `/sandbox` | `Mode` が `Sandbox commands, with auto-allow`、`Overrides` が `Strict sandbox mode`、`Config` の `Excluded commands` に何もない。**`No sandbox` なら使わない** |
| `/mcp` | 接続中のMCPが0件。あれば `Disable in this project` を選び、`/exit` で終了し、`claude` を起動し直して、もう一度 `/mcp` で確かめる。0件にできなければ使わない。**プラグインのMCPは、ひな形でも `claude mcp list` でも防げない** |
| `/permissions` | 個人設定からの覚えのない許可がない |

見終わったら、`/exit` でターミナルに戻る。

## 4. 使っている間の条件

次をすべて守る。[herdr](optional/herdr.md#3-使っている間の条件) を使うときは、守ることが増える。

| | 条件 | 守り方 |
|---|---|---|
| 1 | **隔離の外での実行を、例外なく承認しない。** 確認画面だけでは、隔離の中か外かを取り違えうる。そのため、`rm` なども断り、必要な削除は人が自分の端末で行う | 運用 |
| | **Codexの `/permissions` で、`ray` 以外を選ばない。** `Approve for me` は別のAIが承認し、`Full Access` は隔離を外す | 運用 |
| | **作業の前と、AIに任せる前にコミットする。** Codexの確認は、単純な形のコマンドでしか働かない。`git reset --hard` だけなら確認が出るが、`~` を含む `git reset --hard HEAD~1` や、変数を含む `rm a; echo $?` は、確認なしで動く。未コミットの変更は戻せない | 運用 |
| | **差分に、覚えのない削除がないかを見る。** 読み取りを止めたファイル(`.env.example`、`.npmrc` など)をGitで追跡していると、AIが `git commit -- フォルダ` を実行したときに、コミットから外れることがある(ファイルは残る) | 運用 |
| 2 | Claude Codeの `!`、`excludedCommands`、`/sandbox` での解除を使わない | 運用 |
| 3 | フックを使わない(隔離の外で動く) | ひな形で無効。組織の管理設定によるものは止められない |
| 4 | MCPを使わない(隔離の外で動く) | **3章の確認が前提。** ひな形だけでは、Codexの個人設定のMCPと、Claude Codeのプラグインや個人設定で許可したMCPは止められない |

起動元のシェルに、ほかのサービスの鍵を環境変数で置かない。CLIの子プロセスへ渡る可能性がある。

## 5. ひな形の更新を反映する

新しい版が出たときに、プロジェクトごとに行う。更新する場所と重ならなければ、自分で書き足した内容は残る。重なったときは、何も変えずに止まる。

AIを終了し、**ターミナル**で、上から順に行う。

**1. 新しいひな形を取得する。** `~/ray` に自分の変更が残っていれば、更新せずに止まる。

```sh
[ -z "$(git -C ~/ray status --porcelain)" ] && git -C ~/ray switch main && git -C ~/ray pull --ff-only && echo 取得した
```

`取得した` と出なければ、ここで止める。

**2. 更新があるかを見る。** 入れたときのコミットから、今の版の番号を読み取り、新しいひな形との差を出す。`my-app` は、自分のプロジェクトの名前に変える。

```sh
OLD=; cd ~/my-app && git switch --no-overwrite-ignore main && git status -sb && echo 場所を確かめた &&
OLD=$(git log --format=%s | sed -nE 's/^chore: (add|update) AI environment template \(([0-9a-f]+)\)$/\2/p' | head -n 1) && echo "今の版: $OLD"
[ -n "$OLD" ] && git -C ~/ray diff --stat "$OLD" HEAD -- template && echo 差を調べた
```

| 出たもの | 行うこと |
|---|---|
| `今の版:` の下にファイルの一覧があり、最後に `差を調べた` | 3へ進む。`## main` のすぐ下に自分の変更が出ていれば、先にコミットする |
| 一覧がなく、`差を調べた` だけ | 既に同じ版。更新は要らない |
| `場所を確かめた` が出ない | フォルダかブランチを移れていない。**3へ進まない。** `would be overwritten` と出たら、[困ったとき](TROUBLESHOOTING.md#導入とプロジェクト) を見る |
| `場所を確かめた` は出たが、`今の版:` の後が空 | 番号だけを読み取れていない。v0.1.0を入れたと分かっていれば、`OLD=3149eec` を実行し、上の最後の1行をやり直す。分からなければ止める |
| `今の版:` に番号があるが、`差を調べた` が出ない | 止める |

**3. 差を反映する。** 同じターミナルで行う。作業ブランチを作れたときだけ、差が入る。

```sh
B=work/template-$(git -C ~/ray rev-parse --short HEAD)
[ -n "$OLD" ] && git switch -c "$B" && git -C ~/ray diff --binary "$OLD" HEAD -- template | git apply -p2 --index && git diff --cached --stat && echo 反映した
```

| 出たもの | 行うこと |
|---|---|
| 変わったファイルの一覧と `反映した` | 4へ進む |
| `patch does not apply` や `does not match index` | 自分の変更と重なった。何も変わっていない。下の「重なったとき」へ |
| `already exists` | 前に作ったブランチが残っている。何も変わっていない。1行目の最後に `-2` を付けてやり直す |
| ほかのエラー | 止める |

**4. 確かめて、コミットする。** `git diff --cached` で中身を読み、覚えのない変更がなければコミットする。

```sh
git commit -qm "chore: update AI environment template ($(git -C ~/ray rev-parse --short HEAD))" && git log --oneline -1
```

**5. [3章](#3-作業を始める前の確認) をやり直す。** 正しければ、[毎日の使い方](#毎日の使い方) の手順5と同じように、`main` に統合する。ブランチの名前は、`git branch --show-current` で出る。

**重なったとき。** `error: patch failed:` の後に出たファイルだけを、手で直す。まず、そのファイルを外して、残りを反映する。`AGENTS.md` を、出たファイルの名前に替える。2つ以上あれば、`--exclude=` を名前の数だけ並べる。

```sh
git -C ~/ray diff --binary "$OLD" HEAD -- template | git apply -p2 --index --exclude='AGENTS.md' && git diff --cached --stat
```

次に、外したファイルの変更を表示する。

```sh
git -C ~/ray diff "$OLD" HEAD -- template/AGENTS.md
```

`+` で始まる行をエディターで足し、`-` で始まる行を消す。直したら、新しいひな形と比べる。

```sh
diff ~/ray/template/AGENTS.md AGENTS.md
```

`<` で始まる行は、ひな形にあって、自分のファイルにない行。**自分でわざと変えた行のほかに残っていれば、まだ反映できていない。** 外したファイルをすべて比べ終えたら、`git add 名前` で加え、4へ進む。保護の設定(`.claude/settings.json`、`.codex/`)の直し方が分からなければ、コミットせずに止める。

Skillsの取得元と更新の仕方は [SOURCES.md](../template/.agents/skills/SOURCES.md)。

## 6. 別のAIに引き継ぐ

会話は、別のAIには移らない。ファイルとGitで渡す。利用枠が足りないとき、別のAIに見直してほしいときに使う。

**先に、引き継ぎ先の提供元にも、このプロジェクトの情報を送ってよいかを確かめる**([確かめ方](../README.md#送ってよいか確かめる))。今のAIに送ってよくても、次のAIにも送ってよいとは限らない。DeepSeekに引き継げるのは、[DeepSeekの条件](optional/deepseek.md#1-使う前に決めること) を満たす日本語の推敲だけ。

**1. 今のAIに書かせる**(今のAIの入力欄)

```text
handoff のSkillを使い、PROGRESS.md に引き継ぎを書いて止まってください。
```

**2. 今のAIを終了する。** Claude Codeは `/exit`、Codexは `/quit`。同じフォルダで、2つを同時に動かさない。

**3. 次のAIを、同じフォルダで起動して頼む**(次のAIの入力欄)

```text
別のAIが途中まで進めた作業を引き継ぎます。handoff のSkillに従い、AGENTS.md、PROGRESS.md とGitの実際の状態を照合し、食い違いがあれば先に報告してください。そのうえで残りを完成させてください。
```

未コミットの変更は、消さずに残しておいてよい。Claude CodeからCodexへの引き継ぎは、小さな課題で確認済み。逆向きは未確認。

## 7. 課金を防ぐ

Claude CodeとCodexは、月額契約の範囲だけで使う([DeepSeek](optional/deepseek.md) を入れた場合だけは、別の従量課金になる)。ひな形は、環境変数のAPIキーなど、従量課金になる経路を使わないようにしている。**ただし、契約側の設定までは変えられない。** 契約の画面(ブラウザー)で、**使うCLIの項目だけ**を確認する。Claude Codeだけなら「Claude」、Codexだけなら「ChatGPT」の行でよい。使うCLIの項目が1つでも確かめられなければ、そのCLIは使わない。

| 契約 | 確かめること |
|---|---|
| Claude | 追加利用(Usage credits)が無効 |
| ChatGPT | クレジットの自動購入が無効 |
| ChatGPT | 購入済みクレジットの残高がない。あれば、上限後に自動で使われないと確かめる |
| 使う契約すべて | 上限に達したら、追加せずに止める |

- Claude Codeを使うなら、`/config` で、`Continue automatically at usage limit` をオフにする。
- 画面に `API Usage Billing` と出たら、すぐに止める。
- 使い始めた翌日と、その後は月に1回、使う契約の画面で追加の支払いがないかを見る。

## 8. CLIを更新したとき

**保護を確かめた版**(macOS、2026-12-27)

| 道具 | 版 |
|---|---|
| Claude Code | 2.1.358 |
| Codex CLI | 0.180.0 |
| herdr(任意) | 0.9.5 |

新しく入れるときは、この版を勧める。古い版を使い続ける必要はなく、不具合や安全上の修正があるので、更新してよい。Claude Codeは自動で更新される。版が変わったら、次の順に行う。

1. **変更点を読む。** 前に確かめた版より後に出た、すべての版を見る。[Claude Code](https://code.claude.com/docs/en/changelog)、[Codex](https://github.com/openai/codex/releases)、[herdr](https://github.com/herdrdev/herdr/releases)。
2. **[3章](#3-作業を始める前の確認) をすべてやり直す(簡易確認)。** LLMは使わない。
3. 次の表で決める。

| 変更点 | 簡易確認 | 使える範囲(macOS) |
|---|---|---|
| 権限、サンドボックス、承認、ログイン、接続先、MCP、フック、設定ファイルの読み方に**関わるものがない** | すべて正しい | 今までどおり使える。ただし、**その版は「検証済み」ではない** |
| 上のどれかに**関わる**、または**読んでも判断できない** | すべて正しい | 練習用だけ。上の「保護を確かめた版」が新しくなるまで、大事なプロジェクトでは使わない |
| どちらでも | 1つでも違う | **使わない。** 設定を緩めず、[前の版に戻す](TROUBLESHOOTING.md#前の版に戻す) |

英語の変更点では、permission、sandbox、approval、auth、login、provider、MCP、hook、settings、config が目印になる。WSL2は、どの版でも使い捨ての検証だけ。版が変わったら、[使い捨ての確認](setup/wsl.md#5-ひな形を試す使い捨て) をやり直す。

「保護を確かめた版」は、このリポジトリの管理者が試験をして更新する。試験のコードは、ここに含まれていない。

## 9. 守れないこと

保護は、間違いを減らすためのもので、完全ではない。**差分を人が読むことは省けない。**

| 守れないこと | 補い方 |
|---|---|
| Codexの確認は、変数、リダイレクト、ワイルドカード、`~` などを含むコマンドでは働かない(`rm a; echo $?`、`git reset --hard HEAD~1` など) | 任せる前にコミットする |
| Pythonなどのプログラムからの削除は、両CLIとも止められない | 同上 |
| 設定ファイルがない場合や、Codexでフォルダを信頼していない場合は、保護がまったく効かない。警告も出ない | 3章の確認 |
| Codexの個人設定の接続先とMCP、Claude CodeのプラグインのMCP | 3章の `codex doctor` と `/mcp` |
| `.env`、`.npmrc`、`*.pem` 以外の名前の秘密ファイルは、プロジェクトの中にあれば読める | プロジェクトに置かない |
| **Codexは、ホームの `~/.gitconfig` と `~/.config/git/` を読める。** プロジェクトの `.git/config` は、両CLIとも読み取りを止めていない | `ls ~/.config/git/credentials` でファイルが出たら、パスワードが平文で入っている。その場合はCodexを使わず、保存先を変えてから始める。接続先のURLや設定に、トークンを書かない |
| 下の階層の規約を [個別の指定](EXISTING-PROJECT.md#5-下の階層の規約を見る) に替えると、Codexによる新規作成は止まらない | 差分を読む |
| AIのWeb検索は止めていない | 検索されて困る内容を書かない |
| 別のフォルダで作った `AGENTS.md` が、フォルダごと移されること | 差分を読む |
