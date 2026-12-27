# DeepSeekを使う(任意)

**使わないなら、この文書は読まなくてよい。** ほかの手順は、DeepSeekなしでそのまま使える。

`deepseek` は、専用の設定フォルダを使うCodex CLI。普段の `codex` の設定、ログイン、履歴とは分かれている。

> **いま使えるのは、macOSでの日本語の推敲だけ。** 1回の試験で選んだもので、ほかのモデルとは比べていない。WSL2では使わない。

## 1. 使う前に決めること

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

## 2. 入れる(1回だけ)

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

`見本と同じ` が2回出れば正しい。使い始めた後は、`config.toml` にだけ、信頼したフォルダ(`[projects...]`)と `/model` で選んだモデルの差が出る。`models.json` は、常に `見本と同じ` になる。v0.1.0で入れた場合は、`config.toml` の1行目のコメントにも差が出るが、動作には関わらない。**それ以外の差、または `No such file` なら、使わない。** この手順で自分が作った `~/.codex-deepseek` なら、見本の2つのファイルを `cp` で上書きし、下の3からやり直す(フォルダの信頼も消えるため)。作った覚えがなければ、触れずに止める。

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

## 3. プロジェクトごとの確認

プロジェクトごとに最初の1回と、CLIの版、専用の設定、`.codex/` のどれかが変わったときに行う。毎日は行わない。先に、ひな形をプロジェクトに入れておく([新しく作る場合](../GUIDE.md#2-新しいプロジェクトを作る1回だけ)、[既にある場合](../EXISTING-PROJECT.md))。フォルダの信頼は普段のCodexと別なので、`codex` で確かめたプロジェクトでも行う。1つでも違えば使わない。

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

## 4. 毎日の使い方

プロジェクトのフォルダで `deepseek` を起動し、[毎日の使い方](../GUIDE.md#毎日の使い方) と [使っている間の条件](../GUIDE.md#4-使っている間の条件) に従う。

- **見分け方：** 入力欄の下に `DeepSeek ...` と出ればDeepSeek、`GPT` で始まる名前なら普段のCodexと判断する。**herdrの一覧では、どちらも `codex` と出る。** ワークスペースに名前を付ける(`herdr workspace create --cwd <フォルダ> --label deepseek`)。
- **モデルを替える：** その回だけなら `deepseek -m deepseek-v4-pro`。起動後なら `/model` で選び、最後の画面で `s`(この会話だけ)を押す。**Enterだと、次からの既定もproになる。**
- **毎日の確認は、これだけ：** 起動したら、送る前に、入力欄の下の `DeepSeek Flash` と `ray` を見る。`ray` がなければ使わない。モデル名が違っていたら、`/model` で `DeepSeek Flash` を選んでEnterを押すと、既定ごと戻る。
- **頼んだ回数より多く、APIに送られる。** 会話の最初には、題名を付けるための要求が同じモデルで1つ加わる。道具を使うたびの続き、失敗したときのやり直し、長い会話の自動圧縮でも送られる。
- **推敲の後は、差分を人が読む。** 推測が断定に近づいていないか、条件や例外が落ちていないかを見る。試験では、推測がやや強まったのに、AIは「維持した」と報告した。
- **同じフォルダで、ほかのAIと同時に動かさない。** 引き継ぎの手順は [GUIDEの6章](../GUIDE.md#6-別のaiに引き継ぐ) と同じ。
- 会話の再開は `deepseek resume`。`codex resume` には出ない。
- 使った金額は、DeepSeekの管理画面で見る。残高が尽きると止まり、ほかのAIには切り替わらない。

## 5. やめる

`~/.zshrc` の1行を消し、キーを管理画面で無効にしてから、次を行う。このコマンドで会話の履歴も消える。

```sh
security delete-generic-password -a ray -s ray-deepseek >/dev/null && trash ~/.codex-deepseek
```
