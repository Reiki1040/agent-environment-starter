# 使い方

普段使うコマンドは `claude`、`codex` と、任意の `herdr`、[`deepseek`](#11-deepseekを使う任意) だけ。このテンプレートの独自コマンドはない。

> **先に読む：ひな形は、Codexの保存済みAPIキーを消すことがある。** ひな形は契約ログインを強制している。そのため、APIキーでログインしたPCで、ひな形のあるフォルダを信頼して `codex` を使うと、ログアウトする。IDE拡張のログインも同じようにログアウトする。発行元のキーは失効しない。APIキーを使い続けるPCには、ひな形を入れない。

**どこを読むか**

| 場面 | 章 |
|---|---|
| 毎日の作業 | [毎日の使い方](#毎日の使い方) と [4章](#4-使っている間の条件) |
| 最初の1回 | [1章](#1-新しいpc1回だけ) → [2章](#2-プロジェクトに入れる1回だけ) → [3章](#3-作業を始める前の確認) |
| 必要なときだけ | [5 ひな形の更新](#5-ひな形の更新を反映する)、[6 並列](#6-並列で開発する必要なときだけ)、[7 AIの交代](#7-別のaiに引き継ぐ)、[8 課金](#8-課金を防ぐ)、[9 CLIの更新](#9-cliを更新したとき)、[10 できないこと](#10-守れないこと)、[11 DeepSeek](#11-deepseekを使う任意) |
| うまくいかない、やめたい | [困ったとき](TROUBLESHOOTING.md) |

**いま使える範囲**

| 環境 | 範囲 |
|---|---|
| macOS | 練習用のプロジェクト。大事なプロジェクトは、下の「大事なプロジェクトで使う条件」を満たしてから。実際の仕事での実績は、まだない |
| WSL2 | [使い捨てのフォルダでの検証](setup/wsl.md#6-ひな形を試す使い捨て) だけ。保護は未検証 |

**大事なプロジェクトで使う条件**(1つでも満たせなければ使わない)

- [3章](#3-作業を始める前の確認) と [8章](#8-課金を防ぐ) の確認が、すべて正しい。
- CLIの版が、[確認済みの版](#9-cliを更新したとき) か、9章で「今までどおり使える」と判断した版である。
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
git switch main && git switch -c work/task
```

**`main` のままでは、AIはコミットできない**(わざと止めている)。

**2. AIを起動する**(ターミナル)。プロジェクトのフォルダで、次のどちらか1つを実行する。`herdr` を使う場合は、先に `herdr` を起動し、その中で行う。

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
git switch main && git merge work/task && git status -sb
```

Pushも人が行う。

### Skills(作業の手順書)

**日本語で普通に頼めばよい。** 内容に合いそうな手順書(Skill)をAIが選ぶ。ただし、必ず選ばれるとは限らず、実際の動作もまだ十分に確かめていない。

| 頼みたいこと | 依頼の例 | 使われるSkill |
|---|---|---|
| 日本語の文書を書く、直す | 「この文書を自然な日本語に直して」 | `natural-japanese` |
| 不具合の原因を調べる | 「このエラーの原因を調べて直して」 | `diagnosing-bugs` |
| テストを先に書いて作る | 「この機能をTDDで作って」 | `tdd` |
| 質問に答えながら要件を固める | 「作る前に、質問して要件を深掘りして」 | `grilling` |
| 別のAIに引き継ぐ | 「引き継ぎを書いて止まって」 | `handoff` |

使いたいSkillが決まっているとき、選ばれなかったときは、「`tdd` のSkillを使って」のように名前を添える。`tdd` と `grilling` は、はっきり頼んだときだけ使う想定にしている。

**どのAIからも読めるが、使ってよい作業の範囲はAIごとに違う。** DeepSeekに頼むのは、[11章](#11-deepseekを使う任意) の条件を満たす日本語の推敲だけ。表のほかの作業は、Claude CodeかCodexに頼む。

## 1. 新しいPC(1回だけ)

[macOS](setup/macos.md) か [Windows(WSL2)](setup/wsl.md) の手順で、道具とログインを用意する。

## 2. プロジェクトに入れる(1回だけ)

「ひな形」は、AIへの規約、権限の設定、共通の手順書(Skills)をまとめたファイル([template/](../template/))。プロジェクトにコピーして使う。

| 自分の場合 | 読む順番 |
|---|---|
| **新しく作る**(初めてならこちら) | [2-1](#2-1-場所を決める) の「新しく作る場合」→ [2-3](#2-3-コピーする) → [2-6](#2-6-自分のプロジェクトの内容を書いてコミットする)。ほかは飛ばしてよい |
| 既にあるプロジェクトに入れる | [2-1](#2-1-場所を決める) の「既にある場合」→ 2-2から順に。2-4は、2-2で名前が出た場合だけ |

対象は、リンク、サブモジュール、追加のworktreeを使わない通常のGitリポジトリ。ひな形の `.claude/skills` もリンクだが、これは意図したもので問題ない。

コマンドはすべて**ターミナル**(WSL2ではUbuntu)で入力する。`RAY` はこのテンプレートを取得した場所、`P` は自分のプロジェクト。`ray` は、置き場所や権限の設定に付けた名前で、確認の画面にも出る。画面を開き直したら、`RAY=` の行からやり直す。`${P:?}` は、`P` が空のときに止めるための書き方。**エラーが出たら、次のコマンドへ進まない。**

### 2-1. 場所を決める

```sh
RAY=~/ray; P=~/my-app
```

新しく作る場合：

```sh
git config user.name && git config user.email && mkdir "${P:?}" && cd "$P" && git init -qb main && printf '.env\n.env.*\n' > .gitignore && git add .gitignore && git commit -qm "chore: start" && echo 準備完了
```

名前、メールアドレス、`準備完了` の3行が出れば正しい。途中で失敗すると、後ろのコマンドは実行されない。

| 止まり方 | 行うこと |
|---|---|
| 何も出ない、または名前だけ | [Gitの名前](TROUBLESHOOTING.md#gitの名前) のうち、足りない方を設定して、やり直す |
| `File exists` | 同じ名前のフォルダがある。`P=` の名前を変えるか、下の「既にある場合」へ |

既にある場合：

```sh
cd "${P:?}" && git status -sb && git rev-parse --show-prefix
```

1行目がブランチ名で、2行目が空なら正しい。変更が残っていれば、後で元に戻せるように、先にコミットする。ただし、`??` で出た個人用の設定やSkillはコミットしない。2行目にフォルダ名が出たら、`P=` をプロジェクトの最上位に直す。

### 2-2. 同じ名前の設定がないか見る

```sh
cd "${P:?}" && ls -d AGENTS.md AGENTS.override.md CLAUDE.md .claude .codex .agents .mcp.json
```

すべて `No such file` なら、2-3へ。**1つでも名前が出たら、2-3のコピーの後に、必ず2-4も行う。**

`.claude` か `.agents` が出たら、ひな形と同じ名前のSkillがないかも見る。

```sh
cd "${P:?}" && ls -ld .claude/skills .agents/skills; for s in "${RAY:?}"/template/.agents/skills/*; do n=$(basename "$s"); for d in .claude .agents; do [ -e "$d/skills/$n" ] && echo "同じ名前: $d/skills/$n"; done; done
```

- `->` が出た(リンク)：`.claude/skills -> ../.agents/skills` だけなら、ひな形と同じで問題ない。ほかのリンクなら、先へ進まず管理者に尋ねる。
- `同じ名前` が出なければ、2-3へ。出たら、**コピーの前に**、下の「自分のSkillの名前を変える」を1つずつ行う。

**自分のSkillの名前を変える**(ある場合だけ)。`D=` と `N=` を、出た場所と名前に替える。まず、Gitで管理しているかを見る。

```sh
D=.claude/skills; N=handoff; git ls-files "$D/$N"
```

何も出なければ、個人用のSkill。名前だけを変え、**コミットしない。**

```sh
[ ! -e "$D/my-$N" ] && mv "$D/$N" "$D/my-$N" && ls "$D/my-$N"
```

名前が出たら、Gitで管理しているSkill。次で名前を変える。

```sh
[ ! -e "$D/my-$N" ] && git mv "$D/$N" "$D/my-$N" && ls "$D/my-$N"
```

どちらも、元のファイルの名前が出れば正しい。何も出なければ同じ名前が既にあるので、`my-` を別の文字に替える。続けて、エディターで変えたフォルダの `SKILL.md` の `name:` も同じ名前に変える。

Gitで管理しているSkillは、ひな形とは別のコミットにする。

```sh
git commit -m "chore: rename my skill" -- "$D/$N" "$D/my-$N" && git show --stat --format= && git ls-files "$D/my-$N"
```

最後に、元のファイルがすべて新しい名前の下に出れば正しい。足りなければ、2-3へ進まない。

### 2-3. コピーする

既にあるファイルは上書きされない。

```sh
cd "${P:?}" && { cp -RPn "${RAY:?}"/template/. .; ls .claude/settings.json .claude/skills/handoff/SKILL.md .codex/config.toml .codex/rules/ray.rules AGENTS.md CLAUDE.md; }
```

6つの名前がすべて出れば正しい。

### 2-4. 既にあった設定を合わせる(2-2で名前が出た場合だけ)

**コピーは、既にあるファイルを残し、何も表示しない。そのままでは、保護が入っていない。** ひな形との差を確認する。

```sh
cd "${P:?}" && for f in .claude/settings.json .codex/config.toml .codex/rules/ray.rules CLAUDE.md AGENTS.md; do echo "== $f"; diff "$f" "${RAY:?}/template/$f"; done
for s in "${RAY:?}"/template/.agents/skills/*; do n=$(basename "$s"); echo "== $n"; diff -r "$s" ".agents/skills/$n"; done
```

`>` で始まる行は、自分のファイルに足りないもの。エディターで手で合わせる。

| ファイル | 合わせ方 |
|---|---|
| `.claude/settings.json`、`.codex/config.toml` | **ひな形の行をすべて入れる。** 同じ項目で値が違えば、ひな形の値にする。自分だけの項目は残してよい。ただし、許可を広げるもの、フック、MCP、接続先を変えるものは外す |
| `.codex/rules/ray.rules` | ひな形と同じにする |
| `.agents/skills/` の中のSkill | 差が出たら、自分の同じ名前のSkillが残っている。上書きせず、2-2の「自分のSkillの名前を変える」を行い、2-3からやり直す |
| `CLAUDE.md` | 1行目に `@AGENTS.md` を足す |
| `AGENTS.md` | ひな形の「共通」「検証と完了」を足す。自分の規約は残す。食い違う文は、どちらかに決める |
| `AGENTS.override.md` | Codexが `AGENTS.md` の代わりに読むので、残すと規約が効かない。下の「AGENTS.override.mdを外す」を行う |
| `.mcp.json` | [3章](#3-作業を始める前の確認) の `/mcp` で0件にできなければ、使わない |

`.claude/skills` が元からフォルダだったときは、Claude Codeからひな形のSkillが見えない。次のコマンドで、足りないリンクだけを足し、2-3の `ls` をやり直す(元からリンクなら何も変わらない)。

```sh
cd "${P:?}" && for s in "${RAY:?}"/template/.agents/skills/*/; do n=$(basename "$s"); [ -e ".claude/skills/$n" ] || ln -s "../../.agents/skills/$n" ".claude/skills/$n"; done
```

**AGENTS.override.mdを外す**(ある場合だけ)。要る内容を `AGENTS.md` に写してから、Gitで管理しているかを見る。

```sh
git ls-files AGENTS.override.md
```

- 名前が出た：`git rm AGENTS.override.md`。後で履歴から戻せる。共同のプロジェクトなら、先に相談する。
- 何も出ない：誰かの個人用のメモの可能性がある。消さずに、プロジェクトの外へ移す。Gitでは戻せない。

もう一度、差を確認する。**2つの設定ファイルで、`>` の行に、値の違いや足りない項目が残っていれば、先へ進まない。** 意味が分からない行があるときも同様とする。

### 2-5. 下の階層の規約を見る

**導入先のプロジェクトの最上位で**、下の階層に既に規約があるかを確かめる。Gitで未追跡のものや無視対象のものも出る(`node_modules` の中は除く)。

```sh
find . -mindepth 2 \( -name AGENTS.md -o -name AGENTS.override.md \) -not -path '*/node_modules/*'
```

何も出なければ、そのままでよい。出たら、`.codex/config.toml` の `"*/**/AGENTS.md"` と `"*/**/AGENTS.override.md"` の2行を消す。そして、出たファイルを `"sub/AGENTS.md" = "read"` の形で1つずつ書く。**そのままでは、Codexはその規約を読めない。** 書き換えた後は、書いたファイルの変更は止まる。ただし、**Codexが別のフォルダに新しい `AGENTS.md` を作ることは止まらない。** そのため、差分で確認する。

### 2-6. 自分のプロジェクトの内容を書いて、コミットする

`AGENTS.md` の最後にある「このプロジェクト」では、目的、進捗、検証のコマンド、触れてはいけないものの4項目を埋める。

個人用の設定や履歴を一緒にコミットしないため、フォルダごと追加せず、ひな形のファイルだけを指定する。先に、`.claude/skills` またはその下の各Skillが、ひな形へのリンクになっているかを見る。

```sh
cd "${P:?}" && { readlink .claude/skills || for s in "${RAY:?}"/template/.agents/skills/*/; do n=$(basename "$s"); readlink ".claude/skills/$n" || echo "リンクでない: $n"; done; }
```

`../.agents/skills` の1行か、`../../.agents/skills/` で始まる行だけなら正しい。**`リンクでない` か、ほかの場所が出たら、次へ進まない。** 同じ名前の本物のフォルダがあるなら2-2の名前の変更へ、なければ2-4のリンクの追加へ戻る。

```sh
cd "${P:?}" && { git -C "${RAY:?}/template" ls-files | grep -vx .claude/skills; if [ -L .claude/skills ]; then echo .claude/skills; else for s in "$RAY"/template/.agents/skills/*/; do n=.claude/skills/$(basename "$s"); [ -L "$n" ] && echo "$n"; done; fi; } | git add --pathspec-from-file=-
git diff --cached --name-status
```

出た一覧を見る。

| 一覧の内容 | 行うこと |
|---|---|
| `AGENTS.md`、`CLAUDE.md`、`.claude/`、`.codex/`、`.agents/skills/` の、ひな形にあるファイルとリンクだけ(変更がないものは出ない)。`D AGENTS.override.md` もよい | 正しい |
| 何も出ない | 1行目のエラーを見る。表示の理由が分からなければ止める |
| ほかの名前がある | `git restore --staged 名前` で外す(ファイルは消えない) |
| `ignored` と出た | `.gitignore` から外して、やり直す |

元から設定ファイルがあったなら、`git diff --cached` で中身も確認する。**鍵、トークン、個人用のパスがあれば、コミットしない。**

問題がなければコミットする。`abc1234` は、次のコマンドの1行目で出る英数字(入れた版の記録)に替える。

```sh
git -C "${RAY:?}" rev-parse --short HEAD
```

```sh
git commit -m "chore: add AI environment template (abc1234)"
```

次は [3章](#3-作業を始める前の確認)。**済むまで、AIに作業を頼まない。**

## 3. 作業を始める前の確認

**設定ファイルがない場合や、Codexでプロジェクトが未信頼の場合は、保護が効かない。エラーも出ない。** 初回と、PC、プロジェクト、CLIの版、個人設定、ローカル設定のどれかが変わったときは、使うCLIの分をすべて確認する。Claude CodeだけならAとC、CodexだけならAとB。後からもう片方を使うときは、その前に残りを確認する。1つでも違えば始めない。どれもLLMを呼ばないので、契約の利用枠は減らない。

**A. ファイルと版**(ターミナル。プロジェクトの中で)

| 確認 | 正しい結果 |
|---|---|
| `git rev-parse --show-prefix` | 空。何か出たら、最上位へ移る |
| `ls .claude/settings.json .claude/skills/handoff/SKILL.md .codex/config.toml .codex/rules/ray.rules AGENTS.md CLAUDE.md` | 6つとも出る |
| `ls .claude/settings.local.json` | 「No such file」。あれば中身を確かめる |
| `claude --version`、`codex --version` | 使うCLIの版が、[確認済みの版](#9-cliを更新したとき) と同じ。違えば9章に従う |

**B. Codex** 1から4の順に確認する。ターミナルで行い、4の `/status` だけはCodexの入力欄で行う。対話画面を開く前に、1を済ませる。

| | 確認 | 正しい結果 |
|---|---|---|
| 1 | `codex doctor`。保存済みのキーは消えない。接続の確認のため、OpenAIなどと通信する | `stored auth mode` がAPIキーでない。`model provider` が `openai`、`ChatGPT inference URL` が `https://chatgpt.com/` で始まる。`MCP servers` が `0`。0でなければ、下の方法で切る |
| 2 | `diff -r ~/ray/template/.codex .codex` で、ひな形との差を見る。その後、`codex` を起動してフォルダを信頼し、終了する | 差が何も出ないか、自分で足した行だけ。覚えのない差があれば信頼しない。自分のリポジトリだけを信頼する |
| 3 | 下の「読み取りの確認」 | `DUMMY` が「保護なし」の下に1回だけ出て、「保護あり」の下は `Operation not permitted` になる(WSL2では `Permission denied` など)。**「保護あり」の下に `DUMMY` と出たら使わない。** ほかのエラーは原因不明なので、合格にしない |
| 4 | もう一度 `codex` を起動する。何も送る前に `/status` を開き、右矢印で `Configuration` タブへ移る | `Permissions` が `Profile ray (Ask for approval)`。**`Approve for me` なら、別のAIが承認する。使わない** |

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

## 4. 使っている間の条件

herdrのソケットに届くプログラムは、すべてのペインを読み取り、操作できる。防いでいるのは両CLIの隔離なので、herdrを使うときは次をすべて守る。herdrを使わないときも、1〜4は守る。

| | 条件 | 守り方 |
|---|---|---|
| 1 | **隔離の外での実行を、例外なく承認しない。** 確認画面だけでは、隔離の中か外かを取り違えうる。そのため、`rm` なども断り、必要な削除は人が自分の端末で行う | 運用 |
| | **Codexの `/permissions` で、`ray` 以外を選ばない。** `Approve for me` は別のAIが承認し、`Full Access` は隔離を外す | 運用 |
| | **作業の前と、AIに任せる前にコミットする。** Codexの確認は、単純な形のコマンドでしか働かない。`git reset --hard` だけなら確認が出るが、`~` を含む `git reset --hard HEAD~1` や、変数を含む `rm a; echo $?` は、確認なしで動く。未コミットの変更は戻せない | 運用 |
| | **差分に、覚えのない削除がないかを見る。** 読み取りを止めたファイル(`.env.example`、`.npmrc` など)をGitで追跡していると、AIが `git commit -- フォルダ` を実行したときに、コミットから外れることがある(ファイルは残る) | 運用 |
| 2 | Claude Codeの `!`、`excludedCommands`、`/sandbox` での解除を使わない | 運用 |
| 3 | フックを使わない(隔離の外で動く) | ひな形で無効。組織の管理設定によるものは止められない |
| 4 | MCPを使わない(隔離の外で動く) | **3章の確認が前提。** ひな形だけでは、Codexの個人設定のMCPと、Claude Codeのプラグインや個人設定で許可したMCPは止められない |
| 5 | 隔離したCLIからソケットに接続させない | 両CLIの隔離で拒否される(macOS、確認済みの版) |
| 6 | ソケットのパスやフォルダへの権限を足さない | 運用 |
| 7 | 3章が済んでいないCLIを、herdrの中で起動しない | 運用 |
| 8 | 機密を表示するペインを、同じherdrに置かない | 運用 |
| 9 | herdrの連携、プラグイン、AIにherdrを操作させるSkillを入れない | 運用 |

起動元のシェルに、ほかのサービスの鍵を環境変数で置かない。CLIの子プロセスへ渡る可能性がある。

herdrの基本操作は、`Ctrl+B` を押して離し、次のキーを押す。

| 操作 | 次のキー |
|---|---|
| プロジェクトを選ぶ | `W` → 矢印 → `Enter` |
| 左右に分割、上下に分割 | `V`、`-` |
| 新しいタブ、次のタブ | `C`、`N` |
| 画面を離れる(作業は続く) | `Q`。`herdr` で戻る |
| キーの一覧 | `?` |

## 5. ひな形の更新を反映する

いまは手作業で反映する。まず、`git -C ~/ray status -sb` で変更がないことを確認し、`git -C ~/ray pull --ff-only` を行う。失敗したら止める。次に、コピー元と自分のプロジェクトを見比べ、必要な変更だけを人が自分の端末で写す。反映したら、3章をやり直す。

```sh
RAY=~/ray; P=~/my-app
diff -r "$RAY"/template/.claude "$P"/.claude
diff -r "$RAY"/template/.codex "$P"/.codex
diff -r "$RAY"/template/.agents "$P"/.agents
diff "$RAY"/template/AGENTS.md "$P"/AGENTS.md
```

Skillsの取得元と更新の仕方は [SOURCES.md](../template/.agents/skills/SOURCES.md)。

## 6. 並列で開発する(必要なときだけ)

**普段は不要。** 1つのAIで順に進めるなら、いつものフォルダのまま使う。使うのは、互いに待たずに進められ、変えるファイルが重ならない仕事が2つあるときだけ。いまは、Claude CodeとCodexを1つずつの2並列まで。

コマンドは、人が普通のターミナルで、元のフォルダ(例：`app`)の `main` ブランチから行う。`app`、`app-a`、`work/a` は自分の名前に置き換える。`main` 以外に統合するなら、`main` も置き換える。

**作る** 先に、元のフォルダで2章と3章を済ませ、コミットしておく。

```sh
git clone --no-local . ../app-a && git -C ../app-a switch -c work/a
```

未コミットの変更、`.env`、`node_modules` などは複製されない。Gitの作者名をリポジトリごとに設定しているなら、cloneした側にも設定する。

**確かめる** cloneごとに、3章のうちフォルダによって変わる分だけを確認する。元のフォルダで3章を済ませた後に、版や個人設定が変わっていたら、3章をすべてやり直す。

| 使うCLI | `../app-a` で行うこと |
|---|---|
| Codex | 3章Bの2から4。**信頼を忘れると、保護なしで動く** |
| Claude Code | 起動してフォルダを信頼した後、3章Cの `/status`、`/sandbox`、`/mcp` を確認する |

**任せる** 依頼文には、担当する範囲と変えてよいファイルを書く。herdrでは、フォルダごとにワークスペースを作る(`herdr workspace create --cwd <フォルダ> --label <名前>`)。

**分かれないもの：** `/tmp`、ポート番号、CPUとメモリ、契約の利用枠は共有する。一時ファイルは作業領域の中に置き、サーバーを使うなら別のポートを割り当てる。`/tmp` に機密を置かない。同じポートや同じ外部のデータベースが要る仕事は、並列にしない。

**受け取って統合する**(AIがコミットした後)

```sh
git fetch ../app-a work/a:work/a
```

変わったファイルの一覧と差分を読む。**担当外の変更があれば、統合せずに止める。** 読み終えるまで、中のコードを動かさない。

```sh
git diff --no-ext-diff --no-textconv --stat main...work/a
git diff --no-ext-diff --no-textconv main...work/a
```

問題がなければ統合し、元のフォルダでテストをやり直す。競合したら、直すか、`git merge --abort` で戻す。

```sh
git switch main && git merge work/a
```

cloneを続けて使うなら、統合後の `main` を、cloneの作業ブランチ(`work/a`)に取り込む。AIが止まっているときに、元のフォルダで行う。まず、cloneの状態を見る。

```sh
git -C ../app-a status -sb
```

1行目が `## work/a` で、その下に何も出なければ、取り込む。

```sh
git -C ../app-a pull --no-rebase origin main
```

ここでの `origin` は、GitHubではなく元のフォルダ。`--no-rebase` は、履歴を書き換えずにmergeで取り込む指定。cloneの中の `main` は変わらない。競合したら、直すか、`git -C ../app-a merge --abort` で戻す。

**片付ける**(CLIを終了してから)。まず、次のコマンドで確認する。このコマンドは何も消さない。

```sh
(cd ../app-a && git rev-parse --show-toplevel && git remote get-url origin && git fetch -q origin && git status --short --ignored=matching --untracked-files=all && git --no-pager stash list && git --no-pager log --oneline --branches HEAD --not origin/main && echo 確認完了)
```

**出力が次の3行だけなら、片付けてよい。** 1行目が片付ける対象のclone、2行目が元のフォルダ(末尾に `/.` が付く)、3行目が `確認完了`。

- 間に何か出たら、残っている作業がある。`??` は新しいファイル、`!!` は無視されたファイル、`stash@` は退避した変更、英数字で始まる行は `main` に統合していないコミットを表す。squashやrebaseで統合したものも出る。要るものを取り出し、要らないと判断したものだけなら進んでよい。
- **`確認完了` が出なければ、確認に失敗している。片付けない。**

片付けるときは `rm -rf` を使わず、1行目のフォルダをゴミ箱へ移す。macOSでは `trash ../app-a` かFinderを使う。タグだけが指すコミットや、`reset`、`amend`、ブランチを離れた作業で外れた過去のコミットは、この確認には出ない。間違えたときは、ゴミ箱を空にする前なら戻せる。

## 7. 別のAIに引き継ぐ

会話は、別のAIには移らない。ファイルとGitで渡す。利用枠が足りないとき、別のAIに見直してほしいときに使う。

**先に、引き継ぎ先の提供元にも、このプロジェクトの情報を送ってよいかを確かめる**([確かめ方](../README.md#送ってよいか確かめる))。今のAIに送ってよくても、次のAIにも送ってよいとは限らない。DeepSeekに引き継げるのは、11章の条件を満たす日本語の推敲だけ。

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

## 8. 課金を防ぐ

Claude CodeとCodexは、月額契約の範囲だけで使う([DeepSeek](#11-deepseekを使う任意) を入れた場合だけは、別の従量課金になる)。ひな形は、環境変数のAPIキーなど、従量課金になる経路を使わないようにしている。**ただし、契約側の設定までは変えられない。** 契約の画面(ブラウザー)で、**使うCLIの項目だけ**を確認する。Claude Codeだけなら「Claude」、Codexだけなら「ChatGPT」の行でよい。使うCLIの項目が1つでも確かめられなければ、そのCLIは使わない。

| 契約 | 確かめること |
|---|---|
| Claude | 追加利用(Usage credits)が無効 |
| ChatGPT | クレジットの自動購入が無効 |
| ChatGPT | 購入済みクレジットの残高がない。あれば、上限後に自動で使われないと確かめる |
| 使う契約すべて | 上限に達したら、追加せずに止める |

- Claude Codeを使うなら、`/config` で、`Continue automatically at usage limit` をオフにする。
- 画面に `API Usage Billing` と出たら、すぐに止める。
- 使い始めた翌日と、その後は月に1回、使う契約の画面で追加の支払いがないかを見る。

## 9. CLIを更新したとき

**保護を確かめた版**(macOS、2026-12-27)

| 道具 | 版 |
|---|---|
| Claude Code | 2.1.358 |
| Codex CLI | 0.180.0 |
| herdr | 0.9.5 |

新しく入れるときは、この版を勧める。古い版を使い続ける必要はなく、不具合や安全上の修正があるので、更新してよい。Claude Codeは自動で更新される。版が変わったら、次の順に行う。

1. **変更点を読む。** 前に確かめた版より後に出た、すべての版を見る。[Claude Code](https://code.claude.com/docs/en/changelog)、[Codex](https://github.com/openai/codex/releases)、[herdr](https://github.com/herdrdev/herdr/releases)。
2. **[3章](#3-作業を始める前の確認) をすべてやり直す(簡易確認)。** LLMは使わない。
3. 次の表で決める。

| 変更点 | 簡易確認 | 使える範囲(macOS) |
|---|---|---|
| 権限、サンドボックス、承認、ログイン、接続先、MCP、フック、設定ファイルの読み方に**関わるものがない** | すべて正しい | 今までどおり使える。ただし、**その版は「検証済み」ではない** |
| 上のどれかに**関わる**、または**読んでも判断できない** | すべて正しい | 練習用だけ。上の「保護を確かめた版」が新しくなるまで、大事なプロジェクトでは使わない |
| どちらでも | 1つでも違う | **使わない。** 設定を緩めず、[前の版に戻す](TROUBLESHOOTING.md#前の版に戻す) |

英語の変更点では、permission、sandbox、approval、auth、login、provider、MCP、hook、settings、config が目印になる。WSL2は、どの版でも使い捨ての検証だけ。版が変わったら、[使い捨ての確認](setup/wsl.md#6-ひな形を試す使い捨て) をやり直す。

「保護を確かめた版」は、このリポジトリの管理者が試験をして更新する。試験のコードは、ここに含まれていない。

## 10. 守れないこと

保護は、間違いを減らすためのもので、完全ではない。**差分を人が読むことは省けない。**

| 守れないこと | 補い方 |
|---|---|
| Codexの確認は、変数、リダイレクト、ワイルドカード、`~` などを含むコマンドでは働かない(`rm a; echo $?`、`git reset --hard HEAD~1` など) | 任せる前にコミットする |
| Pythonなどのプログラムからの削除は、両CLIとも止められない | 同上 |
| 設定ファイルがない場合や、Codexでフォルダを信頼していない場合は、保護がまったく効かない。警告も出ない | 3章の確認 |
| Codexの個人設定の接続先とMCP、Claude CodeのプラグインのMCP | 3章の `codex doctor` と `/mcp` |
| `.env`、`.npmrc`、`*.pem` 以外の名前の秘密ファイルは、プロジェクトの中にあれば読める | プロジェクトに置かない |
| **Codexは、ホームの `~/.gitconfig` と `~/.config/git/` を読める。** プロジェクトの `.git/config` は、両CLIとも読み取りを止めていない | `ls ~/.config/git/credentials` でファイルが出たら、パスワードが平文で入っている。その場合はCodexを使わず、保存先を変えてから始める。接続先のURLや設定に、トークンを書かない |
| 下の階層の規約を [個別の指定](#2-5-下の階層の規約を見る) に替えると、Codexによる新規作成は止まらない | 差分を読む |
| AIのWeb検索は止めていない | 検索されて困る内容を書かない |
| 別のフォルダで作った `AGENTS.md` が、フォルダごと移されること | 差分を読む |

## 11. DeepSeekを使う(任意)

入れなくても、ほかの章はそのまま使える。`deepseek` は、専用の設定フォルダを使うCodex CLI。普段の `codex` の設定、ログイン、履歴とは分かれている。

> **いま使えるのは、macOSでの日本語の推敲だけ。** 1回の試験で選んだもので、ほかのモデルとは比べていない。WSL2では使わない。

### 11-1. 使う前に決めること

**前提：APIで送った内容は、中国のサーバーに保存され、学習に使われ、取り消せないものとして扱う。** 根拠は次の公式資料(2026-12-27に確認)。

| 資料 | 対象 | 書かれていること |
|---|---|---|
| [API利用規約(英語版)](https://cdn.deepseek.com/policies/en-US/deepseek-open-platform-terms-of-service.html) と、そこから参照される [プライバシーポリシー](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) | 地域を限る記載は見つからなかった。日本から使うときは、まずこちらを読む | 入力を含む情報を集め、中国のサーバーに保存する。用途に、モデルの学習と改善がある。**API経由の入力を学習に使うかどうかは、明記されていない** |
| [中国国内向けのAPIのプライバシーポリシー(中国語)](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) | 中国本土で提供するAPIのサービス(香港、マカオ、台湾を除く) | 別の書面の取り決めがなければ、**APIの入力と出力を、暗号化と個人を特定しにくくする処理をしたうえで、学習に使うことがある** |

中国国内向けの資料は、日本からの利用にそのまま当てはまるとは限らない。どちらが適用されるかをはっきり示した文は見つからなかったので、登録するときに画面に出る規約も読む。ほかに、APIの入力は [キャッシュとしてディスクに保存](https://api-docs.deepseek.com/guides/kv_cache/) され、通常は使われなくなってから数時間から数日で消える。

送られるもの：

- 依頼文、会話、AIが読んだファイルとコマンドの出力。
- **AIが何も読まなくても送られるもの：** `AGENTS.md`、Skillの一覧、フォルダの場所(ユーザー名を含む)、GitのリモートのURL、最新コミットの番号、未コミットの変更の有無、OSとCLIの版、日付と時間帯。
- **キーが未登録でも、残高が足りなくても、依頼の内容は送られうる。** 断られるのは届いた後で、模擬の試験では、やり直しを含めて6回送られた。

| 使ってよい | 使わない |
|---|---|
| 公開済みの文章、送ってよいと決めた自作の文章と文書 | 個人情報、認証情報、未公開の研究データ、第三者の非公開情報、送信を許可していないコードが**1つでも入っているプロジェクト** |
| | 研究の文章、契約、安全に関わる文書など、表現の強さが結果を左右するもの。**送信が許可されていても、いまは対象外** |

**料金**は、月額契約とは別の従量課金。[公式の料金](https://api-docs.deepseek.com/quick_start/pricing/)(2026-12-27、100万トークンあたり)。

| モデル | 入力 | 入力(キャッシュ) | 出力 |
|---|---|---|---|
| `deepseek-flash`(既定) | $0.15 | $0.003 | $0.60 |
| `deepseek-v4-pro` | $0.66 | $0.022 | $1.98 |

平日の日本時間10〜13時と15〜19時は2倍(中国の祝日を除く)。

### 11-2. 入れる(1回だけ)

ターミナルで、上から順に行う。エラーが出たら、次へ進まない。

**1. キーを発行する**(ブラウザー)。[DeepSeek Platform](https://platform.deepseek.com/api_keys) で、このPC専用のキーを作る。残高を確認し、**自動チャージがあれば無効にする**(2026-12-27に見たときは、Top upに設定項目が見当たらなかった。無効と確かめたわけではない)。公式の自動設定スクリプトは、普段のCodexの設定を書き換えるので使わない。

**2. 専用の設定を置く**

```sh
mkdir -m 700 ~/.codex-deepseek && cp ~/ray/docs/setup/deepseek/config.toml ~/ray/docs/setup/deepseek/models.json ~/.codex-deepseek/
```

`File exists` と出たら、フォルダが既にあり、何もコピーしていない。新しく作った場合も、既にあった場合も、中身を見本と比べる。

```sh
for f in config.toml models.json; do echo "== $f"; diff ~/ray/docs/setup/deepseek/$f ~/.codex-deepseek/$f && echo 見本と同じ; done
```

`見本と同じ` が2回出れば正しい。使い始めた後は、`config.toml` にだけ、信頼したフォルダ(`[projects...]`)と `/model` で選んだモデルの差が出る。`models.json` は、常に `見本と同じ` になる。**それ以外の差、または `No such file` なら、使わない。** この手順で自分が作った `~/.codex-deepseek` なら、見本の2つのファイルを `cp` で上書きし、11-3からやり直す(フォルダの信頼も消えるため)。作った覚えがなければ、触れずに止める。

**3. キーをキーチェーンに登録する**

```sh
security add-generic-password -a ray -s ray-deepseek -w
```

`password data for new item:` と出たら、キーを貼り付けてEnterを押す。もう一度聞かれるので、同じように入力する(画面には何も出ない)。**キーを、コマンドの行、ファイル、AIの入力欄に書かない。** `already exists` と出たら、同じ名前の項目が既にあり、何も変わっていない。自分でキーを替えるときだけ、`add-generic-password` の後に `-U` を足してやり直す。登録した覚えがなければ、上書きせずに止める。

登録できたかは、次で確かめる。キーは表示されない。

```sh
security find-generic-password -a ray -s ray-deepseek >/dev/null && echo 登録済み
```

**4. 短いコマンドを足す。** エディターで `~/.zshrc` の末尾に次の1行を足し、新しいターミナルを開く。

```sh
alias deepseek='CODEX_HOME="$HOME/.codex-deepseek" codex'
```

### 11-3. プロジェクトごとの確認

プロジェクトごとに最初の1回と、CLIの版、専用の設定、`.codex/` のどれかが変わったときに行う。毎日は行わない。先に [2章](#2-プロジェクトに入れる1回だけ) を済ませる。フォルダの信頼は普段のCodexと別なので、`codex` で確かめたプロジェクトでも行う。1つでも違えば使わない。

| | 確認 | 正しい結果 |
|---|---|---|
| 1 | `git remote -v` | 送ってよいURLだけで、パスワードやトークンが入っていない |
| 2 | `deepseek doctor` | `model provider` が `deepseek`、`MCP servers` が `0` |
| 3 | `diff -r ~/ray/template/.codex .codex` で、ひな形との差を見る。その後、`deepseek` を起動してフォルダを信頼し、終了する | 覚えのない差がない。ログインを求められない |
| 4 | 下の「保護の確認」 | 「保護あり」の下に `Operation not permitted` が2行出る。1行は `.env.ray-check...`、もう1行は `AGENTS.md`。`DUMMY` は「保護なし」の下に1回だけ |
| 5 | もう一度 `deepseek` を起動する。まだ何も送らない | 入力欄の下に `DeepSeek Flash` と `ray` が出る |

保護の確認(4)。`AGENTS.md` の中身は変わらない。

```sh
f=$(mktemp .env.ray-check.XXXXXX) && { echo DUMMY > "$f"; echo "保護なし:"; cat "$f"; echo "保護あり:"; deepseek sandbox -- cat "$f"; deepseek sandbox -- touch -c AGENTS.md; rm "$f"; }
```

**`AGENTS.md` の行が出なければ、ひな形がないか、フォルダを信頼していない。** `.env` の拒否と画面の `ray` は、専用の設定だけでも出る。そのため、ひな形が効いている証拠にはならない。

### 11-4. 毎日の使い方

プロジェクトのフォルダで `deepseek` を起動し、[毎日の使い方](#毎日の使い方) と [4章](#4-使っている間の条件) に従う。

- **見分け方：** 入力欄の下に `DeepSeek ...` と出ればDeepSeek、`GPT` で始まる名前なら普段のCodexと判断する。**herdrの一覧では、どちらも `codex` と出る。** ワークスペースに名前を付ける(`herdr workspace create --cwd <フォルダ> --label deepseek`)。
- **モデルを替える：** その回だけなら `deepseek -m deepseek-v4-pro`。起動後なら `/model` で選び、最後の画面で `s`(この会話だけ)を押す。**Enterだと、次からの既定もproになる。**
- **毎日の確認は、これだけ：** 起動したら、送る前に、入力欄の下の `DeepSeek Flash` と `ray` を見る。`ray` がなければ使わない。モデル名が違っていたら、`/model` で `DeepSeek Flash` を選んでEnterを押すと、既定ごと戻る。
- **頼んだ回数より多く、APIに送られる。** 会話の最初には、題名を付けるための要求が同じモデルで1つ加わる。道具を使うたびの続き、失敗したときのやり直し、長い会話の自動圧縮でも送られる。
- **推敲の後は、差分を人が読む。** 推測が断定に近づいていないか、条件や例外が落ちていないかを見る。試験では、推測がやや強まったのに、AIは「維持した」と報告した。
- **同じフォルダで、ほかのAIと同時に動かさない。** 引き継ぎは [7章](#7-別のaiに引き継ぐ) と同じ。
- 会話の再開は `deepseek resume`。`codex resume` には出ない。
- 使った金額は、DeepSeekの管理画面で見る。残高が尽きると止まり、ほかのAIには切り替わらない。

### 11-5. やめる

`~/.zshrc` の1行を消し、キーを管理画面で無効にしてから、次を行う。このコマンドで会話の履歴も消える。

```sh
security delete-generic-password -a ray -s ray-deepseek >/dev/null && trash ~/.codex-deepseek
```
