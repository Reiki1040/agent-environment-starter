# 既にあるプロジェクトに入れる

自分が既に使っているプロジェクトに、ひな形(AIへの規約、権限の設定、Skills)を入れる手順。**新しく作るなら、この文書は要らない。** [GUIDEの2章](GUIDE.md#2-新しいプロジェクトを作る1回だけ) を使う。

上から順に行う。4は、2で名前が出た場合だけ行う。今ある設定とSkillを残したまま、足りない保護を足していく。

- 使えるのは、リンク、サブモジュール、追加のworktreeを使わない、通常のGitリポジトリ。ひな形の `.claude/skills` もリンクだが、これは意図したもので問題ない。
- コマンドは、すべて**ターミナル**(WSL2ではUbuntu)で、同じ画面を使って入力する。画面を開き直したら、1の `RAY=` の行からやり直す。
- **エラーが出たら、次のコマンドへ進まない。**

## 1. 場所を決める

`RAY` はこのテンプレートを取得した場所、`P` は自分のプロジェクト。`P=` の後を、自分のプロジェクトの場所に替える。

```sh
RAY=~/ray; P=~/my-app
```

```sh
cd "${P:?}" && git status -sb && git rev-parse --show-prefix
```

1行目がブランチ名で、2行目が空なら正しい。

- 変更が残っている：後で元に戻せるように、先にコミットする。ただし、`??` で出た個人用の設定やSkillはコミットしない。
- 2行目にフォルダ名が出た：`P=` をプロジェクトの最上位に直す。

`${P:?}` は、`P` が空のときに止めるための書き方。

## 2. 同じ名前の設定がないか見る

```sh
cd "${P:?}" && ls -d AGENTS.md AGENTS.override.md CLAUDE.md .claude .codex .agents .mcp.json
```

すべて `No such file` なら、3へ。**1つでも名前が出たら、3のコピーの後に、必ず4も行う。**

`.claude` か `.agents` が出たら、ひな形と同じ名前のSkillがないかも見る。

```sh
cd "${P:?}" && ls -ld .claude/skills .agents/skills; for s in "${RAY:?}"/template/.agents/skills/*/; do n=$(basename "$s"); for d in .claude .agents; do [ ! -L "$d/skills" ] && [ ! -L "$d/skills/$n" ] && [ -e "$d/skills/$n" ] && echo "同じ名前: $d/skills/$n"; done; done
```

- `->` が出た(リンク)：`.claude/skills -> ../.agents/skills` だけなら、ひな形と同じで問題ない。ほかのリンクなら、先へ進まず管理者に尋ねる。
- `同じ名前` が出なければ、3へ。出たら、**コピーの前に**、下の「自分のSkillの名前を変える」を1つずつ行う。

**自分のSkillの名前を変える**(ある場合だけ)。`D=` と `N=` を、出た場所と名前に替える。まず、Gitで管理しているかを見る。

```sh
D=.claude/skills; N=handoff; git ls-files "$D/$N"
```

何も出なければ、Gitで管理していないSkill。名前だけを変え、**ここではコミットしない。**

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

最後に、元のファイルがすべて新しい名前の下に出れば正しい。足りなければ、3へ進まない。

## 3. コピーする

既にあるファイルは、上書きしない。先に、ひな形と同じ名前で、まだコミットしていないファイルがないかを見る。

```sh
U=未確認; cd "${P:?}" && F=$(git -C "${RAY:?}/template" ls-files) && U=$(echo "$F" | while read -r f; do
  if [ -f "$f" ] || [ -L "$f" ]; then [ -n "$(git ls-tree HEAD -- "$f")" ] || echo "先に確かめる: $f"; fi
done) && echo "${U:-確かめるものはない}"
```

`確かめるものはない` と出たら、同じ画面でコピーする。`先に確かめる:` と出たら、下の「コミットしていないファイルがあるとき」へ。ほかのエラーなら止める。

```sh
[ "${U-未確認}" = "" ] && cd "${P:?}" && echo "$F" | ( while read -r f; do
  if [ -e "$f" ] || [ -L "$f" ]; then echo "残した: $f"; continue; fi
  mkdir -p "$(dirname "$f")" && cp -P "${RAY:?}/template/$f" "$f" || { echo "失敗: $f"; exit 1; }
done ) && ls .claude/settings.json .claude/skills/handoff/SKILL.md .codex/config.toml .codex/rules/ray.rules AGENTS.md CLAUDE.md && echo コピーした
```

| 出たもの | 行うこと |
|---|---|
| `コピーした` | 正しい。その上に `残した:` があれば、4も行う |
| `失敗:` | **そこで止まっている。ほかのファイルがそろっていても、先へ進まない。** 原因を直せたら、同じ画面でコピーのコマンドだけをやり直す。直せなければ、導入を止める |
| `失敗:` はなく、`.claude/skills/handoff/SKILL.md` だけが `No such file` | `.claude/skills` が元からフォルダだった。4で補う |
| 何も出ない | 上の確認が済んでいない。確認からやり直す |

**コミットしていないファイルがあるとき。** そのまま進めると、個人用の設定や規約が、ひな形と一緒にコミットされる。ひな形を外すときには、元のファイルまで消える。出たファイルを1つずつ開き、共有してよい内容かを確かめる。**ひな形と同じ内容でも確かめる。**鍵がなくても、自分だけの設定なら共有しない。

- **すべて共有してよい：** ひな形より先に、それだけをコミットする。こうしておけば、後でひな形を外しても元の内容に戻せる。`名前` は、出たファイルに替える。

  ```sh
  git add 名前 && git commit -m "chore: add my AI settings" -- 名前
  ```

- **個人用の内容が混ざっている：** 消さずに、プロジェクトの外へ移す。Gitでは戻せない。移す先には、プロジェクトごとに新しいフォルダを作り、同じ名前のファイルを上書きしない。その設定なしでは困るか、`.gitignore` で共有しないと決めているファイルなら、導入を止める。
- **判断できない：** 導入を止める。コピーの途中で画面を閉じたときは、コピー済みのファイルもここに出る。前からあったものか分からなければ、同じように止める。

終わったら、上の確認からやり直す。

## 4. 既にあった設定を合わせる(2で名前が出た場合だけ)

**`残した:` と出たファイルには、まだ保護が入っていない。** ひな形との差を確認する。

```sh
cd "${P:?}" && for f in .claude/settings.json .codex/config.toml .codex/rules/ray.rules CLAUDE.md AGENTS.md .agents/skills/SOURCES.md; do echo "== $f"; diff "$f" "${RAY:?}/template/$f"; done
for s in "${RAY:?}"/template/.agents/skills/*/; do n=$(basename "$s"); echo "== $n"; diff -r "$s" ".agents/skills/$n"; done
```

`>` で始まる行は、自分のファイルに足りないもの。エディターで手で合わせる。

| ファイル | 合わせ方 |
|---|---|
| `.claude/settings.json`、`.codex/config.toml` | **ひな形の行をすべて入れる。** 同じ項目で値が違えば、ひな形の値にする。自分だけの項目は残してよい。ただし、許可を広げるもの、フック、MCP、接続先を変えるものは外す |
| `.codex/rules/ray.rules` | ひな形と同じにする |
| `.agents/skills/` の中のSkill | 差が出たら、自分の同じ名前のSkillが残っている。上書きせず、2の「自分のSkillの名前を変える」を行い、同じ画面で3のコピーのコマンドだけをやり直す |
| `.agents/skills/SOURCES.md` | Skillの取得元の記録。元の内容を残し、ひな形の内容を足す |
| `CLAUDE.md` | 1行目に `@AGENTS.md` を足す |
| `AGENTS.md` | ひな形の「共通」「資源の使い方」「日本語の文書」「検証と完了」を足す。自分の規約は残す。食い違う文は、どちらかに決める |
| `AGENTS.override.md` | Codexが `AGENTS.md` の代わりに読むので、残すと規約が効かない。下の「AGENTS.override.mdを外す」を行う |
| `.mcp.json` | [GUIDEの3章](GUIDE.md#3-作業を始める前の確認) の `/mcp` で0件にできなければ、使わない |

`.claude/skills` が元からフォルダだったときは、Claude Codeからひな形のSkillが見えない。次のコマンドで、足りないリンクだけを足し、同じ画面で3のコピーのコマンドだけをやり直す(元からリンクなら何も変わらない)。

```sh
cd "${P:?}" && for s in "${RAY:?}"/template/.agents/skills/*/; do n=$(basename "$s"); [ -e ".claude/skills/$n" ] || ln -s "../../.agents/skills/$n" ".claude/skills/$n"; done
```

**AGENTS.override.mdを外す**(ある場合だけ)。**内容を写す前に**、Gitで管理しているかを見る。

```sh
git ls-files AGENTS.override.md
```

- 名前が出た：要る内容を `AGENTS.md` に写し、`git rm AGENTS.override.md` で外す。後で履歴から戻せる。共同のプロジェクトなら、先に相談する。
- 何も出ない：個人用の規約の可能性がある。`AGENTS.md` に写すのは、共有してよいと確かめた内容だけにする。元のファイルは消さずに、3と同じ方法でプロジェクトの外へ移す。Gitでは戻せない。**共有してよいか判断できなければ、写さずに導入を止める。**

もう一度、差を確認する。**2つの設定ファイルで、`>` の行に、値の違いや足りない項目が残っていれば、先へ進まない。** 意味が分からない行があるときも同様とする。

## 5. 下の階層の規約を見る

**導入先のプロジェクトの最上位で**、下の階層に既に規約があるかを確かめる。Gitで未追跡のものや無視対象のものも出る(`node_modules` の中は除く)。

```sh
find . -mindepth 2 \( -name AGENTS.md -o -name AGENTS.override.md \) -not -path '*/node_modules/*'
```

何も出なければ、そのままでよい。出たら、`.codex/config.toml` の `"*/**/AGENTS.md"` と `"*/**/AGENTS.override.md"` の2行を消す。そして、出たファイルを `"sub/AGENTS.md" = "read"` の形で1つずつ書く。**そのままでは、Codexはその規約を読めない。** 書き換えた後は、書いたファイルの変更は止まる。ただし、**Codexが別のフォルダに新しい `AGENTS.md` を作ることは止まらない。** そのため、差分で確認する。

## 6. 自分のプロジェクトの内容を書いて、コミットする

`AGENTS.md` の最後にある「このプロジェクト」では、目的、進捗、検証のコマンド、触れてはいけないものの4項目を埋める。

個人用の設定や履歴を一緒にコミットしないため、フォルダごと追加せず、ひな形のファイルだけを指定する。先に、`.claude/skills` またはその下の各Skillが、ひな形へのリンクになっているかを見る。

```sh
cd "${P:?}" && { readlink .claude/skills || for s in "${RAY:?}"/template/.agents/skills/*/; do n=$(basename "$s"); readlink ".claude/skills/$n" || echo "リンクでない: $n"; done; }
```

`../.agents/skills` の1行か、`../../.agents/skills/` で始まる行だけなら正しい。**`リンクでない` か、ほかの場所が出たら、次へ進まない。** 同じ名前の本物のフォルダがあるなら2の名前の変更へ、なければ4のリンクの追加へ戻る。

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
| `ignored` と出た | `.gitignore` が、ひな形のファイルを除いている。共有しないと決めた行なら、外さずに導入を止める。そうでなければ、その行を外してやり直す |

元から設定ファイルがあったなら、`git diff --cached` で中身も確認する。**鍵、トークン、個人用のパスがあれば、コミットしない。**

問題がなければコミットする。入れた版の番号も、一緒に記録される。

```sh
git commit -qm "chore: add AI environment template ($(git -C "${RAY:?}" rev-parse --short HEAD))" && git log --oneline -1
```

次は [GUIDEの3章](GUIDE.md#3-作業を始める前の確認)。**済むまで、AIに作業を頼まない。**
