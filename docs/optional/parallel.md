# 2つのAIで並列に開発する(任意)

**普段は不要。** 1つのAIで順に進めるなら、いつものフォルダのまま使う。使うのは、互いに待たずに進められ、変えるファイルが重ならない仕事が2つあるときだけ。いまは、Claude CodeとCodexを1つずつの2並列まで。

コマンドは、人が普通のターミナルで、元のフォルダ(例：`app`)の `main` ブランチから行う。`app`、`app-a`、`work/a` は自分の名前に置き換える。`main` 以外に統合するなら、`main` も置き換える。

## 1. 作る

先に、元のフォルダにひな形を入れ、[作業を始める前の確認](../GUIDE.md#3-作業を始める前の確認)(以下「GUIDEの3章」)を済ませ、コミットしておく。

```sh
git clone --no-local . ../app-a && git -C ../app-a switch -c work/a
```

未コミットの変更、`.env`、`node_modules` などは複製されない。Gitの作者名をリポジトリごとに設定しているなら、cloneした側にも設定する。

## 2. 確かめる

cloneごとに、GUIDEの3章のうちフォルダによって変わる分だけを確認する。元のフォルダで確認を済ませた後に、版や個人設定が変わっていたら、GUIDEの3章をすべてやり直す。

| 使うCLI | `../app-a` で行うこと |
|---|---|
| Codex | GUIDEの3章Bの2から4。**信頼を忘れると、保護なしで動く** |
| Claude Code | 起動してフォルダを信頼した後、GUIDEの3章Cの `/status`、`/sandbox`、`/mcp` を確認する |

## 3. 任せる

依頼文には、担当する範囲と変えてよいファイルを書く。[herdr](herdr.md) では、フォルダごとにワークスペースを作る(`herdr workspace create --cwd <フォルダ> --label <名前>`)。

**分かれないもの：** `/tmp`、ポート番号、CPUとメモリ、契約の利用枠は共有する。一時ファイルは作業領域の中に置き、サーバーを使うなら別のポートを割り当てる。`/tmp` に機密を置かない。同じポートや同じ外部のデータベースが要る仕事は、並列にしない。

## 4. 受け取って統合する(AIがコミットした後)

```sh
git fetch ../app-a work/a:work/a
```

変わったファイルの一覧と差分を読む。**担当外の変更があれば、統合せずに止める。** 元のフォルダにある、Gitで管理していない自分のファイルと同じ名前が出たときも止める(統合すると上書きされる)。読み終えるまで、中のコードを動かさない。

```sh
git diff --no-ext-diff --no-textconv --stat main...work/a
git diff --no-ext-diff --no-textconv main...work/a
```

問題がなければ統合し、元のフォルダでテストをやり直す。競合したら、直すか、`git merge --abort` で戻す。

```sh
git switch --no-overwrite-ignore main && git merge work/a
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

## 5. 片付ける(CLIを終了してから)

まず、次のコマンドで確認する。このコマンドは何も消さない。

```sh
(cd ../app-a && git rev-parse --show-toplevel && git remote get-url origin && git fetch -q origin && git status --short --ignored=matching --untracked-files=all && git --no-pager stash list && git --no-pager log --oneline --branches HEAD --not origin/main && echo 確認完了)
```

**出力が次の3行だけなら、片付けてよい。** 1行目が片付ける対象のclone、2行目が元のフォルダ(末尾に `/.` が付く)、3行目が `確認完了`。

- 間に何か出たら、残っている作業がある。`??` は新しいファイル、`!!` は無視されたファイル、`stash@` は退避した変更、英数字で始まる行は `main` に統合していないコミットを表す。squashやrebaseで統合したものも出る。要るものを取り出し、要らないと判断したものだけなら進んでよい。
- **`確認完了` が出なければ、確認に失敗している。片付けない。**

片付けるときは `rm -rf` を使わず、1行目のフォルダをゴミ箱へ移す。macOSでは `trash ../app-a` かFinderを使う。タグだけが指すコミットや、`reset`、`amend`、ブランチを離れた作業で外れた過去のコミットは、この確認には出ない。間違えたときは、ゴミ箱を空にする前なら戻せる。
